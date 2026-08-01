# Regra — Helper / Utilitário

| | |
| --- | --- |
| **Onde** | junto de quem usa; em `packages/shared` só se os dois apps usarem |
| **Nome** | `<name>.helper.*` — nome do que faz (`date.helper`, `currency.helper`) |
| **Teste** | `<name>.helper.test.*`, ao lado. Unit. **Obrigatório** |
| **Cobertura** | alta — é código barato de testar e usado em muitos lugares |

## Responsabilidade

Função pura, genérica e sem dono: formatação, conversão, cálculo utilitário,
manipulação de string, data ou coleção.

Helper é a pasta que mais vira lixeira em qualquer projeto. Esta regra existe
principalmente para impedir isso.

## Antes de criar, responda

1. **A linguagem já faz isso?** Se sim, use a biblioteca padrão.
2. **É regra de negócio?** Se a função sabe o que é um `Order`, ela **não** é
   helper — é [model](model.md) ou [service](service.md).
3. **É usada em mais de um lugar?** Se só um arquivo usa, deixe a função lá.
   Helper com um único chamador é indireção sem ganho.
4. **Tem nome específico?** Se você só consegue chamar de `utils`, `common` ou
   `misc`, o conceito ainda não existe. Espere ele aparecer.

## Estrutura

Um arquivo por **assunto** (`date`, `currency`, `string`), não um arquivo
`utils` com tudo dentro. Funções puras e independentes: mesma entrada, mesma
saída, sempre.

## Cabeçalho — obrigatório

Helper é o tipo em que o cabeçalho mais rende: o nome do arquivo dá o assunto,
nunca o contrato. `cnpj.helper` não diz se valida dígito verificador, o que
aceita de entrada nem o que faz quando a entrada é inválida.

```
/**
 * Formats and validates Brazilian company tax IDs (CNPJ).
 * mask("11222333000181") -> "11.222.333/0001-81"
 * Input accepts digits only; invalid check digits throw InvalidCnpjError.
 */
```

Propósito em uma frase, exemplo de entrada e saída, e o comportamento em caso
de erro. Nada de listar as funções do arquivo — a lista desatualiza.

## Pode

- Ser função pura, sem estado e sem efeito colateral
- Formatar, converter e validar formato genérico
- Manipular coleção, string, número e data de forma agnóstica ao domínio
- Ficar em `packages/shared` quando api e web realmente usam

## Não pode

- ❌ Conhecer entidade do domínio
- ❌ Acessar banco, rede, arquivo ou variável de ambiente
- ❌ Ter estado interno entre chamadas
- ❌ Chamar `now()` ou aleatório internamente — receba por parâmetro
- ❌ Lançar erro genérico sem contexto do que recebeu
- ❌ Existir com nome vago: `utils`, `helpers`, `common`, `misc`, `tools`
- ❌ Virar arquivo de 500 linhas com vinte assuntos misturados
- ❌ Importar de camada de aplicação (model, controller, service)

## Checklist

Além do [checklist universal](README.md#checklist-universal):

- [ ] Passou pelas quatro perguntas acima — o helper se justifica
- [ ] Cabeçalho com propósito, exemplo e comportamento em erro
- [ ] Função pura, determinística, sem estado
- [ ] Nome do arquivo diz o assunto; nome da função diz a ação
- [ ] Zero conhecimento do domínio
- [ ] Zero acesso a banco, rede ou env
- [ ] Tempo e aleatoriedade recebidos por parâmetro
- [ ] Casos de borda testados: vazio, nulo, negativo, limite
