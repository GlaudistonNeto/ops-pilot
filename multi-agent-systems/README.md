# OpsPilot

Copiloto de plantão para alertas e incidentes — agente LangGraph/Express + **War Room** web (chat com raciocínio auditável).

## Desenvolvimento local

```bash
# API (porta 3000)
pnpm install
pnpm run dev

# War Room (outra terminal)
pnpm install --prefix web
pnpm run web:dev
# → http://localhost:5173/opspilot/
```

Na War Room, use a **engrenagem** para apontar a URL da API (default `http://localhost:3000`). CORS na API vem liberado por padrão.

## GitHub Pages (War Room)

Pré-requisito (uma vez): **Settings → Pages → Source = GitHub Actions**  
→ https://github.com/ThiagoBussola/ops-pilot/settings/pages

| | |
|---|---|
| Workflow | [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) |
| URL | https://thiagobussola.github.io/ops-pilot/ |
| Trigger | push em `master` ou *Run workflow* |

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
