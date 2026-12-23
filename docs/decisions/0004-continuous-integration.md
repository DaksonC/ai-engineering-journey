# 0004: integração contínua

- Situação: proposta, a implementar no mês 02
- Data: 23/12/2026

## Contexto

Ainda não há código Python. Um workflow criado agora não validaria nada. Além disso, chamadas reais a LLMs em cada Pull Request gerariam custo e resultados instáveis.

## Decisão proposta

Usar GitHub Actions em três etapas:

| Etapa | Mês | Verificações | Acionamento |
| --- | --- | --- | --- |
| 1 | 02 | `ruff check`, `ruff format --check`, `mypy` e `pytest`, com LLM simulado | Pull Request e push em `main` |
| 2 | 03 | Build da imagem Docker | Mudança no projeto |
| 3 | 10 | Avaliação com LLM local e gate de qualidade | Comando na máquina local, antes do merge |

Regras:

- executar apenas para os projetos alterados;
- permissões mínimas: `contents: read`;
- nenhuma chave de API no CI;
- na etapa 3, o relatório da avaliação é versionado no Pull Request.

## Consequências

- O CI comum é rápido, gratuito em tokens e determinístico.
- Regressões de qualidade do modelo só aparecem na etapa 3, que depende de disciplina para ser executada.
