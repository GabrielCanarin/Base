# Regra — Test

| | |
| --- | --- |
| **Onde** | unit e integration ao lado do código; e2e em `tests/e2e/` |
| **Nome** | `<arquivo-testado>.test.*` (ou o sufixo idiomático em `docs/STACK.md`) |
| **Quando** | **antes** do código de produção. Sempre |

## Responsabilidade

Descrever, de forma executável, o comportamento esperado. O teste é escrito
primeiro e é ele que define quando a implementação está pronta.

Estratégia completa em [`../../docs/TESTING.md`](../../docs/TESTING.md). Esta
regra é o padrão de escrita do arquivo.

## O ciclo

1. **🔴 Red** — escreva o teste, rode, **veja falhar**. Confirme que falha por
   asserção, não por import quebrado ou config errada.
2. **🟢 Green** — o mínimo de código para passar.
3. **🔵 Refactor** — limpe com a suíte verde.

Teste que nunca foi visto falhando não prova nada: pode estar testando o vazio.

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

## Dublês: use o mais simples que resolve

**Fake** (implementação simples e real) → **stub** (resposta fixa) → **mock**
(verifica chamada). Nessa ordem de preferência. Se você precisa mockar metade
da classe para testá-la, o desenho está pedindo para ser quebrado em duas.

## Teste intermitente é bug

Falhou sem mudança de código? Conserte a causa — quase sempre tempo,
aleatoriedade, ordem ou estado compartilhado. Nunca "roda de novo até passar",
nunca `skip` silencioso.

## Correção de bug

1. Teste que **reproduz** o bug e falha.
2. Corrige.
3. O teste fica na suíte — é ele que impede a regressão.

## Checklist

- [ ] Escrito antes da implementação
- [ ] Visto falhando, por asserção, pelo motivo certo
- [ ] Um comportamento por teste, nome descritivo em inglês
- [ ] Arrange-act-assert claro, sem lógica dentro do teste
- [ ] Asserção específica
- [ ] Caminhos de erro e casos de borda cobertos
- [ ] Bordas dubladas; nada de rede ou serviço externo real
- [ ] Determinístico e isolado
- [ ] No nível certo da pirâmide (o mais baixo que serve)
- [ ] Sem comentários
