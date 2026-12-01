# CT-G06-10 — Termo de recusa sem testemunha

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-10 |
| **Requisito rastreado** | RF-G06-12 |
| **Caso de uso** | UC-G06-03 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Este teste garante que a recusa de atendimento nunca é concluída sem a assinatura da testemunha (RN-10).

## Pré-condições

- Equipe U-207 vinculada ao chamado.
- Termo `RECUSA_ATENDIMENTO` aberto com assinatura do PACIENTE já registrada.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `ação` | encerrar sem testemunha |
| `justificativa` | "nenhuma testemunha disponível no local" |

## Passos

1. Tentar concluir o termo.
2. Confirmar o encerramento sem testemunha informando a justificativa.
3. Consultar o termo e a trilha.

## Resultado esperado

- Conclusão bloqueada na primeira tentativa.
- Termo em `Incompleto`, com a justificativa.
- Evento `RECUSA_ASSINADA` com `resultado` NEGADO.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-04 (ramo "sem testemunha") e UC-G06-03 (FE-02). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se o termo nunca chegar a `Concluido`.

## Observações

—
