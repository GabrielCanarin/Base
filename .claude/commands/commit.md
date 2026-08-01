---
description: Cria branch a partir da main atualizada, commita, abre o PR, faz o merge e limpa a branch
argument-hint: <NomeDaBranch> [mensagem do commit]
allowed-tools: Read, Glob, Grep, Bash
---

# /commit — Commit, PR e merge na main

Argumentos: **$ARGUMENTS**

O primeiro argumento é o **nome da branch em inglês** (PascalCase, sem data —
a data é calculada automaticamente). O resto, se houver, é a mensagem do commit.

Se `$ARGUMENTS` estiver vazio, pergunte o nome da branch antes de qualquer
coisa. Não invente nome.

---

## Passo 0 — Diagnóstico

Rode e leia antes de agir:

```bash
git status
git branch --show-current
git remote -v
git diff --stat
```

Decida com base no resultado:

| Situação | O que fazer |
| --- | --- |
| Nada modificado | **Pare.** Não há o que commitar — avise e encerre. |
| Sem remote configurado | Modo local (ver Passo 5b). Avise que não haverá PR. |
| `gh` não instalado ou não autenticado | Modo local (Passo 5b). Avise. |
| Já existe branch com o nome do dia | Sufixe com `-2`, `-3`… e avise qual usou. |

## Passo 1 — Verificação antes de commitar

Leia `docs/STACK.md`:

- **Vazio** (projeto não instanciado): pule esta verificação.
- **Preenchido**: rode lint e a suíte completa com os comandos registrados lá.
  Se qualquer um falhar, **pare e mostre a saída** — não commite código
  quebrado. Só siga se eu mandar seguir mesmo assim.

Confira também que nenhum segredo entrou no diff: valor real em `.env.example`,
token, chave, senha. Se houver, pare e aponte.

## Passo 2 — Ir para a main e atualizar

```bash
git checkout main
git pull
```

Detalhes que importam:

- Se a branch padrão for `master` em vez de `main`, use a que existe de fato
  (`git symbolic-ref refs/remotes/origin/HEAD` ou `git branch --list`).
- Se já estiver na main, pule o `checkout`.
- Se o `checkout` falhar porque mudanças locais conflitam com a main:
  `git stash push -u` → `git checkout main` → `git pull` → siga para o Passo 3
  e dê `git stash pop` **depois** de criar a branch.
- Sem remote, o `git pull` é pulado.
- Se o `pull` trouxer conflito, **pare** e me mostre — não resolva conflito
  de merge por conta própria.

## Passo 3 — Criar a branch

Padrão: `DDMM-NomeEmIngles`

```
0108-FirstBranch
1503-AddUserLogin
2712-FixOrderRounding
```

- `DDMM` = dia e mês de **hoje**, obtidos do sistema — nunca da sua memória:
  - PowerShell: `Get-Date -Format "ddMM"`
  - bash: `date +%d%m`
- Nome em **inglês**, PascalCase, descritivo do que a branch entrega.
- Se eu passei o nome com a data junto, não duplique o prefixo.

```bash
git checkout -b 0108-FirstBranch
```

## Passo 4 — Commitar

```bash
git add -A
git commit -m "<tipo>(<escopo>): <descrição no imperativo>"
```

A mensagem segue Conventional Commits, **em inglês**, imperativo, minúscula,
sem ponto final: `feat(user): add email verification on signup`.

Se eu passei a mensagem nos argumentos, use-a — corrigindo o formato se estiver
fora do padrão. Se não passei, gere a partir do diff real, descrevendo o
comportamento, não os arquivos tocados.

Confira o resultado com `git log --oneline -1` antes de seguir.

## Passo 5a — PR e merge (com remote + `gh`)

```bash
git push -u origin 0108-FirstBranch
gh pr create --base main --title "<mesmo título do commit>" --body "<resumo>"
gh pr merge --squash --delete-branch
```

Sobre "aprovar o PR": **o GitHub não permite aprovar o próprio pull request** —
`gh pr review --approve` falha com _"Can not approve your own pull request"_.
Então:

- Repositório seu, sem regra de proteção: o `gh pr merge` já resolve. É o
  caminho normal.
- Branch protegida exigindo revisão de outra pessoa: o merge vai falhar. **Pare,
  mostre o link do PR** e avise que ele precisa de aprovação de terceiro. Não
  tente contornar proteção de branch.
- Se o merge falhar por conflito: pare e me mostre. Não force nada.

Use `--squash` por padrão. Se eu pedir para preservar o histórico da branch,
use `--merge`.

## Passo 5b — Modo local (sem remote ou sem `gh`)

Não existe PR sem remote. Nesse caso, faça o merge local e **diga claramente
que não houve PR**:

```bash
git checkout main
git merge --no-ff 0108-FirstBranch
```

## Passo 6 — Voltar para a main e limpar

```bash
git checkout main
git pull                      # se houver remote
git branch -d 0108-FirstBranch
```

- Use `-d` (minúsculo), nunca `-D`. Se o `-d` recusar, é porque o conteúdo
  **não** foi integrado: pare e investigue em vez de forçar.
- Com `--delete-branch` no passo 5a, a branch remota já foi removida; a local
  pode sobrar — apague com `-d`.
- Confirme o estado final: `git status` limpo e `git branch` sem a branch criada.

## Passo 7 — Relatório

- ✅ branch criada
- ✅ commit (hash e mensagem)
- ✅ link do PR e como foi mergeado (squash/merge/local)
- ✅ branch apagada, local e remota
- ✅ branch atual e `git status`
- ⚠️ o que foi pulado e por quê (sem remote, lint não rodado, etc.)

---

## Não faça

- ❌ Commitar direto na main — o fluxo inteiro existe para evitar isso.
- ❌ `git push --force`, `git reset --hard` ou `git branch -D`.
- ❌ Resolver conflito de merge sozinho — pare e mostre.
- ❌ Contornar proteção de branch ou tentar aprovar o próprio PR.
- ❌ Commitar segredo, `.env` ou chave.
- ❌ Commitar com a suíte vermelha, quando já existe suíte.
- ❌ Inventar a data — leia do sistema.
- ❌ Mensagem de commit em português, no passado ou genérica (`update`, `WIP`).
