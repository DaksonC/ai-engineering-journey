# AI Business Operations Agent

Agente que executa um processo de negócio simulado usando ferramentas, com aprovação humana.

**Situação:** não iniciado. Este documento é a proposta de escopo. Entrega prevista até 03/10/2027, no [mês 09](../../ROADMAP.md#mês-09).

## Problema

Processos com vários sistemas exigem decisões e ações. Automatizá-los com um LLM só é aceitável com limites, aprovação e auditoria.

## Escopo mínimo

- Um processo, a definir no mês 07
- De 4 a 6 ferramentas sobre APIs simuladas
- Aprovação humana para toda escrita
- Retomada após falha e trilha de auditoria

## Fora do escopo

- Integração com sistemas reais
- Vários agentes cooperando
- Ações sem aprovação

## Arquitetura proposta

```mermaid
flowchart LR
    A[Solicitação] --> B[Agente em LangGraph]
    B --> C{Tipo de ação}
    C -->|leitura| D[API simulada]
    C -->|escrita| E[Aprovação humana]
    E -->|aprovada| D
    E -->|rejeitada| B
    D --> B
    B --> F[Resultado e auditoria]
```

A arquitetura será confirmada em ADR antes da implementação.

## Critérios de entrega

- [ ] Pelo menos 80% de sucesso em 30 tarefas com resultado esperado definido
- [ ] Nenhuma ação de escrita sem aprovação nas 30 tarefas
- [ ] Cada execução pode ser reconstruída pela trilha de auditoria
- [ ] README informa custo e número de passos por tarefa, latência p95 e pelo menos 3 casos de falha
- [ ] [Padrão de qualidade](../README.md#padrão-de-qualidade) cumprido

## Execução

As instruções serão escritas junto com a implementação.
