# Intelligent Knowledge Assistant

Assistente que responde perguntas sobre um conjunto de documentos, com citações.

**Situação:** não iniciado. Este documento é a proposta de escopo. Entrega prevista até 04/07/2027, no [mês 06](../../ROADMAP.md#mês-06).

## Problema

Buscar resposta em muitos documentos toma tempo, e um LLM sem fontes pode inventar informação.

## Escopo mínimo

- Ingestão de Markdown e PDF com texto
- Busca em PostgreSQL com pgvector
- Resposta com citação ou abstenção
- Avaliação de recuperação e de resposta

## Fora do escopo

- Edição de documentos
- Sincronização com serviços externos
- Fine-tuning

## Arquitetura proposta

```mermaid
flowchart LR
    A[Documentos] --> B[Chunking e embeddings]
    B --> C[(PostgreSQL + pgvector)]
    Q[Pergunta] --> D[Retrieval e reranking]
    C --> D
    D --> E{Contexto suficiente?}
    E -->|sim| F[Resposta com citações]
    E -->|não| G[Abstenção]
```

A arquitetura será confirmada em ADR antes da implementação.

## Critérios de entrega

- [ ] Recall@5 de pelo menos 85% nas perguntas com resposta no corpus
- [ ] Pelo menos 85% das respostas avaliadas são fiéis às fontes recuperadas
- [ ] O assistente se abstém em pelo menos 8 das 10 perguntas sem resposta no corpus
- [ ] Toda resposta com conteúdo factual traz citação do trecho de origem
- [ ] README informa custo por pergunta, latência p95 e pelo menos 3 casos de falha
- [ ] [Padrão de qualidade](../README.md#padrão-de-qualidade) cumprido

## Execução

As instruções serão escritas junto com a implementação.
