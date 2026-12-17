```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant Redis as Redis bff
  participant Bus as Pub/Sub
  participant Up as upload
  participant Inbox as processamento-worker-inbox
  participant ProcApi as processamento-api
  participant Worker as processamento-worker
  participant PGP as Postgres processamento
  participant FrioUp as Storage frio upload
  participant FrioProc as Storage frio processamento

  Note over Bus,Inbox: tópico upload-video-atualizado (persistencia/sucesso)
  Bus->>Inbox: consome tópico upload-video-atualizado (persistencia/sucesso)
  Inbox->>PGP: inbox + Enfileirado
  Worker->>PGP: claim lease
  Worker->>FrioUp: GET original via URL assinada
  Worker->>PGP: status extraindo frames + total + checkpoint
  Worker->>Worker: FFmpeg extrai primeiro frame
  Worker->>FrioProc: grava frame
  Worker->>PGP: progresso + checkpoint
  Worker->>Bus: publica tópico processamento-video-atualizado (iniciado)
  Bus->>Up: consome iniciado; status extraindo frames

  loop demais amostras (1 a cada 30 frames da fonte)
    Worker->>Worker: FFmpeg extrai frame
    Worker->>FrioProc: grava frame
    Worker->>PGP: progresso N/total + checkpoint
  end

  U->>Web: consulta listagem
  Web->>Bff: GET lista (JWT, cursor)
  Bff->>Up: página de vídeos (projeção de status + thumbs)
  alt item extraindo frames
    Bff->>Redis: busca progresso em cache
    alt cache miss
      Bff->>ProcApi: progresso N/total
      ProcApi->>PGP: lê progresso canônico
      ProcApi-->>Bff: N/total
      Bff->>Redis: grava cache-aside
    end
  end
  Bff-->>Web: itens + status + progresso opcional + thumbs
  Web-->>U: lista

  Worker->>Bus: publica tópico processamento-video-atualizado (criandoZip)
  Bus->>Up: consome criandoZip; status criando zip
  Worker->>PGP: status criando zip
  Worker->>FrioProc: grava zip
  Worker->>FrioProc: remove frames
  Worker->>PGP: status sucesso + ref. zip
  Worker->>Bus: publica tópico processamento-video-atualizado (sucesso)
  Bus->>Up: consome sucesso; remove original
```
