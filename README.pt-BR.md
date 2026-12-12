# Base — Template Meta para Sistemas Web Fullstack

[English](README.md) | **Português**

Repositório **base agnóstico de linguagem** para iniciar sistemas web fullstack
em monorepo. Este repositório **não é um projeto**: é a fundação que será
instanciada quando você escolher a linguagem/stack do projeto real.

## Por que existe

Todo projeto novo repete as mesmas decisões: como organizar as camadas, onde
vivem os testes, como escrever commits, onde registrar decisões. Este template
já traz tudo isso resolvido — e deixa em aberto apenas o que realmente muda de
projeto para projeto: a linguagem e as ferramentas.

## Princípios

1. **Agnóstico de linguagem** — nada aqui assume Node, Python, Go ou qualquer
   outro runtime. A escolha acontece na instanciação.
2. **Versões sempre atuais** — a IA pesquisa na web a versão estável mais
   recente de cada ferramenta antes de instalar e registra em `docs/STACK.md`.
3. **Arquitetura MVC** no backend, com fronteiras rígidas entre camadas.
4. **Test-first sempre** — nenhum código de produção sem um teste falhando
   antes (red → green → refactor).
5. **Docs em PT-BR, código em inglês** — documentação, ADRs e `CLAUDE.md` em
   português; arquivos, variáveis, funções e commits em inglês.

## Como usar

### 1. Clonar como base do seu projeto

```bash
git clone <url-deste-repo> meu-projeto
cd meu-projeto
rm -rf .git && git init
```

### 2. Instanciar

Abra o Claude Code na pasta e rode:

```
/init-project <linguagem>
```

Exemplos: `/init-project TypeScript`, `/init-project Python`, `/init-project Go`.

A IA vai:
1. Pesquisar na web as versões estáveis atuais de runtime, framework MVC,
   ORM, framework de testes, linter, formatter e gerenciador de monorepo.
2. **Apresentar a proposta de stack com versões e links e aguardar sua
   aprovação** — nada é instalado antes disso.
3. Instalar e configurar lint, testes e scripts.
4. Criar um exemplo mínimo de cada camada MVC via TDD, provando que o ciclo
   red-green funciona de ponta a ponta.
5. Preencher `docs/STACK.md` e `docs/SETUP.md` e registrar a stack no ADR 0001.

### 3. Trabalhar

A partir daí, use os comandos do dia a dia:

| Comando | O que faz |
| --- | --- |
| `/commit <NomeDaBranch>` | Branch `DDMM-Nome` a partir da main, commit, PR e merge |
| `/review` | Checklist de revisão (MVC, testes, convenções) |
| `/update-docs` | Sincroniza a documentação com o código |

O `/init-project` cria também um `/test` no fim da instanciação, quando os
comandos reais da stack já são conhecidos.

O fluxo TDD de cada feature segue as regras do [`CLAUDE.md`](CLAUDE.md) — não
precisa de comando próprio: peça a feature normalmente e a IA aplica o ciclo
red → green → refactor.

## Skills do Superpowers

O `.claude/settings.json` já ativa o plugin
[Superpowers](https://github.com/obra/superpowers) (licença MIT), do
marketplace oficial de plugins do Claude Code. Ele traz skills de
planejamento, TDD, debugging sistemático e revisão, que combinam com o
fluxo test-first deste template.

Ao abrir o projeto no Claude Code e confiar na pasta, o plugin é ativado a
partir dessa configuração. Se ele não aparecer em `/plugin`, instale
manualmente:

```
/plugin install superpowers@claude-plugins-official
```

As regras do [`CLAUDE.md`](CLAUDE.md) continuam valendo acima de qualquer
skill: se uma skill sugerir algo que conflite com elas, prevalece o
`CLAUDE.md`.

## Estrutura

```
docs/         Documentação viva em PT-BR (arquitetura, testes, convenções, ADRs)
.claude/      Configuração do Claude Code: comandos, subagentes e rules
apps/api/     Backend MVC (vazio até a instanciação)
apps/web/     Frontend (vazio até a instanciação)
packages/     Código compartilhado api ↔ web (contratos, configs)
tests/e2e/    Testes ponta a ponta (unit e integration vivem junto do código)
infra/        Docker e pipeline de CI
scripts/      Scripts utilitários (setup, seed, etc.)
```

## Leia antes de começar

- [`CLAUDE.md`](CLAUDE.md) — as regras que a IA segue neste repositório
- [`.claude/rules/`](.claude/rules/) — o padrão de escrita de cada tipo de
  arquivo (model, controller, service, view, page, migration, helper…)
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — o MVC e o fluxo de dados
- [`docs/TESTING.md`](docs/TESTING.md) — a estratégia test-first
- [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md) — nomenclatura, branches, commits

## Licença

[MIT](LICENSE) © 2026 Gabriel Canarin Salazar.
