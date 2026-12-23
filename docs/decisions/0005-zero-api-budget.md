# 0005: uso de LLMs sem gasto com APIs

- Situação: aceita
- Data: 23/12/2026

## Contexto

O orçamento do plano para APIs de LLM é de R$ 0. O estudo ainda precisa de um modelo real para exercícios, avaliação e projetos.

## Alternativas

| Alternativa | Vantagens | Desvantagens |
| --- | --- | --- |
| Só modelos locais | Sem cota, sem cobrança e dados na própria máquina | Modelos menores e resposta mais lenta em CPU |
| Só camadas gratuitas | Modelos mais capazes | Limites mudam, e o conteúdo pode ser usado pelo provedor |
| Local como padrão e gratuita como comparação | Independência e referência de qualidade | Dois ambientes para manter |

## Decisão

Modelos locais com Ollama são o padrão. Camadas gratuitas servem para comparação, sem cartão cadastrado nem cobrança ativa. O código acessa os dois por uma mesma interface.

Custo continua sendo medido como **custo de referência**: tokens consumidos multiplicados pelo preço público de um modelo pago, com data da consulta. Assim é possível praticar otimização de custos sem gastar.

## Consequências

- Os modelos são escolhidos no mês 01, depois de medir velocidade e qualidade na máquina disponível.
- Latências locais dependem do hardware e devem ser informadas junto com ele.
- As metas de qualidade podem precisar de revisão, com justificativa no CHANGELOG.
- Esta decisão trata de APIs de LLM. O deploy em nuvem do mês 11 terá ADR próprio e dará preferência a opções gratuitas.
