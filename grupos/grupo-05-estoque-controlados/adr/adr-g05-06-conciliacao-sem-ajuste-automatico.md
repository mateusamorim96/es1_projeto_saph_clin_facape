# ADR-G05-06 — Conciliação registra divergências sem ajuste automático

## Status

`proposto`

Data: 2026-12-08 (revisão documental)

Decisores: Lucas Almeida Costa, Luiz Gustavo Carvalho Sena de Miranda e Ariel Jéfte Da Silva Almeida.

## Contexto

O RF-G05-07 exige comparação entre estoque físico e consumo registrado. O tema do G05 pergunta como conciliar sobra ou falta de opioide. O ADR-G05-05 original já proíbe ajustes automáticos e prevê o evento `ESTOQUE_CONCILIADO`. RN-08 impede disponibilizar lote vencido ou suspeito e RN-09 exige rastreabilidade de ações sensíveis.

## Decisão

O sistema registra uma conferência por maleta e lote com saldo de referência, contagem física, responsável, horário e diferença (físico menos registrado). Sobra ou falta fica registrada para análise farmacêutica. A conciliação não altera saldo automaticamente. Se houver necessidade de regularização, uma ação separada, justificada e validada pelo farmacêutico registra `MovimentacaoEstoque` de ajuste vinculada à divergência, sem apagar o histórico e sem tornar lote irregular utilizável. O resultado é disponibilizado para publicação ao G06 conforme o alinhamento previsto no ADR-G05-04.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Substituir saldo pelo valor contado | Regularização rápida | Oculta causa e pode disponibilizar item irregular | Contradiz a decisão original e rastreabilidade |
| B. Apenas exibir a diferença | Modelo simples | Não preserva a ocorrência para investigação | Não responde adequadamente à sobra/falta |
| C. Registrar divergência e ajuste separado autorizado (escolhida) | Preserva histórico e responsabilidade | Exige registro de conciliação e análise humana | — |

## Consequências

**Positivas**

- Permite identificar sobra e falta de controlado e investigar movimentações.
- Mantém o registro da conferência mesmo após eventual ajuste.
- Fornece base para indicador de divergência do G06.

**Negativas / custos**

- O modelo precisa representar o resultado da conciliação e suas divergências.
- Divergências não desaparecem automaticamente; exigem análise e decisão farmacêutica.
- A contagem deve usar referência temporal coerente, inclusive se ocorrer movimentação durante a conferência.
- Procedimento físico de devolução/descarte não foi detalhado nas fontes e requer definição institucional.

**Impactos em outros grupos**

- G06 recebe resultado de conciliação conforme acordo do ADR-G05-04; cálculo de indicadores permanece com G06.
- G03 pode fornecer referências de consumo, sem mudança unilateral de C4.

## Como verificar

UC-G05-05, DS-G05-05, diagrama de atividades e CT-G05-04: saldo 3 versus físico 2 deve gerar falta de 1 sem alteração automática de saldo. Complementar com sobra, ausência de divergência e ajuste autorizado rastreável. Validar o registro estrutural e a representação de evento com G06.
