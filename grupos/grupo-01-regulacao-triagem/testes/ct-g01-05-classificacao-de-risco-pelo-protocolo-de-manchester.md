# CT-G01-05 — Classificação de Risco pelo Protocolo de Manchester

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G01-05 |
| **Requisito rastreado** | RF-G01-02 (Classificar Risco pelo Protocolo de Manchester), RF-G01-06 (Manter Histórico Completo de Classificações), RF-G01-08 (Publicar Evento CHAMADO_CLASSIFICADO para G6) |
| **Caso de uso** | UC-G01-02 (Classificar Risco) |
| **Tipo** | Funcional |
| **Prioridade** | Alta |

## Objetivo

Classificar o risco do chamado, gerando um histórico de triagens e publicar o evento `CHAMADO_CLASSIFICADO` para o modulo g6.

## Pré-condições

- O chamado `CH-101` existe com as informações mínimas (solicitante, localização e queixa principal).
- O Médico Regulador `CRM-1234` está cadastrado e livre para atender a ocôrrencia.
- Módulo G6 conectado ao barramento de eventos.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `idMedicoRegulador` | `CRM-1234` |
| `corManchester` | `verde` |
| `justificativa` | `Dor leve no punho, paciente consciente` |
| `prioridadeEsperada` | `Pouco urgente` (prioridade de `verde`) |

## Passos

1. O sistema elege o Médico Regulador `CRM-1234` e o notifica sobre o chamado `CH-101`.
2. O Médico Regulador aceita a notificação e acessa o chamado.
3. O Médico Regulador analisa as informações do chamado.
4. O Médico Regulador registra a cor `verde`.
5. O Médico Regulador registra a justificativa "Dor leve no punho, paciente consciente".
6. O Médico Regulador confirma a classificação.
7. O sistema publica o evento `CHAMADO_CLASSIFICADO` no barramento, com `idChamado`, `corManchester` e `prioridade`.
8. O Médico Regulador abre o histórico do chamado `CH-101`.
9. O Médico Regulador tenta editar a classificação registrada.

## Resultado esperado

A classificação é criada com `id` único, vinculada ao médico `CRM-1234` como responsável do `CH-101` com data e hora; A classificação é registrada na lista de triagens;
O Médico Regulador `CRM-1234` é liberado logo após a confirmação do passo 6; O evento `CHAMADO_CLASSIFICADO` é publicado uma única vez, com `idChamado` = `CH-101`, `corManchester` = `verde` e a `prioridade` esperada para G6; O histórico do chamado exibe a classificação na linha do tempo; A tentativa de edição feita pelo médico é negada e o registro permanece inalterado.

## Resultado obtido

Idem resultado esperado

## Critério de aceite

Chamado classificado com cor válida, justificativa e médico responsável, com identificador único, classificação visível no histórico do chamado e não alterável, evento publicado com ID, cor e prioridade corretos enviado para Módulo G6.

## Observações
---
