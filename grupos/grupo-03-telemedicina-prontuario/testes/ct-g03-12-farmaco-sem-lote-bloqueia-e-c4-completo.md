# CT-G03-12 — Fármaco sem lote é bloqueado e o C4 sai completo

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-12 |
| **Requisito rastreado** | RF-G03-06, RNF-G03-07 |
| **Caso de uso** | UC-G03-06, UC-G03-02 (FA-02) |
| **Tipo** | exceção / contrato |
| **Prioridade** | alta |

## Objetivo

Garante que o registro de fármaco só é gravado com lote e que o contrato C4 sai com os sete campos
obrigatórios, sem assumir a baixa de estoque de G5.

## Pré-condições

- Ficha `F1` em `EM_PREENCHIMENTO`, com `prontuario_id` conhecido.
- Item `I1` da maleta; profissional `A1` autenticado.

## Dados de entrada

| Cenário | Dados |
| --- | --- |
| a | `item_id = I1`, `quantidade = 1`, `via = INTRAVENOSA`, sem `lote` |
| b | mesmo registro com `lote = L-2026-07` e `ocorrido_em = 14:08` |

## Passos

1. No cenário (a), a equipe tenta gravar o fármaco sem lote.
2. No cenário (b), informa os campos obrigatórios e confirma.
3. Consulta o `ConsumoFarmaco` gravado e o contrato C4 publicado.
4. Confere se houve baixa de estoque no G3.

## Resultado esperado

- (a) a gravação é bloqueada e o lote é indicado como obrigatório.
- (b) o `ConsumoFarmaco` tem `item_id`, `lote`, `quantidade`, `unidade`, `via`, `ocorrido_em` e
  `responsavel_id`; o C4 sai com `prontuario_id` e os demais campos do contrato.
- O G3 não altera o estoque; a baixa por lote é de G5.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-06. Evidências: RF-G03-06; dicionário de dados,
seção 2.5 e mapa de contratos (C4); ADR-G03-02; DS-G03-04, ramo de fármaco com lote obrigatório;
UC-G03-06 e UC-G03-02, FA-02.

## Critério de aceite

Passa se o cenário (a) for bloqueado, o C4 tiver os sete campos e o G3 não fizer baixa de estoque.
Falha se o lote for opcional ou se o contrato sair incompleto.

## Observações

O catálogo de vias de administração é premissa do grupo e será fechado com G5; o contrato verifica a
presença do campo, não a lista completa de valores.
