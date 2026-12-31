# ADRs do sistema

Decisões arquiteturais do sistema FIAP X. **Todos os ADRs moram somente neste repositório** (`docs/adrs/`); não criar ADRs nos repos de serviço, infra ou e2e. Limites de mídia e retenção: [RF21–RF24](../especificacao/02_requisitos-funcionais.md).

| ADR | Tema | Status |
|-----|------|--------|
| [001](001-storage-multi-tier.md) | Storage multi-tier / posse de buckets (Standard na demo) | Aceito |
| [002](002-progresso-cache-bff.md) | Progresso canônico + Redis só no `bff` (cache-aside) | Aceito |
| [003](003-outbox-inbox.md) | Outbox + inbox idempotente | Aceito |
| [004](004-processamento-checkpoint-retomada.md) | Split `processamento-api`/`processamento-worker` + checkpoint/retomada | Aceito |
| [005](005-sendgrid.md) | Provider de e-mail SendGrid | Aceito |
| [006](006-upload-url-assinada-finalize.md) | Aceite de upload: URL assinada de escrita + `OBJECT_FINALIZE` | Aceito |
| [007](007-keda-processamento-worker.md) | Escala do `processamento-worker` com KEDA (fila Postgres; inbox sempre on) | Aceito |
| [008](008-assinatura-limites-plano.md) | Bounded context `assinatura`: planos, assinatura, limites do plano e histórico de vigência | Aceito |
| [009](009-backoffice-bff-dedicado.md) | Backoffice com front (`web-admin`) e BFF (`bff-admin`) dedicados; claim `role` | Aceito |
| [010](010-gke-autopilot-tf-destroy.md) | GKE Autopilot, Cloud NAT e ciclo `tf-destroy` | Aceito |
| [011](011-gke-gateway-borda-publica.md) | Gateway do GKE em `api.<domínio>`; paths públicos `/bff` e `/bff-admin` | Aceito |

A numeração dos **ADRs** é sequencial de decisão; pastas temáticas do repo **não** usam prefixo numérico.
