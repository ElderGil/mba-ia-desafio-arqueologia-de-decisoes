# ADR-004: Hospedagem inicial em VPS única

- **Status:** Superseded
- **Data:** 2019-04-02
- **Relações:**
  - relates to [ADR-001: Monólito PHP com Laravel e renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md)
  - superseded by [ADR-010: Migração para AWS com Load Balancer e serviços gerenciados](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)

## Contexto

Na abertura do projeto em abril de 2019, a Horalis tinha um time técnico de duas pessoas e precisava colocar o MVP no ar em três meses para três clínicas parceiras. A ata do kickoff técnico de `2019-04-02` registra que a hospedagem ficaria em uma única VPS já contratada pelo CTO Rafael Lima, sob sua responsabilidade de operação e backups, usando também o SMTP do próprio provedor da VPS.

## Opções consideradas

- **VPS única concentrando todos os serviços** — Escolhida. Reuniu nginx, PHP-FPM (Laravel), PostgreSQL, cron, armazenamento local de anexos (disco `anexos` em `config/filesystems.php`, introduzido em `33e9bfb`), sessões em arquivo (`storage/framework/sessions`) e, a partir de fevereiro de 2020, Redis e worker sob Supervisor.
- **Outras opções (Needs Input):** **Needs Input** — nenhuma fonte registra se alternativas de hospedagem (como provedores cloud gerenciados/AWS, PaaS ou separação entre servidor de aplicação e servidor de banco) foram avaliadas em abril de 2019 nem os critérios exatos da escolha da VPS única.

## Decisão

Executar todo o ambiente de produção da Horalis em uma única VPS, com deploy automatizado por script SSH (`scripts/deploy.sh`), tarefas agendadas via `crontab` do servidor (`scripts/crontab`) e, posteriormente, gerenciamento do processo de fila via Supervisor (`scripts/supervisor/horalis-worker.conf`).

Essa topologia vigorou por pouco mais de dois anos, sendo encerrada com a migração para a AWS em junho de 2021 ([ADR-010](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)) e o desligamento programado da VPS em `2021-06-30`.

## Consequências

### Positivas

- Permitiu operar a infraestrutura inicial com baixa complexidade operacional para um único responsável (o CTO) durante a fase de MVP e primeiras dezenas de clínicas.
- Possibilitou armazenar anexos e sessões no disco local do servidor sem problemas enquanto existiu apenas uma instância da aplicação.

### Negativas

- Criou ponto único de falha e disputa direta de recursos (CPU, memória e disco) entre aplicação, banco PostgreSQL, Redis, backups e envio de e-mails — evidenciado em `2020-02-11` (SMTP lento de tarde e Postgres apertado na VPS) e `2020-05-06` (disco da VPS em 85% por dumps antigos de backup).
- Impedia escalar horizontalmente a aplicação sem antes externalizar estado local (sessões e anexos), problema que veio à tona logo após a migração para a AWS quando a segunda instância foi ativada em agosto de 2021 ([ADR-011](ADR-011-armazenamento-de-anexos-no-s3-com-url-pre-assinada.md) e [ADR-012](ADR-012-sessoes-e-cache-compartilhados-no-redis.md)).

## Lacunas (Needs Input)

- **Needs Input:** Por que a VPS única foi escolhida em abril de 2019 (por exemplo, custo inicial ou simplicidade) e quais alternativas de infraestrutura chegaram a ser consideradas.

## Evidências

- **Commits:**
  - `48fa4b5` (`2019-06-25`) — adiciona `scripts/deploy.sh` e `scripts/crontab` para operação na VPS.
  - `e4cf1d5` (`2020-02-12`) — adiciona `scripts/supervisor/horalis-worker.conf` e integra reinício do worker no `scripts/deploy.sh`.
  - `cad4e26` (`2021-06-08`) — remove `scripts/deploy.sh`, `scripts/crontab` e `scripts/supervisor/horalis-worker.conf` após a saída da VPS.
- **Arquivos no repositório:**
  - `scripts/deploy.sh` (criado em `48fa4b5`, removido em `cad4e26`)
  - `scripts/crontab` (criado em `48fa4b5`, removido em `cad4e26`)
  - `scripts/supervisor/horalis-worker.conf` (criado em `e4cf1d5`, removido em `cad4e26`)
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (Seção 2)
  - `docs/ARQUITETURA.md` (Seção "Infraestrutura")
  - `contexto/slack/arquitetura.md` (`2020-02-11`, `2020-02-12`, `2020-05-06` e `2021-06-07`)
