# Convenções

> **Regra guarda-chuva: documentação em português, código em inglês.**
> Docs, ADRs, comentários de decisão e este arquivo em PT-BR. Nomes de
> arquivos, pastas, variáveis, funções, classes, branches e mensagens de
> commit em inglês, sempre.

## Idioma

| Onde | Idioma |
| --- | --- |
| `docs/`, `CLAUDE.md`, READMEs, ADRs | Português |
| Nomes de arquivos e pastas | Inglês |
| Variáveis, funções, classes, tipos | Inglês |
| Mensagens de commit e PRs | Inglês |
| Comentários no código | Inglês |
| Mensagens de erro voltadas ao usuário final | Idioma do produto (i18n) |

## Padrão de escrita por tipo de arquivo

Este documento cobre as convenções gerais. O padrão de escrita **de cada tipo
de arquivo** — estrutura, o que deve e o que nunca pode conter, testes
obrigatórios e checklist — vive em [`../.claude/rules/`](../.claude/rules/),
uma regra por tipo. Leia a regra do tipo antes de criar ou alterar um arquivo
daquele tipo.

## Nomenclatura de arquivos por camada

O padrão é `<recurso>.<camada>.<ext>` — o recurso primeiro, para que todos os
arquivos de uma mesma entidade fiquem agrupados na listagem da pasta.

| Camada | Padrão | Exemplo |
| --- | --- | --- |
| Model | `<resource>.model.*` | `user.model.ts` / `user_model.py` |
| View | `<resource>.view.*` | `user.view.ts` |
| Controller | `<resource>.controller.*` | `user.controller.ts` |
| Route | `<resource>.routes.*` | `user.routes.ts` |
| Service | `<resource>.service.*` | `payment.service.ts` |
| Middleware | `<name>.middleware.*` | `auth.middleware.ts` |
| Config | `<name>.config.*` | `database.config.ts` |
| Teste | `<arquivo-testado>.test.*` | `user.model.test.ts` |
| Contrato compartilhado | `<resource>.contract.*` | `user.contract.ts` |

**Recurso sempre no singular** (`user.model.ts`, não `users.model.ts`), mesmo
quando a rota é plural (`GET /users`). A entidade é uma; a coleção é o plural
na URL.

Linguagens com convenção idiomática forte prevalecem sobre o formato acima —
Python usa `snake_case` (`user_model.py`, `test_user_model.py`), Go usa
`user.go` / `user_test.go`. A instanciação registra a variante escolhida em
[`STACK.md`](STACK.md).

### Convenção dentro do código

| Elemento | Padrão | Exemplo |
| --- | --- | --- |
| Classe / tipo | `PascalCase` | `UserService`, `OrderStatus` |
| Função / método | idiomático da linguagem | `createUser` / `create_user` |
| Variável | idiomático da linguagem | `activeUsers` / `active_users` |
| Constante | `UPPER_SNAKE_CASE` | `MAX_LOGIN_ATTEMPTS` |
| Booleano | prefixo `is`/`has`/`can` | `isActive`, `hasPermission` |
| Pasta | `kebab-case` plural | `controllers/`, `payment-gateways/` |

Evite abreviações que só fazem sentido para quem escreveu (`usrCtrl`, `pmtSvc`).
Nomes longos e claros custam nada — o editor completa.

## Branches

```
<tipo>/<descrição-curta-em-kebab-case>
```

| Prefixo | Uso |
| --- | --- |
| `feat/` | nova funcionalidade |
| `fix/` | correção de bug |
| `refactor/` | mudança interna sem alterar comportamento |
| `test/` | apenas testes |
| `docs/` | apenas documentação |
| `chore/` | build, deps, config, tarefas de manutenção |

Exemplos: `feat/user-authentication`, `fix/order-total-rounding`,
`chore/bump-test-runner`.

Regras:
- Branch curta e focada — uma unidade de trabalho, não três.
- Nunca commite direto na branch padrão.
- Se houver rastreamento de issues, o número pode entrar no fim:
  `feat/user-authentication-42`.

## Commits — Conventional Commits

```
<tipo>(<escopo opcional>): <descrição no imperativo>

<corpo opcional explicando o porquê>

<rodapé opcional: BREAKING CHANGE, refs>
```

| Tipo | Quando usar |
| --- | --- |
| `feat` | nova funcionalidade visível ao usuário |
| `fix` | correção de bug |
| `test` | adiciona ou ajusta testes |
| `docs` | apenas documentação |
| `refactor` | reestrutura sem mudar comportamento |
| `chore` | deps, configs, tooling |
| `perf` | melhoria de performance |
| `style` | formatação, sem efeito em código |
| `ci` | pipeline de integração |

