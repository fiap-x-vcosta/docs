# ADR 006: Aceite de upload via URL assinada e OBJECT_FINALIZE

**Data:** 15 de dezembro de 2026  
**Status:** Aceito  
**Autores:** Victor Costa

## 1. Contexto e Problema

O aceite HTTP que fazia proxy do corpo `web` → `bff` → `upload` → object storage ocupava o `bff` (e a API de `upload`) pelo tempo do transfer de até **1 GB** ([RF21](../especificacao/02_requisitos-funcionais.md)). Em produto real isso degrada latência e capacidade das demais rotas públicas.

Buckets e posse permanecem em [ADR 001](001-storage-multi-tier.md). O problema a ser resolvido aqui é: **Como o cliente entrega o vídeo original sem o `bff` no data path, e como `upload` sabe que o objeto chegou?**

## 2. Decisão

- **Sessão de upload** (`POST` autenticado via `bff` → `upload`): recebe o **tamanho declarado** (`tamanhoBytes`, obrigatório), valida os limites do plano ([RF24](../especificacao/02_requisitos-funcionais.md), [ADR 008](008-assinatura-limites-plano.md)), cria o registro com status **aguardando upload**, object key `{userId}/{videoId}/original` e devolve `videoId`, **URL assinada de escrita** e `expiresAt` ([RF04](../especificacao/02_requisitos-funcionais.md)).
- **URL assinada de escrita** (GCS V4): método PUT; amarrada a bucket + object key; content-type e faixa de tamanho de 0 ao **tamanho declarado** (≤ **1 GiB**), via `x-goog-content-length-range`; validade **15 minutos**. O cliente envia esse header com o mesmo valor assinado. O cliente (front) faz o PUT **direto** no frio de `upload`. O `bff` **não** faz proxy do corpo ([RNF23](../especificacao/03_requisitos-nao-funcionais.md)).
- **Confirmação:** notificação GCS **`OBJECT_FINALIZE`** no bucket frio de originais publica no tópico Pub/Sub **`upload-originais-object-finalize`**. Esse tópico **não** faz parte do [catálogo de eventos](../eventos/catalogo-de-eventos.md) (payload de plataforma; publicador = Storage). Tópico, subscription e DLQ ficam no Terraform do `upload-service` (padrão análogo ao DLQ de inbox).
- O worker de `upload` consome o finalize e promove **aguardando upload** → **em triagem** (idempotente). Finalize após essa transição é no-op. A triagem segue como hoje ([RF05](../especificacao/02_requisitos-funcionais.md)–[RF07](../especificacao/02_requisitos-funcionais.md)).
- **Conferência na triagem:** o worker compara o tamanho real do objeto com o declarado e **rejeita na triagem** se for maior ([RF21](../especificacao/02_requisitos-funcionais.md)). O worker não consulta `assinatura`.
- **TTL de abandono:** sessão em **aguardando upload** sem objeto confirmado e **sem** cancelamento explícito é **removida** após **30 minutos** desde `CriadoEm`. PUT abortado no browser em geral não finaliza o objeto; a URL de escrita expira em 15 min.
- **Cancelamento em aguardando upload:** o dono pode cancelar a sessão (`POST …/cancelamento`); `upload` passa a **cancelado**, remove objeto parcial se existir e **não** chama `processamento`. O registro permanece na listagem.
- **Retomada:** enquanto **aguardando upload**, o dono pode pedir nova URL assinada de escrita para o mesmo `videoId` (`POST …/retomada-upload`) e repetir o PUT (útil se a URL de 15 min expirou ou o PUT falhou). A retomada informa `tamanhoBytes`, que substitui o declarado, e revalida os limites do plano.
- **CORS** no bucket de originais só para a origem do `web` (PUT da URL assinada). Sem ACL pública ([ADR 001](001-storage-multi-tier.md)).
- **Compose local:** o fake-gcs não emite `OBJECT_FINALIZE`; um proxy na frente do emulador publica no Pub/Sub emulator o mesmo contrato após PUT 2xx. O worker só consome a subscription.

## 3. Justificativa

- Tira o `bff` do caminho dos bytes e atende o limite de 1 GB sem ephemeral grande no Autopilot só por causa do proxy.
- `OBJECT_FINALIZE` evita `complete` do front e alinha confirmação ao evento de storage.
- Tópico fora do catálogo preserva o envelope v2 + outbox só para eventos de domínio ([RNF08](../especificacao/03_requisitos-nao-funcionais.md), [ADR 003](003-outbox-inbox.md)).

## 4. Alternativas Consideradas

- **Proxy multipart `web` → `bff` → `upload` → GCS:** simples; ocupa o `bff` com até 1 GiB.
- **`complete` HTTP do cliente após o PUT:** um caminho em local e GCP; acopla confirmação ao front.
- **Poller no worker por sessões `AguardandoUpload`:** dispensa notificação; path distinto só para o compose e atraso artificial.
- **Tamanho conhecido só na triagem:** dispensa o campo na sessão; o usuário enviaria o arquivo inteiro para depois ser barrado pelo limite do plano.
- **MultipartReader “streaming puro” no proxy:** reduz buffer em disco; mantém o `bff` no data path.

## 5. Consequências

### Positivas

- Capacidade do `bff` independente do tamanho do vídeo.
- Contrato único de confirmação (finalize → Pub/Sub) em GCP e, via proxy, no compose.
- TTL cobre abandono sem ação do usuário; cancelamento explícito deixa o item **cancelado** na listagem.
- Retomada reutiliza o mesmo `videoId`/object key sem nova sessão.

### Negativas / Riscos (Mitigações)

- **Cliente declara tamanho menor que o real para contornar o limite do plano.**
  - *Mitigação:* o GCS recusa o PUT acima da faixa assinada; a triagem confere o tamanho real.
- **Overwrite na mesma key enquanto a URL de escrita é válida.**
  - *Mitigação:* URL 15 min; após **em triagem** ignore finalize duplicado; triagem aplica [RF21](../especificacao/02_requisitos-funcionais.md).
- **Sessões órfãs se o usuário fecha a página no meio do PUT.**
  - *Mitigação:* objeto incompleto não finaliza; o front cancela a sessão quando o usuário confirma saída/logout; limpeza residual em 30 min.
- **Emulador local sem finalize nativo.**
  - *Mitigação:* proxy no compose; código do worker idêntico ao da GCP.
