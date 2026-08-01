# Regra — Page

| | |
| --- | --- |
| **Onde** | `apps/web/src/pages/` |
| **Nome** | `<Name>.page.*` — `PascalCase` (`UserList.page`) |
| **Teste** | `<Name>.page.test.*`, ao lado, com a API dublada. **Obrigatório** |

## Responsabilidade

Compor uma tela: buscar os dados através dos serviços, tratar os estados de
carregamento e erro, e distribuir os dados para os componentes.

A page é o **único** lugar do frontend que orquestra. Ela é a "controller" do
front: chama o serviço, decide o que mostrar, não implementa nem UI detalhada
nem chamada HTTP.

## Estrutura

```
UserListPage
  ao montar: chama userService.list()
  enquanto carrega: mostra o estado de carregamento
  se falhar: mostra o erro e a ação de tentar de novo
  se vazio: mostra o estado vazio
  se ok: renderiza <UserCard> para cada item
```

Uma page por rota do frontend.

## Pode

- Chamar os serviços de [`services/`](web-service.md) para buscar e enviar dados
- Controlar os estados da tela: carregando, vazio, erro, sucesso
- Ler parâmetros da rota e da query string
- Navegar para outra rota
- Compor componentes e passar dados por props
- Manter estado da tela (filtro aplicado, página atual, item selecionado)

## Não pode

- ❌ **Fazer `fetch`/HTTP direto.** Sempre pelo serviço
- ❌ Montar URL da API
- ❌ Conter regra de negócio do domínio — a decisão é do backend; a page exibe
- ❌ Conter markup detalhado que deveria ser um componente. Page grande demais
  é sinal de componente faltando
- ❌ Importar de `apps/api`
- ❌ Redeclarar tipo que já existe em `packages/shared`
- ❌ Guardar token em local inseguro sem decisão em ADR

## Os quatro estados

Toda tela que busca dados tem quatro estados, e **os quatro precisam existir**:

| Estado | O que mostrar |
| --- | --- |
| carregando | indicador; nunca tela em branco |
| erro | mensagem compreensível + ação de tentar de novo |
| vazio | explicação e, se houver, o próximo passo |
| sucesso | os dados |

Esquecer o vazio e o erro é o defeito mais comum de tela — e o mais visível
para o usuário.

## Testes obrigatórios (com a API dublada)

- estado de carregamento aparece antes da resposta
- sucesso: renderiza os dados devolvidos
- lista vazia: mostra o estado vazio, não uma tela em branco
- falha da API: mostra erro e a ação de tentar de novo
- interação principal chama o serviço com os argumentos certos
- parâmetro de rota é usado na busca

Nunca chame a API real num teste de page.

## Checklist

- [ ] Teste escrito antes e visto falhando
- [ ] Nenhuma chamada HTTP direta — tudo via serviço
- [ ] Os quatro estados implementados e testados
- [ ] Zero regra de negócio do domínio
- [ ] Markup detalhado extraído para componentes
- [ ] Tipos vindos de `packages/shared`
- [ ] Navegação e parâmetros de rota tratados
- [ ] Sem comentários
