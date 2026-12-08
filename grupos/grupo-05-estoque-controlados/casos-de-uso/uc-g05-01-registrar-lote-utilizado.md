# UC-G05-01 — Registrar Consumo em Campo

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-01 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | EquipeIntervencao |
| **Atores secundários** | G03 — Telemedicina e Prontuário; FarmaceuticoHospitalar; G06 — Auditoria |
| **Objetivo** | Registrar o consumo informado pelo campo e efetuar uma única baixa por item, lote e maleta, preservando o vínculo com o atendimento. |
| **Requisitos rastreados** | RF-G05-01, RF-G05-02, RF-G05-03, RF-G05-04, RF-G05-05, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- Existe atendimento/prontuário ativo no G03.
- A equipe está identificada e possui uma maleta vinculada.
- O ator possui perfil compatível com o atendimento.

## Pós-condições

- **Sucesso:** O consumo é vinculado ao prontuário, responsável e lote; uma única saída reduz o saldo correspondente. Para controlado, a saída referencia autorização válida e gera evento C5. A necessidade de reposição é avaliada.
- **Falha:** A saída não é confirmada; o saldo não sofre baixa indevida e a inconsistência é informada. O fato clínico informado permanece sob responsabilidade do G03.

## Fluxo principal

1. A equipe informa o consumo no contexto do atendimento.
2. O sistema recebe o contrato C4 (`consumo_farmaco`) proveniente do G03.
3. O sistema valida os campos obrigatórios do C4 e a quantidade positiva.
4. O sistema identifica a maleta vinculada ao atendimento e o item informado.
5. O sistema verifica se o consumo já está associado a uma saída registrada.
6. O sistema executa UC-G05-06 — Validar Lote e Validade (`<<include>>`).
7. O sistema identifica se o item é controlado.
8. Para item não controlado, o sistema registra a `MovimentacaoEstoque` de saída e reduz o saldo correspondente em uma única operação consistente.
9. O sistema verifica a necessidade de reposição após a baixa.
10. O sistema confirma o registro do consumo e apresenta o saldo resultante.

## Fluxos alternativos

### FA-01 — Consumo de item controlado

- **Condição:** No passo 7, o item exige autorização farmacêutica.
- **Passos:**
  1. O sistema executa a extensão UC-G05-02 para validar a autorização previamente registrada e concluir a saída controlada.
  2. O sistema associa a movimentação resultante ao consumo informado.
- **Reconvergência / estado final:** Retorna ao passo 9, sem realizar a baixa do passo 8 novamente.

### FA-02 — Consumo já associado a uma saída

- **Condição:** No passo 5, existe saída inequívoca para o mesmo consumo.
- **Passos:**
  1. O sistema confere item, lote, maleta, quantidade, responsável e prontuário.
  2. O sistema devolve a referência da movimentação existente, sem nova baixa nem novo evento de dispensação.
- **Reconvergência / estado final:** Encerra com confirmação do registro existente; se os dados divergirem, aplica FE-04.

### FA-03 — Reposição necessária

- **Condição:** No passo 9, o saldo utilizável do item na maleta é menor ou igual ao estoque mínimo (no limite, apenas sinalização até definição de quantidade positiva).
- **Passos:**
  1. O sistema executa UC-G05-03 no ponto de extensão após a baixa.
  2. O sistema informa a situação da solicitação.
- **Reconvergência / estado final:** Retorna ao passo 10; eventual falha na solicitação não desfaz o consumo.

## Fluxos de exceção

### FE-01 — Dados inválidos ou identificação ausente

- **Condição:** O C4 está incompleto, a quantidade não é positiva ou a maleta/item/lote não é identificado.
- **Passos:**
  1. O sistema rejeita a baixa e informa a inconsistência.
  2. O sistema registra a tentativa sensível quando aplicável.
- **Estado final:** Sem saída nova; a equipe pode corrigir os dados.

### FE-02 — Lote vencido ou travado

- **Condição:** UC-G05-06 retorna condição sanitária impeditiva.
- **Passos:**
  1. O sistema impede a saída.
  2. O sistema preserva a indisponibilidade registrada pelo UC-G05-06/UC-G05-04, sem repetir a mesma ação de travamento.
  3. O sistema registra o motivo da negativa para auditoria quando se tratar de ação sensível.
- **Estado final:** Saldo físico registrado não é reduzido; lote permanece indisponível.

### FE-03 — Saldo insuficiente ou autorização inválida

