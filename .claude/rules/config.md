# Regra — Config

| | |
| --- | --- |
| **Onde** | `apps/api/src/config/` |
| **Nome** | `<name>.config.*` (`env.config`, `database.config`) |
| **Teste** | `<name>.config.test.*`, ao lado. Unit. **Obrigatório** para validação de env |

## Responsabilidade

Ler e **validar** variáveis de ambiente, e construir os clientes de
infraestrutura (conexão de banco, cliente HTTP, cliente de storage).

É o único lugar do backend que toca variável de ambiente. Todo o resto consome
config já validada e tipada.

## Estrutura

```
env.config
  schema com todas as variáveis, tipo e obrigatoriedade
  valida na inicialização
  falha imediatamente e com mensagem clara se faltar variável
  exporta o objeto validado

database.config
  recebe a env validada
  constrói e exporta a conexão
```

## Cabeçalho — obrigatório

Diga o que aquele arquivo de config resolve e o que acontece quando o ambiente
está incompleto.

```
/**
 * Reads and validates environment variables at startup.
 * Exports a frozen, typed config object. A missing or malformed variable
 * aborts the process naming the variable and what was expected.
 */
```

## Falhe rápido

Variável faltando ou inválida derruba a aplicação **na inicialização**, com uma
mensagem dizendo qual variável e o que se esperava. O modo de falha ruim é
subir normalmente e quebrar três horas depois, num endpoint específico, com
`undefined`.

Nunca use valor padrão silencioso para variável sensível. Padrão é aceitável
para porta e nível de log; **nunca** para segredo, URL de banco ou chave de API.

## Pode

- Ler variáveis de ambiente e validá-las contra um schema
- Converter tipo (string → número, booleano, lista)
- Definir valor padrão para configuração não sensível
- Construir e exportar clientes de infraestrutura
- Expor a configuração de forma tipada e somente leitura

## Não pode

- ❌ Conter regra de negócio
- ❌ Ser importado por model ou service para *ler env por conta própria* — a
  config é injetada em quem precisa
- ❌ Ter valor real de segredo escrito no código
- ❌ Logar o valor de variável sensível — logue o nome, nunca o conteúdo
- ❌ Usar padrão silencioso para segredo, banco ou chave externa
- ❌ Depender da ordem de import para funcionar

## Contrato com o `.env.example`

Toda variável lida aqui **precisa** existir no `.env.example`, com placeholder
e um comentário do que ela faz, adicionada **no mesmo commit**. Variável que
some do código sai do `.env.example` no mesmo commit.

## Testes obrigatórios

- env completa e válida → carrega
- **cada** variável obrigatória ausente → falha com mensagem clara nomeando-a
- valor com tipo errado (porta como texto) → falha
- conversão de tipo funciona (`"true"` → booleano, `"3000"` → número)
- padrão aplicado onde é permitido

## Checklist

Além do [checklist universal](README.md#checklist-universal):

- [ ] Cabeçalho dizendo o que valida e como falha
- [ ] Toda variável validada por schema, com falha na inicialização
- [ ] Nenhum valor sensível com padrão silencioso
- [ ] Nenhum valor de segredo em log ou em código
- [ ] `.env.example` atualizado no mesmo commit, só com placeholder
- [ ] Nenhuma outra camada lê env direto
