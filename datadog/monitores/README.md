# Monitores (placeholders)

JSON por monitor será adicionado na continuação da observabilidade. Conjunto previsto:

| Arquivo (futuro) | Escopo |
|------------------|--------|
| `api-*-taxa-de-erro.json` | Uma API por arquivo |
| `api-*-latencia-p95.json` | Uma API por arquivo |
| `worker-*-logs-de-erro.json` | Um worker por arquivo |
| `pubsub-dlq-*.json` | Uma DLQ por arquivo |
| `pubsub-fila-*.json` | Subscriptions com risco de backlog |

Ver [../README.md](../README.md) para limiares sugeridos e pré-requisito da integração GCP.
