# ADR-012: Sessões e cache compartilhados no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-006: Fila Redis e worker dedicado para envio assíncrono de lembretes](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)
  - depends on [ADR-010: Migração para AWS com Load Balancer e serviços gerenciados](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)
  - relates to [ADR-011: Armazenamento de anexos no Amazon S3 com URL pré-assinada](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

No mesmo incidente de `2021-08-10` que afetou os anexos após a ativação da segunda instância da aplicação atrás do Load Balancer na AWS ([ADR-011](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)), clientes passaram a reclamar de deslogamentos aleatórios no painel web. Juliana Prado identificou que as sessões do Laravel ainda utilizavam o driver padrão em arquivo local (`storage/framework/sessions`): quando o balanceador roteava uma requisição subsequente para a outra instância, a sessão não existia naquele disco e o usuário perdia a autenticação.

A infraestrutura já contava com Redis gerenciado no AWS ElastiCache, introduzido originalmente para as filas de lembretes ([ADR-006](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)) e migrado para a AWS em junho de 2021 ([ADR-010](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)).

## Opções consideradas

- **Armazenar sessões (e cache) no Redis já existente no ElastiCache** — Escolhida. Rafael decidiu alterar `SESSION_DRIVER=redis` aproveitando a conexão Redis já provisionada na infraestrutura, evitando subir novo componente. No commit de implementação (`4e96d46`), `CACHE_DRIVER` também foi alterado de `file` para `redis`.
- **Outras opções (Needs Input):** **Needs Input** — nenhuma fonte registra se alternativas como *sticky sessions* no Load Balancer, driver `database` no PostgreSQL ou driver `cookie` para sessões foram consideradas ou discutidas.

## Decisão

Substituir o armazenamento local em disco (`file`) por **Redis** como backend compartilhado para sessões web (`SESSION_DRIVER=redis`) e cache da aplicação (`CACHE_DRIVER=redis`), permitindo que qualquer instância da aplicação atrás do Load Balancer atenda qualquer requisição autenticada de forma stateless e compartilhe locks de cache (como `withoutOverlapping()` e `Cache::add` do enfileiramento de lembretes).

Com essa mudança e a migração dos anexos para o S3 ([ADR-011](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)), as duas instâncias da aplicação voltaram a operar em paralelo atrás do balanceador em `2021-08-18`.

## Consequências

### Positivas

- Eliminou os deslogamentos intermitentes em ambiente com múltiplas instâncias sem exigir *sticky sessions* no balanceador de carga.
- Reaproveitou o ElastiCache Redis já operacional, evitando introduzir outro serviço ou aumentar carga de leitura/escrita no PostgreSQL.
- Passou a compartilhar o cache entre instâncias e processos (`app`, `worker`, `scheduler`), condição necessária para que travas de cache (`Cache::add` em `EnfileirarLembretes` e `withoutOverlapping`) operem sobre estado compartilhado.

### Negativas

- Concentrou três responsabilidades no mesmo serviço Redis (filas e travas de lock na conexão `default` / DB `0`; cache e sessões web via store `redis` na conexão `cache` / DB `1`), elevando o impacto de uma eventual indisponibilidade ou perda de memória do Redis (além de derrubar filas, desloga todos os usuários ativos do painel).

## Divergências entre fontes

- **Escopo da alteração (`contexto/slack/arquitetura.md` vs commit `4e96d46`):** Na conversa de `2021-08-10` em `#arquitetura`, Rafael mencionou apenas a troca de sessão (`"sessão é só SESSION_DRIVER=redis"`). Já o commit `4e96d46` (`2021-08-17`, `"feat: sessões no redis"`) alterou tanto `SESSION_DRIVER` quanto `CACHE_DRIVER` de `file` para `redis` em `.env.example`, `config/session.php` e `config/cache.php`. Adota-se o código do commit `4e96d46` / `HEAD` como registro exato do escopo aplicado.

## Lacunas (Needs Input)

- **Needs Input:** Quais alternativas de gerenciamento de sessão em múltiplas instâncias foram avaliadas (se alguma foi) e o motivo explícito para alterar `CACHE_DRIVER` para `redis` no mesmo commit `4e96d46` sem registro na conversa do Slack.

## Evidências

- **Commits:**
  - `4e96d46` (`2021-08-17`) — altera `SESSION_DRIVER` e `CACHE_DRIVER` de `file` para `redis` em `.env.example`, `config/session.php` e `config/cache.php`.
- **Arquivos no repositório:**
  - `config/session.php`
  - `config/cache.php`
  - `config/database.php`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-08-10` e `2021-08-18`)
  - `docs/ARQUITETURA.md` (Seção "Autenticação", retratando o uso anterior em `storage/framework/sessions`)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (confirma ElastiCache Redis para fila e sessões)
