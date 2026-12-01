# CT-G02-01 — Receber chamado e recomendar viatura

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-01 |
| **Requisitos rastreados** | RF-G02-01, RF-G02-02 |
| **Caso de uso** | UC-G02-01 |
| **Tipo** | funcional / exceção |
| **Prioridade** | alta |

## Objetivo

Verificar a entrada de C1, a ordenação da fila por prioridade e a recomendação
compatível ordenada por proximidade.

## Pré-condições

- C1 fornece um chamado com `chamado_id`, prioridade válida, localização e `triagem_em`.
- Existem USA e USB disponíveis, com equipes aptas e localizações conhecidas.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Chamado A | `VERMELHO`, localizado perto de USA-01 |
| Chamado B | `AMARELO`, localizado perto de USB-01 |
| Variação inválida | C1 sem `prioridade` |

## Passos

1. Receber os chamados classificados de C1.
2. Consultar a fila e solicitar a recomendação para cada chamado.
3. Repetir a entrada com prioridade ausente.

## Resultado esperado

- Chamado A recomenda USA; Chamado B recomenda USB.
- As unidades de cada tipo compatível aparecem ordenadas pela menor distância/ETA.
- A entrada inválida não habilita despacho, mantém o chamado em `Em Triagem` e gera alerta ao Médico Regulador.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

As recomendações respeitam os pares prioridade/tipo do RF-G02-02; nenhum chamado
sem prioridade válida pode avançar para confirmação.

## Observações

Base: contrato C1, RF-G02-01/02, UC-G02-01 FE-03, DS-G02-01 e ADR-G02-03.
