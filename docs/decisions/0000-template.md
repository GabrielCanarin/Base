# ADR NNNN — Título curto e descritivo da decisão

- **Status:** Proposto | Aceito | Substituído por ADR-NNNN | Descontinuado
- **Data:** AAAA-MM-DD
- **Decisores:** quem participou da decisão
- **Relacionados:** ADR-NNNN, issue #NN, `docs/ARCHITECTURE.md`

---

## Contexto

Qual é a situação que exige uma decisão? Descreva o problema, as forças em
jogo e as restrições — prazo, time, custo, requisitos de
[`../DESIGN.md`](../DESIGN.md), limitações da stack em
[`../STACK.md`](../STACK.md).

Escreva no presente e para quem não estava lá. Fatos, não conclusões: a
conclusão é a próxima seção.

## Decisão

O que foi decidido, em voz ativa e afirmativa: "Vamos usar X para Y."

Seja específico o bastante para que alguém consiga verificar se o código
cumpre a decisão. Inclua a versão quando for escolha de ferramenta, e como
ela foi verificada (regra de versões atuais do `CLAUDE.md`).

## Alternativas consideradas

A seção mais importante do documento. Sem ela, o ADR é só um comunicado.

### Alternativa A — nome

- **O que é:** descrição em uma ou duas frases.
- **Prós:** o que ganharíamos.
- **Contras:** o que perderíamos.
- **Por que não foi escolhida:** o motivo decisivo.

### Alternativa B — nome

- **O que é:**
- **Prós:**
- **Contras:**
- **Por que não foi escolhida:**

### Não fazer nada

Quase sempre vale considerar. O que acontece se mantivermos o estado atual?

## Consequências

### Positivas

- O que melhora concretamente.

### Negativas

- O que piora, fica mais lento ou mais caro. **Todo ADR honesto tem itens
  aqui.** Se esta lista está vazia, a análise foi rasa.

### Neutras

- Mudanças de processo, novas obrigações, coisas que passam a ser feitas
  de outro jeito.

## Impacto no código

O que precisa mudar para a decisão valer na prática:

- [ ] Camadas/pastas afetadas
- [ ] Testes a escrever ou ajustar (**antes** da implementação)
- [ ] Novas variáveis em `.env.example`
- [ ] Docs a atualizar (`ARCHITECTURE.md`, `STACK.md`, `SETUP.md`, `CONVENTIONS.md`)
- [ ] Migração de dados necessária

## Como reverter

Se esta decisão se mostrar errada, o que é preciso para desfazê-la? Um
caminho de saída caro é, por si só, um motivo para reconsiderar.

## Referências

- Links para docs oficiais, benchmarks, discussões e artigos consultados.
