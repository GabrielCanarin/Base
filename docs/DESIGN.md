# Documento de Design do Produto

> ⚠️ **Preenchido no início do projeto**, antes de escrever código.
> Enquanto este documento estiver vazio, a IA não tem contexto de produto —
> apenas de arquitetura. Preencha-o antes ou logo depois de `/init-project`.
>
> Este é o documento do **produto**: o que o sistema faz e para quem.
> As decisões **técnicas** vivem em [`ARCHITECTURE.md`](ARCHITECTURE.md) e nos
> ADRs em [`decisions/`](decisions/).

## 1. Problema

Que dor existe hoje? Quem sente essa dor? Como ela é resolvida atualmente (na
mão, numa planilha, num concorrente) e por que isso não basta?

_A preencher._

## 2. Usuários

| Perfil | Quem é | O que precisa fazer |
| --- | --- | --- |
| | | |

## 3. Objetivo

Uma frase: o que o sistema entrega. Se não couber em uma frase, o escopo ainda
não está claro.

_A preencher._

### Métricas de sucesso

Como saber se funcionou. Preferir números observáveis a impressões.

- _A preencher._

## 4. Escopo

### Faz parte

- _A preencher._

### **Não** faz parte

Tão importante quanto a lista acima — é o que impede o projeto de inchar.

- _A preencher._

## 5. Funcionalidades

Uma linha por funcionalidade, ordenadas por prioridade. Cada uma vira uma ou
mais features, implementadas pelo ciclo TDD descrito no `CLAUDE.md`.

| # | Funcionalidade | Usuário | Prioridade |
| --- | --- | --- | --- |
| 1 | | | must / should / could |

## 6. Fluxos principais

Os caminhos que o usuário percorre. Descreva em passos, não em telas.

### Fluxo 1: _nome_

1. _A preencher._

## 7. Modelo de domínio

As entidades do sistema e como se relacionam. Este é o insumo direto para a
camada `models/` descrita em [`ARCHITECTURE.md`](ARCHITECTURE.md).

| Entidade | O que representa | Campos principais | Relações |
| --- | --- | --- | --- |
| | | | |

### Regras de negócio

Invariantes que o sistema **precisa** garantir. Cada uma destas vira um teste
unitário de model ou service.

- _Ex.: um pedido cancelado não pode ser pago._

## 8. Requisitos não funcionais

| Aspecto | Requisito |
| --- | --- |
| Autenticação | |
| Autorização / papéis | |
| Volume esperado | |
| Tempo de resposta aceitável | |
| Disponibilidade | |
| Dados sensíveis / LGPD | |
| Idiomas / i18n | |
| Acessibilidade | |

## 9. Integrações externas

Sistemas de terceiros dos quais o produto depende. Cada um vira um service com
borda dublada nos testes.

| Serviço | Para quê | Crítico? |
| --- | --- | --- |
| | | |

## 10. Riscos e questões em aberto

O que ainda não se sabe e pode mudar o desenho. Questão em aberto que vira
decisão deve virar um ADR.

| Questão / risco | Impacto | Status |
| --- | --- | --- |
| | | aberto / resolvido (ADR nnnn) |
