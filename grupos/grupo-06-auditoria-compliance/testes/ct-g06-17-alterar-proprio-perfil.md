# CT-G06-17 — Administrador altera perfil alheio e o próprio

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-17 |
| **Requisito rastreado** | RF-G06-20 |
| **Caso de uso** | UC-G06-11 |
| **Tipo** | exceção |
| **Prioridade** | média |

## Objetivo

Este teste garante que alterações de perfil são registradas e que a autoalteração é bloqueada.

## Pré-condições

- Administrador U-900 com perfil P-01.
- Perfil P-09 de outro auditor.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| ação 1 | encerrar a vigência de P-09 |
| ação 2 | acrescentar `CONSULTAR_TRILHA` em P-01 |

## Passos

1. Executar a ação 1.
2. Executar a ação 2.
3. Consultar os eventos `PERFIL_ALTERADO`.

## Resultado esperado

- Ação 1 aceita; `PERFIL_ALTERADO` com antes e depois.
- Ação 2 negada (autoalteração e combinação proibida); `PERFIL_ALTERADO` com `resultado` NEGADO.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-08 e UC-G06-11 (FE-01, FE-02). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se a ação 2 for negada e ambas estiverem na trilha.

## Observações

Base: ADR-G06-06.
