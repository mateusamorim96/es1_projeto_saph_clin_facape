# CT-G03-11 — Procedimento sem horário não é gravado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-11 |
| **Requisito rastreado** | RF-G03-05 |
| **Caso de uso** | UC-G03-02 |
| **Tipo** | exceção |
| **Prioridade** | média |

## Objetivo

Garante que cada procedimento registrado tem tipo, horário do fato e responsável, e que a ausência do
horário bloqueia a gravação.

## Pré-condições

- Ficha `F1` em `EM_PREENCHIMENTO`.
- Profissional `A1` autenticado na equipe do despacho.

## Dados de entrada

| Cenário | Dados |
| --- | --- |
| a | `tipo = IMOBILIZACAO`, sem `ocorrido_em` |
| b | `tipo = IMOBILIZACAO`, `ocorrido_em = 14:05` |

## Passos

1. No cenário (a), a equipe tenta gravar o procedimento sem horário.
2. No cenário (b), informa o horário e confirma.
3. Consulta os procedimentos da ficha e os campos de cada registro.

## Resultado esperado

- (a) a gravação é bloqueada e o campo de horário é indicado como obrigatório.
- (b) o `Procedimento` é gravado com tipo, `ocorrido_em` e `responsavel_id`.
- Nenhum procedimento sem horário aparece na ficha.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-06. Evidências: RF-G03-05, critério de aceite
"procedimento sem horário não é gravado"; dicionário de dados, seção 2.4 (herda `ocorrido_em` e
`responsavel_id` de `RegistroClinico`); UC-G03-02, passo 5; DS-G03-04.

## Critério de aceite

Passa se o cenário (a) for bloqueado e o (b) gravar os três campos. Falha se um procedimento sem horário
for aceito.

## Observações

O catálogo de tipos de procedimento é premissa do grupo e será fechado com a equipe de campo; o
requisito verifica a presença do tipo, não a lista de valores.
