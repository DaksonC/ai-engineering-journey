# Arquitetura

## Como o repositório se organiza

```mermaid
flowchart LR
    R[ROADMAP] --> I[Issue do mês]
    I --> E[Experimentos nas pastas de competência]
    E --> D[ADRs]
    E --> P[Projetos]
    D --> P
    P --> V[Revisão mensal]
    V --> G[PROGRESS e tag]
```

## Documentos previstos

| Documento | Mês |
| --- | --- |
| Modelo de ameaças do AI Business Operations Agent | 08 |
| Escopo e arquitetura do AI SaaS Platform | 10 |

A arquitetura específica de cada projeto fica no README do próprio projeto. Esta pasta recebe o que envolve mais de um projeto ou exige documento próprio.
