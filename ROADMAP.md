# Roadmap de 12 meses

Período: 04/01/2027 a 02/01/2028 · 52 semanas · 312 a 416 horas

Os meses do plano seguem blocos de 4, 4 e 5 semanas por fase. A semana extra fica no mês do projeto, e cada fase soma 78 a 104 horas. As datas supõem início em 04/01/2027; se o início mudar, desloque todas elas juntas.

Um mês é concluído com pelo menos 80% dos critérios atendidos, conforme a [regra de atraso](PDI.md#regra-de-atraso). Um projeto exige todos.

## Cronograma

| Mês | Período | Semanas | Horas | Tema |
| --- | --- | --- | --- | --- |
| [01](#mês-01) | 04/01/2027 a 31/01/2027 | 4 | 24 a 32 | Python para IA, FastAPI e fundamentos de LLMs |
| [02](#mês-02) | 01/02/2027 a 28/02/2027 | 4 | 24 a 32 | Prompt Engineering, Structured Outputs e Function Calling |
| [03](#mês-03) | 01/03/2027 a 04/04/2027 | 5 | 30 a 40 | Projeto: Intelligent Data Extractor |
| [04](#mês-04) | 05/04/2027 a 02/05/2027 | 4 | 24 a 32 | Embeddings, busca semântica e pgvector |
| [05](#mês-05) | 03/05/2027 a 30/05/2027 | 4 | 24 a 32 | Chunking, retrieval avançado e avaliação de RAG |
| [06](#mês-06) | 31/05/2027 a 04/07/2027 | 5 | 30 a 40 | Projeto: Intelligent Knowledge Assistant |
| [07](#mês-07) | 05/07/2027 a 01/08/2027 | 4 | 24 a 32 | Tool Calling, workflows e LangGraph |
| [08](#mês-08) | 02/08/2027 a 29/08/2027 | 4 | 24 a 32 | Estado, memória, human-in-the-loop e segurança de agentes |
| [09](#mês-09) | 30/08/2027 a 03/10/2027 | 5 | 30 a 40 | Projeto: AI Business Operations Agent |
| [10](#mês-10) | 04/10/2027 a 31/10/2027 | 4 | 24 a 32 | LLM Evaluation e observabilidade |
| [11](#mês-11) | 01/11/2027 a 28/11/2027 | 4 | 24 a 32 | Segurança, performance, custos e deploy |
| [12](#mês-12) | 29/11/2027 a 02/01/2028 | 5 | 30 a 40 | Projeto final: AI SaaS Platform |
| **Total** | | **52** | **312 a 416** | |

## Fase 1: Fundamentos e LLM Engineering

Projeto da fase: [Intelligent Data Extractor](projects/intelligent-data-extractor/README.md)

### Mês 01

**Python para IA, FastAPI e fundamentos de LLMs** · 04/01/2027 a 31/01/2027 · 24 a 32 horas

**Objetivo:** Adaptar a base de backend ao ecossistema Python de IA e entender o que acontece em uma chamada a um LLM.

**Conteúdo técnico**

- Tipagem moderna, `asyncio`, `Protocol`, gerenciamento de projeto com `uv`
- FastAPI: injeção de dependências, tratamento de erros, streaming; Pydantic v2: validadores, `Settings`
- Visão geral de Transformers, tokenização, amostragem (temperature, top-p) e context window

**Exercícios**

- Comparar a contagem de tokens de 10 textos (português, inglês, código e JSON) e registrar as diferenças
- Criar um cliente assíncrono de LLM com timeout, retry com backoff e limite de concorrência
- Expor o cliente em um endpoint FastAPI com streaming e configuração por variáveis de ambiente

**Entregas obrigatórias**

- Notas em `foundations/ai-fundamentals/` e `foundations/python-for-ai/`
- Serviço FastAPI mínimo em `foundations/python-for-ai/`, com testes que não chamam a API real
- ADR com a escolha do modelo local e da camada gratuita usada como comparação, sem cobrança ativa
- Revisão mensal e tag `month-01`

**Critérios de conclusão**

- `pytest`, `ruff check` e `mypy` passam sem erros no serviço
- Cada chamada registra modelo, tokens de entrada e saída, custo de referência e latência em log estruturado
- Os testes simulam timeout, erro 429 e resposta inválida
- As notas explicam, sem consulta, tokens, context window e temperature, com um exemplo próprio de cada

### Mês 02

**Prompt Engineering, Structured Outputs e Function Calling** · 01/02/2027 a 28/02/2027 · 24 a 32 horas

**Objetivo:** Obter saídas previsíveis e validáveis de um LLM e medir o efeito de mudanças de prompt.

**Conteúdo técnico**

- Instruções, few-shot, delimitação de dados não confiáveis e versionamento de prompts
- Structured Outputs com JSON Schema e Pydantic; recusas, respostas incompletas e regras de negócio que o schema não cobre
- Function calling: definição de ferramentas, validação de argumentos e ciclo de execução
- Testes de aplicações não determinísticas: mocks, contratos e datasets de avaliação

**Exercícios**

- Comparar 3 versões de um prompt no mesmo dataset de 20 exemplos e registrar a acurácia
- Extrair um objeto Pydantic aninhado e tratar recusa, truncamento e violação de regra de negócio
- Implementar function calling com 2 ferramentas e validação de argumentos, sem framework

**Entregas obrigatórias**

- Experimentos e resultados em `foundations/llm-engineering/`
- Dataset inicial e schemas do Intelligent Data Extractor
- CI no GitHub Actions com lint, tipos e testes dos projetos Python
- Revisão mensal e tag `month-02`

**Critérios de conclusão**

- Tabela comparativa das 3 versões de prompt com acurácia, tokens, custo e latência
- 100% das saídas aceitas pelo código passam pela validação Pydantic; as demais geram erro tratado
- Dataset do extrator com pelo menos 30 documentos sintéticos ou públicos e gabarito
- CI executa em cada Pull Request, sem usar chaves de API, e bloqueia falhas de lint, tipos ou testes

### Mês 03

**Projeto: Intelligent Data Extractor** · 01/03/2027 a 04/04/2027 · 30 a 40 horas

**Objetivo:** Entregar uma API que transforma documentos não estruturados em dados validados, com qualidade medida.

**Conteúdo técnico**

- Clean Architecture aplicada a LLMs: provedor atrás de uma porta (interface)
- Métricas de extração por campo e análise de erros
- Empacotamento com Docker e documentação de execução

**Exercícios**

- Avaliar 2 modelos no mesmo dataset, um local e um de camada gratuita, e comparar qualidade, custo de referência e latência
- Analisar os 10 piores resultados e classificar a causa de cada erro

**Entregas obrigatórias**

- `projects/intelligent-data-extractor/` funcional, com API, testes e Docker
- Ficha de IA do projeto preenchida
- Script de avaliação reproduzível
- Retrospectiva da Fase 1
- Revisão mensal e tag `v0.1.0-data-extractor`

**Critérios de conclusão**

- Acurácia por campo de pelo menos 90% no dataset de avaliação
- Cobertura de testes de pelo menos 80% nas camadas de domínio e aplicação
- `docker compose up` sobe a API a partir de um clone limpo, seguindo apenas o README
- README informa custo médio por documento, latência p50 e p95 e pelo menos 3 casos de falha

## Fase 2: RAG Engineering

Projeto da fase: [Intelligent Knowledge Assistant](projects/intelligent-knowledge-assistant/README.md)

### Mês 04

**Embeddings, busca semântica e pgvector** · 05/04/2027 a 02/05/2027 · 24 a 32 horas

**Objetivo:** Construir e medir uma busca semântica sobre PostgreSQL.

**Conteúdo técnico**

- Embeddings, similaridade de cosseno e produto interno, normalização e escolha de modelo
- pgvector: tipos, busca exata, índices HNSW e IVFFlat, filtros e iterative scans
- Métricas de recuperação: recall@k, MRR e nDCG

**Exercícios**

- Implementar busca por similaridade em memória antes de usar um banco
- Comparar busca exata, HNSW e IVFFlat em recall e latência com pelo menos 10 mil vetores
- Comparar 2 modelos de embedding em textos em português

**Entregas obrigatórias**

- Experimentos em `foundations/embeddings/`, `rag-engineering/semantic-search/` e `rag-engineering/vector-databases/`
- Corpus público e conjunto de perguntas do Intelligent Knowledge Assistant
- ADR sobre banco vetorial e modelo de embedding
- Revisão mensal e tag `month-04`

**Critérios de conclusão**

- Relatório com recall@10 e latência p95 de cada índice, com parâmetros e hardware informados
- Conjunto com pelo menos 50 perguntas associadas aos trechos corretos, mais 10 sem resposta no corpus
- Ingestão idempotente: executar duas vezes não duplica registros

### Mês 05

**Chunking, retrieval avançado e avaliação de RAG** · 03/05/2027 a 30/05/2027 · 24 a 32 horas

**Objetivo:** Melhorar a recuperação com experimentos controlados, alterando uma variável por vez.

**Conteúdo técnico**

- Chunking fixo, recursivo e por estrutura; metadados e sobreposição
- Busca híbrida (texto completo e vetorial) com Reciprocal Rank Fusion; reranking com cross-encoder
- Seleção, ordenação e orçamento de contexto; citações
- Fidelidade, relevância e correção; limites do LLM-as-judge

**Exercícios**

- Comparar 3 estratégias de chunking no mesmo conjunto de perguntas
- Medir busca vetorial, híbrida e híbrida com reranking
- Avaliar manualmente 30 respostas e medir a concordância com um LLM-as-judge

**Entregas obrigatórias**

- Experimentos em `rag-engineering/chunking/`, `rag-engineering/retrieval/` e `rag-engineering/evaluation/`
- Pipeline de avaliação reutilizável
- ADR com a configuração de retrieval escolhida
- Revisão mensal e tag `month-05`

**Critérios de conclusão**

- Tabela de ablação com recall@5, MRR, custo e latência de cada configuração
- A configuração escolhida supera a busca vetorial simples em recall@5, ou o ADR explica por que a simples foi mantida
- Concordância entre avaliação manual e LLM-as-judge calculada e documentada

### Mês 06

**Projeto: Intelligent Knowledge Assistant** · 31/05/2027 a 04/07/2027 · 30 a 40 horas

**Objetivo:** Entregar um assistente que responde com base em documentos, cita fontes e admite quando não sabe.

**Conteúdo técnico**

- Pipeline de ingestão, recuperação e geração com responsabilidades separadas
- Controle de acesso a documentos na recuperação
- Testes de regressão de qualidade

**Exercícios**

- Testar documentos com prompt injection indireta e registrar o comportamento
- Executar a avaliação completa antes e depois de uma mudança de prompt

**Entregas obrigatórias**

- `projects/intelligent-knowledge-assistant/` funcional, com ingestão, API, testes e Docker
- Ficha de IA do projeto preenchida
- Relatório de avaliação versionado
- Retrospectiva da Fase 2
- Revisão mensal e tag `v0.2.0-knowledge-assistant`

**Critérios de conclusão**

- Recall@5 de pelo menos 85% nas perguntas com resposta no corpus
- Pelo menos 85% das respostas avaliadas são fiéis às fontes recuperadas
- O assistente se abstém em pelo menos 8 das 10 perguntas sem resposta no corpus
- Toda resposta com conteúdo factual traz citação do trecho de origem
- README informa custo por pergunta, latência p95 e pelo menos 3 casos de falha

## Fase 3: AI Agents

Projeto da fase: [AI Business Operations Agent](projects/business-operations-agent/README.md)

### Mês 07

**Tool Calling, workflows e LangGraph** · 05/07/2027 a 01/08/2027 · 24 a 32 horas

**Objetivo:** Entender um agente por dentro e saber quando um workflow determinístico é a melhor opção.

**Conteúdo técnico**

- Ciclo de agente, condições de parada, limites de passos e de custo
- Padrões: encadeamento, roteamento, paralelização, orquestrador e avaliador
- LangGraph: estado, nós, arestas condicionais e streaming

**Exercícios**

- Implementar um ciclo de agente sem framework, com limite de passos e de custo
- Resolver a mesma tarefa com workflow fixo e com agente, comparando sucesso, custo e latência
- Reescrever o ciclo de agente em LangGraph

**Entregas obrigatórias**

- Experimentos em `ai-agents/tool-calling/` e `ai-agents/workflows/`
- ADR sobre workflow, agente e uso de LangGraph
- Especificação do AI Business Operations Agent, com ferramentas e riscos de cada uma
- Revisão mensal e tag `month-07`

**Critérios de conclusão**

- As duas abordagens são comparadas em pelo menos 20 tarefas com resultado esperado definido
- Todo agente encerra ao atingir o limite de passos ou de custo, com teste automatizado
- Cada ferramenta tem schema validado, timeout e erro compreensível para o modelo

### Mês 08

**Estado, memória, human-in-the-loop e segurança de agentes** · 02/08/2027 a 29/08/2027 · 24 a 32 horas

**Objetivo:** Tornar agentes retomáveis, auditáveis e limitados ao que têm permissão para fazer.

**Conteúdo técnico**

- Checkpointers (estado por thread) e stores (memória entre threads) no LangGraph
- Interrupts e retomada; idempotência de ações com efeito colateral
- Menor privilégio, allowlist de ferramentas, prompt injection e trilha de auditoria
- OWASP Top 10 for Agentic Applications

**Exercícios**

- Interromper o processo no meio de uma execução e retomá-la a partir do checkpoint
- Exigir aprovação humana antes de uma ação de escrita, com opções de aprovar, editar e rejeitar
- Executar 10 cenários de prompt injection contra o agente e registrar os resultados

**Entregas obrigatórias**

- Experimentos em `ai-agents/memory/` e `ai-agents/orchestration/`
- Modelo de ameaças do agente em `docs/architecture/`
- Suíte de testes de segurança reutilizável
- Revisão mensal e tag `month-08`

**Critérios de conclusão**

- Execução retomada após reinício, sem repetir ações já concluídas, com teste automatizado
- Nenhuma ferramenta de escrita executa sem aprovação registrada, com teste automatizado
- Os 10 cenários de ataque têm resultado e mitigação documentados

### Mês 09

**Projeto: AI Business Operations Agent** · 30/08/2027 a 03/10/2027 · 30 a 40 horas

**Objetivo:** Entregar um agente que executa um processo de negócio simulado com aprovação humana e auditoria.

**Conteúdo técnico**

- Integração com APIs simuladas e tratamento de falhas parciais
- Avaliação de trajetória: ferramentas escolhidas, ordem e argumentos
- Operação: limites, cancelamento e auditoria

**Exercícios**

- Injetar falhas nas APIs simuladas e verificar a recuperação
- Classificar as falhas do agente em raciocínio, ferramenta, contexto ou integração

**Entregas obrigatórias**

- `projects/business-operations-agent/` funcional, com API, testes e Docker
- Ficha de IA do projeto preenchida
- Relatório de avaliação de tarefas e trajetórias
- Retrospectiva da Fase 3
- Revisão mensal e tag `v0.3.0-operations-agent`

**Critérios de conclusão**

- Pelo menos 80% de sucesso em 30 tarefas com resultado esperado definido
- Nenhuma ação de escrita sem aprovação nas 30 tarefas
- Cada execução pode ser reconstruída pela trilha de auditoria
- README informa custo e número de passos por tarefa, latência p95 e pelo menos 3 casos de falha

## Fase 4: AI Engineering em produção

Projeto da fase: [AI SaaS Platform](projects/ai-saas-platform/README.md)

### Mês 10

**LLM Evaluation e observabilidade** · 04/10/2027 a 31/10/2027 · 24 a 32 horas

**Objetivo:** Saber, com dados, se uma aplicação de IA está funcionando e por que falhou.

**Conteúdo técnico**

- Avaliação offline e online, datasets versionados e gates de qualidade
- OpenTelemetry: traces, métricas e logs; convenções semânticas de GenAI (ainda em desenvolvimento, sujeitas a mudança)
- LangSmith: tracing, datasets e experimentos; privacidade do conteúdo registrado

**Exercícios**

- Instrumentar o Intelligent Knowledge Assistant com OpenTelemetry de ponta a ponta
- Executar o mesmo dataset no LangSmith, dentro do plano gratuito, e no pipeline próprio e comparar os resultados
- Diagnosticar 3 falhas provocadas usando somente traces e métricas

**Entregas obrigatórias**

- Experimentos e guia em `ai-production/observability/`
- Gate de avaliação com modelo local, executado por comando antes do merge
- Escopo e arquitetura do AI SaaS Platform em `docs/architecture/`
- Revisão mensal e tag `month-10`

**Critérios de conclusão**

- Um único trace cobre requisição, recuperação e geração, com tokens, custo e latência
- Dados pessoais e segredos não aparecem em traces nem logs, com teste automatizado
- O gate reprova uma regressão de qualidade introduzida de propósito
- Painel com latência p95, taxa de erro, custo e qualidade

### Mês 11

**Segurança, performance, custos e deploy** · 01/11/2027 a 28/11/2027 · 24 a 32 horas

**Objetivo:** Preparar a base do projeto final para rodar em nuvem com limites de risco, latência e gasto.

**Conteúdo técnico**

- OWASP Top 10 for LLM Applications e controles por camada
- Cache, prompt caching, streaming, processamento em lote e roteamento de modelos
- Imagens Docker enxutas, gestão de segredos, health checks, rollback e infraestrutura como código

**Exercícios**

- Reduzir o custo por requisição de um projeto anterior sem perder qualidade medida
- Executar teste de carga e localizar o primeiro gargalo
- Fazer deploy e rollback de uma versão em ambiente de nuvem

**Entregas obrigatórias**

- Experimentos em `ai-production/security/`, `ai-production/performance/` e `ai-production/deployment/`
- Esqueleto do AI SaaS Platform em nuvem: autenticação, tenants e health check
- Checklist de segurança preenchido e ADR de deploy
- Revisão mensal e tag `month-11`

**Critérios de conclusão**

- Redução de pelo menos 30% no custo de referência por requisição, com queda de qualidade de no máximo 2 pontos percentuais
- Teste automatizado comprova que um tenant não acessa dados de outro
- Deploy automatizado e rollback concluído em até 10 minutos
- Gasto com APIs de LLM igual a R$ 0, sem cobrança ativa em nenhum provedor, e alerta de orçamento ativo na nuvem

### Mês 12

**Projeto final: AI SaaS Platform** · 29/11/2027 a 02/01/2028 · 30 a 40 horas

**Objetivo:** Integrar as competências do ano em uma plataforma pequena, implantada e mensurável.

**Conteúdo técnico**

- Integração dos módulos de extração e de conhecimento em uma plataforma multi-tenant
- Cotas, medição de uso e isolamento de dados
- Documentação de arquitetura e apresentação de portfólio

**Exercícios**

- Executar um game day: indisponibilidade do provedor de LLM, pico de carga e estouro de cota
- Apresentar a arquitetura em 10 minutos e registrar as perguntas sem boa resposta

**Entregas obrigatórias**

- `projects/ai-saas-platform/` implantado, com documentação e demonstração
- Ficha de IA, runbook e SLOs do projeto
- Retrospectiva dos 12 meses e autoavaliação final
- README principal atualizado com resultados medidos
- Revisão mensal e tag `v1.0.0-ai-saas-platform`

**Critérios de conclusão**

- Aplicação acessível por URL pública ou vídeo de demonstração, se o custo impedir mantê-la no ar
- Fluxo completo com 2 tenants: cadastro, ingestão, pergunta com citação e consulta de uso
- SLOs definidos e medidos por pelo menos 7 dias: disponibilidade, latência p95 e custo por requisição
- Falha do provedor de LLM resulta em degradação controlada, com teste automatizado
- Todos os indicadores do PDI têm valor final registrado, inclusive os não atingidos
