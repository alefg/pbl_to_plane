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

### 3. Configurar o `.env` (local, nunca versionado)

O projeto Plane é configuração de cada pessoa. Copie o modelo e preencha:

```bash
cp /tmp/pbl_to_plane/.env.example .env
```

```
PBL_PLANE_PROJECT_ID=<uuid do projeto>
PBL_PLANE_IDENTIFIER=ABC
```

Garanta que o `.env` está no `.gitignore` (copie o `.gitignore` do kit ou acrescente a linha `.env`).

Se o `.env` não existir ou faltar o ID, o agente avisa que não conseguiu acessar o Plane, pede as informações que faltam, lista os projetos para você escolher e grava a escolha no `.env`. Para não usar o Plane, defina `PBL_PLANE=false`.

O `pbl.config.json` é opcional e serve só para opções das skills (`testCommand`, `blogPath`, `domainGlossary`, `designManifest`).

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
