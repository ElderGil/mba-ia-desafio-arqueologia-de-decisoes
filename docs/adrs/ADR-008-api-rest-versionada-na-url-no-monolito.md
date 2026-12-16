# ADR-008: API REST versionada na URL dentro do monólito

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - relates to [ADR-001: Monólito PHP com Laravel e renderização server-side em Blade](ADR-001-monolito-laravel-com-blade-ssr.md)

## Contexto

Em `2021-02-17`, Rafael Lima e Beatriz Nogueira fecharam o escopo da primeira versão do aplicativo mobile do paciente (consultar horários livres, marcar consulta, listar agendamentos e cancelar). Até então, toda a Horalis era composta por rotas web renderizadas em Blade. Como aplicativos distribuídos em lojas (Apple App Store / Google Play) não permitem forçar atualização imediata — havendo pacientes que permanecem meses em versões antigas instaladas —, a API precisava proteger compatibilidade de contrato sem quebrar clientes legados.

## Opções consideradas

1. **API REST no mesmo monólito com versão explícita na URL (`/api/v1/...`)** — Escolhida. Proposta por Beatriz Nogueira e aprovada por Rafael Lima: aproveita o mesmo monólito Laravel em `routes/api.php`, facilita visualizar a versão em logs e roteamento, simplifica a configuração de `baseUrl` no app mobile e permite manter `/api/v1` ativa em paralelo caso surja `/api/v2`.
2. **Versionamento por cabeçalho HTTP (header)** — Descartada. Levantada por Marcos Teixeira como teoricamente mais "correta", porém descartada por Beatriz e Rafael por ser menos visível em logs, mais trabalhosa para rotear e menos simples para o aplicativo cliente.
3. **API GraphQL (prevista em 2019)** — Não avaliada na discussão de 2021 (ver seção "Divergências entre fontes" e "Lacunas").

## Decisão

Expor a interface do aplicativo mobile como uma **API REST/JSON versionada por prefixo de URL (`/api/v1/...`)** dentro do mesmo monólito Laravel (`routes/api.php`), utilizando controllers dedicados sob `App\Http\Controllers\Api\V1\` e serialização padronizada via API Resources (`App\Http\Resources\AgendamentoResource`).

A versão `/api/v1` entrou em produção em `2021-03-24` e permaneceu compatível até pelo menos a versão 3.0 do aplicativo mobile (`2023-08-01`) e o estado atual (`HEAD`), recebendo apenas evoluções retrocompatíveis (paginação, dados de profissional/serviço e reagendamento via `reagendar_de`).

## Consequências

### Positivas

- Reaproveitou diretamente models, regras de domínio, banco de dados e pipeline de deploy do monólito Laravel sem introduzir um novo serviço.
- Garantiu estabilidade de contrato para clientes mobile distribuídos em lojas: o app chegou à versão 3.0 em agosto de 2023 ainda consumindo `/api/v1` sem precisar abrir `/api/v2`.
- Tornou imediata a identificação da versão da API em logs HTTP, testes automatizados (`tests/Feature/Api/`) e ferramentas de erro como o Sentry.

### Negativas

- Mantém o acoplamento de deploy e escalabilidade entre o painel web (Blade) e a API mobile no mesmo processo PHP-FPM.
- Caso venha a existir quebra de contrato no futuro, exigirá manutenção simultânea de árvores de rotas/controllers (`/api/v1` e `/api/v2`) dentro do monólito.

## Divergências entre fontes

- **GraphQL (`docs/ARQUITETURA.md`, 2019) vs REST `/api/v1` (`contexto/slack/arquitetura.md`, 2021, e código):** A seção *"Próximos passos"* de `docs/ARQUITETURA.md` (`2019-07-03`) projetava *"App do paciente em React Native, consumindo uma API GraphQL"*. Entretanto, na discussão real de `2021-02-17` em `#arquitetura`, a equipe decidiu por REST `/api/v1` sem mencionar GraphQL. Adotam-se o código em `routes/api.php` e a thread de `2021-02-17` como fontes definitivas da decisão, tratando o trecho de `docs/ARQUITETURA.md` como intenção inicial não concretizada.

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte registra por que a ideia de GraphQL registrada em julho de 2019 foi descartada ou sequer discutida em fevereiro de 2021, nem se criar um serviço separado para a API mobile chegou a ser considerado.

## Evidências

- **Commits:**
  - `4381c6b` (`2021-03-02`) — preparação inicial da API (`feat(api): instala sanctum`).
  - `e75f608` (`2021-03-04`) — endpoint `/api/v1/auth/token`.
  - `c1f87bc` (`2021-03-09`) — endpoint `/api/v1/horarios`.
  - `5d1b376` (`2021-03-11`) — endpoints `GET`/`POST /api/v1/agendamentos` e `AgendamentoResource`.
  - `b267361` (`2021-03-17`) — endpoint `DELETE /api/v1/agendamentos/{id}`.
  - `4f09b9c` (`2021-03-23`) — suíte de testes de integração da API v1.
  - `09c6423` (`2024-01-16`) — evolução retrocompatível de reagendamento (`reagendar_de`) na v1.
- **Arquivos no repositório:**
  - `routes/api.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Http/Controllers/Api/V1/HorarioController.php`
  - `app/Http/Controllers/Api/V1/AgendamentoController.php`
  - `app/Http/Resources/AgendamentoResource.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-02-17`, `2021-02-22`, `2021-03-24` e `2023-08-01`)
  - `docs/ARQUITETURA.md` (Seção "Próximos passos", linha 69)
