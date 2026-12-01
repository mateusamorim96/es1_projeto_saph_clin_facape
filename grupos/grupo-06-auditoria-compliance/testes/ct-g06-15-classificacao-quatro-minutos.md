# CT-G06-15 — Classificação de risco em 4:00 e em 4:01

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-15 |
| **Requisito rastreado** | RF-G06-18 |
| **Caso de uso** | UC-G06-04 |
| **Tipo** | fronteira (limite) |
| **Prioridade** | alta |

## Objetivo

Este teste garante que o prazo de 4 minutos da RN-01 é aplicado no limite exato.

## Pré-condições

- Indicador "classificação acima de 4 min" ativo.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `CH-A` | `CHAMADO_ABERTO` 08:00:00; `CHAMADO_CLASSIFICADO` 08:04:00 |
| `CH-B` | `CHAMADO_ABERTO` 08:00:00; `CHAMADO_CLASSIFICADO` 08:04:01 |
| `CH-C` | `CHAMADO_ABERTO` 08:00:00; sem classificação às 08:15 |

## Passos

1. Registrar os eventos.
2. Disparar a janela de cálculo das 08:15.
3. Consultar os alertas.

## Resultado esperado

- CH-A: dentro do prazo, sem alerta.
- CH-B: alerta `CLASSIFICACAO_FORA_DO_PRAZO`.
- CH-C: alerta `CLASSIFICACAO_FORA_DO_PRAZO`.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em UC-G06-04 (FA-02) e DS-G06-06. **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se apenas CH-B e CH-C gerarem alerta.

## Observações

"Em até 4 minutos" (RN-01) foi interpretado como inclusivo: 4:00 cumpre.
