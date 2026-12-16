# ADR 001: Storage multi-tier e posse de buckets

**Data:** 20 de novembro de 2026  
**Atualizado:** 15 de dezembro de 2026  
**Status:** Aceito  
**Autores:** Victor Costa

## 1. Contexto e Problema

O ciclo trata vídeo original, frames, zip e thumbs com perfis de acesso distintos ([RNF03](../especificacao/03_requisitos-nao-funcionais.md), [RNF07](../especificacao/03_requisitos-nao-funcionais.md)). Misturar tudo num único bucket público ou compartilhar IAM de escrita entre serviços acopla posse e custo. Classes com retenção mínima (Nearline/Coldline) geram early delete na demo-up/down no mesmo dia.

O problema a ser resolvido é: **Como organizar object storage frio/quente, posse por serviço e provisionamento na demo GCP?**

## 2. Decisão

- **Três buckets de mídia** (nomes finais no Terraform de cada dono), sempre **separados**:
  - **Frio `upload`:** vídeo original (ex. nomes `fiap-x-upload-originais`).
  - **Quente `upload`:** thumbs de catálogo (ex. `fiap-x-upload-thumbs`).
  - **Frio `processamento`:** frames e zip.
- **Classe GCP no MVP (demo):** **Standard** nos três buckets. Motivo: a infra sobe e desce **no mesmo dia**; Nearline (mín. 30 dias) e Coldline (mín. 90 dias) cobram early delete ao apagar antes do mínimo — na demo isso custa mais que Standard pró-rata.
- **Produto real (fora do MVP acadêmico):** frio em **Nearline** ou **Coldline** conforme frequência de acesso e retenção real; quente de thumbs permanece **Standard** (ou equivalente de acesso frequente).
- **Front estático** (`web`): bucket/hosting **separado**, sem mídia de domínio.
- **Posse:** só o serviço dono grava/apaga no próprio bucket ([RNF07](../especificacao/03_requisitos-nao-funcionais.md)). `processamento-worker` lê o original só via **URL assinada de leitura** emitida por `upload` ([RNF16](../especificacao/03_requisitos-nao-funcionais.md)).
- **Aceite do original:** o cliente grava `{userId}/{videoId}/original` no frio de `upload` com **URL assinada de escrita** (V4; PUT; validade **15 minutos**; content-type e teto ≤ 1 GiB). O `bff` e a API de `upload` **não** fazem proxy do corpo ([RNF23](../especificacao/03_requisitos-nao-funcionais.md), [RF04](../especificacao/02_requisitos-funcionais.md)).
- **Confirmação do objeto:** notificação GCS `OBJECT_FINALIZE` no bucket frio de originais publica no tópico Pub/Sub `upload-originais-object-finalize` (fora do [catálogo de eventos](../eventos/catalogo-de-eventos.md); TF e subscription no `upload-service`). O worker de `upload` consome e promove **aguardando upload** → **em triagem** (idempotente). Finalize após essa transição é no-op.
- **TTL de abandono:** sessão em **aguardando upload** sem objeto confirmado é removida após **30 minutos** desde `CriadoEm` (PUT abortado ou nunca iniciado). Não há cancelamento de produto nesse status — só a limpeza por TTL. A URL de escrita expira antes (15 min), então PUT tardio após abandono falha na assinatura.
- **Thumbs:** o worker de `upload` gera até cinco JPEGs na triagem (seek aproximado interno) e grava no próprio quente — sem GET em `processamento-api`, sem URL de frame no barramento e sem escrita cross-bucket. Chaves: `{userId}/{videoId}/original` no frio; `{userId}/{videoId}/thumbs/{index}.jpg` no quente com `index` em `0..4`. Listagem devolve URLs `GET /upload/videos/{id}/thumbs/{index}`.
- **Sem ACL pública** nos buckets de mídia. CORS no bucket de originais só para a origem do `web` (PUT da URL assinada). Download do zip e leitura do original entre serviços: **URLs assinadas de leitura** ([RNF15](../especificacao/03_requisitos-nao-funcionais.md), [RNF16](../especificacao/03_requisitos-nao-funcionais.md)).
- **Lifecycle de domínio:** zip com retenção de **7 dias** após sucesso ([RF23](../especificacao/02_requisitos-funcionais.md)); original e frames removidos ao concluir o ciclo ([RF19](../especificacao/02_requisitos-funcionais.md)); thumbs removidas por `upload` em falha/cancelamento e mantidas em sucesso.
- **Chaves determinísticas** no frio de `processamento` (ex. `{videoId}/frames/{indice}.jpg`, `{videoId}/frames.zip`) para retomada idempotente ([ADR 004](004-processamento-checkpoint-retomada.md)).
- **Provisionamento:** cada serviço sobe/desce **os próprios** buckets no TF do repo (demo-up/down do serviço ou orquestração no `e2e`). **Sem** módulo compartilhado `infra-storage`.

