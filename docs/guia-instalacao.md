# Guia de instalação

Como replicar este fluxo (backlog em arquivos + espelho no Plane) em outro repositório.

## Pré-requisitos

- `git` e, para publicar no GitHub, a CLI [`gh`](https://cli.github.com) autenticada (`gh auth login`).
- `node` (para `scripts/pbl-index.js`).
- Uma conta/instância do Plane com acesso ao workspace.
- Um agente de IA que:
  - leia `AGENTS.md` na raiz;
  - carregue skills de `.agents/skills/`;
  - tenha o **MCP do Plane** configurado e autenticado.

## Passo a passo

### 1. Obter os arquivos do kit

```bash
git clone https://github.com/<seu-usuario>/pbl_to_plane.git /tmp/pbl_to_plane
cd <seu-repositorio>
cp -r /tmp/pbl_to_plane/.agents /tmp/pbl_to_plane/scripts .
cp /tmp/pbl_to_plane/AGENTS.md .
```

Se o seu repositório já tem um `AGENTS.md`, acrescente nele a seção "Backlog híbrido" em vez de sobrescrever.

### 2. Criar o projeto no Plane

Peça ao agente, ou crie manualmente no Plane:

- um projeto com nome e identificador curto (ex.: `ABC`);
- mantenha os 5 estados padrão: Backlog, Todo, In Progress, Done, Cancelled;
- uma label chamada `refinando`.

### 3. Configurar `pbl.config.json`

Na raiz do repositório:

```json
{
  "planeProjectId": "<uuid do projeto>",
  "planeIdentifier": "ABC"
}
```

Se o arquivo não existir, o agente lista os projetos do Plane, propõe um e grava a escolha. Para não usar o Plane, use `{ "plane": false }`.

### 4. Criar o backlog

Peça ao agente `/pbl-kickoff` (ideia de produto inteira) ou `/pbl-add` (um item). Ele cria `product-backlog/`, os Cards e o `definition-of-done.md`, e espelha tudo no Plane.

### 5. Trabalhar no dia a dia

`/pbl-refine` → `/pbl-implement` → `/pbl-done`. Depois de cada mudança o agente roda `node scripts/pbl-index.js` e sincroniza com o Plane, informando algo como "Plane: ABC-3 atualizado → Todo".

### 6. Versionar

```bash
git add -A && git commit -m "chore: backlog inicial"
gh repo create <nome> --private --source=. --remote=origin --push
```

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `push` por SSH trava | Porta 22 bloqueada | Trocar o remote para HTTPS e usar `gh auth git-credential` |
| `node: comando não encontrado` | Node fora do `PATH` do agente (ex.: instalado via nvm) | Usar o caminho completo do binário |
| Itens duplicados no Plane | `external_id` diferente do slug | Reconciliar com "sincronizar plane" |
| Skills não aparecem | Sessão iniciada antes da cópia | Abrir um novo chat no projeto |
