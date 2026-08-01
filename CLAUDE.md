# CLAUDE.md — Guia da IA para este repositório

## O que é este repositório
Template base agnóstico de linguagem para sistemas web fullstack em monorepo.
Enquanto `docs/STACK.md` estiver vazio, o projeto ainda NÃO foi instanciado:
sua única ação permitida é rodar o fluxo de `/init-project`.

## Regras absolutas (nunca viole)
1. **Test-first sempre.** Nenhuma linha de código de produção sem um teste
   falhando escrito antes. Fluxo: escrever teste → rodar e ver falhar (red) →
   implementar o mínimo para passar (green) → refatorar → rodar tudo de novo.
   Se eu pedir código sem teste, me lembre da regra e escreva o teste primeiro.
2. **Versões sempre atuais.** Antes de instalar QUALQUER ferramenta, framework
   ou dependência, pesquise na web a versão estável mais recente e a forma de
   instalação atual da documentação oficial. Nunca confie na sua memória de
   treino para versões. Registre em `docs/STACK.md`: nome, versão, data da
   verificação e link da doc oficial.
3. **Clean Architecture + MVC com fronteiras rígidas.** A dependência aponta
   sempre para dentro: `routes → controllers → services → models`. O domínio
   não conhece framework, HTTP, banco nem SDK externo. Desenho completo em
   `docs/ARCHITECTURE.md`.
4. **Código autoexplicativo; comentário só onde agrega.** São três categorias,
   e só duas são permitidas:
   - **Cabeçalho de arquivo** — permitido e, nos tipos que a regra exige,
     obrigatório: 1 a 3 linhas no topo dizendo o que o arquivo é e para que
     serve. É o que orienta quem abre o arquivo pela primeira vez.
   - **Comentário de porquê** — permitido quando o motivo não é dedutível do
     código: workaround de bug de terceiro (com link), exigência legal,
     decisão contraintuitiva. Se for decisão de peso, o lugar é um ADR.
   - **Comentário que repete o código** — proibido, sempre. Assim como deixar
     código comentado "para depois".

   Detalhe e exemplos em `docs/CONVENTIONS.md`.
5. **Simplicidade acima de esperteza.** A solução mais simples que resolve o
   problema de hoje. Sem abstração especulativa, sem generalizar para
   requisito que ainda não existe, sem padrão de projeto que ninguém pediu.
   Funções pequenas, com uma responsabilidade e pouco aninhamento — retorno
   antecipado em vez de `if` encadeado. Se o código só é compreensível com
   comentário explicando *o quê*, o problema é o código: renomeie ou quebre em
   partes menores. Vale SOLID, YAGNI, DRY sem exageros e tratamento explícito
   de erro.
6. **Docs em PT-BR, código em inglês.** Nomes de arquivos, variáveis, funções,
   comentários e mensagens de commit em inglês.
7. **Documentação viva.** Toda decisão arquitetural relevante vira um ADR em
   `docs/decisions/`. Se o código diverge da doc, atualize a doc no mesmo commit.
8. **Nunca commite segredos.** Variáveis sensíveis só em `.env` (ignorado);
   atualize `.env.example` com placeholders.

## Camadas, em uma linha cada
- **Model**: entidade, invariantes e persistência. Não conhece HTTP.
- **View**: serialização da resposta. Sem regra de negócio.
- **Controller**: valida entrada, orquestra, traduz para HTTP. Máx. ~30 linhas
  por ação; se crescer, extraia para service.
- **Service**: caso de uso que cruza models ou integra sistema externo. Não
  conhece HTTP.
- **Route**: mapeia URL → controller. Zero lógica.
- **Frontend**: só fala com a API por `apps/web/src/services/`, usando os
  contratos de `packages/shared`.

O porquê das fronteiras, o fluxo completo e os casos que geram dúvida estão em
`docs/ARCHITECTURE.md` — leia antes de decidir onde um código novo mora.

## Regras por tipo de arquivo
Cada tipo de arquivo tem uma regra em `.claude/rules/`: onde vive, como se
chama, estrutura, o que NUNCA pode conter, testes obrigatórios e checklist.
**Leia a regra do tipo antes de criar ou alterar um arquivo daquele tipo.**

Caminhos abaixo são relativos a `.claude/`:

| Tipo | Regra | Tipo | Regra |
| --- | --- | --- | --- |
| Model | `rules/model.md` | Component | `rules/component.md` |
| View | `rules/view.md` | Page | `rules/page.md` |
| Service | `rules/service.md` | Web service | `rules/web-service.md` |
| Controller | `rules/controller.md` | Style | `rules/style.md` |
| Route | `rules/route.md` | Contract | `rules/contract.md` |
| Middleware | `rules/middleware.md` | Helper | `rules/helper.md` |
| Config | `rules/config.md` | Test | `rules/test.md` |
| Migration | `rules/migration.md` | Script | `rules/script.md` |

Índice, checklist universal e como criar uma regra nova:
`.claude/rules/README.md`. Tipo de arquivo que aparecer no projeto e não tiver
regra precisa de uma antes de virar padrão.

## Fluxo de trabalho para qualquer feature
1. Entender o pedido; se ambíguo, perguntar antes de codar.
2. Se a decisão for arquitetural, criar/atualizar ADR.
3. Ler a regra de cada tipo de arquivo que a feature vai tocar.
4. Escrever os testes (unit no mínimo; integration se envolve rota/banco).
5. Rodar os testes e confirmar que falham pelo motivo certo.
6. Implementar o mínimo para passar.
7. Refatorar com os testes verdes.
8. Rodar lint + suíte completa antes de considerar pronto.
9. Conferir o checklist da regra de cada tipo de arquivo tocado.
10. Atualizar docs afetadas.

## Definition of Done
- [ ] Testes escritos antes e todos passando
- [ ] Lint/format sem erros
- [ ] Fronteiras respeitadas e dependências apontando para dentro
- [ ] Checklist da regra de cada tipo de arquivo tocado conferido
- [ ] Cabeçalho de arquivo onde a regra exige; nenhum comentário repetindo código
- [ ] Solução simples: sem abstração especulativa, sem código morto
- [ ] Docs/ADRs atualizados
- [ ] `.env.example` atualizado se surgiram novas variáveis

## Comandos disponíveis
- `/init-project <linguagem>` — instancia a base: pesquisa versões, propõe a
  stack, espera aprovação, instala e prova o ciclo red-green
- `/commit <NomeDaBranch>` — branch a partir da main, commit, PR e merge
- `/review` — checklist de revisão
- `/update-docs` — sincroniza documentação com o código

O fluxo detalhado de cada um está no arquivo do comando, em
`.claude/commands/`.
