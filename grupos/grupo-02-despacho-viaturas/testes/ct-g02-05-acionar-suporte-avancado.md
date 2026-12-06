# CT-G02-05 — Acionar suporte avançado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-05 |
| **Requisitos rastreados** | RF-G02-06, RF-G02-08 |
| **Caso de uso** | UC-G02-02 |
| **Tipo** | funcional / exceção |
| **Prioridade** | alta |

## Objetivo

Verificar a criação de despacho de apoio USA para o mesmo chamado e o registro C5.

## Pré-condições

- Há chamado com atendimento em curso e uma solicitação de suporte avançado.
- Uma USA está disponível, com equipe completa.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Chamado | `CH-202` com despacho inicial ativo |
| Recurso de apoio | `USA-02`, equipe com Médico, Enfermeiro e Condutor Socorrista |
| Alternativa negativa | Equipe USA sem um dos papéis obrigatórios |

## Passos

1. Solicitar apoio avançado para o chamado em atendimento.
2. Confirmar a USA elegível e informar a justificativa.
3. Repetir com a equipe incompleta.
4. Consultar despachos, estados e publicações C2/C5.

## Resultado esperado

- A USA completa cria novo despacho `APOIO_AVANCADO` vinculado ao mesmo `chamado_id`.
- A viatura passa a `Deslocando para Sinistro`; C2 é publicado a G3 e C5 registra `SUPORTE_AVANCADO_ACIONADO` para G6.
- A equipe incompleta é recusada sem criar despacho nem alterar estado.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

Somente USA disponível com equipe completa pode ser confirmada; o apoio mantém o
chamado original e produz o evento C5 correspondente.

## Observações

Base: RF-G02-06/08, RN-03, contratos C2/C5, UC-G02-02 e DS-G02-02.
