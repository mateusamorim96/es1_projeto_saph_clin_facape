# UC-G05-05 — Conciliar Estoque da Maleta

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-05 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao; G06 — Auditoria |
| **Objetivo** | Conferir estoque físico por lote e maleta, registrar sobra ou falta e encaminhar divergências para análise. |
| **Requisitos rastreados** | RF-G05-07, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- A maleta está disponível para conferência física.
- O farmacêutico possui acesso ao estoque da maleta.
- Existe referência de saldo registrado para a conferência.

## Pós-condições

- **Sucesso:** O resultado da conciliação identifica quantidades físicas e registradas, divergências e responsável; a conferência é registrada e o evento correspondente é encaminhado ao G06 conforme alinhamento do contrato.
- **Falha:** Conferência incompleta não é confirmada; o saldo registrado não é ajustado automaticamente.

## Fluxo principal

1. O farmacêutico seleciona a maleta.
2. O sistema obtém o saldo registrado por item e lote no momento de referência.
3. O farmacêutico realiza a contagem física dos itens, inclusive os lotes indisponíveis ainda presentes.
4. O farmacêutico informa as quantidades físicas por item e lote.
5. O sistema valida a completude da contagem e as identificações.
6. O sistema compara quantidade física com saldo registrado por item e lote.
7. O sistema calcula a diferença (quantidade física menos saldo registrado).
8. O sistema registra o resultado da conciliação, responsável e horário.
9. O sistema atualiza a data da última conferência após conclusão.
10. O sistema registra e encaminha `ESTOQUE_CONCILIADO` para G06 conforme ADR-G05-04.
11. O sistema apresenta o resultado ao farmacêutico.

## Fluxos alternativos

### FA-01 — Sem divergências

- **Condição:** No passo 7, a diferença de cada item/lote é zero.
- **Passos:**
  1. O sistema classifica a conferência como sem divergência.
- **Reconvergência / estado final:** Retorna ao passo 8.

### FA-02 — Sobra ou falta de item, inclusive controlado

- **Condição:** No passo 7, a diferença não é zero.
- **Passos:**
  1. O sistema registra a diferença com sinal: positiva para sobra e negativa para falta.
  2. O sistema identifica o item, lote, maleta e movimentações relacionadas.
  3. O farmacêutico analisa a ocorrência, confere os registros e documenta sua conclusão ou necessidade de investigação.
  4. O sistema mantém a divergência registrada sem modificar automaticamente o saldo.
- **Reconvergência / estado final:** Retorna ao passo 8; eventual regularização exige ação específica autorizada e justificada.

### FA-03 — Necessidade de regularização após análise

- **Condição:** O farmacêutico conclui que existe necessidade de correção de estoque.
- **Passos:**
  1. O farmacêutico registra a decisão, a justificativa e o responsável.
  2. O sistema permite registrar uma movimentação de ajuste validada, preservando o histórico e vinculando a divergência.
  3. O sistema impede ajuste negativo superior ao saldo ou disponibilização de lote irregular.
- **Reconvergência / estado final:** A regularização é ação posterior registrada separadamente; não é uma correção automática da conciliação.

### FA-04 — Necessidade de reposição identificada

- **Condição:** Após análise, existe necessidade operacional de recompor a maleta.
- **Passos:**
  1. O farmacêutico inicia o UC-G05-03 com os dados da necessidade.
- **Reconvergência / estado final:** A reposição segue sua própria aprovação e efetivação; o registro da divergência permanece.

## Fluxos de exceção

### FE-01 — Maleta inexistente

- **Condição:** A maleta informada não está cadastrada.
- **Passos:**
  1. O sistema informa a inconsistência.
  2. O sistema impede a conferência da maleta incorreta.
- **Estado final:** Nenhuma conciliação concluída.

### FE-02 — Contagem incompleta ou inválida

- **Condição:** Faltam contagens, a unidade é incompatível ou existe quantidade negativa.
- **Passos:**
  1. O sistema identifica os dados inconsistentes.
  2. O sistema solicita a correção sem concluir a conferência.
- **Estado final:** Conferência não concluída; saldo preservado.

### FE-03 — Item ou lote sem correspondência

