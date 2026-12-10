```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant UpApi as upload API
  participant UpWorker as upload worker
  participant FrioUp as Storage frio upload
  participant PGU as Postgres upload
  participant Bus as Pub/Sub
  participant Notif as notificacao
  participant Auth as autenticacao
  participant SG as SendGrid

  U->>Web: envia vídeo
  Web->>Bff: upload (JWT)
  Bff->>UpApi: encaminha upload
  UpApi->>FrioUp: grava vídeo original
  UpApi->>PGU: status em triagem
  UpApi-->>Bff: 202 videoId
  UpWorker->>UpWorker: triagem rejeita
  UpWorker->>FrioUp: remove vídeo original
  UpWorker->>PGU: status rejeitado na triagem + motivo
  UpWorker->>Bus: publica tópico upload-video-atualizado (triagem/falha)
  Bus->>Notif: consome tópico upload-video-atualizado (triagem/falha)
  Notif->>Auth: e-mail por userId
  Notif->>UpApi: metadados do vídeo
  Notif->>SG: e-mail de falha com motivo
  SG-->>U: notificação de falha
  U->>Web: consulta histórico
  Web->>Bff: lista (JWT, cursor)
  Bff->>UpApi: página de vídeos
  Bff-->>Web: rejeitado + motivo
```
