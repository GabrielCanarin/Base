# Regra — Service

| | |
| --- | --- |
| **Onde** | `apps/api/src/services/` |
| **Nome** | `<resource>.service.*` ou `<use-case>.service.*` |
| **Teste** | `<name>.service.test.*`, ao lado. Unit, com bordas dubladas. **Obrigatório** |
| **Cobertura** | mínimo 80% |

## Responsabilidade

Caso de uso que **cruza mais de um model** ou toca um **sistema externo**
(pagamento, e-mail, storage, fila, API de terceiro).

Um service não sabe que existe HTTP. É isso que permite reusá-lo em um job, um
comando de CLI ou um consumidor de fila sem mudar nada.

## Quando NÃO criar um service

Esta é a metade mais importante da regra. Service que apenas repassa a chamada
para o model é indireção sem valor:

```
❌ UserService.findById(id) => UserModel.findById(id)
```

Nesse caso, o [controller](controller.md) chama o model direto. Crie o service
quando houver, de fato: orquestração de dois ou mais models, transação
envolvendo várias escritas, integração externa, ou uma sequência de passos com
regra própria.

## Estrutura

Um caso de uso por método público, nomeado pelo que ele faz no domínio:

```
CheckoutService
  execute(orderId, paymentData)
    carrega o pedido
    valida com as regras do model
    cobra no gateway (borda injetada)
    persiste pagamento e atualiza o pedido
    devolve o resultado de domínio
```

Dependências externas (gateway, mailer, relógio, storage) chegam **injetadas**,
nunca instanciadas dentro do método. O service declara a interface que precisa;
a implementação concreta vive na borda.

## Cabeçalho — obrigatório

O nome de um service raramente descreve o caso de uso inteiro. Diga em uma
frase o que ele orquestra, quais sistemas externos toca e o que acontece quando
um passo do meio falha.

```
/**
 * Charges an order through the payment gateway and settles it.
 * Loads the order, validates it can be paid, charges, then persists the
 * payment and marks the order as paid. A gateway failure leaves the order
 * untouched and raises PaymentDeclinedError.
 */
```

## Pode

- Orquestrar múltiplos models
- Coordenar transação e garantir consistência entre escritas
- Falar com sistema externo através de uma abstração injetada
- Aplicar regra que não pertence a nenhuma entidade isolada
- Chamar outro service, desde que não haja ciclo

## Não pode

- ❌ Importar controller, rota ou middleware
- ❌ Conhecer HTTP: `request`, `response`, status code, header
- ❌ Devolver resposta pronta de HTTP — devolva resultado de domínio
- ❌ Instanciar cliente externo dentro do método (impede dublê no teste)
- ❌ Ler variável de ambiente direto — receba de [config](config.md)
- ❌ Formatar dado para exibição (isso é [view](view.md))
- ❌ Reimplementar regra que já vive no model
- ❌ Chamar `now()` ou aleatório direto — injete

## Erros

Erros de domínio, com nome do domínio: `InsufficientBalanceError`,
`PaymentGatewayUnavailableError`. Nunca status HTTP. A tradução para HTTP é do
[controller](controller.md).

Falha de integração externa é tratada explicitamente — timeout, indisponível,
recusado — não engolida em silêncio.

## Testes obrigatórios

- o caso de uso completo, caminho feliz
- **cada caminho de erro**, inclusive falha da integração externa
- que o efeito colateral esperado aconteceu (persistiu, disparou)
- que o efeito **não** acontece quando a validação falha
- rollback/consistência quando um passo do meio falha

Bordas sempre dubladas: rede, e-mail, relógio, aleatórios, storage, filas.
Nunca chame serviço de terceiro de verdade num teste. Prefira fake a mock.

## Checklist

Além do [checklist universal](README.md#checklist-universal):

- [ ] O service se justifica — não é repasse de model
- [ ] Cabeçalho descrevendo o caso de uso e o comportamento em falha
- [ ] Nenhuma referência a HTTP
- [ ] Dependências externas injetadas, não instanciadas dentro
- [ ] Erros de domínio, não de HTTP; falhas externas tratadas
- [ ] Tempo e aleatoriedade injetados
- [ ] Regra que é da entidade ficou no model
- [ ] Cobertura ≥ 80%
