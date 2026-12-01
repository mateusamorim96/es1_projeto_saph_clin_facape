# CT-G06-08 — Exportar relatório e detectar adulteração

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-08 |
| **Requisito rastreado** | RF-G06-09, RF-G06-06 |
| **Caso de uso** | UC-G06-09 |
| **Tipo** | funcional / exceção |
| **Prioridade** | média |

## Objetivo

Este teste garante que o relatório traz prova de integridade e que adulteração de um evento é detectada.

## Pré-condições

- Consulta do CT-G06-06 concluída.
- Cenário B: o `hash_evento` do evento de `sequencia` 10297 foi recalculado com conteúdo diferente (simulação de adulteração).

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `consulta_id` | da consulta do CT-G06-06 |

## Passos

1. Cenário A: exportar o relatório.
2. Cenário B: repetir a exportação após a adulteração simulada.

## Resultado esperado

- A: relatório com `integridade_verificada = verdadeiro`, `hash_relatorio` e evento `RELATORIO_EXPORTADO`.
- B: relatório com `integridade_verificada = falso`, quebra apontada a partir da sequência 10297 e alerta `QUEBRA_DE_ENCADEAMENTO` CRITICA.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-03 (bloco opt) e UC-G06-09 (FE-01). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se A for íntegro e B apontar exatamente a sequência adulterada.

## Observações

Base: ADR-G06-01.
