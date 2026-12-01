# ADR-G06-04 — Indicadores calculados somente a partir da trilha, com catálogo de marcos

## Status

`proposto` (amplia o catálogo de eventos; depende de aviso a G1, G2, G3 e G4)

Data: 2026-12-01
Decisores: integrantes do G06

## Contexto

A RN-12 exige medir o tempo **do chamado ao leito**, e não só até a chegada. O
risco listado no README do G06 é "compilar indicador que não fecha com os
eventos de origem". O catálogo mínimo (`arquitetura-modular.md` §4) não tem os
marcos de tempo necessários: não há evento de abertura do chamado, de início do
atendimento, de chegada ao hospital nem de leito ocupado. A tabela de
indicadores (§5) cita fontes como "C3 + C4", mas esses contratos não têm horário
de chegada nem de ocupação.

## Decisão

O sistema calcula **cada indicador exclusivamente a partir de eventos da
trilha**, pareados por `chamado_id` e ordenados por `ocorrido_em`, e o G06
amplia o catálogo com os eventos de marco abaixo, publicados pelos módulos donos
do fato.

| Código novo | Módulo dono | Fato | Usado em |
| --- | --- | --- | --- |
| `CHAMADO_ABERTO` | G1 | acolhimento iniciado | tempo de resposta, chamado→leito, RN-01 |
| `CHAMADO_ENCERRADO` | G1 | chamado encerrado ou cancelado | janela de acesso (UC-G06-05) |
| `ATENDIMENTO_INICIADO` | G2 | viatura em `No Local` | tempo de resposta, consumo por 1.000 |
| `CHEGADA_HOSPITAL` | G2 | viatura chega ao hospital | porta-leito |
| `LEITO_OCUPADO` | G4 | paciente no leito | chamado→leito, porta-leito, ocupação |
| `LEITO_LIBERADO` | G4 | leito deixa de estar ocupado | ocupação |
| `CONSUMO_REGISTRADO` | G3 | consumo de controlado registrado na ficha (C4) | divergência de estoque |
| `EVENTO_RETIFICADO` | qualquer | correção de evento (ADR-G06-01) | — |

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A — Ler os dados direto das bases dos módulos | sem eventos novos | indicador não fecha com a trilha; G6 dependeria das estruturas internas dos vizinhos | viola "acoplamento por evento" (§1) |
| B — Medir só o que o catálogo mínimo permite | sem mudança | não atende RN-12 | métrica enganosa |
| C — **Trilha + catálogo de marcos** (escolhida) | indicador reproduzível e auditável: cada valor aponta para seus eventos | quatro grupos publicam eventos novos | — |

## Consequências

**Positivas**

- Cada `MedicaoIndicador` aponta para os eventos de base (bônus da rubrica:
  rastreio até indicador de G6).
- Recalcular a mesma janela dá o mesmo resultado.

**Negativas / custos**

- Enquanto um grupo não publicar o marco, o indicador correspondente mostra
  casos incompletos.
- A divergência de estoque é medida por **pareamento** (cada
  `CONSUMO_REGISTRADO` deve ter um `CONTROLADO_DISPENSADO` do mesmo item e
  prontuário em até 24 h), não por quantidade: a conciliação quantitativa é do G5.

**Impactos em outros grupos**

- **G1:** `CHAMADO_ABERTO`, `CHAMADO_ENCERRADO`. **G2:** `ATENDIMENTO_INICIADO`,
  `CHEGADA_HOSPITAL`. **G3:** `CONSUMO_REGISTRADO`. **G4:** `LEITO_OCUPADO`,
  `LEITO_LIBERADO`.

## Como verificar

- DS-G06-06 e UC-G06-04.
- CT-G06-11 (tempo chamado→leito com evento fora de ordem e caso incompleto),
  CT-G06-13 (divergência de estoque).