- **Condição:** Não há saldo suficiente ou o UC-G05-02 retorna negativa.
- **Passos:**
  1. O sistema informa o motivo da recusa.
  2. O sistema preserva a negativa registrada no fluxo de origem, sem criar evento duplicado.
- **Estado final:** Sem nova baixa; a equipe trata a ocorrência com o farmacêutico.

### FE-04 — Consumo conflitante

- **Condição:** A referência de saída existente não corresponde aos dados informados.
- **Passos:**
  1. O sistema impede a duplicação da baixa.
  2. O sistema encaminha a divergência ao farmacêutico para análise.
- **Estado final:** Registro existente preservado; nenhuma segunda saída.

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
| RN-07 | FA-01 e FE-03 — autorização válida antes da saída de controlado. |
| RN-08 | Passo 6 e FE-02 — lote vencido ou suspeito não é utilizável. |
| RN-09 | FA-01 e exceções sensíveis — evento C5 conforme ADR-G05-04. |
| RN-11 | Pré-condições e FE-06 — acesso restrito ao papel necessário. |
| Regra derivada — ADR-G05-02 | Uma saída por dispensação/consumo; autorização e baixa não são operações de saída independentes. |
| Regra derivada — ADR-G05-05 | Reposição automática abaixo do mínimo; ao atingir o mínimo, sinaliza necessidade. |

## Relacionamentos

- `<<include>>` UC-G05-06 — obrigatório para validar uma nova saída.
- Recebe `<<extend>>` de UC-G05-02 no ponto de extensão do passo 7, quando o item é controlado.
- Recebe `<<extend>>` de UC-G05-03 no passo 9, quando há necessidade de reposição.
- Recebe `<<extend>>` de UC-G05-04 quando a equipe sinaliza suspeita diretamente durante o manuseio, antes de uma nova saída; se UC-G05-06 já registrou a condição, não se repete a ação.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Consumo / prontuário | `item_id`, `lote`, `quantidade`, `via`, `horario`, `responsavel_id`, `prontuario_id` | C4 — G03 |
| Maleta / ItemEstoque / Lote | Identificadores, unidade, estoque mínimo, classificação controlado/comum, validade, saldo e status | G05 |
| MovimentacaoEstoque | Identificador, tipo, quantidade, data/hora, maleta, lote, responsável, referência ao prontuário, via e autorização quando aplicável | G05; referências C4 |
| Evento sensível | Campos C5; `CONTROLADO_DISPENSADO` apenas para ação de controlado, conforme resultado | G05 → G06 |

O evento C5 contém `evento_id` imutável, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado` e `justificativa` quando exigida. A designação do evento segue o catálogo; a correspondência com o enum `tipo` segue o ADR-G05-04.

## Critérios de aceite

- [ ] Consumo válido de uma unidade reduz o saldo uma única vez.
- [ ] Consumo de controlado não é confirmado sem autorização compatível e registrada.
- [ ] Lote vencido, travado ou com saldo insuficiente não sofre baixa.
- [ ] Os sete campos obrigatórios do C4 são preservados nas referências da movimentação.
- [ ] Reapresentar um consumo inequivocamente vinculado à saída existente não reduz novamente o saldo.
- [ ] A falha de entrega ao G06 não desfaz a saída local.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-01 | ItemEstoque, Lote, Maleta, MovimentacaoEstoque | DS-G05-01 | CT-G05-01 |
| RF-G05-02 | Lote, Maleta, MovimentacaoEstoque | DS-G05-01, DS-G05-03 | CT-G05-01, CT-G05-03 |
| RF-G05-03 | Lote, ItemEstoque | DS-G05-01, DS-G05-02 | CT-G05-02, CT-G05-03 |
| RF-G05-04 | AutorizacaoDispensacao, MovimentacaoEstoque | DS-G05-01, DS-G05-03 | CT-G05-01, CT-G05-02 |
| RF-G05-05 | ItemEstoque, Lote, Maleta | DS-G05-04 | CT-G05-04 |
| RF-G05-08 | MovimentacaoEstoque, AutorizacaoDispensacao, Lote | DS-G05-01, DS-G05-03 | CT-G05-01, CT-G05-02 |

## Observações de consistência

O C4 atual não possui identificador único de consumo. O vínculo inequívoco com a saída deve ser definido na modelagem interna; não se presume que a igualdade de quantidade e lote prove duplicidade. Se for necessário acrescentar um identificador ao C4, a mudança exige acordo com G03 e ADR. CT-G05-01 deve trocar a referência antiga de `include` para a extensão condicional. As sequências e classes citadas são vínculos a revisar, não evidência de que já representam estes fluxos.
