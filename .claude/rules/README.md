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

## O que vale para todos

Estas regras valem em qualquer arquivo e não se repetem em cada página:

- **Teste antes da implementação.** Sempre. Ver [test.md](test.md).
- **Dependência aponta para dentro.** `routes → controllers → services → models`.
  O domínio não conhece framework, HTTP, ORM nem SDK externo.
- **Sem comentários.** O nome explica. Comentário só para um *porquê* não
  dedutível — e, nesse caso, prefira um ADR.
- **A solução mais simples que resolve o problema de hoje.** Sem abstração
  especulativa, sem camada sem uso concreto.
- **Código em inglês, documentação em português.**
- **Nada de segredo em código.** Só `.env`, com placeholder no `.env.example`.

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
