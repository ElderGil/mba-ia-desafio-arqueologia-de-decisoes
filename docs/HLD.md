# High Level Design (HLD) — Horalis

> **Escopo:** Retrato da arquitetura atual da Horalis no estado `HEAD` do repositório (PHP 8.2 / Laravel 10), conferido diretamente no código-fonte e na configuração vigente. Mecanismos e tecnologias removidos ao longo do histórico não integram esta arquitetura atual; para o histórico completo das decisões e evoluções, consulte [docs/adrs/README.md](adrs/README.md). Os diagramas C4 correspondentes (C1, C2 e C3) estão em [docs/c4/](c4/).

---

## 1. Objetivo técnico

A Horalis é uma plataforma SaaS multi-tenant de agendamento para clínicas de saúde que oferece:

1. **Painel web operacional** (renderizado no servidor em Blade) para a equipe da clínica (`admin`, `recepcao` e `profissional`) gerenciar agenda diária, agendamentos, pacientes, profissionais, lista de espera e anexos clínicos.
2. **API REST/JSON versionada (`/api/v1`)** consumida pelo aplicativo mobile externo do paciente para autenticação, consulta de horários livres, listagem, marcação, reagendamento e cancelamento de consultas.
3. **Motor assíncrono de lembretes automáticos** enviados com 24 horas de antecedência aos pacientes via **WhatsApp (Meta Cloud API direta)** como canal principal (respeitando opt-in) e **SMS (Twilio)** como fallback automático.

O sistema prioriza isolamento lógico confiável entre clínicas em base compartilhada, proteção de dados sensíveis sob a LGPD (criptografia em nível de campo para CPF e notas clínicas, armazenamento privado de exames), simplicidade operacional em monólito e operação stateless nas instâncias web para escala horizontal.

---

## 2. Arquitetura geral

A Horalis segue uma arquitetura de **monólito web stateless em PHP 8.2 / Laravel 10** ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md)) que concentra o painel web Blade e a API REST `/api/v1` ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md)) na mesma base de código, desacoplando processamento em segundo plano e agendamento em processos/contêineres próprios a partir da mesma imagem (`docker/Dockerfile`).

Em produção na AWS ([ADR-010](adrs/ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)), múltiplas instâncias da aplicação operam atrás de um Load Balancer, apoiadas por serviços gerenciados (Amazon RDS PostgreSQL, Amazon ElastiCache Redis e Amazon S3) e integrações externas (Meta WhatsApp Cloud API, Twilio SMS API e Sentry). Em desenvolvimento local (`docker-compose.yml`), a topologia é espelhada por sete containers:

| Container (`docker-compose.yml`) | Imagem / Runtime | Papel no estado atual (`HEAD`) |
|---|---|---|
| **`nginx`** | `nginx:1.27.5-alpine` | Proxy reverso HTTP (porta `8080:80`), ativos estáticos (`public/`), compressão `gzip`, limite de upload `20M` e repasse FastCGI (`app:9000`). |
| **`app`** | `php:8.2.34-fpm-bookworm` (`horalis-app:dev`) | Aplicação Laravel 10 (PHP-FPM porta `9000`) servindo o painel web Blade e a API REST `/api/v1`. Na subida local (`docker/entrypoint.sh`), aguarda Postgres e executa migrations/seed. |
| **`worker`** | `horalis-app:dev` | Consumidor assíncrono (`php artisan queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) responsável pelo envio de lembretes ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)). |
| **`scheduler`** | `horalis-app:dev` | Agendador em contêiner próprio (`php artisan schedule:work`) que dispara `lembretes:enfileirar` a cada 10 minutos com `withoutOverlapping()` ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-010](adrs/ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)). |
| **`postgres`** | `postgres:16.15-alpine` | Banco relacional único (schema `public`) persistindo dados de todas as clínicas com discriminador `tenant_id`, tokens Sanctum e `failed_jobs` ([ADR-002](adrs/ADR-002-postgresql-como-banco-relacional.md), [ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)). Em produção: Amazon RDS. |
| **`redis`** | `redis:7.2.16-alpine` | Broker de filas e locks distribuídos na conexão `default` (DB `0`); cache (`Cache::add`) e sessões web na conexão `cache` (DB `1`), via `predis/predis` ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-012](adrs/ADR-012-sessoes-e-cache-compartilhados-no-redis.md)). Em produção: Amazon ElastiCache. |
| **`s3`** | `adobe/s3mock:4.7.0` (dev) / Amazon S3 (prod) | Armazenamento de objetos privado para exames e documentos anexados aos agendamentos (`horalis-anexos`, porta `9090` em dev), acessado via Flysystem S3 v3 e URLs pré-assinadas ([ADR-011](adrs/ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)). |

**Sistemas externos atuais:**
- **App Mobile do Paciente:** cliente externo (fora deste repositório) que consome `/api/v1/*` via HTTPS/JSON com token Bearer Sanctum ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)).
- **Meta WhatsApp Cloud API:** envio direto de templates aprovados (`lembrete_consulta`) via `POST https://graph.facebook.com/v18.0/{phone_number_id}/messages` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- **Twilio SMS API:** canal de fallback automático via `POST https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json` ([ADR-007](adrs/ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
- **Sentry:** recebimento de exceções não tratadas via `sentry/sentry-laravel` v4 ([ADR-005](adrs/ADR-005-monitoramento-de-erros-com-sentry.md)).

---

## 3. Componentes

Dentro do container da aplicação Laravel (`app/`, detalhado no diagrama C3 [docs/c4/horalis-c3.puml](c4/horalis-c3.puml)), o monólito organiza-se nos seguintes componentes internos:

| Componente | Principais arquivos em `app/` | Responsabilidade |
|---|---|---|
| **Módulo de Multi-Tenancy** | `Tenancy/TenantContext.php`, `Tenancy/TenantScope.php`, `Tenancy/BelongsToTenant.php`, `Http/Middleware/IdentificarTenant.php` | Resolve a clínica ativa a partir do usuário autenticado (painel) ou paciente dono do token (API), mantém o singleton por requisição e aplica filtro/preenchimento automático de `tenant_id` nos models ([ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)). |
| **Controladores do Painel Web (Blade)** | `Http/Controllers/{Auth/LoginController, AgendaController, AgendamentoController, AnexoController, PacienteController, ProfissionalController, ListaEsperaController}.php` | Autenticação por sessão web e renderização SSR em Blade (`resources/views/`) de agenda, agendamentos, pacientes, profissionais, lista de espera e anexos ([ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md)). |
| **Controladores da API Mobile v1** | `Http/Controllers/Api/V1/{AuthController, HorarioController, AgendamentoController}.php`, `Http/Resources/AgendamentoResource.php` | Emissão de tokens Sanctum (`POST /api/v1/auth/token`), consulta de horários livres, listagem paginada, marcação com `lockForUpdate()`, reagendamento (`reagendar_de`) e cancelamento ([ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)). |
| **Serviço de Disponibilidade da Agenda** | `Agenda/Disponibilidade.php`, `config/feriados.php` | Calcula horários livres (`horariosLivres`), detecta conflitos (`conflita`) e verifica dias bloqueados (`diaBloqueado`) considerando disponibilidades semanais, bloqueios e feriados — compartilhado entre Painel Web e API v1. |
| **Serviço de Anexos (S3)** | `Anexos/ArmazenamentoAnexos.php` | Grava exames/documentos no disco `s3` com chave particionada por `tenant_id`/`agendamento_id` e gera URLs pré-assinadas com validade de 10 minutos ([ADR-011](adrs/ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)). |
| **Serviço de Criptografia e Validação de CPF** | `Criptografia/HashCpf.php`, `Rules/Cpf.php` | Calcula HMAC-SHA256 (`cpf_hash`) com `CPF_HASH_KEY` para busca exata sem expor CPF em claro ([ADR-013](adrs/ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)) e valida dígitos verificadores. |
| **Módulo de Eventos e Listeners Internos** | `Events/AgendamentoStatusAlterado.php`, `Listeners/RegistrarMudancaDeStatus.php`, `Listeners/AvisarListaEspera.php`, `Providers/EventServiceProvider.php` | Dispara evento síncrono em `Agendamento::alterarStatus()`, registrando log de auditoria e marcando `avisado_em` nas entradas compatíveis da lista de espera em caso de cancelamento. |
| **Módulo de Lembretes e Canais** | `Console/Commands/EnfileirarLembretes.php`, `Jobs/EnviarLembreteAgendamento.php`, `Lembretes/{CanalLembrete, CanalComFallback, FabricaDeCanais, Telefone, FalhaNoEnvioDoLembrete}.php`, `Lembretes/Canais/{WhatsAppCloud, SmsTwilio, LogCanal}.php` | Seleciona agendamentos das próximas 24h respeitando fuso de cada clínica, deduplica com `Cache::add`, enfileira no Redis (`notificacoes`) e despacha via cadeia `['whatsapp', 'sms']` com fallback automático ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md), [ADR-007](adrs/ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md), [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)). |
| **Comandos Operacionais e Relatórios** | `Console/Commands/{RelatorioFaltas, CriptografarDadosPacientes}.php` | Relatório CLI de faltas por clínica/profissional e utilitário idempotente de criptografia de dados legados. |
| **Camada de Domínio (Eloquent Models)** | `Models/{Tenant, User, Profissional, Servico, Disponibilidade, Bloqueio, Paciente, Agendamento, Anexo, ListaEspera}.php` | Mapeamento ORM sobre o schema `public`, escopo `BelongsToTenant`, casts de criptografia (`encrypted`) e regras de transição de status. |

---

## 4. Fluxo de requisição

### 4.1 Requisição autenticada no Painel Web (Blade)
1. O navegador envia requisição HTTP para o `nginx` (em produção, atrás do Load Balancer AWS).
2. `nginx` encaminha requisições PHP via FastCGI (`app:9000`) ao container `app` (PHP-FPM).
3. O pipeline de middlewares `web` restaura a sessão do usuário a partir do **Redis** ([ADR-012](adrs/ADR-012-sessoes-e-cache-compartilhados-no-redis.md)), valida CSRF e executa `auth` seguido de `tenant` (`IdentificarTenant`).
4. `IdentificarTenant` carrega o `Tenant` de `$request->user()->tenant_id` no PostgreSQL e grava em `TenantContext`.
5. O controller executa consultas Eloquent automaticamente filtradas por `TenantScope` (`WHERE tenant_id = ?`) no **PostgreSQL** ([ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)), renderiza a view Blade e devolve HTML.

### 4.2 Marcação de consulta pela API Mobile (`/api/v1/agendamentos`)
1. O App Mobile envia `POST /api/v1/agendamentos` com `Authorization: Bearer <token>` e payload JSON (`profissional_id`, `servico_id`, `inicio`, `convenio?`, `reagendar_de?`).
2. `auth:sanctum` valida o token opaco contra `personal_access_tokens` no PostgreSQL e resolve o `Paciente` autenticado ([ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)).
3. `IdentificarTenant` deriva o `Tenant` diretamente de `$paciente->tenant_id` (sem cabeçalho `X-Clinica`) e popula `TenantContext` ([ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)).
4. `Api\V1\AgendamentoController::store` valida entrada, abre `DB::transaction`, aplica `Profissional::where('ativo', true)->lockForUpdate()->findOrFail(...)`, verifica conflito (`Disponibilidade::conflita` → `409`) e validade do slot (`Disponibilidade::horariosLivres` → `422`), persiste o `Agendamento` e, em reagendamento, cancela o anterior (`alterarStatus(CANCELADO)`, disparando `AgendamentoStatusAlterado`).
5. Retorna HTTP `201` serializado por `AgendamentoResource`.

### 4.3 Upload e download de anexo clínico (Amazon S3)
1. **Upload (`POST /agendamentos/{id}/anexos`):** `AnexoController::store` valida arquivo (até 10 MB), carrega o `Agendamento` sob `TenantScope` e delega a `ArmazenamentoAnexos::guardar()`, que faz `PUT` no bucket privado **S3** (`tenants/{tenant_id}/agendamentos/{agendamento_id}/{uuid}.{ext}`) e grava metadados na tabela `anexos` ([ADR-011](adrs/ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).
2. **Download (`GET /anexos/{id}`):** `AnexoController::show` busca o `Anexo` sob `TenantScope`, gera URL pré-assinada válida por 10 minutos (`temporaryUrl`) e retorna redirect HTTP `302`; o navegador baixa o arquivo diretamente do S3.

### 4.4 Fluxo assíncrono de lembretes (Scheduler → Redis → Worker → Meta/Twilio)
1. A cada 10 minutos, o container `scheduler` (`schedule:work`) executa `lembretes:enfileirar` protegido por `withoutOverlapping()` no Redis ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)).
2. `EnfileirarLembretes` itera por `Tenant`, calcula `$agora = $tenant->agora()` (no fuso da clínica) e seleciona agendamentos `agendado`/`confirmado` sem `lembrete_enviado_em` nas próximas 24 horas.
3. Para cada `agendamento_id`, adquire chave de deduplicação `Cache::add("lembretes:enfileirado:{$id}", true, now()->addHour())` no **Redis** e despacha `EnviarLembreteAgendamento($id)` na fila `notificacoes`.
4. O container `worker` consome o job (`--tries=3 --timeout=60`, job `$timeout=30`, `$backoff=[30, 120, 300]`), recarrega o agendamento com relações, verifica se continua ativo e ainda sem `lembrete_enviado_em`, e chama `CanalComFallback::enviar()` ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).
5. `CanalComFallback` tenta `WhatsAppCloud` (Meta Graph API) se `aceita_whatsapp=true` e houver telefone; se não houver aceite ou ocorrer falha, faz fallback automático para `SmsTwilio` (Twilio API). Em sucesso, grava `lembrete_enviado_em = now()`; se todos falharem após retentativas, o job vai para `failed_jobs` no PostgreSQL.

---

## 5. Modelo de dados

Todos os dados residem em um **único banco PostgreSQL (`horalis`) e único schema (`public`)** ([ADR-002](adrs/ADR-002-postgresql-como-banco-relacional.md), [ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)), composto por **13 tabelas**:

### Tabelas globais / infraestrutura
- **`tenants`**: `id`, `nome`, `slug` (unique), `timezone` (default `America/Sao_Paulo`), `timestamps`.
- **`users`**: `id`, `tenant_id` (indexado, sem FK no banco; o model `User` também utiliza a trait `BelongsToTenant`), `name`, `email` (unique), `email_verified_at` (nullable), `password`, `papel` (`admin` | `recepcao` | `profissional`), `remember_token`, `timestamps`.
- **`personal_access_tokens`**: tokens opacos Sanctum (`tokenable_type`, `tokenable_id`, `name`, `token` unique, `abilities`, `last_used_at`, `expires_at`, `timestamps`) ([ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)).
- **`failed_jobs`**: `id`, `uuid` (unique), `connection`, `queue`, `payload`, `exception`, `failed_at` ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)).
- **`password_resets`**: `email` (index), `token`, `created_at` (tabela padrão do Laravel sem rotas ativas).

### Tabelas operacionais da clínica (com `tenant_id` e `BelongsToTenant`)
- **`profissionais`**: `id`, `tenant_id` (FK `tenants`), `nome`, `especialidade`, `registro` (nullable), `email` (nullable), `ativo`, `timestamps`.
- **`servicos`**: `id`, `tenant_id` (FK `tenants`), `nome`, `duracao_minutos`, `timestamps`.
- **`disponibilidades`**: `id`, `tenant_id` (FK `tenants`), `profissional_id` (FK), `dia_semana`, `hora_inicio`, `hora_fim`, `timestamps`.
- **`bloqueios`**: `id`, `tenant_id` (FK `tenants`), `profissional_id` (nullable FK — `null` bloqueia a clínica inteira), `data`, `data_fim` (nullable), `motivo`, `timestamps`.
- **`pacientes`**: `id`, `tenant_id` (FK `tenants`), `nome`, `cpf` (`text`, cifrado na aplicação com cast `encrypted`), `cpf_hash` (`string(64)`, indexado, HMAC-SHA256 com `CPF_HASH_KEY` — [ADR-013](adrs/ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)), `telefone`, `email` (índice único composto com `tenant_id`), `data_nascimento`, `senha` (hash bcrypt/Laravel), `aceita_whatsapp` (`boolean`, default `false` — [ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)), `remember_token`, `timestamps`.
- **`agendamentos`**: `id`, `tenant_id` (FK `tenants`), `paciente_id` (FK), `profissional_id` (FK), `servico_id` (FK), `inicio`, `fim`, `status` (`agendado` | `confirmado` | `cancelado` | `faltou` | `realizado`), `convenio`, `link_teleconsulta`, `notas_clinicas` (`text`, cifrado com cast `encrypted` — [ADR-013](adrs/ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)), `lembrete_enviado_em`, `timestamps`.
- **`anexos`**: `id`, `tenant_id` (FK `tenants`), `agendamento_id` (FK), `caminho` (chave do objeto S3), `nome_original`, `tipo` (MIME), `tamanho`, `timestamps` ([ADR-011](adrs/ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).
- **`lista_espera`**: `id`, `tenant_id` (FK `tenants`), `paciente_id` (FK), `profissional_id` (nullable FK), `servico_id` (nullable FK), `data_desejada`, `observacao` (nullable), `avisado_em` (nullable), `timestamps`.

---

## 6. Interfaces públicas

### 6.1 API REST do Paciente (`/api/v1`, `routes/api.php`) — [ADR-008](adrs/ADR-008-api-rest-versionada-na-url-no-monolito.md), [ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)
| Método e rota | Autenticação | Função |
|---|---|---|
| `POST /api/v1/auth/token` | Pública (throttle `60/min`) | Autentica paciente (`clinica` slug, `email`, `senha`, `dispositivo?`) e emite token Bearer Sanctum. |
| `GET /api/v1/horarios` | `auth:sanctum` + `tenant` | Retorna slots livres (`HH:MM`) para `profissional_id`, `servico_id` e `data` (rejeita data no passado). |
| `GET /api/v1/agendamentos` | `auth:sanctum` + `tenant` | Lista paginada (`20`/página) dos agendamentos do paciente autenticado. |
| `POST /api/v1/agendamentos` | `auth:sanctum` + `tenant` | Cria agendamento (ou reagenda via `reagendar_de`), retornando `201`, `409` (horário ocupado) ou `422` (fora da agenda). |
| `DELETE /api/v1/agendamentos/{id}` | `auth:sanctum` + `tenant` | Cancela agendamento do paciente autenticado (`204`, ou `404` se inexistente/de outro paciente). |

### 6.2 Painel Web e Saúde (`routes/web.php`) — [ADR-001](adrs/ADR-001-monolito-laravel-com-blade-ssr.md)
- **Saúde:** `GET /health` → `200 {"status":"ok"}` (pública).
- **Sessão:** `GET /login`, `POST /login` (`guest`), `POST /logout` (`auth`).
- **Operação (`auth` + `tenant`):** `GET /` (redirect `/agenda`), `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status`, `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` (redirect `302` para URL pré-assinada S3), `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes`, `GET /profissionais`, `GET /lista-espera`.

### 6.3 Comandos CLI (Artisan)
- `php artisan lembretes:enfileirar` — agendado a cada 10 minutos no `scheduler`.
- `php artisan relatorios:faltas {clinica} {--mes=}` — relatório operacional de faltas por clínica (incluindo detalhamento por profissional).
- `php artisan pacientes:criptografar` — criptografia idempotente de registros legados de `cpf` e `notas_clinicas` ainda em texto claro (ignora registros já cifrados).

---

## 7. Escalabilidade

- **Camada Web (`app` + `nginx`):** A aplicação é stateless ([ADR-010](adrs/ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)): sessões e cache residem no Redis ([ADR-012](adrs/ADR-012-sessoes-e-cache-compartilhados-no-redis.md)) e anexos residem no S3 com download direto pelo cliente via URL pré-assinada ([ADR-011](adrs/ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)). Isso permite escalar instâncias `app` horizontalmente atrás do Load Balancer sem *sticky sessions*.
- **Processamento assíncrono (`worker`):** Como os lembretes são enfileirados no Redis na fila `notificacoes` ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)), o consumo pode escalar horizontalmente com múltiplos workers, respeitando limites de taxa das APIs da Meta e da Twilio.
- **Banco de dados (`postgres`):** A unificação para schema único ([ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)) eliminou o gargalo linear de migrations (5h30 em 380 schemas → execução única de `php artisan migrate`), permitindo operar com 900+ clínicas. Porém, o banco é uma instância primária única (sem réplicas de leitura configuradas), e consultas de agenda/lembretes ainda dependem de índices simples (`tenant_id`), sem índices compostos como `(tenant_id, inicio)` ou `(tenant_id, status, lembrete_enviado_em, inicio)`.
- **Agendador (`scheduler`):** Roda como instância única (`schedule:work`) com proteção `withoutOverlapping()` no Redis; `EnfileirarLembretes` executa uma consulta por `Tenant` em loop sequencial (`Tenant::query()->orderBy('id')->each(...)`).

---

## 8. Segurança

- **Isolamento multi-tenant:** Garantia lógica na camada de aplicação via `IdentificarTenant` + `TenantContext` + `BelongsToTenant`/`TenantScope` ([ADR-014](adrs/ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)), validada por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php` e `IdentificarTenantTest.php`. Na API v1, o tenant é derivado exclusivamente do `Paciente` dono do token Sanctum (não aceitando mais `X-Clinica` do cliente).
- **Autenticação:**
  - Painel web: sessão de cookie do Laravel armazenada no Redis (`SESSION_DRIVER=redis`, `SESSION_LIFETIME=120`), proteção CSRF (`VerifyCsrfToken`) e senhas com hash bcrypt.
  - API mobile: Laravel Sanctum com tokens opacos no banco (`personal_access_tokens`), autenticação de paciente por `clinica` + `email` + `senha` (`Hash::check`) e rate limit `api` (`60 req/min` por usuário ou IP) ([ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)).
- **Proteção de dados sensíveis (LGPD):**
  - Criptografia em nível de campo pela aplicação (`encrypted` cast com `APP_KEY` / AES-256-CBC) para `pacientes.cpf` e `agendamentos.notas_clinicas`, combinada com `pacientes.cpf_hash` via HMAC-SHA256 usando `CPF_HASH_KEY` segregada do banco ([ADR-013](adrs/ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md)).
  - Anexos clínicos armazenados em bucket S3 privado sem acesso público, entregues exclusivamente via `temporaryUrl` de 10 minutos após checagem de autenticação e tenant ([ADR-011](adrs/ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).
  - Campos `cpf`, `cpf_hash` e `senha` ocultados na serialização de `Paciente::$hidden`; integração direta à Meta WhatsApp Cloud API evita intermediários (BSPs) com dados de pacientes ([ADR-016](adrs/ADR-016-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

---

## 9. Observabilidade

- **Rastreamento de erros (Sentry):** `sentry/sentry-laravel` v4 integrado em `app/Exceptions/Handler.php` captura exceções não tratadas com breadcrumbs de logs, queries (sem bindings por padrão) e jobs ([ADR-005](adrs/ADR-005-monitoramento-de-erros-com-sentry.md)). Em `.env.example`, `SENTRY_TRACES_SAMPLE_RATE=0` mantém tracing de performance desativado por padrão.
- **Logs de aplicação:** `LOG_CHANNEL=stderr` (compatível com coleta de logs de contêineres na AWS, [ADR-010](adrs/ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)). O listener `RegistrarMudancaDeStatus` grava `Log::info` para cada transição de status de agendamento (`agendamento_id`, `tenant_id`, `de`, `para`), `CanalComFallback` grava `Log::warning` em falhas de canal antes do fallback, e `AvisarListaEspera` grava `Log::info` ao marcar `avisado_em`.
- **Falhas assíncronas:** Jobs que esgotam as 3 tentativas em `worker` são gravados na tabela `failed_jobs` (driver `database-uuids`) para inspeção e reenvio manual (`php artisan queue:retry`) ([ADR-006](adrs/ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)).
- **Health check:** `GET /health` retorna `200 {"status":"ok"}` para verificação de liveness do processo web atrás do Load Balancer ([ADR-010](adrs/ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)).

---

## 10. Riscos

Os riscos técnicos abaixo foram constatados diretamente na inspeção do código e configuração em `HEAD` (sem alterar o código, conforme restrição do escopo):

1. **Regressão de `TrustProxies` atrás do Load Balancer (`app/Http/Middleware/TrustProxies.php:15`):** `protected $proxies;` voltou a `null` no upgrade para Laravel 10 (`40d1dc9`, perdendo `'*'` configurado em `69b2887`). Atrás de um proxy/ELB em produção, o Laravel ignora `X-Forwarded-For`/`X-Forwarded-Proto`, podendo gerar URLs `http://` em redirects/cookies seguros e atribuir o IP do balanceador ao rate limiting da API.
2. **Ausência de autorização por papel (RBAC/Policies):** `users.papel` (`admin`, `recepcao`, `profissional`) não é verificado em nenhuma rota ou controller e `AuthServiceProvider::$policies` está vazio. Qualquer usuário autenticado da clínica — inclusive a recepção — consegue ler e gravar `notas_clinicas` e baixar qualquer exame da clínica.
3. **Integridade do isolamento lógico multi-tenant:**
   - `TenantScope` só atua quando `TenantContext::id()` está preenchido (requisições HTTP). Qualquer comando, job ou listener fora de HTTP roda sem escopo global ativo e depende de filtros manuais de `tenant_id`.
   - `TenantContext` é registrado como `singleton` sem limpeza garantida em `finally` (risco latente em workers persistentes ou runtimes como Octane).
   - `users.tenant_id` não possui foreign key no banco; as sete tabelas migradas em `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` mantêm `tenant_id` como `nullable`.
4. **Inconsistências de concorrência, validação e fuso horário na agenda:**
   - `AgendamentoController::store` (painel web) não utiliza `DB::transaction`/`lockForUpdate()`, não verifica `profissional.ativo`, não valida `disponibilidades` nem impede marcação no passado — diferente de `Api\V1\AgendamentoController::store`. Tampouco há restrição de exclusão (*exclusion constraint*) no PostgreSQL para impedir double-booking entre painel e API simultaneamente.
   - `config/feriados.php` contém feriados móveis congelados em **2019–2020** (sem atualização desde janeiro de 2020), deixando de bloquear Carnaval, Sexta-feira Santa e Corpus Christi desde 2021.
   - `tenants.timezone` é considerado apenas em `$tenant->agora()`; o parsing de datas/horários e comparações com `now()` em `EnviarLembreteAgendamento` e `AgendamentoController` usam o fuso global da aplicação (`America/Sao_Paulo`).
5. **Segurança da API, sessões e dados em logs:**
   - Tokens Sanctum não expiram (`config/sanctum.php`: `'expiration' => null`) e não há rota de logout/revogação em `routes/api.php`, apesar de a revogação imediata ter motivado a adoção do Sanctum ([ADR-009](adrs/ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md)).
   - `POST /login` não possui rate limiting (apenas o grupo `api` tem `throttle:api`), e `config/cors.php` permite `allowed_origins => ['*']` para `api/*`.
   - `LogCanal` registra telefone do paciente e mensagem completa (incluindo `link_teleconsulta`) em texto claro no log quando usado como driver.
   - O upload de anexos carrega o arquivo inteiro em memória (`$arquivo->get()`, até 10 MB) e grava no S3 antes de inserir no PostgreSQL, podendo deixar objetos órfãos no bucket se o `INSERT` falhar.
6. **Lista de espera incompleta e síncrona (`app/Listeners/AvisarListaEspera.php`):** O listener executa de forma síncrona na requisição de cancelamento, não filtra por `servico_id`, marca `avisado_em` em **todas** as entradas compatíveis de uma vez e apenas escreve `Log::info` sem enviar notificação real ao paciente; além disso, não existem rotas web ou API para inserir/remover itens na `lista_espera`.
7. **Lacunas de escalabilidade, entrega de lembretes e observabilidade:**
   - `EnviarLembreteAgendamento` grava `lembrete_enviado_em` **após** a chamada HTTP à Meta/Twilio e a trava `Cache::add` expira em 1 hora; falhas após o envio ou atrasos de fila >1h podem gerar lembretes duplicados.
   - `Disponibilidade::horariosLivres` usa `whereDate('inicio', ...)`, o que impede uso de índice B-tree em `inicio`; faltam índices compostos `(tenant_id, inicio)` e `(tenant_id, status, lembrete_enviado_em, inicio)` em `agendamentos`, além de `EnfileirarLembretes` executar N consultas sequenciais (uma por clínica) a cada 10 minutos.
   - `GET /health` não verifica conectividade com PostgreSQL, Redis nem S3; `config/sentry.php` ignora transações em `/up` em vez de `/health`; não há métricas estruturadas, correlation IDs nem alerta automatizado para crescimento de `failed_jobs`.
   - PostgreSQL (instância única), Redis (compartilhando filas, cache e sessões) e `scheduler` constituem pontos únicos de falha na topologia descrita no repositório.
