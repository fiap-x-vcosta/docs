# ADR 008: Bounded context `assinatura` e limites do plano

**Data:** 22 de dezembro de 2026  
**Status:** Aceito  
**Autores:** Victor Costa

## 1. Contexto e Problema

O FIAP X é tratado como produto de processamento de mídia por assinatura. Volume de upload, armazenamento de zips, prioridade de processamento e teto de retenção variam conforme o que o usuário contratou. Esses valores são dado **comercial**, não de identidade (`autenticacao`) nem de mídia (`upload`, `processamento`), e precisam ser alteráveis sem deploy.

O problema a ser resolvido é: **Onde vivem os planos e o que cada usuário tem direito a usar, e como os serviços que aplicam esses limites obtêm o valor vigente?**

## 2. Decisão

- **Novo bounded context `assinatura`** (repositório `assinatura-service`): PostgreSQL próprio; Service Kubernetes ClusterIP `assinatura`; sem HTTPRoute público. Sem object storage, FFmpeg, e-mail ou Pub/Sub.
- **Plano** é identificado por **nome único** (`minimo`, `padrao`, `maximo`, …) e carrega os **limites do plano**. O plano default é `minimo`. Editar um plano atualiza esses limites.
- **Limites do plano**:
  - `maxUploadMbMes` — volume mensal de upload: soma em MB dos vídeos enviados no mês, conforme a [regra de contagem](../especificacao/02_requisitos-funcionais.md#uso-mensal-de-upload);
  - `maxVideoMb` — tamanho máximo de cada vídeo em MB, sem exceder o limite técnico do [RF21](../especificacao/02_requisitos-funcionais.md);
  - `maxZipsRetidosMb` — armazenamento de zips: soma em MB dos zips do usuário retidos ao mesmo tempo;
  - `maxRetencaoDias` — teto da retenção do zip em dias;
  - `classePrioridade` — classe de prioridade na fila de processamento: inteiro ≥ 0; **menor valor = maior prioridade** (P0 é a máxima).
- **Amostragem de frames** não é limite do plano; o custo dela é contido pelos limites em MB.
- **Assinatura** por `userId`: vínculo de um usuário a um **plano**. Os limites efetivos são os do plano. Cada usuário tem exatamente uma assinatura. Não há cancelamento: o administrador **troca o plano** no backoffice ([ADR 009](009-backoffice-bff-dedicado.md)).
- **Criação da assinatura:** no registro da conta, `autenticacao` chama de forma síncrona a SystemApi `POST /system/assinatura/assinaturas` (`X-Service-Key`). A assinatura nasce no plano `minimo`. Se a criação falhar (timeout ou 5xx), o registro responde **503**.
- **Atribuição self-serve por pagamento** é objeto de ADR próprio.
- **Consulta de limites:** SystemApi `GET /system/assinatura/limites/{userId}` (`X-Service-Key`), síncrona, devolve os limites efetivos do usuário. Operações de administração também são SystemApi, consumidas só pelo `bff-admin`.
- **Histórico de vigência:** `assinatura` registra, com data de início em UTC, cada plano atribuído a um usuário e cada conjunto de limites de um plano, na mesma transação da mudança. Os registros não são alterados nem removidos, inclusive quando o plano é excluído.
- **Consulta de histórico:** SystemApi `GET /system/assinatura/historico/{userId}` (`X-Service-Key`) devolve, por mês-calendário em UTC, o plano e o `maxUploadMbMes` vigentes **ao fim do mês** (no corrente, os atuais), desde o mês de criação da assinatura.
- **Quem aplica cada limite:** o serviço dono da operação limitada (aceite do upload, retenção do zip, fila de processamento). `assinatura` só informa; não bloqueia operações de outros serviços.
- **Aceite do upload:** `upload` consulta os limites ao criar ou retomar a sessão e aplica `maxVideoMb` e `maxUploadMbMes` sobre o tamanho declarado ([ADR 006](006-upload-url-assinada-finalize.md)). Limite excedido responde **422**.
- **Uso mensal:** calculado por `upload`, dono dos vídeos, e exposto na SystemApi `GET /system/upload/usuarios/{userId}/uso` (`X-Service-Key`). O `bff` combina uso e histórico em **Meu Plano** ([RF29](../especificacao/02_requisitos-funcionais.md)).
- **Fail-closed:** se a consulta de limites falhar (timeout ou 5xx) ou o usuário não tiver assinatura (404), a operação síncrona que depende dela responde **503**; não há fallback para os limites do `minimo`.

## 3. Justificativa

- Identidade (`autenticacao`) e regra comercial evoluem em ritmos e com donos diferentes; misturar plano na conta acopla login a cobrança.
- Limites no próprio plano mantêm um único conjunto vigente por oferta comercial.
- Assinatura apontando para o plano faz todo assinante desse plano usar os mesmos limites em operação.
- Todo usuário nasce com assinatura: a consulta de limites sempre tem um dono e um plano.
- Limites em MB acompanham o custo real de storage e processamento, que cresce com o tamanho do vídeo e do zip, não com a quantidade de envios.
- Um único dono dos limites evita que `upload` e `processamento` repliquem tabelas de plano.
- O histórico de vigência preserva o que o usuário tinha em cada mês, mesmo após troca de plano ou edição dos limites.
- Fail-closed garante que nenhum limite aplicado diverge do contratado e mantém o custo de mídia sob controle quando `assinatura` está indisponível.

## 4. Alternativas Consideradas

- **Plano e cota no `autenticacao`:** menos um serviço; mistura identidade com regra comercial e amplia o raio de mudança do emissor de JWT.
- **Limites em configuração estática (env/Secret):** simples; exige deploy para mudar plano e não permite plano por usuário.
- **Tabela de planos em `upload`:** evita chamada HTTP; `processamento` passaria a depender do banco de `upload` ou de cópia própria.
- **Cotas por quantidade (vídeos ativos, uploads por mês):** simples de contar; não refletem o custo de um vídeo grande nem de um zip com muitos frames.
- **Amostragens permitidas por plano:** controla o tamanho do zip indiretamente; restringe a escolha do usuário sem limitar o custo de fato.
- **Fallback para o `minimo` em falha de consulta:** mantém uploads aceitos; aplica silenciosamente limites diferentes do contratado.
- **Plano e limite gravados em `upload` a cada envio:** dispensa o histórico em `assinatura`; meses sem envio ficariam sem plano e `upload` replicaria dado comercial.
- **Usuário sem assinatura = plano `minimo` na consulta:** dispensa gravar a assinatura no registro; a listagem do backoffice precisaria inferir o plano default em vez de lê-lo.

## 5. Consequências

### Positivas

- Novos planos e ajustes de limite sem deploy, pelo backoffice.
- Contrato único de consulta (`limites/{userId}`) para todos os serviços que aplicam limites.

### Negativas / Riscos (Mitigações)

- **Mais um serviço com Cloud SQL na janela de demo.**
  - *Mitigação:* instância mínima no Terraform do serviço; sobe e cai com `demo-up` / `demo-down`.
- **Disponibilidade do `assinatura` passa a condicionar o registro de conta e o aceite de upload.**
  - *Mitigação:* consulta e criação leves por chave primária, timeout curto e réplicas com HPA; erro 503 explícito ao cliente.
- **Editar um plano altera imediatamente os limites de todos os assinantes.**
  - *Mitigação:* edição restrita ao administrador; meses encerrados preservam os limites da época.
- **Assinaturas anteriores ao histórico de vigência não têm registro das mudanças passadas.**
  - *Mitigação:* o histórico inicial assume o plano e os limites vigentes na migração, desde a criação da assinatura.
