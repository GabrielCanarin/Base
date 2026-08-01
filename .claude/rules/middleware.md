# Regra — Middleware

| | |
| --- | --- |
| **Onde** | `apps/api/src/middlewares/` |
| **Nome** | `<name>.middleware.*` — nome da preocupação (`auth`, `error-handler`) |
| **Teste** | `<name>.middleware.test.*`, ao lado. Unit + integration na rota. **Obrigatório** |

## Responsabilidade

Preocupação **transversal**: algo que vale para muitas rotas, independente de
qual entidade elas manipulam. Autenticação, autorização genérica, logging,
correlação de request, tratamento de erro, CORS, rate limit, parsing.

O teste de pertencimento: se o middleware precisa saber o que é um `Order` para
funcionar, ele não é transversal — é regra de negócio no lugar errado.

## Estrutura

Um middleware por arquivo, com um propósito só:

```
authenticateMiddleware(request, response, next)
  token = extrai do header Authorization
  se ausente ou inválido -> 401, encerra
  request.user = usuário resolvido
  next()
```

Middleware que precisa de parâmetro é uma fábrica que devolve o middleware
(`authorize('admin')`), não um middleware com estado global.

## Cabeçalho — obrigatório

Diga o que o middleware faz, **o que ele anexa ao request** e em que condição
ele interrompe a cadeia. Quem lê uma rota protegida precisa saber isso sem
abrir o arquivo inteiro.

```
/**
 * Authenticates the request from the Bearer token.
 * On success attaches request.user; on missing, malformed or expired token
 * responds 401 and stops the chain.
 */
```

## Pode

- Ler e validar headers, cookies e token
- Interromper a cadeia com `401`, `403`, `429` antes de chegar ao controller
- Anexar dado resolvido ao request (usuário autenticado, id de correlação)
- Registrar log e métrica
- Capturar erro que subiu das camadas e traduzir em resposta

## Não pode

- ❌ Conhecer regra de negócio de uma entidade específica
- ❌ Escrever no banco (exceto log de auditoria explicitamente decidido em ADR)
- ❌ Chamar service de domínio para decidir fluxo de negócio
- ❌ Serializar resposta de sucesso (isso é [view](view.md))
- ❌ Ler variável de ambiente direto — receba de [config](config.md)
- ❌ Silenciar erro: middleware de erro **loga** e responde, nunca engole
- ❌ Fazer duas coisas: autenticar e autorizar são middlewares separados

## Autenticação × autorização

- **Autenticação** (`401`): quem é você? Genérico, transversal — fica aqui.
- **Autorização por papel** (`403`): você é admin? Genérico — fica aqui.
- **Autorização por regra de domínio** ("só o dono do pedido cancela"): **não**
  fica aqui. É regra de negócio: model ou [service](service.md).

## Tratamento de erro

O middleware de erro é o último da cadeia e o único que converte exceção não
tratada em resposta. Ele deve:

- logar o erro completo, com stack, no servidor;
- responder ao cliente **sem** stack trace, query, caminho de arquivo ou nome
  de tabela;
- devolver `500` para o que não for erro de domínio conhecido.

## Testes obrigatórios

- caminho feliz: passa adiante e anexa o que promete
- token ausente, malformado e expirado → `401`
- papel insuficiente → `403`
- que a cadeia **para**: o controller não é executado quando o middleware barra
- middleware de erro: não vaza detalhe interno na resposta

## Checklist

Além do [checklist universal](README.md#checklist-universal):

- [ ] Cabeçalho dizendo o que anexa e quando interrompe a cadeia
- [ ] Uma preocupação só, transversal a várias rotas
- [ ] Nenhuma regra de entidade específica
- [ ] Parametrização por fábrica, sem estado global
- [ ] Erro logado no servidor e sanitizado na resposta
- [ ] Ordem de registro na cadeia está correta e é intencional
