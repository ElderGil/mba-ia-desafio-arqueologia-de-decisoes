# ADR-014: Multi-tenancy em schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Relações:**
  - supersedes [ADR-003: Multi-tenancy com isolamento físico por schema no PostgreSQL](ADR-003-multi-tenancy-por-schema-no-postgresql.md)
  - depends on [ADR-002: PostgreSQL como banco de dados relacional](ADR-002-postgresql-como-banco-relacional.md)
  - depends on [ADR-013: Criptografia em nível de campo e busca por hash HMAC-SHA256 para CPF](ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)
  - amends [ADR-009: Autenticação da API do paciente com Laravel Sanctum](ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)

## Contexto

Em `2022-04-12`, o deploy da release 2.14 (que adicionou a coluna e índice `convenio` em `agendamentos`, commit `bc6e413`) travou em produção por cerca de 5h30 (`docs/postmortems/2022-04-12-deploy-travado.md`). Sob o modelo anterior de um schema por clínica ([ADR-003](ADR-003-multi-tenancy-por-schema-no-postgresql.md)), o comando `tenants:migrate` percorreu sequencialmente 380 schemas (~50 segundos cada). Como o código novo entrou nas duas instâncias antes do término das migrations, todas as 380 clínicas sofreram erros 500 durante o estado misto (algumas por mais de cinco horas), gerando 112 chamados de suporte, ~1.900 lembretes atrasados e ~300 perdidos.

Como ação do postmortem, toda a equipe de engenharia (Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca e Beatriz Nogueira) reuniu-se em `2022-05-20` (`contexto/atas/2022-05-20-reuniao-tenancy.md`) diante da projeção comercial de ultrapassar 600 clínicas até o fim de 2023. Qualquer alternativa precisava resolver dois problemas estruturais: (1) o tempo de migration crescente com o número de clínicas e (2) a janela de estado misto durante o deploy.

## Opções consideradas

1. **Manter um schema por clínica e paralelizar `tenants:migrate` com workers** — Descartada. Juliana Prado apresentou um protótipo com 8 processos em paralelo que reduziu 5h30 para ~50 minutos em cópia do banco. Foi descartada porque apenas ameniza o tempo sem mudar a natureza do problema: o tempo continua crescendo com o número de clínicas, o deploy mantém estado misto e criar índices em paralelo sobrecarrega o RDS durante o uso das clínicas.
2. **Um banco de dados separado por clínica** — Descartada. Levantada por Thiago Fonseca por completude, foi rejeitada por agravar o problema de migrations (380+ bancos independentes) e explodir custo e número de conexões no RDS, que já era preocupação operacional.
3. **Schema único com Row Level Security (RLS) do PostgreSQL** — Descartada. Trazida por Beatriz Nogueira, foi descartada por dois motivos: (a) conflito com pool de conexões — exige configurar e limpar variável de sessão por requisição/transação e por job, com risco de uma requisição herdar o tenant da anterior em conexões reaproveitadas; e (b) falta de domínio da equipe em RLS, dificultando detectar falhas de políticas em testes e operar com segurança em produção.
4. **Schema único (`public`) com coluna `tenant_id` e escopo global na aplicação (`BelongsToTenant`)** — Escolhida. Proposta por Rafael Lima e Marcos Teixeira: migrations voltam a executar uma única vez com `php artisan migrate`, eliminando o estado misto no deploy. Os riscos de perda da separação física foram mitigados pela exigência prévia de criptografia de campos ([ADR-013](ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)), suíte dedicada de testes de isolamento entre clínicas e revisão obrigatória de usos de `withoutGlobalScopes` ou `DB::table`.

## Decisão

Substituir o isolamento físico por schema ([ADR-003](ADR-003-multi-tenancy-por-schema-no-postgresql.md)) por **isolamento lógico em schema único (`public`) com coluna `tenant_id` e escopo global na camada de aplicação**, condicionado à conclusão prévia da criptografia de `cpf` e `notas_clinicas` ([ADR-013](ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)):

