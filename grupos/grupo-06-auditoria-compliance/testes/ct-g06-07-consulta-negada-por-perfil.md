# CT-G06-07 — Administrador tenta consultar a trilha

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-07 |
| **Requisito rastreado** | RF-G06-10 |
| **Caso de uso** | UC-G06-07 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Este teste garante que perfil sem `CONSULTAR_TRILHA` não vê eventos e que a tentativa é registrada.

## Pré-condições

- Usuário U-900 com perfil Administrador vigente (sem `CONSULTAR_TRILHA`).

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `chamado_id` | CH-2026-004512 |
| `finalidade` | AUDITORIA_INTERNA |

## Passos

1. U-900 executa a consulta.
2. Consultar a trilha pelo código `TRILHA_CONSULTADA` de U-900.

## Resultado esperado

- Resposta "acesso negado" com motivo; nenhum evento exibido.
- Um `TRILHA_CONSULTADA` com `resultado` NEGADO.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-03 (ramo negado) e UC-G06-07 (FE-02). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se nenhum evento for exibido e a tentativa estiver na trilha.

## Observações

Base: ADR-G06-06.
