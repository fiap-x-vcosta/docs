# ADR 011: Gateway do GKE como borda pública

**Data:** 27 de Novembro de 2026  
**Status:** Aceito (path `/bff-admin` incluído pelo [ADR 009](009-backoffice-bff-dedicado.md), em 22 de dezembro de 2026)  
**Autores:** Victor Costa

## 1. Contexto e Problema

As APIs HTTP públicas do produto são os BFFs: `bff` (usuário final) e `bff-admin` (backoffice). Os fronts estáticos (`www` / apex e `admin`) ficam em outros stacks. Precisamos de HTTPS nomeado até o cluster, com `plan` de PR possível com o cluster desligado, e custo baixo na janela.

**Problema:** como expor só os BFFs em `api.<domínio>` sem GCP API Gateway e sem segundo LB para a API?

## 2. Decisão

- **Borda:** um Gateway do GKE, classe `gke-l7-global-external-managed`, namespace `fiap-x`, nome `public`.
- **Hostname:** `api.vcosta-fiap.online`. IP global `fiap-x-api`. Certificado managed SSL `fiap-x-api-cert` via `networking.gke.io/pre-shared-certs`.
- **Paths públicos:** somente **`/bff`** e **`/bff-admin`**. Cada `HTTPRoute` mora no repositório do BFF (`bff-service` e `bff-admin-service`) e usa o listener `https` do Gateway `public`. O `PathPrefix` casa por segmento de path: `/bff` não captura `/bff-admin`.
- **Demais serviços:** ClusterIP / DNS interno do cluster. `/system` não entra na borda pública.
- **Objeto Gateway:** manifesto [`terraform/gke-gateway.yaml.tpl`](https://github.com/fiap-x-vcosta/infra-k8s/blob/main/terraform/gke-gateway.yaml.tpl) do `infra-k8s`, aplicado com `kubectl` no `tf-apply`. Fora do state Terraform.
- **Listeners:** `http` redireciona para HTTPS; `https` aceita `HTTPRoute` do mesmo namespace.
- **Sem** GCP API Gateway e **sem** HTTPS LB de front no `infra-k8s`. Apex/`www` são responsabilidade do `web`; `admin`, do `web-admin`.

## 3. Justificativa

- Um único LB global para as duas APIs na janela atende o budget acadêmico.
- Fronts e smokes falam com `https://api.<domínio>/bff/...` e `https://api.<domínio>/bff-admin/...`.
- Cada BFF mantém Cloud Armor próprio, mesmo dividindo o Gateway.
- Manifesto no workflow mantém `plan` de PR sem cluster ligado.
- Certificado managed do Compute encaixa na classe global do Gateway.

## 4. Alternativas Consideradas

- **GCP API Gateway + 2º LB no apex:** custo e peças a mais sem ganho para a borda dos BFFs.
- **Provider Kubernetes no Terraform:** `plan` quebra com cluster desligado.
- **Expor serviços internos por path** (`/processamento`, …): rejeitado — a janela pública é só dos BFFs.

## 5. Consequências

- Contrato estável: namespace `fiap-x`, Gateway `public`, listener `https`, paths `/bff` e `/bff-admin`.
- Certificado fica Active depois que o DNS aponta e o Gateway anexa o cert.
- Destroy deve limpar Gateway/`HTTPRoute` e esperar a forwarding rule do IP `api` antes de destruir o cluster.
