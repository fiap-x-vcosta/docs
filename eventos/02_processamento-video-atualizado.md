# 02 — `processamento-video-atualizado`

- **Tópico:** `processamento-video-atualizado`
- **Escopo:** externo (`upload`; `notificacao`)
- **Publicador:** `processamento-worker`
- **Quando:** `processamento-worker` registra mudança de status do processamento (`iniciado`, `criandoZip`, `sucesso`, `falha`, `cancelado`)
- **Efeito em `upload`:** `iniciado` → projeção **extraindo frames**; `criandoZip` → **criando zip**; `sucesso` / `falha` / `cancelado` disparam limpeza do original e, em falha/cancelamento, das thumbs ([RF19](../especificacao/02_requisitos-funcionais.md))

## Atributos Pub/Sub

Filtros de subscription (`status`). Em toda publicação: atributo `correlationId` (mesmo valor do envelope; não usado em filtro).

```json
[
  {
    "status": "iniciado",
    "consumidores": ["upload"]
  },
  {
    "status": "criandoZip",
    "consumidores": ["upload"]
  },
  {
    "status": "sucesso",
    "consumidores": ["upload", "notificacao"]
  },
  {
    "status": "falha",
    "consumidores": ["upload", "notificacao"]
  },
  {
    "status": "cancelado",
    "consumidores": ["upload"]
  }
]
```

## Envelope

```json
{
  "eventId": "uuid",
  "type": "processamento-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "status": "iniciado"
  }
}
```

```json
{
  "eventId": "uuid",
  "type": "processamento-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "status": "criandoZip"
  }
}
```

```json
{
  "eventId": "uuid",
  "type": "processamento-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "status": "sucesso",
    "zipObjectKey": "string"
  }
}
```

```json
{
  "eventId": "uuid",
  "type": "processamento-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "status": "falha",
    "motivo": "string"
  }
}
```

```json
{
  "eventId": "uuid",
  "type": "processamento-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "status": "cancelado"
  }
}
```
