```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant Up as upload
  participant Redis as Redis bff
  participant ProcApi as processamento-api

  U->>Web: abre / filtra / ordena / pagina a lista
  Web->>Bff: GET /videos?limit&cursor&sort&nome&status (JWT)
  Bff->>Up: mesma query (projeção + thumbs)
  Up-->>Bff: items + nextCursor + prevCursor + totalCount + totalPages + limit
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
  Web-->>U: lista com status thumbs progresso e pager
```

Contrato de query/resposta: [RF14 — Listagem](../especificacao/02_requisitos-funcionais.md#listagem--query-e-resposta).
