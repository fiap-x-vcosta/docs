# Linguagem onipresente

- **Usuário:** pessoa que se cadastra, autentica e faz upload de vídeo na plataforma.
- **Vídeo:** arquivo de mídia enviado pelo usuário; gravado no frio de `upload` pelo cliente via URL assinada de escrita e removido por `upload` ao concluir o ciclo. O vínculo com o usuário dono define quem pode baixar o resultado.
- **Sessão de upload:** aceite HTTP autenticado que reserva `videoId`, object key e **URL assinada de escrita**; status inicial **aguardando upload**. Sem objeto confirmado e sem cancelamento, a sessão é **removida** após **30 minutos**. O dono pode **cancelar** (fica **cancelado** na listagem) ou **retomar** (nova URL de escrita para o mesmo `videoId`) ([ADR 006](../adrs/006-upload-url-assinada-finalize.md)).
- **Tamanho declarado:** tamanho do arquivo em bytes informado pelo cliente ao criar ou retomar a sessão de upload. É validado contra os limites do plano e é o teto do objeto aceito pela URL assinada de escrita e pela triagem.
- **URL assinada de escrita:** URL temporária (GCS V4; validade **15 minutos**) amarrada a bucket, object key, método PUT, tipo e tamanho declarado; o cliente envia o corpo do vídeo direto ao frio de `upload`, sem proxy pelo `bff`. Pode ser **renovada** na retomada enquanto **aguardando upload** ([ADR 006](../adrs/006-upload-url-assinada-finalize.md)).
- **Triagem:** validação assíncrona do vídeo já gravado no frio (aceitação ou rejeição) pelo worker de `upload`, antes do handoff ao processamento.
- **Processamento:** ciclo de trabalho sobre um vídeo já enfileirado (iniciar, concluir com sucesso, falhar ou cancelar).
- **Armazenamento frio:** armazenamento durável de menor custo de acesso frequente para o vídeo original (e demais objetos de mídia conforme ADRs de storage).
- **Armazenamento quente:** armazenamento de acesso frequente em `upload` para thumbs de catálogo/listagem.
- **Frame:** imagem extraída do vídeo durante o processamento, mantida de forma recuperável no frio de `processamento-worker` até o zip e/ou a limpeza.
- **Thumb:** miniatura de catálogo no quente de `upload`. O worker de `upload` gera até cinco thumbs na triagem (seek aproximado interno) e as expõe por índice `0..4`. Não há thumb primária.
- **Zip:** arquivo `.zip` com as imagens extraídas do vídeo; após o sucesso permanece disponível pelo período de retenção (7 dias no MVP).
- **URL de download:** URL assinada de leitura que permite baixar o zip; somente o dono pode obtê-la; permanece obtível enquanto o zip existir.
- **Progresso:** indicação de andamento da extração de frames (ex. frames feitos / total); valor **canônico** em `processamento-api`; a listagem lê a projeção de status em `upload` e, se **extraindo frames**, pode consultar o progresso em `processamento-api`. Em **criando zip**, a UI usa indicador indeterminado (sem N/total de frames).
- **Projeção de status (`upload`):** `upload` mantém o status visível do vídeo para listagem/paginação; após o handoff, atualiza ao consumir o tópico `processamento-video-atualizado`. Em cancelamento de processamento, grava `Cancelamento solicitado` ao enviar o pedido a `processamento-api`. Em cancelamento de sessão (**aguardando upload**), grava **cancelado** sem acionar `processamento`.

