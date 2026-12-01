# CT-G06-05 — Evento sem justificativa ou com conteúdo clínico

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-05 |
| **Requisito rastreado** | RF-G06-03, RF-G06-05, RNF-G06-05 |
| **Caso de uso** | UC-G06-06 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Este teste garante que evento incompleto ou com dado clínico não entra na trilha.

## Pré-condições

- Código `LEITO_NEGADO` com `exige_chamado = verdadeiro`.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| caso A | `LEITO_NEGADO`, `resultado` NEGADO, sem `justificativa` |
| caso B | `CONTROLADO_DISPENSADO` com campo extra `sinais_vitais` |
| caso C | `LEITO_RESERVADO` sem `chamado_id` |

## Passos

1. Enviar o caso A.
2. Enviar o caso B.
3. Enviar o caso C.
4. Consultar a trilha pelos três `evento_id`.

## Resultado esperado

- A: `NEGADO` / `JUSTIFICATIVA_AUSENTE`.
- B: `NEGADO` / `CONTEUDO_NAO_PERMITIDO` (campo `sinais_vitais`).
- C: `NEGADO` / `CAMPO_OBRIGATORIO_AUSENTE` (`chamado_id`).
- Nenhum dos três aparece na trilha.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em atividade `atividade-validacao-evento` e UC-G06-06 (FE-01, FE-02). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se os três forem rejeitados com o motivo correto e nenhum for registrado.

## Observações

Base: ADR-G06-02 (lista de proibidos) e ADR-G06-03 (`chamado_id` condicional).
