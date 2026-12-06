# CT-G02-06 — Tratar indisponibilidade de frota

## Identificação

| Campo | Valor |
| --- | --- |
| **Requisito rastreado** | RF-G02-07 |
| **Caso de uso** | UC-G02-01, UC-G02-02 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Verificar a resposta operacional quando não há viatura compatível disponível.

## Pré-condições

- O chamado requer tipo de suporte definido pelo catálogo.
- Não existe viatura compatível disponível com equipe apta.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Chamado | `CH-303`, prioridade `VERMELHO` |
| Frota compatível | Nenhuma USA disponível com equipe completa |
| Conduta escolhida | Redirecionar outra base ou teleorientação G3 |

## Passos

1. Solicitar recomendação/seleção para o chamado.
2. Registrar a indisponibilidade de viatura compatível.
3. Selecionar uma conduta e inserir justificativa textual.
4. Tentar confirmar sem justificativa.

## Resultado esperado

- O Médico Regulador recebe alerta crítico; o chamado permanece na fila sem viatura alocada.
- A conduta escolhida e justificativa são registradas.
- A tentativa sem justificativa é recusada.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

Não há despacho sem recurso compatível; qualquer decisão de exceção fica registrada
com justificativa textual.

## Observações

Base: RF-G02-07, UC-G02-01 FE-01, UC-G02-02 FE-01 e DS-G02-04.
