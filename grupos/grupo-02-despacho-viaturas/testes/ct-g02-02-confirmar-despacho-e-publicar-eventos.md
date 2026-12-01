# CT-G02-02 — Confirmar despacho e publicar eventos

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-02 |
| **Requisitos rastreados** | RF-G02-03, RF-G02-08 |
| **Caso de uso** | UC-G02-01 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Verificar que a confirmação vincula uma viatura e equipe elegíveis e publica os
eventos previstos para G3 e G6.

## Pré-condições

- Chamado classificado válido está na fila.
- Viatura compatível está `Disponível`, sem despacho ativo e com equipe apta.
- O Médico Regulador está autorizado a confirmar a alocação.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Chamado | `CH-101`, prioridade `LARANJA` |
| Viatura / equipe | `USA-01` / `EQ-01`, equipe avançada completa |
| Escolha | Viatura recomendada |

## Passos

1. Selecionar o chamado e a viatura recomendada.
2. Confirmar o despacho.
3. Consultar o registro, o estado da viatura e as mensagens C2/C5 emitidas.

## Resultado esperado

- É criado um `despacho_id` único para o chamado e equipe selecionados.
- A viatura passa a `Deslocando para Sinistro` e o chamado passa a `Viatura Despachada`.
- C2 `despacho_ativo` é publicado para G3 e C5 registra `VIATURA_DESPACHADA` para G6.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

Uma confirmação produz exatamente um despacho e as duas publicações associadas,
sem mudança parcial quando a validação de disponibilidade falha.

## Observações

Base: RF-G02-03/08, contrato C2/C5, UC-G02-01, DS-G02-01 e ADR-G02-01/02.
