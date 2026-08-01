# Regra — Web Service (cliente da API)

| | |
| --- | --- |
| **Onde** | `apps/web/src/services/` |
| **Nome** | `<resource>.service.*` — recurso no **singular** |
| **Teste** | `<resource>.service.test.*`, ao lado, com a rede dublada. **Obrigatório** |

## Responsabilidade

O **único** ponto do frontend que fala HTTP com a API. Toda requisição do
aplicativo passa por aqui.

A consequência prática de centralizar: mudou a URL base, o cabeçalho de
autenticação ou o tratamento de erro? Muda em um arquivo, não em quarenta
componentes.

## Estrutura

Um serviço por recurso, um método por endpoint, nomeado pela operação:

```
userService
  list(filters)      -> GET    /users
  getById(id)        -> GET    /users/:id
  create(input)      -> POST   /users
  update(id, input)  -> PATCH  /users/:id
  remove(id)         -> DELETE /users/:id
```

O cliente HTTP (URL base, headers padrão, interceptadores, timeout) fica em um
módulo único compartilhado por todos os serviços — não se repete em cada um.

## Pode

- Montar a URL do endpoint a partir da URL base configurada
- Enviar e receber usando os tipos de `packages/shared`
- Anexar cabeçalho de autenticação
- Traduzir a resposta de erro da API em um erro tipado para a UI
- Cancelar requisição em andamento
- Fazer retry de falha de rede, quando decidido em ADR

## Não pode

- ❌ Ter URL base fixa no código — vem da configuração de ambiente
- ❌ Renderizar, mostrar alerta, redirecionar ou tocar em UI
- ❌ Conter regra de negócio do domínio
- ❌ Redeclarar tipo de request ou response — vêm de `packages/shared`
- ❌ Ser chamado de dentro de um [component](component.md) — quem chama é a
  [page](page.md)
- ❌ Engolir erro devolvendo `null` silenciosamente — propague um erro tipado
- ❌ Guardar token em lugar inseguro sem decisão em ADR
- ❌ Logar corpo de requisição com dado sensível

## Erros

Traduza a resposta da API em erro que a UI entenda, preservando o status:

| Status | Erro tipado |
| --- | --- |
| `401` | não autenticado — dispara o fluxo de login |
| `403` | sem permissão |
| `404` | não encontrado |
| `422` | validação, com os campos que falharam |
| `5xx` / rede | indisponível, com opção de tentar de novo |

A page decide o que mostrar; o serviço só classifica.

## Testes obrigatórios (rede dublada)

- monta a URL e o método corretos, com os parâmetros no lugar
- envia o corpo no formato do contrato
- devolve a resposta parseada no tipo do contrato
- `401`, `403`, `404`, `422` e `5xx` viram os erros tipados corretos
- falha de rede não trava e não devolve `null` silencioso
- cabeçalho de autenticação é enviado quando há sessão

## Checklist

- [ ] Teste escrito antes e visto falhando
- [ ] Único ponto de rede — nenhum componente ou page faz HTTP direto
- [ ] URL base vinda de configuração, nunca fixa no código
- [ ] Tipos de `packages/shared`, não redeclarados
- [ ] Todos os status de erro mapeados e testados
- [ ] Nenhuma responsabilidade de UI
- [ ] Nenhum dado sensível em log
- [ ] Sem comentários
