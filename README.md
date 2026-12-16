# Arqueologia de Decisões — Horalis

Reconstrução das decisões arquiteturais da **Horalis** (2019–2025) e retrato da arquitetura atual (`HEAD`), levantados a partir do código-fonte, dos 163 commits do git e dos rastros preservados (`contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/`). Nenhum arquivo de código, teste, configuração ou rastro foi alterado.

> Enunciado original no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

---

## Onde está cada entrega e ordem sugerida de leitura

Para entender primeiro como o sistema funciona hoje e depois voltar no histórico para ver por que ele chegou nesse formato:

1. **[docs/HLD.md](docs/HLD.md)** — retrato do estado atual (`HEAD`: PHP 8.2 / Laravel 10, schema único com `tenant_id`, API `/api/v1`, S3, Redis, WhatsApp + fallback SMS, Sentry e os riscos concretos observados no código).
2. **[docs/c4/](docs/c4/)** — diagramas C4 em PlantUML do estado atual:
   - [horalis-c1.puml](docs/c4/horalis-c1.puml) — Contexto (atores e sistemas externos vigentes)
   - [horalis-c2.puml](docs/c4/horalis-c2.puml) — Containers (todos os containers de hoje, com protocolo/tecnologia em cada seta)
   - [horalis-c3.puml](docs/c4/horalis-c3.puml) — Componentes internos do container `app`
3. **[docs/adrs/README.md](docs/adrs/README.md)** — tabela cronológica das 15 ADRs, diagrama Mermaid espelhando exatamente as relações dos metadados e os 11 candidatos avaliados que ficaram de fora pela regra dos 3 Es.
4. **[docs/adrs/ADR-001](docs/adrs/ADR-001-monolito-laravel-com-blade-ssr.md) até [ADR-015](docs/adrs/ADR-015-whatsapp-cloud-api-como-canal-principal-com-fallback-sms.md)** — fichas individuais em formato MADR com status, data, evidências verificáveis (hashes, caminhos e rastros), divergências entre fontes e marcações `Needs Input`.

---

## Ferramentas de IA usadas e papel de cada uma

Usei o **Antigravity** rodando **Gemini 4 Neon (high)** em toda a parte de investigação e construção, combinado com o **Claude Code** rodando **Opus 5.5 (high)** para revisão independente em par:

- **Antigravity (`Gemini 4 Neon`, `high`) — construção e investigação dividida por frente:**
  - *Leitura do histórico (git + rastros):* percorreu todos os 163 commits em ordem cronológica e leu `contexto/`, `docs/ARQUITETURA.md` e `docs/postmortems/` para listar candidatas, datas, divergências e lacunas sem explicação.
  - *Mapeamento do `HEAD`:* inspecionou apenas `app/`, `routes/`, `config/`, `database/migrations/` e `docker-compose.yml`, ignorando `docs/ARQUITETURA.md` de propósito para não trazer mecanismos removidos para o HLD e o C4.
  - *Consolidação e escrita:* estruturou as 15 ADRs, o índice com Mermaid, o HLD e os três `.puml` a partir das evidências levantadas.
  - *Auditoria pré-entrega:* revisou todos os documentos gerados linha a linha contra o código em `HEAD`, contra o git e contra o enunciado — e pegou erros factuais reais antes da publicação.
- **Claude Code (`Opus 5.5`, `high`) — revisão adversarial em par:** atuou como revisor independente da entrega completa, executando o roteiro do avaliador contra o código, os commits, as restrições de git, o grafo Mermaid e os diagramas C4.
- **Apoio determinístico fora do modelo:** escrevi um script local em Python para checar cada hash (`git cat-file -e`), cada caminho no histórico (`git log main --oneline -- <caminho>`), datas, simetria de relações e paridade 1-para-1 com o Mermaid, além de validar os diagramas C4 com o compilador oficial do PlantUML (`plantuml/plantuml` em Docker rodando `-checkonly "docs/c4/*.puml"`).

---

## Como organizei o trabalho