- **Condição:** Um item físico não possui identificação correspondente no estoque registrado.
- **Passos:**
  1. O sistema registra a ocorrência como divergência de identificação.
  2. O sistema encaminha ao farmacêutico para análise sem incorporar o item automaticamente ao saldo disponível.
- **Estado final:** Ocorrência vinculada à conferência; não há ajuste indevido.

### FE-04 — Saldo alterado durante conferência

- **Condição:** Existe movimentação após o momento de referência que compromete a comparação.
- **Passos:**
  1. O sistema identifica a alteração.
  2. O farmacêutico reconcilia as movimentações do intervalo ou refaz a contagem com nova referência.
- **Estado final:** Sem conclusão inconsistente até nova comparação.

### FE-05 — G06 indisponível

- **Condição:** A entrega do evento falha após o registro da operação ou tentativa.
- **Passos:**
  1. O sistema mantém o resultado local e o evento a entregar.
  2. O sistema sinaliza a situação da entrega.
  3. O sistema reenvia o mesmo evento com o mesmo `evento_id` e horário do fato.
- **Estado final:** A operação local conserva seu resultado; a reentrega não repete a movimentação nem cria novo evento.

### FE-06 — Perfil sem permissão

- **Condição:** O ator não possui perfil ou necessidade de acesso à informação solicitada.
- **Passos:**
  1. O sistema nega a operação.
  2. O sistema registra a tentativa sensível, sem expor dados clínicos desnecessários.
- **Estado final:** Nenhuma movimentação ou alteração de domínio é realizada.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RF-G05-07 | Passos 2 a 8 — comparação física versus registrada por lote. |
| RN-09 | Passo 10 — evento sensível de conciliação. |
| Regra derivada — ADR-G05-06 | Divergências não alteram saldo automaticamente; ajuste somente por ação autorizada, justificada e rastreável. |
| RN-08 | Ajustes e conferência não liberam lote vencido ou sob suspeita. |

## Relacionamentos

- UC-G05-01 e UC-G05-02 fornecem as movimentações usadas como referência para a conferência; não são inclusões obrigatórias.
- UC-G05-03 pode ser iniciado por necessidade de reposição após análise do farmacêutico.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Maleta / ItemEstoque / Lote | Identificadores, saldo registrado, unidade, validade, status, data da última conferência | G05 |
| MovimentacaoEstoque | Tipo, quantidade, data/hora, responsável e justificativa | G05 |
| Resultado da conciliação / divergência (registros a modelar) | Identificador, maleta, item, lote, saldo de referência, quantidade física, diferença, horário, responsável e situação de análise | G05 |
| Evento sensível | Campos C5; designação `ESTOQUE_CONCILIADO` conforme acordo com G06 | G05 → G06 |

O evento C5 contém `evento_id` imutável, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado` e `justificativa` quando exigida. A designação do evento segue o catálogo; a correspondência com o enum `tipo` segue o ADR-G05-04.

## Critérios de aceite

- [ ] Saldo esperado 3 e contagem física 2 geram diferença -1 (falta de 1 unidade).
- [ ] Saldo esperado 3 e contagem física 4 geram diferença +1 (sobra de 1 unidade).
- [ ] Contagem igual ao saldo gera divergência zero.
- [ ] Divergências ficam registradas para análise farmacêutica sem ajuste automático.
- [ ] Ajuste posterior possui justificativa e responsável e preserva a conferência original.
- [ ] O resultado é rastreável ao evento de conciliação sem duplicação por reentrega.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-07 | Maleta, ItemEstoque, Lote, MovimentacaoEstoque | DS-G05-05 | CT-G05-04 |
| RF-G05-08 | Maleta, MovimentacaoEstoque | DS-G05-05 | CT-G05-04 |

## Observações de consistência

O procedimento físico de devolução/descarte de sobra de controlado não está especificado nas fontes; o modelo limita-se à indisponibilização sanitária quando necessária, registro, investigação e ajuste autorizado. O resultado de conciliação e suas divergências ainda precisam ser representados no modelo estrutural. A designação `ESTOQUE_CONCILIADO` já consta no README, mas exige alinhamento com G06.
