# Stack

> ⚠️ **Preenchido na instanciação.**
> Enquanto este arquivo estiver com a tabela vazia, o projeto **não foi
> instanciado**: a única ação permitida é rodar `/init-project <linguagem>`.

## Como preencher

Ao instanciar, a IA **deve pesquisar na web** a versão estável mais recente de
cada ferramenta na documentação oficial — nunca confiar na memória de treino —
e registrar aqui: nome, versão, data da verificação e link da doc oficial.

Toda dependência adicionada depois também entra nesta tabela, no mesmo commit.

## Linguagem e runtime

<!-- Ex.: TypeScript sobre Node.js, Python sobre CPython, Go -->

_A definir na instanciação._

## Ferramentas

| Ferramenta | Versão | Verificado em | Doc oficial |
| --- | --- | --- | --- |
| _runtime da linguagem_ | | | |
| _framework web MVC_ | | | |
| _ORM / acesso a dados_ | | | |
| _banco de dados_ | | | |
| _framework de testes_ | | | |
| _cobertura de testes_ | | | |
| _linter_ | | | |
| _formatter_ | | | |
| _gerenciador de pacotes_ | | | |
| _gerenciador de monorepo_ | | | |
| _framework de frontend_ | | | |
| _build/bundler do frontend_ | | | |
| _testes e2e_ | | | |

> Formato da data: `AAAA-MM-DD`. Formato da versão: exata (`1.2.3`), não faixa.

## Convenções específicas da linguagem

Preencher na instanciação com o que a linguagem escolhida impõe sobre o padrão
geral de [`CONVENTIONS.md`](CONVENTIONS.md):

- **Sufixo de arquivo de teste**: _a definir_ (ex.: `.test.ts`, `test_*.py`, `*_test.go`)
- **Case de arquivos**: _a definir_ (ex.: `kebab-case`, `snake_case`)
- **Case de funções/variáveis**: _a definir_ (ex.: `camelCase`, `snake_case`)

## Scripts do projeto

Preencher com os comandos reais após a instalação (ver também
[`SETUP.md`](SETUP.md)):

| Ação | Comando |
| --- | --- |
| Instalar dependências | |
| Rodar API em desenvolvimento | |
| Rodar web em desenvolvimento | |
| Rodar todos os testes | |
| Rodar testes em watch | |
| Relatório de cobertura | |
| Lint | |
| Format | |
| Build | |
| Migrations | |

## Exclusões de cobertura

Arquivos que não contam para a métrica de cobertura definida em
[`TESTING.md`](TESTING.md) (código gerado, configs, migrations, os próprios
testes):

_A definir na instanciação._

## Histórico de atualizações

| Data | Mudança | ADR |
| --- | --- | --- |
| | | |
