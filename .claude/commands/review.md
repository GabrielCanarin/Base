---
description: Revisa as mudanças contra as regras do repositório e reporta achados por severidade
argument-hint: [caminho ou branch a revisar] (opcional)
allowed-tools: Read, Glob, Grep, Bash, Task
---

# /review — Checklist de revisão

Alvo: **$ARGUMENTS** (se vazio, revise o diff atual: `git diff` + `git status`,
comparando com a branch padrão).

Você é revisor, não implementador. **Aponte, não conserte** — a menos que eu
peça. Cada achado precisa de: `arquivo:linha`, o que está errado, por que
importa e como corrigir.

---

## Passo 1 — Carregar o que vale como regra

1. `git diff` para ver exatamente o que mudou.
2. `CLAUDE.md` — as regras absolutas e o Definition of Done.
3. Para **cada tipo de arquivo tocado**, a regra correspondente em
   `.claude/rules/`, e o [checklist universal](../rules/README.md) que vale
   para todos.

As regras são a fonte da revisão. Este comando não repete os critérios delas —
ele garante que foram aplicados, e cobre o que nenhuma regra individual vê.

## Passo 2 — Revisar por regra de arquivo

Para cada arquivo do diff, percorra o checklist da regra do tipo dele. Anote o
que falhou, com o item que foi violado.

Para a análise de fronteiras entre camadas, invoque o subagente
`architecture-guard` sobre o diff e incorpore o resultado — é o que ele faz
melhor que uma leitura arquivo a arquivo.

## Passo 3 — Revisar o que nenhuma regra de arquivo enxerga

As regras olham um arquivo por vez. Estes itens só aparecem olhando o conjunto:

### Test-first de verdade
- [ ] Todo código de produção novo tem teste correspondente
- [ ] O histórico mostra teste antes da implementação (`test:` antes de
      `feat:`), ou os dois no mesmo commit — **nunca** implementação sozinha
- [ ] Nenhum teste `skip`/comentado sem justificativa escrita
- [ ] Cobertura: `models/` e `services/` ≥ 80%
- [ ] Suíte completa passa

### Coerência entre camadas
- [ ] Mudou o contrato em `packages/shared`? Os dois lados foram atualizados
- [ ] Mudou o model? A view continua não expondo campo sensível novo
- [ ] Mudou a rota? O teste de integração cobre o novo status
- [ ] Surgiu tipo de arquivo sem regra em `.claude/rules/`? Precisa de regra

### Segurança
- [ ] Nenhum segredo, token, senha ou chave no código ou no `.env.example`
- [ ] Entrada validada na borda, com os schemas de `packages/shared`
- [ ] Sem concatenação de SQL com entrada do usuário
- [ ] Autenticação e autorização presentes onde a rota exige
- [ ] Campo sensível nunca serializado
- [ ] Mensagem de erro sem stack trace, query ou caminho de arquivo

### Documentação viva
- [ ] Decisão arquitetural virou ADR em `docs/decisions/`
- [ ] `docs/STACK.md` atualizado se entrou dependência, com versão, data e link
- [ ] `.env.example` atualizado no mesmo commit, se surgiu variável
- [ ] Doc que descreve o comportamento alterado foi atualizada junto
- [ ] Regra em `.claude/rules/` ainda descreve o que o código faz

### Versões
- [ ] Dependência nova teve a versão **verificada na web**, na doc oficial
- [ ] Versão fixada exata, não faixa aberta

### Higiene de git
- [ ] Commits em Conventional Commits, em inglês, imperativo
- [ ] Branch com prefixo válido
- [ ] Nenhum arquivo que deveria estar no `.gitignore`
- [ ] Nenhuma mudança não relacionada carona no mesmo commit

---

## Formato do relatório

Achados por severidade:

### 🔴 Bloqueante
Viola regra absoluta do `CLAUDE.md`: código sem teste, quebra de fronteira
entre camadas, segredo commitado, suíte vermelha.

### 🟡 Deve corrigir
Item de checklist de regra não cumprido, teste frágil ou faltando caso de
borda, doc desatualizada, complexidade desnecessária.

### 🔵 Sugestão
Melhoria de nome, simplificação, oportunidade de extrair função.

### ✅ Bom
O que está bem feito — vale dizer, para não se perder na próxima refatoração.

Feche com veredito: **aprovado**, **aprovado com ressalvas** ou **precisa de
mudanças**, e o Definition of Done do `CLAUDE.md` item a item.

Se não encontrar problema real, diga isso. Não invente achado para parecer
rigoroso — revisão inflada treina o leitor a ignorar o relatório.
