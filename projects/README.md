# Projetos

| Projeto | Mês | Situação |
| --- | --- | --- |
| [Intelligent Data Extractor](intelligent-data-extractor/README.md) | 03 | Não iniciado |
| [Intelligent Knowledge Assistant](intelligent-knowledge-assistant/README.md) | 06 | Não iniciado |
| [AI Business Operations Agent](business-operations-agent/README.md) | 09 | Não iniciado |
| [AI SaaS Platform](ai-saas-platform/README.md) | 12 | Não iniciado |

## Padrão de qualidade

Um projeto só é entregue quando cumpre os critérios do roadmap e esta lista.

### Engenharia

- [ ] Código organizado, com responsabilidades separadas
- [ ] Clean Architecture onde houver regra de negócio a proteger; estrutura simples onde não houver
- [ ] Tipagem e validação nas fronteiras
- [ ] Testes automatizados, sem depender de API real
- [ ] Exceções tratadas e erros úteis para quem consome
- [ ] Logs estruturados, sem segredos nem dados pessoais
- [ ] Docker e configuração por variáveis de ambiente, com `.env.example`
- [ ] README com instruções testadas a partir de um clone limpo

### IA

- [ ] [Ficha de IA](AI-RECORD-TEMPLATE.md) preenchida em `AI-RECORD.md`
- [ ] Prompts em arquivos versionados, fora do código
- [ ] Dataset e script de avaliação reproduzíveis
- [ ] Entrada de usuário, documentos e respostas de ferramentas tratados como não confiáveis

## Estrutura sugerida

```text
projeto/
├── README.md
├── AI-RECORD.md
├── pyproject.toml
├── Dockerfile
├── compose.yaml
├── .env.example
├── prompts/
├── evals/
├── src/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── api/
└── tests/
```

É um ponto de partida. Pastas sem uso não devem ser criadas.
