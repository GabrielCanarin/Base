---
description: Cria um endpoint completo (model, view, controller, rota) test-first
argument-hint: <recurso> (ex.- user, order, "GET /orders/:id")
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# /new-endpoint — Endpoint completo, test-first

Recurso pedido: **$ARGUMENTS**

Se `$ARGUMENTS` estiver vazio, pergunte qual recurso e quais operações.

---

## Pré-requisito

Leia `docs/STACK.md`. Se estiver vazio, o projeto **não foi instanciado**:
pare e diga que é preciso rodar `/init-project` primeiro.

Leia também `docs/ARCHITECTURE.md` e `docs/CONVENTIONS.md`, e olhe um endpoint
já existente para seguir exatamente o mesmo padrão.

---

## Passo 1 — Definir o contrato antes de codar

Apresente e confirme comigo:

| Item | Definir |
| --- | --- |
| Método e caminho | ex.: `POST /users`, `GET /users/:id` |
| Entrada | body, params, query — campos, tipos, obrigatoriedade |
| Validação | regras por campo e a mensagem de erro |
| Saída (sucesso) | status + formato do corpo |
| Saídas de erro | 400 / 401 / 403 / 404 / 409 / 422 e quando cada um |
| Autenticação | precisa? qual papel? |
| Efeito colateral | o que persiste, o que dispara |
| Campos sensíveis | o que **nunca** pode aparecer na resposta |
| Paginação | se lista: formato do envelope |

O contrato vive em `packages/shared` — é ele que web e api compartilham.

> ❓ Ambiguidade aqui vira bug depois. Pergunte antes de escrever teste.

## Passo 2 — Ordem de construção

Sempre de dentro para fora, seguindo a direção de dependências:

```
1. contract  (packages/shared)
2. model     apps/api/src/models/<resource>.model.*
3. view      apps/api/src/views/<resource>.view.*
4. service   apps/api/src/services/<resource>.service.*   (só se cruza models)
5. controller apps/api/src/controllers/<resource>.controller.*
6. route     apps/api/src/routes/<resource>.routes.*
```

Recurso no **singular** no nome do arquivo, mesmo com URL no plural.

## Passo 3 — Ciclo por camada (🔴 → 🟢 → 🔵)

Para **cada** camada acima, na ordem, sem exceção:

1. **Red** — escreva o teste, rode, **cole a saída da falha**, confirme que
   falha pela asserção certa.
2. **Green** — implemente o mínimo, rode, confirme verde.
3. **Refactor** — limpe com a suíte verde.

### O que testar em cada camada

**Model** (unit)
- criação válida; validação de cada campo obrigatório
- invariantes de negócio e transições de estado inválidas
- consulta/persistência com o banco de teste

**View** (unit)
- os campos que devem aparecer, e o formato de datas/valores
- **os campos sensíveis que NÃO podem aparecer** (senha, hash, token) —
  este é o teste que evita o vazamento clássico
- envelope de lista/paginação

**Service** (unit, se existir)
- o caso de uso completo e cada caminho de erro
- bordas dubladas: rede, e-mail, relógio, aleatórios, storage

**Controller + Route** (integration)
- caminho feliz: status correto (`200`/`201`) e corpo no formato do contrato
- entrada inválida → `422`/`400` com a mensagem esperada
- sem token → `401`; sem permissão → `403`; inexistente → `404`
- conflito (ex.: e-mail duplicado) → `409`
- o efeito colateral realmente aconteceu no banco

## Passo 4 — Fronteiras MVC (verifique antes de fechar)

- [ ] Rota só mapeia URL → controller. Zero lógica, zero `if` de negócio.
- [ ] Controller ≤ ~30 linhas por ação; sem regra de negócio; sem SQL.
- [ ] Regra de negócio no model (se é da entidade) ou no service (se cruza).
- [ ] View sem lógica de negócio e sem consulta a banco.
- [ ] Model não importa controller, rota, view nem objeto de request.
- [ ] Service não conhece HTTP.
- [ ] Nenhuma camada lê variável de ambiente direto — só `config/`.

Em caso de dúvida, invoque o subagente `architecture-guard` sobre o diff.

## Passo 5 — Frontend (se o endpoint for consumido agora)

- O serviço em `apps/web/src/services/` é o **único** ponto que fala HTTP.
- Tipos vêm de `packages/shared` — não redeclare.
- Teste o serviço com a API dublada.
- Componentes e páginas nunca montam URL da API.

## Passo 6 — Verificação final

```
1. lint + format      → sem erros
2. suíte completa     → tudo verde
3. cobertura          → models/ e services/ ≥ 80%
```

Cole a saída real.

## Passo 7 — Documentação e commit

- [ ] `.env.example` atualizado, se surgiu variável nova
- [ ] Contrato documentado em `packages/shared`
- [ ] ADR, se o endpoint introduziu decisão arquitetural
- [ ] Docs de API atualizadas, se existirem

```
test(<resource>): add failing tests for <method> <path>
feat(<resource>): add <method> <path> endpoint
```

## Passo 8 — Relatório

- ✅ endpoint e contrato final
- ✅ arquivos por camada
- ✅ testes por camada e resultado da suíte
- ✅ checklist de fronteiras MVC
- ⚠️ o que ficou pendente

---

## Não faça

- ❌ Implementar antes do teste, em qualquer camada.
- ❌ Pular a demonstração do red.
- ❌ Colocar validação de negócio na rota.
- ❌ Devolver a entidade crua sem passar pela view (é assim que hash de senha
  vaza para o cliente).
- ❌ Duplicar tipos que já existem em `packages/shared`.
- ❌ Testar só o caminho feliz.