- unificar todas as tabelas operacionais da clínica no schema `public` com coluna indexada `tenant_id` (`08fab1a`) e remover a coluna `tenants.schema`, o diretório `database/migrations/tenant/`, `GerenciadorSchemas`, `DefinirSchemaTenant`, `tenants:migrate` e `tenants:criar` (`827b1b7`);
- aplicar a trait `App\Tenancy\BelongsToTenant` e o escopo global `App\Tenancy\TenantScope` nos models da clínica, filtrando consultas e preenchendo `tenant_id` automaticamente a partir do singleton `App\Tenancy\TenantContext`;
- resolver o tenant no middleware `IdentificarTenant` (`e75b0d0`) a partir do usuário autenticado (painel web) ou do paciente dono do token Sanctum na API (`9356b12`, emendando [ADR-009](ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md) ao remover o cabeçalho `X-Clinica` e `IdentificarTenantPorCabecalho`);
- migrar os dados dos schemas legados em janela de manutenção de sábado usando o comando pontual `UnificarSchemas` (`f60eb60`, concluído com contagens batendo em `2022-06-27` e removido em `d7a7363`), coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` (`f61f605`).

## Consequências

### Positivas

- `php artisan migrate` passou a executar uma única vez independentemente do número de clínicas (suportando o crescimento até 900 clínicas ativas em `2025-02-03`), eliminando o estado misto em deploys.
- Como efeito colateral (não motivador), reduziu drasticamente o volume de metadados e conexões no banco, permitindo economia na instância do AWS RDS confirmada depois por Thiago Fonseca em `2023-10-17`.
- Simplificou a API do paciente ao permitir a remoção do cabeçalho `X-Clinica` (`9356b12`) e unificou a rotina de desenvolvimento/testes com um único conjunto de migrations.

### Negativas

- O isolamento entre clínicas deixou de ser garantido fisicamente pelo SGBD e passou a depender integralmente da disciplina de código na aplicação (`BelongsToTenant`, `TenantScope`, `TenantContext` e revisão de consultas raw/withoutGlobalScopes).
- Em contextos fora de requisições HTTP (commands, jobs e listeners), `TenantContext` não está preenchido por padrão, exigindo filtros explícitos por `tenant_id` (como em `EnfileirarLembretes` e `AvisarListaEspera`).
- A reescrita do comando `EnfileirarLembretes` durante a remoção do multi-schema (`827b1b7`) introduziu regressão de fuso horário (uso de `now()` UTC do Postgres) que só foi percebida e corrigida em novembro de 2022 (`81c9949`).

## Divergências entre fontes

1. **Motivo da unificação do banco (`contexto/atas/2022-05-20-reuniao-tenancy.md` vs `contexto/slack/geral.md` `2023-10-17`):**
   - Em `2023-10-17` (`#geral`), ao preparar uma apresentação para o conselho, a CEO Helena Duarte afirmou: *"a unificação do banco foi pra economizar no RDS"*, ao que Thiago Fonseca respondeu apenas *"sim, a conta caiu bastante depois disso"*.
   - Em sentido oposto, a ata primária de `2022-05-20` (escrita no dia da decisão) registra literalmente: *"Efeito colateral bem-vindo, citado pelo Thiago: com um schema só, o número de conexões e o volume de metadados caem, e provavelmente dá para usar uma instância de RDS menor depois da migração. **Não foi motivo da escolha**; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."*
   - **Fonte adotada:** Adotam-se a ata de `2022-05-20` e o postmortem de `2022-04-12` por serem registros primários e contemporâneos à decisão (enquanto a fala em `#geral` ocorreu 17 meses depois, de memória, para um slide executivo — exatamente o tipo de imprecisão alertado em `contexto/LEIA-ME.md`). A redução de custo no RDS é registrada apenas como consequência positiva (efeito colateral), e não como motivação.
2. **Desvios parciais entre o desenho na ata de `2022-05-20` e o código implementado (`827b1b7` e `9356b12`):**
   - A ata previa que na API o tenant viria do token e que *"os jobs carregam o `tenant_id` no payload"*. Em `827b1b7` (`2022-06-28`), Rafael manteve temporariamente o cabeçalho `X-Clinica` via `IdentificarTenantPorCabecalho` (corrigido por Beatriz em `9356b12`, `2022-07-12`) e removeu `$tenantId` do construtor de `EnviarLembreteAgendamento` (deixando apenas `$agendamentoId`, formato mantido até `HEAD`). Adota-se o código em `HEAD` para descrever o comportamento efetivo.

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte confirma se o ensaio prévio de migração em cópia do banco de produção previsto na ata para `2022-06-17` chegou a ser executado nem quanto tempo levou a janela real de sábado relatada em `2022-06-27`.

## Evidências

- **Commits:**
  - `396964c` (`2022-06-07`) — cria `TenantContext`, `TenantScope`, `BelongsToTenant` e aplica nos models.
  - `e75b0d0` (`2022-06-08`) — cria middleware `IdentificarTenant` e helper `$this->tenant()`.
  - `08fab1a` (`2022-06-09`) — consolida migrations no schema `public` e adiciona coluna `tenant_id`.
  - `f60eb60` (`2022-06-14`) — cria comando pontual `app/Console/Commands/UnificarSchemas.php`.
  - `f61f605` (`2022-06-21`) — cria `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
  - `827b1b7` (`2022-06-28`) — remove schema por clínica (`GerenciadorSchemas`, `DefinirSchemaTenant`, `TenantsMigrate`, `CriarTenant`, coluna `tenants.schema`).
  - `9356b12` (`2022-07-12`) — remove `IdentificarTenantPorCabecalho` e identifica tenant pelo dono do token na API.
  - `d7a7363` (`2022-08-09`) — remove comando pontual `app/Console/Commands/UnificarSchemas.php`.
  - `e5cb391` (`2024-09-10`) — adiciona `tests/Feature/Tenancy/IdentificarTenantTest.php`.
- **Arquivos no repositório:**
  - `app/Tenancy/BelongsToTenant.php`
  - `app/Tenancy/TenantScope.php`
  - `app/Tenancy/TenantContext.php`
  - `app/Http/Middleware/IdentificarTenant.php`
  - `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  - `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  - `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
  - `tests/Feature/Tenancy/IdentificarTenantTest.php`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
  - `contexto/emails/2022-05-03-dpo-criptografia.md`
  - `contexto/slack/arquitetura.md` (`2022-04-12`, `2022-05-20` e `2022-06-27`)
  - `contexto/slack/geral.md` (`2023-10-17` — divergência de motivação)
