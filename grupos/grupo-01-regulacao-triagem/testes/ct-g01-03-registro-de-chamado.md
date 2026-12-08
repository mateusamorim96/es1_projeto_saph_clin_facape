# CT-G01-03 — Registrar chamado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G01-03 |
| **Requisito rastreado** | RF-G01-01 (Registrar Chamado) |
| **Caso de uso** | UC-G01-01 (Registrar Chamado) |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Garantir que o chamado é registrado com ID único e status "Aberto".

## Pré-condições

- Acolhimento em contato com o solicitante.
- TASI disponível para receber chamados.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `identidade` | Solicitante1 |
| `localizacao` | L-01 |
| `queixaPrincipal` | dor de cabeça |

## Passos

1. O solicitante entra em contato com o Acolhimento.
2. O sistema inicia a contagem de 90 segundos.
3. O Acolhimento solicita os 3 dados mínimos (identidade, localização e queixa principal).
4. O Acolhimento preenche os 3 campos e envia o formulário.
5. O sistema repassa os dados ao TASI em até 90 segundos após o contato
6. O TASI recebe os dados.
7. O chamado passa ao status "Aberto".
8. Verificar o status, o ID e os dados do chamado.

## Resultado esperado

Os dados são coletados e salvos em até 90 segundos; o TASI visualiza 100% dos dados enviados pelo Acolhimento; o chamado é criado com ID único e passa ao status "Aberto".

## Resultado obtido

Idem resultado esperado

## Critério de aceite

O chamado existe com ID único, status "Aberto" e todos os dados enviados pelo Acolhimento, registrado em até 90 segundos.

## Observações
---
