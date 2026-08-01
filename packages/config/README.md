# packages/config — Configurações compartilhadas

Configurações de ferramentas usadas pelos dois apps: linter, formatter, runner
de testes, cobertura e opções de compilação/build. Uma definição só, herdada
por `apps/api` e `apps/web`.

Existe para evitar a divergência clássica: regra de lint diferente em cada app,
até que o CI passe num e falhe no outro.

**Nunca vive aqui:** código de aplicação, contratos de API (vão em
`packages/shared`), segredo ou valor de ambiente, configuração de infra
(vai em `infra/`).

A configuração de cobertura registrada aqui deve refletir os mínimos de
[`../../docs/TESTING.md`](../../docs/TESTING.md): 80% em `models/` e `services/`.

Vazio até a instanciação (`/init-project`), que escolhe as ferramentas e
registra as versões em [`../../docs/STACK.md`](../../docs/STACK.md).
