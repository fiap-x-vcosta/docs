```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant Up as upload
  participant Redis as Redis bff
  participant ProcApi as processamento-api

  U->>Web: abre lista de vídeos
  Web->>Bff: GET /videos?limit&cursor (JWT)
  Bff->>Up: listagem por cursor (projeção de status + thumbs)
  Up-->>Bff: itens + nextCursor
  loop itens com status extraindo frames
    Bff->>Redis: progresso em cache
    alt cache miss
      Bff->>ProcApi: progresso N/total do videoId
      ProcApi-->>Bff: N/total
      Bff->>Redis: cache-aside
    end
  end
  Note over Web: criando zip — indicador indeterminado (sem N/total)
  alt item sucesso e usuário pede download
    Bff->>ProcApi: URL assinada do zip
  end
  Bff-->>Web: página unificada
  Web-->>U: lista com status thumbs e progresso se extraindo frames
```
