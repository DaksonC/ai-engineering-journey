# AI SaaS Platform

Plataforma multi-tenant que oferece extração de dados e perguntas sobre documentos.

**Situação:** não iniciado. Este documento é a proposta de escopo. Entrega prevista até 02/01/2028, no [mês 12](../../ROADMAP.md#mês-12).

## Problema

Uma demonstração de IA não mostra isolamento, custo, disponibilidade nem operação. Este projeto trata dessas partes.

## Escopo mínimo

- Autenticação e isolamento por tenant
- Módulos de extração e de conhecimento, reaproveitados dos projetos anteriores
- Cotas e medição de uso
- Observabilidade, SLOs e deploy automatizado

## Fora do escopo

- Cobrança real
- Aplicativo móvel
- Agente de operações, salvo se houver folga no cronograma

## Arquitetura proposta

```mermaid
flowchart LR
    U[Usuário] --> A[API e autenticação]
    A --> Q[Cotas e uso]
    Q --> X[Extração]
    Q --> K[Conhecimento]
    X --> L[Gateway de LLM]
    K --> L
    K --> B[(PostgreSQL + pgvector)]
    A -.-> O[OpenTelemetry]
    L -.-> O
```

A arquitetura será confirmada em ADR antes da implementação.

## Critérios de entrega

- [ ] Aplicação acessível por URL pública ou vídeo de demonstração, se o custo impedir mantê-la no ar
- [ ] Fluxo completo com 2 tenants: cadastro, ingestão, pergunta com citação e consulta de uso
- [ ] SLOs definidos e medidos por pelo menos 7 dias: disponibilidade, latência p95 e custo por requisição
- [ ] Falha do provedor de LLM resulta em degradação controlada, com teste automatizado
- [ ] Todos os indicadores do PDI têm valor final registrado, inclusive os não atingidos
- [ ] [Padrão de qualidade](../README.md#padrão-de-qualidade) cumprido

## Execução

As instruções serão escritas junto com a implementação.
