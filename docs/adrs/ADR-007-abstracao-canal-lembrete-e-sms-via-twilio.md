# ADR-007: Adoção de SMS via Twilio com abstração de canal (CanalLembrete)

- **Status:** Accepted
- **Data:** 2020-03-10
- **Relações:**
  - depends on [ADR-006: Fila Redis e worker dedicado para envio assíncrono de lembretes](ADR-006-fila-redis-e-worker-dedicado-para-lembretes.md)
  - amended by [ADR-015: WhatsApp Cloud API direta como canal principal com fallback para SMS](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)

## Contexto

Em `2020-03-10`, a CEO Helena Duarte relatou no canal `#arquitetura` que conversou com seis clínicas naquela semana e todas reportaram o mesmo problema: pacientes não liam e-mail. Na Odonto Vila Mariana, a taxa de faltas havia subido para 22% em fevereiro de 2020. As clínicas pediam envio por SMS e muitas também mencionavam WhatsApp. Ao mesmo tempo, o job `EnviarLembreteAgendamento` ainda estava acoplado diretamente ao envio de e-mail (`LembreteConsulta`).

## Opções consideradas

1. **Continuar apenas no e-mail melhorando texto e frequência (ex.: 24h e 2h antes)** — Descartada. Proposta por Marcos Teixeira, mas descartada por Helena e Rafael porque o problema não era horário ou redação, e sim o fato de o paciente não abrir e-mail.
2. **Adotar WhatsApp oficial imediatamente** — Descartada naquele momento. Juliana Prado apontou que a integração oficial de WhatsApp em 2020 era burocrática, enquanto SMS poderia ser entregue rapidamente. Helena pediu que a arquitetura já ficasse preparada para receber WhatsApp no futuro.
3. **Abstrair o envio atrás da interface `CanalLembrete` e integrar SMS via Twilio (canal global via `.env`)** — Escolhida. Rafael definiu o contrato `CanalLembrete` para desacoplar o job do provedor, converteu e-mail em uma implementação (`EmailCanal`), plugou Twilio como nova implementação (`SmsTwilio`) pela simplicidade da API e disponibilidade de número brasileiro, e manteve seleção global via `.env` (`LEMBRETES_CANAL`) em vez de configuração por clínica para preservar simplicidade.

## Decisão

Desacoplar o envio de lembretes por meio da interface `App\Lembretes\CanalLembrete`, injetada no job `EnviarLembreteAgendamento` via container do Laravel (`AppServiceProvider`), e adotar o **SMS via API HTTP da Twilio** (`App\Lembretes\Canais\SmsTwilio`) como novo canal de entrega em produção, mantendo configuração de canal e credenciais via `.env` e `config/lembretes.php` (além do `LogCanal` adicionado em `8e6ba6a` para desenvolvimento local).

Em setembro de 2023, esta decisão foi emendada pela [ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md), que aproveitou a interface `CanalLembrete` e o provedor `SmsTwilio` para compor uma cadeia com fallback (`CanalComFallback`), promovendo o WhatsApp Cloud API a canal principal e mantendo o SMS da Twilio como fallback. O antigo `EmailCanal` acabou removido em `5b4aca3` (`2023-12-05`).

## Consequências

### Positivas

- Permitiu ativar lembretes por SMS em menos de uma semana (`2020-03-16` nas três clínicas parceiras), atacando o problema de não leitura de e-mails.
- A abstração `CanalLembrete` provou seu valor três anos depois: em setembro de 2023, o WhatsApp entrou como mais uma implementação do contrato quase sem alterações no job (`contexto/slack/geral.md`, `2023-09-12`: *"a interface de 2020 se pagou"*).
- Facilitou testes e ambiente local com `LogCanal` (`8e6ba6a`) e testes automatizados dos canais (`4c4d6a8`).

### Negativas

- Introduziu custo variável por mensagem enviada e dependência de provedor externo (Twilio), sujeito a instabilidades de rede/timeout (como a ocorrida em `2024-03-12`, `#arquitetura`).
- Exigiu normalização de números de telefone para o padrão E.164 (bug corrigido em `13eb367`, `2020-09-09`, criando `app/Lembretes/Telefone.php`).
- A escolha de um canal único configurado no `.env` não permitia personalização por clínica nem fallback automático até a introdução do `CanalComFallback` em 2023 ([ADR-015](ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)).

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte informa se outros provedores de SMS além da Twilio (como AWS SNS, Zenvia ou Vonage) foram comparados em custo ou entrega no Brasil antes da escolha da Twilio.

## Evidências

- **Commits:**
  - `850b301` (`2020-03-10`) — cria `app/Lembretes/CanalLembrete.php` e `app/Lembretes/Canais/EmailCanal.php`, desacoplando `EnviarLembreteAgendamento`.
  - `8aad430` (`2020-03-12`) — implementa `app/Lembretes/Canais/SmsTwilio.php`.
  - `ecca671` (`2020-03-16`) — cria `config/lembretes.php` e configura variáveis da Twilio no `.env.example`.
  - `8e6ba6a` (`2020-07-08`) — adiciona `app/Lembretes/Canais/LogCanal.php` para desenvolvimento.
  - `13eb367` (`2020-09-09`) — adiciona `app/Lembretes/Telefone.php` para normalização E.164 no SMS.
  - `5b4aca3` (`2023-12-05`) — remove `app/Lembretes/Canais/EmailCanal.php`.
- **Arquivos no repositório:**
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/Canais/SmsTwilio.php`
  - `app/Lembretes/Canais/LogCanal.php`
  - `app/Lembretes/Telefone.php`
  - `app/Lembretes/Canais/EmailCanal.php` (criado em `850b301`, removido em `5b4aca3`)
  - `config/lembretes.php`
  - `app/Providers/AppServiceProvider.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2020-03-10`, `2020-03-11`, `2020-03-16` e `2024-03-12`)
  - `contexto/slack/geral.md` (`2023-09-12`)
