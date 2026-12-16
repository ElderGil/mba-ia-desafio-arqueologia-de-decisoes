# ADR-005: Monitoramento de erros com Sentry

- **Status:** Accepted
- **Data:** 2019-09-10
- **Relações:**
  - relates to [ADR-001: Monólito PHP com Laravel e renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md)

## Contexto

Pouco mais de dois meses após o lançamento do MVP em produção (`2019-07-01`), o monólito Laravel passou a integrar o SDK oficial do Sentry (`sentry/sentry-laravel`) para captura centralizada de exceções não tratadas no `app/Exceptions/Handler.php`, conforme introduzido no commit `2bc64ae` (`2019-09-10`, mensagem apenas `"sentry"`). Antes disso, o repositório registrava apenas logs locais de aplicação (como a troca para log diário em `abd9fdd`, `2019-08-20`).

Não há nenhum registro em atas, e-mails ou canais do Slack de 2019 que documente o incidente disparador ou a discussão que levou à adoção do Sentry.

## Opções consideradas

- **Sentry (`sentry/sentry-laravel`)** — Escolhida. Integrada diretamente no `Handler` de exceções do Laravel, com configuração em `config/sentry.php` e ativação controlada por `SENTRY_LARAVEL_DSN`.
- **Outras opções (Needs Input):** **Needs Input** — nenhuma fonte registra se alternativas de monitoramento de erros ou APM (como Bugsnag, Rollbar, New Relic, Datadog ou centralização apenas de logs) foram avaliadas, nem os critérios que motivaram a escolha do Sentry.

## Decisão

Adotar o Sentry como ferramenta externa de monitoramento e agrupamento de exceções da aplicação Horalis, capturando falhas não tratadas a partir de `app/Exceptions/Handler.php` com configuração dedicada em `config/sentry.php`.

A decisão permaneceu ativa ao longo de toda a evolução do sistema, com atualização do SDK para a versão 4 em `4e03756` (`2024-09-24`) e configuração explícita em `.env.example` (`SENTRY_LARAVEL_DSN` e `SENTRY_TRACES_SAMPLE_RATE=0`).

## Consequências

### Positivas

- Permitiu detecção rápida e agrupamento de erros em produção: no incidente de `2022-04-12` (`docs/postmortems/2022-04-12-deploy-travado.md`), o Sentry alertou em dois minutos sobre o alto volume de `SQLSTATE[42703]` e permitiu identificar imediatamente a causa (`column "convenio" does not exist`) e confirmar o fim do incidente.
- Serviu de indicador de estabilidade após mudanças críticas, como na janela de unificação de schemas relatada em `2022-06-27` (`contexto/slack/arquitetura.md`).
- Evitou o esforço de manter infraestrutura própria de agregação de exceções.

### Negativas

- Introduz dependência de serviço SaaS externo para visibilidade de erros em produção.
- No estado atual do repositório, o uso efetivo restringe-se majoritariamente à captura de exceções (`SENTRY_TRACES_SAMPLE_RATE=0` em `.env.example`), sem evidência de rastreamento distribuído (tracing) ou métricas estruturadas habilitadas.

## Lacunas (Needs Input)

- **Needs Input:** Qual problema específico ou incidente motivou a introdução do Sentry em setembro de 2019, quais ferramentas alternativas foram avaliadas e se `SENTRY_TRACES_SAMPLE_RATE=0` reflete uma decisão intencional de produção (por custo/volume) ou apenas configuração padrão de desenvolvimento.

## Evidências

- **Commits:**
  - `2bc64ae` (`2019-09-10`) — instala `sentry/sentry-laravel`, cria `config/sentry.php`, adiciona `SENTRY_LARAVEL_DSN` ao `.env.example` e conecta a captura em `app/Exceptions/Handler.php`.
  - `d1d3c8e` (`2024-08-20`) — adiciona `SENTRY_TRACES_SAMPLE_RATE=0` ao `.env.example`.
  - `4e03756` (`2024-09-24`) — atualiza `sentry/sentry-laravel` para a versão 4 e atualiza `config/sentry.php`.
- **Arquivos no repositório:**
  - `composer.json`
  - `app/Exceptions/Handler.php`
  - `config/sentry.php`
  - `.env.example`
- **Rastros:**
  - `docs/postmortems/2022-04-12-deploy-travado.md` (Seções "Contexto da infraestrutura", "Linha do tempo", "O que funcionou" e "Ações")
  - `contexto/slack/arquitetura.md` (`2022-04-12` e `2022-06-27`)
  - `contexto/LEIA-ME.md` (nota sobre decisões que aparecem no histórico sem registro da discussão prévia)
