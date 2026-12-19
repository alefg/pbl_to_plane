# Conversation

## 2026-12-15 — Refinamento

Fluxo `/pbl-refine`: entrevista até gerar `Conversation.md` (decisões) e `Confirmation.md` (critérios). No Plane: label `refinando` durante a conversa e estado `Todo` ao confirmar.
Ainda não exercitado em um item real; fica pronto para desenvolvimento.

## 2026-12-18

**Scope:** Validação do fluxo `/pbl-refine` em um item real (0080), com entrevista de uma pergunta por vez e recomendação em cada uma, e não com critérios escritos pelo agente.
**Users:** product owner.
**Edge cases:** O item já tinha um refinamento prévio sem entrevista; a nova seção foi acrescentada sem sobrescrever. Durante a conversa a configuração do Plane foi movida para `.env` (ver item 0110).
**Constraints:** Estado no Plane derivado dos arquivos: com `Conversation.md` aplica-se a label `refinando`; ao confirmar, a label é removida e o item fica `Todo`.
**Evidência:** 0080 refinado em 2026-12-18 (7 perguntas, rascunho de `Confirmation.md` aprovado). No Plane: label `refinando` aplicada e depois removida, estado `Todo`, comentário com as decisões e critérios ao fim da descrição.
**Open questions:** Nenhuma.
