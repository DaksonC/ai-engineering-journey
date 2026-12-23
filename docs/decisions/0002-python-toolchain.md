# 0002: ferramentas Python

- Situação: proposta, a confirmar no mês 01
- Data: 23/12/2026

## Contexto

Os projetos precisam de ambientes reproduzíveis e das mesmas verificações localmente e no CI.

## Decisão proposta

| Necessidade | Ferramenta | Motivo |
| --- | --- | --- |
| Dependências e ambiente | uv | Lockfile e instalação rápida em uma só ferramenta |
| Lint e formatação | Ruff | Uma configuração para as duas tarefas |
| Tipos | mypy | Verificação estática com plugin para Pydantic |
| Testes | pytest | Fixtures e parametrização, úteis para datasets de avaliação |

A versão do Python será fixada por projeto em `.python-version`.

## Consequências

- Cada projeto tem seu `pyproject.toml` e `uv.lock`.
- A escolha deve ser revista se alguma dependência central não for compatível.
