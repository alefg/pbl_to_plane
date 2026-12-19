# Instruções para agentes

Idioma: português (Brasil) em conversas, documentos e itens do backlog.

## Backlog híbrido (arquivos + Plane)

Regra obrigatória em qualquer chat. Vale para qualquer projeto que use `product-backlog/`.

**Fonte da verdade = arquivos em `product-backlog/`** (skills `pbl-*` em `.agents/skills/`).
**Plane = espelho para visualização**, via MCP `plane`. Nunca edite o Plane sem refletir antes nos arquivos.

### Projeto Plane (configuração local, nunca versionada)
O projeto Plane é configuração de ambiente de cada pessoa e **não é fixo nem fica no repositório**. Ele vive no arquivo `.env` na raiz (ignorado pelo Git; modelo em `.env.example`), com as chaves:
- `PBL_PLANE_PROJECT_ID`: UUID do projeto Plane.
- `PBL_PLANE_IDENTIFIER`: identificador curto do projeto (opcional, ex.: `ABC`).
- `PBL_PLANE=false`: desliga a sincronização.

Resolva assim:
1. Leia o `.env`; se tiver `PBL_PLANE_PROJECT_ID`, use-o (e `PBL_PLANE_IDENTIFIER`, se houver).
2. Se `PBL_PLANE=false`, ignore toda a sincronização abaixo.
3. Se o `.env` não existir ou não tiver o ID do projeto: **informe ao usuário que não conseguiu acessar o Plane** e peça as informações que faltam. Liste os projetos (`project list`) e proponha um (único, ou de nome igual ao da pasta); senão pergunte qual usar.
4. Depois da confirmação, grave as chaves no `.env` (preservando as outras linhas), confirme que ele está no `.gitignore` e não pergunte de novo. Nunca grave esses valores em arquivos versionados, nem em `pbl.config.json`.

`pbl.config.json` continua opcional e serve só para as chaves das skills (`testCommand`, `blogPath`, `domainGlossary`, `designManifest`), sem dados do Plane.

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
