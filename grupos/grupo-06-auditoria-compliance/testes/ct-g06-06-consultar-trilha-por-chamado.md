# CT-G06-06 — Consultar trilha de um chamado em 30 dias

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-06 |
| **Requisito rastreado** | RF-G06-07, RF-G06-08, RNF-G06-01 |
| **Caso de uso** | UC-G06-02 |
| **Tipo** | funcional / não funcional |
| **Prioridade** | alta |

## Objetivo

Este teste garante que a consulta por chamado retorna a linha do tempo completa em até 5 s e fica registrada.

## Pré-condições

- Trilha com volume de referência de 135.000 eventos/mês.
- Chamado CH-2026-004512 com 14 eventos.
- Auditor U-301 com perfil vigente.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `chamado_id` | CH-2026-004512 |
| `período` | 01/11/2026 a 30/11/2026 (30 dias) |
| `finalidade` | AUDITORIA_INTERNA |

## Passos

1. Executar a consulta.
2. Medir o tempo entre o pedido e a exibição.
3. Consultar a trilha pelo código `TRILHA_CONSULTADA` do auditor.

## Resultado esperado

- 14 eventos em ordem de `sequencia`, com "encadeamento íntegro".
- Tempo de resposta de até 5 s.
- Um evento `TRILHA_CONSULTADA` com filtros, finalidade e total = 14.
- Nenhum campo clínico exibido.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-03 (fluxo autorizado) e WF-G06-01. **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se os 14 eventos aparecerem em até 5 s e houver exatamente um `TRILHA_CONSULTADA`.

## Observações

A medição de tempo só é executável em implementação; no M3 a verificação é da modelagem (consulta indexável por `chamado_id`).
