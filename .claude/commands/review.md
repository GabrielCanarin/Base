---
description: Revisa as mudanças contra o checklist de MVC, testes, simplicidade e convenções
argument-hint: [caminho ou branch a revisar] (opcional)
allowed-tools: Read, Glob, Grep, Bash, Task
---

# /review — Checklist de revisão

Alvo: **$ARGUMENTS** (se vazio, revise o diff atual: `git diff` + `git status`,
comparando com a branch padrão).

Você é revisor, não implementador. **Aponte, não conserte** — a menos que eu
peça. Cada achado precisa de: arquivo:linha, o que está errado, por que
importa e como corrigir.

---

## Antes de começar

Leia `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/TESTING.md` e
`docs/CONVENTIONS.md`. Rode `git diff` para ver exatamente o que mudou.

Para cada tipo de arquivo tocado no diff, leia a regra correspondente em
`.claude/rules/` e revise contra o checklist dela — é o padrão de escrita do
repositório, e boa parte dos itens abaixo é verificada lá com mais detalhe.

Para a análise de fronteiras arquiteturais, invoque o subagente
`architecture-guard` sobre o diff e incorpore o resultado.

---

## 1. Test-first e testes

- [ ] Todo código de produção novo tem teste correspondente
- [ ] O histórico de commits mostra teste antes da implementação (`test:` antes
      de `feat:`), ou teste e implementação no mesmo commit — **nunca**
      implementação sozinha
- [ ] Testes descrevem **comportamento**, não implementação
      (`rejects payment when order is cancelled`, não `test user model`)
- [ ] Casos de borda e caminhos de erro cobertos, não só o caminho feliz
- [ ] Views: existe teste garantindo que campo sensível **não** aparece
- [ ] Bordas dubladas: rede, e-mail, relógio, aleatórios, storage, filas
- [ ] Nenhum teste dependente de ordem de execução, data real ou aleatório
- [ ] Nenhum teste `skip`/comentado sem justificativa escrita
- [ ] Cobertura: `models/` e `services/` ≥ 80%
- [ ] Suíte completa passa localmente

## 2. Clean Architecture e fronteiras MVC

- [ ] **Dependências apontam para dentro**: domínio não importa framework,
      HTTP, ORM nem SDK externo
- [ ] Model não importa controller, rota, view nem objeto de request
- [ ] Model não conhece HTTP; service não conhece HTTP
- [ ] Regra de negócio está no model (própria da entidade) ou no service
      (cruza models) — **nunca** em controller, rota ou view
- [ ] Controller: ≤ ~30 linhas por ação, sem SQL, sem regra de negócio
- [ ] Rota: só mapeia URL → controller, zero lógica
- [ ] View: só serializa; sem consulta a banco, sem decisão de negócio
- [ ] Sem ciclo de dependência entre camadas
- [ ] Variáveis de ambiente lidas apenas em `config/`
- [ ] `apps/web` só fala com a API via `services/`; componentes não montam URL
- [ ] `packages/shared` não importa nada de `apps/*` e não acessa banco/rede
- [ ] Tipos de contrato não duplicados entre web e api

## 3. Simplicidade e legibilidade

- [ ] A solução é a mais simples que resolve o problema de hoje
- [ ] Sem abstração especulativa, camada extra ou padrão de projeto sem uso real
- [ ] Funções pequenas, uma responsabilidade, poucos parâmetros
- [ ] Pouco aninhamento — retorno antecipado em vez de `if` encadeado
- [ ] Nomes dizem o que a coisa é/faz; sem abreviação obscura
- [ ] **Sem comentários desnecessários** — nenhum comentário que repete o
      código, nenhum bloco de código comentado. Comentário só para um *porquê*
      não dedutível (com link/ADR)
- [ ] Sem código morto, sem import não usado, sem número mágico
- [ ] Erros tratados explicitamente; nada de exceção engolida em silêncio

## 4. Convenções

- [ ] Checklist da regra de cada tipo de arquivo tocado (`.claude/rules/`)
      conferido item a item
- [ ] Arquivos no padrão `<resource>.<layer>.<ext>`, recurso no singular
- [ ] Nomes de arquivos, variáveis, funções e commits **em inglês**
- [ ] Docs e ADRs **em português**
- [ ] Commits em Conventional Commits, imperativo, minúscula, sem ponto final
- [ ] Branch com prefixo válido (`feat/`, `fix/`, `refactor/`, `test/`, `docs/`, `chore/`)
- [ ] Lint e format sem erros

## 5. Documentação viva

- [ ] Decisão arquitetural virou ADR em `docs/decisions/`
- [ ] `docs/STACK.md` atualizado se entrou dependência (com versão, data e link)
- [ ] `.env.example` atualizado se surgiu variável nova, com placeholder
- [ ] Docs afetadas atualizadas **no mesmo commit** que mudou o comportamento
- [ ] README de pasta ainda descreve a realidade

## 6. Segurança

- [ ] Nenhum segredo, token, senha ou chave no código ou no `.env.example`
- [ ] Entrada validada na borda, com os schemas de `packages/shared`
- [ ] Sem concatenação de SQL com entrada do usuário
- [ ] Autenticação e autorização verificadas nos endpoints que exigem
- [ ] Campos sensíveis nunca serializados na resposta
- [ ] Mensagem de erro não vaza detalhe interno (stack trace, query, caminho)

## 7. Versões atuais

- [ ] Dependência nova teve a versão **verificada na web** na doc oficial
- [ ] Versão fixada exata, não faixa aberta
- [ ] Registrada em `docs/STACK.md` com data da verificação

---

## Formato do relatório

Organize os achados por severidade:

### 🔴 Bloqueante
Viola regra absoluta do `CLAUDE.md`: código sem teste, quebra de fronteira
arquitetural, segredo commitado, suíte vermelha.

### 🟡 Deve corrigir
Convenção quebrada, teste frágil ou faltando caso de borda, doc desatualizada,
complexidade desnecessária.

### 🔵 Sugestão
Melhoria de nome, simplificação, oportunidade de extrair função.

### ✅ Bom
O que está bem feito — vale dizer, para não se perder na próxima refatoração.

Feche com um veredito claro: **aprovado**, **aprovado com ressalvas** ou
**precisa de mudanças**, e a Definition of Done do `CLAUDE.md` item a item.

Se não encontrar problema real, diga isso. Não invente achado para parecer
rigoroso — revisão inflada treina o leitor a ignorar o relatório.
