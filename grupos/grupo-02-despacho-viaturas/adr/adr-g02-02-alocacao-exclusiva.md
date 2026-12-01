# ADR-G02-02 — Alocação exclusiva de viatura

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | ADR-G02-02 |
| **Módulo** | G02 — Despacho e Frota de Viaturas |
| **Decisão** | Alocação exclusiva de viatura |
| **Status** | aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Tiago Natanael do Vale Rodrigues, João Miguel dos Santos Barros Barbosa, João Borges |

## Contexto

Uma viatura não pode participar de dois despachos ativos simultaneamente (RN-04
em [`docs/contexto-do-sistema.md`](../../../docs/contexto-do-sistema.md)). A consulta
de viaturas disponíveis e a confirmação são ações separadas; dois reguladores
podem selecionar a mesma unidade antes de qualquer confirmação. A USA também
exige equipe completa, conforme RN-03.

## Decisão

No momento da confirmação, o G2 valida novamente o estado `Disponível`, a
ausência de despacho ativo e a disponibilidade/composição da equipe; a mudança de
estado e a criação do despacho são tratadas como uma única decisão lógica.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| Confiar somente na lista exibida ao regulador | Fluxo simples | A lista pode ficar desatualizada e permitir corrida entre confirmações | Não garante RN-04 nem RNF-G02-02 |
| Permitir despacho e corrigir conflitos depois | Evita rejeição imediata | Pode deixar ocorrência sem recurso e exige desfazer estado parcial | Compromete segurança operacional e consistência |

## Consequências

**Positivas**

- A regra impede dupla alocação mesmo sob confirmações concorrentes.
- Uma falha de validação não cria despacho nem altera parcialmente o estado da viatura.

**Negativas / custos**

- A confirmação pode ser recusada quando outra operação consumir a viatura primeiro; a fila precisa ser atualizada para o regulador.
- A solução de implementação deverá oferecer exclusão/atomicidade, sem fixar tecnologia nesta especificação.

**Impactos em outros grupos**

- Sem alteração de contrato. G3 recebe apenas despachos confirmados; G6 audita o resultado conforme C5.

## Como verificar

CT-G02-07 é o teste de fronteira/concorrência: duas confirmações pela mesma
viatura resultam em no máximo um despacho ativo. CT-G02-02 verifica o caminho
normal. A decisão é representada em DS-G02-01 e no diagrama de estados.
