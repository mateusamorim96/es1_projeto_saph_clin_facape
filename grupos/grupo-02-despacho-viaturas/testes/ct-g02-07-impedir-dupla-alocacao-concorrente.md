# CT-G02-07 — Impedir dupla alocação concorrente

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-07 |
| **Requisitos rastreados** | RF-G02-03, RNF-G02-02 |
| **Caso de uso** | UC-G02-01 |
| **Tipo** | fronteira / concorrência |
| **Prioridade** | alta |

## Objetivo

Verificar que duas confirmações concorrentes não criam despachos ativos para a mesma viatura.

## Pré-condições

- Uma viatura está `Disponível`, com equipe completa.
- Dois Médicos Reguladores podem confirmar despachos distintos.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Chamados | `CH-401` e `CH-402`, ambos classificados |
| Viatura concorrida | `USB-01` |
| Tentativas | Duas confirmações simultâneas por reguladores distintos |

## Passos

1. Exibir `USB-01` como disponível para os dois reguladores.
2. Confirmar ambos os despachos no mesmo intervalo concorrente.
3. Consultar estado da viatura e despachos ativos associados.

## Resultado esperado

Uma confirmação no máximo é aceita; a outra é recusada por conflito de estado.
Existe zero ou um despacho ativo para `USB-01`, nunca dois.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

Em 100% das tentativas concorrentes, a mesma viatura não aparece em mais de um
despacho ativo; o cenário cobre o limite de concorrência da RN-04.

## Observações

Base: RN-04, RNF-G02-02, UC-G02-01 FE-02, DS-G02-01 e ADR-G02-02.
