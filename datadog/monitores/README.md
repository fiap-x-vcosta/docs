# Monitores

JSON importável via API `POST /api/v1/monitor` (ou UI). Nomes e mensagens em português. Ajuste `@webhook-fiap-x-placeholder` para o canal de notificação da conta.

Todos são **multi alert**: um monitor cobre todos os serviços e dispara um alerta por grupo (`service`, `subscription_id` ou `topic_id`).

| Arquivo | Grupo | Condição |
|---------|-------|----------|
| `api-taxa-de-erro.json` | `service` (APIs, `env:prod`) | erros / requisições > 5% em 5 min |
| `api-latencia-p95.json` | `service` (APIs, `env:prod`) | p95 > 2s em 10 min |
| `worker-logs-de-erro.json` | `service` (`*-worker`, `env:prod`) | ≥ 1 log `status:error` em 5 min |
| `pubsub-fila.json` | `subscription_id` | `num_undelivered_messages` > 50 em 10 min |
| `pubsub-dlq.json` | `topic_id` (`*-dlq`) | publicação > 0 em 5 min |

APIs: `autenticacao-service`, `upload-service`, `processamento-api`, `bff-service`, `notificacao-service`. Workers: `upload-worker`, `processamento-worker`, `notificacao-worker`.

Pré-requisito dos monitores Pub/Sub: integração Google Cloud no Datadog (projeto `fiap-x-vcosta`).
