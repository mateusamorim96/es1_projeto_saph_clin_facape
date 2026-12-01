# CT-G06-12 — Taxa de reserva negada exatamente no limiar

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-12 |
| **Requisito rastreado** | RF-G06-14, RF-G06-15 |
| **Caso de uso** | UC-G06-04 |
| **Tipo** | fronteira (limite) |
| **Prioridade** | média |

## Objetivo

Este teste garante que o alerta dispara só quando a taxa **ultrapassa** o limiar de 10%.

## Pré-condições

- Indicador "taxa de reserva negada" com `limiar_alerta` = 10% e sentido "acima de".

## Dados de entrada

| Campo | Valor |
| --- | --- |
| janela A | 5 `LEITO_NEGADO` e 45 `LEITO_RESERVADO` (5/50 = 10,0%) |
| janela B | 6 `LEITO_NEGADO` e 45 `LEITO_RESERVADO` (6/51 ≈ 11,8%) |
| janela C | nenhuma reserva (0/0) |

## Passos

1. Calcular a janela A.
2. Calcular a janela B.
3. Calcular a janela C.

## Resultado esperado

- A: 10,0%, sem alerta.
- B: 11,8%, alerta `RESERVA_NEGADA_ACIMA_LIMIAR` com a `medicao_id`.
- C: valor indefinido, sem alerta.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-06 (ramo IndicadorTaxa e bloco opt) e UC-G06-04 (FE-03). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se apenas a janela B gerar alerta.

## Observações

—