- **Notificação de sucesso:** e-mail ao usuário quando a URL de download está disponível.
- **Notificação de falha:** e-mail ao usuário após rejeição na triagem, falha ao persistir ou falha no processamento; inclui o **motivo da falha**. Cancelamento pelo usuário não dispara notificação.
- **Motivo de falha:** informação registrada, exibida na listagem/histórico e incluída na notificação de falha quando o ciclo termina com rejeição ou falha.
- **Cursor de listagem:** token opaco de paginação keyset na listagem do dono; a API devolve `nextCursor` e `prevCursor` e o cliente reenvia o valor escolhido em `cursor` ([RF14](02_requisitos-funcionais.md#listagem--query-e-resposta)).

- **Administrador:** conta com papel `admin` (claim `role` no JWT); opera o backoffice. Não é promovida por API pública ([ADR 009](../adrs/009-backoffice-bff-dedicado.md)).
- **Backoffice:** interface de operação restrita a administradores (`web-admin` + `bff-admin`), separada da superfície do usuário ([ADR 009](../adrs/009-backoffice-bff-dedicado.md)).
- **Plano:** oferta comercial identificada por **nome único** (`minimo`, `padrao`, `maximo`, …) que define os **limites do plano** ([ADR 008](../adrs/008-assinatura-limites-plano.md)). O plano default é `minimo`.
- **Limites do plano:** o que o plano permite usar — volume mensal de upload (MB), tamanho máximo por vídeo (MB), armazenamento de zips retidos (MB), teto de retenção do zip (dias) e classe de prioridade (`classePrioridade`: inteiro ≥ 0; menor valor = maior prioridade). Os limites efetivos de um usuário são os do plano da sua assinatura.
- **Assinatura:** vínculo de um usuário a um plano. Cada usuário tem exatamente uma assinatura, criada no registro da conta no plano `minimo`. O administrador troca o plano no backoffice.
- **Uso mensal de upload:** soma do tamanho dos vídeos do usuário no mês-calendário em UTC, conforme a [regra de contagem](02_requisitos-funcionais.md#uso-mensal-de-upload); calculado por `upload`.
- **Histórico de vigência:** registro, em `assinatura`, de qual plano cada usuário teve e de quais limites cada plano teve, com a data de início de cada valor ([ADR 008](../adrs/008-assinatura-limites-plano.md)).
- **Meu Plano:** página do `web` em que o usuário vê o plano vigente, o uso do mês e o histórico mensal ([RF29](02_requisitos-funcionais.md#planos-e-backoffice)).

## Normalização de nome para filtro

Forma canônica usada **só** na comparação do filtro `nome` da listagem (parâmetro e `nomeOriginal` do vídeo), nesta ordem:

1. `trim` das pontas;
2. minúsculas invariantes de cultura (`ToLowerInvariant`);
3. remoção de **todos** os caracteres de espaço em branco;
4. remoção de todo caractere que **não** seja letra ou dígito Unicode (categoria letter/number); acentos em letras permanecem.

O filtro casa se o nome normalizado do vídeo **contém** a string normalizada do parâmetro.

## Status do video na listagem

Status visíveis na listagem/histórico do usuário (projeção em `upload`):

- **Aguardando upload:** sessão criada; objeto original ainda não confirmado no frio.
- **Em triagem:** original confirmado no frio; triagem assíncrona em curso ou pendente.
- **Rejeitado na triagem:** triagem recusou o vídeo; objeto original removido.
- **Falha ao persistir:** triagem aceitou, mas o handoff (thumbs de catálogo e/ou enfileiramento) falhou.
- **Enfileirado:** triagem OK, thumbs geradas e vídeo pronto para `processamento-worker`.
- **Extraindo frames:** `processamento-worker` publicou `iniciado` no tópico `processamento-video-atualizado`; extração de amostras em curso.
- **Criando zip:** `processamento-worker` publicou `criandoZip` após concluir a extração; empacotamento do `.zip` em curso.
- **Cancelamento solicitado:** `upload` aceitou/enviou o cancelamento a `processamento-api`; `processamento-worker` ainda encerra o processamento.
- **Sucesso:** zip gerado e URL de download disponível.
- **Falha:** processamento terminou com erro (motivo registrado).
- **Cancelado:** cancelamento concluído (sessão de upload ou processamento); mídia de trabalho limpa.
