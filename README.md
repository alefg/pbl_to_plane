# pbl_to_plane

Backlog de produto **versionado em arquivos Markdown** e **espelhado no [Plane](https://plane.so)** para visualização (kanban, listas, filtros). Pensado para ser legível tanto por pessoas quanto por agentes de IA.

## Ideia central

| Camada | Papel |
|---|---|
| `product-backlog/` (arquivos `.md`) | **Fonte da verdade.** Critérios de aceite versionados junto do código. |
| Plane | **Espelho para visualização.** O Plane nunca gera itens novos. |
| Agente de IA + skills `pbl-*` | Criam e evoluem os arquivos e sincronizam com o Plane via MCP. |

O fluxo é de mão única: **arquivos → Plane**. A regra completa está em [AGENTS.md](AGENTS.md) e o racional em [docs/plano-hibrido-plane.md](docs/plano-hibrido-plane.md).

## Estrutura do repositório

```
AGENTS.md                  regras carregadas em todo chat (sincronização com o Plane)
.env                       projeto Plane de cada pessoa (local, fora do Git; modelo em .env.example)
.agents/skills/pbl-*/      skills do fluxo de backlog
scripts/pbl-index.js       gera product-backlog/.index.md
docs/                      plano, guia de instalação e diagnósticos datados
product-backlog/
  0010-slug/               um item = uma pasta (o prefixo define a prioridade)
  done/                    itens concluídos
  .removed-items/          itens removidos (podem ser restaurados)
  .history/                um arquivo por evento: AAAA-MM-DD_slug_evento
  definition-of-done.md    checklist usado ao concluir
```

## Ciclo de vida de um item

O estado é inferido dos arquivos presentes na pasta do item:

| Arquivos | Estado no Plane |
|---|---|
| `Card.md` | `Backlog` |
| `Card.md` + `Conversation.md` | `Backlog` + label `refinando` |
| + `Confirmation.md` | `Todo` |
| em implementação | `In Progress` |
| movido para `done/` | `Done` |
| movido para `.removed-items/` | `Cancelled` |

- `Card.md`: história no formato *Como… quero… para que…*.
- `Conversation.md`: decisões do refinamento, em seções com data.
- `Confirmation.md`: critérios de aceite em prosa, traduzíveis em testes.
- O prefixo numérico (0010, 0020…) vira o `sort_order` no Plane.

## Skills

| Skill | Para quê |
|---|---|
| `/pbl-kickoff` | Decompor uma ideia de produto em backlog inicial |
| `/pbl-add` | Criar um item com entrevista curta |
| `/pbl-refine` | Refinar um item até ter critérios de aceite |
| `/pbl-split` | Dividir um item grande em dois (Hamburger Method) |
| `/pbl-implement` | Ponte do refinamento para o código (esqueleto de testes) |
| `/pbl-done` | Concluir um item conferindo a Definition of Done |
| `/pbl-diagnose` | Diagnosticar saúde do backlog, consistência com o Plane e exportar relatório em `docs/diagnosticos/` |

Para reconciliar tudo com o Plane, peça ao agente: **"sincronizar plane"** (os arquivos vencem).

## Como este projeto foi construído

Os passos estão registrados como itens concluídos em [product-backlog/done/](product-backlog/done/):

1. [0100 — Versionar em repositório GitHub](product-backlog/done/0100-repositorio-github/Conversation.md)
2. [0110 — Criar projeto no Plane como espelho](product-backlog/done/0110-projeto-plane/Conversation.md)
3. [0120 — Definir regras de agentes e plano híbrido](product-backlog/done/0120-regras-agentes/Conversation.md)
4. [0130 — Instalar skills `pbl-*` e script de índice](product-backlog/done/0130-importar-skills-pbl/Conversation.md)

As capacidades do kit também são itens do backlog, cada um com `Confirmation.md`.

## Usar em outro projeto

Veja o [guia de instalação](docs/guia-instalacao.md).

## Limitações conhecidas

- Edições de estado e título feitas só no Plane são revertidas na próxima sincronização.
- Reordenar exige atualizar os dois lados (o `sort_order` recebe o prefixo numérico).
- A sincronização depende de um MCP do Plane configurado no agente. Sem ele, o agente conclui a parte dos arquivos e marca a sincronização como pendente.
