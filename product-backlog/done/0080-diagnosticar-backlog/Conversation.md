# Conversation

## 2026-12-15 — Refinamento

Fluxo `/pbl-diagnose`: analisa a saúde do backlog, aponta anti-padrões e oferece agir nos itens sinalizados.
Ainda não exercitado.

## 2026-12-18

**Scope:** Dentro: os 5 anti-padrões da skill `pbl-diagnose`; checagem de consistência arquivos ↔ Plane (estado, título, descrição, ordem e pares ausentes); ação por item com confirmação; exportação do relatório em `docs/diagnosticos/AAAA-MM-DD.md` (sufixo `-2`, `-3` se houver mais de uma execução no dia). Fora: campos só do Plane (responsável, datas, prioridade) e métricas de velocidade (`/pbl-metrics`).
**Users:** product owner (não o desenvolvedor que implementa), que precisa saber se o backlog e o espelho no Plane são fiéis antes de priorizar.
**Edge cases:** Plane indisponível ou `PBL_PLANE=false` → consistência "não verificada" com o motivo no relatório, sem falhar. `.env` ausente ou sem `PBL_PLANE_PROJECT_ID` → informar que não conseguiu acessar o Plane e pedir as informações que faltam. Item em `done/` com workitem fora de `Done` (e o inverso) → divergência de estado. Pasta sem workitem ou workitem `external_source="pbl"` sem pasta → par ausente. Backlog vazio ou só com itens concluídos → relatório "sem problemas".
**Constraints:** Só reporta; nenhuma alteração sem confirmação (a única escrita automática é o relatório). Leitura do Plane por uma única chamada `workitem list` filtrada por `external_source="pbl"`. Arquivos vencem em qualquer reconciliação. Configuração do Plane vem do `.env` local. "Pronto" do projeto: documentação completa, validação das funções e integrações do pbl com o Plane e instruções de instalação/uso em outros ambientes.
**Open questions:** Limpar o histórico do Git (UUID do projeto Plane e e-mail nos commits) antes de tornar o repositório público; aguardando decisão do product owner.

## 2026-12-18 — Implementação e verificação

- Estendida `.agents/skills/pbl-diagnose/SKILL.md` com o passo `3b` (checagem somente leitura de consistência arquivos ↔ Plane via `workitem list` filtrado por `external_source="pbl"`), passo `4b` (exportação do relatório datado em `docs/diagnosticos/AAAA-MM-DD.md`, com sufixo `-2`, `-3` para execuções repetidas) e opção de reconciliar o Plane a partir dos arquivos com confirmação.
- Executado o diagnóstico real: 0 anti-padrões; 11 divergências de `sort_order` encontradas (itens criados em paralelo receberam saltos de 10010 no Plane).
- Relatório inicial salvo em `docs/diagnosticos/2026-12-18.md` (retrato antes da reconciliação).
- Após confirmação do product owner, os 11 itens foram reconciliados no Plane e a checagem confirmou `workitems=13 pastas=13 OK` (0 divergências).
