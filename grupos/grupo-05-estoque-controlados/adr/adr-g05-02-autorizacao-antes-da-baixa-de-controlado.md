# ADR-G05-02 — Baixa de controlado exige autorização registrada e ocorre uma única vez

## Status

`proposto`

Data: 2026-12-08 (revisão documental)

Decisores: Lucas Almeida Costa, Luiz Gustavo Carvalho Sena de Miranda e Ariel Jéfte Da Silva Almeida.

## Contexto

A RN-07 exige lote válido e autorização registrada; o RNF-G05-03 não admite dispensação sem autorização. Os UC-G05-01 e UC-G05-02 originais descrevem baixa de saldo, criando risco de duplicar a mesma saída. CT-G05-01 pressupõe autorização já registrada e saldo de 5 que passa a 4 após consumo de 1. O G03 continua responsável pelo registro clínico.

## Decisão

O sistema registra `AutorizacaoDispensacao` antes de concluir qualquer saída de controlado, vinculando farmacêutico, item, lote, maleta, prontuário, quantidade autorizada, status, justificativa e data/hora. O UC-G05-02 concentra a confirmação da saída controlada e pode preparar a autorização antes de o C4 chegar; a autorização antecipada não reduz saldo. No UC-G05-01, controlado executa a extensão UC-G05-02 e não repete a baixa; item comum realiza a própria saída. A movimentação única, a redução de saldo e o consumo do limite autorizado são consistentes entre si. Autorização rejeitada, revogada, ausente ou incompatível impede nova saída; a extensão não autoriza retroativamente consumo já informado. O histórico conserva a referência da autorização e a autoria do consumo. Se uma saída já estiver inequivocamente associada ao consumo, o sistema devolve o registro existente, sem repetir a baixa.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Baixa livre e auditoria posterior | Menor espera pelo registro | Não impede saída irregular | Viola RN-07 |
| B. Autorização como texto na movimentação | Poucos campos | Difícil verificar autoria, limite e status | Não comprova aprovação válida |
| C. Baixa independente em consumo e dispensação | Cada fluxo isolado é simples | Pode descontar a mesma saída duas vezes | Contradiz CT-G05-01 |
| D. Autorização própria e uma saída compartilhada (escolhida) | Rastreabilidade e controle do limite autorizado | Requer vínculo inequívoco e coordenação entre fluxos | — |

## Consequências

**Positivas**

- Preserva vínculo lote, profissional, prontuário e autorização.
- Permite dispensação parcial aprovada sem ultrapassar o limite.
- Evita dupla baixa entre autorização/dispensação e registro de consumo.

**Negativas / custos**

- A ausência do farmacêutico impede a confirmação da saída controlada; urgência sem autorização continua fora da modelagem.
- O alvo de 3 s do RNF-G05-01 é medido após dados válidos e autorização disponível; essa interpretação precisa ser refletida no README e nos testes.
- O modelo precisa incorporar quantidade autorizada, vínculos e mecanismo de associação inequívoca do consumo à saída. C4 não define identificador único de consumo; igualdade de campos não prova repetição.

**Impactos em outros grupos**

- G03 mantém responsabilidade clínica e fornece C4; eventual identificador adicional de consumo exige ADR e comunicação no PR.
- G06 recebe a designação de evento de dispensação e o resultado conforme ADR-G05-04, sem duplicação por reentrega.

## Como verificar

CT-G05-01 e CT-G05-02; UC-G05-01, UC-G05-02 e DS-G05-01/03. Atualizar CT-G05-01 para retirar o include de UC-G05-02, substituído por extensão condicional. Acrescentar verificação de autorização parcial, revogada e de repetição inequivocamente vinculada; não registrar esses testes como executados antes de validação.
