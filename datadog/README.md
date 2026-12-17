# Datadog — FIAP X

Artefatos as-code de observabilidade ([RNF21](../especificacao/03_requisitos-nao-funcionais.md)): dashboards e monitores em JSON. Importação **manual** (UI ou API); sem Terraform Datadog neste repo.

## Layout

| Pasta | Conteúdo |
|-------|----------|
| [dashboards/](dashboards/) | [Técnico](dashboards/dashboard-tecnico.json) e [negócio](dashboards/dashboard-negocio.json) |
| [monitores/](monitores/) | Cinco monitores multi alert: API, worker, fila e DLQ Pub/Sub |

## Correlação e PII

Propriedades de log canônicas (camelCase), gravadas pelo sink do Datadog sob `Properties`:

- `correlationId` — igual ao header HTTP `X-Request-Id`; também no envelope Pub/Sub `version` **2** e atributo de mensagem
- `userId`
- `videoId`
- `eventName` — nome estável em português para log-based metrics

**Proibido em logs:** e-mail, senha, nome de vídeo/arquivo, URL assinada completa, corpo de provider de e-mail ou qualquer outro PII.

Busca no Log Explorer (exemplos): `@Properties.correlationId:…`, `@Properties.userId:…`, `@Properties.videoId:…`, `@Properties.eventName:upload.video.aceito`.

## Log-based metrics (negócio)

Criar na conta Datadog (UI/API) **antes** de importar o dashboard de negócio. Nomes usados nos widgets:

| Métrica | Filtro (ideia) |
|---------|----------------|
| `fiap_x.autenticacao.usuario.registrado` | `@Properties.eventName:autenticacao.usuario.registrado` |
| `fiap_x.upload.video.aceito` | `@Properties.eventName:upload.video.aceito` |
| `fiap_x.upload.triagem.rejeitada` | `@Properties.eventName:upload.triagem.rejeitada` |
| `fiap_x.processamento.job.sucesso` | `@Properties.eventName:processamento.job.sucesso` |
| `fiap_x.processamento.job.falha` | `@Properties.eventName:processamento.job.falha` |
| `fiap_x.processamento.job.cancelado` | `@Properties.eventName:processamento.job.cancelado` |
| `fiap_x.notificacao.email.enviado` | `@Properties.eventName:notificacao.email.enviado` |
| `fiap_x.notificacao.email.envio_falhou` | `@Properties.eventName:notificacao.email.envio_falhou` |

Tipo sugerido: count a partir de logs.

### Tempos (distribution)

Métricas do tipo **distribution** sobre a propriedade numérica `@Properties.duracaoSegundos` (com percentis habilitados):

| Métrica | Filtro | Significado |
|---------|--------|-------------|
| `fiap_x.upload.video.duracao_total` | `@Properties.eventName:upload.video.concluido` | Do upload aceito até o zip pronto |
| `fiap_x.processamento.job.duracao` | `@Properties.eventName:processamento.job.sucesso` | Do recebimento do job no processamento até o zip pronto |
| `fiap_x.processamento.fase.extraindo_frames.duracao` | `@Properties.eventName:processamento.fase.extraindo_frames` | Duração da fase de extração de frames |
| `fiap_x.processamento.fase.criando_zip.duracao` | `@Properties.eventName:processamento.fase.criando_zip` | Duração da fase de empacotamento do zip |

### Tempos normalizados (distribution)

Métricas do tipo **distribution** (com percentis) que dividem o tempo pela duração ou pelo tamanho do vídeo:

