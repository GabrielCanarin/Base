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
3. **Clean Architecture + MVC com fronteiras rígidas** (ver seção Arquitetura).
   Dependências apontam sempre para dentro: o domínio não conhece framework,
   banco, HTTP nem biblioteca externa.
4. **Código autoexplicativo, sem comentários.** Não escreva comentários. O
   nome da função, da variável e do teste deve dizer o que o código faz.
   Comentário só é aceitável quando explica um **porquê** não dedutível do
   código (workaround de bug de terceiro, exigência legal, decisão
   contraintuitiva) — e, nesses casos, prefira registrar num ADR. Nunca
   comente o óbvio, nunca deixe código comentado, nunca escreva comentário
   que repete o nome do método.
5. **Simplicidade acima de esperteza.** Escreva a solução mais simples que
   resolve o problema de hoje. Prefira código óbvio a código curto. Sem
   abstração especulativa, sem generalizar para requisito que ainda não
   existe, sem padrão de projeto que ninguém pediu. Funções pequenas, com uma
   responsabilidade, poucos parâmetros e pouco aninhamento — use retorno
   antecipado em vez de `if` encadeado. Se o código precisa de comentário
   para ser entendido, ele precisa de nomes melhores ou de ser quebrado em
   partes menores. Siga as boas práticas consolidadas (SOLID, DRY sem
   exageros, YAGNI, tratamento explícito de erro) e a convenção idiomática da
   linguagem escolhida.
6. **Docs em PT-BR, código em inglês.** Nomes de arquivos, variáveis, funções
   e mensagens de commit em inglês.
7. **Documentação viva.** Toda decisão arquitetural relevante vira um ADR em
   `docs/decisions/`. Se o código diverge da doc, atualize a doc no mesmo commit.
8. **Nunca commite segredos.** Variáveis sensíveis só em `.env` (ignorado);
   atualize `.env.example` com placeholders.

## Arquitetura (Clean Architecture aplicada com MVC no backend)

A regra que vale sobre todas as outras: **a dependência aponta para dentro.**
O núcleo (entidades e regras de negócio) não sabe que existe framework web,
banco de dados, ORM ou HTTP. Quem é detalhe de infraestrutura depende do
núcleo, nunca o contrário.

```
        detalhes (framework, HTTP, banco, UI)
                       │  depende de
                       ▼
        casos de uso (services)
                       │  depende de
                       ▼
        domínio (models: entidades + regras)
```

Consequências práticas:
- O domínio é testável sem subir servidor, sem banco e sem mock de framework.
- Trocar de framework web ou de ORM afeta as bordas, não as regras de negócio.
- Acesso a dados e integrações externas entram por uma interface definida pelo
  núcleo; a implementação concreta fica na borda e é injetada.
- Nada de importar objeto de request, sessão ou cliente HTTP dentro de model.
As camadas do MVC são a forma concreta desse desenho neste repositório:

- **Model**: entidades, acesso a dados e regras de negócio da entidade.
  Não conhece HTTP.
- **View**: serialização/formatação da resposta. Não contém lógica de negócio.
- **Controller**: recebe request, valida entrada, chama model/service, devolve
  via view. Máximo ~30 linhas por ação; se crescer, extraia para service.
- **Service**: lógica que envolve múltiplos models ou integrações externas.
- **Route**: apenas mapeamento URL → controller. Zero lógica.
- Dependências fluem em uma direção: routes → controllers → services → models.
  Um model NUNCA importa um controller.
- Frontend (`apps/web`) só fala com o backend via API, usando os contratos de
  `packages/shared`.

## Regras por tipo de arquivo
Cada tipo de arquivo tem uma regra própria em `.claude/rules/`, definindo onde
vive, como se chama, o que deve conter, o que NUNCA pode conter e o checklist
de pronto. **Leia a regra do tipo antes de criar ou alterar um arquivo daquele
tipo** — elas são o padrão de escrita deste repositório, não sugestão.

| Tipo | Regra | Tipo | Regra |
| --- | --- | --- | --- |
| Model | `.claude/rules/model.md` | Component | `.claude/rules/component.md` |
| View | `.claude/rules/view.md` | Page | `.claude/rules/page.md` |
| Service | `.claude/rules/service.md` | Web service | `.claude/rules/web-service.md` |
| Controller | `.claude/rules/controller.md` | Style | `.claude/rules/style.md` |
| Route | `.claude/rules/route.md` | Contract | `.claude/rules/contract.md` |
| Middleware | `.claude/rules/middleware.md` | Helper | `.claude/rules/helper.md` |
| Config | `.claude/rules/config.md` | Test | `.claude/rules/test.md` |
| Migration | `.claude/rules/migration.md` | Script | `.claude/rules/script.md` |

Índice e como criar uma regra nova: `.claude/rules/README.md`. Tipo de arquivo
que aparecer no projeto e não tiver regra precisa de uma antes de virar padrão.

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
- [ ] Fronteiras MVC respeitadas e dependências apontando para dentro
- [ ] Checklist da regra de cada tipo de arquivo tocado conferido
- [ ] Código sem comentários desnecessários, com nomes que dispensam explicação
- [ ] Solução simples: sem abstração especulativa, sem código morto
- [ ] Docs/ADRs atualizados
- [ ] `.env.example` atualizado se surgiram novas variáveis

## Instanciação de um novo projeto (/init-project)
Quando eu disser a linguagem/stack desejada:
1. Pesquise na web as versões estáveis atuais de: runtime da linguagem,
   framework web MVC, ORM/acesso a dados, framework de testes, linter,
   formatter e gerenciador do monorepo adequado à linguagem.
2. Me apresente a proposta de stack com versões e links ANTES de instalar,
   e aguarde minha aprovação.
3. Após aprovação: instale, configure lint + testes + scripts, crie um
   exemplo mínimo de cada camada MVC (com teste primeiro) provando que o
   pipeline red-green funciona.
4. Preencha `docs/STACK.md` e `docs/SETUP.md`.
5. Registre a escolha da stack como ADR 0001.

## Comandos disponíveis
- `/init-project <linguagem>` — instancia a base
- `/commit <NomeDaBranch>` — branch a partir da main, commit, PR e merge
- `/review` — checklist de revisão
- `/update-docs` — sincroniza documentação com o código
