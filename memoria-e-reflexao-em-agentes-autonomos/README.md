# OpsPilot — Memória e Reflexão em Agentes Autônomos

O OpsPilot ganha **memória**: histórico persistente de conversa, memória semântica com embeddings locais e um refletor que destila aprendizados duráveis após cada resposta.

## O que é novo nesta unidade

- **Spec `007-persistent-conversation`** — `src/store/sqlite-conversation-store.ts` (tabela `messages` no mesmo SQLite) + `src/chat/run-chat.ts` e `src/chat/compose-prompt.ts`: o `POST /chat` ganha `conversationId` e janela de mensagens recentes no prompt.
- **Spec `008-semantic-memory`** — `src/memory/embeddings.ts` + `src/memory/memory-store.ts`: memória por `userId` com embeddings locais (`all-MiniLM-L6-v2` via `@huggingface/transformers`), `remember` com dedup por similaridade, `recall` top-k por produto escalar com threshold, `forget`; endpoint `POST /memories` e `userId` no `/chat`; `src/memory/chat-user-context.ts` injeta memórias no prompt.
- **Spec `009-learning-reflector`** — `src/memory/learning-reflector.ts`: Reflection reusada como **loop de aprendizado** — pós-resposta, assíncrono, com saída estruturada (`{hasLearning, fact}`); evento `learning` no trace; `src/agents/system-prompt.ts`.
- `scripts/conversa-longa.sh` — script de 30 turnos que "planta" uma decisão no histórico.

## Diferenças em relação ao roteiro

- `GET /memories` e `DELETE /memories` ficaram fora do escopo.
- O `scripts/conversa-longa.sh` estava roteirizado para a U5, mas entrou no commit desta unidade.
- O refletor recebeu correções posteriores.

## Como rodar

```bash
pnpm install
cp .env.example .env
pnpm run dev
# na primeira execução, o modelo de embeddings é baixado localmente
pnpm test && pnpm run typecheck
```
