# Requisitos funcionais

Glossário: [linguagem onipresente](01_linguagem-onipresente.md).

## 19 de novembro de 2026

### Autenticação

- **RF01** — O sistema permite **criar conta** com usuário e senha.
- **RF02** — O sistema permite **login** com usuário e senha e emite credencial de sessão (JWT).
- **RF03** — Operações de upload, listagem, cancelamento e download exigem usuário autenticado.

### Upload e triagem

- **RF04** — O usuário autenticado pode **enviar um vídeo** pela lista/upload. O cliente informa o **tamanho declarado** do arquivo (`tamanhoBytes`, inteiro > 0; ausente ou inválido → **400**) e, dentro dos limites do plano (RF24), o aceite HTTP cria a **sessão de upload** (`videoId`, URL assinada de escrita, expiração) com status **aguardando upload**; o cliente grava o original no frio de `upload` via essa URL, que não aceita objeto maior que o tamanho declarado. Quando o objeto é confirmado (`OBJECT_FINALIZE`), `upload` passa a **em triagem** ([ADR 006](../adrs/006-upload-url-assinada-finalize.md)).
- **RF04a** — Enquanto **aguardando upload**, o dono pode **retomar** o envio pedindo nova URL assinada de escrita para o mesmo `videoId` e repetindo o PUT. A retomada informa `tamanhoBytes`, que substitui o tamanho declarado da sessão, e passa pela mesma validação de limites (RF24) ([ADR 006](../adrs/006-upload-url-assinada-finalize.md)).
- **RF05** — Em **em triagem**, o worker de `upload` executa **triagem** de forma assíncrona. Se rejeitado, remove o original e o usuário recebe **notificação de falha** por e-mail **com o motivo**.
- **RF06** — Se a triagem concluir com sucesso, o worker de `upload` gera as **thumbs** de catálogo no quente, marca o vídeo como **enfileirado** e publica o handoff de persistência (`persistencia/sucesso` no tópico `upload-video-atualizado`).
- **RF07** — Se o handoff após a triagem falhar (thumbs e/ou enfileiramento), o usuário recebe **notificação de falha** por e-mail **com o motivo**.

### Processamento

