# ADR-003: Multi-tenancy com isolamento físico por schema no PostgreSQL

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - depends on [ADR-002: PostgreSQL como banco de dados relacional](ADR-002-postgresql-como-banco-relacional.md)
  - superseded by [ADR-014: Multi-tenancy em schema único com tenant_id e escopo global](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)

## Contexto

A Horalis armazena dados de saúde de pacientes de múltiplas clínicas no mesmo sistema. Na reunião de kickoff técnico de `2019-04-02`, a CEO Helena Duarte levou a orientação do advogado da empresa (Dr. Otávio) sob a perspectiva da LGPD: como dados de saúde são dados pessoais sensíveis, os dados de cada clínica deveriam ficar isolados uns dos outros da forma mais forte viável, de modo que um erro de programação (como um filtro esquecido numa consulta SQL) não pudesse expor pacientes de uma clínica para outra.

## Opções consideradas

1. **Um schema por clínica no mesmo banco PostgreSQL (`clinica_<slug>`)** — Escolhida. Mantinha tabelas comuns (`tenants` e `users`) no schema `public` e replicava as tabelas operacionais da clínica em um schema exclusivo por cliente, alternando o `search_path` da conexão a cada requisição. Garantia que uma consulta sem filtro explícito não enxergasse registros de outra clínica.
2. **Banco único com coluna `clinica_id` em cada tabela** — Descartada em 2019. Foi considerada arriscada para o requisito da LGPD porque bastaria esquecer o filtro por `clinica_id` em uma consulta para vazar dados entre clínicas.

## Decisão

Implementar isolamento multi-tenant com um schema PostgreSQL por clínica (`clinica_<slug>`), deixando apenas `tenants` e `users` no schema `public`. A solução foi composta por:

- middleware `DefinirSchemaTenant` para identificar a clínica do usuário autenticado e configurar o `search_path` para `clinica_<slug>, public` via `GerenciadorSchemas`;
- separação das migrations das tabelas operacionais em `database/migrations/tenant/`;
- comandos Artisan `tenants:migrate` (para aplicar migrations em todos os schemas) e `tenants:criar` (para provisionar novas clínicas, seu schema e usuário administrador).

Esta decisão vigorou por cerca de três anos, até ser substituída em maio–junho de 2022 pela unificação em schema único ([ADR-014](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)).

## Consequências

### Positivas

- Entregou isolamento forte em nível de schema no banco, reduzindo drasticamente o risco de vazamento cruzado por consulta sem filtro de clínica durante os primeiros anos da empresa.
- Atendeu diretamente à orientação jurídica inicial sobre LGPD sem exigir múltiplos bancos físicos desde o MVP.

### Negativas

- Criou uma trilha paralela e frágil de migrations (`database/migrations/tenant` + `tenants:migrate`), exigindo disciplina manual para não aplicar tabelas de clínica no schema `public`.
- O tempo de execução de `tenants:migrate` cresceu linearmente com o número de clínicas e abriu janela de estado misto durante deploys: em `2022-04-12`, com 380 schemas, a release 2.14 (adição da coluna e índice `convenio`) levou ~5h30 para migrar todos os schemas, derrubando painel, API e lembretes das clínicas ainda não migradas.
- Aumentou o volume de metadados e a pressão sobre conexões no banco gerenciado (AWS RDS), além de exigir mecanismos auxiliares para a API do paciente (`personal_access_tokens` no schema da clínica + cabeçalho `X-Clinica`, ver [ADR-009](ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)).

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte explica por que `GerenciadorSchemas::trocarSchema` recorria a `DB::purge` e reconexão em vez de alterar apenas o `search_path` na sessão ativa.

## Evidências

- **Commits:**
  - `3b304c1` (`2019-05-06`) — criação inicial da tabela `tenants` e estrutura de tenancy.
  - `7a4da6a` (`2019-05-08`) — migrations por clínica em `database/migrations/tenant/`, `GerenciadorSchemas` e middleware `DefinirSchemaTenant`.
  - `797ec44` (`2019-05-10`) — comando `tenants:migrate`.
  - `a9fcba1` (`2019-05-14`) — ajustes na agenda para operar com schema por clínica.
  - `47031f4` (`2019-05-17`) — comando `tenants:criar`.
  - `827b1b7` (`2022-06-28`) — remoção completa do modelo de schema por clínica.
- **Arquivos no repositório:**
  - `database/migrations/2019_05_06_140000_create_tenants_table.php`
  - `app/Tenancy/GerenciadorSchemas.php` (criado em `7a4da6a`, removido em `827b1b7`)
  - `app/Http/Middleware/DefinirSchemaTenant.php` (criado em `7a4da6a`, removido em `827b1b7`)
  - `app/Console/Commands/TenantsMigrate.php` (criado em `797ec44`, removido em `827b1b7`)
  - `app/Console/Commands/CriarTenant.php` (criado em `47031f4`, removido em `827b1b7`)
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (Seção 3)
  - `docs/ARQUITETURA.md` (Seção "Banco de dados e clínicas")
  - `contexto/slack/arquitetura.md` (`2019-05-14` e `2022-04-12`)
  - `docs/postmortems/2022-04-12-deploy-travado.md`
  - `contexto/atas/2022-05-20-reuniao-tenancy.md`
