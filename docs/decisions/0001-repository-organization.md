# 0001: organização do repositório

- Situação: aceita
- Data: 23/12/2026

## Contexto

O repositório precisa servir como plano, diário, laboratório e portfólio. Esses usos têm ritmos diferentes: notas mudam toda semana, enquanto projetos precisam ser estáveis e executáveis.

## Alternativas

| Alternativa | Vantagens | Desvantagens |
| --- | --- | --- |
| Um repositório por projeto | Isolamento e histórico próprio | Espalha a evolução e duplica documentação |
| Pastas por mês | Ordem cronológica clara | Dificulta localizar um assunto |
| Monorepo por competência, com projetos separados | Assunto fácil de achar e evolução em um só lugar | Exige CI por pasta |

## Decisão

Monorepo por competência. Experimentos ficam nas pastas de cada fase, e `projects/` recebe apenas o que tem testes, documentação e avaliação. A cronologia fica nas revisões mensais, tags e issues.

Cada projeto é independente: tem dependências, configuração e Docker próprios. Um projeto não importa código das pastas de experimento.

## Consequências

- Um projeto pode ser movido para repositório próprio sem refatoração.
- Pode haver pequena duplicação entre experimento e projeto. Ela é aceita.
- Uma biblioteca compartilhada só será criada quando dois projetos precisarem do mesmo código.
