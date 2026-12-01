# CT-G06-11 — Tempo chamado→leito com evento fora de ordem e caso incompleto

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-11 |
| **Requisito rastreado** | RF-G06-13 |
| **Caso de uso** | UC-G06-04 |
| **Tipo** | fronteira |
| **Prioridade** | alta |

## Objetivo

Este teste garante que o tempo usa o horário do fato, ignora a ordem de chegada e conta casos incompletos.

## Pré-condições

- Indicador "tempo chamado→leito" (`CHAMADO_ABERTO` → `LEITO_OCUPADO`, P90) ativo.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `CH-1` | aberto 08:00; leito ocupado 09:10 (o evento de leito chega **antes** do de abertura) |
| `CH-2` | aberto 08:30; leito ocupado 09:20 |
| `CH-3` | aberto 08:40; ainda sem `LEITO_OCUPADO` |

## Passos

1. Registrar os eventos na ordem de chegada indicada.
2. Disparar a janela de cálculo.
3. Consultar a `MedicaoIndicador`.

## Resultado esperado

- Durações: CH-1 = 70 min; CH-2 = 50 min.
- CH-3 contado em `qtde_casos_incompletos` = 1 e fora do percentil.
- `qtde_eventos_base` = 5.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-06 (ramo IndicadorTempo) e UC-G06-04 (passo 4, FE-01). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se CH-1 resultar em 70 min apesar da ordem de chegada e CH-3 aparecer como incompleto.

## Observações

Base: RN-12 e ADR-G06-04.
