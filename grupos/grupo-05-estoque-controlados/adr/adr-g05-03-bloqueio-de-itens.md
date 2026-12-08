# ADR-G05-03 — Lote vencido ou suspeito fica imediatamente indisponível

## Status

`proposto`

Data: 2026-12-08 (revisão documental)

Decisores: Lucas Almeida Costa, Luiz Gustavo Carvalho Sena de Miranda e Ariel Jéfte Da Silva Almeida.

## Contexto

RN-08 determina travamento imediato de item vencido ou sob suspeita sanitária; RN-09 exige registro imutável das ações sensíveis. O modelo original possui estados `Disponivel`, `Vencido`, `Travado` e `Esgotado`, e o CT-G05-05 exige motivo para travamento manual. A sinalização de campo não pode deixar o lote disponível enquanto se aguarda avaliação farmacêutica.

## Decisão

O sistema mantém os quatro estados já definidos: `Disponivel`, `Vencido`, `Travado` e `Esgotado`. Suspeita identificada torna o lote `Travado` imediatamente, inclusive quando registrada pela equipe; vencimento torna o lote `Vencido` e igualmente indisponível. O bloqueio registra motivo, autor/origem e horário, sem reduzir o saldo físico. Solicitação manual sem motivo, quando não há condição sanitária conhecida, é negada; uma suspeita já identificada permanece impeditiva e pode ter o motivo detalhado posteriormente. O farmacêutico avalia o lote sem liberação automática. Conforme CT-G05-03, adota-se provisoriamente validade até o fim da data indicada e alerta entre 0 e 30 dias; a hipótese ainda depende de confirmação pelo grupo/professor.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Bloqueio apenas após aprovação farmacêutica | Centraliza decisões | Mantém item suspeito utilizável durante espera | Viola RN-08 |
| B. Bloqueio integral dos lotes do item | Implementação conceitual simples | Retira lotes sem relação com a suspeita | Perde seletividade por lote |
| C. Bloqueio imediato por lote com motivo e histórico (escolhida) | Reduz risco e mantém rastreabilidade | Exige identificação e análise posterior | — |

## Consequências

**Positivas**

- Condição sanitária impeditiva não depende de comunicação com G06 ou confirmação posterior.
- Preserva motivo e responsável pela restrição.
- Mantém a máquina de estados original como base.

**Negativas / custos**

- Equipe e farmacêutico precisam registrar a identificação correta do lote.
- Máquina de estados e dicionário devem refletir transições imediatas e a regra de validade confirmada.
- Retirada, devolução ou descarte físico exigem procedimento institucional; não são automaticamente realizados por alteração de status.

**Impactos em outros grupos**

- G06 recebe `ITEM_TRAVADO` e resultados de tentativas sensíveis conforme C5.
- G03 recebe negativa de saída quando o lote não está apto; não há mudança unilateral no contrato C4.

## Como verificar

UC-G05-04 e UC-G05-06; DS-G05-02 e máquina de estados; CT-G05-02, CT-G05-03 e CT-G05-05. Complementar teste de suspeita sinalizada em campo e de vencimento automático, verificando indisponibilidade mesmo com G06 fora do ar. A hipótese de validade precisa de confirmação antes da entrega.
