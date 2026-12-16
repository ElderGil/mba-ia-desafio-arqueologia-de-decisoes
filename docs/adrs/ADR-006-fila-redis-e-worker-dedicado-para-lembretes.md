# ADR-006: Fila Redis e worker dedicado para envio assíncrono de lembretes

- **Status:** Accepted
- **Data:** 2020-02-12
- **Relações:**
  - relates to [ADR-002: PostgreSQL como banco de dados relacional](ADR-002-postgresql-como-banco-relacional.md)
  - relates to [ADR-010: Migração para AWS com Load Balancer e serviços gerenciados](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)

## Contexto

No MVP de junho de 2019 (`2187466`), os lembretes de consulta eram enviados de forma síncrona pelo comando `lembretes:enviar`, disparado pelo cron a cada 10 minutos, abrindo uma conexão SMTP por e-mail — uma escolha assumida como provisória para as 3 clínicas iniciais (*"por enquanto síncrono mesmo, são 3 clínicas"*, `contexto/slack/arquitetura.md`, `2019-06-03`).

Em `2020-02-11`, com o crescimento do número de clínicas e lentidão do SMTP da VPS no período da tarde, a execução das 18h levou 14 minutos. Como o cron disparava uma nova execução a cada 10 minutos, duas instâncias do comando rodaram sobrepostas, selecionaram os mesmos agendamentos e enviaram lembretes duplicados (duas ou três vezes) a pacientes, gerando reclamações da Clínica Movimento.

## Opções consideradas

1. **Apenas `withoutOverlapping()` no agendador mantendo envio síncrono** — Descartada. Juliana apontou que isso impediria a sobreposição apenas pulando execuções seguintes, o que atrasaria os lembretes sem resolver o tempo de execução do envio síncrono.
2. **Fila do Laravel com driver `database` (tabela `jobs` no PostgreSQL)** — Descartada. Embora não exigisse subir novo serviço, Rafael descartou porque o worker faria polling e locks constantes na tabela `jobs`, sobrecarregando o PostgreSQL (que já ficava apertado na VPS à tarde), além da ambiguidade sobre em qual schema a tabela `jobs` ficaria no modelo multi-schema então vigente.
3. **Fila gerenciada Amazon SQS** — Descartada à época. Juliana e Rafael descartaram porque a Horalis ainda rodava em VPS única e não utilizava AWS naquele momento (*"não vou abrir conta na aws só pra ter fila"*).
4. **Fila do Laravel com Redis e contêiner de worker dedicado (`notificacoes`)** — Escolhida. Redis foi considerado leve para subir na infraestrutura existente, permitia desacoplar seleção de envio, separar a fila `notificacoes` da `default` e usar trava em cache para evitar duplicação caso o worker atrasasse.

## Decisão

Desacoplar a seleção de lembretes do envio propriamente dito adotando o Redis como broker de filas do Laravel e um processo/contêiner `worker` dedicado:

- renomear o comando agendado de `lembretes:enviar` para `lembretes:enfileirar`, protegido por `withoutOverlapping()` no `app/Console/Kernel.php` e por trava de deduplicação em cache por agendamento (`Cache::add("lembretes:enfileirado:{$id}", true, now()->addHour())`, commit `8142e75`);
- encapsular o envio no job `EnviarLembreteAgendamento` despachado para a fila dedicada `notificacoes` (`app/Jobs/EnviarLembreteAgendamento.php`);
- persistir falhas definitivas na tabela `failed_jobs` (`6252025`) para inspeção e reprocessamento (`queue:retry`).

Posteriormente, após instabilidade da Twilio em `2024-03-12` (`83763e2`), os parâmetros operacionais do job e do worker foram calibrados para `$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]`, worker com `--tries=3 --timeout=60` e `retry_after = 90` no Redis.

## Consequências

### Positivas

