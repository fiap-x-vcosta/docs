# Datadog — FIAP X

Artefatos as-code de observabilidade ([RNF21](../especificacao/03_requisitos-nao-funcionais.md)): dashboards e monitores em JSON. Importação **manual** (UI ou API); sem Terraform Datadog neste repo.

## Layout

| Pasta | Conteúdo |
|-------|----------|
| [dashboards/](dashboards/) | Dashboard técnico e de negócio (placeholders até o preenchimento dos widgets) |
| [monitores/](monitores/) | Monitores de API, worker, DLQ e fila Pub/Sub |

## Correlação e PII

Propriedades de log canônicas (camelCase):

- `correlationId` — igual ao header HTTP `X-Request-Id`; também no envelope Pub/Sub `version` **2** e atributo de mensagem
- `userId`
- `videoId`
- `eventName` — nome estável em português para log-based metrics

**Proibido em logs:** e-mail, senha, nome de vídeo/arquivo, URL assinada completa, corpo de provider de e-mail ou qualquer outro PII.

Busca no Log Explorer (exemplos): `@correlationId:…`, `@userId:…`, `@videoId:…`, `@eventName:upload.video.aceito`.

## Log-based metrics (negócio)

Criar na conta Datadog (UI/API) a partir dos `eventName` emitidos pelos serviços. Nomes sugeridos:

| Métrica | Filtro (ideia) |
|---------|----------------|
| `fiap_x.autenticacao.usuario.registrado` | `@eventName:autenticacao.usuario.registrado` |
| `fiap_x.upload.video.aceito` | `@eventName:upload.video.aceito` |
| `fiap_x.upload.triagem.rejeitada` | `@eventName:upload.triagem.rejeitada` |
| `fiap_x.processamento.job.sucesso` | `@eventName:processamento.job.sucesso` |
| `fiap_x.processamento.job.falha` | `@eventName:processamento.job.falha` |
| `fiap_x.processamento.job.cancelado` | `@eventName:processamento.job.cancelado` |
| `fiap_x.notificacao.email.enviado` | `@eventName:notificacao.email.enviado` |
| `fiap_x.notificacao.email.envio_falhou` | `@eventName:notificacao.email.envio_falhou` |

Tempos médios (upload → zip, duração de job): só entram no dashboard de negócio se a métrica existir; caso contrário o widget fica omitido e a limitação fica anotada no JSON/`description`.

## Monitores previstos

- **API** (`autenticacao-service`, `upload-service`, `processamento-api`, `bff-service`, `notificacao-service`): taxa de erro; latência p95
- **Worker** (`upload-worker`, `processamento-worker`, `notificacao-worker`): logs de erro
- **Pub/Sub:** DLQ com mensagens; fila grande (`num_undelivered_messages` nas subscriptions)

## Pré-requisito GCP

Monitores de DLQ e fila usam métricas do Pub/Sub. É necessário a **integração Google Cloud** na conta Datadog com o projeto `fiap-x-vcosta` e permissão de leitura das métricas Pub/Sub. Sem a integração, validar DLQ/fila na janela via console GCP.

## Importação

1. Conta Datadog com `DD_API_KEY` / Application Key de escrita (não versionar keys neste repo).
2. Dashboards: UI → New Dashboard → Import dashboard JSON, ou API `POST /api/v1/dashboard`.
3. Monitores: UI → New Monitor → import/JSON, ou API `POST /api/v1/monitor`.
4. Criar as log-based metrics da tabela acima antes de popular widgets de negócio que as referenciem.
5. Ajustar limiares na janela de demo (tráfego baixo).

Sidecars APM, `DD_SERVICE` e deploy com `DD_API_KEY` vivem nos repositórios de cada serviço e no reusable `deploy` de `actions` — não neste repo.
