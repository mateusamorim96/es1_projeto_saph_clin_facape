# UC-G05-04 — Bloquear Item Vencido ou Suspeito

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-04 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao; G06 — Auditoria |
| **Objetivo** | Impedir imediatamente o uso de lote vencido ou sob suspeita sanitária e registrar motivo, autoria e horário. |
| **Requisitos rastreados** | RF-G05-03, RF-G05-06, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- Existe contexto de estoque da maleta.
- O farmacêutico ou integrante autorizado da equipe está identificado.

## Pós-condições

- **Sucesso:** O lote identificado fica indisponível para novas saídas, com motivo, autor e horário registrados; o evento `ITEM_TRAVADO` é encaminhado ao G06.
- **Falha:** Uma tentativa inválida não altera outro lote nem confirma bloqueio formal sem motivo; condição de vencimento ou suspeita já conhecida continua impeditiva.

## Fluxo principal

1. O farmacêutico identifica o item e lote por consulta, alerta ou sinalização de campo.
2. O sistema localiza o lote e a maleta correspondente.
3. O farmacêutico registra o motivo do bloqueio ou confirma o motivo de vencimento identificado pelo sistema.
4. O sistema valida o motivo e a identificação do responsável.
5. O sistema altera o estado do lote para `Travado` em caso de suspeita ou `Vencido` quando a validade expirou.
6. O sistema registra o motivo, o responsável e o horário do bloqueio no histórico, sem reduzir a quantidade física.
7. O sistema impede a seleção do lote para novas dispensações e consumos.
8. O sistema registra e encaminha `ITEM_TRAVADO` conforme C5.
9. O sistema confirma a indisponibilidade e apresenta a situação do lote ao farmacêutico.

## Fluxos alternativos

### FA-01 — Suspeita sinalizada pela equipe em campo

- **Condição:** A equipe identifica suspeita sanitária durante o consumo ou manuseio.
- **Passos:**
  1. A equipe registra o lote e o motivo observado.
  2. O sistema torna o lote imediatamente `Travado`, com motivo, autor e horário da sinalização.
  3. O sistema notifica o farmacêutico para análise posterior.
  4. O sistema registra e encaminha `ITEM_TRAVADO` para a ação de travamento.
- **Reconvergência / estado final:** Encerra com o lote indisponível; a análise farmacêutica não é condição para bloquear.

### FA-02 — Vencimento detectado na verificação de validade

- **Condição:** A data de referência ultrapassa a validade adotada no UC-G05-06.
- **Passos:**
  1. O sistema identifica o lote vencido.
  2. O sistema registra o motivo objetivo de vencimento e a origem da detecção, sem atribuir autoria humana fictícia.
- **Reconvergência / estado final:** Retorna ao passo 5 com estado `Vencido` e registro do responsável/origem da verificação.

### FA-03 — Lote já indisponível

- **Condição:** O lote já possui a mesma condição registrada.
- **Passos:**
  1. O sistema preserva a indisponibilidade e apresenta o motivo existente.
  2. O sistema evita repetir o evento da mesma alteração de estado.
- **Reconvergência / estado final:** Encerra sem duplicar a transição; novos fatos distintos podem ser registrados.

## Fluxos de exceção

### FE-01 — Tentativa manual sem motivo

- **Condição:** O farmacêutico solicita travamento sem informar motivo e não existe condição sanitária previamente identificada.
- **Passos:**
  1. O sistema rejeita o travamento formal.
  2. O sistema exige o motivo.
  3. O sistema registra `NEGADO` com justificativa.
- **Estado final:** Estado anterior preservado; se já houver condição sanitária conhecida, a indisponibilidade permanece.

### FE-02 — Lote ou item não localizado

- **Condição:** O sistema não identifica o lote no estoque indicado.
- **Passos:**
  1. O sistema informa a inconsistência.
  2. O sistema registra a tentativa sensível com resultado e justificativa quando identificável.
