# Estratégia de Testes

> Regra número um deste repositório: **nenhuma linha de código de produção é
> escrita sem um teste falhando antes**. Não é uma preferência de estilo — é a
> condição de aceite de qualquer mudança.

## O ritual red-green-refactor

Todo trabalho segue o mesmo ciclo, sem atalhos:

### 1. Red — escreva o teste e veja-o falhar
Escreva o menor teste que descreve o próximo comportamento desejado. Rode a
suíte. **Confirme que ele falha, e falha pelo motivo certo.**

Um teste que falha por `ModuleNotFound` quando você esperava
`AssertionError: expected 200, got 404` ainda não está validando nada. Um
teste que passa de primeira também é informação: ou o comportamento já
existia, ou o teste não está testando o que você acha.

### 2. Green — implemente o mínimo
Escreva a menor quantidade de código que faz o teste passar. Não antecipe
requisitos futuros, não generalize ainda. Feio é aceitável nesta etapa.

### 3. Refactor — limpe com a rede ligada
Com os testes verdes, melhore nomes, extraia funções, remova duplicação.
Rode a suíte completa depois de cada passo. Refatoração que quebra teste é
mudança de comportamento disfarçada — reverta e refaça.

### 4. Repita
Volte ao passo 1 para o próximo comportamento. Commits pequenos, cada um com
a suíte verde.

> **Se eu pedir código sem teste:** lembre-me da regra e escreva o teste
> primeiro. Não é insubordinação, é o combinado.

## A pirâmide

```
                    ▲
                   ╱ ╲          e2e — poucos, lentos, caros
                  ╱   ╲         Fluxos críticos de ponta a ponta.
                 ╱─────╲        Ex.: cadastrar → logar → criar pedido.
                ╱       ╲
               ╱         ╲      integration — alguns, médios
              ╱           ╲     Rota + controller + banco real de teste.
             ╱─────────────╲    Ex.: POST /users devolve 201 e persiste.
            ╱               ╲
           ╱                 ╲  unit — muitos, rápidos, baratos
          ╱                   ╲ Models, services e views isolados.
         ╱─────────────────────╲Ex.: pedido cancelado não pode ser pago.
```

Quanto mais alto na pirâmide, mais caro cada teste é para escrever, rodar e
manter — e mais frágil ele tende a ser. A regra prática: **empurre a cobertura
para baixo**. Se um comportamento pode ser verificado num teste unitário de
model, ele não merece um e2e.

O anti-padrão oposto (o "cone de sorvete": muitos e2e, poucos unit) produz
suítes de vinte minutos que ninguém roda antes de commitar.

## Onde vive cada tipo de teste

| Tipo | Local | O que exercita | Bordas |
| --- | --- | --- | --- |
| **unit** | junto do código, mesma pasta | models, services, views, utilitários | dublês nas bordas (rede, e-mail, relógio, storage) |
| **integration** | junto do código, na pasta da camada | rota → controller → service → model → banco | banco de teste real, externos dublados |
| **e2e** | `tests/e2e/` | web + api rodando de verdade | ambiente completo |

**Unit e integration ficam ao lado do código que testam** — não numa árvore
paralela. Ver o teste na mesma pasta do arquivo é o que mantém a disciplina
visível: uma pasta sem teste salta aos olhos.

```
apps/api/src/models/user.model.*
apps/api/src/models/user.model.test.*        ← unit, colado no model
apps/api/src/routes/user.routes.*
apps/api/src/routes/user.routes.test.*       ← integration, sobe a app
tests/e2e/signup-flow.*                      ← e2e, fluxo de usuário
```

O sufixo exato (`.test.*`, `_test.*`, `test_*.py`) segue a convenção idiomática
da linguagem escolhida na instanciação e fica registrado em
[`CONVENTIONS.md`](CONVENTIONS.md).

## O que testar em cada camada

O nível de teste que cada camada exige, e onde está a lista do que **não pode
faltar** naquela camada:

