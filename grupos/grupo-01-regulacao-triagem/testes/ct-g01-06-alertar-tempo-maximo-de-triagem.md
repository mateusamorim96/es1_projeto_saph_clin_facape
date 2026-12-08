# CT-G01-06 — Alertar Tempo Máximo de Triagem (RN-01)

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G01-06 |
| **Requisito rastreado** | RF-G01-07 (Alertar Tempo Máximo de Triagem — RN-01) |
| **Caso de uso** | UC-G01-02 (Classificar Risco) |
| **Tipo** | Funcional |
| **Prioridade** | Média |

## Objetivo

Verificar o comportamento do sistema/painel de alerta quando o chamado exceder 4 minutos. 

## Pré-condições

- O chamado `CH-101` existe com as informações mínimas (solicitante, localização e queixa principal).
- O Médico Regulador `CRM-1234` está cadastrado e livre.
- O painel de alertas do regulador está aberto.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `idChamado` | `CH-101` |
| `idMedicoRegulador` | `CRM-1234` |
| `tempoAcolhimento` | `90 segundos` |
| `limiteTriagem` | `150 segundos`  |
| `limiteTotal` | `240 segundos`  |
| `tempoSemClassificar` | `160 segundos` |

## Passos

1. O Acolhimento conclui o registro do chamado `CH-101` em 90 segundos.
2. O sistema coloca o chamado em "Em Triagem" e o atribui ao Médico Regulador `CRM-1234`.
3. O Médico Regulador aceita a notificação e acessa o chamado, sem registrar a classificação.
4. Aguardar 120 segundos de triagem (210 segundos no total) e observar o painel de alertas.
5. Aguardar até 160 segundos de triagem (250 segundos no total) e observar o painel de alertas.
6. O Médico Regulador registra cor e justificativa e confirma a classificação.

## Resultado esperado

Aos 120 segundos de triagem (passo 4), nenhum alerta é exibido; Ao passar de 4 minutos desde o acolhimento (240 segundos); o painel exibe alerta visual e sonoro para `CH-101`, com `idChamado` e tempo decorrido; O chamado continua "Em Triagem" depois do alerta, e o Médico Regulador consegue classificar normalmente (passo 6); Ao confirmar a classificação, o cronômetro é parado e o alerta deixa de ser exibido; Existe registro do alerta com `idChamado`, Médico Regulador responsável, data e horário (RN-09).

## Resultado obtido

Idem ao resultado esperado

## Critério de aceite

Nenhum alerta antes de 4 minutos desde o acolhimento; Alerta visual e sonoro emitido ao ultrapassar 4 minutos sem classificação; Alerta registrado com chamado, médico, data e horário.

## Observações

Limites definidos na ADR: acolhimento até 90 segundos e triagem até 150 segundos, somando os 4 minutos da RN-01.

---

