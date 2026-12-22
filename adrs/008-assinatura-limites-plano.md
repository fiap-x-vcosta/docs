# ADR 008: Bounded context `assinatura` e limites do plano

**Data:** 22 de dezembro de 2026  
**Status:** Aceito  
**Autores:** Victor Costa

## 1. Contexto e Problema

O FIAP X é tratado como produto de processamento de mídia por assinatura. Volume de upload, armazenamento de zips, prioridade de processamento e teto de retenção variam conforme o que o usuário contratou. Esses valores são dado **comercial**, não de identidade (`autenticacao`) nem de mídia (`upload`, `processamento`), e precisam ser alteráveis sem deploy.

O problema a ser resolvido é: **Onde vivem os planos e o que cada usuário tem direito a usar, e como os serviços que aplicam esses limites obtêm o valor vigente?**

## 2. Decisão

- **Novo bounded context `assinatura`** (repositório `assinatura-service`): PostgreSQL próprio; Service Kubernetes ClusterIP `assinatura`; sem HTTPRoute público. Sem object storage, FFmpeg, e-mail ou Pub/Sub.
- **Plano** é identificado por **nome único** (`minimo`, `padrao`, `maximo`, …) e é **versionado**: editar um plano cria uma nova **versão do plano**; versões anteriores não são reescritas. A versão **vigente** é a mais recente. O plano default é `minimo`.
- **Limites do plano** (por versão):
  - `maxUploadMbMes` — volume mensal de upload: soma em MB dos vídeos enviados no mês;
  - `maxVideoMb` — tamanho máximo de cada vídeo em MB, sem exceder o limite técnico do [RF21](../especificacao/02_requisitos-funcionais.md);
  - `maxZipsRetidosMb` — armazenamento de zips: soma em MB dos zips do usuário retidos ao mesmo tempo;
  - `maxRetencaoDias` — teto da retenção do zip em dias;
  - `classePrioridade` — classe de prioridade na fila de processamento: inteiro ≥ 0; **menor valor = maior prioridade** (P0 é a máxima).
- **Amostragem de frames** não é limite do plano; o custo dela é contido pelos limites em MB.
- **Assinatura** por `userId`: vínculo de um usuário a um **plano**, não a uma versão. Os limites efetivos são sempre os da versão vigente. Cada usuário tem exatamente uma assinatura. Não há cancelamento: o administrador **troca o plano** no backoffice ([ADR 009](009-backoffice-bff-dedicado.md)).
- **Criação da assinatura:** no registro da conta, `autenticacao` chama de forma síncrona a SystemApi `POST /system/assinatura/assinaturas` (`X-Service-Key`). A assinatura nasce no plano `minimo`. Se a criação falhar (timeout ou 5xx), o registro responde **503**.
- **Atribuição self-serve por pagamento** é objeto de ADR próprio.
- **Consulta de limites:** SystemApi `GET /system/assinatura/limites/{userId}` (`X-Service-Key`), síncrona, devolve os limites efetivos do usuário. Operações de administração também são SystemApi, consumidas só pelo `bff-admin`.
- **Quem aplica cada limite:** o serviço dono da operação limitada (aceite do upload, retenção do zip, fila de processamento). `assinatura` só informa; não bloqueia operações de outros serviços.
- **Fail-closed:** se a consulta de limites falhar (timeout ou 5xx), a operação síncrona que depende dela responde **503**; não há fallback para os limites do `minimo`.

## 3. Justificativa

- Identidade (`autenticacao`) e regra comercial evoluem em ritmos e com donos diferentes; misturar plano na conta acopla login a cobrança.
- Versionar o plano preserva o histórico do que foi oferecido, sem reescrever registros passados.
- Assinatura seguindo a versão vigente mantém um único conjunto de limites por plano em operação.
- Todo usuário nasce com assinatura: a consulta de limites sempre tem um dono e um plano.
- Limites em MB acompanham o custo real de storage e processamento, que cresce com o tamanho do vídeo e do zip, não com a quantidade de envios.
- Um único dono dos limites evita que `upload` e `processamento` repliquem tabelas de plano.
- Fail-closed garante que nenhum limite aplicado diverge do contratado e mantém o custo de mídia sob controle quando `assinatura` está indisponível.

## 4. Alternativas Consideradas

- **Plano e cota no `autenticacao`:** menos um serviço; mistura identidade com regra comercial e amplia o raio de mudança do emissor de JWT.
- **Limites em configuração estática (env/Secret):** simples; exige deploy para mudar plano e não permite plano por usuário.
- **Tabela de planos em `upload`:** evita chamada HTTP; `processamento` passaria a depender do banco de `upload` ou de cópia própria.
- **Cotas por quantidade (vídeos ativos, uploads por mês):** simples de contar; não refletem o custo de um vídeo grande nem de um zip com muitos frames.
- **Amostragens permitidas por plano:** controla o tamanho do zip indiretamente; restringe a escolha do usuário sem limitar o custo de fato.
- **Fallback para o `minimo` em falha de consulta:** mantém uploads aceitos; aplica silenciosamente limites diferentes do contratado.
- **Assinatura presa à versão atribuída:** previsível para cada cliente; multiplica conjuntos de limites ativos e exige migração manual a cada edição.
- **Usuário sem assinatura = plano `minimo` na consulta:** dispensa gravar a assinatura no registro; a listagem do backoffice precisaria inferir o plano default em vez de lê-lo.

## 5. Consequências

### Positivas

- Novos planos e ajustes de limite sem deploy, pelo backoffice.
- Histórico de versões para cada mudança comercial.
- Contrato único de consulta (`limites/{userId}`) para todos os serviços que aplicam limites.

### Negativas / Riscos (Mitigações)

- **Mais um serviço com Cloud SQL na janela de demo.**
  - *Mitigação:* instância mínima no Terraform do serviço; sobe e cai com `demo-up` / `demo-down`.
- **Disponibilidade do `assinatura` passa a condicionar o registro de conta e o aceite de upload.**
  - *Mitigação:* consulta e criação leves por chave primária, timeout curto e réplicas com HPA; erro 503 explícito ao cliente.
- **Editar um plano altera imediatamente os limites de todos os assinantes.**
  - *Mitigação:* versão anterior preservada; edição restrita ao administrador.
