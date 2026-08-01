---
description: Instancia o template base escolhendo linguagem e stack, com versões pesquisadas na web
argument-hint: <linguagem> (ex.- TypeScript, Python, Go)
allowed-tools: Read, Write, Edit, Glob, Grep, WebSearch, WebFetch, Bash
---

# /init-project — Instanciar o projeto

Linguagem/stack pedida: **$ARGUMENTS**

Este comando transforma o template agnóstico em um projeto real. É a **única**
ação permitida enquanto `docs/STACK.md` não estiver preenchido.

Se `$ARGUMENTS` estiver vazio, pergunte qual linguagem antes de qualquer coisa.
Não escolha por conta própria.

---

## Passo 0 — Verificar estado

1. Leia `docs/STACK.md`. Se a tabela **já estiver preenchida**, o projeto já foi
   instanciado: **pare** e avise. Não reinstancie por cima — se a intenção for
   trocar de stack, isso é um ADR novo, não um `/init-project`.
2. Leia `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/TESTING.md` e
   `docs/CONVENTIONS.md` para carregar as regras que valem daqui pra frente.
   Leia também `.claude/rules/README.md` e as regras dos tipos que você vai
   criar no exemplo mínimo — o código de exemplo precisa ser o modelo de como
   se escreve neste repositório.
3. Leia `docs/DESIGN.md`. Se estiver preenchido, use-o para dimensionar as
   escolhas (precisa de banco relacional? fila? autenticação?). Se estiver
   vazio, siga mesmo assim e avise ao final que ele deve ser preenchido.

## Passo 1 — Pesquisar versões atuais na web

> **Regra inegociável:** nunca use versões da sua memória de treino. Elas
> estão desatualizadas por definição. Pesquise **cada** item na web e confirme
> na documentação oficial.

Para a linguagem escolhida, pesquise a versão estável mais recente e a forma
de instalação atual de:

| # | Item |
| --- | --- |
| 1 | runtime da linguagem (versão LTS/estável recomendada) |
| 2 | framework web que suporte MVC |
| 3 | ORM / camada de acesso a dados |
| 4 | banco de dados |
| 5 | framework de testes |
| 6 | ferramenta de cobertura |
| 7 | linter |
| 8 | formatter |
| 9 | gerenciador de pacotes |
| 10 | gerenciador de monorepo adequado à linguagem |
| 11 | framework de frontend + bundler |
| 12 | framework de testes e2e |

Para cada item, anote: **nome, versão exata, data da verificação (hoje) e link
da doc oficial**.

Ao pesquisar:
- prefira a documentação oficial e a página de releases do projeto;
- confirme a versão na fonte primária, não em blog ou tutorial;
- verifique compatibilidade entre as peças (a versão do ORM suporta a versão
  do runtime?);
- se uma versão for muito recente e ainda marcada como beta/RC, prefira a
  estável anterior e **diga isso** na proposta.

## Passo 2 — Propor e ESPERAR aprovação

Apresente a proposta em tabela:

```
| Ferramenta | Escolha | Versão | Verificado em | Doc oficial |
```

Junto com:
- **uma frase de justificativa por escolha** — por que essa e não a óbvia
  alternativa;
- alternativas descartadas e o motivo;
- qualquer risco (ferramenta jovem, breaking change recente, incompatibilidade).

> 🛑 **PARE AQUI.** Não instale nada, não crie arquivo de configuração, não rode
> gerenciador de pacotes. Aguarde minha aprovação explícita. Se eu pedir
> troca de alguma peça, refaça a pesquisa para o item trocado e apresente de novo.

## Passo 3 — Instalar e configurar (só após aprovação)

1. Inicialize o monorepo com o gerenciador escolhido, respeitando a estrutura
   existente (`apps/api`, `apps/web`, `packages/shared`, `packages/config`).
   **Não reorganize a árvore de pastas** — ela é a arquitetura.
2. Instale as dependências nas versões aprovadas — versões **exatas**, não
   faixas abertas.
3. Configure linter e formatter em `packages/config`, compartilhados pelos
   dois apps.
4. Configure o framework de testes com:
   - relatório de cobertura ligado;
   - **limite mínimo de 80% em `models/` e `services/`** falhando o comando
     quando não atingido;
   - banco de teste separado do de desenvolvimento.
5. Crie os scripts do projeto: instalar, dev (api e web), test, test:watch,
   coverage, lint, format, build, migrations.
6. Configure o pipeline de CI em `infra/ci/` na ordem `lint → test → build`.
7. Atualize `.env.example` com as variáveis que a stack realmente exige
   (respeitando prefixos de bundler, se houver).
8. Atualize `.editorconfig` se a linguagem tiver convenção própria de indentação.

## Passo 4 — Provar o ciclo red-green (test-first)

Crie um exemplo mínimo **de cada camada MVC**, e crie **na ordem do TDD**.
Este passo não é decoração: é a prova de que o pipeline funciona.

Para cada camada:

1. **Escreva o teste primeiro.**
2. **Rode e mostre a falha.** Cole a saída real do erro na sua resposta — eu
   quero ver o red acontecendo. Confirme que falha pelo motivo certo (asserção,
   não erro de configuração).
