# ADR-G05-05 — Reposição é solicitada por necessidade e efetivada com autorização

## Status

`proposto`

Data: 2026-12-08 (revisão documental)

Decisores: Lucas Almeida Costa, Luiz Gustavo Carvalho Sena de Miranda e Ariel Jéfte Da Silva Almeida.

## Contexto

O RF-G05-05 determina geração de solicitação após consumo ou redução de saldo. O glossário define reposição como recomposição da maleta autorizada pelo farmacêutico. UC-G05-03 já utiliza estoque mínimo e solicitação manual. CT-G05-04 espera reposição de duas unidades após consumo de duas, mas não define o estoque mínimo.

## Decisão

O sistema avalia o saldo utilizável do item na maleta após redução. Saldo inferior ao mínimo gera solicitação pela diferença até o mínimo; saldo igual ao mínimo sinaliza necessidade e permite solicitação de quantidade positiva definida pelo farmacêutico, sem gerar quantidade zero. Acima do mínimo não há solicitação automática. Solicitação manual justificada continua disponível. Uma necessidade já coberta por solicitação aberta não é duplicada. Solicitar ou aprovar não altera o saldo; a entrada por lote ocorre apenas após autorização farmacêutica e confirmação de recebimento físico válido.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Repor automaticamente a cada consumo | Recompõe tudo que saiu | Pode gerar solicitações desnecessárias e ignora mínimo | Não preserva o filtro já definido no UC-G05-03 |
| B. Solicitação apenas manual | Controle direto do farmacêutico | Pode atrasar identificação da necessidade | Não atende o fluxo automático de RF-G05-05 |
| C. Regra de mínimo com solicitação manual e aprovação (escolhida) | Combina automação e controle | Exige definir mínimo e registrar estados da solicitação | — |

## Consequências

**Positivas**

- Identifica necessidade sem alterar saldo antes da entrega.
- Permite acompanhamento da reposição e evita solicitação duplicada.
- Mantém controle por lote na entrada.

**Negativas / custos**

- O grupo precisa definir o estoque mínimo por item e representar a solicitação no diagrama de classes/dicionário.
- A reposição depende da autorização e recebimento físico.
- A regra de quantidade até o mínimo e o tratamento de igualdade são refinamentos propostos, a validar com o grupo.

**Impactos em outros grupos**

- G03 continua informando consumo por C4; nenhuma alteração de contrato é assumida.
- Nenhum novo evento de reposição é imposto ao G06 nesta decisão.

## Como verificar

UC-G05-03, DS-G05-04 e CT-G05-04. Ajustar o teste para explicitar saldo inicial 5, mínimo 5, consumo 2, saldo 3 e necessidade 2. Verificar também saldo igual/acima do mínimo, aprovação, rejeição e recebimento. Esta decisão conserva o identificador ADR-G05-05 original; a conciliação foi separada em ADR-G05-06.
