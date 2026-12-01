# CT-G06-01 — Registrar evento válido com encadeamento

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-01 |
| **Requisito rastreado** | RF-G06-01, RF-G06-06 |
| **Caso de uso** | UC-G06-01 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Este teste garante que um evento válido gera exatamente um registro com sequência e hash encadeado ao anterior.

## Pré-condições

- Trilha com último evento de `sequencia` 10239 e `hash_evento` H239.
- Código `VIATURA_DESPACHADA` cadastrado no catálogo.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `evento_id` | E-500 |
| `codigo_evento` | VIATURA_DESPACHADA |
| `tipo` | DESPACHO |
| ator_id / papel | U-041 / MedicoRegulador |
| entidade / entidade_id | Despacho / D-7781 |
| `chamado_id` | CH-2026-004512 |
| `ocorrido_em` | 12/11/2026 08:06:01 |
| `resultado` | SUCESSO |

## Passos

1. Enviar o evento E-500 pelo C5 v1.1.
2. Consultar a trilha pelo `chamado_id`.
3. Conferir `sequencia`, `hash_anterior` e `hash_evento` de E-500.

## Resultado esperado

- Resposta `SUCESSO` com `sequencia` = 10240.
- `hash_anterior` de E-500 = H239.
- Existe exatamente um registro com `evento_id` = E-500.
- `recebido_em` preenchido e diferente de `ocorrido_em`.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-01 (passos 9 a 11) e UC-G06-01 (passos 4 a 6). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se houver um único registro de E-500 com `sequencia` 10240 e `hash_anterior` igual a H239.

## Observações

Base: ADR-G06-01.