3. Implemente o mínimo.
4. **Rode e mostre o verde.**

Ordem sugerida, com a entidade de exemplo `health` ou `user`:

| Ordem | Camada | Teste | Implementação |
| --- | --- | --- | --- |
| 1 | model | unit: uma invariante da entidade | `<resource>.model.*` |
| 2 | view | unit: serialização, campo sensível omitido | `<resource>.view.*` |
| 3 | service | unit: caso de uso com borda dublada | `<resource>.service.*` |
| 4 | controller + route | integration: status e corpo da resposta | `<resource>.controller.*`, `<resource>.routes.*` |
| 5 | shared | contrato usado pelos dois lados | `packages/shared` |
| 6 | web | componente/serviço consumindo o contrato | `apps/web/src/services` |
| 7 | e2e | um fluxo ponta a ponta em `tests/e2e/` | — |

Ao final, rode **lint + suíte completa + cobertura** e mostre a saída.

## Passo 5 — Preencher a documentação

1. **`docs/STACK.md`** — tabela completa com nome, versão, data e link;
   convenções da linguagem (sufixo de teste, case de arquivos e de funções);
   tabela de scripts com os comandos reais; exclusões de cobertura.
2. **`docs/SETUP.md`** — pré-requisitos com versões, passo a passo real de
   instalação, comandos do dia a dia, e problemas comuns que você encontrou
   durante a instalação.
3. **`docs/CONVENTIONS.md`** — ajuste a seção de nomenclatura se a linguagem
   impõe convenção idiomática diferente (`snake_case`, `*_test.go`).
   Ajuste também os cabeçalhos de `.claude/rules/*.md`, trocando `.*` pela
   extensão real e o sufixo de teste pelo idiomático da linguagem. Se a stack
   introduzir um tipo de arquivo que ainda não tem regra (job, worker,
   resolver, store), **crie a regra** seguindo o formato da pasta.
4. **`apps/api/README.md`** e **`apps/web/README.md`** — troque os placeholders
   de extensão pelos arquivos reais.
5. **`infra/ci/README.md`** e **`infra/docker/README.md`** — descreva o que foi
   configurado de fato.

## Passo 6 — Gerar o comando `/test`

Com os comandos reais da stack já conhecidos, crie `.claude/commands/test.md`.
Ele não existe no template justamente porque não há como escrevê-lo antes de
saber qual é o runner.

O comando deve, nesta ordem, usando os comandos registrados em `docs/STACK.md`:

1. rodar lint e format check;
2. rodar a suíte completa;
3. rodar o relatório de cobertura e conferir os mínimos de `docs/TESTING.md`
   (80% em `models/` e `services/`);
4. parar na primeira etapa que falhar, mostrando a **saída real** do erro;
5. no fim, resumir: etapas que passaram, o que falhou, arquivos abaixo do
   mínimo de cobertura e testes pulados sem justificativa.

Aceite um argumento opcional de caminho ou padrão, para rodar só um recorte da
suíte, e documente isso no `argument-hint`. Não invente flags: use as que a
ferramenta escolhida realmente tem, confirmadas na doc oficial.

Depois de criar, adicione `/test` à lista de comandos do `CLAUDE.md` e do
`README.md`.

## Passo 7 — Registrar o ADR 0001

Crie `docs/decisions/0001-choose-<stack>-stack.md` a partir de
`0000-template.md`, com:

- **Contexto**: requisitos que guiaram a escolha (de `DESIGN.md`, se houver);
- **Decisão**: a stack aprovada, com versões e datas de verificação;
- **Alternativas consideradas**: as que você pesquisou e descartou, com o
  motivo real de cada descarte;
- **Consequências**: incluindo as negativas — toda stack tem;
- **Como reverter**: quão caro seria trocar depois.

Status: `Aceito`. Data: hoje.

## Passo 8 — Commit

Um commit por etapa lógica, em Conventional Commits, em inglês:

```
chore(setup): install <stack> toolchain with pinned versions
test(api): add failing tests for example MVC layers
feat(api): implement minimal MVC example passing tests
docs(stack): record chosen stack, versions and setup guide
docs(decisions): add ADR 0001 choosing the <stack> stack
chore(claude): add /test command for the chosen stack
```

## Passo 9 — Relatório final

Encerre com:

- ✅ a stack instalada, com versões;
- ✅ a saída da suíte completa e da cobertura;
- ✅ os arquivos criados por camada;
- ⚠️ o que ficou pendente (ex.: `docs/DESIGN.md` ainda vazio);
- 👉 o próximo passo sugerido (preencher `docs/DESIGN.md` ou começar a
  primeira feature pelo ciclo TDD).

---

## Não faça

- ❌ Instalar qualquer coisa antes da aprovação do Passo 2.
- ❌ Usar versões de memória sem verificar na web.
- ❌ Escrever implementação antes do teste correspondente.
- ❌ Pular a demonstração do red — ver a falha é o ponto do exercício.
- ❌ Reorganizar a estrutura de pastas do template.
- ❌ Deixar `docs/STACK.md` ou `docs/SETUP.md` com placeholders.
- ❌ Colocar valores reais de segredo no `.env.example`.
