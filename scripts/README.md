# scripts — Utilitários do projeto

Scripts operacionais de apoio ao desenvolvimento: preparar ambiente, popular o
banco com dados de exemplo (seed), rodar migrations, gerar artefatos, tarefas
de manutenção pontuais.

São ferramentas para pessoas e para o CI — não fazem parte do runtime da
aplicação.

**Nunca vive aqui:** regra de negócio (vive em `models/`/`services/`; um script
pode *chamar* um service, nunca reimplementá-lo), segredo em texto plano,
código importado por `apps/api` ou `apps/web`.

Convenções:
- nome em inglês, descritivo do verbo: `seed-database`, `reset-test-db`;
- todo script começa com um cabeçalho de uma linha dizendo o que faz;
- script destrutivo (apaga dados) exige confirmação explícita e nunca roda
  contra produção por padrão;
- variáveis vêm do `.env`, nunca escritas no arquivo.

Vazio até a instanciação (`/init-project`), que define a linguagem e o
interpretador dos scripts.
