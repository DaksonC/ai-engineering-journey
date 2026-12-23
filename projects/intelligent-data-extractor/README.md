# Intelligent Data Extractor

API que recebe documentos não estruturados e devolve dados validados por schema.

**Situação:** não iniciado. Este documento é a proposta de escopo. Entrega prevista até 04/04/2027, no [mês 03](../../ROADMAP.md#mês-03).

## Problema

Extrair dados de documentos à mão é lento, e um LLM sem validação devolve campos errados com aparência de corretos.

## Escopo mínimo

- Um tipo de documento, com texto como entrada
- Schema Pydantic com regras de negócio
- Resultado com indicação de campos ausentes ou incertos
- Script de avaliação por campo

## Fora do escopo

- OCR de imagens digitalizadas
- Interface web
- Vários tipos de documento

## Arquitetura proposta

```mermaid
flowchart LR
    A[Documento] --> B[Validação da entrada]
    B --> C[LLM com structured output]
    C --> D{Schema e regras}
    D -->|válido| E[Resultado]
    D -->|inválido| F[Nova tentativa limitada ou erro]
```

A arquitetura será confirmada em ADR antes da implementação.

## Critérios de entrega

- [ ] Acurácia por campo de pelo menos 90% no dataset de avaliação
- [ ] Cobertura de testes de pelo menos 80% nas camadas de domínio e aplicação
- [ ] `docker compose up` sobe a API a partir de um clone limpo, seguindo apenas o README
- [ ] README informa custo médio por documento, latência p50 e p95 e pelo menos 3 casos de falha
- [ ] [Padrão de qualidade](../README.md#padrão-de-qualidade) cumprido

## Execução

As instruções serão escritas junto com a implementação.
