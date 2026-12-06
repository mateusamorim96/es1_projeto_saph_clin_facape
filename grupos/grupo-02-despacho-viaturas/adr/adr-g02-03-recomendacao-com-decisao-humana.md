# ADR-G02-03 — Recomendação operacional com decisão humana

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | ADR-G02-03 |
| **Módulo** | G02 — Despacho e Frota de Viaturas |
| **Decisão** | Recomendação operacional com decisão humana |
| **Status** | aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Tiago Natanael do Vale Rodrigues, João Miguel dos Santos Barros Barbosa, João Borges |

## Contexto

O G2 recebe a prioridade clínica do G1 e recomenda o tipo de suporte conforme o
catálogo RF-G02-02: USA para VERMELHO/LARANJA e USB para AMARELO/VERDE/AZUL. As
viaturas compatíveis são ordenadas por distância/ETA. A escolha operacional
pertence ao Médico Regulador; uma divergência precisa de justificativa, conforme
UC-G02-01 e o RNF-G02-05.

## Decisão

O sistema apresenta recomendações ordenadas por compatibilidade e proximidade,
mas deixa a confirmação ao Médico Regulador e exige justificativa quando a
escolha divergir da recomendação.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| Despacho automático da primeira viatura recomendada | Menos interações | Remove a decisão do regulador e não cobre exceções clínicas/operacionais | A decisão de alocação é do Médico Regulador |
| Lista sem ordenação ou recomendação | Simples de apresentar | Não orienta escolha por gravidade e proximidade | Contraria RF-G02-02 e aumenta a carga de decisão |

## Consequências

**Positivas**

- A classificação clínica permanece sob responsabilidade do G1.
- A recomendação reduz busca manual sem retirar autoridade do regulador.
- A justificativa registra decisões excepcionais e dá contexto à auditoria.

**Negativas / custos**

- É necessário validar compatibilidade e justificativa antes da confirmação.
- O ETA depende dos dados disponíveis no momento; não se presume tráfego em tempo real.

**Impactos em outros grupos**

- C1 não muda: prioridade e localização são consumidas como dados de entrada.
- C2 não muda: o G3 recebe somente o despacho confirmado.

## Como verificar

CT-G02-01 verifica fila e recomendação; CT-G02-02 cobre a confirmação; CT-G02-11
confere o limite de interações no protótipo da Central de Regulação.
