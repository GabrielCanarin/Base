# Regra — Contract

| | |
| --- | --- |
| **Onde** | `packages/shared/` |
| **Nome** | `<resource>.contract.*` — recurso no **singular** |
| **Teste** | `<resource>.contract.test.*`, ao lado. Unit. **Obrigatório** |

## Responsabilidade

Definir o que cruza a fronteira HTTP entre `apps/api` e `apps/web`: tipos de
request e response, schemas de validação e enums de domínio.

Fonte única de verdade. Quando o contrato muda, os dois lados quebram na
verificação — que é exatamente o objetivo: falhar no build, não em produção.

## Estrutura

```
user.contract
  CreateUserRequest    campos, tipos, obrigatoriedade, regras de formato
  UpdateUserRequest
  UserResponse         o que a API devolve
  UserListResponse     envelope { data, meta }
  UserRole             enum compartilhado
```

Schema e tipo derivam **da mesma definição**, para não existirem duas verdades
que divergem em silêncio.

## Pode

- Definir tipo/interface de request e response
- Definir schema de validação de formato: obrigatório, tamanho, padrão, faixa
- Definir enum de domínio usado pelos dois lados
- Definir o formato do envelope de erro e o de paginação
- Compor contratos (um `OrderResponse` contendo `UserResponse`)

## Não pode

- ❌ Importar de `apps/api` ou `apps/web` — a dependência é só de fora para
  dentro
- ❌ Acessar banco, arquivo ou rede
- ❌ Conter regra de negócio: "e-mail é obrigatório e válido" é contrato;
  "e-mail não pode já existir" é regra do [model](model.md), porque depende de
  estado
- ❌ Depender de framework web, de ORM ou de biblioteca de UI
- ❌ Ter efeito colateral em import
- ❌ Conter tipo usado por um lado só — isso mora no lado que usa

## Contrato × regra de negócio

A linha é o **estado**:

| Verificação | Onde |
| --- | --- |
| campo obrigatório, formato de e-mail, tamanho mínimo | contrato |
| valor dentro de um enum | contrato |
| e-mail já cadastrado | model (consulta o banco) |
| saldo suficiente, pedido cancelável | model/service |

Contrato valida a **forma**, sem consultar nada.

## Mudança de contrato é breaking change

Remover campo, renomear campo ou tornar campo obrigatório quebra quem consome.
Antes de mudar: confirme os dois lados, registre em ADR se for público, e
prefira adicionar campo opcional a alterar o existente.

## Testes obrigatórios

- entrada válida passa
- **cada** campo obrigatório ausente é rejeitado
- formato inválido é rejeitado (e-mail, data, enum fora da lista)
- limites: tamanho mínimo, máximo, valor negativo
- campo extra não declarado é rejeitado ou ignorado — de forma explícita e
  testada
- o mesmo schema aceita/rejeita igual nos dois lados

## Checklist

- [ ] Teste escrito antes e visto falhando
- [ ] Nenhum import de `apps/*`
- [ ] Nenhum acesso a banco, rede ou arquivo
- [ ] Só validação de forma, sem regra que dependa de estado
- [ ] Tipo e schema derivam da mesma definição
- [ ] Usado de fato pelos dois lados, sem tipo duplicado em nenhum deles
- [ ] Mudança incompatível avaliada e, se for o caso, registrada em ADR
- [ ] Sem comentários
