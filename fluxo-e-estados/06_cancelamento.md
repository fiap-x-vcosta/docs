```mermaid
sequenceDiagram
  actor U as Usuário
  participant Web as Front
  participant Bff as bff
  participant Up as upload
  participant ProcApi as processamento-api
  participant Bus as Pub/Sub
  participant Worker as processamento-worker
  participant FrioProc as Storage frio processamento
  participant FrioUp as Storage frio upload
  participant Quente as Storage quente upload

  alt status aguardando upload
    U->>Web: cancela sessão / sai com confirmação
    Web->>Bff: cancelar (JWT)
    Bff->>Up: cancela sessão
    Up->>Up: status cancelado
    Up->>FrioUp: remove objeto parcial se existir
    Note over Bus: sem processamento e sem e-mail
    Up-->>Bff: aceito
    Bff-->>Web: confirmado
    Web-->>U: status cancelado
  else status enfileirado, extraindo frames ou criando zip
    U->>Web: cancela processamento
    Web->>Bff: cancelar (JWT)
    Bff->>Up: solicita cancelamento
    Up->>Up: status cancelamento solicitado
    Up->>ProcApi: solicita cancelamento
    ProcApi->>Bus: publica tópico cancelamento-solicitado
    Bus->>Worker: consome tópico cancelamento-solicitado
    Worker->>FrioProc: remove frames
    Worker->>Bus: publica tópico processamento-video-atualizado (cancelado)
    Bus->>Up: consome cancelado; remove original e thumbs
    Up->>FrioUp: remove vídeo original
    Up->>Quente: remove thumbs
    Note over Bus: sem notificação por e-mail
    Up-->>Bff: aceito
    Bff-->>Web: confirmado
    Web-->>U: status cancelamento solicitado / cancelado
  end
```
