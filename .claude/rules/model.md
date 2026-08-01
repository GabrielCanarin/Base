# Regra — Model

| | |
| --- | --- |
| **Onde** | `apps/api/src/models/` |
| **Nome** | `<resource>.model.*` — recurso no **singular** (`user.model`, não `users.model`) |
| **Teste** | `<resource>.model.test.*`, ao lado. Unit. **Obrigatório** |
| **Cobertura** | mínimo 80% |

## Responsabilidade

Representar uma entidade do domínio: seus dados, suas **invariantes** e seu
acesso à persistência. É a camada mais interna — tudo depende dela, ela não
depende de nada.

Se a regra é da entidade ("pedido cancelado não pode ser pago"), ela vive aqui
e em nenhum outro lugar. Se a regra cruza duas entidades, é
[service](service.md).

## Estrutura

```
UserModel
  campos e tipos da entidade
  validações das invariantes
  transições de estado permitidas
  consultas e persistência (findById, save, delete)
```

Ordem no arquivo: definição da entidade → validações → transições → acesso a
dados. Um model por arquivo.

## Pode

- Definir campos, tipos e valores padrão da entidade
- Validar invariantes e recusar estado inválido com erro de domínio
- Expor transições de estado (`cancel()`, `activate()`) que protegem as regras
- Ler e escrever no banco através do ORM/camada de dados
- Depender de outro model quando a relação é do domínio (um `Order` conhece
  `OrderItem`)

## Não pode

- ❌ Importar controller, rota, view ou middleware
- ❌ Conhecer HTTP: nada de `request`, `response`, status code, header, sessão
- ❌ Receber o objeto de request — receba os dados já extraídos, como argumentos
- ❌ Ler variável de ambiente direto (isso é [config](config.md))
- ❌ Chamar serviço externo, e-mail, fila ou API de terceiro (isso é
  [service](service.md))
- ❌ Formatar dado para exibição — data formatada, moeda com símbolo, campo
  renomeado para o cliente são responsabilidade da [view](view.md)
- ❌ Conter regra que envolve outra entidade além das suas relações diretas
- ❌ Chamar `now()` ou gerador de aleatório direto — receba por parâmetro, ou o
  teste vira intermitente

## Erros

Lance erro de **domínio**, não erro de HTTP. `OrderAlreadyCancelledError`, nunca
`BadRequestError` nem status 409. Traduzir domínio → HTTP é trabalho do
[controller](controller.md).

## Testes obrigatórios

- criação válida
- cada campo obrigatório ausente ou inválido
- cada invariante de negócio, no caminho que ela **impede**
- cada transição de estado inválida
- consulta e persistência contra o banco de teste
- casos de borda: valor nulo, zero, limite, coleção vazia

## Checklist

- [ ] Teste escrito antes e visto falhando por asserção
- [ ] Nenhum import de camada externa (controller, rota, view, framework HTTP)
- [ ] Nenhuma referência a `request`, `response` ou status HTTP
- [ ] Regras da entidade estão aqui, não vazaram para controller ou service
- [ ] Erros são de domínio, não de HTTP
- [ ] Tempo e aleatoriedade injetados, não chamados direto
- [ ] Sem comentários; nomes de campos e métodos explicam sozinhos
- [ ] Cobertura ≥ 80%
