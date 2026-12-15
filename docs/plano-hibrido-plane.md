# Plano de uso: backlog híbrido (arquivos + Plane)

## Objetivo
Manter o backlog versionado no repositório (skills `pbl-*`) e usar o Plane só para **visualizar** as tarefas (kanban, listas, filtros).

## Princípios
1. **Arquivos são a fonte da verdade.** Os critérios de aceite ficam versionados junto do código.
2. **Fluxo de mão única:** arquivos → Plane. O Plane não gera itens novos.
3. **Sincronização feita pelo agente,** ao fim de cada skill que muda o backlog.
4. **Chave de ligação:** `external_source="pbl"` + `external_id=<slug>` no workitem.

## Onde está a instrução
`AGENTS.md` na raiz (genérico; o projeto Plane fica em `pbl.config.json`) (carregado em todo chat). Escolhido em vez de skill porque a regra precisa valer sempre, e skills só carregam sob demanda.

## Ciclo de vida de um item

| Passo | Skill | Arquivos | Plane |
|---|---|---|---|
| 1 | `pbl-add` / `pbl-kickoff` | `Card.md` | workitem em `Backlog` |
| 2 | `pbl-refine` | + `Conversation.md` | label `refinando`; comentário com decisões |
| 3 | `pbl-refine` (aprovação) | + `Confirmation.md` | `Todo`; critérios na descrição |
| 4 | `pbl-implement` | — | `In Progress` |
| 5 | `pbl-done` | movido para `done/` | `Done` |
| — | `pbl-split` | 2 itens | novos workitems (um com `parent`) |
| — | remoção | `.removed-items/` | `Cancelled` |

## Estado atual
- Projeto Plane limpo: sem itens, ciclos, módulos ou labels de demonstração. Mantidos os 5 estados padrão (Backlog, Todo, In Progress, Done, Cancelled).
- `product-backlog/` ainda não existe; é criado pela primeira skill (`pbl-kickoff` ou `pbl-add`).

## Limitações conhecidas
- As ferramentas do pi (`create_backlog_item`, `/pbl-view`, `/pbl-metrics`) não existem aqui; o agente cria os arquivos manualmente.
- Edições feitas só no Plane (estado, título) são revertidas na próxima sincronização, pois os arquivos vencem.
- Ordem: o Plane usa `sort_order`, que recebe o prefixo numérico. Reordenar exige atualizar os dois lados.

## Próximo passo
Rodar `/pbl-kickoff` com as anotações iniciais do projeto e conferir o primeiro item no Plane.
