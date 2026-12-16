# ADR-015: Busca de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Data:** 2023-06-06
- **Relações:**
  - relates to [ADR-002: PostgreSQL como banco de dados relacional](ADR-002-postgresql-como-banco-relacional.md)

## Contexto

Em `2023-05-09`, Marcos Teixeira relatou em `#geral` reclamações de clínicas grandes sobre a busca de pacientes no painel: implementada diretamente no PostgreSQL via `ILIKE` (`81630eb`), a busca não encontrava nomes digitados com erro ortográfico ou sem acento (por exemplo, digitar `"Joao Sauza"` para achar `"João Souza"`).

Marcos e Thiago Fonseca propuseram testar uma busca tolerante a erros com Laravel Scout e Meilisearch rodando em um contêiner ao lado do worker. Rafael Lima autorizou a iniciativa explicitamente como experimento controlado de duas semanas para avaliação com números antes de decidir pela adoção definitiva.

## Opções consideradas

1. **Adotar Laravel Scout + Meilisearch como motor de busca dedicado para pacientes** — Avaliada em PoC (`2023-05-16` a `2023-06-06`) e **rejeitada**. Embora entregasse tolerância a erros de digitação, introduziu um serviço adicional com estado derivado sujeito a dessincronização (em `2023-05-24`, o Meilisearch reiniciou de madrugada e perdeu atualizações, fazendo pacientes novos sumirem da busca do Instituto Ortopédico Serra Azul até reindexação manual) e adicionou carga operacional de backup, alertas e manutenção de índices desproporcional ao ganho observado.
2. **Manter a busca de pacientes diretamente no PostgreSQL (`ILIKE`)** — Mantida após rejeição da PoC. Thiago Fonseca apontou em `2023-06-06` que a maior clínica tinha cerca de 30 mil pacientes — volume que o PostgreSQL atende com folga — e que, se necessário no futuro, seria possível melhorar o filtro por nome no próprio banco sem manter um serviço extra.

## Decisão

**Rejeitar** a adoção de Laravel Scout e Meilisearch para busca de pacientes, revertendo integralmente os três commits da prova de conceito (`a9de541`, `307e564` e `c99efbb` em `2023-06-06`), desligando o contêiner em produção (`2023-06-07`) e mantendo a busca de pacientes diretamente no PostgreSQL (`app/Http/Controllers/PacienteController.php`, utilizando `where('nome', 'ilike', ...)`).

## Consequências

### Positivas

- Evitou manter mais um serviço stateful na topologia de produção e desenvolvimento (índice, reindexação em falhas, backup e monitoramento/alertas).
- Eliminou o risco de inconsistência eventual entre o banco transacional (PostgreSQL) e um índice externo (como a perda de novos pacientes observada em `2023-05-24`).
- Preservou simplicidade operacional com custo-benefício adequado para o volume de pacientes por clínica (~30 mil na maior conta).

### Negativas

- Manteve as limitações da busca por `ILIKE` no PostgreSQL (sensibilidade a acentos e falta de tolerância a erros de digitação na pesquisa por nome).

## Lacunas (Needs Input)

- **Needs Input:** Nenhuma fonte registra se extensões nativas do próprio PostgreSQL (como `unaccent` ou `pg_trgm`) chegaram a ser avaliadas antes da PoC com Meilisearch ou após sua rejeição em `2023-06-06`.

## Evidências

- **Commits:**
  - `a08461f` (`2023-05-16`) — introduz PoC de busca com Laravel Scout (`config/scout.php`).
  - `0494bd3` (`2023-05-16`) — adiciona serviço `meilisearch` ao `docker-compose.yml`.
  - `8629f57` (`2023-05-18`) — indexa model `Paciente` no Meilisearch e altera `PacienteController`.
  - `a9de541` (`2023-06-06`) — reverte `8629f57`.
  - `307e564` (`2023-06-06`) — reverte `0494bd3`.
  - `c99efbb` (`2023-06-06`) — reverte `a08461f`.
- **Arquivos no repositório:**
  - `app/Http/Controllers/PacienteController.php`
  - `app/Models/Paciente.php`
  - `docker-compose.yml`
  - `composer.json`
  - `config/scout.php` (criado em `a08461f`, removido em `c99efbb`)
- **Rastros:**
  - `contexto/slack/geral.md` (`2023-05-09`, `2023-05-18`, `2023-05-24`, `2023-06-06` e `2023-06-07`)
