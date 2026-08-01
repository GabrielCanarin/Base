# Regra — Route

| | |
| --- | --- |
| **Onde** | `apps/api/src/routes/` |
| **Nome** | `<resource>.routes.*` — arquivo no plural do sufixo, recurso no singular |
| **Teste** | `<resource>.routes.test.*`, ao lado. Integration. **Obrigatório** |

## Responsabilidade

Tabela de mapeamento: método + caminho → ação de controller, com os middlewares
aplicados. **Zero lógica.**

É o arquivo mais burro do repositório, e é assim de propósito: dá para ler o
arquivo inteiro e saber toda a superfície da API.

## Estrutura

```
userRoutes
  GET    /users        -> UserController.index
  POST   /users        -> [authenticate] UserController.create
  GET    /users/:id    -> UserController.show
  PATCH  /users/:id    -> [authenticate, authorize('admin')] UserController.update
  DELETE /users/:id    -> [authenticate, authorize('admin')] UserController.destroy
```

Um arquivo por recurso, registrado num ponto central de montagem.

## Convenções de URL

- Recurso no **plural** na URL (`/users`), singular no nome do arquivo
- `kebab-case` em caminho de múltiplas palavras (`/order-items`)
- Aninhamento no máximo um nível (`/users/:id/orders`); mais que isso, exponha
  o recurso na raiz com filtro
- Sem verbo na URL: a ação é o método HTTP. Exceção só para operação que não é
  CRUD (`POST /orders/:id/cancel`)
- Versão, se houver, no prefixo (`/v1/users`) — decisão registrada em ADR

## Pode

- Declarar método, caminho e a ação de controller correspondente
- Aplicar middlewares à rota ou ao grupo
- Definir prefixo do recurso

## Não pode

- ❌ Conter `if`, `try`, cálculo ou qualquer decisão
- ❌ Validar entrada (isso é do [controller](controller.md), com o contrato)
- ❌ Chamar model, service ou banco
- ❌ Serializar resposta
- ❌ Definir middleware inline — middleware vive em
  [`middlewares/`](middleware.md) e aqui só é referenciado
- ❌ Ter duas rotas com o mesmo método e caminho

Se você sentiu vontade de escrever lógica aqui, ela pertence ao controller —
ou, mais provavelmente, a um [service](service.md).

## Testes obrigatórios

O teste de integração da rota é o que cobre o [controller](controller.md) —
está descrito lá. Além disso, garanta:

- rota inexistente → `404`
- método não permitido no caminho → `405`, quando o framework suportar
- rota protegida sem autenticação → `401`, **antes** de qualquer efeito

## Checklist

- [ ] Teste de integração escrito antes e visto falhando
- [ ] Arquivo só mapeia URL → controller
- [ ] Nenhum `if`, cálculo ou chamada a model/service
- [ ] Middlewares referenciados, não definidos aqui
- [ ] Rotas protegidas realmente têm o middleware de autenticação
- [ ] URL no plural, `kebab-case`, sem verbo, aninhamento ≤ 1 nível
- [ ] Rota registrada no ponto central de montagem
- [ ] Sem comentários
