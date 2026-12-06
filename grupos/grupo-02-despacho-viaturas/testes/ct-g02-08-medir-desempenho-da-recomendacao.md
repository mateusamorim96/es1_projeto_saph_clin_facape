# CT-G02-08 — Medir desempenho da recomendação

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-08 |
| **Requisito rastreado** | RNF-G02-01 |
| **Caso de uso** | UC-G02-01, UC-G02-05 |
| **Tipo** | não funcional / desempenho |
| **Prioridade** | alta |

## Objetivo

Verificar o limite de tempo para calcular e listar viaturas compatíveis por proximidade.

## Pré-condições

- Conjunto de teste com viaturas, equipes e localizações cadastradas.
- Ambiente de medição capaz de gerar 30 chamados simultâneos.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Prioridade | VERMELHO |
| Carga | Até 30 chamados simultâneos |
| Medição | Tempo entre solicitação de recomendação e lista ordenada |

## Passos

1. Iniciar até 30 solicitações simultâneas para chamados VERMELHO.
2. Medir o cálculo de compatibilidade e proximidade de cada solicitação.
3. Comparar a maior duração observada ao alvo.

## Resultado esperado

O cálculo e a listagem são concluídos em até 1,5 segundo sob a carga especificada.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

Todas as solicitações do cenário de carga atendem ao limite de 1,5 segundo.

## Observações

Base: RNF-G02-01. A medição exclui integração externa de tráfego, inexistente no
escopo atual.
