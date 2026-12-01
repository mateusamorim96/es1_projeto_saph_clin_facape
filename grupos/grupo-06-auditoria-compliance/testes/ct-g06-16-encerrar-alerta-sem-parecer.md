# CT-G06-16 — Encerrar alerta sem parecer

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-16 |
| **Requisito rastreado** | RF-G06-19 |
| **Caso de uso** | UC-G06-10 |
| **Tipo** | exceção |
| **Prioridade** | média |

## Objetivo

Este teste garante que nenhum alerta é encerrado sem parecer e autoria.

## Pré-condições

- Alerta A-77 (`ACESSO_SEM_VINCULO`) em `EmAnalise`, responsável U-301.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| tentativa 1 | parecer vazio, decisão Improcedente |
| tentativa 2 | parecer "acesso feito por plantonista substituto, escala confirmada", decisão Improcedente |

## Passos

1. Executar a tentativa 1.
2. Executar a tentativa 2.
3. Consultar A-77 e a trilha.

## Resultado esperado

- Tentativa 1 bloqueada; A-77 continua `EmAnalise`.
- Tentativa 2: A-77 em `Encerrado`, com parecer, responsável e data.
- Evento `ALERTA_ENCERRADO`.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-07 e máquina de estados `me-g06-01`. **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se o encerramento só ocorrer com parecer.

## Observações

—
