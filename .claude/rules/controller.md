# Regra — Controller

| | |
| --- | --- |
| **Onde** | `apps/api/src/controllers/` |
| **Nome** | `<resource>.controller.*` — recurso no **singular** |
| **Teste** | integration em `<resource>.routes.test.*`, subindo a aplicação. **Obrigatório** |
| **Tamanho** | máximo **~30 linhas por ação** |

## Responsabilidade

A cola entre HTTP e domínio. Nada mais.

Uma ação faz exatamente quatro coisas, nesta ordem:

```
1. extrai e valida a entrada        (schema de packages/shared)
2. chama o model ou o service
3. traduz o resultado ou o erro em status HTTP
4. devolve através de uma view
```

Se a ação passou de ~30 linhas, a lógica excedente é de [service](service.md).
Não resolva estourando o limite: o limite é o alarme funcionando.

## Estrutura

Uma ação por operação, nomeada pela operação: `index`, `show`, `create`,
`update`, `destroy` — ou nomes do domínio (`cancel`, `approve`).

```
UserController
  create(request, response)
    input = validate(request.body, CreateUserContract)
    user  = UserService.create(input)
    return response.status(201).json(UserView.serialize(user))
```

## Pode

- Extrair `body`, `params`, `query` e headers
- Validar a entrada com o contrato de `packages/shared`
- Chamar **um** model ou **um** service (se precisa chamar três, o caso de uso
  é um service)
- Escolher o status HTTP
- Mapear erro de domínio → status
- Serializar pela view
- Ler o usuário autenticado que o [middleware](middleware.md) anexou

## Não pode

- ❌ Conter regra de negócio, cálculo ou decisão de domínio
- ❌ Escrever SQL ou query direto no banco
- ❌ Devolver a entidade crua sem passar pela [view](view.md) — é assim que
  hash de senha vaza
- ❌ Ser importado por model, service ou view
- ❌ Ler variável de ambiente direto
- ❌ Montar HTML, e-mail ou texto de mensagem para o usuário final
- ❌ Ter mais de um nível de `if` aninhado — use retorno antecipado

## Tradução de erro → status

O controller é o **único** lugar que conhece status HTTP. Mapeamento esperado:

| Situação | Status |
| --- | --- |
| criado | `201` |
| ok | `200` |
| sem conteúdo | `204` |
| entrada malformada | `400` |
| entrada válida em forma, inválida em regra | `422` |
| sem autenticação | `401` |
| autenticado sem permissão | `403` |
| não encontrado | `404` |
| conflito de estado (duplicado, já cancelado) | `409` |

Mensagem de erro **nunca** vaza detalhe interno: stack trace, query, caminho de
arquivo ou nome de tabela.

## Testes obrigatórios (integration, via rota)

- caminho feliz: status e corpo no formato do contrato
- cada campo obrigatório ausente → `422`/`400` com a mensagem esperada
- sem token → `401`; sem permissão → `403`; inexistente → `404`
- conflito de estado → `409`
- o efeito colateral realmente aconteceu no banco

Não re-teste aqui a regra de negócio já coberta no model.

## Checklist

- [ ] Teste de integração escrito antes e visto falhando
- [ ] Ação com ~30 linhas ou menos
- [ ] Zero regra de negócio, zero SQL
- [ ] Entrada validada com o contrato de `packages/shared`
- [ ] Resposta passa pela view — nunca entidade crua
- [ ] Todos os status de erro cobertos por teste
- [ ] Mensagem de erro sem detalhe interno
- [ ] Sem comentários
