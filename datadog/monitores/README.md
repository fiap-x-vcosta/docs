# Monitores

JSON importável via API `POST /api/v1/monitor` (ou UI). Nomes e mensagens em português. Ajuste `@webhook-fiap-x-placeholder` para o canal de notificação da conta.

## API (taxa de erro + latência p95)

| Arquivo | Serviço | Limiar sugerido |
|---------|---------|-----------------|
| `api-*-taxa-de-erro.json` | 5 APIs | > 5% / 5 min |
| `api-*-latencia-p95.json` | 5 APIs | > 1s (`autenticacao`) ou > 2s (demais) / 10 min |

Serviços: `autenticacao-service`, `upload-service`, `processamento-api`, `bff-service`, `notificacao-service`.

## Worker (logs de erro)

| Arquivo | Serviço |
|---------|---------|
| `worker-*-logs-de-erro.json` | `upload-worker`, `processamento-worker`, `notificacao-worker` |

## Pub/Sub

| Arquivo | Sinal |
|---------|-------|
| `pubsub-fila-*.json` | `num_undelivered_messages` > 50 / 10 min |
| `pubsub-dlq-*.json` | publicação no tópico `*-dlq` > 0 / 5 min |

Pré-requisito: integração Google Cloud no Datadog (projeto `fiap-x-vcosta`).