Regras da descrição:
- **Em inglês**, no imperativo: `add`, não `added`/`adds`.
- Minúscula inicial, sem ponto final.
- Até ~72 caracteres.
- Escopo é o módulo ou recurso: `feat(user): ...`, `fix(api): ...`.

O **corpo** explica *por quê*, não *o quê* — o diff já mostra o quê.

```
✅ feat(user): add email verification on signup
✅ fix(order): round total to two decimals before persisting
✅ test(payment): cover refund of partially paid orders
✅ docs(architecture): clarify dependency direction rule
❌ updates
❌ WIP
❌ feat: adicionei validação de email        (português)
❌ Fixed the bug.                            (passado, maiúscula, ponto)
```

Breaking change:

```
feat(api)!: return paginated envelope from GET /users

BREAKING CHANGE: the endpoint now returns { data, meta } instead of a
bare array. Clients must read the `data` field.
```

### Granularidade

Um commit = uma mudança coerente com a suíte verde. Seguindo TDD, o padrão
natural é:

```
test(user): add failing test for duplicate email rejection
feat(user): reject signup when email already exists
```

Também é aceitável um único commit `feat:` contendo teste + implementação —
o que **não** é aceitável é implementação sem teste, ou um commit gigante
misturando feature, refatoração e ajuste de config.

## Pull Requests

Título do PR segue o mesmo formato do commit: `feat(user): add email verification`.

Estrutura do corpo:

```markdown
## O que muda
Descrição curta do comportamento novo ou corrigido.

## Por quê
Contexto, problema que motivou, link para issue/ADR.

## Como testar
Passos para verificar manualmente, se aplicável.

## Checklist
- [ ] Testes escritos antes da implementação
- [ ] Suíte completa passando
- [ ] Lint/format sem erros
- [ ] Fronteiras MVC respeitadas
- [ ] Docs/ADRs atualizados
- [ ] `.env.example` atualizado, se surgiram variáveis novas
```

Regras:
- PR pequeno é revisado; PR de 2.000 linhas é aprovado sem leitura. Prefira
  fatiar.
- PR que muda arquitetura precisa de ADR referenciado.
- CI verde é pré-requisito, não detalhe.

## Estrutura de código

- **Uma responsabilidade por arquivo.** Um model por arquivo, um controller
  por recurso.
- **Imports agrupados**: biblioteca padrão → dependências externas → código
  interno, separados por linha em branco.
- **Sem código morto.** Não comente código "para depois" — o git guarda.
- **Sem números mágicos.** Extraia constantes nomeadas.

## Comentários — a regra é não escrever

Código autoexplicativo é o padrão. **Não escreva comentários.** O nome da
função, da variável e do teste deve carregar a explicação.

Comentário só se justifica quando registra um **porquê** que o código não pode
expressar: um workaround para bug de biblioteca de terceiro (com link), uma
exigência legal, uma decisão contraintuitiva que alguém tentaria "corrigir".
Nesses casos, prefira o ADR e referencie-o.

```
❌ // incrementa o contador
❌ // função que cria um usuário
❌ // const oldLogic = ... (código comentado — apague, o git guarda)
✅ // Workaround: lib X trunca datas antes da v2.3 (link do issue)
```

Se um trecho só é compreensível com comentário, o problema é o trecho:
renomeie, extraia uma função, simplifique.

## Simplicidade

- Escreva a solução mais simples que resolve o problema **de hoje**.
- Prefira código óbvio a código curto ou esperto.
- Sem abstração especulativa e sem generalização para requisito inexistente
  (YAGNI). Duplicar duas vezes custa menos que a abstração errada.
- Funções pequenas, uma responsabilidade, poucos parâmetros.
- Pouco aninhamento: use **retorno antecipado** em vez de `if` encadeado.
- Trate erro de forma explícita — nada de engolir exceção em silêncio.
- Siga a convenção idiomática da linguagem escolhida antes de qualquer
  preferência pessoal.

## Variáveis de ambiente

- `UPPER_SNAKE_CASE`, agrupadas por área.
- Toda variável nova entra no `.env.example` com placeholder e comentário no
  **mesmo commit** que a introduz.
- Lidas e validadas em `config/` — nunca espalhadas pelo código.
- Valor real nunca é commitado. Nunca.

## Documentação

- ADRs em `docs/decisions/`, numerados sequencialmente
  (`0001-choose-stack.md`), a partir do template `0000-template.md`.
- Doc que diverge do código é pior que doc ausente: atualize no mesmo commit
  que muda o comportamento.
- READMEs de pasta são curtos (5–15 linhas): o que vive ali, o que nunca deve
  viver ali, como a pasta é preenchida.
