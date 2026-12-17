# 01 — `upload-video-atualizado`

- **Tópico:** `upload-video-atualizado`
- **Escopo:** externo (`processamento-worker-inbox`; `notificacao`)
- **Publicador:** `upload`
- **Quando:** `upload` registra desfecho de triagem ou de persistência do vídeo

## Atributos Pub/Sub

Filtros de subscription (`etapa` + `resultado`). Em toda publicação: atributo `correlationId` (mesmo valor do envelope; não usado em filtro).

```json
[
  {
    "etapa": "triagem",
    "resultado": "sucesso",
    "consumidores": []
  },
  {
    "etapa": "triagem",
    "resultado": "falha",
    "consumidores": ["notificacao"]
  },
  {
    "etapa": "persistencia",
    "resultado": "sucesso",
    "consumidores": ["processamento-worker-inbox"]
  },
  {
    "etapa": "persistencia",
    "resultado": "falha",
    "consumidores": ["notificacao"]
  }
]
```

## Envelope

```json
{
  "eventId": "uuid",
  "type": "upload-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "etapa": "triagem",
    "resultado": "sucesso"
  }
}
```

```json
{
  "eventId": "uuid",
  "type": "upload-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "etapa": "triagem",
    "resultado": "falha",
    "motivo": "string"
  }
}
```

```json
{
  "eventId": "uuid",
  "type": "upload-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "etapa": "persistencia",
    "resultado": "sucesso",
    "signedReadUrl": "string",
    "totalFrames": 0,
    "duracaoSegundos": 0.0,
    "tamanhoBytes": 0
  }
}
```

`totalFrames` (int): quantidade de frames da **fonte**, obtida na triagem; obrigatório em `persistencia`/`sucesso` para o handoff em `processamento-worker-inbox`.

`duracaoSegundos` (número) e `tamanhoBytes` (inteiro): duração e tamanho da mídia; opcionais, enviados em `persistencia`/`sucesso` para `processamento` normalizar o tempo do job nas métricas de negócio. Resolução e demais metadados ficam só na projeção/listagem de `upload`.

```json
{
  "eventId": "uuid",
  "type": "upload-video-atualizado",
  "version": 2,
  "occurredAt": "2026-11-20T00:00:00Z",
  "correlationId": "string",
  "data": {
    "videoId": "uuid",
    "userId": "uuid",
    "etapa": "persistencia",
    "resultado": "falha",
    "motivo": "string"
  }
}
```
