```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant UpApi as upload API
  participant UpWorker as upload worker
  participant FrioUp as Storage frio upload
  participant Quente as Storage quente upload
  participant Bus as Pub/Sub
  participant Notif as notificacao
  participant Auth as autenticacao
  participant SG as SendGrid

  U->>Web: envia vídeo
  Web->>Bff: upload (JWT)
  Bff->>UpApi: encaminha upload
  UpApi->>FrioUp: grava vídeo original
  UpApi->>UpApi: status em triagem
  UpApi-->>Bff: 202 videoId
  UpWorker->>UpWorker: triagem OK
  UpWorker->>Quente: tenta gravar thumbs
  Quente-->>UpWorker: falha
  UpWorker->>UpWorker: status falha ao persistir + motivo
  UpWorker->>Bus: publica tópico upload-video-atualizado (triagem/sucesso)
  UpWorker->>Bus: publica tópico upload-video-atualizado (persistencia/falha)
  Bus->>Notif: consome tópico upload-video-atualizado (persistencia/falha)
  Notif->>Auth: e-mail por userId
  Notif->>UpApi: metadados do vídeo
  Notif->>SG: e-mail de falha com motivo
  SG-->>U: notificação de falha
  U->>Web: consulta histórico
  Web->>Bff: lista (JWT, cursor)
  Bff->>UpApi: página de vídeos
  Bff-->>Web: falha ao persistir + motivo
```
