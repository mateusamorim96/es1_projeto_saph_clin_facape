# CT-G06-03 — Reenvio do mesmo evento (idempotência)

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-03 |
| **Requisito rastreado** | RF-G06-04 |
| **Caso de uso** | UC-G06-06 |
| **Tipo** | fronteira (duplicidade) |
| **Prioridade** | alta |

## Objetivo

Este teste garante que o reenvio de um evento idêntico não cria segundo registro.

## Pré-condições

- E-500 registrado com `sequencia` 10240.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `evento_id` | E-500 |
| `conteúdo` | byte a byte idêntico ao original |

## Passos

1. Reenviar E-500 (simulando timeout da primeira resposta).
2. Reenviar E-500 novamente.
3. Contar os registros com `evento_id` = E-500.

## Resultado esperado

- Ambos os reenvios respondem `SUCESSO` informando `sequencia` 10240.
- Existe exatamente um registro de E-500.
- Nenhum alerta é emitido.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-02 (FA-01) e UC-G06-06 (FA-01). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se a contagem for exatamente 1.

## Observações

Regra de idempotência de `arquitetura-modular.md` §6.
