```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant UpApi as upload API
  participant Assin as assinatura
  participant UpWorker as upload worker
  participant FrioUp as Storage frio upload
  participant Quente as Storage quente upload
  participant Bus as PubSub
  participant Inbox as processamento-worker-inbox
  participant Worker as processamento-worker
  participant ProcApi as processamento-api
  participant FrioProc as Storage frio processamento
  participant Notif as notificacao
  participant Auth as autenticacao
  participant SG as SendGrid

  U->>Web: envia vídeo
  Web->>Bff: sessão de upload JWT com tamanhoBytes
  Bff->>UpApi: cria sessão
  UpApi->>Assin: limites do plano por userId
  Assin-->>UpApi: maxVideoMb e maxUploadMbMes
  UpApi->>UpApi: valida tamanho declarado e uso do mês
  Note over UpApi: limite excedido 422, limites indisponíveis 503
  UpApi->>UpApi: status aguardando upload
  UpApi-->>Bff: 202 videoId e URL assinada de escrita
  Bff-->>Web: videoId e uploadUrl
  Web->>FrioUp: PUT original URL assinada
  FrioUp->>Bus: OBJECT_FINALIZE upload-originais-object-finalize
  Bus->>UpWorker: consome finalize
  UpWorker->>UpWorker: status em triagem
  UpWorker->>UpWorker: tamanho real até o declarado e ffprobe triagem OK
  UpWorker->>Quente: grava thumbs 0.jpg a 4.jpg
  UpWorker->>Bus: publica upload-video-atualizado triagem sucesso
  UpWorker->>UpWorker: gera URL assinada de leitura
  UpWorker->>UpWorker: status enfileirado
  UpWorker->>Bus: publica upload-video-atualizado persistencia sucesso
  Bus->>Inbox: consome upload-video-atualizado persistencia sucesso
  Inbox->>Inbox: handoff Enfileirado
  Worker->>FrioUp: GET original via URL assinada
  Worker->>FrioProc: grava primeiro frame
  Worker->>Bus: publica processamento-video-atualizado iniciado
  Bus->>UpWorker: consome iniciado e status extraindo frames
  loop demais frames
    Worker->>FrioProc: grava frame
  end
  Worker->>Bus: publica processamento-video-atualizado criandoZip
  Bus->>UpWorker: consome criandoZip e status criando zip
  Worker->>FrioProc: grava zip
  par limpeza e status
    Worker->>FrioProc: remove frames
    Worker->>Bus: publica processamento-video-atualizado sucesso
  end
  Bus->>UpWorker: consome sucesso e remove original
  UpWorker->>FrioUp: remove vídeo original
  Note over Quente: thumbs de catálogo permanecem
  Bus->>Notif: consome processamento-video-atualizado sucesso
  Notif->>Auth: e-mail por userId
  Notif->>UpApi: metadados do vídeo
  Notif->>SG: e-mail de sucesso
  SG-->>U: notificação de sucesso
  U->>Web: consulta status e download
  Web->>Bff: lista e URL JWT
  Bff->>UpApi: listagem com cursor
  Bff->>ProcApi: URL assinada do zip
  Bff-->>Web: status thumbs e URL
  Web-->>U: download do zip
```