- **RF08** — Vídeo enfileirado é processado de forma assíncrona.
- **RF09** — O sistema processa **mais de um vídeo ao mesmo tempo** (paralelismo entre processamentos).
- **RF10** — Em picos, requisições/aceites de processamento **não são perdidos** (mensageria durável).
- **RF11** — Processamento bem-sucedido gera **frames**, empacota em **`.zip`** e gera **URL de download** (zip e URL; limpeza de frames conforme RF19).
- **RF12** — Em **falha** no processamento, o sistema registra o **motivo da falha** e envia **notificação de falha** por e-mail **com o motivo**.
- **RF13** — O usuário pode **cancelar** enquanto o status for **aguardando upload**, **enfileirado**, **extraindo frames** ou **criando zip**. Em **aguardando upload**, o cancelamento encerra a sessão (`cancelado`), remove objeto parcial se houver e **não** aciona `processamento`. Nos demais, segue cancelamento solicitado → `processamento`. Após cancelamento solicitado, sucesso, falha, cancelado, rejeitado na triagem ou falha ao persistir, novo cancelamento **não** é permitido. Cancelamento **não** envia e-mail.
- **RF14** — A listagem/histórico do usuário é paginada a partir de `upload` (projeção de status) e inclui **todos os status** do ciclo ([status do video na listagem](01_linguagem-onipresente.md#status-do-video-na-listagem)); com progresso N/total quando **extraindo frames** (consulta a `processamento-api`), indicador indeterminado quando **criando zip**, **motivo** nos status de rejeição/falha e, após triagem OK, metadados de mídia (**duração**, **resolução** largura×altura e **tamanho em bytes**) só na listagem (não no handoff Pub/Sub). Contrato de página, ordenação e filtros: [Listagem — query e resposta](#listagem--query-e-resposta).
- **RF15** — A listagem devolve, por vídeo, um **array de URLs** das thumbs de catálogo (`GET /upload/videos/{id}/thumbs/{index}`, `index` em `0..4`) quando a triagem já as gerou; caso contrário, array vazio. Sem thumb primária.
- **RF16** — Após sucesso (URL gerada), o sistema envia **notificação de sucesso** por e-mail.
- **RF17** — **Somente o usuário que enviou** o vídeo (dono) pode obter a URL de download e baixar o `.zip` desse vídeo.
- **RF18** — O download do resultado é feito a partir da **URL de download** gerada pelo sistema (assinada; [RNF15](03_requisitos-nao-funcionais.md)).
- **RF19** — Ao concluir o ciclo com **sucesso**, **falha** ou **cancelamento**, `processamento-worker` remove **frames** no frio que possui; `upload`, ao consumir o tópico `processamento-video-atualizado` (`sucesso` / `falha` / `cancelado`), remove o **vídeo original** no frio e, em **falha** ou **cancelamento**, **todas as thumbs** no quente ([RNF07](03_requisitos-nao-funcionais.md), [RNF17](03_requisitos-nao-funcionais.md)). Em **sucesso**, as thumbs de catálogo permanecem em `upload`.
- **RF20** — O usuário **não** pode reenviar nem solicitar reprocessamento do mesmo vídeo após falha ou rejeição; recuperação de falha transitória é responsabilidade do próprio serviço.

### Limites de mídia e retenção

- **RF21** — Na **triagem**, o sistema rejeita vídeos que não atendam aos **formatos**, **tamanho máximo** e **duração máxima** aceitos (valores nesta seção), nem vídeos cujo tamanho real **excede o tamanho declarado** na sessão.
- **RF22** — O processamento extrai frames segundo a **amostragem** definida nesta seção.
- **RF23** — Após o sucesso, o **zip** permanece disponível conforme a **retenção** desta seção. Enquanto o zip existir, o dono pode obter **URL de download** válida.
- **RF24** — Antes de criar ou retomar a sessão de upload, o sistema valida o tamanho declarado contra os **limites do plano** do usuário: **tamanho máximo por vídeo** e **volume mensal de upload** ([ADR 008](../adrs/008-assinatura-limites-plano.md)). Limite excedido → **422** com o motivo; limites indisponíveis ou usuário sem assinatura → **503**. Regra de contagem: [uso mensal de upload](#uso-mensal-de-upload).

#### Valores (MVP)

- **Formatos aceitos:** qualquer formato de vídeo que o **FFmpeg** consiga demuxar/decodificar; demais são rejeitados na triagem.
- **Tamanho máximo do vídeo:** **1 GB** (teto técnico); o plano do usuário pode definir um máximo menor (RF24).
- **Duração máxima do vídeo:** **20 minutos**.
- **Amostragem de frames:** **1 frame a cada 30 frames** da fonte (em vídeo 30 fps ≈ 1 frame por segundo).
- **Thumbs de catálogo (triagem):** até **cinco** JPEGs (`0.jpg`…`4.jpg`) com seek aproximado interno nos alvos `1s`, `duration - 1s`, `duration / 2`, `duration * 2/5` e `duration * 4/5`. Contrato público: índice `0..4` e URLs na listagem.
- **Retenção do zip:** **7 dias** após o sucesso; depois o objeto é removido.
- **Validade da URL de download:** alinhada à existência do zip (enquanto o objeto for válido, o sistema fornece URL assinada utilizável).
- **Vídeo original:** removido por `upload` ao concluir o ciclo; **frames** removidos por `processamento-worker`; **thumbs** removidas por `upload` em falha/cancelamento (RF19).
- **Limite por usuário:** o do plano da assinatura (RF24).
- **Unidade:** 1 MB = 1024 × 1024 bytes; 1 GB = 1024 MB.

#### Uso mensal de upload

Soma do tamanho dos vídeos do usuário criados no mês-calendário em **UTC** (do dia 1 ao último dia), pela data de criação da sessão. Vale o tamanho real quando conhecido; até lá, o declarado.

- **Conta:** sessão em **aguardando upload** (reserva), vídeo em qualquer etapa após o envio, **sucesso**, **rejeitado na triagem** e **cancelado** após o envio.
- **Não conta:** **falha**, **falha ao persistir** e sessão **cancelada** ou **expirada** antes do envio.

A sessão é aceita quando o uso do mês somado ao tamanho declarado não ultrapassa o volume mensal do plano. Na retomada, a própria sessão sai da soma antes da validação, que usa o mês em que ela foi criada. Envios simultâneos do mesmo usuário são validados em série.

### Planos e backoffice

- **RF25** — Somente **administrador** acessa o **backoffice**; conta sem papel `admin` recebe **403** em todas as rotas do backoffice, inclusive no login ([ADR 009](../adrs/009-backoffice-bff-dedicado.md)).
- **RF26** — O administrador **lista usuários** com paginação e busca por e-mail, vendo de cada um o **plano** vigente e o **uso** (MB enviados no mês e MB de zips retidos).
- **RF27** — O administrador **cria e edita planos** e seus **limites** ([ADR 008](../adrs/008-assinatura-limites-plano.md)).
- **RF28** — Todo usuário **nasce** com assinatura no plano `minimo`. O administrador **troca o plano** de um usuário no backoffice ([ADR 008](../adrs/008-assinatura-limites-plano.md)).
- **RF29** — O usuário consulta **Meu Plano** (`GET /bff/meu-plano`): plano vigente, tamanho máximo por vídeo, uso e volume mensal do mês corrente e **histórico mensal** de até **12 meses**, incluindo o corrente, a partir da criação da assinatura. Cada mês mostra o uso, o plano e o volume mensal **vigentes ao fim daquele mês** (no corrente, os atuais). Trocar o plano de um usuário ou editar um plano **não altera** meses encerrados. Se o uso ou o plano não puder ser consultado, a resposta é **503**.

### Listagem — query e resposta

Superfície: `GET /bff/videos` (público via `bff`); `upload` expõe o mesmo contrato em `GET /upload/videos` (rede interna). Escopo sempre do **dono** autenticado.

#### Query

| Parâmetro | Obrigatório | Regra |
|-----------|-------------|--------|
| `limit` | não | Inteiro; padrão **20**; mínimo **1**; máximo **50**. |
| `cursor` | não | Token **opaco** devolvido como `nextCursor` ou `prevCursor` em resposta anterior. O payload interno distingue avançar / voltar (keyset). Sem `cursor`: primeira página. |
| `sort` | não | Só ordenação por data de criação: `criadoEm:desc` (**padrão**) ou `criadoEm:asc`. Sem filtro por intervalo de datas. |
| `nome` | não | Filtro textual sobre `nomeOriginal`. Antes da comparação: [normalização de nome](01_linguagem-onipresente.md#normalização-de-nome-para-filtro). Match: nome normalizado do vídeo **contém** o filtro normalizado. Vazio após normalizar: ignora o filtro. Tamanho máximo do parâmetro bruto: **255** caracteres; acima disso → **400**. |
| `status` | não | Um ou mais status da listagem (nome do enum na API, ex. `Sucesso`, `ExtraindoFrames`). Repetir o parâmetro (`status=Sucesso&status=Falha`) = união (OR). Valor desconhecido → **400**. |

`limit`, `sort`, `nome` e `status` inválidos → **400**. `cursor` malformado ou adulterado → **400**.

Filtros e ordenação aplicam-se ao conjunto do dono **antes** da página. Sem `CriadoDe` / `CriadoAte`.

Entrada de filtro **não** entra em SQL por concatenação: só **parâmetros bindados** (ou API equivalente do ORM). `cursor` é decodificado e validado tipado (`criadoEm` + `id` + direção); `status` só contra o conjunto fechado do enum.

#### Resposta (200)

Além dos itens já existentes da listagem:

| Campo | Tipo | Regra |
|-------|------|--------|
| `items` | array | Página atual (`limit` itens ou menos). |
| `nextCursor` | string \| null | Cursor para a **próxima** página; `null` se não houver. O cliente reenvia em `cursor`. |
| `prevCursor` | string \| null | Cursor para a página **anterior**; `null` na primeira página. O cliente reenvia em `cursor`. |
| `totalCount` | inteiro | Quantidade de vídeos do dono que passam nos filtros (independente do cursor). |
| `totalPages` | inteiro | `ceil(totalCount / limit)` com o `limit` efetivo da request; **0** se `totalCount` for 0. |
| `limit` | inteiro | `limit` efetivo aplicado. |

Paginação por **keyset** (cursor), não por `OFFSET`. `totalCount` / `totalPages` vêm de contagem com os **mesmos** filtros (sem cursor).
