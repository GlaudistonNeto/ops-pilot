# OpsPilot

Copiloto de plantão para alertas e incidentes — agente LangGraph/Express + **War Room** web (chat com raciocínio auditável).

## Desenvolvimento local

```bash
# Instalação inicial
pnpm install
cp .env.example .env   # defina também OPENROUTER_MODEL_FALLBACK

# API (porta 3000)
pnpm run dev

# War Room (outra terminal)
pnpm install --prefix web
pnpm run web:dev
# → http://localhost:5173/opspilot/
```

Na War Room, use a **engrenagem** para apontar a URL da API (default `http://localhost:3000`). CORS na API vem liberado por padrão.

## Unidade 6 — LangGraph e Workflows Complexos

As estratégias das unidades anteriores são unificadas em um **grafo de produção**: contexto → roteador classificador → estratégia → resposta, com retry, fallback de modelo e degradação elegante.

### O que é novo nesta unidade

- **Spec `013-unified-production-graph`** — `src/graph/`:
  - `production-graph.ts` — `StateGraph` com nós de contexto (U5), roteador, estratégias (react / plan-execute / reflect) e resposta;
  - `router.ts` + `router-prompt.ts` — roteador classificador com `withStructuredOutput({route, reason})`, usando a tabela de decisão da U2; evento `route` e campo `node` em todo evento de trace; `strategy` no `/chat` vira **override opcional**;
  - `stamp-node.ts` — carimbo do nó de origem nos eventos.
- **Spec `014-model-resilience`** — `src/agents/model.ts`: `withRetry` + `withFallbacks` com `OPENROUTER_MODEL_FALLBACK` no `.env`; evento `fallback` no trace; `metrics.modelUsed`; 503 honesto quando primário e fallback caem; `src/llm/model_telemetry.ts`.

## GitHub Pages (War Room)

Pré-requisito (uma vez): **Settings → Pages → Source = GitHub Actions**.

| | |
|---|---|
| Workflow | [`.github/workflows/pages.yml`](.github/workflows/pages.yml) |
| URL | https://thiagobussola.github.io/ops-pilot/ |
| Trigger | push em `master` (paths `web/**`) ou *Run workflow* |

O build de produção no CI usa base `/ops-pilot/` (path do project site no GitHub Pages). Em desenvolvimento local o Vite continua com base `/opspilot/`.

A **API não é publicada no Pages** — só o frontend estático. Configure o host da API na engrenagem da UI.

## Scripts úteis

| Comando | Descrição |
|---------|-----------|
| `pnpm run dev` | API OpsPilot |
| `pnpm run web:dev` | War Room (Vite) |
| `pnpm run web:build` | Build local (base `/opspilot/`) |
| `pnpm --prefix web run build -- --base=/ops-pilot/` | Build igual ao CI/Pages |
| `pnpm test` | Testes da API |
| `pnpm run web:test` | Testes da War Room |
| `pnpm run typecheck` | Typecheck API |
