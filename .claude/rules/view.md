# Regra — View

| | |
| --- | --- |
| **Onde** | `apps/api/src/views/` |
| **Nome** | `<resource>.view.*` — recurso no **singular** |
| **Teste** | `<resource>.view.test.*`, ao lado. Unit. **Obrigatório** |

## Responsabilidade

Transformar dados de domínio na representação enviada ao cliente. Decide
**como** algo aparece — nunca **se** algo pode ser feito.

É a última barreira antes da resposta sair. É aqui que se impede o vazamento
clássico: hash de senha, token e campo interno indo parar no JSON do cliente.

## Estrutura

Uma função pura: recebe entidade (ou lista), devolve a estrutura da resposta.

```
UserView
  serialize(user)       -> { id, name, email, createdAt }
  serializeList(users, pagination) -> { data: [...], meta: {...} }
```

Mesma entidade com públicos diferentes → funções distintas e explícitas
(`serialize`, `serializeForAdmin`), nunca um parâmetro booleano decidindo o que
mostrar.

## Pode

- Escolher quais campos entram na resposta
- Renomear campo do domínio para o nome do contrato
- Formatar data, número e moeda para o formato do contrato
- Montar envelope de lista e paginação (`{ data, meta }`)
- Compor com outra view (`OrderView` usando `UserView` para o cliente)

## Não pode

- ❌ Consultar banco ou chamar model, service ou repositório — receba os dados
  já resolvidos, como argumento
- ❌ Decidir regra de negócio, permissão ou autorização
- ❌ Conhecer `request`/`response` — devolva a estrutura, quem responde é o
  [controller](controller.md)
- ❌ Lançar erro de negócio
- ❌ Ter efeito colateral: nada de log de auditoria, envio de evento, escrita
- ❌ Deixar passar campo sensível por **inclusão implícita** — liste os campos
  que saem, nunca "todos menos alguns". Campo novo no model não pode aparecer
  sozinho na API

## Lista de campos: explícita, sempre

Serializar espalhando a entidade inteira e removendo o que é sensível é o
padrão que causa vazamento: basta alguém adicionar `passwordResetToken` ao
model para ele aparecer na resposta no dia seguinte. Escreva a lista do que
**entra**.

## Testes obrigatórios

- os campos esperados aparecem, com os nomes do contrato
- **cada campo sensível NÃO aparece** (senha, hash, token, campo interno)
- formatação de data e de valor monetário
- envelope de lista e de paginação, incluindo lista vazia
- valor nulo ou opcional ausente não quebra a serialização

## Checklist

- [ ] Teste escrito antes e visto falhando por asserção
- [ ] Teste explícito garantindo que campo sensível não é serializado
- [ ] Lista de campos explícita, sem espalhar a entidade inteira
- [ ] Nenhuma consulta a banco, model ou service
- [ ] Nenhuma decisão de negócio ou de permissão
- [ ] Função pura, sem efeito colateral
- [ ] Nomes de campos batem com o contrato em `packages/shared`
- [ ] Sem comentários
