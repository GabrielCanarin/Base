# infra/docker — Containerização

Dockerfiles e composições para rodar o projeto e suas dependências: imagem da
API, imagem da web, banco de dados, cache e qualquer serviço de apoio do
ambiente local.

O objetivo é que um clone novo suba o ambiente com um comando, sem instalar
banco na máquina.

**Nunca vive aqui:** segredo ou credencial (vêm de `.env`, que é ignorado),
código de aplicação, configuração de CI (vai em `../ci/`), dados de produção.

Convenções esperadas:
- serviço de banco de **teste** separado do de desenvolvimento;
- imagens fixadas em versão exata, verificada na doc oficial e registrada em
  [`../../docs/STACK.md`](../../docs/STACK.md);
- variáveis lidas do `.env`, nunca escritas no compose.

Vazio até a instanciação (`/init-project`), que define a stack e se
containerização faz parte do projeto.
