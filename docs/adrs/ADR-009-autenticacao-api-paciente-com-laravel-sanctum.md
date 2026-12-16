# ADR-009: Autenticação da API do paciente com Laravel Sanctum

- **Status:** Accepted
- **Data:** 2021-02-17
- **Relações:**
  - depends on [ADR-008: API REST versionada na URL dentro do monólito](ADR-008-api-rest-versionada-na-url-no-monolito.md)
  - depends on [ADR-003: Multi-tenancy com isolamento físico por schema no PostgreSQL](ADR-003-multi-tenancy-por-schema-no-postgresql.md)
  - amended by [ADR-014: Multi-tenancy em schema único com tenant_id e escopo global](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)

## Contexto

Com a abertura da API REST `/api/v1` para o aplicativo mobile do paciente em fevereiro de 2021 ([ADR-008](ADR-008-api-rest-versionada-na-url-no-monolito.md)), era necessário definir o mecanismo de autenticação dos pacientes, distinto da autenticação por sessão/cookie usada pela equipe das clínicas no painel web. Um requisito crítico levantado na discussão foi a capacidade de revogar acesso imediatamente caso o paciente perdesse o celular ou fosse bloqueado pela clínica.

À época da decisão, a Horalis operava com um schema PostgreSQL por clínica ([ADR-003](ADR-003-multi-tenancy-por-schema-no-postgresql.md)), o que também impunha o problema de localizar em qual schema ficaria a tabela de tokens antes mesmo de autenticar a requisição.

## Opções consideradas

1. **JWT stateless com `tymon/jwt-auth`** — Descartada. Proposta inicialmente por Beatriz Nogueira por experiência anterior, mas questionada por Juliana Prado pela dificuldade de revogação imediata (celular perdido ou paciente bloqueado). As mitigações sugeridas por Beatriz (blacklist no cache ou token de curta duração com refresh token) foram descartadas por Rafael Lima por equivalerem a *"reinventar sessão em cima de JWT"*.
2. **Laravel Sanctum (tokens opacos persistidos em banco, um por dispositivo)** — Escolhida. Permite revogação imediata simplesmente removendo o registro em `personal_access_tokens`, é mantida oficialmente pelo ecossistema Laravel (evitando dependência de terceiro) e oferece modelo direto de token Bearer por dispositivo (`dispositivo`).

## Decisão

Adotar o **Laravel Sanctum** (`laravel/sanctum`) com tokens opacos persistidos na tabela `personal_access_tokens`, autenticando o model `Paciente` (via trait `HasApiTokens`) no endpoint `POST /api/v1/auth/token` com emissão de um token por dispositivo.

Na implementação original sob multi-schema (`2021-02-18` a `2022-06-28`), a tabela `personal_access_tokens` foi colocada no schema da clínica e o app enviava o slug da clínica no login e no cabeçalho `X-Clinica` em todas as chamadas autenticadas para ajustar o `search_path` antes do Sanctum.

Com a unificação do banco em schema único ([ADR-014](ADR-014-multi-tenancy-em-schema-unico-com-tenant-id.md)), esta decisão foi emendada em junho–julho de 2022: `personal_access_tokens` migrou para o schema `public` (`08fab1a`) e o cabeçalho `X-Clinica` foi removido (`9356b12`), passando o middleware `IdentificarTenant` a derivar a clínica diretamente do `Paciente` dono do token Sanctum.

## Consequências

### Positivas

- Revogação imediata e trivial por dispositivo (exclusão da linha em `personal_access_tokens`), sem necessidade de blacklist distribuída nem rotação complexa de refresh tokens.
- Reduz risco de manutenção por utilizar pacote oficial do Laravel, que acompanhou sem atrito os upgrades até Laravel 10.
- Após a emenda de `9356b12`, eliminou a necessidade de o aplicativo cliente enviar o cabeçalho `X-Clinica` nas rotas autenticadas.

### Negativas

- Toda requisição autenticada à API exige consulta ao PostgreSQL para validar o token em `personal_access_tokens` (diferente de JWT puramente stateless).
- Durante o período multi-schema (mar/2021 a jul/2022), exigiu o cabeçalho `X-Clinica` para resolver o schema antes da validação do token.

## Divergências entre fontes

- **Momento da remoção do cabeçalho `X-Clinica` (`ata 2022-05-20` vs `827b1b7` vs `9356b12`):** A ata de `2022-05-20` (`contexto/atas/2022-05-20-reuniao-tenancy.md`) já previa que, na unificação do banco, o middleware identificaria a clínica *"do token, na API"*. Entretanto, no commit `827b1b7` (`2022-06-28`), Rafael introduziu `IdentificarTenantPorCabecalho` mantendo `X-Clinica` antes de `auth:sanctum`. Somente duas semanas depois, em `9356b12` (`2022-07-12`), Beatriz removeu `IdentificarTenantPorCabecalho` e alinhou `routes/api.php` à ata com `middleware(['auth:sanctum', 'tenant'])`. Adota-se o estado final consolidado em `9356b12` / `HEAD`.

## Lacunas (Needs Input)

- **Needs Input:** Em `config/sanctum.php`, `'expiration' => null` (tokens não expiram por padrão) e não há endpoint de logout/revogação exposto em `routes/api.php` (apesar de a revogação ter sido o motivo principal contra JWT). Nenhuma fonte registra se uma política de expiração ou uma rota de revogação pelo app/painel foi avaliada ou postergada.

## Evidências

- **Commits:**
  - `4381c6b` (`2021-03-02`) — instala `laravel/sanctum` e publica `config/sanctum.php` e migration `personal_access_tokens`.
  - `e75f608` (`2021-03-04`) — adiciona `HasApiTokens` em `Paciente` e implementa `POST /api/v1/auth/token`.
  - `7e10085` (`2021-04-20`) — adiciona configuração da senha do app na ficha do paciente.
  - `08fab1a` (`2022-06-09`) — move `personal_access_tokens` para o schema `public`.
  - `827b1b7` (`2022-06-28`) — cria temporariamente `IdentificarTenantPorCabecalho` na transição do multi-schema.
  - `9356b12` (`2022-07-12`) — remove `IdentificarTenantPorCabecalho` e identifica tenant pelo dono do token Sanctum.
- **Arquivos no repositório:**
  - `composer.json`
  - `config/sanctum.php`
  - `routes/api.php`
  - `app/Models/Paciente.php`
  - `app/Http/Controllers/Api/V1/AuthController.php`
  - `app/Http/Middleware/IdentificarTenantPorCabecalho.php` (criado em `827b1b7`, removido em `9356b12`)
  - `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
  - `database/migrations/2023_07_11_140500_add_expires_at_to_personal_access_tokens_table.php`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-02-17` e `2021-02-18`)
  - `contexto/atas/2022-05-20-reuniao-tenancy.md` (Seção "Opções avaliadas — (d)" e "Responsáveis e próximos passos")
