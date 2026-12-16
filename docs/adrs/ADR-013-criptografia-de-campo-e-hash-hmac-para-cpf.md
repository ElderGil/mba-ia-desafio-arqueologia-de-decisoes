# ADR-013: Criptografia em nível de campo e busca por hash HMAC-SHA256 para CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Relações:** — *(pré-requisito obrigatório de [ADR-014: Multi-tenancy em schema único com tenant_id e escopo global](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md))*

## Contexto

Após o incidente do deploy de 5h30 em `2022-04-12` (`docs/postmortems/2022-04-12-deploy-travado.md`), a Horalis avaliou abandonar o isolamento por schema no PostgreSQL ([ADR-003](ADR-003-multi-tenancy-por-schema-no-postgresql.md)) e unificar todas as clínicas em uma única estrutura de tabelas. Antes de tomar a decisão estrutural de tenancy, Rafael Lima e Helena Duarte consultaram formalmente a Encarregada de Dados (DPO) externa, Paula Mendes (Privacidade Consultoria), sobre os impactos sob a LGPD.

Em `2022-05-03` (`contexto/emails/2022-05-03-dpo-criptografia.md`), a DPO respondeu que a unificação não é proibida pela LGPD, mas remove a proteção que vinha "de graça" da separação física por schema. Ela impôs quatro condicionantes:

1. criptografia em nível de campo pela aplicação para `notas_clinicas` (dado de saúde sensível) e `cpf` dos pacientes;
2. não confiar apenas na criptografia em repouso do disco do AWS RDS (que protege contra furto de disco/backup, mas não contra acesso ao banco ou consulta mal escrita sem filtro de clínica);
3. uso de um hash determinístico com chave secreta separada do banco para preservar a busca de pacientes por CPF feita pela recepção;
4. conclusão da criptografia em produção e conversão de todos os dados existentes **antes** de qualquer unificação de schemas.

Em `2022-05-04`, Rafael Lima confirmou formalmente à DPO e ao time técnico que a criptografia e o hash seriam implementados primeiro, levando essa condição para a reunião de tenancy de `2022-05-20`.

## Opções consideradas

1. **Confiar apenas na criptografia em repouso do AWS RDS** — Descartada. Explicitamente rejeitada pela DPO em `2022-05-03` por não proteger contra leitura direta no banco nem contra vazamento entre clínicas causado por consulta sem filtro.
2. **Criptografia em nível de campo via cast `encrypted` do Laravel (`cpf` e `notas_clinicas`) + coluna `cpf_hash` calculada com HMAC-SHA256 (`CPF_HASH_KEY`)** — Escolhida. Atendeu diretamente às exigências da DPO: valores gravados cifrados pela aplicação usando `APP_KEY` (AES-256-CBC via Laravel Encrypter) e índice determinístico `cpf_hash` usando chave secreta independente (`CPF_HASH_KEY`) para buscas exatas na recepção.
3. **Outras implementações técnicas de criptografia em campo (Needs Input):** **Needs Input** — nenhuma fonte registra se alternativas técnicas como AWS KMS (envelope encryption), `pgcrypto` no PostgreSQL ou serviço de tokenização/cofre foram avaliadas antes de adotar o cast `encrypted` nativo do Laravel e `hash_hmac('sha256')`.

## Decisão

Implementar criptografia em nível de campo na camada de aplicação e busca determinística por hash para dados sensíveis de pacientes:

- alterar `pacientes.cpf` para `text` (`1be1d22`) e aplicar o cast `encrypted` do Laravel em `Paciente::$casts['cpf']` e `Agendamento::$casts['notas_clinicas']`;
- criar a coluna indexada `pacientes.cpf_hash` (`98ff77d`) preenchida automaticamente no hook `saving` do model `Paciente` por `App\Criptografia\HashCpf::gerar()` usando `hash_hmac('sha256', $digitos, config('app.cpf_hash_key'))`, com `CPF_HASH_KEY` mantida fora do banco (variável de ambiente);
- adaptar a busca e validação de unicidade por CPF em `PacienteController` para consultar `cpf_hash`;
- disponibilizar o comando `pacientes:criptografar` (`1896d92`) para converter os registros legados ainda em texto claro antes da migração de tenancy.

Conforme registrado na ata de `2022-05-20`, os casts e `cpf_hash` entraram em produção em `2022-05-17`, com prazo até `2022-05-27` para confirmar a conversão completa em todos os schemas antes da unificação ([ADR-014](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)).

## Consequências

### Positivas

- Reduz o impacto de acesso indevido ao banco de dados ou de uma consulta que fuja do isolamento lógico de tenant: `cpf` e `notas_clinicas` aparecem cifrados nas tabelas do PostgreSQL.
- Preserva a busca rápida e exata por CPF na recepção via `cpf_hash` sem expor o número em texto claro nem exigir decriptação em massa.
- Destravou sob a LGPD a unificação do banco em schema único ([ADR-014](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)).

### Negativas

- Impossibilita buscas parciais (`LIKE`) ou ordenação no banco por `cpf` e busca textual em `notas_clinicas` (apenas busca exata por `cpf_hash`).
- Aumenta a criticidade do gerenciamento de segredos: a perda ou rotação descoordenada de `APP_KEY` ou `CPF_HASH_KEY` invalida a leitura dos dados cifrados ou a busca por `cpf_hash`, exigindo reprocessamento controlado.
- Mantém no repositório o comando operacional `CriptografarDadosPacientes` após a conversão inicial.

## Lacunas (Needs Input)

- **Needs Input:** Se alternativas técnicas de criptografia (como AWS KMS ou `pgcrypto`) foram consideradas frente ao cast `encrypted` do Laravel com `APP_KEY`.
- **Needs Input:** Se as recomendações complementares da DPO no e-mail de `2022-05-03` — atualização formal do Relatório de Impacto à Proteção de Dados (RIPD de 2021) e controle/auditoria de acesso direto ao banco de produção — foram concluídas (não há registro posterior no repositório ou nos rastros).

## Evidências

- **Commits:**
  - `1be1d22` (`2022-05-10`) — altera `cpf` para `text` e aplica cast `encrypted` em `Paciente::$casts['cpf']` e `Agendamento::$casts['notas_clinicas']`.
  - `98ff77d` (`2022-05-12`) — cria `app/Criptografia/HashCpf.php`, adiciona `cpf_hash` em `pacientes`, configura `CPF_HASH_KEY` e adapta busca por CPF.
  - `1896d92` (`2022-05-17`) — adiciona comando `app/Console/Commands/CriptografarDadosPacientes.php` para migração dos registros existentes.
  - `0b019de` (`2022-05-24`) — adiciona suíte de testes de criptografia de campos e busca por CPF.
- **Arquivos no repositório:**
  - `app/Criptografia/HashCpf.php`
  - `app/Models/Paciente.php`
  - `app/Models/Agendamento.php`
  - `app/Http/Controllers/PacienteController.php`
  - `app/Console/Commands/CriptografarDadosPacientes.php`
  - `config/app.php`
  - `.env.example`
  - `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  - `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
- **Rastros:**
  - `contexto/emails/2022-05-03-dpo-criptografia.md` (e-mail da DPO em `2022-05-03` e aceite de Rafael em `2022-05-04`)
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (Seção "Condição para a migração")
