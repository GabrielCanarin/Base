# Arquitetura

> Este documento descreve a arquitetura **alvo**, independente de linguagem.
> A instanciação (`/init-project`) escolhe as ferramentas; a estrutura de
> camadas e a direção das dependências descritas aqui **não mudam**.

## O princípio que rege tudo: dependência aponta para dentro

Este repositório aplica **Clean Architecture** usando MVC como formato
concreto das camadas. A regra central é uma só:

```
        detalhes  (framework web, HTTP, banco, ORM, UI, filas)
                          │  dependem de
                          ▼
        casos de uso  (services)
                          │  dependem de
                          ▼
        domínio  (models: entidades + regras de negócio)
```

O núcleo não sabe que existe framework, banco ou HTTP. Quem é detalhe de
infraestrutura depende do núcleo — nunca o contrário. Quando o núcleo precisa
falar com o mundo externo (repositório, gateway de pagamento, e-mail), ele
declara a **interface** que precisa e recebe a implementação concreta por
injeção. A implementação vive na borda.

O que isso compra, na prática:

- o domínio é testável sem servidor, sem banco e sem mock de framework;
- trocar de framework web ou de ORM mexe nas bordas, não nas regras de negócio;
- a regra de negócio fica em um lugar só, legível sem contexto de infraestrutura.

E o que isso proíbe: model que importa objeto de request, sessão ou cliente
HTTP; regra de negócio dentro de controller, rota ou view; service que devolve
resposta HTTP.

## Visão geral

Monorepo com dois aplicativos e pacotes compartilhados:

```
apps/api        Backend MVC — dono das regras de negócio e do banco
apps/web        Frontend — só fala com o mundo através da API
packages/shared Contratos (tipos, schemas, validações) usados pelos dois lados
packages/config Configurações compartilhadas de lint, format e teste
```

A fronteira entre `web` e `api` é a **API HTTP**. O frontend nunca acessa o
banco, nunca importa código de `apps/api` e nunca replica regra de negócio —
ele consome os contratos de `packages/shared`.

## Fluxo de uma requisição

```
  Cliente (apps/web)
        │
        │  HTTP  (contrato em packages/shared)
        ▼
  ┌──────────────────────────────────────────────────────────────┐
  │  apps/api                                                     │
  │                                                               │
  │   routes/         URL + método  →  ação de controller         │
  │      │            Zero lógica.                                │
  │      ▼                                                        │
  │   middlewares/    Auth, logging, parsing, rate limit.         │
  │      │            Transversal, não específico do domínio.     │
  │      ▼                                                        │
  │   controllers/    Valida entrada, orquestra, escolhe status.  │
  │      │            Sem regra de negócio. Máx. ~30 linhas.      │
  │      ├────────────────────────┐                               │
  │      ▼                        ▼                               │
  │   services/               models/                             │
  │   Lógica que cruza         Entidade + suas regras +           │
  │   múltiplos models ou      acesso a dados.                    │
  │   integra sistemas         Não conhece HTTP.                  │
  │   externos.                        │                          │
  │      │                             ▼                          │
  │      │                     ┌──────────────┐                   │
  │      │                     │ Banco de     │                   │
  │      │                     │ dados        │                   │
  │      │                     └──────────────┘                   │
  │      └────────────────────────┐                               │
  │                               ▼                               │
  │   views/          Serializa o resultado no formato da         │
  │      │            resposta. Sem regra de negócio.             │
  │      ▼                                                        │
  └──────────────────────────────────────────────────────────────┘
        │
        ▼
  Resposta HTTP (contrato em packages/shared)
```

## Regra de direção das dependências

```
routes  →  controllers  →  services  →  models  →  (banco)
                    └──────────────────→ views
```

Imports só podem apontar para a **direita**. Consequências práticas:

- Um `model` **nunca** importa um controller, uma rota, uma view ou um objeto
  de request. Se um model precisa saber quem é o usuário logado, isso é sinal
  de que a informação deveria ter sido passada como argumento.
- Um `service` **nunca** importa um controller nem lida com `request`/`response`.
- Uma `view` recebe dados já resolvidos e devolve a representação. Ela não
  consulta o banco nem chama services.
- Uma `route` **nunca** contém `if` de negócio. Se você sentiu vontade de
  escrever lógica na rota, ela pertence ao controller — ou mais provavelmente
  a um service.
- Ciclos entre camadas são proibidos. Dois models que precisam um do outro
  indicam que a coordenação pertence a um service.
- Uma integração externa (gateway, mailer, storage, fila) não é chamada direto
  de dentro do domínio. O domínio declara a interface de que precisa; a borda
  implementa e injeta.

O subagente `architecture-guard` existe para revisar diffs contra estas regras.

## Simplicidade como restrição de projeto

As camadas acima são o teto de complexidade estrutural deste repositório, não
um ponto de partida para mais indireção. Não crie camada, wrapper, factory ou
interface que não tenha hoje um segundo uso concreto ou um teste que a exija.
Um recurso simples pode ir de controller direto ao model — o service só existe
quando há lógica cruzando models ou uma integração externa. Código óbvio vale
mais que abstração antecipada.

## Responsabilidade de cada camada

Uma frase por camada. O **como escrever** o arquivo — estrutura, o que nunca
pode conter, testes obrigatórios e checklist — está na regra correspondente.

