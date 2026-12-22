# Requisitos não funcionais

Glossário: [linguagem onipresente](01_linguagem-onipresente.md).

## 19 de novembro de 2026

### Arquitetura e persistência

- **RNF01** — Arquitetura em **microsserviços** (`autenticacao`, `upload`, `processamento-api`, `processamento-worker-inbox`, `processamento-worker`, `notificacao`, `assinatura`, `bff` e `bff-admin`).
- **RNF02** — Dados de domínio **persistidos** (PostgreSQL por serviço dono, conforme ADRs).
- **RNF03** — Mídia em **object storage multi-tier** (frio para vídeo/frames/zip; quente para thumbs de catálogo — [ADR 001](../adrs/001-storage-multi-tier.md)).
- **RNF04** — **APIs HTTP públicas** de produto: `bff` (usuário) e `bff-admin` (backoffice, só `role=admin` — [ADR 009](../adrs/009-backoffice-bff-dedicado.md)); demais serviços apenas rede interna. Fronts estáticos (`web` e `web-admin`) são superfícies públicas separadas (HTML/JS); cada front consome só o seu BFF.
- **RNF05** — Autenticação com JWT **RS256** e **JWKS**; chave privada só em `autenticacao`. O JWT carrega a claim **`role`** (`user` | `admin`); autorização de administração sempre no backend ([ADR 009](../adrs/009-backoffice-bff-dedicado.md)).
- **RNF06** — Superfícies públicas (`web`, `web-admin`, `bff` e `bff-admin`) expostas apenas via **HTTPS**.
- **RNF07** — **Posse de object storage por domínio:** `upload` possui frio do **vídeo original** e quente das **thumbs** de catálogo; `processamento-worker` possui frio de **frames/zip**. Sem escrita ou exclusão cross-domínio. Thumbs: geradas na triagem pelo worker de `upload` e gravadas só no quente de `upload` ([ADR 001](../adrs/001-storage-multi-tier.md)).

### Mensageria e resiliência

- **RNF08** — Integração assíncrona via **Google Pub/Sub** (um tópico por evento de domínio, conforme catálogo). Notificações de plataforma (ex. `OBJECT_FINALIZE` do bucket de originais) usam tópico **fora** do catálogo, no Terraform do serviço dono do bucket.
- **RNF09** — Publicação de eventos de integração com **transactional outbox**; consumidores **idempotentes**.
- **RNF10** — Subscriptions Pub/Sub com **DLQ** após esgotar retries.
- **RNF11** — Processamento separado em `processamento-api` (consultas HTTP de status/progresso/cancelamento), `processamento-worker-inbox` (aceite do handoff `upload-video-atualizado`) e `processamento-worker` (claim, FFmpeg, gravação de mídia, checkpoint, publicação de status).
- **RNF12** — `processamento-worker` com **checkpoint/retomada** (estado de controle + objetos de mídia duráveis), para não perder trabalho em falha de pod ([ADR 004](../adrs/004-processamento-checkpoint-retomada.md)).
- **RNF13** — Extração de frames com **FFmpeg** (ou equivalente) em `processamento-worker`.
- **RNF24** — `processamento-worker` escala pela **profundidade de fila** no Postgres (jobs claimáveis), com **KEDA**, inclusive **scale-to-zero** quando não há trabalho ([ADR 007](../adrs/007-keda-processamento-worker.md)).

### Progresso, download, leitura de mídia e cache

- **RNF14** — Progresso do processamento é **canônico** em `processamento-api` (PostgreSQL). A **projeção de status** para listagem/paginação fica em `upload` (atualizada pelo tópico `processamento-video-atualizado`; em cancelamento, pelo próprio `upload` ao chamar `processamento-api`). O `bff` **não** compartilha esses bancos e mantém **cache-aside** próprio (Redis) só para leituras de progresso ([ADR 002](../adrs/002-progresso-cache-bff.md)).
- **RNF15** — Download do zip via **URL assinada de leitura**, **sem** bucket público; enquanto o zip existir (retenção em [RF23](02_requisitos-funcionais.md)), o dono pode obter URL utilizável. Autorização: [RF17](02_requisitos-funcionais.md).
- **RNF16** — `processamento-worker` obtém o **vídeo original** apenas via **URL assinada de leitura** emitida por `upload` (tópico `upload-video-atualizado` ou API); sem IAM de leitura direta no bucket de `upload`.
- **RNF17** — A **remoção do vídeo original** é responsabilidade de `upload`, ao consumir o tópico `processamento-video-atualizado` de conclusão do ciclo (`sucesso`, `falha` ou `cancelado`).
- **RNF23** — Gravação do **vídeo original** no frio de `upload` via **URL assinada de escrita** emitida por `upload`; o `bff` **não** faz proxy do corpo da mídia. Chegada do objeto: notificação `OBJECT_FINALIZE` → Pub/Sub → worker de `upload` ([ADR 006](../adrs/006-upload-url-assinada-finalize.md)).

### Qualidade, entrega e operação

- **RNF18** — Código versionado no **GitHub** (org do projeto); mudanças via PR.
- **RNF19** — Testes automatizados; cobertura unitária ≥ **80%** line+branch por assembly (.NET).
- **RNF20** — **CI** automático (lint, testes, Sonar); provisionamento/deploy caros na GCP são **manuais** (janela de demo).
- **RNF21** — Observabilidade com **Datadog** (traces atravessando HTTP e Pub/Sub; logs correlacionáveis por `correlationId`, `userId` e `videoId`, sem PII). Artefatos: [datadog/](../datadog/).
- **RNF22** — E-mail via **SendGrid** ([ADR 005](../adrs/005-sendgrid.md)).
