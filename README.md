# AI Engineering Journey

Plano de 12 meses para evoluir de Software Engineer a AI Engineer, com estudo, experimentos, projetos e resultados versionados neste repositório.

**Situação:** planejamento concluído, execução a partir de 04/01/2027. Nenhum projeto foi implementado ainda. O estado atual está em [PROGRESS.md](PROGRESS.md).

## Objetivo profissional

Projetar, implementar, avaliar e operar aplicações baseadas em LLMs em produção: pipelines de IA, RAG, agentes e integrações com sistemas empresariais, com controle de qualidade, latência, custo e segurança.

O ponto de partida é a experiência em desenvolvimento backend e full-stack. O plano não cobre programação básica.

## Duração e carga horária

| Item | Valor |
| --- | --- |
| Período | 04/01/2027 a 02/01/2028 (52 semanas) |
| Dedicação | 6 a 8 horas por semana |
| Total | 312 a 416 horas |
| Gasto com APIs de LLM | R$ 0: modelos locais e camadas gratuitas ([ADR 0005](docs/decisions/0005-zero-api-budget.md)) |

## Competências em desenvolvimento

- **LLM Engineering:** prompts, structured outputs, function calling e testes.
- **RAG:** embeddings, chunking, pgvector, retrieval, reranking e avaliação.
- **Agentes:** tool calling, workflows, LangGraph, estado, memória e human-in-the-loop.
- **Produção:** avaliação, observabilidade, segurança, performance, custos e deploy.

A lista completa, com níveis e evidências exigidas, está no [PDI](PDI.md#competências-técnicas).

## Roadmap resumido

| Fase | Meses | Período | Horas | Projeto |
| --- | --- | --- | --- | --- |
| 1. Fundamentos e LLM Engineering | 1 a 3 | 04/01/2027 a 04/04/2027 | 78 a 104 | [Intelligent Data Extractor](projects/intelligent-data-extractor/README.md) |
| 2. RAG Engineering | 4 a 6 | 05/04/2027 a 04/07/2027 | 78 a 104 | [Intelligent Knowledge Assistant](projects/intelligent-knowledge-assistant/README.md) |
| 3. AI Agents | 7 a 9 | 05/07/2027 a 03/10/2027 | 78 a 104 | [AI Business Operations Agent](projects/business-operations-agent/README.md) |
| 4. AI Engineering em produção | 10 a 12 | 04/10/2027 a 02/01/2028 | 78 a 104 | [AI SaaS Platform](projects/ai-saas-platform/README.md) |

Objetivos, exercícios, entregas e critérios de cada mês estão no [ROADMAP](ROADMAP.md).

## Projetos

| Projeto | O que demonstra | Situação |
| --- | --- | --- |
| [Intelligent Data Extractor](projects/intelligent-data-extractor/README.md) | Extração de dados validados a partir de documentos | Não iniciado |
| [Intelligent Knowledge Assistant](projects/intelligent-knowledge-assistant/README.md) | RAG com citações, abstenção e avaliação | Não iniciado |
| [AI Business Operations Agent](projects/business-operations-agent/README.md) | Agente com aprovação humana e auditoria | Não iniciado |
| [AI SaaS Platform](projects/ai-saas-platform/README.md) | Plataforma multi-tenant de IA em produção | Não iniciado |

Todos seguem o mesmo [padrão de qualidade](projects/README.md).

## Indicadores de evolução

| Indicador | Meta em 12 meses | Atual |
| --- | --- | --- |
| Horas dedicadas | 312 a 416 | 0 |
| Meses concluídos | 12 | 0 |
| Projetos entregues | 4 | 0 |
| Competências com evidência | 37 | 0 |

As metas e fórmulas estão no [PDI](PDI.md#indicadores-de-desempenho). Os valores são atualizados no fechamento de cada mês.

## Estrutura

```text
docs/              arquitetura, decisões (ADRs), referências e revisões mensais
foundations/       Fase 1: Python para IA, LLMs e embeddings
rag-engineering/   Fase 2: busca, chunking, bancos vetoriais, retrieval e avaliação
ai-agents/         Fase 3: ferramentas, workflows, memória e orquestração
ai-production/     Fase 4: observabilidade, segurança, performance e deploy
projects/          os quatro projetos do portfólio
resources/         livros, cursos, documentação e artigos selecionados
```

As pastas de competência guardam experimentos pequenos. O que vira produto fica em `projects/`. O raciocínio está no [ADR 0001](docs/decisions/0001-repository-organization.md).

## Acompanhamento

- **Issues:** uma por mês, com tarefas e critérios de conclusão.
- **GitHub Projects:** quadro com Backlog, To Do, In Progress, Review e Done.
- **Revisões:** uma por mês em [docs/monthly-reviews](docs/monthly-reviews/README.md).

O fluxo de trabalho está em [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

[MIT](LICENSE)
