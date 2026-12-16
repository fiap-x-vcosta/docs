```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant UpApi as upload API
  participant UpWorker as upload worker
  participant FrioUp as Storage frio upload
  participant Notify as OBJECT_FINALIZE
  participant Quente as Storage quente upload
  participant Bus as Pub/Sub
  participant Worker as processamento-worker
  participant ProcApi as processamento-api
  participant FrioProc as Storage frio processamento
  participant Notif as notificacao
  participant Auth as autenticacao
  participant SG as SendGrid

  U->>Web: envia vídeo
  Web->>Bff: sessão de upload (JWT)
  Bff->>UpApi: cria sessão
  UpApi->>UpApi: status aguardando upload
  UpApi-->>Bff: 202 videoId + URL assinada de escrita
  Bff-->>Web: videoId + uploadUrl
  Web->>FrioUp: PUT original (URL assinada)
  FrioUp->>Notify: OBJECT_FINALIZE
  Notify->>Bus: tópico upload-originais-object-finalize
  Bus->>UpWorker: consome finalize
  UpWorker->>UpWorker: status em triagem
  UpWorker->>UpWorker: ffprobe triagem OK
  UpWorker->>Quente: grava thumbs 0.jpg … 4.jpg
  UpWorker->>Bus: publica tópico upload-video-atualizado (triagem/sucesso)
  UpWorker->>UpWorker: gera URL assinada de leitura
  UpWorker->>UpWorker: status enfileirado
  UpWorker->>Bus: publica tópico upload-video-atualizado (persistencia/sucesso)
  Bus->>Worker: consome tópico upload-video-atualizado (persistencia/sucesso)
  Worker->>FrioUp: GET original via URL assinada
  Worker->>FrioProc: grava primeiro frame
  Worker->>Bus: publica tópico processamento-video-atualizado (iniciado)
  Bus->>UpWorker: consome iniciado; status processando
  loop demais frames
    Worker->>FrioProc: grava frame
  end
  Worker->>FrioProc: grava zip
  par limpeza e status
    Worker->>FrioProc: remove frames
    Worker->>Bus: publica tópico processamento-video-atualizado (sucesso)
  end
  Bus->>UpWorker: consome sucesso; remove original
  UpWorker->>FrioUp: remove vídeo original
  Note over Quente: thumbs de catálogo permanecem
  Bus->>Notif: consome tópico processamento-video-atualizado (sucesso)
  Notif->>Auth: e-mail por userId
  Notif->>UpApi: metadados do vídeo
  Notif->>SG: e-mail de sucesso
  SG-->>U: notificação de sucesso
  U->>Web: consulta status / download
  Web->>Bff: lista / URL (JWT)
  Bff->>UpApi: listagem com cursor
  Bff->>ProcApi: URL assinada do zip
  Bff-->>Web: status + thumbs + URL
  Web-->>U: download do zip
```