| Métrica | Filtro | Propriedade | Significado |
|---------|--------|-------------|-------------|
| `fiap_x.upload.video.razao_duracao` | `@Properties.eventName:upload.video.concluido` | `@Properties.razaoPorDuracaoVideo` | Tempo upload → zip ÷ duração do vídeo |
| `fiap_x.upload.video.segundos_por_mb` | `@Properties.eventName:upload.video.concluido` | `@Properties.segundosPorMb` | Tempo upload → zip por MB de vídeo |
| `fiap_x.processamento.job.razao_duracao` | `@Properties.eventName:processamento.job.sucesso` | `@Properties.razaoPorDuracaoVideo` | Tempo do job ÷ duração do vídeo |
| `fiap_x.processamento.job.segundos_por_mb` | `@Properties.eventName:processamento.job.sucesso` | `@Properties.segundosPorMb` | Tempo do job por MB de vídeo |
| `fiap_x.processamento.fase.extraindo_frames.razao_duracao` | `@Properties.eventName:processamento.fase.extraindo_frames` | `@Properties.razaoPorDuracaoVideo` | Tempo da fase ÷ duração do vídeo |
| `fiap_x.processamento.fase.extraindo_frames.segundos_por_mb` | `@Properties.eventName:processamento.fase.extraindo_frames` | `@Properties.segundosPorMb` | Tempo da fase por MB de vídeo |
| `fiap_x.processamento.fase.criando_zip.razao_duracao` | `@Properties.eventName:processamento.fase.criando_zip` | `@Properties.razaoPorDuracaoVideo` | Tempo da fase ÷ duração do vídeo |
| `fiap_x.processamento.fase.criando_zip.segundos_por_mb` | `@Properties.eventName:processamento.fase.criando_zip` | `@Properties.segundosPorMb` | Tempo da fase por MB de vídeo |

No dashboard de negócio, o throughput em **MB/s** usa a fórmula `1 / segundos_por_mb` (sem propriedade extra no log).

## Dashboards

- **Técnico:** resumo dos monitores no topo; um grupo por API (`trace.aspnet_core.request.*` + runtime); um grupo de workers (no topo: réplicas ativas do `processamento-worker` via `count_not_null` por `pod_name`; depois uma linha por worker: CPU, RAM e logs `status:error`); grupos Pub/Sub, Cloud SQL, Memorystore e Cloud Storage (3 widgets cada).
- **Negócio:** contagens via métricas `fiap_x.*` acima.

Template variable sugerida após import: `env` (default `prod`).

## Monitores

Todos são **multi alert**: um monitor cobre todos os serviços e dispara um alerta por grupo.

| Arquivo | Grupo | Condição |
|---------|-------|----------|
| `api-taxa-de-erro.json` | `service` (APIs, `env:prod`) | erros / requisições > 5% em 5 min |
| `api-latencia-p95.json` | `service` (APIs, `env:prod`) | p95 > 2s em 10 min |
| `worker-logs-de-erro.json` | `service` (`*-worker`, `env:prod`) | ≥ 1 log `status:error` em 5 min |
| `pubsub-fila.json` | `subscription_id` | `num_undelivered_messages` > 50 em 10 min |
| `pubsub-dlq.json` | `topic_id` (`*-dlq`) | publicação > 0 em 5 min |

APIs: `autenticacao-service`, `upload-service`, `processamento-api`, `bff-service`, `notificacao-service`. Workers: `upload-worker`, `processamento-worker-inbox`, `processamento-worker`, `notificacao-worker`.

Substitua `@webhook-fiap-x-placeholder` pelo handle real da conta (Slack/e-mail). Limiares pensados para janela de demo com pouco tráfego — ajuste se necessário.

## Pré-requisito GCP

Os monitores de DLQ e fila e os blocos Pub/Sub, Cloud SQL, Memorystore e Cloud Storage do dashboard técnico usam métricas do GCP. É necessário a **integração Google Cloud** na conta Datadog com o projeto `fiap-x-vcosta`, com **Cloud Pub/Sub**, **Cloud SQL**, **Cloud Memorystore for Redis** e **Cloud Storage** habilitados na coleta de métricas. Sem a integração, valide DLQ/fila na janela via console GCP.

## Importação

1. Conta Datadog com API Key + Application Key de escrita (não versionar keys neste repo).
2. Criar as log-based metrics da tabela.
3. Dashboards: UI → New Dashboard → Import dashboard JSON, ou `POST /api/v1/dashboard` com o corpo do arquivo.
4. Monitores: `POST /api/v1/monitor` para cada um dos 5 arquivos em `monitores/*.json`.
5. Validar na janela `demo-up` (`DD_ENV=prod`) e ajustar limiares.

Sidecars APM, `DD_SERVICE` e deploy com `DD_API_KEY` vivem nos repositórios de cada serviço e no reusable `deploy` de `actions` — não neste repo.
