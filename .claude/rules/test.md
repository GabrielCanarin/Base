# Regra — Test

| | |
| --- | --- |
| **Onde** | unit e integration ao lado do código; e2e em `tests/e2e/` |
| **Nome** | `<arquivo-testado>.test.*` (ou o sufixo idiomático em `docs/STACK.md`) |
| **Quando** | **antes** do código de produção. Sempre |

## Responsabilidade

Descrever, de forma executável, o comportamento esperado. O teste é escrito
primeiro e é ele que define quando a implementação está pronta.

**Divisão de assuntos:** a estratégia — pirâmide, ritual red-green-refactor,
cobertura mínima, taxonomia de dublês e o que testar em cada camada — vive em
[`../../docs/TESTING.md`](../../docs/TESTING.md). Esta regra é só o padrão de
escrita do arquivo.

A única parte do ritual que se repete aqui, porque é onde mais se erra: **teste
que nunca foi visto falhando não prova nada**. Rode antes de implementar e
confirme que a falha é de asserção, não de import quebrado ou config errada.

## Estrutura

Arrange-act-assert visível, um comportamento por teste:

```
test "rejects payment when order is already cancelled"
  arrange: pedido no estado cancelado
  act:     tentar pagar
  assert:  erro OrderAlreadyCancelledError e pagamento não persistido
```

Agrupe por unidade sob teste, depois por cenário. Nome do teste em **inglês**,
descrevendo comportamento:

```
✅ rejects payment when order is already cancelled
✅ returns 422 when email is missing
✅ omits password hash from serialized user
❌ test user model
❌ testCase3
❌ works
```

## Pode

- Criar fixtures e factories para montar dados de teste
- Dublar bordas: rede, e-mail, relógio, aleatórios, storage, filas
- Usar o banco de teste real em integration
- Testar caminho de erro tanto quanto o caminho feliz

## Não pode

- ❌ Depender de outro teste ter rodado antes, ou da ordem de execução
- ❌ Usar data real, `now()` ou aleatório sem controle
- ❌ Chamar serviço externo, API de terceiro ou banco de produção
- ❌ Ficar `skip`/comentado sem justificativa escrita no código
- ❌ Asserção vaga: `expect(result).toBeTruthy()` não diz o que deveria ser
- ❌ Testar implementação em vez de comportamento — mock demais engessa a
  refatoração
- ❌ Dublar o objeto sob teste
- ❌ Ter lógica: `if`/`for` dentro do teste esconde o que está sendo verificado
- ❌ Repetir a implementação na asserção (recalcular o resultado esperado com o
  mesmo código que está sendo testado)
- ❌ Comentários — o nome do teste é a documentação

## Cabeçalho — obrigatório em e2e

Teste unit e integration não leva cabeçalho: o nome do arquivo diz o que ele
testa e o nome de cada teste diz o comportamento. **E2E leva**, porque descreve
uma jornada e costuma ter pré-condições de ambiente:

```
/**
 * End-to-end signup and first purchase journey.
 * Requires the API and web app running against a seeded test database.
 */
```

## Teste intermitente é bug

Falhou sem mudança de código? Conserte a causa — quase sempre tempo,
aleatoriedade, ordem ou estado compartilhado. Nunca "roda de novo até passar",
nunca `skip` silencioso.

## Correção de bug

1. Teste que **reproduz** o bug e falha.
2. Corrige.
3. O teste fica na suíte — é ele que impede a regressão.

## Checklist

Além do [checklist universal](README.md#checklist-universal):

- [ ] Um comportamento por teste, nome descritivo em inglês
- [ ] Arrange-act-assert claro, sem lógica dentro do teste
- [ ] Asserção específica, não `toBeTruthy`
- [ ] Caminhos de erro e casos de borda cobertos
- [ ] Bordas dubladas; nada de rede ou serviço externo real
- [ ] Determinístico e isolado
- [ ] No nível certo da pirâmide (o mais baixo que serve)
- [ ] Cabeçalho quando for e2e
