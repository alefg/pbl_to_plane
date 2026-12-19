# Conversation

## 2026-12-15 — Passos de construção

- Criar o projeto `Pbl to plane` com identificador `PBL` via MCP `plane`.
- Manter os 5 estados padrão: Backlog, Todo, In Progress, Done, Cancelled.
- Criar a label `refinando`.
- Gravar `PBL_PLANE_PROJECT_ID` e `PBL_PLANE_IDENTIFIER` no `.env` local (fora do Git; modelo em `.env.example`). Inicialmente isso foi gravado em `pbl.config.json`; em 2026-12-18 foi movido para o `.env`, porque o ID do projeto é configuração de cada pessoa e não deve ser versionado.
