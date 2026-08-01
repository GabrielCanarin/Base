# ADRs — Architecture Decision Records

Aqui vivem os registros das **decisões arquiteturais** do projeto: o que foi
decidido, quando, por quê, e o que se abriu mão ao decidir.

O que motiva um ADR não é o tamanho da mudança, é a dificuldade de reverter.
Escolher o banco de dados, adotar um framework, definir a estratégia de
autenticação, mudar o formato dos contratos da API — tudo isso é ADR. Renomear
uma variável não é.

## Quando escrever um ADR

Escreva quando a decisão:

- é **difícil ou cara de reverter** (stack, banco, protocolo, deploy);
- **afeta múltiplas camadas** ou os dois apps do monorepo;
- introduz uma **dependência estrutural** (biblioteca central, serviço externo);
- **abre exceção** a uma regra deste repositório — e a exceção precisa ficar
  registrada com o motivo;
- foi **discutida** e a alternativa descartada ainda parece razoável a quem
  chegar depois. Este é o caso mais valioso: sem o ADR, alguém vai propor a
  mesma alternativa daqui a seis meses.

Não escreva ADR para: refatoração local, escolha de nome, ajuste de formatação
ou correção de bug.

## Como escrever

1. Copie `0000-template.md` para `NNNN-titulo-em-kebab-case.md`.
2. Numere sequencialmente a partir de `0001`, sem reaproveitar números.
   O `0001` é sempre a escolha da stack, criada por `/init-project`.
3. Título curto e descritivo, **em inglês** no nome do arquivo (é nome de
   arquivo); **conteúdo em português**.
4. Preencha todas as seções. A seção de **alternativas consideradas** é a que
   dá valor ao documento — um ADR sem alternativas é só um anúncio.
5. Commite o ADR **junto** com a mudança que ele descreve
   (`docs(decisions): ...` ou dentro do commit da feature).

```
docs/decisions/
├── README.md
├── 0000-template.md
├── 0001-choose-typescript-stack.md
├── 0002-use-jwt-for-authentication.md
└── 0003-paginate-api-responses-with-envelope.md
```

## Status

| Status | Significado |
| --- | --- |
| **Proposto** | em discussão, ainda não vale |
| **Aceito** | em vigor — é o estado normal de um ADR |
| **Substituído** | trocado por outro; aponte o número do novo |
| **Descontinuado** | não se aplica mais, e nada tomou o lugar |

## Regras

- **ADR não se apaga e não se reescreve.** Decisão que mudou vira um ADR novo,
  e o antigo passa a `Substituído por ADR-NNNN`. O histórico é o produto.
- Um ADR por decisão. Dois assuntos no mesmo arquivo tornam impossível
  substituir só um deles depois.
- Escreva para quem chega daqui a um ano sem contexto nenhum.
- Se o código diverge de um ADR aceito, ou o código está errado, ou falta um
  ADR novo. Resolva — não deixe a divergência silenciosa.
