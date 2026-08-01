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

- Uma dependência externa (ORM, SDK, cliente HTTP) não é chamada direto de
  dentro do domínio. O domínio declara a interface; a borda implementa.

O subagente `architecture-guard` existe para revisar diffs contra estas regras.

## Simplicidade como restrição de projeto

As camadas acima são o teto de complexidade estrutural deste repositório, não
um ponto de partida para mais indireção. Não crie camada, wrapper, factory ou
interface que não tenha hoje um segundo uso concreto ou um teste que a exija.
Um recurso simples pode ir de controller direto ao model — o service só existe
quando há lógica cruzando models ou uma integração externa. Código óbvio e
sem comentários (ver [`CONVENTIONS.md`](CONVENTIONS.md)) vale mais que
abstração antecipada.

## Responsabilidade de cada camada

O resumo abaixo é o **porquê** de cada camada. O **como escrever** o arquivo —
estrutura, o que nunca pode conter, testes obrigatórios e checklist — está em
[`../.claude/rules/`](../.claude/rules/), uma regra por tipo de arquivo.

### `models/`
Representa uma entidade do domínio: seus dados, suas invariantes e seu acesso
a persistência. É o único lugar onde uma regra própria da entidade pode viver
(ex.: "um pedido cancelado não pode ser pago"). Testado com testes unitários,
sem subir servidor HTTP.

### `views/`
Transforma dados de domínio na representação enviada ao cliente: escolhe quais
campos aparecem, formata datas, oculta campos sensíveis, monta envelopes de
paginação. Uma view é uma função pura de dados → resposta. Nunca decide *se*
algo pode ser feito, apenas *como* é mostrado.

### `controllers/`
A cola entre HTTP e domínio. Uma ação de controller faz, em ordem:
1. extrai e valida a entrada (usando os schemas de `packages/shared`);
2. chama um model ou service;
3. traduz o resultado (ou o erro) em status HTTP;
4. devolve através de uma view.

Se uma ação passa de ~30 linhas, a lógica excedente pertence a um service.

### `services/`
Casos de uso que atravessam mais de um model ou tocam sistemas externos
(e-mail, pagamento, storage, fila). Um service não sabe que existe HTTP —
o que permite reusá-lo em um job, num CLI ou num consumidor de fila.

### `routes/`
Tabela de mapeamento: método + caminho → ação de controller, mais os
middlewares aplicados. Nada além disso.

### `middlewares/`
Preocupações transversais: autenticação, autorização genérica, logging,
correlação de request, tratamento de erro, CORS, rate limit. Middleware que
começa a conhecer regra de uma entidade específica está no lugar errado.

### `config/`
Leitura e validação de variáveis de ambiente, e construção dos clientes de
infraestrutura (conexão de banco, cliente HTTP). O resto do código consome
config já validada — nunca lê variáveis de ambiente diretamente espalhado.

## Frontend (`apps/web`)

```
components/  Peças de UI reutilizáveis, sem conhecer rotas da API
pages/       Composição de componentes por tela/rota
services/    Único ponto que fala HTTP com a API
styles/      Tokens, temas e estilos globais
```

Regra espelhada: **apenas `services/` faz chamadas de rede**. Componentes e
páginas recebem dados por props ou por estado — nunca constroem URLs da API.
Os tipos de request e response vêm de `packages/shared`, o que faz uma quebra
de contrato aparecer como erro de verificação, e não como bug em produção.

## Contratos compartilhados (`packages/shared`)

É a fonte única de verdade do formato de dados que cruza a fronteira HTTP:
tipos/interfaces, schemas de validação e enums de domínio. Consequência
importante: `packages/shared` **não pode importar nada** de `apps/api` nem de
`apps/web`, e não contém acesso a banco nem chamadas de rede.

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