| Camada | Nível | Foco | Testes obrigatórios |
| --- | --- | --- | --- |
| model | unit | invariantes, transições, casos de borda | [model.md](../.claude/rules/model.md) |
| service | unit | caso de uso e **cada** caminho de erro | [service.md](../.claude/rules/service.md) |
| view | unit | campos expostos e **campos sensíveis omitidos** | [view.md](../.claude/rules/view.md) |
| controller + route | integration | status HTTP e efeito colateral | [controller.md](../.claude/rules/controller.md) |
| middleware | unit + integration | barra a cadeia, não vaza detalhe | [middleware.md](../.claude/rules/middleware.md) |
| contract | unit | forma aceita e rejeitada, igual nos dois lados | [contract.md](../.claude/rules/contract.md) |
| component | unit | renderiza, dispara callback, estados | [component.md](../.claude/rules/component.md) |
| page | unit, API dublada | os quatro estados da tela | [page.md](../.claude/rules/page.md) |
| web service | unit, rede dublada | URL, corpo e mapeamento de erro | [web-service.md](../.claude/rules/web-service.md) |

Duas regras que valem em qualquer camada:

- **Não re-teste no nível de cima** o que já foi coberto embaixo. Regra de
  negócio coberta no model não precisa de um caso de integration só para ela.
- **E2E só para o que dá dinheiro**: autenticação, caminho feliz principal,
  checkout. Cada e2e é custo permanente de manutenção.

Como escrever o arquivo de teste em si — estrutura, nomes, anti-padrões — está
em [`../.claude/rules/test.md`](../.claude/rules/test.md).

## Cobertura mínima

| Alvo | Mínimo | Como tratar |
| --- | --- | --- |
| `models/` | **80%** | bloqueia o merge |
| `services/` | **80%** | bloqueia o merge |
| `controllers/`, `views/` | 70% (recomendado) | alerta |
| projeto todo | 70% (recomendado) | alerta |

Cobertura é **piso, não meta**. 100% de cobertura com asserções fracas é pior
que 80% com testes que realmente falham quando o comportamento muda. Ninguém
escreve teste para subir número: escreve para descrever comportamento.

Não são contados na cobertura: código gerado, arquivos de configuração,
migrations e os próprios testes. A configuração de exclusão é definida na
instanciação e registrada em [`STACK.md`](STACK.md).

## Dublês de teste

Use o dublê mais simples que resolve:

- **Fake** — implementação real e simples (repositório em memória). Preferido.
- **Stub** — devolve resposta fixa. Bom para consultar bordas.
- **Mock** — verifica que uma chamada aconteceu. Use com parcimônia: mock
  demais testa a implementação, não o comportamento, e engessa a refatoração.
- **Nunca** dublê o objeto sob teste. Se você precisa mockar metade da classe
  para testá-la, o desenho está pedindo para ser quebrado em duas.

Bordas que **sempre** devem ser dubladas em unit e integration: rede externa,
e-mail/SMS, relógio (`now()`), geração de aleatórios/UUID, sistema de arquivos
e filas. Tempo e aleatoriedade são a causa mais comum de teste intermitente —
injete-os em vez de chamá-los direto.

## Qualidades de um bom teste

- **Determinístico.** Mesmo resultado em qualquer máquina, em qualquer ordem,
  a qualquer hora. Teste intermitente é bug: conserte ou delete, nunca
  "rode de novo até passar".
- **Isolado.** Não depende de outro teste ter rodado antes. O banco de teste é
  limpo entre execuções.
- **Focado.** Um comportamento por teste. Quando falha, o nome já diz o que
  quebrou.
- **Legível.** Estrutura arrange-act-assert explícita. O teste é a
  documentação executável do comportamento.
- **Rápido.** A suíte de unit deve rodar em segundos, ou deixa de ser rodada.

Como nomear e estruturar o arquivo de teste:
[`../.claude/rules/test.md`](../.claude/rules/test.md).

## Correção de bug: o teste vem primeiro também

1. Reproduza o bug com um teste que **falha**.
2. Corrija o código até ele passar.
3. Mantenha o teste na suíte — é ele que impede a regressão.

Bug corrigido sem teste é bug que volta.

## O que roda antes de considerar pronto

```
1. lint + format          sem erros
2. suíte completa         tudo verde
3. cobertura              models/ e services/ ≥ 80%
```

O pipeline de CI (ver [`../infra/ci/README.md`](../infra/ci/README.md)) executa
`lint → test → build`, nessa ordem, e falha na primeira etapa que quebrar.

O Definition of Done completo está no [`../CLAUDE.md`](../CLAUDE.md).
