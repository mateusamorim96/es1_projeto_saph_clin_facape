# CT-G06-04 — Mesmo evento_id com conteúdo divergente

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-04 |
| **Requisito rastreado** | RF-G06-04 |
| **Caso de uso** | UC-G06-06 |
| **Tipo** | fronteira (duplicidade) |
| **Prioridade** | alta |

## Objetivo

Este teste garante que um `evento_id` reutilizado com outro conteúdo não sobrescreve o original e gera alerta.

## Pré-condições

- E-500 registrado com `resultado` SUCESSO.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `evento_id` | E-500 |
| `resultado` | NEGADO (diferente do original) |
| `justificativa` | "viatura indisponível" |

## Passos

1. Enviar o evento divergente.
2. Consultar E-500.
3. Consultar alertas abertos.

## Resultado esperado

- Resposta `NEGADO` com motivo `CONFLITO_DE_IDEMPOTENCIA`.
- E-500 mantém `resultado` SUCESSO.
- Alerta `CONFLITO_DE_IDEMPOTENCIA`, severidade ALTA, com E-500 como evidência.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-02 (FE-02) e máquina de estados `me-g06-02` (estado Conflitante). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se o original permanecer e o alerta existir.

## Observações

—
