# apps/api — Backend MVC

Backend do sistema: dono das regras de negócio e do acesso ao banco. Aplica
Clean Architecture com MVC — dependências apontam para dentro, o domínio não
conhece framework nem HTTP. Detalhes em [`../../docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md).

```
src/
├── models/       Entidade, invariantes e persistência. Não conhece HTTP.
├── views/        Serialização da resposta. Sem regra de negócio.
├── controllers/  Valida entrada, orquestra, traduz para HTTP. Máx. ~30 linhas.
├── routes/       URL → controller. Zero lógica.
├── services/     Casos de uso que cruzam models ou integram externos.
├── middlewares/  Auth, logging, erro, CORS — transversal, não de domínio.
└── config/       Leitura e validação de env; clientes de infraestrutura.
```

**Direção obrigatória:** `routes → controllers → services → models`. Um model
nunca importa controller, rota, view ou objeto de request.

**Nunca vive aqui:** código de frontend, tipos de contrato duplicados (vêm de
`packages/shared`), leitura de env fora de `config/`, regra de negócio em
rota/controller/view, segredo em código.

Testes unit e integration ficam **ao lado** do arquivo testado
(`user.model.test.*`). Ver [`../../docs/TESTING.md`](../../docs/TESTING.md).

Pastas vazias até a instanciação (`/init-project`), que define linguagem,
framework e extensões.
