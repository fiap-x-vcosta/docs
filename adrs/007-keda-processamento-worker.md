# ADR 007: Escala do `processamento-worker` com KEDA

**Data:** 17 de dezembro de 2026  
**Status:** Aceito  
**Autores:** Victor Costa

## 1. Contexto e Problema

O sistema processa **mais de um vídeo ao mesmo tempo** ([RF09](../especificacao/02_requisitos-funcionais.md)). O HPA por CPU/memória no `processamento-worker` não reflete a profundidade da fila de jobs no Postgres e mantém réplica ociosa na janela de demo.

O problema a ser resolvido é: **Como escalar o worker sob demanda pela fila real de processamento, inclusive até zero réplicas quando não há trabalho, sem deadlock no handoff e sem a API consumir Pub/Sub?**

## 2. Decisão

- **KEDA** no cluster GKE Autopilot (`infra-k8s`), instalado no ciclo `tf-apply` / `demo-up` e removido com o cluster no `demo-down`.
- **Métrica:** profundidade de trabalho no Postgres de `processamento` — contagem de linhas com status ∈ `Enfileirado` / `ExtraindoFrames` / `CriandoZip` / `CancelamentoSolicitado` (jobs ativos, **com ou sem** lease). Assim o KEDA não escala a zero enquanto um job ainda está em execução sob lease. **Não** usar undelivered do Pub/Sub como critério principal.
- **Scaler:** PostgreSQL do KEDA. Connection string do scaler usa o **IP privado** do Cloud SQL (pods do operator na VPC). A app do worker continua com `Host=127.0.0.1` + Cloud SQL Auth Proxy.
- **Três deployments** (mesma imagem `processamento-service`):
  - **`processamento-api`** — SystemApi HTTP + migrate; **não** consome Pub/Sub.
  - **`processamento-worker-inbox`** — consumer de `upload-video-atualizado` (`persistencia`/`sucesso`) + aceite do handoff (inbox + `Enfileirado`); **replicas fixas = 1** (sem KEDA).
  - **`processamento-worker`** — claim/FFmpeg/checkpoint/outbox + consumer de `cancelamento-solicitado`; KEDA **min = 0**, **max = 10**. HPA por CPU/memória deste worker é removido; o HPA da API permanece.
- Assim a fila no Postgres existe enquanto o inbox estiver no ar, e o scale-to-zero do worker de FFmpeg não impede novos jobs.
- Detalhe de manifests, secret do scaler e flags de hosting: repo [`processamento-service`](https://github.com/fiap-x-vcosta/processamento-service).

## 3. Justificativa

- Alinha escala ao trabalho real (RF09) e corta custo ocioso do FFmpeg (min = 0).
- Inbox dedicado evita deadlock do scale-to-zero **e** mantém a API só HTTP ([RNF11](../especificacao/03_requisitos-nao-funcionais.md)).
- Fila no Postgres é a mesma fonte do lease/claim; evita acoplar escala ao lag do Pub/Sub.
- Custo do inbox ≈ 1 pod leve o tempo todo na janela (aceitável vs. misturar mensageria na API).

## 4. Alternativas Consideradas

- **HPA só por CPU:** simples; não escala com fila parada em I/O e não desce a zero.
- **KEDA por undelivered Pub/Sub:** acorda com mensagem; não mede jobs já enfileirados/reclaim no Postgres.
- **Handoff na `processamento-api`:** resolve o zero com menos deployments; mistura consumer Pub/Sub na API.
- **minReplicas = 1** no worker de FFmpeg: evita deadlock; mantém custo ocioso alto (CPU/ephemeral do FFmpeg).

## 5. Consequências

### Positivas

- Paralelismo sob fila com teto explícito (10).
- Idle ~zero no worker de FFmpeg quando a fila está vazia.
- API permanece só HTTP; papéis claros entre api / inbox / worker.

### Negativas / Riscos (Mitigações)

- **Terceiro deployment** na janela de demo.
  - *Mitigação:* mesma imagem; resources baixos no inbox; some no `demo-down`.
- **Operator KEDA na janela de demo.**
  - *Mitigação:* instala/remove com o cluster; custo ≈ pods pequenos do operator.
- **Secret/connection string do scaler distinta da app.**
  - *Mitigação:* chave dedicada no Secret Manager / Secret k8s; nunca `127.0.0.1` no scaler.
- **Latência cold-start** (0 → 1) do worker de FFmpeg até o primeiro claim.
  - *Mitigação:* aceitável na demo; activation por COUNT ≥ 1.
