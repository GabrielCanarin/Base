# Regras por tipo de arquivo

Uma regra por tipo de arquivo do projeto. Cada uma define **onde o arquivo
vive, como se chama, o que deve conter, o que nunca pode conter** e o checklist
antes de considerá-lo pronto.

**Leia a regra do tipo antes de criar ou alterar um arquivo daquele tipo.**
Não é sugestão: é o padrão de escrita do repositório.

## Backend — `apps/api/src/`

| Regra | Arquivo | Camada |
| --- | --- | --- |
| [model.md](model.md) | `<resource>.model.*` | domínio: entidade, invariantes, persistência |
| [view.md](view.md) | `<resource>.view.*` | serialização da resposta |
| [service.md](service.md) | `<resource>.service.*` | caso de uso que cruza models ou integra externos |
| [controller.md](controller.md) | `<resource>.controller.*` | orquestra request → domínio → view |
| [route.md](route.md) | `<resource>.routes.*` | mapeia URL → controller |
| [middleware.md](middleware.md) | `<name>.middleware.*` | preocupação transversal |
| [config.md](config.md) | `<name>.config.*` | env validada e clientes de infraestrutura |
| [migration.md](migration.md) | `<timestamp>_<action>.*` | mudança de schema do banco |

## Frontend — `apps/web/src/`

| Regra | Arquivo | Camada |
| --- | --- | --- |
| [component.md](component.md) | `<Name>.component.*` | peça de UI reutilizável |
| [page.md](page.md) | `<Name>.page.*` | composição de uma tela |
| [web-service.md](web-service.md) | `<resource>.service.*` | único ponto que fala HTTP com a API |
| [style.md](style.md) | `<name>.style.*` | tokens, temas, estilos |

## Compartilhado e apoio

| Regra | Arquivo | Onde |
| --- | --- | --- |
| [contract.md](contract.md) | `<resource>.contract.*` | `packages/shared/` |
| [helper.md](helper.md) | `<name>.helper.*` | junto de quem usa |
| [test.md](test.md) | `<arquivo>.test.*` | ao lado do código testado |
| [script.md](script.md) | `<verb>-<noun>.*` | `scripts/` |

## Cabeçalho de arquivo

Uma a três linhas no topo do arquivo dizendo **o que ele é e para que serve**.
É o comentário que sobrevive à refatoração, porque descreve propósito e não
implementação — e é a primeira coisa que alguém lê ao abrir um arquivo que não
conhece.

```
/**
 * Formats and validates Brazilian company tax IDs (CNPJ).
 * mask("11222333000181") -> "11.222.333/0001-81"
 * Input accepts digits only; invalid check digits throw InvalidCnpjError.
 */
```

| | Tipos |
| --- | --- |
| **Obrigatório** | helper, service, middleware, config, migration, script, teste e2e |
| **Recomendado** | qualquer arquivo cujo nome não conte a história toda |
| **Dispensável** | model, view, controller, route e component de nome óbvio |

Traz: propósito em uma frase, exemplo de entrada e saída quando ajudar, e o
comportamento em caso de erro. **Não** traz: lista de funções, autor, data ou
changelog — isso é o git.

Fora o cabeçalho e o comentário de *porquê* não dedutível, **não se escreve
comentário** neste repositório. Política completa em
[`../../docs/CONVENTIONS.md`](../../docs/CONVENTIONS.md).

## Checklist universal

Vale para **todo** arquivo. O checklist de cada regra acrescenta só o que é
específico daquele tipo — estes itens não se repetem lá.

- [ ] Teste escrito antes e visto falhando por asserção, não por configuração
- [ ] Dependências apontam para dentro; nenhuma camada importa quem está à sua
      esquerda em `routes → controllers → services → models`
- [ ] Cabeçalho de arquivo onde a tabela acima exige; nenhum comentário
      repetindo o código; nenhum código comentado
- [ ] Solução mais simples que resolve o problema de hoje, sem abstração
      especulativa e sem código morto
- [ ] Nomes em inglês, no padrão de nomenclatura da camada
- [ ] Nenhum segredo em código; variável nova com placeholder no `.env.example`
- [ ] Lint e suíte completa passando

## Como as regras se relacionam com o resto

- [`../../docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md) — o **porquê** das
  fronteiras. As regras aqui são o **como**, arquivo a arquivo.
- [`../../docs/CONVENTIONS.md`](../../docs/CONVENTIONS.md) — nomenclatura,
  branches e commits.
- [`../agents/architecture-guard.md`](../agents/architecture-guard.md) — audita
  o diff contra estas regras.

Extensões e sufixos são definidos na instanciação (`/init-project`) e ficam em
[`../../docs/STACK.md`](../../docs/STACK.md). Onde estas regras usam `.*`, leia
"a extensão da linguagem escolhida".

## Criar uma regra nova

Um tipo de arquivo que apareça no projeto e não esteja aqui **precisa** de
regra antes de virar padrão de fato. Copie o formato de qualquer arquivo desta
pasta — cabeçalho de identificação, responsabilidade, estrutura, pode / não
pode, checklist — e adicione a linha na tabela acima.