## 3. Justificativa

- Buckets separados preservam posse e IAM por domínio.
- Standard na demo evita early delete de Nearline/Coldline no tear-down do mesmo dia.
- Thumbs na triagem desacoplam a listagem da fila de processamento e mantêm a gravação só em `upload`.

## 4. Alternativas Consideradas

- **Proxy multipart `web` → `bff` → `upload` → GCS:** simples; ocupa o `bff` com o corpo de até 1 GiB.
- **`complete` HTTP do cliente após o PUT:** funciona local e na GCP; acopla confirmação ao front em vez do evento de storage.
- **Um bucket único com prefixos:** simples; mistura posse, IAM e lifecycle.
- **Módulo `infra-storage` compartilhado:** centraliza; desnecessário com um dono por bucket.
- **Nearline/Coldline no frio já no MVP:** mais barato em armazenamento contínuo; inadequado quando a demo apaga tudo no mesmo dia (early delete).
- **Thumbs escritas por `processamento-worker` no quente de `upload`:** atalho; viola posse cross-domínio.
- **Thumb via GET em `processamento-api` após `iniciado`:** acopla catálogo à fila de frames; atrasa a listagem.
- **`frameReadUrl` no evento `iniciado`:** conveniente; expõe URL no barramento e acopla validade do link ao Pub/Sub.

## 5. Consequências

### Positivas

- Custo de demo alinhado ao tempo real de existência dos objetos.
- Leitura do original entre serviços só via URL assinada de leitura; escrita do original pelo cliente via URL assinada; thumbs só no domínio `upload`.
- TF por serviço espelha a posse (inclui tópico de finalize do bucket).
- Listagem pode mostrar thumbs assim que a triagem conclui.
- O `bff` permanece fora do data path da mídia.

### Negativas / Riscos (Mitigações)

- **Standard no frio custa mais que Nearline se os buckets ficarem ligados por semanas.**
  - *Mitigação:* demo-up/down no mesmo dia; em produto real migrar frio para Nearline/Coldline.
- **Extração de thumbs na triagem usa CPU no worker de `upload`.**
  - *Mitigação:* seek aproximado (não frame-exato); no máximo cinco JPEGs; triagem assíncrona fora do request HTTP.
- **Overwrite na mesma object key enquanto a URL de escrita não expirou.**
  - *Mitigação:* URL válida por 15 min; após **em triagem** ignore finalize duplicado; triagem aplica [RF21](../especificacao/02_requisitos-funcionais.md).
- **Abandono do PUT (fechar a página / cancelar no browser).**
  - *Mitigação:* PUT incompleto não finaliza o objeto; sessão órfã sai em 30 min; sem cancelamento de produto em **aguardando upload**.
- **Emulador local sem `OBJECT_FINALIZE` nativo.**
  - *Mitigação:* no compose, proxy na frente do fake-gcs publica no Pub/Sub emulator o mesmo contrato; o worker só consome a subscription.
