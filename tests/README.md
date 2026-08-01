# tests — Onde vive cada tipo de teste

Só os testes **ponta a ponta** vivem nesta pasta. Unit e integration ficam
**ao lado do código que testam** — ver o teste na mesma pasta do arquivo é o
que mantém a disciplina visível.

| Tipo | Onde | O que exercita |
| --- | --- | --- |
| unit | junto do código | models, services, views isolados |
| integration | junto do código | rota → controller → service → model → banco |
| **e2e** | **`e2e/`** | web + api rodando de verdade |

```
apps/api/src/models/user.model.test.*    ← unit
apps/api/src/routes/user.routes.test.*   ← integration
tests/e2e/signup-flow.*                  ← e2e
```

**Nunca vive aqui:** teste unitário, teste de integração, código de produção,
helper usado por testes unit (esse mora junto deles).

E2E é caro de escrever, lento de rodar e frágil de manter: reserve para os
poucos fluxos que derrubam o produto se quebrarem — autenticação, caminho
feliz principal, checkout. Estratégia completa em
[`../docs/TESTING.md`](../docs/TESTING.md).

`e2e/` fica vazia até a instanciação (`/init-project`) escolher a ferramenta.
