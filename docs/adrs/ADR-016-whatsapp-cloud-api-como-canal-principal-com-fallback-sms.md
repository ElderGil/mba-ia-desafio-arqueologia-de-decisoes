# ADR-016: WhatsApp Cloud API direta como canal principal com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Relações:**
  - amends [ADR-007: Abstração CanalLembrete e adoção de SMS via Twilio](ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md)

## Contexto

Embora a migração de e-mail para SMS via Twilio em 2020 ([ADR-007](ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md)) tivesse atacado a baixa abertura de e-mails, o canal SMS continuava caro por mensagem e apresentava taxa de leitura muito inferior à do WhatsApp, mantendo o índice de faltas em 18% nas clínicas acompanhadas. Em julho e agosto de 2023, a Horalis conduziu um piloto de envio de lembretes pelo WhatsApp em 40 clínicas, no qual as faltas caíram de **18% para 11%** (`contexto/slack/geral.md`, `2023-09-12`).

Com os números do piloto validados, a equipe ativou o WhatsApp como canal principal de lembretes para todas as clínicas em `2023-09-12`, preservando o SMS como alternativa de contingência e exigindo aceite explícito do paciente (`aceita_whatsapp`).

## Opções consideradas

1. **Permanecer apenas com SMS (Twilio)** — Descartada. Apresentava custo elevado por mensagem e menor engajamento dos pacientes (18% de faltas contra 11% no piloto com WhatsApp).
2. **Integrar WhatsApp por meio de um BSP (Business Solution Provider)** — Descartada. Juliana Prado relatou que a equipe analisou dois BSPs e os descartou por dois motivos: (a) cobram taxa por mensagem acima do que a própria Meta já cobra; e (b) introduzem mais um intermediário terceirizado armazenando dados pessoais de pacientes (risco adicional sob a LGPD).
3. **Integração direta com a WhatsApp Cloud API da Meta como canal principal, com opt-in e fallback automático para SMS (Twilio)** — Escolhida. Aproveitou a interface `CanalLembrete` criada em 2020 ([ADR-007](ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md)), exigiu apenas aprovação de template no gerenciador da Meta e uma chamada HTTP direta por lembrete, respeitando o opt-in `aceita_whatsapp` e caindo automaticamente para SMS se não houver aceite ou em caso de falha.

## Decisão

Emendar o mecanismo de canais de lembrete ([ADR-007](ADR-007-abstracao-canal-lembrete-e-sms-via-twilio.md)) para operar com **cadeia ordenada de canais (`CanalComFallback`)**, promovendo o **WhatsApp via Meta Cloud API direta** a canal principal e mantendo o **SMS via Twilio** como fallback:

- implementar `App\Lembretes\Canais\WhatsAppCloud` (`174d1ba`), enviando mensagens de template (`lembrete_consulta`, `pt_BR`) diretamente para `https://graph.facebook.com/{versao_api}/{phone_number_id}/messages`;
- adicionar flag booleana `pacientes.aceita_whatsapp` (`e1dc55f`) no cadastro do paciente e método `aceita(Paciente): bool` na interface `CanalLembrete`;
- introduzir `App\Lembretes\CanalComFallback` e `App\Lembretes\FabricaDeCanais` (`16d93d2`), configurados em `config/lembretes.php` com `'canais' => ['whatsapp', 'sms']`, tentando WhatsApp quando o paciente tem opt-in e telefone e recorrendo ao SMS quando não há aceite ou ocorre exceção no envio (lançando `FalhaNoEnvioDoLembrete` somente se todos os canais falharem);
- posteriormente, remover o canal legado `EmailCanal` (`5b4aca3`, `2023-12-05`) e o serviço `mailhog` do ambiente de desenvolvimento (`9ca4b39`, `2024-06-11`).

## Consequências

### Positivas

- Redução comprovada de faltas no piloto de 40 clínicas (de 18% para 11%) com impacto comercial imediato (clínicas solicitando demonstração após divulgação).
- Menor custo marginal por lembrete e menor superfície de compartilhamento de dados de pacientes ao evitar intermediários (BSPs).
- Reaproveitou a interface `CanalLembrete` de 2020 com alteração mínima no job `EnviarLembreteAgendamento` e manteve continuidade operacional via fallback automático para SMS.

### Negativas

- Passa a depender de aprovação prévia de templates de mensagem pela Meta (`WHATSAPP_TEMPLATE`) e de gestão de tokens/versão da Graph API (`v18.0`).
- Aumenta a complexidade de configuração e observabilidade do envio, agora dependente de dois provedores externos distintos (Meta Cloud API e Twilio) e do controle de opt-in `aceita_whatsapp` no cadastro.

## Lacunas (Needs Input)

- **Needs Input:** Quais dois BSPs específicos foram avaliados em 2023 e o comparativo de custos exato entre BSP, Meta Cloud API direta e Twilio SMS.
- **Needs Input:** Se o opt-in `aceita_whatsapp` foi efetivamente implementado no aplicativo mobile (que não está neste repositório — Beatriz mencionou em `2023-09-12` que entraria *"na próxima versão"* do app).

## Evidências

- **Commits:**
  - `174d1ba` (`2023-09-05`) — implementa `app/Lembretes/Canais/WhatsAppCloud.php` e configurações da Meta Cloud API.
  - `e1dc55f` (`2023-09-06`) — adiciona coluna `aceita_whatsapp` em `pacientes` e controle de opt-in no painel.
  - `16d93d2` (`2023-09-12`) — adiciona `CanalComFallback`, `FabricaDeCanais`, `FalhaNoEnvioDoLembrete`, método `aceita()` em `CanalLembrete` e define ordem `['whatsapp', 'sms']`.
  - `0e38e8f` (`2023-09-19`) — adiciona testes de fallback entre WhatsApp e SMS.
  - `5b4aca3` (`2023-12-05`) — remove o canal legado `app/Lembretes/Canais/EmailCanal.php`.
  - `9ca4b39` (`2024-06-11`) — remove `mailhog` do `docker-compose.yml`.
- **Arquivos no repositório:**
  - `app/Lembretes/Canais/WhatsAppCloud.php`
  - `app/Lembretes/CanalComFallback.php`
  - `app/Lembretes/FabricaDeCanais.php`
  - `app/Lembretes/CanalLembrete.php`
  - `app/Lembretes/FalhaNoEnvioDoLembrete.php`
  - `config/lembretes.php`
  - `app/Providers/AppServiceProvider.php`
  - `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
- **Rastros:**
  - `contexto/slack/geral.md` (`2023-09-12` e `2023-09-13`)
