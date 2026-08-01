# apps/web — Frontend

Interface do sistema. Fala com o backend **somente** pela API HTTP, usando os
contratos de [`../../packages/shared`](../../packages/shared).

```
src/
├── components/  Peças de UI reutilizáveis. Não conhecem rotas da API.
├── pages/       Composição de componentes por tela/rota.
├── services/    Único ponto que faz chamadas HTTP à API.
└── styles/      Tokens, temas e estilos globais.
```

**Regra central:** apenas `services/` faz rede. Componentes e páginas recebem
dados por props ou estado — nunca montam URL da API.

**Nunca vive aqui:** acesso direto a banco, regra de negócio do domínio
(duplicá-la garante divergência), tipos de contrato redeclarados em vez de
importados de `packages/shared`, segredo de servidor.

Testes ficam ao lado do arquivo testado, com a API dublada. Fluxos críticos
ponta a ponta vão para [`../../tests/e2e/`](../../tests/e2e/).

Pastas vazias até a instanciação (`/init-project`), que define framework,
bundler e extensões.
