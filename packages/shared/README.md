# packages/shared — Contratos compartilhados

Fonte única de verdade do que cruza a fronteira HTTP entre
[`../../apps/api`](../../apps/api) e [`../../apps/web`](../../apps/web):
tipos/interfaces de request e response, schemas de validação e enums de
domínio.

Quando o contrato muda aqui, os dois lados quebram na verificação — que é
exatamente o ponto: melhor falhar no build que em produção.

**Nunca vive aqui:** import de `apps/api` ou `apps/web` (a dependência é só de
fora para dentro), acesso a banco, chamada de rede, regra de negócio, código
específico de framework.

Arquivos no padrão `<resource>.contract.*`. Cada contrato tem teste validando
que entrada válida passa e entrada inválida é rejeitada.

Vazio até a instanciação (`/init-project`), que define linguagem e biblioteca
de validação.
