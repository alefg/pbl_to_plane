# Instruções para agentes

Idioma: português (Brasil) em conversas, documentos e itens do backlog.

## Backlog híbrido (arquivos + Plane)

Regra obrigatória em qualquer chat. Vale para qualquer projeto que use `product-backlog/`.

**Fonte da verdade = arquivos em `product-backlog/`** (skills `pbl-*` em `.agents/skills/`).
**Plane = espelho para visualização**, via MCP `plane`. Nunca edite o Plane sem refletir antes nos arquivos.

### Projeto Plane deste repositório
O projeto não é fixo nesta instrução. Resolva assim:
1. Leia `pbl.config.json` na raiz; se tiver `planeProjectId` (e opcionalmente `planeIdentifier`), use-os.
2. Se não tiver, liste os projetos (`project list`). Se houver um só ou um com nome igual ao da pasta do repositório, proponha-o; senão pergunte qual usar.
3. Depois da confirmação do usuário, grave `planeProjectId` e `planeIdentifier` em `pbl.config.json` (preservando as outras chaves) e não pergunte de novo.
4. Se o usuário não quiser usar o Plane, grave `"plane": false` e ignore toda a sincronização abaixo.

### Depois de qualquer mutação no backlog, sincronize com o Plane
Mutação = criar, refinar, confirmar, dividir, reordenar, concluir ou remover item (skills `pbl-add`, `pbl-kickoff`, `pbl-refine`, `pbl-split`, `pbl-done`).

1. Conclua primeiro a alteração nos arquivos (e rode `node scripts/pbl-index.js`, se existir).
2. Localize o workitem por `external_source="pbl"` e `external_id=<slug sem prefixo numérico>`. Se não existir, crie.
3. Aplique o mapeamento:

| Arquivos | Plane |
|---|---|
| `Card.md` | `name` = título da história; `description_html` = história CONNEXTRA |
| só `Card.md` | state `Backlog` |
| `Card.md` + `Conversation.md` | state `Backlog` + label `refinando` |
| + `Confirmation.md` | state `Todo`, sem label `refinando` |
| em implementação | state `In Progress` |
| movido para `done/` | state `Done` |
| movido para `.removed-items/` | state `Cancelled` |
| prefixo numérico (0010, 0020…) | `sort_order` = valor do prefixo |
| `pbl-split` | cada item novo vira workitem, com `parent` apontando para o original quando fizer sentido |

4. Decisões do refinamento: comentário no workitem (`workitem_comment`) resumindo `Conversation.md`; critérios de `Confirmation.md` ao fim da descrição.
5. Informe ao usuário o resultado, ex.: "Plane: PROJ-3 atualizado → Todo" (use o identificador do projeto).

### Regras
- Se o MCP `plane` estiver indisponível, termine a parte dos arquivos, avise e marque a sincronização como pendente (não bloqueie).
- Se o usuário pedir `sincronizar plane`, reconcilie todos os itens de `product-backlog/` com o Plane (arquivos vencem).
- Não crie ciclos, módulos ou estados extras sem o usuário pedir. Labels só `refinando` (crie se não existir).
- Mudanças feitas direto no Plane (ex.: responsável, datas) não são sobrescritas pela sincronização; só estado, título, descrição e ordem são.
