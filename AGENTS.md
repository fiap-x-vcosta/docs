# Guia para agentes — `docs` (FIAP X)

Documentação transversal do sistema de processamento de vídeos **FIAP X**. Org [`fiap-x-vcosta`](https://github.com/fiap-x-vcosta).

## Antes de mudar docs

1. Não inventar requisito fora do enunciado + decisões já publicadas **neste repo** (ou em outros repos da org).
2. **ADRs:** único lugar na org — pasta [`adrs/`](adrs/) deste repo. Não criar ADR em outro repositório.
3. Se domínio, eventos ou ADRs estiverem ambíguos, **perguntar** antes de endurecer contrato.
4. **Git:** nunca commit/push direto em `main`; abrir PR e **aguardar o humano mergear** (ver [`.cursor/rules/git-workflow.mdc`](.cursor/rules/git-workflow.mdc)).
5. Texto **publicado** autocontido na org — a IA pode usar notas fora da org como contexto, mas não deve mencioná-las nos arquivos do repo (ver [`.cursor/rules/org-only-canon.mdc`](.cursor/rules/org-only-canon.mdc)).
6. Docs de um microsserviço (Swagger local, modelo de dados, runbook do serviço) **não** moram aqui — só o que é transversal.
7. Não criar catálogo OpenAPI / `contratos-http` neste repo (Swagger por serviço).
8. Proibição de naming: não usar a string proibida que combina o produto com “videos” em camel/kebab/snake em artefato algum. Preferir `fiap-x`, `processamento`, `midia`, `frames`, etc.
9. Nomes de serviço canônicos (minúsculos): `autenticacao`, `upload`, `processamento-api`, `processamento-worker-inbox`, `processamento-worker`, `notificacao`, `assinatura`, `bff`, `bff-admin`.

## Layout

| Peça | Papel |
|------|--------|
| `README.md` | Índice |
| `especificacao/` | Linguagem onipresente, RF e RNF (`01_`…`03_`; limites de mídia na seção de RF) |
| `event-storming/` | Board Miro (jpg) + transcrição Markdown canônica (ver regra `event-storming-artifacts`) |
| `fluxo-e-estados/` | Fluxos e estados |
| `arquitetura/` | C4 (`01_`… PlantUML + SVG; índice no README; ver `arquitetura-c4-artifacts`) |
| `eventos/` | Catálogo de eventos (`catalogo-de-eventos.md` + `01_`… por evento) |
| `adrs/` | **Único** lugar de ADRs da org (001–009); proibido ADR em outro repo |
| `datadog/` | Dashboards e monitores as-code (JSON) + README de importação |
| `.cursor/rules/` | Regras obrigatórias para agentes |

## Fora de escopo

Código de microsserviços, Terraform GCP, pipelines e compose e2e (só referenciados pelos diagramas quando existir). Modelo de dados por serviço vive no repositório do serviço.
