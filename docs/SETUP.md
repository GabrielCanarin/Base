# Setup

> ⚠️ **Preenchido na instanciação** (`/init-project <linguagem>`).
> Este arquivo é o guia prático para alguém clonar o repositório e ter o
> projeto rodando. Os comandos abaixo são placeholders até a stack ser
> escolhida — ver [`STACK.md`](STACK.md).

## Pré-requisitos

Ferramentas que precisam existir na máquina antes de começar, com versão
mínima. Preencher na instanciação com as versões reais verificadas.

| Ferramenta | Versão mínima | Como instalar |
| --- | --- | --- |
| _runtime da linguagem_ | | |
| _gerenciador de pacotes_ | | |
| _banco de dados_ | | |
| Git | 2.x | https://git-scm.com |

## 1. Clonar e configurar ambiente

```bash
git clone <url-do-repo>
cd <pasta-do-repo>
cp .env.example .env
```

Abra o `.env` e preencha os valores locais. Nunca commite este arquivo —
ele está no `.gitignore`.

## 2. Instalar dependências

```bash
# a definir na instanciação
```

## 3. Preparar o banco de dados

```bash
# criar bancos de desenvolvimento e de teste
# rodar migrations
# (opcional) rodar seed
```

> O banco de teste precisa ser **separado** do de desenvolvimento: a suíte
> limpa dados entre execuções.

## 4. Verificar que tudo funciona

Antes de escrever qualquer código, confirme que o pipeline está saudável:

```bash
# lint
# testes
```

A suíte deve passar inteira e a cobertura deve atender ao mínimo definido em
[`TESTING.md`](TESTING.md).

## 5. Rodar em desenvolvimento

```bash
# API   → http://localhost:3000
# Web   → http://localhost:5173
```

## Comandos do dia a dia

| Ação | Comando |
| --- | --- |
| Instalar dependências | |
| Rodar API | |
| Rodar web | |
| Rodar todos os testes | |
| Testes em watch | |
| Cobertura | |
| Lint | |
| Format | |
| Build | |
| Criar migration | |
| Aplicar migrations | |

## Docker (opcional)

Se houver ambiente containerizado, os arquivos ficam em
[`../infra/docker/`](../infra/docker/).

```bash
# subir dependências (banco, cache, etc.)
# subir a stack completa
```

## Fluxo de trabalho

Depois do setup, o ciclo normal é:

1. Criar branch: `feat/<descrição>` (ver [`CONVENTIONS.md`](CONVENTIONS.md))
2. Escrever o teste que falha
3. Implementar o mínimo para passar
4. Refatorar com a suíte verde
5. Rodar lint + suíte completa
6. Commit em Conventional Commits
7. Abrir PR com o checklist preenchido

## Problemas comuns

Preencher na instanciação com os erros que realmente aparecem neste projeto
(porta ocupada, banco não acessível, versão errada do runtime, migration
pendente) e a solução de cada um.

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| | | |
