# CT-G03-10 — Correção de sinal vital preserva a versão original

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-10 |
| **Requisito rastreado** | RF-G03-04 |
| **Caso de uso** | UC-G03-02 (FA-04) |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Garante que a correção de um sinal vital cria nova versão, mantém a original no histórico e preserva
autor e motivo da correção.

## Pré-condições

- Ficha `F1` em `EM_PREENCHIMENTO`.
- `RegistroSinaisVitais` `V1`: frequência cardíaca 82 bpm, `ocorrido_em` 14:02, autor `A1`.
- O mesmo profissional está autenticado para corrigir.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| valor original | 82 bpm |
| valor corrigido | 88 bpm |
| `motivo_correcao` | leitura incorreta do monitor |
| `substitui_id` | `V1` |

## Passos

1. A equipe seleciona `V1` e registra a correção para 88 bpm, com o motivo.
2. Consulta o histórico do registro na ficha.
3. Consulta o último `sinais_vitais` usado pelo C3.
4. Tenta apagar `V1` ou editar o valor original.

## Resultado esperado

- A correção cria `V2`, com `versao = 2`, `substitui_id = V1`, `motivo_correcao` e autor da correção.
- `V1` permanece no histórico com 82 bpm e o autor original.
- O C3 usa o valor vigente (88 bpm), não o valor corrigido no lugar.
- Não existe caminho de exclusão nem de edição que altere `V1`.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-06. Evidências: ADR-G03-02; dicionário de dados,
seções 2.2 e 2.3 (`versao`, `substitui_id`, `motivo_correcao`, cadeia linear e último registro
vigente alimentando o C3); UC-G03-02, FA-04.

## Critério de aceite

Passa se o valor original, o autor e o motivo permanecem e o C3 usa a versão vigente. Falha se houver
sobrescrita ou perda do valor original.

## Observações

A correção no lugar é proibida porque criaria uma trilha paralela à auditoria de G6 (ADR-G03-02).
