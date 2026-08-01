# Regra — Migration

| | |
| --- | --- |
| **Onde** | pasta de migrations definida na instanciação (ver `docs/STACK.md`) |
| **Nome** | `<timestamp>_<verbo>_<alvo>` — `20260801120000_create_users_table` |
| **Teste** | verificada pelos testes de integration que rodam contra o banco migrado |

## Responsabilidade

Levar o schema do banco de um estado ao próximo, de forma **versionada,
ordenada e reproduzível**. Quem clona o repositório roda as migrations e chega
exatamente ao mesmo schema.

## Regras de ouro

**Migration aplicada não se edita. Nunca.** Já rodou em qualquer ambiente que
não seja a sua máquina? Corrija com uma migration **nova**. Editar uma
migration já aplicada faz o schema divergir entre ambientes de forma silenciosa
— o pior tipo de bug de infraestrutura.

**Uma mudança lógica por migration.** Criar tabela, adicionar coluna e criar
índice em três arquivos separados. Assim dá para reverter uma sem desfazer as
outras.

**Sempre reversível.** Toda migration tem `up` e `down`, e o `down` desfaz o
`up` de verdade. Se for irreversível (apagar coluna com dado), diga isso
explicitamente e registre a decisão em ADR.

## Estrutura

```
up
  cria a estrutura, com tipos, nulidade, padrão, chave estrangeira e índice

down
  desfaz exatamente o que o up fez, na ordem inversa
```

## Cabeçalho — obrigatório

O nome traz o timestamp e a ação; o cabeçalho traz o **motivo** e o que a
migration exige do resto do sistema. É o comentário mais valioso do
repositório: migration é lida meses depois, fora de contexto, quando alguém
investiga por que uma coluna existe.

```
/**
 * Adds orders.cancelled_at to support order cancellation (ADR 0006).
 * Backfills existing cancelled orders from the status column.
 * Reversible: down drops the column, losing cancellation timestamps.
 */
```

Se a migration for irreversível na prática (apaga dado), diga isso aqui, em
letras claras, além de registrar em ADR.

## Pode

- Criar, alterar e remover tabela, coluna, índice, constraint e enum
- Criar chave estrangeira com a ação de exclusão explícita
- Migrar dados existentes quando a mudança de estrutura exige

## Não pode

- ❌ Conter regra de negócio ou importar model/service
- ❌ Depender de código da aplicação — se o model mudar amanhã, a migration
  antiga tem que continuar rodando. Use SQL ou a API da ferramenta
- ❌ Ser editada depois de aplicada fora da sua máquina
- ❌ Misturar mudanças não relacionadas no mesmo arquivo
- ❌ Popular dados de exemplo — isso é seed, ver [script.md](script.md)
- ❌ Rodar contra produção sem backup

## Mudança destrutiva: faça em duas etapas

Remover ou renomear coluna em uso derruba a versão da aplicação que ainda está
no ar durante o deploy. Faça expand → contract:

1. **Expand**: adiciona a coluna nova, escreve nas duas, lê da antiga.
2. Deploy da aplicação que já usa a nova.
3. **Contract**: migration seguinte remove a antiga.

## Antes de considerar pronta

- rode a migration num banco limpo (`up`) e confirme o schema
- rode o `down` e confirme que voltou ao estado anterior
- rode `up` de novo — tem que ser idempotente na sequência
- rode a suíte completa contra o banco migrado
- confirme que o banco de **teste** também recebe a migration

## Checklist

Além do [checklist universal](README.md#checklist-universal) — exceto o item de
teste escrito antes, que aqui se lê como "a suíte de integration passa contra o
banco migrado":

- [ ] Nome com timestamp e descrição no formato `verbo_alvo`
- [ ] Cabeçalho com o motivo, o backfill e se é reversível
- [ ] Uma mudança lógica só
- [ ] `down` implementado e testado de verdade
- [ ] Nenhum import de código da aplicação
- [ ] Chave estrangeira com ação de exclusão explícita
- [ ] Índice criado para coluna usada em filtro ou junção frequente
- [ ] Mudança destrutiva feita em duas etapas
- [ ] Suíte completa passa contra o banco migrado
- [ ] Nenhuma migration já aplicada foi editada
