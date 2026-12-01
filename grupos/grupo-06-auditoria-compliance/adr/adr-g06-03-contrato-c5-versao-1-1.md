# ADR-G06-03 — Contrato C5 `evento_sensivel` passa à versão 1.1

## Status

`proposto` (depende de aviso aos grupos G1 a G5 no PR, conforme
`requisitos-entrega-av2.md` §6, regra 2)

Data: 2026-12-01
Decisores: integrantes do G06

## Contexto

O contrato C5 (`arquitetura-modular.md` §3) traz `tipo` com 5 valores
(`REGULACAO`, `DESPACHO`, `DISPENSACAO`, `RESERVA`, `ACESSO`) e não traz
`chamado_id`. Três requisitos do G06 não fecham com ele:

1. RF-G06-07 exige consultar a trilha **por chamado**, mas um evento de
   `DISPENSACAO` aponta para o lote, não para o chamado.
2. Os indicadores de tempo (RN-12) pareiam eventos **do mesmo chamado**.
3. O catálogo mínimo (§4) tem 11 eventos distintos (`RECUSA_ASSINADA`,
   `ITEM_TRAVADO`...) que não cabem nos 5 tipos; sem um código específico não há
   como saber qual fato ocorreu.

## Decisão

O C5 passa à **versão 1.1** com três campos adicionais: `codigo_evento`
(obrigatório, valor do catálogo do G06), `chamado_id` (obrigatório quando o
código exige, opcional nos demais) e `versao_contrato` (obrigatório); o `tipo`
ganha os valores `ASSINATURA` e `COMPLIANCE`, usados pelo próprio G06.

| Campo novo | Tipo | Obrigatório | Observação |
| --- | --- | --- | --- |
| `codigo_evento` | enum (catálogo G06) | sim | ex.: `VIATURA_DESPACHADA` |
| `chamado_id` | referência | condicional | dono: G1; obrigatório para códigos com `exige_chamado` |
| `versao_contrato` | texto | sim | `1.1` |

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A — Manter C5 v1.0 e deduzir o chamado pela entidade | nenhum grupo muda | o G6 teria de conhecer as entidades dos vizinhos (lote → prontuário → chamado), quebrando a fronteira | acoplamento indevido |
| B — Ampliar o enum `tipo` com cada evento | um campo só | mistura categoria e fato; cada evento novo altera o contrato | instável |
| C — **Campos aditivos, versão 1.1** (escolhida) | compatível: quem envia 1.0 continua funcionando na transição | os cinco grupos de origem ajustam a mensagem | — |

## Consequências

**Positivas**

- Consulta por chamado e indicadores de tempo ficam diretos.
- Novo evento entra só no catálogo, sem alterar o contrato.

**Negativas / custos**

- G1 a G5 precisam incluir `codigo_evento` e, quando aplicável, `chamado_id`.
- Período de transição: evento 1.0 é aceito com `codigo_evento` derivado do
  `tipo` (`GENERICO_<TIPO>`), fica fora dos indicadores e é contado como
  pendência de migração.

**Impactos em outros grupos**

- **G1, G2, G3, G4, G5:** publicar C5 v1.1. Mencionar no PR do G06 e abrir issue
  de aviso, conforme a regra de mudança de contrato.

## Como verificar

- Diagrama de classes: atributos `codigo_evento`, `chamado_id`,
  `versao_contrato` em `EventoAuditoria`.
- Matriz: seção "Contratos consumidos" com C5 v1.1.
- CT-G06-05 (evento sem `chamado_id` quando exigido é rejeitado).
