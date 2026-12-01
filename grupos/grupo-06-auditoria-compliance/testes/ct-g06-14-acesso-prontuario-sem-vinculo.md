# CT-G06-14 — Acesso a prontuário sem vínculo de atendimento

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-14 |
| **Requisito rastreado** | RF-G06-16, RF-G06-17 |
| **Caso de uso** | UC-G06-05 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Este teste garante que acesso sem necessidade de atendimento é detectado (RN-11).

## Pré-condições

- Chamado CH-2026-004512 encerrado em 12/11 10:00.
- U-207 é autor de `CONSUMO_REGISTRADO` no chamado; U-512 não tem evento no chamado.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| acesso 1 | `PRONTUARIO_ACESSADO` por U-207 em 12/11 08:35 |
| acesso 2 | `PRONTUARIO_ACESSADO` por U-512 em 12/11 09:00 |
| acesso 3 | `PRONTUARIO_ACESSADO` por U-207 em 14/11 11:00 (49 h após o encerramento) |

## Passos

1. Executar a auditoria de acessos de 12/11 a 14/11.
2. Consultar o resumo e os alertas.

## Resultado esperado

- Acesso 1: justificado.
- Acesso 2: alerta `ACESSO_SEM_VINCULO`.
- Acesso 3: alerta `ACESSO_SEM_VINCULO` (fora da janela de 24 h).
- Resumo: 3 acessos, 1 justificado, 2 alertas.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-05 e UC-G06-05 (passos 4 e 5, FE-01). **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se apenas o acesso 1 for justificado.

## Observações

Janela de 24 h é premissa do grupo (README).