1. **Comecei por `contexto/LEIA-ME.md`.** Antes de olhar qualquer commit ou ata, li a nota da Camila Rocha para calibrar o peso de cada fonte: muita conversa se perdeu, há decisões sem motivo registrado e mensagens de Slack misturam fato com memória de momento.
2. **Separei a investigação em duas frentes paralelas:**
   - **Passado:** rodei `git log --reverse` dos 163 commits, abri diffs de commits-chave e li todas as atas, o e-mail da DPO, os dois canais do Slack, o postmortem de 2022 e o `docs/ARQUITETURA.md` de 2019.
   - **Presente (`HEAD`):** mapeei o que existe hoje no código e no `docker-compose.yml`, montando em paralelo uma lista explícita do que já morreu (multi-schema, `X-Clinica`, `EmailCanal`/MailHog, Scout/Meilisearch, disco local de anexos, sessões em arquivo, scripts da VPS e Vue/Mix).
3. **Apliquei a regra dos 3 Es (Estrutural, Evidente, Estável):** fui separando decisão arquitetural real de ruído do histórico. Também quebrei decisões que poderiam virar um "pacotão" (ex.: API REST `/api/v1` separada de Laravel Sanctum; anexos no S3 separados de sessões/cache no Redis) para manter uma decisão por ADR. Os casos descartados foram documentados em `docs/adrs/README.md` (11 candidatos ao todo).
4. **Produzi na ordem de dependência:** primeiro as 15 ADRs em ordem cronológica (`ADR-001`..`ADR-015`), depois o índice e o grafo Mermaid (`docs/adrs/README.md`), em seguida o `docs/HLD.md` referenciando apenas ADRs vigentes e trazendo os riscos concretos do código atual, e por último os três níveis C4 (`horalis-c1/c2/c3.puml`) validados com `-checkonly`.
5. **Rodei checagem automatizada e uma revisão crítica independente** sobre tudo antes de commitar e subir o fork.

---

## Prompts que escrevi e adaptei

### 1. Levantamento forense dos 163 commits e rastros (travando invenção de motivos)

```text
Analise o histórico completo de commits do repositório Horalis em ordem cronológica
e cruze com todos os arquivos em contexto/, docs/ARQUITETURA.md e docs/postmortems/.

Regras:
1. Para cada candidata a decisão arquitetural, traga: janela de datas (do primeiro
   registro em rastro ou commit até o último commit que implementa), status atual no
   HEAD (Accepted, Superseded ou Rejected), hashes verificados com `git cat-file -e`,
   arquivos tocados, relações (supersedes, amends, depends on, relates to) e o que as
   fontes realmente dizem sobre porquê e alternativas.
2. Não preencha lacuna com chute plausível. Onde as fontes não respondem o motivo ou
   as alternativas (ex.: PostgreSQL, VPS inicial, Sentry, migração para AWS), marque
   como `Needs Input` dizendo exatamente o que falta saber.
3. Onde duas fontes discordarem, transcreva as duas com data e arquivo e explique qual
   fonte prevalece.
4. Liste à parte os candidatos que parecem decisão mas falham na regra dos 3 Es
   (Estrutural, Evidente, Estável), com evidência.
```

### 2. Mapeamento isolado do estado atual (`HEAD`)

```text
Mapeie apenas o que existe no HEAD da Horalis lendo app/, routes/, config/,
database/migrations/ e docker-compose.yml. Ignore docs/ARQUITETURA.md (2019).

Quero:
- Atores e sistemas externos atuais (C1).
- Todos os containers ativos hoje com imagem, porta e protocolo/tecnologia de cada
  conexão (C2).
- Componentes internos de app/ (C3) e o modelo de dados real das tabelas no schema
  public (colunas, chaves, casts encrypted e índices).
- Interfaces públicas reais (rotas web, /api/v1 e assinaturas exatas dos comandos
  Artisan).
- Lista do que foi removido no histórico para não vazar para HLD/C4.
- Riscos técnicos reais observáveis no código atual (sem alterar código).
```

### 3. Auditoria de pré-entrega (caçando erro factual e não-ADR)

```text
Revise docs/adrs/*.md, docs/adrs/README.md, docs/HLD.md, docs/c4/*.puml e README.md
conferindo cada afirmação diretamente contra o código no HEAD e contra os commits.

Procure especificamente por:
- Qualquer nome de coluna, rota, parâmetro de login ou assinatura de comando Artisan
  que não bata exatamente com o código em HEAD.
- Qualquer ADR que não passe nos 3 Es ou que invente motivo/alternativa em vez de
  usar `Needs Input`.
- Qualquer inconsistência de fronteira entre C1, C2, C3 e HLD ou menção a tecnologia
  já removida.
- Qualquer aresta no Mermaid fora dos metadados ou relação assimétrica.
```

