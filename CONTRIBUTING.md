# Fluxo de trabalho

Este é um repositório de estudo individual. Sugestões e correções são bem-vindas por issue.

## Ciclo mensal

1. Mova a issue do mês para **In Progress**.
2. Divida entregas grandes em issues menores, ligadas à issue do mês.
3. Trabalhe em branches e abra um Pull Request quando houver código ou decisão a revisar.
4. No fechamento, crie a revisão a partir do [template](docs/monthly-reviews/TEMPLATE.md).
5. Atualize [PROGRESS.md](PROGRESS.md), crie a tag e mova a issue para **Done**.

| Coluna | Significado |
| --- | --- |
| Backlog | Previsto, sem data próxima |
| To Do | Próximo a ser iniciado |
| In Progress | Em execução; no máximo 2 itens |
| Review | Pronto, aguardando verificação dos critérios |
| Done | Critérios verificados e evidências registradas |

## Branches

| Prefixo | Uso |
| --- | --- |
| `feat/` | Funcionalidade de projeto |
| `exp/` | Experimento |
| `docs/` | Documentação |
| `fix/` | Correção |

Use Pull Request para código de projeto, ADRs e mudanças no PDI. Notas e registros de progresso podem ir direto para `main`.

## Commits

Commits pequenos, no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0/):

```text
docs: add 12-month AI engineering roadmap
feat: implement structured LLM extraction
test: add LLM response validation tests
docs: add month 01 retrospective
```

## Tags

- `month-NN` marca o fechamento de um mês de estudo.
- `vX.Y.0-nome` marca a entrega de um projeto.

## Decisões técnicas

Registre em [docs/decisions](docs/decisions/README.md) toda escolha difícil de reverter ou que compare alternativas.

## Experimentos

Cada experimento fica em uma pasta própria, com um README curto: hipótese, dados, configuração, resultado e conclusão. Resultados negativos também são registrados.

## Integração contínua

O CI é uma entrega do mês 02, quando houver código Python para validar. O plano está no [ADR 0004](docs/decisions/0004-continuous-integration.md).

## Segurança

- Nunca versione chaves, tokens, senhas ou dados pessoais.
- Use `.env` localmente e versione apenas `.env.example`, com valores fictícios.
- Envie a camadas gratuitas apenas dados públicos ou sintéticos: o conteúdo pode ser usado pelo provedor para melhorar produtos.
- Use dados públicos ou sintéticos. Não use dados de empregadores ou clientes.
- Se um segredo for publicado, revogue-o primeiro. Removê-lo do histórico não basta.
