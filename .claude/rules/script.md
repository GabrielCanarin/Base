# Regra — Script

| | |
| --- | --- |
| **Onde** | `scripts/` |
| **Nome** | `<verbo>-<substantivo>.*` em inglês (`seed-database`, `reset-test-db`) |
| **Teste** | sem teste unitário próprio; a lógica que merece teste vive em service |

## Responsabilidade

Tarefa operacional executada por uma pessoa ou pelo CI: preparar ambiente,
popular o banco com dados de exemplo (seed), gerar artefato, rodar manutenção
pontual.

Script não faz parte do runtime da aplicação. Nada em `apps/` importa daqui.

## Estrutura

```
seed-database
  1. valida ambiente e recusa rodar em produção
  2. avisa o que vai fazer
  3. executa, reportando progresso
  4. sai com código 0 em sucesso, diferente de 0 em falha
```

## Cabeçalho — obrigatório

Script é executado por gente, muitas vezes por quem nunca abriu o arquivo. O
cabeçalho é a documentação de uso: o que faz, como se chama, e o aviso quando
for destrutivo.

```
/**
 * Seeds the development database with sample users and orders.
 * Usage: <runner> scripts/seed-database --count=50
 * Idempotent: running twice does not duplicate records. Refuses production.
 */
```

## Pode

- Chamar service e model da aplicação para reaproveitar a lógica
- Ler configuração validada de `config/`
- Receber argumentos e mostrar ajuda de uso
- Reportar progresso e resultado

## Não pode

- ❌ **Reimplementar regra de negócio.** Chame o [service](service.md); nunca
  copie a lógica para cá — a cópia diverge do original na primeira mudança
- ❌ Ter segredo em texto plano; tudo vem do `.env`
- ❌ Rodar contra produção por padrão
- ❌ Apagar dado sem confirmação explícita
- ❌ Falhar em silêncio: erro precisa aparecer e o código de saída precisa ser
  diferente de zero
- ❌ Ser importado por `apps/api` ou `apps/web`

## Script destrutivo

Script que apaga ou sobrescreve dado (`reset-test-db`, `drop-*`) precisa,
obrigatoriamente:

- recusar rodar quando o ambiente for produção;
- exigir confirmação explícita, ou uma flag `--force` consciente;
- dizer **antes** exatamente o que será apagado;
- nunca ser chamado automaticamente por um hook ou pelo CI sem decisão em ADR.

## Seed

Dados de exemplo para desenvolver e testar. Devem ser **idempotentes**: rodar
duas vezes não duplica registro. Seed nunca vira migration e migration nunca
popula dado de exemplo — ver [migration.md](migration.md).

## Checklist

Além do [checklist universal](README.md#checklist-universal) — script não tem
teste unitário próprio; a lógica que merece teste vive no service que ele chama:

- [ ] Nome no formato `verbo-substantivo`, em inglês
- [ ] Cabeçalho com propósito, forma de uso e avisos
- [ ] Zero regra de negócio duplicada — chama service
- [ ] Zero segredo em texto plano
- [ ] Recusa produção quando for destrutivo, e pede confirmação
- [ ] Código de saída correto em sucesso e em falha
- [ ] Erro visível, nunca silencioso
- [ ] Seed idempotente
- [ ] Registrado em `docs/STACK.md` ou `docs/SETUP.md` se for de uso corrente
