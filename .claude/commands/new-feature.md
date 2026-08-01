---
description: Implementa uma feature completa via TDD, do teste falhando ao commit
argument-hint: <descrição da feature>
allowed-tools: Read, Write, Edit, Glob, Grep, WebSearch, WebFetch, Bash
---

# /new-feature — Feature completa via TDD

Feature pedida: **$ARGUMENTS**

Se `$ARGUMENTS` estiver vazio, pergunte o que deve ser construído antes de
qualquer outra coisa.

---

## Pré-requisito

Leia `docs/STACK.md`. Se estiver vazio, o projeto **não foi instanciado**:
pare e diga que é preciso rodar `/init-project` primeiro.

Leia também `CLAUDE.md`, `docs/ARCHITECTURE.md`, `docs/TESTING.md` e
`docs/CONVENTIONS.md` antes de escrever qualquer linha.

---

## Passo 1 — Entender antes de codar

Explore o código existente para saber o que já há (models, services, padrões
em uso). Não reinvente o que já existe.

Depois, **reformule o pedido com suas palavras** e liste:

- o comportamento esperado, em critérios de aceite verificáveis;
- os casos de borda e de erro;
- as camadas MVC afetadas;
- se o modelo de dados muda (migration?);
- se o contrato da API muda (`packages/shared`?).

> ❓ **Se algo estiver ambíguo, pergunte agora e espere a resposta.** Uma
> pergunta agora custa menos que uma feature errada testada e commitada.
> Não adivinhe requisito de negócio.

## Passo 2 — Decisão arquitetural?

A feature introduz dependência nova, muda o formato dos contratos, altera
estratégia de autenticação ou abre exceção a uma regra do repositório?

→ Crie o ADR **antes** de codar, a partir de `docs/decisions/0000-template.md`.
Se a decisão envolve escolher uma biblioteca, **pesquise a versão estável
atual na web** e registre em `docs/STACK.md`.

Se for feature comum dentro dos padrões existentes, siga em frente.

## Passo 3 — Planejar a fatia

Quebre em incrementos pequenos, cada um com seu próprio ciclo red-green.
Prefira várias fatias finas a uma fatia grossa: cada ciclo completo é um ponto
de retorno seguro.

Apresente o plano — camadas na ordem, e o que cada ciclo cobre — antes de
começar.

## Passo 4 — Ciclo TDD (repita por incremento)

Siga a direção de dependências: **model → view → service → controller → route**.
Testar de dentro para fora mantém o teste barato.

### 🔴 Red

1. Escreva **um** teste do próximo comportamento — o menor possível.
2. Rode a suíte.
3. **Cole a saída da falha na resposta.** Confirme que falha pelo motivo
   certo: uma asserção que não bate, não um import quebrado ou config errada.

> Se o teste passar de primeira: ou o comportamento já existia (siga para o
> próximo), ou o teste não testa o que você acha (conserte o teste).

### 🟢 Green

4. Escreva o **mínimo** de código de produção que faz esse teste passar. Não
   antecipe requisito futuro, não generalize ainda.
5. Rode e confirme o verde.

### 🔵 Refactor

6. Com a suíte verde: melhore nomes, extraia duplicação, verifique se as
   fronteiras MVC continuam intactas (controller ainda ≤ ~30 linhas?
   regra de negócio vazou para a rota?).
7. Rode a suíte completa após cada ajuste. Refatoração que quebra teste é
   mudança de comportamento — reverta.

### 🔁 Repita

8. Próximo comportamento. Volte ao Red.

## Passo 5 — Cobertura por camada

Ao final, confirme que cada camada tocada tem o teste que lhe cabe:

| Camada | Teste obrigatório |
| --- | --- |
| model | unit — invariantes e casos de borda |
| view | unit — campos expostos e **campos sensíveis omitidos** |
| service | unit — caso de uso e caminhos de erro, bordas dubladas |
| controller + route | integration — status HTTP e efeito colateral |
| shared | contrato validado nos dois lados |
| web | componente/serviço, com a API dublada |
| fluxo crítico | e2e em `tests/e2e/` — **só se for fluxo crítico** |

Bordas sempre dubladas: rede, e-mail, relógio, aleatórios, storage, filas.

## Passo 6 — Verificação final

```
1. lint + format         → sem erros
2. suíte completa        → tudo verde
3. cobertura             → models/ e services/ ≥ 80%
```

Cole a saída real. Nenhum teste pulado sem justificativa escrita no código.

## Passo 7 — Documentação

- [ ] ADR criado/atualizado, se houve decisão arquitetural
- [ ] `docs/STACK.md` atualizado, se entrou dependência nova
- [ ] `.env.example` atualizado, se surgiram variáveis (com placeholder)
- [ ] `docs/ARCHITECTURE.md` atualizado, se o fluxo mudou
- [ ] `docs/DESIGN.md` atualizado, se o escopo do produto mudou
- [ ] READMEs de pasta ainda descrevem a realidade

## Passo 8 — Commit

Conventional Commits, em inglês, granulares:

```
test(<escopo>): add failing test for <comportamento>
feat(<escopo>): <comportamento no imperativo>
refactor(<escopo>): extract <coisa> from <lugar>
docs(<escopo>): update <doc> for <mudança>
```

## Passo 9 — Relatório final

- ✅ o que foi implementado, em uma frase
- ✅ arquivos criados/alterados, por camada
- ✅ testes escritos e resultado da suíte + cobertura
- ✅ Definition of Done do `CLAUDE.md`, item a item
- ⚠️ o que ficou de fora e por quê

---

## Não faça

- ❌ Escrever implementação antes do teste. Nunca.
- ❌ Pular a demonstração do red.
- ❌ Colocar regra de negócio em controller, view ou rota.
- ❌ Fazer um model importar controller, service ou objeto de request.
- ❌ Chamar serviço externo de verdade em teste.
- ❌ Usar versão de biblioteca de memória sem verificar na web.
- ❌ Considerar pronto com lint quebrado ou teste vermelho.