- Reduziu o tempo do comando agendado de ~14 minutos para cerca de 3 segundos (`contexto/slack/arquitetura.md`, `2020-02-17`), eliminando a sobreposição e as reclamações de lembretes duplicados.
- Criou a base de processamento assíncrono que permitiu plugar provedores externos sujeitos a latência e falhas (SMS Twilio em [ADR-007](ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md) e WhatsApp em [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)) e reprocessar jobs falhos com `queue:retry` após incidentes (como no deploy de `2022-04-12`).
- Introduziu o Redis na arquitetura, posteriormente reaproveitado no ElastiCache para sessões e cache compartilhados ([ADR-012](ADR-012-sessoes-e-cache-compartilhados-no-redis.md)).

### Negativas

- Adicionou dois novos componentes operacionais para monitorar e manter: o serviço Redis e o processo/contêiner `worker` (inicialmente gerenciado com Supervisor na VPS e depois como contêiner dedicado na AWS).
- Exige coordenação cuidadosa entre `$timeout` do job, `--timeout` do worker e `retry_after` da conexão Redis para evitar que o worker encerre jobs em voo e cause reenvios duplicados, problema ocorrido em `2024-03-12`.

## Divergências entre fontes

- **Payload de tenant no job após a unificação de 2022 (`ata 2022-05-20` vs `827b1b7`):** A ata `contexto/atas/2022-05-20-reuniao-tenancy.md` registrou que, após a unificação do banco, *"os jobs carregam o `tenant_id` no payload"*. No entanto, no commit `827b1b7` (`2022-06-28`), Rafael removeu `$tenantId` do construtor de `EnviarLembreteAgendamento`, mantendo apenas `$agendamentoId` e carregando o tenant via relacionamento (`Agendamento::with(['paciente', 'profissional', 'servico', 'tenant'])->find($this->agendamentoId)`). Adota-se o código em `HEAD` como fato da implementação, registrando o desvio em relação ao desenho discutido na ata.

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte explica a escolha do cliente PHP `predis/predis` (`2fb26b9`, `REDIS_CLIENT=predis`) em vez da extensão nativa `phpredis`, nem se SQS voltou a ser cogitado após a migração para a AWS em junho de 2021 (conforme Rafael havia cogitado rever em `2020-02-12`).

## Evidências

- **Commits:**
  - `2187466` (`2019-06-04`) — implementação síncrona inicial (`lembretes:enviar`) substituída por esta decisão.
  - `e4cf1d5` (`2020-02-12`) — adiciona Redis e serviço `worker` no `docker-compose.yml` e Supervisor na VPS.
  - `2fb26b9` (`2020-02-13`) — cria `app/Jobs/EnviarLembreteAgendamento.php` e adiciona `predis/predis`.
  - `d79772d` (`2020-02-17`) — substitui `EnviarLembretes` por `EnfileirarLembretes` (`lembretes:enfileirar`) com `withoutOverlapping()`.
  - `6252025` (`2020-02-19`) — adiciona migration da tabela `failed_jobs`.
  - `8142e75` (`2020-02-27`) — adiciona lock em cache (`Cache::add`) para evitar duplicidade na fila.
  - `827b1b7` (`2022-06-28`) — adapta `EnfileirarLembretes` e `EnviarLembreteAgendamento` para o schema único (sem `$tenantId` no payload).
  - `83763e2` (`2024-03-12`) — calibra timeout, tentativas e backoff do job e do worker.
- **Arquivos no repositório:**
  - `app/Console/Commands/EnfileirarLembretes.php`
  - `app/Console/Kernel.php`
  - `app/Jobs/EnviarLembreteAgendamento.php`
  - `config/queue.php`
  - `docker-compose.yml`
  - `database/migrations/2019_08_19_000000_create_failed_jobs_table.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2019-06-03`, `2020-02-11` a `2020-02-18`, `2024-03-12` e `2024-03-13`)
  - `docs/postmortems/2022-04-12-deploy-travado.md` (reprocessamento com `queue:retry`)
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (menção ao payload de jobs)
