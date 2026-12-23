# 0003: acompanhamento do progresso

- Situação: aceita
- Data: 23/12/2026

## Contexto

Roadmap, issues, quadro e arquivo de progresso podem repetir a mesma informação e divergir.

## Decisão

Cada informação tem um dono:

| Informação | Onde fica |
| --- | --- |
| O que será feito e com quais critérios | `ROADMAP.md` |
| Tarefas em andamento | Issues e GitHub Projects |
| O que aconteceu no mês | `docs/monthly-reviews/` |
| Números consolidados | `PROGRESS.md` |
| Mudanças no plano | `CHANGELOG.md` |

## Consequências

- Se um critério mudar, o ROADMAP e a issue do mês mudam juntos, com registro no CHANGELOG.
- O quadro pode ser recriado a partir das issues.
