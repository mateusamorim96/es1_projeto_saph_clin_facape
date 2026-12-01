# CT-G06-13 — Consumo registrado sem baixa por lote

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-13 |
| **Requisito rastreado** | RF-G06-15 |
| **Caso de uso** | UC-G06-08 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Este teste garante que consumo de controlado sem baixa correspondente em 24 h gera alerta crítico.

## Pré-condições

- Maleta M-12 com item controlado `morfina 10 mg` (referência G5).

## Dados de entrada

| Campo | Valor |
| --- | --- |
| evento 1 | `CONSUMO_REGISTRADO`, item morfina, prontuário P-88, 08:31 |
| evento 2 | nenhum `CONTROLADO_DISPENSADO` do mesmo item e prontuário até 08:31 do dia seguinte |

## Passos

1. Registrar o evento 1.
2. Executar a janela de cálculo após 24 h.
3. Consultar alertas.

## Resultado esperado

- Alerta `DIVERGENCIA_ESTOQUE`, severidade CRITICA, com o evento 1 como evidência e referência à maleta M-12.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-06 (regra especial) e ADR-G06-04 (pareamento). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se o alerta existir com a evidência correta.

## Observações

Conciliação de quantidade é do G5; o G06 detecta o pareamento ausente.
