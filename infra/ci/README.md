# infra/ci — Pipeline de integração contínua

Definição do pipeline executado a cada push e pull request.

**Ordem obrigatória — falha na primeira etapa que quebrar:**

```
lint  →  test  →  build
```

O que cada etapa faz:

| Etapa | Verifica |
| --- | --- |
| **lint** | formatação e regras estáticas, nos dois apps |
| **test** | suíte completa + cobertura mínima (80% em `models/` e `services/`) |
| **build** | api e web compilam/empacotam sem erro |

Regras:
- Pipeline vermelho **bloqueia o merge**. Sem exceção, sem "depois eu arrumo".
- A suíte roda contra o **banco de teste**, nunca o de desenvolvimento.
- Segredos vêm do gerenciador de segredos do provedor — nunca do repositório.
- Versões de ações/imagens fixadas e registradas em
  [`../../docs/STACK.md`](../../docs/STACK.md).

**Nunca vive aqui:** segredo, script de aplicação, configuração de Docker
local (vai em `../docker/`).

Vazio até a instanciação (`/init-project`), que define as ferramentas e o
provedor de CI.
