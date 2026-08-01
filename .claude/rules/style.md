# Regra — Style

| | |
| --- | --- |
| **Onde** | `apps/web/src/styles/` (globais e tokens) ou ao lado do componente |
| **Nome** | `<name>.style.*` ou `<Name>.component.style.*` |
| **Teste** | sem teste unitário próprio; comportamento visual verificado no teste do componente |

## Responsabilidade

Definir a aparência: tokens de design (cor, espaçamento, tipografia, raio,
sombra), temas, reset e estilos globais.

## Onde cada coisa vive

| Tipo | Lugar |
| --- | --- |
| tokens e variáveis de tema | `styles/` |
| reset e estilos globais | `styles/` |
| estilo de um componente específico | ao lado do componente |
| utilitários compartilhados (mixins, breakpoints) | `styles/` |

## Tokens, não valores soltos

Cor, espaçamento e tamanho de fonte vêm de tokens nomeados. Valor cru
espalhado pelo código é como se chega a onze tons de cinza levemente
diferentes na mesma tela.

```
❌ color: #3B7DD8;  padding: 13px
✅ color: var(--color-primary);  padding: var(--space-3)
```

Exceção: valor realmente único e local (um `z-index` pontual, um alinhamento
específico).

## Pode

- Definir tokens e temas (claro/escuro)
- Estilizar por classe, com nome descritivo do papel
- Usar breakpoints compartilhados para responsividade
- Definir estados visuais: `hover`, `focus`, `active`, `disabled`

## Não pode

- ❌ Conter lógica de negócio ou depender de dado do domínio
- ❌ Usar seletor por tag genérica em escopo global (`div`, `p`) fora do reset
- ❌ `!important`, salvo para sobrescrever estilo de biblioteca de terceiro —
  e com o motivo registrado
- ❌ Esconder o indicador de foco (`outline: none`) sem colocar outro visível:
  isso quebra a navegação por teclado
- ❌ Depender da ordem de import de outro arquivo de estilo para funcionar
- ❌ Aninhar seletor além de dois ou três níveis
- ❌ Duplicar o mesmo bloco em vários arquivos — extraia para token ou
  utilitário

## Acessibilidade

- Contraste mínimo de **4.5:1** para texto normal e **3:1** para texto grande
- Estado de foco sempre visível
- Nada de comunicar informação **só** por cor — use também ícone ou texto
- Respeitar `prefers-reduced-motion` em animação

## Checklist

Além do [checklist universal](README.md#checklist-universal) — estilo não tem
teste próprio; o comportamento visual é verificado no teste do componente:

- [ ] Valores vêm de tokens, não de números e cores soltas
- [ ] Nome de classe descreve o papel, não a aparência (`.card-header`, não
      `.blue-bold`)
- [ ] Sem `!important` injustificado
- [ ] Foco visível preservado
- [ ] Contraste verificado
- [ ] Responsividade com os breakpoints compartilhados
- [ ] Estilo de componente vive junto do componente