---

## Erros concretos da IA que peguei e corrigi

### 1. Inventar que o login da API usa `cpf_hash`, errar nome de coluna e assinaturas de comandos Artisan
- **O erro:** Na primeira versão do `docs/HLD.md` e do `docs/c4/horalis-c3.puml`, a IA assumiu que `POST /api/v1/auth/token` autenticava o paciente por `cpf` via `cpf_hash` (puxando inclusive uma seta de `api_controllers` para `HashCpf` no C3), escreveu a coluna de fuso de `tenants` como `fuso_horario`, e colocou as assinaturas `relatorios:faltas {clinica} {mes?} {--por-profissional}` e `pacientes:criptografar-dados`.
- **Evidência que denunciou:** Conferência direta no código em `HEAD`:
  - `app/Http/Controllers/Api/V1/AuthController.php` (linhas 17–34) autentica por `email`, `senha` e `clinica` (`Paciente::where('email', ...)`), sem chamar `HashCpf`;
  - `database/migrations/2019_05_06_140000_create_tenants_table.php` (linha 21) e `app/Models/Tenant.php` definem a coluna como `timezone`;
  - `app/Console/Commands/RelatorioFaltas.php` (linha 13) declara `relatorios:faltas {clinica} {--mes=}`, e `app/Console/Commands/CriptografarDadosPacientes.php` (linha 13) declara `pacientes:criptografar`.
- **Correção:** Corrigi todos esses pontos no `docs/HLD.md`, na `ADR-013` e removi a relação inexistente no `horalis-c3.puml`.

### 2. Misturar a fronteira do S3 entre C1, C2 e HLD
- **O erro:** Na primeira versão dos diagramas, `Amazon S3` apareceu como `System_Ext` no `horalis-c1.puml` e em "Sistemas externos atuais" no HLD, mas no `horalis-c2.puml` o serviço `s3` apareceu como `ContainerDb` dentro do `System_Boundary(horalis)` (junto com `postgres`/RDS e `redis`/ElastiCache).
- **Evidência que denunciou:** Revisão cruzada de fronteira entre C1, C2 e a tabela de containers de `docker-compose.yml` no HLD — o mesmo armazenamento estava fora do sistema no C1 e dentro no C2.
- **Correção:** Alinhei o S3 ao mesmo critério do PostgreSQL/RDS e Redis/ElastiCache: container de armazenamento interno (`ContainerDb(s3)`) dentro da fronteira da Horalis no C2/C3, removendo a duplicidade como sistema externo no C1 e no HLD.

### 3. Tratar o que estava em ata antiga como se fosse o código atual (`EnviarLembreteAgendamento` e `TrustProxies`)
- **O erro:** Lendo a ata de `2022-05-20` e o commit `69b2887` (`2021-05-11`), um primeiro rascunho afirmou que `EnviarLembreteAgendamento` carregava `tenant_id` no payload e que `TrustProxies` estava configurado com `'*'` atrás do Load Balancer.
- **Evidência que denunciou:** Leitura direta de `app/Jobs/EnviarLembreteAgendamento.php` (o construtor recebe apenas `$agendamentoId` desde `827b1b7`, hoje `public int $agendamentoId` após `9e96e89`) e de `app/Http/Middleware/TrustProxies.php` (linha 15 voltou para `protected $proxies;` nulo no upgrade para Laravel 10 em `40d1dc9`).
- **Correção:** Registrei o desvio do job como divergência entre ata e código nas `ADR-006` e `ADR-014`, e coloquei a regressão do `TrustProxies` como risco concreto na Seção 10 do `docs/HLD.md`.

