---
description: Sincroniza a documentação com o estado real do código
argument-hint: [área a sincronizar] (opcional)
allowed-tools: Read, Write, Edit, Glob, Grep, WebSearch, WebFetch, Bash
---

# /update-docs — Sincronizar documentação com o código

Escopo: **$ARGUMENTS** (se vazio, verifique toda a documentação).

Doc que diverge do código é pior que doc ausente: ela mente com confiança.
Este comando encontra e corrige as divergências.

---

## Passo 1 — Levantar o estado real

- Estrutura de pastas e arquivos por camada
- Dependências realmente instaladas e suas versões (arquivo de lock/manifesto)
- Scripts que existem de fato
- Variáveis de ambiente lidas pelo código (busque em `config/` e no restante)
- Endpoints existentes
- Commits recentes (`git log`) — o que mudou desde a última atualização de doc

## Passo 2 — Comparar doc por doc

### `docs/STACK.md`
- [ ] Toda dependência instalada está na tabela
- [ ] Versões batem com o que está instalado de verdade
- [ ] Nenhuma entrada fantasma (removida do projeto mas ainda listada)
- [ ] Tabela de scripts reflete os comandos que existem
- [ ] Se houver dependência sem versão registrada, **pesquise na web** a versão
      da doc oficial e registre com a data de hoje

### `docs/SETUP.md`
- [ ] Pré-requisitos e versões mínimas corretos
- [ ] Passo a passo funciona numa máquina limpa
- [ ] Comandos do dia a dia existem e estão corretos
- [ ] Problemas comuns refletem os erros que realmente aparecem

### `docs/ARCHITECTURE.md`
- [ ] Camadas descritas existem no código
- [ ] Fluxo de request bate com as rotas reais
- [ ] Regra de direção de dependências ainda é verdade no código
- [ ] Se o código divergiu: ou o código está errado (aponte), ou falta um ADR

### `docs/CONVENTIONS.md`
- [ ] Padrão de nomes documentado é o que o código usa
- [ ] Convenções específicas da linguagem registradas
- [ ] Se o time passou a fazer diferente e o novo jeito é melhor: atualize a
      doc. Se o jeito antigo é melhor: aponte o código como inconsistente

### `docs/TESTING.md`
- [ ] Localização dos testes bate com a realidade
- [ ] Limites de cobertura documentados são os configurados na ferramenta

### `docs/DESIGN.md`
- [ ] Funcionalidades entregues estão refletidas
- [ ] Modelo de domínio bate com os models existentes
- [ ] Itens fora de escopo continuam fora

### `docs/decisions/`
- [ ] Decisão arquitetural tomada e não registrada → crie o ADR agora
- [ ] ADR contrariado pelo código → ou substitua por um ADR novo (o antigo vira
      `Substituído por ADR-NNNN`), ou aponte o código como divergente
- [ ] Numeração sequencial e sem lacuna

### `.env.example`
- [ ] Toda variável lida pelo código aparece aqui, com placeholder e comentário
- [ ] Nenhuma variável obsoleta
- [ ] **Nenhum valor real** — só placeholder

### `.claude/rules/`
- [ ] Existe regra para **todo** tipo de arquivo presente no projeto — tipo
      novo sem regra (job, worker, resolver, store) precisa de uma
- [ ] Extensões e sufixos de teste nos cabeçalhos são os reais da stack
- [ ] Nenhuma regra descreve caminho ou camada que não existe mais
- [ ] Regra e código não se contradizem — se o código passou a fazer diferente
      e o novo jeito é melhor, atualize a regra; se não, aponte o código
- [ ] `README.md` da pasta lista todas as regras existentes

### READMEs de pasta
- [ ] Descrevem o que realmente vive ali
- [ ] Placeholders de instanciação já foram substituídos pelo conteúdo real
- [ ] Continuam curtos (5–15 linhas)

### `CLAUDE.md` e `README.md`
- [ ] Comandos listados existem em `.claude/commands/`
- [ ] Instruções de instanciação/uso continuam válidas

## Passo 3 — Corrigir

Ao corrigir:
- **Doc em português, exemplos de código em inglês** — sempre.
- Atualize o texto, não empilhe avisos de "desatualizado".
- Divergência que revela decisão não registrada → crie o ADR.
- Divergência em que o **código** está errado → não maquie a doc: reporte o
  problema e proponha a correção do código.

## Passo 4 — Commit

```
docs(<escopo>): sync <documento> with current implementation
docs(decisions): add ADR NNNN for <decisão já em vigor>
```

## Passo 5 — Relatório

- 📝 documentos atualizados e o que mudou em cada um
- 🆕 ADRs criados
- ⚠️ divergências em que o **código** parece errado (não corrigidas aqui)
- ✅ documentos já em dia

---

## Não faça

- ❌ Reescrever ADR existente para "encaixar" no código — decisão nova é ADR novo.
- ❌ Documentar comportamento que você não confirmou no código.
- ❌ Inventar versão de dependência sem verificar.
- ❌ Colocar valor real de segredo no `.env.example`.
- ❌ Inchar README de pasta — 5 a 15 linhas.
