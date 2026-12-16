# Fluxo e estados

Diagramas Mermaid de **sequência** (um arquivo por fluxo; só o diagrama).

| Arquivo | Fluxo |
|---------|--------|
| [01_caminho-feliz.md](01_caminho-feliz.md) | upload → sucesso → download (visão ponta a ponta) |
| [02_caminho-feliz-processamento.md](02_caminho-feliz-processamento.md) | processamento-worker, status e progresso |
| [03_rejeicao-na-triagem.md](03_rejeicao-na-triagem.md) | Rejeição na triagem → e-mail |
| [04_falha-ao-persistir.md](04_falha-ao-persistir.md) | Falha ao persistir → e-mail |
| [05_falha-no-processamento.md](05_falha-no-processamento.md) | Falha no processamento → e-mail |
| [06_cancelamento.md](06_cancelamento.md) | Cancelamento (sem e-mail) |
| [07_listagem.md](07_listagem.md) | Listagem keyset (`prev`/`next` + totais/filtros/sort) + progresso (`processamento-api`) |
