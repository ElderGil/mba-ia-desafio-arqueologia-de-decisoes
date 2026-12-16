# ADR-010: Migração para AWS com Load Balancer e serviços gerenciados

- **Status:** Accepted
- **Data:** 2021-06-07
- **Relações:**
  - supersedes [ADR-004: Hospedagem inicial em VPS única](ADR-004-hospedagem-inicial-em-vps-unica.md)
  - relates to [ADR-006: Fila Redis e worker dedicado para envio assíncrono de lembretes](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)

## Contexto

Entre abril de 2019 e maio de 2021, a Horalis rodou toda a sua infraestrutura em uma única VPS ([ADR-004](ADR-004-hospedagem-inicial-em-vps-unica.md)). Nos meses anteriores à migração, o histórico já registrava sinais de limite operacional na VPS (banco apertado à tarde em `2020-02-11` e disco em 85% em `2020-05-06`). Em maio–junho de 2021, a aplicação foi preparada para rodar atrás de balanceador de carga com logs em `stderr` (`69b2887`), os scripts da VPS foram removidos (`cad4e26`), o agendador passou a rodar em contêiner próprio (`d93c79b`) e foi criada uma rota de health check (`3f8c39d`).

Em `2021-06-07`, ao apresentar o engenheiro de infraestrutura Thiago Fonseca no canal `#arquitetura`, Rafael Lima registrou retroativamente que a migração da VPS para a AWS já havia sido concluída na sexta-feira anterior, com desligamento da VPS marcado para `2021-06-30`. Não há registro prévio da discussão que originou a mudança.

## Opções consideradas

- **Migração para AWS com serviços gerenciados (RDS PostgreSQL, ElastiCache Redis), Load Balancer e contêineres separados (`app`, `worker`, `scheduler`)** — Escolhida. Confirmada no anúncio de `2021-06-07` e detalhada posteriormente no postmortem de `2022-04-12` (RDS, ElastiCache, duas instâncias da aplicação atrás de balanceador, contêiner de worker e pipeline de deploy).
- **Outras opções (Needs Input):** **Needs Input** — nenhuma fonte registra se alternativas (como upgrade vertical da VPS, outro provedor de nuvem como GCP/Azure/DigitalOcean, PaaS ou diferentes serviços de computação dentro da própria AWS como EC2 vs ECS/Fargate) foram avaliadas.

## Decisão

Descontinuar a hospedagem em VPS única ([ADR-004](ADR-004-hospedagem-inicial-em-vps-unica.md)) e migrar a produção da Horalis para a **AWS** em arquitetura distribuída de serviços gerenciados e contêineres:

- banco de dados relacional em **Amazon RDS (PostgreSQL)**;
- fila e cache/sessões em **Amazon ElastiCache (Redis)**;
- aplicação Laravel atrás de um **Load Balancer** (com suporte a múltiplas instâncias, `TrustProxies`, `LOG_CHANNEL=stderr` e endpoint `GET /health`);
- processos de background desacoplados em contêineres dedicados (`worker` e `scheduler` com `php artisan schedule:work`), eliminando `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.

## Consequências

### Positivas

- Separou computação, banco de dados (RDS) e fila/cache (ElastiCache) em recursos gerenciados independentes, eliminando a disputa por disco/CPU numa única máquina.
- Permitiu escalar horizontalmente a aplicação com múltiplas instâncias atrás do balanceador (ativado efetivamente em agosto de 2021) e automatizar o deploy via pipeline.
- Deu base para adoção nativa de outros serviços da AWS, como o Amazon S3 com IAM role para anexos ([ADR-011](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md)).

### Negativas

- Expôs imediatamente o acoplamento a estado local herdado da VPS (anexos em disco e sessões em arquivo), provocando erro 404 em exames e deslogamentos quando a segunda instância foi ligada em `2021-08-09` (resolvidos em [ADR-011](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md) e [ADR-012](ADR-012-sessoes-e-cache-compartilhados-no-redis.md)).
- Introduziu custo recorrente de nuvem gerenciada (tema discutido posteriormente em `2022-05-20` e `2023-10-17` quanto ao porte da instância RDS) e dependência de pipeline/infraestrutura externa ao repositório da aplicação.

## Lacunas (Needs Input)

- **Needs Input:** Por que a AWS foi escolhida (motivadores de negócio, escala ou disponibilidade), quais alternativas de hospedagem ou orquestração foram comparadas, e qual serviço específico da AWS executa os contêineres em produção (ECS, EKS, EC2 com Docker ou outro) — os manifestos de IaC e a pipeline de deploy não estão neste repositório.

## Evidências

- **Commits:**
  - `69b2887` (`2021-05-11`) — configura `TrustProxies::$proxies = '*'` e `LOG_CHANNEL=stderr` para rodar atrás de load balancer.
  - `cad4e26` (`2021-06-08`) — remove `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf`.
  - `d93c79b` (`2021-06-15`) — adiciona o contêiner dedicado `scheduler` (`php artisan schedule:work`) ao `docker-compose.yml`.
  - `3f8c39d` (`2021-06-22`) — adiciona a rota `GET /health` em `routes/web.php` e `tests/Feature/HealthTest.php`.
- **Arquivos no repositório:**
  - `app/Http/Middleware/TrustProxies.php`
  - `.env.example`
  - `docker-compose.yml`
  - `routes/web.php`
  - `tests/Feature/HealthTest.php`
  - `scripts/deploy.sh` (removido em `cad4e26`)
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-06-07` e `2021-08-10`)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (Seção "Contexto da infraestrutura")
  - `contexto/LEIA-ME.md` (observação sobre decisões que aparecem apenas depois de tomadas)
