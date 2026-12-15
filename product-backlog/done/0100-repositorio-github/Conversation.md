# Conversation

## 2026-12-15 — Passos de construção

- `git init` na branch `main` e identidade configurada apenas no repositório (`user.name`, `user.email`).
- Autenticação via `gh auth login` (protocolo SSH).
- `gh repo create pbl_to_plane --private --source=. --remote=origin --push`.
- Se a porta 22 estiver bloqueada, trocar o remote para HTTPS e usar `gh auth git-credential` como helper no push.