| Camada | Responsabilidade | Regra |
| --- | --- | --- |
| `models/` | entidade, invariantes e persistência; não conhece HTTP | [model.md](../.claude/rules/model.md) |
| `views/` | serializa o resultado; decide **como** aparece, nunca **se** pode | [view.md](../.claude/rules/view.md) |
| `controllers/` | valida entrada, orquestra, traduz para HTTP; ~30 linhas | [controller.md](../.claude/rules/controller.md) |
| `services/` | caso de uso que cruza models ou integra externo; não conhece HTTP | [service.md](../.claude/rules/service.md) |
| `routes/` | mapeia URL → controller; zero lógica | [route.md](../.claude/rules/route.md) |
| `middlewares/` | preocupação transversal: auth, log, erro, CORS | [middleware.md](../.claude/rules/middleware.md) |
| `config/` | env validada e clientes de infraestrutura | [config.md](../.claude/rules/config.md) |

## Frontend (`apps/web`)

| Pasta | Responsabilidade | Regra |
| --- | --- | --- |
| `components/` | peça de UI reutilizável, sem conhecer a API | [component.md](../.claude/rules/component.md) |
| `pages/` | compõe a tela, orquestra a busca de dados, trata os 4 estados | [page.md](../.claude/rules/page.md) |
| `services/` | **único** ponto que fala HTTP com a API | [web-service.md](../.claude/rules/web-service.md) |
| `styles/` | tokens, temas e estilos globais | [style.md](../.claude/rules/style.md) |

Regra espelhada do backend: **só `services/` faz rede**. Componentes e páginas
recebem dados por props ou estado e nunca constroem URL da API. Os tipos de
request e response vêm de `packages/shared`, o que faz uma quebra de contrato
aparecer como erro de verificação em vez de bug em produção.

A page é a "controller" do frontend: é ela que chama o serviço e decide o que
mostrar. Componente não busca dado.

## Contratos compartilhados (`packages/shared`)

Fonte única de verdade do formato que cruza a fronteira HTTP: tipos, schemas de
validação e enums de domínio. Não importa nada de `apps/*`, não acessa banco e
não faz rede. Ver [contract.md](../.claude/rules/contract.md).

## Fronteiras que geram dúvida

As perguntas que aparecem toda vez que alguém escreve código novo aqui.
Respondidas de uma vez, para não virarem decisão improvisada por arquivo.

### O model acessa o banco — isso não fere a Clean Architecture?

Não, e a distinção é deliberada:

- **Banco** é responsabilidade do próprio model. Ele é o dono da entidade e da
  persistência dela. Não há camada de repositório neste template, porque ela só
  se paga quando existe mais de uma fonte de dados para a mesma entidade.
- **Integração externa** (gateway de pagamento, e-mail, storage, fila) nunca é
  chamada de dentro do domínio. O domínio declara a interface e recebe a
  implementação injetada.

O critério é a probabilidade de troca: o banco do projeto muda uma vez na vida;
um gateway de pagamento muda de fornecedor, precisa ser dublado em teste e
falha em produção. Se um dia a entidade precisar de duas fontes de dados,
introduza o repositório e **registre em ADR** — é mudança de arquitetura, não
preferência de estilo.

### Existem dois `services/` e dois `config/`. Qual é qual?

| Caminho | O que é |
| --- | --- |
| `apps/api/src/services/` | caso de uso do backend, não conhece HTTP |
| `apps/web/src/services/` | cliente HTTP da API, o único do frontend |
| `apps/api/src/config/` | env validada e clientes de infraestrutura, em runtime |
| `packages/config/` | configuração de **ferramenta**: lint, format, teste |

Os nomes se repetem porque cada um é idiomático no seu contexto. Ao criar o
arquivo, confirme a regra pelo caminho, não pelo nome.

### Quem transforma erro em resposta?

Uma cadeia, com um dono em cada etapa:

```
model/service lança erro de domínio   (OrderAlreadyCancelledError)
        ▼
controller mapeia os erros que conhece   (409, 404, 422…)
        ▼
middleware de erro captura o que sobrou  (500, log completo, resposta limpa)
```

Model e service **nunca** conhecem status HTTP. O controller mapeia o que
espera. O middleware de erro é a rede de segurança: loga o erro inteiro no
servidor e responde sem stack trace, query ou nome de tabela.

### Controller pode chamar o model direto, sem service?

Pode, e deve, quando não há caso de uso a orquestrar. Service que só repassa
`findById` para o model é indireção sem ganho. Crie o service quando houver
orquestração de dois ou mais models, transação, ou integração externa.

### Validação aparece em três lugares. É duplicação?

Não — são perguntas diferentes:

| Onde | Pergunta | Exemplo |
| --- | --- | --- |
| `packages/shared` | a **forma** está certa? | e-mail tem formato de e-mail |
| `models/` e `services/` | o **estado** permite? | e-mail já cadastrado |
| `components/` | dá pra avisar o usuário antes de enviar? | campo obrigatório vazio |

O frontend valida forma para dar feedback rápido, usando **o mesmo schema** de
`packages/shared`. A validação que vale é sempre a do backend.

### E estado global no frontend, cache, fila, job?

O template não decide: nenhum deles é necessário em todo projeto, e escolher
antes da necessidade é a abstração especulativa que a regra 5 proíbe. Quando o
projeto precisar, a escolha vira **ADR** e o tipo de arquivo novo ganha uma
regra em `.claude/rules/` antes de virar padrão.

## Testes e arquitetura

A arquitetura foi desenhada para ser testável sem infraestrutura pesada:

| Camada | Tipo de teste dominante | Precisa de servidor? |
| --- | --- | --- |
| models | unit | não |
| services | unit (com dublês nas bordas) | não |
| views | unit | não |
| controllers + routes | integration | sim |
| fluxo completo web ↔ api | e2e | sim |

Detalhes em [`TESTING.md`](TESTING.md).

## Decisões

Mudanças relevantes nesta arquitetura são registradas como ADRs em
[`decisions/`](decisions/). A escolha da stack de cada projeto instanciado é
o ADR 0001.
