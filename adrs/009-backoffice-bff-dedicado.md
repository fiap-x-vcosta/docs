# ADR 009: Backoffice com front e BFF dedicados

**Data:** 22 de dezembro de 2026  
**Status:** Aceito  
**Autores:** Victor Costa

## 1. Contexto e Problema

Planos, atribuição de plano e auditoria ([ADR 008](008-assinatura-limites-plano.md)) precisam de uma interface de operação restrita a administradores. Até aqui a única API HTTP pública de produto era o `bff`, consumida pelo `web`, e o JWT do `autenticacao` não distinguia papéis.

O problema a ser resolvido é: **Como expor o backoffice sem misturar código, borda e autorização de administração com a superfície do usuário final?**

## 2. Decisão

- **`web-admin`** (repositório `web-admin`): SPA estática (Vite + React + TypeScript, tokens visuais do `web`) em `admin.vcosta-fiap.online`, com hosting próprio no mesmo padrão do `web` (bucket + HTTPS LB/CDN + DNS) e publish via `publish-gcs`. Consome **somente** o `bff-admin`.
- **`bff-admin`** (repositório `bff-admin-service`): API HTTP pública do backoffice. Service Kubernetes `bff-admin`; PathBase `/bff-admin` no Gateway de `api.vcosta-fiap.online`; Cloud Armor próprio (`bff-admin-armor`). Sem Cloud SQL, Pub/Sub ou Redis.
- O `bff-admin` agrega via HTTP interno: `autenticacao` (login, JWKS, usuários), `assinatura` (planos, atribuição, auditoria, limites) e `upload` (uso por usuário).
- **Papel no JWT:** `autenticacao` emite a claim **`role`** (`user` | `admin`). O primeiro administrador nasce por **seed via configuração** do `autenticacao`; não há promoção a administrador por API pública.
- **Autorização:** todas as rotas de produto do `bff-admin` exigem `role=admin`. Login pelo `bff-admin` com conta sem `role=admin` responde **403**. A autorização é sempre no backend; o `web-admin` só oculta o que o papel não permite.
- **Listagem de usuários:** SystemApi `GET /system/autenticacao/usuarios` (`X-Service-Key`), paginada, com busca por e-mail.

## 3. Justificativa

- Código de administração fica fora do bundle entregue ao usuário final.
- Borda independente: Armor, CSP e rate limit do backoffice não afetam o `bff`.
- Deploy e escala independentes entre superfície do usuário e de operação.
- Um BFF por frontend mantém cada contrato HTTP moldado ao seu cliente.
- Papel no JWT permite autorizar no `bff-admin` sem consulta extra ao `autenticacao` a cada request.

## 4. Alternativas Consideradas

- **Rotas de admin no `bff` existente:** menos um serviço; mistura autorização e Armor de duas audiências no mesmo deploy.
- **Telas de admin dentro do `web`:** menos um hosting; expõe código e rotas de administração no bundle do usuário.
- **GCP API Gateway na frente do backoffice:** borda gerenciada extra; a entrada pública continua sendo o Gateway do GKE.
- **Papel consultado no `autenticacao` a cada request:** dispensa a claim; acrescenta latência e dependência em toda rota do backoffice.

## 5. Consequências

### Positivas

- Superfície do usuário final inalterada (`web` + `bff`).
- Autorização de administração concentrada em um único backend.
- Backoffice pode evoluir e ser publicado sem tocar o `web`.

### Negativas / Riscos (Mitigações)

- **Mais um deploy, um Armor e um hosting estático na janela de demo.**
  - *Mitigação:* mesmo ciclo `demo-up` / `demo-down` dos demais; sem banco nem cache no `bff-admin`.
- **Mudança de papel só vale no próximo token emitido.**
  - *Mitigação:* JWT com validade de 60 minutos; papel conferido em todo request do `bff-admin`.
- **Seed do primeiro administrador via configuração.**
  - *Mitigação:* valor só em Secret (Secret Manager / Secret Kubernetes), nunca no Git.
