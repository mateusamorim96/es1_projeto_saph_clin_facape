# CT-G02-04 — Validar ciclo de vida da viatura

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-04 |
| **Requisito rastreado** | RF-G02-05 |
| **Caso de uso** | UC-G02-03 |
| **Tipo** | funcional / fronteira |
| **Prioridade** | alta |

## Objetivo

Verificar que as mudanças de estado respeitam o ciclo definido e registram cada transição.

## Pré-condições

- Uma viatura está `Disponível` e não possui despacho ativo.
- O diagrama de estados define o ciclo e as transições permitidas.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Sequência válida | `Disponível` → `Deslocando para Sinistro` → `No Local` → `Em Trânsito p/ Hospital` → `Em Descontaminação/Reposição` → `Disponível` |
| Variação inválida | `Disponível` → `No Local` |

## Passos

1. Aplicar as transições da sequência válida, registrando cada evento.
2. Tentar pular de `Disponível` diretamente para `No Local`.
3. Consultar o histórico e a disponibilidade para novo despacho.

## Resultado esperado

- Cada transição válida é registrada em `HistoricoEstadoViatura`.
- A transição que pula etapas é bloqueada.
- A viatura em descontaminação/reposição não pode ser alocada até voltar a `Disponível`.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

O modelo permite somente as transições do diagrama de estados e mantém histórico
para todas as transições aceitas.

## Observações

Base: RF-G02-05, UC-G02-03, diagrama-estados-viatura e DS-G02-03.
