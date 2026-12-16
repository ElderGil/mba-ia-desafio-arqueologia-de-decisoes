# ADR-002: PostgreSQL como banco de dados relacional

- **Status:** Accepted
- **Data:** 2019-04-02
- **Relações:**
  - relates to [ADR-001: Monólito PHP com Laravel e renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md)
  - relates to [ADR-006: Fila Redis e worker dedicado para envio assíncrono de lembretes](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)
  - relates to [ADR-015: Busca de pacientes com Laravel Scout e Meilisearch](ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md)

## Contexto

A Horalis precisava de um banco de dados relacional para persistir clínicas, usuários, profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos desde o início do MVP em abril de 2019. A ata do kickoff técnico (`2019-04-02`) registra apenas que o PostgreSQL já havia sido deixado configurado pelo CTO Rafael Lima, o que se confirma pelo commit inicial `c5c258b` (`2019-04-01`), que define `DB_CONNECTION=pgsql` e o serviço `postgres` no `docker-compose.yml`.

## Opções consideradas

- **PostgreSQL** — Escolhida. Configurado pelo CTO já no commit inicial do projeto.
- **Outras opções (Needs Input):** **Needs Input** — nenhuma fonte (ata do kickoff, Slack, `docs/ARQUITETURA.md` ou histórico do git) registra se outros bancos relacionais (como MySQL ou MariaDB) foram avaliados nem os critérios técnicos que levaram à escolha do PostgreSQL.

## Decisão

Adotar o PostgreSQL como banco de dados relacional único da plataforma Horalis, utilizado tanto no ambiente de produção (inicialmente na VPS e posteriormente no Amazon RDS) quanto no desenvolvimento e testes automatizados via Docker.

A escolha foi mantida durante todo o ciclo de vida registrado no repositório (2019–2025), evoluindo de versão ao longo dos anos até o PostgreSQL 16 em `HEAD`.

## Consequências

### Positivas

- Viabilizou diretamente o modelo inicial de isolamento multi-tenant por schema via `search_path` (ver [ADR-003](ADR-003-multi-tenancy-por-schema-no-postgresql.md)).
- Permitiu recursos nativos utilizados pela aplicação, como busca case-insensitive com `ILIKE` na listagem de pacientes (`app/Http/Controllers/PacienteController.php`), bloqueio pessimista transacional (`lockForUpdate()`) na API de agendamentos e avaliação posterior de Row Level Security (RLS) em 2022 (ver [ADR-014](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)).
- Manteve-se como único repositório transacional da aplicação após a rejeição da PoC com Meilisearch (ver [ADR-015](ADR-015-busca-de-pacientes-com-scout-e-meilisearch.md)).

### Negativas

- Quando combinado com centenas de schemas independentes (2019–2022), o volume de metadados e conexões pressionou a instância do banco na VPS e no RDS, conforme registrado na reunião de tenancy de `2022-05-20`.
- Na execução em ambiente de produção no RDS, o banco passou a rodar em UTC enquanto horários de agendamento eram gravados no fuso local da clínica, o que provocou regressão de 3 horas nos lembretes em novembro de 2022 (`81c9949`) quando uma consulta usou `now()` do Postgres diretamente.

## Lacunas (Needs Input)

- **Needs Input:** Por que o PostgreSQL foi escolhido em abril de 2019 (por exemplo, familiaridade do CTO, plano prévio de usar schemas por clínica ou outro motivo) e quais SGBDs alternativos foram considerados ou descartados.

## Evidências

- **Commits:**
  - `c5c258b` (`2019-04-01`) — configuração inicial com `DB_CONNECTION=pgsql` e serviço `postgres` no Compose.
  - `ea99585` (`2022-01-18`), `3962b4f` (`2023-04-11`) e `c83bd4a` (`2024-05-14`) — evolução das versões de PostgreSQL até a 16.
- **Arquivos no repositório:**
  - `config/database.php`
  - `.env.example`
  - `docker-compose.yml`
  - `app/Http/Controllers/PacienteController.php`
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (Seção 2: *"Banco: Postgres (o Rafael já deixou configurado)"*)
  - `docs/ARQUITETURA.md` (Seção "Banco de dados e clínicas")
  - `docs/postmortems/2022-04-12-deploy-travado.md` (Seção "Contexto da infraestrutura")
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (Seção "Opções avaliadas")
  - `contexto/slack/geral.md` (`2022-11-08` e `2023-06-06`)
