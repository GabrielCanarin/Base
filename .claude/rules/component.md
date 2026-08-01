# Regra — Component

| | |
| --- | --- |
| **Onde** | `apps/web/src/components/` |
| **Nome** | `<Name>.component.*` — `PascalCase` (`UserCard.component`) |
| **Teste** | `<Name>.component.test.*`, ao lado. Unit. **Obrigatório** |

## Responsabilidade

Peça de UI reutilizável: recebe dados, renderiza, emite eventos. Não sabe de
onde os dados vieram nem para onde as ações vão.

Componente que não conhece a API é componente que dá para reusar, testar sem
rede e entender lendo só a assinatura das props.

## Estrutura

```
UserCard
  props: { user, onSelect }
  renderiza os dados recebidos
  chama onSelect quando clicado
```

Um componente por arquivo. Componente auxiliar usado só ali pode ficar no mesmo
arquivo; se um terceiro arquivo precisar dele, promova a arquivo próprio.

## Pode

- Receber dados e callbacks por props
- Ter estado **de UI**: aberto/fechado, campo focado, aba selecionada
- Compor outros componentes
- Validar formato de entrada de formulário (obrigatório, e-mail) usando o
  schema de `packages/shared` — a validação de verdade continua no backend
- Emitir evento para o pai decidir o que fazer

## Não pode

- ❌ **Fazer chamada HTTP.** Rede só em [web-service.md](web-service.md)
- ❌ Montar URL da API
- ❌ Conter regra de negócio do domínio — duplicá-la garante que backend e
  frontend divergem. Componente exibe o resultado, não recalcula
- ❌ Ler variável de ambiente direto
- ❌ Importar qualquer coisa de `apps/api`
- ❌ Redeclarar tipo que já existe em `packages/shared`
- ❌ Acessar estado global direto quando poderia receber por prop — quanto
  menos acoplamento, mais reusável
- ❌ Guardar token ou dado sensível em estado ou storage sem decisão em ADR

## Props

- Nome descritivo do que a prop **é**, não do tipo (`user`, não `data`)
- Callback com prefixo `on` (`onSelect`, `onSubmit`)
- Booleano com prefixo `is`/`has`/`can`
- Poucas props: mais de 6~7 costuma indicar dois componentes disfarçados de um
- Nada de prop booleana que troca o comportamento inteiro do componente — são
  dois componentes

## Acessibilidade

Não é opcional: elemento semântico correto (botão é `button`, não `div`
clicável), rótulo em campo de formulário, texto alternativo em imagem, foco
visível e navegação por teclado.

## Testes obrigatórios

- renderiza os dados recebidos
- dispara o callback com o argumento correto na interação
- estados: carregando, vazio, erro
- estado desabilitado não dispara ação
- comportamento acessível: rótulo presente, navegável por teclado

## Checklist

- [ ] Teste escrito antes e visto falhando
- [ ] Zero chamada de rede e zero URL de API
- [ ] Zero regra de negócio do domínio
- [ ] Tipos vindos de `packages/shared`, não redeclarados
- [ ] Props com nomes descritivos e callbacks com prefixo `on`
- [ ] Estados de carregando, vazio e erro tratados
- [ ] Acessibilidade verificada
- [ ] Sem comentários