- **Estado final:** Nenhum outro lote é alterado.

### FE-03 — Suspeita conhecida sem detalhamento

- **Condição:** A equipe identifica suspeita, mas ainda não detalhou a causa.
- **Passos:**
  1. O sistema registra o fato objetivo informado (suspeita sanitária sinalizada) como motivo inicial e impede o uso.
  2. O sistema solicita complementação do motivo ao responsável.
- **Estado final:** Lote `Travado`; o detalhamento posterior não elimina o registro inicial.

### FE-04 — G06 indisponível

- **Condição:** A entrega do evento falha após o registro da operação ou tentativa.
- **Passos:**
  1. O sistema mantém o resultado local e o evento a entregar.
  2. O sistema sinaliza a situação da entrega.
  3. O sistema reenvia o mesmo evento com o mesmo `evento_id` e horário do fato.
- **Estado final:** A operação local conserva seu resultado; a reentrega não repete a movimentação nem cria novo evento.

### FE-05 — Perfil sem permissão

- **Condição:** O ator não possui perfil ou necessidade de acesso à informação solicitada.
- **Passos:**
  1. O sistema nega a operação.
  2. O sistema registra a tentativa sensível, sem expor dados clínicos desnecessários.
- **Estado final:** Nenhuma movimentação ou alteração de domínio é realizada.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-08 | Passos 5 a 7, FA-01 e FA-02 — indisponibilidade imediata. |
| RN-09 | Passo 8 e tentativas sensíveis — evento imutável. |
| Regra derivada — ADR-G05-03 | Bloqueio por lote, motivo obrigatório e preservação da quantidade física. |

## Relacionamentos

- `<<extend>>` UC-G05-01 — quando se identifica vencimento ou suspeita no consumo.
- `<<extend>>` UC-G05-06 — quando a verificação detecta condição sanitária impeditiva ainda não registrada.
- Pode ser iniciado diretamente pelo farmacêutico ou pela equipe autorizada, sem depender de uma tentativa de consumo.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Lote / ItemEstoque / Maleta | Identificadores, `dataValidade`, `status`, quantidade física registrada | G05 |
| Histórico de bloqueio | Motivo, autor/origem, data/hora e lote afetado | G05; MovimentacaoEstoque/histórico a detalhar |
| Evento sensível | Campos C5, `ITEM_TRAVADO`, resultado e justificativa | G05 → G06 |

O evento C5 contém `evento_id` imutável, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado` e `justificativa` quando exigida. A designação do evento segue o catálogo; a correspondência com o enum `tipo` segue o ADR-G05-04.

## Critérios de aceite

- [ ] Lote suspeito fica indisponível assim que a equipe registra a suspeita, sem esperar confirmação farmacêutica.
- [ ] Vencimento impede saída ainda que o estado anterior estivesse disponível.
- [ ] Travamento manual sem motivo e sem condição conhecida é negado.
- [ ] Bloqueio registra motivo, autoria e horário e não reduz saldo físico.
- [ ] Outros lotes válidos não são afetados por um travamento seletivo.
- [ ] A indisponibilidade do G06 não permite o uso do lote travado.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-03 | Lote, ItemEstoque | DS-G05-02, DS-G05-01 | CT-G05-02, CT-G05-03 |
| RF-G05-06 | Lote, MovimentacaoEstoque | DS-G05-02 | CT-G05-05 |
| RF-G05-08 | Lote, MovimentacaoEstoque | DS-G05-02 | CT-G05-05 |

## Observações de consistência

Mantêm-se os quatro estados originais (`Disponivel`, `Vencido`, `Travado`, `Esgotado`). A análise posterior do farmacêutico não libera automaticamente lote suspeito; retirada e destinação física seguem o procedimento institucional, fora do modelo detalhado atual. A origem automatizada do vencimento e a identificação em C5 exigem alinhamento com G06 (ADR-G05-04).
