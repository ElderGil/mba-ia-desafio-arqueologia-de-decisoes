# ADR-011: Armazenamento de anexos no Amazon S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Relações:**
  - depends on [ADR-010: Migração para AWS com Load Balancer e serviços gerenciados](ADR-010-migracao-para-aws-com-load-balancer-e-servicos-gerenciados.md)
  - relates to [ADR-012: Sessões e cache compartilhados no Redis](ADR-012-sessoes-e-cache-compartilhados-no-redis.md)

## Contexto

Desde junho de 2019 (`33e9bfb`), exames e documentos anexados aos agendamentos eram gravados no disco local do servidor (disco `anexos` configurado em `config/filesystems.php`) e entregues diretamente pelo Laravel em `GET /anexos/{id}`. Esse arranjo funcionava na VPS única ([ADR-004](ADR-004-hospedagem-inicial-em-vps-unica.md)), mas quebrou no dia seguinte à subida da segunda instância da aplicação atrás do balanceador na AWS (`2021-08-09`): na manhã de `2021-08-10`, a Clínica Movimento reportou que exames recém-enviados davam erro 404 ao abrir, e Marcos Teixeira reproduziu o problema de forma intermitente (upload caía em uma instância e download em outra).

A equipe retirou temporariamente a segunda instância do balanceador até externalizar o armazenamento dos arquivos.

## Opções consideradas

- **Amazon S3 privado com download via URL pré-assinada (`temporaryUrl`)** — Escolhida. Rafael definiu enviar os anexos para um bucket S3 privado (com bloqueio de acesso público, criptografia no bucket e IAM role restrita a `put`/`get`), autenticando o pedido no Laravel e devolvendo um redirect para URL temporária expirando em poucos minutos (fixado em 10 minutos no código em `ArmazenamentoAnexos::VALIDADE_MINUTOS`).
- **Outras opções (Needs Input):** **Needs Input** — nenhuma fonte registra se alternativas como volume compartilhado de rede (Amazon EFS/NFS) ou streaming/proxy dos arquivos do S3 pelo próprio PHP (em vez de redirect 302 para `temporaryUrl`) foram avaliadas na discussão de `2021-08-10`.

## Decisão

Mover o armazenamento de anexos do disco local (disco `anexos` de `config/filesystems.php`) para o **Amazon S3** (emulado localmente no Docker Compose, originalmente com MinIO em `72295a3` e depois com `adobe/s3mock` em `23ac85a`), centralizando as operações em `App\Anexos\ArmazenamentoAnexos`:

- bucket privado com bloqueio de acesso público, criptografia e permissão restrita de leitura/escrita;
- upload grava o objeto com chave particionada por clínica e agendamento (padrão "tenants/<tenant_id>/agendamentos/<agendamento_id>/<uuid>.<ext>" em `app/Anexos/ArmazenamentoAnexos.php`) e `ContentType` preservado (`6ac7756`);
- download via `GET /anexos/{id}` autentica o usuário e o tenant na aplicação e redireciona (`302`) para uma URL pré-assinada válida por **10 minutos** (`temporaryUrl`), evitando tráfego do binário pelo PHP-FPM e mantendo os objetos privados.

Os cerca de 41 mil anexos legados foram copiados para o S3 com o comando pontual `anexos:migrar-para-s3` (`220dd2e`) em `2021-08-18` e apagados do disco local em `2021-08-19`; o comando descartável e o disco `anexos` local foram removidos do código em `d7a7363` (`2022-08-09`).

## Consequências

### Positivas

- Tornou o armazenamento de anexos independente da instância de aplicação, viabilizando a operação estável com múltiplas instâncias atrás do Load Balancer (confirmada em `2021-08-18`).
- Retirou o tráfego de download de arquivos binários dos workers PHP-FPM, delegando a transferência diretamente ao S3 sem expor o bucket publicamente.
- Eliminou o crescimento de disco local das instâncias e simplificou backups/durabilidade de arquivos de exames.

### Negativas

- Adicionou dependência operacional de um serviço de object storage (`league/flysystem-aws-s3-v3`), exigindo simulador S3 local no Compose e tratamento de endpoint separado (`AWS_ENDPOINT` interno vs `AWS_PUBLIC_ENDPOINT` para assinatura de URLs acessíveis pelo navegador em dev).
- Uma URL pré-assinada permanece válida por até 10 minutos para quem a detiver, mesmo se o usuário encerrar sessão antes da expiração.

## Lacunas (Needs Input)

- **Needs Input:** Quais alternativas ao S3 com URL pré-assinada foram consideradas em `2021-08-10` (por exemplo, EFS compartilhado ou download via proxy autenticado no Laravel) e por que a validade da URL temporária foi fixada especificamente em 10 minutos (no Slack, Rafael mencionou apenas *"poucos minutos"*).

## Evidências

- **Commits:**
  - `33e9bfb` (`2019-06-07`) — implementação anterior em disco local (disco `anexos` em `config/filesystems.php`).
  - `72295a3` (`2021-08-10`) — adiciona driver S3 (`league/flysystem-aws-s3-v3`) e serviço S3 local no Compose.
  - `1eec607` (`2021-08-11`) — cria `app/Anexos/ArmazenamentoAnexos.php` e altera `AnexoController` para upload no S3 e redirect para `temporaryUrl`.
  - `220dd2e` (`2021-08-12`) — cria comando pontual `anexos:migrar-para-s3`.
  - `6ac7756` (`2021-08-24`) — preserva `ContentType` no upload para o S3.
  - `d7a7363` (`2022-08-09`) — remove comando de migração já executado e disco local `anexos`.
  - `d83fcc2` (`2022-09-15`) — adapta integração para Flysystem 3.
- **Arquivos no repositório:**
  - `app/Anexos/ArmazenamentoAnexos.php`
  - `app/Http/Controllers/AnexoController.php`
  - `config/filesystems.php`
  - `composer.json`
  - `.env.example`
- **Rastros:**
  - `contexto/slack/arquitetura.md` (`2021-08-10`, `2021-08-12`, `2021-08-18` e `2021-08-19`)
  - `docs/ARQUITETURA.md` (Seção "Anexos", retratando o estado local anterior)
