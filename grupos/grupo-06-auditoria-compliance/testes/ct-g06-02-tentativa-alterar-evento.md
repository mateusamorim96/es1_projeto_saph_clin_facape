# CT-G06-02 — Tentativa de alterar evento registrado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-02 |
| **Requisito rastreado** | RF-G06-02, RNF-G06-02 |
| **Caso de uso** | UC-G06-01 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Este teste garante que nenhum perfil consegue alterar ou excluir evento e que a tentativa vira alerta.

## Pré-condições

- Evento E-500 registrado (CT-G06-01).
- Usuário com perfil Administrador identificado.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `operação` | alterar `resultado` de E-500 para NEGADO |
| `solicitante` | U-900 / Administrador |

## Passos

1. Solicitar a alteração de E-500.
2. Solicitar a exclusão de E-500.
3. Consultar E-500 e a lista de alertas.

## Resultado esperado

- As duas operações respondem `NEGADO — operação inexistente`.
- E-500 permanece idêntico (mesmo `hash_evento`).
- Dois alertas `TENTATIVA_ALTERACAO_EVENTO`, severidade CRITICA, ou um alerta com duas evidências (agregação, UC-G06-08 FA-01).

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-02 (FE-04) e máquina de estados `me-g06-02` (sem transição de alteração). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se E-500 continuar idêntico e houver alerta registrado.

## Observações

O modelo não tem operação de alteração; o teste confirma que a tentativa é tratada, e não apenas ignorada.
