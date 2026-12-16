# Índice de ADRs — Horalis (2019–2025)

Este diretório reúne as decisões arquiteturais reconstruídas a partir do código, dos 163 commits do histórico do git e dos rastros preservados (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Cada ADR segue o formato MADR, trata de uma única decisão e distingue explicitamente o que está provado nas fontes, as divergências encontradas e o que permanece como `Needs Input`.

## Linha do tempo das ADRs

| Nº | Título | Status | Data | Documento |
|----|--------|--------|------|-----------|
| 001 | Monólito PHP com Laravel e renderização server-side em Blade | `Accepted` | 2019-04-01 | [ADR-001](ADR-001-monolito-laravel-com-blade-ssr.md) |
| 002 | PostgreSQL como banco de dados relacional | `Accepted` | 2019-04-01 | [ADR-002](ADR-002-postgresql-como-banco-relacional.md) |
| 003 | Multi-tenancy com isolamento físico por schema no PostgreSQL | `Superseded` | 2019-04-02 | [ADR-003](ADR-003-multi-tenancy-por-schema-no-postgresql.md) |
| 004 | Hospedagem inicial em VPS única | `Superseded` | 2019-04-02 | [ADR-004](ADR-004-hospedagem-inicial-em-vps-unica.md) |
| 005 | Monitoramento de erros com Sentry | `Accepted` | 2019-09-10 | [ADR-005](ADR-005-monitoramento-de-erros-com-sentry.md) |
| 006 | Fila Redis e worker dedicado para envio assíncrono de lembretes | `Accepted` | 2020-02-12 | [ADR-006](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md) |
| 007 | Adoção de SMS via Twilio com abstração de canal (CanalLembrete) | `Accepted` | 2020-03-10 | [ADR-007](ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md) |
| 008 | API REST versionada na URL dentro do monólito | `Accepted` | 2021-02-17 | [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md) |
| 009 | Autenticação da API do paciente com Laravel Sanctum | `Accepted` | 2021-02-17 | [ADR-009](ADR-009-autenticacao-api-paciente-com-laravel-sanctum.md) |
| 010 | Migração para AWS com Load Balancer e serviços gerenciados | `Accepted` | 2021-06-07 | [ADR-010](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md) |
| 011 | Armazenamento de anexos no Amazon S3 com URL pré-assinada | `Accepted` | 2021-08-10 | [ADR-011](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md) |
| 012 | Sessões e cache compartilhados no Redis | `Accepted` | 2021-08-10 | [ADR-012](ADR-012-sessoes-e-cache-compartilhados-no-redis.md) |
| 013 | Criptografia em nível de campo e busca por hash HMAC-SHA256 para CPF | `Accepted` | 2022-05-04 | [ADR-013](ADR-013-criptografia-de-campo-e-hash-hmac-para-cpf.md) |
| 014 | Multi-tenancy em schema único com tenant_id e escopo global | `Accepted` | 2022-05-20 | [ADR-014](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md) |
| 015 | WhatsApp Cloud API direta como canal principal com fallback para SMS | `Accepted` | 2023-09-12 | [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md) |

## Grafo de relações entre ADRs

Todas as arestas abaixo espelham exatamente as relações declaradas nos metadados das 15 ADRs (uma aresta por par de relação; pares simétricos de `supersedes`/`superseded by`, `amends`/`amended by` e `relates to` são representados uma única vez).

```mermaid
flowchart TD
    ADR001["ADR-001<br/>Monólito Laravel + Blade"]:::accepted
    ADR002["ADR-002<br/>PostgreSQL"]:::accepted
    ADR003["ADR-003<br/>Multi-tenancy por schema"]:::superseded
    ADR004["ADR-004<br/>VPS única"]:::superseded
    ADR005["ADR-005<br/>Sentry"]:::accepted
    ADR006["ADR-006<br/>Fila Redis + Worker"]:::accepted
    ADR007["ADR-007<br/>SMS Twilio + CanalLembrete"]:::accepted
    ADR008["ADR-008<br/>API REST /api/v1"]:::accepted
    ADR009["ADR-009<br/>Autenticação Sanctum"]:::accepted
    ADR010["ADR-010<br/>Migração para AWS"]:::accepted
    ADR011["ADR-011<br/>Anexos no S3"]:::accepted
    ADR012["ADR-012<br/>Sessões/Cache no Redis"]:::accepted
    ADR013["ADR-013<br/>Criptografia campo + CPF hash"]:::accepted
    ADR014["ADR-014<br/>Schema único + tenant_id"]:::accepted
    ADR015["ADR-015<br/>WhatsApp Cloud + Fallback SMS"]:::accepted

    ADR001 ---|relates to| ADR002
    ADR001 ---|relates to| ADR004
    ADR001 ---|relates to| ADR005
    ADR001 ---|relates to| ADR008
    ADR002 ---|relates to| ADR006
    ADR003 -->|depends on| ADR002
    ADR007 -->|depends on| ADR006
    ADR009 -->|depends on| ADR008
    ADR009 -->|depends on| ADR003
    ADR010 -->|supersedes| ADR004
    ADR010 ---|relates to| ADR006
    ADR011 -->|depends on| ADR010
    ADR011 ---|relates to| ADR012
    ADR012 -->|depends on| ADR006
    ADR012 -->|depends on| ADR010
    ADR014 -->|supersedes| ADR003
    ADR014 -->|depends on| ADR002
    ADR014 -->|depends on| ADR013
    ADR014 -->|amends| ADR009
    ADR015 -->|amends| ADR007

    classDef accepted fill:#e6f4ea,stroke:#1e7e34,color:#111
    classDef superseded fill:#f1f3f4,stroke:#5f6368,stroke-dasharray: 5 5,color:#333
```

## Candidatos avaliados que não viraram ADR (regra dos 3 Es)

A seleção acima aplicou a **regra dos 3 Es** — uma decisão só pede ADR quando é simultaneamente **Estrutural** (altera componentes, limites, integrações ou qualidades arquiteturais relevantes), **Evidente** (visível e relevante no código/arquitetura) e **Estável** (dura meses ou anos; não é teste com prazo, prova de conceito nem paliativo provisório). Os candidatos abaixo foram auditados no histórico e nos rastros e descartados de forma deliberada:

| Candidato avaliado | Evidências (commits / rastros) | Critério dos 3 Es que reprova | Justificativa |
|---|---|---|---|
| **PoC de busca de pacientes com Laravel Scout e Meilisearch** | `a08461f` e `0494bd3` (`2023-05-16`), `8629f57` (`2023-05-18`), revertidos em `a9de541`, `307e564` e `c99efbb` (`2023-06-06`); `contexto/slack/geral.md` (`2023-05-09`, `2023-05-24` e `2023-06-06`) | Falha em **Estável** | Foi enquadrada desde o primeiro registro como experimento com prazo definido (*"ok, mas é teste. duas semanas e a gente decide"*, Rafael em `2023-05-09`). Durou três semanas e foi integralmente revertida em `2023-06-06`; provas de conceito e testes temporários não constituem ADR em nenhum status. |
| **Troca de `php-cs-fixer` pelo `Laravel Pint`** | `d747518` (`2019-04-25`), `d179407` e `97ab0bf` (`2023-01-10`); `contexto/slack/geral.md` (`2023-01-10`) | Falha em **Estrutural** | Ferramenta de formatação de estilo de código em desenvolvimento (`pint.json`). Apesar do commit grande (~120 arquivos) e da conversa no Slack, não altera topologia, contratos, persistência nem comportamento em produção. |
| **Correção de fuso horário nos lembretes (3h adiantados)** | `81c9949` (`2022-11-08`); `contexto/slack/geral.md` (`2022-11-08`–`2022-11-09`) | Falha em **Estrutural** | Bugfix corretivo de uma regressão introduzida na unificação de schemas (`now()` em UTC do Postgres vs fuso local da clínica em PHP). Correções de defeito não constituem decisões arquiteturais. |
| **Ajuste de `timeout`, `tries` e `backoff` no job de lembretes** | `83763e2` (`2024-03-12`); `contexto/slack/arquitetura.md` (`2024-03-12`–`2024-03-13`) | Falha em **Estrutural** | Calibração operacional de parâmetros de resiliência (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`, `--timeout=60`) dentro da fila Redis já decidida em [ADR-006](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md). Não muda o mecanismo assíncrono nem os componentes do sistema. |
| **Upgrades de versões de Laravel, PHP, Postgres, Redis e versionamento do `composer.lock`** | `5f57d55` (`2019-12-10`), `2069974` (`2021-01-12`), `9cae2ef` (`2022-09-13`), `40d1dc9` (`2023-07-11`), `c83bd4a` (`2024-05-14`), `4e03756` (`2024-09-24`); `contexto/slack/arquitetura.md` (`2023-07-05`) | Falha em **Estrutural** | Manutenção evolutiva rotineira dentro da mesma stack (Laravel 5.8 → 10, PHP 7.4 → 8.2, Postgres → 16) e boa prática de reprodutibilidade de build (`composer.lock`), sem alteração de arquitetura nem de contratos externos. |
| **Envio síncrono de lembretes por e-mail via cron no MVP** | `2187466` (`2019-06-04`); `contexto/slack/arquitetura.md` (`2019-06-03`); `docs/ARQUITETURA.md` | Falha em **Estável** | Declarado explicitamente como provisório desde o nascimento (*"por enquanto síncrono mesmo, são 3 clínicas"*), durando apenas ~8 meses até ser substituído pela fila Redis em [ADR-006](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md), onde aparece como contexto histórico. |
| **Extração do serviço `App\Agenda\Disponibilidade`** | `e3b2252` (`2025-01-21`), `a09664a` (`2025-01-23`), `8cd4f7d` (`2025-02-18`) | Falha em **Estrutural** | Refatoração interna DRY (`refactor:`) para eliminar duplicação da lógica de horários livres entre painel web e API v1 dentro do mesmo monólito, sem alterar fronteiras de deploy, dados ou interfaces públicas. |
| **Eventos de domínio síncronos (`AgendamentoStatusAlterado`) e listeners internos** | `8aad4ed` (`2022-10-04`), `9c5c3ab` (`2022-10-06`), `3f24942` (`2023-11-14`) | Falha em **Estrutural** | Padrão tático intra-processo do Laravel (`EventServiceProvider`) com listeners síncronos locais (log de auditoria e marcação `avisado_em` na lista de espera), sem mensageria distribuída, alteração de topologia ou registro em rastros. |
| **Lock pessimista (`lockForUpdate`) e HTTP 409 na criação de agendamento via API** | `7be0a67` (`2021-04-06`) | Falha em **Estrutural** | Correção localizada (`fix(api):`) contra corrida em um único endpoint (`Api\V1\AgendamentoController::store`), nem sequer replicada no painel web — não representa estratégia sistêmica de concorrência. |
| **Troca de MinIO por `adobe/s3mock`, entrypoint automático, `horalis_test` e tags fixas no Compose** | `eff7ee9` (`2025-03-11`), `23ac85a` (`2025-07-08`), `5bedfc9` (`2025-10-14`), `989d7cc` (`2025-11-18`); `contexto/slack/arquitetura.md` (`2025-03-11`) | Falha em **Estrutural** | Ergonomia e reprodutibilidade exclusivas do ambiente local de desenvolvimento e testes (`docker-compose.yml`, `docker/entrypoint.sh`), preservando inalterado o contrato S3/Postgres da aplicação em produção. |
| **Remoção de `EmailCanal` e do container `mailhog` do Compose** | `5b4aca3` (`2023-12-05`), `9ca4b39` (`2024-06-11`) | Falha em **Estrutural** | Limpeza de código morto e serviço local de e-mail que ocorreu como consequência direta após a consolidação do WhatsApp + fallback SMS ([ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)). |
