# ADR-001: Monólito PHP com Laravel e renderização server-side em Blade

- **Status:** Accepted
- **Data:** 2019-04-01
- **Relações:**
  - relates to [ADR-002: PostgreSQL como banco de dados relacional](ADR-002-postgresql-como-banco-relacional.md)
  - relates to [ADR-004: Hospedagem inicial em VPS única](ADR-004-hospedagem-inicial-em-vps-unica.md)
  - relates to [ADR-005: Monitoramento de erros com Sentry](ADR-005-monitoramento-de-erros-com-sentry.md)
  - relates to [ADR-008: API REST versionada na URL dentro do monólito](ADR-008-api-rest-versionada-na-url-no-monolito.md)

## Contexto

Em abril de 2019, a Horalis firmou o escopo do MVP com três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar), com prazo inegociável de três meses para entrada em produção no início de julho de 2019, quando a primeira mensalidade passaria a vigorar. A equipe técnica era composta por apenas duas pessoas (Rafael Lima e Juliana Prado), ambas com domínio prévio de PHP e Laravel. As telas previstas para o MVP consistiam basicamente em formulários e listagens (agenda por profissional, bloqueios, cadastro de pacientes, marcação/cancelamento e relatórios simples), sem necessidade de interface altamente dinâmica no cliente.

## Opções consideradas

1. **Monólito em PHP com Laravel e views renderizadas no servidor em Blade (sem front-end separado)** — Escolhida. Aproveitava a experiência prévia da equipe em PHP/Laravel, eliminava a necessidade de manter dois projetos distintos (API + SPA) e atendia com folga a telas baseadas em formulários e listagens dentro do prazo de três meses.
2. **Back-end em Node.js com SPA em React** — Descartada. Ninguém da equipe tinha experiência real com essa combinação, e o prazo de três meses do MVP não comportava a curva de aprendizado nem o custo operacional de manter dois projetos separados. Rafael registrou na ata que a opção poderia ser revista no futuro caso surgisse um app ou front-end mais rico.

## Decisão

Construir a Horalis como um monólito em PHP com o framework Laravel, com o painel web renderizado no servidor em templates Blade e estilização em CSS puro (`public/css/painel.css`), removendo o scaffolding de front-end JavaScript/Vue/Laravel Mix do skeleton inicial (`package.json`, `webpack.mix.js`, `resources/js/` e `resources/sass/`).

Nos anos seguintes, a decisão permaneceu vigente mesmo com a adição da API para o aplicativo mobile em 2021 (construída dentro do mesmo monólito em `routes/api.php`, ver [ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)) e o crescimento até 900 clínicas ativas em fevereiro de 2025.

## Consequências

### Positivas

- Permitiu entregar o MVP no prazo de três meses (em produção em `2019-07-01` para as três clínicas parceiras) com uma equipe de duas pessoas.
- Eliminou pipeline de build de front-end JavaScript (`npm`/Webpack/Mix), simplificando o ambiente de desenvolvimento, o Dockerfile e o deploy.
- Facilitou evoluções ao longo de seis anos (upgrades de Laravel 5.8 até 10 e PHP até 8.2, adição da API v1 no mesmo código-base e compartilhamento de regras de domínio como `App\Agenda\Disponibilidade`).

### Negativas

- Interações mais ricas no painel web ficam limitadas ao ciclo tradicional de requisição/resposta HTML do servidor e pequenos trechos pontuais no navegador.
- Todo o código (painel web, API do paciente, jobs assíncronos e comandos agendados) compartilha a mesma base de código, dependências e ciclo de deploy.

## Divergências entre fontes

1. **Cronologia entre commits iniciais e ata do kickoff:** Os commits `c5c258b` (`2019-04-01`, *"projeto inicial (laravel 5.8)"*) e `92b00f0` (`2019-04-01`, *"remove frontend do skeleton, vamos de blade puro"*) precedem em um dia a reunião registrada em `contexto/atas/2019-04-02-kickoff-tecnico.md` (`2019-04-02`), cujo item de próximos passos ainda lista *"criar repositório, projeto Laravel e ambiente na VPS até 05/04"*. Adota-se `2019-04-01` como data da decisão porque `c5c258b` e `92b00f0` provam que a escolha por Laravel + Blade puro já estava tomada e implementada nesse dia; a ata de `2019-04-02` confirma e registra as motivações e alternativas descartadas junto à CEO e à desenvolvedora.
2. **Previsão de microsserviço em `docs/ARQUITETURA.md` (2019) vs evolução real no código:** A seção *"Próximos passos"* de `docs/ARQUITETURA.md` (`2019-07-03`) previa *"Separar a agenda num microsserviço em 2020, quando o número de clínicas justificar"*. O histórico do git até 2025 prova que essa separação nunca ocorreu; em janeiro/fevereiro de 2025 (`e3b2252`, `8cd4f7d`), a lógica de agenda foi consolidada internamente em `app/Agenda/Disponibilidade.php` dentro do mesmo monólito. Adota-se o código e o histórico do git como fonte de verdade do estado real.

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte registra por que a extração da agenda para um microsserviço prevista para 2020 em `docs/ARQUITETURA.md` foi abandonada ou postergada indefinidamente (mesmo com a plataforma chegando a 900 clínicas ativas em `2025-02-03`).

## Evidências

- **Commits:**
  - `c5c258b` (`2019-04-01`) — criação do projeto inicial em Laravel 5.8.
  - `92b00f0` (`2019-04-01`) — remoção do front-end Vue/Mix do skeleton em favor de Blade puro.
  - `5a498bb` (`2019-04-04`) — layout base do painel em Blade e CSS puro.
  - `fd9a487` (`2019-06-14`) e `dd800dc` (`2019-07-03`) — documentação inicial da arquitetura.
  - `e3b2252` (`2025-01-21`) e `8cd4f7d` (`2025-02-18`) — consolidação interna da agenda em serviço no monólito.
- **Arquivos no repositório:**
  - `composer.json`
  - `routes/web.php`
  - `resources/views/layouts/painel.blade.php`
  - `public/css/painel.css`
  - `package.json` (presente em `c5c258b` e removido em `92b00f0`)
  - `webpack.mix.js` (presente em `c5c258b` e removido em `92b00f0`)
- **Rastros:**
  - `contexto/atas/2019-04-02-kickoff-tecnico.md` (Seções 1 e 2)
  - `docs/ARQUITETURA.md` (Seções "Visão geral" e "Próximos passos")
  - `contexto/slack/arquitetura.md` (`2019-07-01` e `2021-02-17`)
  - `contexto/slack/geral.md` (`2025-02-03`)