### 4. Transformar PoC temporária e barulho de Slack em ADR, e aceitar memória retroativa sobre o RDS
- **O erro:** Numa primeira versão, a IA classificou a prova de conceito de Laravel Scout + Meilisearch (`a08461f`..`c99efbb`) como ADR `Rejected`, e também listou inicialmente `php-cs-fixer` → `Laravel Pint` (`d179407`), ajuste de timeout/backoff do job (`83763e2`) e envio síncrono de lembretes por cron (`2187466`) como possíveis ADRs. Além disso, a mensagem da Helena em `contexto/slack/geral.md` (`2023-10-17`) quase entrou como motivação da unificação do banco ("para economizar no RDS").
- **Evidência que denunciou:** No caso do Meilisearch, o próprio Slack (`contexto/slack/geral.md`, `2023-05-09`) registra *"ok, mas é teste. duas semanas e a gente decide"* — experimento temporário de três semanas revertido em seguida, que falha no **E de Estável** e não é matéria de ADR em nenhum status. `Pint` e ajuste de timeout falham no **E de Estrutural**; o envio síncrono falha no **E de Estável** (`2019-06-03`: *"por enquanto síncrono mesmo, são 3 clínicas"*); e a ata primária de `2022-05-20` (linha 62) desmente diretamente o Slack de 2023 (*"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy"*).
- **Correção:** Removi a PoC de Scout/Meilisearch da lista de ADRs, movi todos os casos não-ADR para a tabela de descartes em `docs/adrs/README.md` (com justificativa pelos 3 Es) e documentei a divergência entre a ata de 2022 e o Slack de 2023 na `ADR-014`.

---

## Cuidados extras que fizeram diferença

- **Separação atômica das decisões e cobertura dos descartes:** cheguei a 15 ADRs sem juntar decisões independentes na mesma ficha e documentei 11 descartes pelos 3 Es (acima do mínimo de 4), cobrindo as principais pegadinhas do histórico (incluindo a PoC revertida de Scout/Meilisearch).
- **Prova automatizada de integridade:** rodei script próprio para validar 100% dos hashes, caminhos de arquivos no corpo inteiro de cada ADR (`git log main --oneline -- <caminho>`), datas, simetria entre pares (`supersedes`/`amends`/`relates to`), paridade exata das 20 arestas do Mermaid e diff limpo fora dos quatro caminhos permitidos, além do `-checkonly` oficial do PlantUML nos três arquivos `.puml`.
- **Seção de riscos do HLD ancorada em código real:** em vez de riscos genéricos, mapeei problemas reais presentes no `HEAD` (`TrustProxies` nulo após Laravel 10, `config/feriados.php` congelado em 2019–2020, ausência de RBAC/Policies expondo `notas_clinicas`, painel web sem `lockForUpdate` nem checagem de disponibilidade, `AvisarListaEspera` síncrono só gravando log, tokens Sanctum sem expiração nem logout, e `/health` sem verificar banco/Redis/S3).

---

## Observação: revisão em par com o agent-revisor

Esta entrega passou pelo processo de revisão em par que uso nos meus projetos com o [agent-revisor](https://github.com/ElderGil/agent-revisor): quem constrói não dá veredito sobre o próprio trabalho. O Antigravity (`Gemini 4 Neon`, `high`) construiu, o Claude Code (`Opus 5.5`, `high`) auditou de forma independente executando o roteiro completo do avaliador e eu decidi no portão.

| Rodada | Commit | Veredito do auditor (Claude Code — Opus 5.5 high) | O que mudou por causa dela |
|---|---|---|---|
| 1 | `763771d` | rejeitado (3 bloqueantes) | O auditor pegou três pontos reais: a PoC revertida de Scout + Meilisearch estava registrada como ADR `Rejected` (sendo teste com prazo de duas semanas, não é ADR em nenhum status), dois caminhos no corpo das ADRs (`storage/app/anexos` e `UnificarSchemas.php` solto) retornavam vazio no `git log main --oneline -- <caminho>`, e a `ADR-002` estava datada um dia depois do único commit que introduz o PostgreSQL (`c5c258b`, `2019-04-01`). Removi a ADR da PoC (movendo-a para a tabela de descartes pelos 3 Es e renumerando `ADR-016` → `ADR-015`), troquei os caminhos por referências verificáveis no git (estendendo o validador para o corpo inteiro das 15 ADRs), ajustei `ADR-001` e `ADR-002` para `2019-04-01` e atendi as 4 observações pontuais (`ADR-002`, `ADR-007`, `ADR-013` e `ADR-015`) em `6c8c6b4`. |
| 2 | `6c8c6b4` | aprovado sem bloqueadores | 18/18 checagens automatizadas do roteiro do avaliador aprovadas (ancestral `683762f`, diff vazio fora dos 4 caminhos permitidos, 15 ADRs válidas, 100% dos hashes e caminhos no corpo inteiro, paridade 20/20 de metadados e rótulos no Mermaid, 11 descartes pelos 3 Es, HLD e C2 conferidos contra o código e `docker-compose.yml`, PlantUML `-checkonly` com `exit 0` e grafo Mermaid verificado renderizado no GitHub). |
