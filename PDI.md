# Plano de Desenvolvimento Individual

Período: 04/01/2027 a 02/01/2028 · 6 a 8 horas por semana · 312 a 416 horas

## Objetivo principal

Tornar-me um AI Engineer capaz de:

- projetar aplicações baseadas em LLMs e desenvolver pipelines de IA;
- implementar RAG, agentes inteligentes e workflows;
- integrar modelos de IA com sistemas empresariais;
- avaliar a qualidade e a confiabilidade de aplicações de IA;
- construir soluções escaláveis e observáveis, com latência, custo e segurança sob controle;
- implantar aplicações de IA em produção.

## Ponto de partida

Experiência em desenvolvimento backend e full-stack com:

- JavaScript, TypeScript, Node.js e NestJS; Go; Python, FastAPI e Django; React e Next.js;
- APIs REST, microsserviços, Clean Architecture, mensageria e sistemas distribuídos;
- bancos relacionais e NoSQL, Docker e infraestrutura.

O nível inicial em cada competência de IA **ainda não foi avaliado**. A autoavaliação é a primeira tarefa do plano e deve ser registrada em [PROGRESS.md](PROGRESS.md#competências).

## Competências técnicas

Escala usada na autoavaliação:

| Nível | Significado | Evidência mínima |
| --- | --- | --- |
| 0 | Sem prática | Nenhuma |
| 1 | Entendo o conceito | Nota escrita com exemplo próprio |
| 2 | Aplico em experimento | Experimento reproduzível com resultado medido |
| 3 | Aplico em projeto | Uso em um projeto, com testes e documentação |
| 4 | Decido e ensino | ADR com alternativas medidas e explicação pública |

Meta: nível 3 em todas as competências até o fim do plano.

| Competência | Fase | Mês | Meta |
| --- | --- | --- | --- |
| Python para Engenharia de IA | 1 | 01 | 3 |
| FastAPI e Pydantic | 1 | 01 | 3 |
| Fundamentos de LLMs | 1 | 01 | 3 |
| Tokens e context windows | 1 | 01 | 3 |
| Prompt Engineering | 1 | 02 | 3 |
| Structured Outputs | 1 | 02 | 3 |
| Function Calling | 1 | 02 | 3 |
| Integração com APIs de modelos | 1 | 02 | 3 |
| Testes automatizados | 1 | 02 | 3 |
| Embeddings | 2 | 04 | 3 |
| Busca semântica | 2 | 04 | 3 |
| Vector Databases | 2 | 04 | 3 |
| PostgreSQL e pgvector | 2 | 04 | 3 |
| Chunking | 2 | 05 | 3 |
| Retrieval | 2 | 05 | 3 |
| Reranking | 2 | 05 | 3 |
| Context Engineering | 2 | 05 | 3 |
| Avaliação de respostas | 2 | 05 | 3 |
| Tool Calling | 3 | 07 | 3 |
| AI Agents | 3 | 07 | 3 |
| LangGraph | 3 | 07 | 3 |
| Workflows | 3 | 07 | 3 |
| State Management | 3 | 08 | 3 |
| Memória | 3 | 08 | 3 |
| Integração com APIs | 3 | 08 | 3 |
| Human-in-the-loop | 3 | 08 | 3 |
| Segurança e controle de execução | 3 | 08 | 3 |
| LLM Evaluation | 4 | 10 | 3 |
| Observabilidade | 4 | 10 | 3 |
| OpenTelemetry | 4 | 10 | 3 |
| LangSmith | 4 | 10 | 3 |
| Segurança de aplicações de IA | 4 | 11 | 3 |
| Performance | 4 | 11 | 3 |
| Otimização de custos | 4 | 11 | 3 |
| Docker para aplicações de IA | 4 | 11 | 3 |
| Cloud Deployment | 4 | 11 | 3 |
| Arquitetura de aplicações inteligentes | 4 | 12 | 3 |

Docker faz parte do ponto de partida. No plano, a competência trata do uso em aplicações de IA: imagens, dependências pesadas, segredos e operação.

## Metas

### Curto prazo: até 04/04/2027

- Entregar o Intelligent Data Extractor com pelo menos 90% de acurácia por campo.
- Ter CI ativo com lint, tipos e testes.
- Medir tokens, custo de referência e latência em toda chamada a LLM.

### Médio prazo: até 03/10/2027

- Entregar o Intelligent Knowledge Assistant com recall@5 de pelo menos 85%.
- Entregar o AI Business Operations Agent com pelo menos 80% de sucesso em 30 tarefas.
- Registrar em ADRs as escolhas de banco vetorial, retrieval e orquestração.

### Longo prazo: até 02/01/2028

- Implantar o AI SaaS Platform com SLOs medidos.
- Ter os quatro projetos documentados e reproduzíveis.
- Publicar a retrospectiva dos 12 meses com resultados atingidos e não atingidos.

## Atividades de desenvolvimento

Distribuição sugerida para uma semana de 7 horas:

| Atividade | Horas | Resultado |
| --- | --- | --- |
| Estudo dirigido em fonte oficial | 2 | Nota curta |
| Exercício, experimento ou projeto | 4 | Código e medição |
| Documentação e revisão | 1 | Commit, issue e progresso atualizados |

Nos meses de projeto (3, 6, 9 e 12), a maior parte do estudo cede lugar à implementação.

## Resultados esperados

- Quatro projetos executáveis a partir de um clone limpo, com avaliação e casos de falha documentados.
- Experimentos comparáveis, com dados, parâmetros e conclusões.
- Histórico de decisões técnicas e doze revisões mensais.

## Indicadores de desempenho

| Indicador | Como medir | Meta | Frequência |
| --- | --- | --- | --- |
| Horas dedicadas | Soma das horas registradas | 312 a 416 | Mensal |
| Consistência | Semanas com pelo menos 6 horas ÷ semanas decorridas | ≥ 80% | Mensal |
| Critérios cumpridos | Critérios atendidos ÷ critérios previstos no mês | ≥ 80% | Mensal |
| Competências com evidência | Competências no nível 3 ou acima | 37 | Trimestral |
| Projetos entregues | Projetos que cumprem todos os critérios obrigatórios | 4 | Trimestral |
| Cobertura de testes | Cobertura nas camadas de domínio e aplicação | ≥ 80% | Por projeto |
| Qualidade de IA | Métrica principal definida no roadmap | Meta do projeto | Por projeto |
| Gasto com APIs | Valor pago a provedores de LLM | R$ 0 | Mensal |

As metas numéricas são hipóteses de planejamento. Se a linha de base mostrar que uma meta é inadequada, ela deve ser alterada com justificativa no [CHANGELOG](CHANGELOG.md), nunca ajustada em silêncio.

## Riscos e respostas

| Risco | Sinal | Resposta |
| --- | --- | --- |
| Falta de tempo | Duas semanas seguidas abaixo de 6 horas | Cortar conteúdo opcional e manter exercícios e entregas |
| Escopo excessivo nos projetos | Primeira metade do mês sem fluxo ponta a ponta | Reduzir ao escopo mínimo do README do projeto |
| Ferramentas mudarem | API ou biblioteca descontinuada | Isolar o fornecedor atrás de uma interface e registrar ADR |
| Cobrança de API | Cadastro de cartão exigido ou cota gratuita esgotada | Voltar ao modelo local; não ativar cobrança |
| Modelo local limitado | Meta de qualidade não atingida após ajustes de prompt e contexto | Comparar com camada gratuita e, se preciso, rever a meta com justificativa |

## Regra de atraso

Um mês é concluído quando pelo menos 80% dos critérios são atendidos. O que faltar vira uma issue própria no Backlog. Se dois meses seguidos ficarem abaixo de 80%, o próximo mês começa com replanejamento, não com conteúdo novo.

Os projetos têm regra mais rígida: só contam como entregues com todos os critérios atendidos.
