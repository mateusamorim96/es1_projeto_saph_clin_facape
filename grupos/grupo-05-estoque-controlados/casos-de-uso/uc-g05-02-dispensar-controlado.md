# UC-G05-02 — Dispensar Controlado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-02 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao; G03; G06 — Auditoria |
| **Objetivo** | Autorizar e registrar a dispensação de controlado por lote, impedindo baixa sem autorização válida. |
| **Requisitos rastreados** | RF-G05-02, RF-G05-03, RF-G05-04, RF-G05-08 |
| **Prioridade** | essencial |

## Pré-condições

- O farmacêutico possui perfil autorizado para decidir; na confirmação em campo, o responsável possui perfil compatível.
- Existe solicitação vinculada a item controlado, maleta, lote, quantidade e atendimento/prontuário.
- A equipe e o responsável pela administração são identificáveis.

## Pós-condições

- **Sucesso:** A autorização é registrada e vinculada à saída única, quando os dados do consumo estão completos; o saldo é reduzido pela quantidade efetivamente dispensada e o evento C5 é registrado.
- **Falha:** Não há nova saída indevida; a negativa ou falha sensível é registrada e o saldo permanece inalterado.

## Fluxo principal

1. O farmacêutico consulta a solicitação de dispensação.
2. O sistema identifica item controlado, maleta, lote, quantidade e prontuário.
3. O sistema executa UC-G05-06 — Validar Lote e Validade (`<<include>>`).
4. O sistema verifica a quantidade solicitada em relação ao saldo disponível.
5. O farmacêutico analisa a solicitação e informa a quantidade autorizada e a justificativa.
6. O sistema registra `AutorizacaoDispensacao` com status autorizado, responsável, data/hora e referências à solicitação.
7. O sistema verifica a existência dos dados de consumo C4 e a correspondência com a autorização registrada.
8. O sistema revalida validade, estado sanitário, saldo e saldo autorizado antes de confirmar a saída.
9. O sistema registra uma única movimentação de saída vinculada à autorização e reduz o saldo do lote na maleta pela quantidade efetiva.
10. O sistema registra e encaminha `CONTROLADO_DISPENSADO` ao G06 conforme C5.
11. O sistema confirma a dispensação e fornece a referência da movimentação ao UC-G05-01 quando chamado como extensão.

## Fluxos alternativos

### FA-01 — Autorização já registrada

- **Condição:** O caso é acionado a partir do UC-G05-01 para confirmar consumo com autorização previamente registrada.
- **Passos:**
  1. O sistema localiza a autorização compatível.
  2. O sistema verifica status, item, lote, maleta, prontuário e quantidade ainda autorizada.
- **Reconvergência / estado final:** Retorna ao passo 3 para validar o lote, seguindo diretamente aos passos 7 a 11, sem criar nova autorização. Se não existir autorização anterior ao consumo, aplica FE-02.

### FA-02 — Dispensação parcial

- **Condição:** No passo 4, há saldo positivo menor que o solicitado.
- **Passos:**
  1. O sistema apresenta a quantidade disponível.
  2. O farmacêutico decide autorizar quantidade menor ou rejeitar a solicitação.
  3. O sistema registra a quantidade aprovada; a confirmação do consumo deve respeitar a quantidade aprovada.
- **Reconvergência / estado final:** Retorna ao passo 6 se autorizada; se rejeitada, aplica FA-03.

### FA-03 — Autorização rejeitada

- **Condição:** O farmacêutico não aprova a solicitação.
- **Passos:**
  1. O farmacêutico informa a justificativa.
  2. O sistema registra a autorização como rejeitada.
  3. O sistema registra o resultado `NEGADO` para auditoria.
- **Reconvergência / estado final:** Dispensação negada, sem baixa.

### FA-04 — Autorização antecipada

- **Condição:** No passo 7, o consumo ainda não foi informado pelo campo.
- **Passos:**
  1. O sistema mantém a autorização registrada e informa sua situação à equipe.
  2. O sistema não registra saída nesta etapa.
- **Reconvergência / estado final:** Autorização disponível para o consumo posterior; quando C4 chegar, aplica FA-01.

## Fluxos de exceção

### FE-01 — Lote inválido

- **Condição:** UC-G05-06 identifica lote vencido, travado, suspeito ou inexistente.
- **Passos:**
  1. O sistema impede a dispensação.
  2. O sistema informa o motivo e registra a tentativa negada.
- **Estado final:** Sem baixa.

### FE-02 — Autorização ausente, rejeitada, revogada ou incompatível

- **Condição:** Na entrada pela extensão ou nos passos 7 e 8, não existe autorização válida registrada antes da saída.
- **Passos:**
  1. O sistema nega a confirmação da saída.
  2. O sistema registra `NEGADO` e a justificativa correspondente.
- **Estado final:** Sem baixa; a equipe pode solicitar análise farmacêutica para operações futuras, sem autorizar retroativamente a saída já informada.

### FE-03 — Saldo insuficiente ou quantidade inválida

- **Condição:** Não há saldo para a quantidade efetiva, não existe aprovação parcial ou a quantidade excede o limite autorizado.
- **Passos:**
  1. O sistema informa a insuficiência ou incompatibilidade.
  2. O sistema impede a saída e registra a negativa.
- **Estado final:** Sem baixa indevida; o saldo e o limite autorizado são preservados.

### FE-04 — Saída já registrada

- **Condição:** O consumo está inequivocamente vinculado a uma movimentação existente.
- **Passos:**
  1. O sistema retorna a referência existente sem descontar novamente a quantidade.
- **Estado final:** Não é criada outra movimentação ou outro evento para a mesma saída.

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
| RN-07 | Passos 3, 6 a 9 — lote válido e autorização registrada antes da saída. |
| RN-08 | Passos 3 e 8 e FE-01 — proibição de saída de lote vencido ou travado. |
| RN-09 | Passo 10 e exceções — registro de eventos sensíveis. |
| RN-11 | Somente perfis com necessidade consultam as referências clínicas. |
| Regra derivada — ADR-G05-02 | A quantidade já dispensada não pode exceder a quantidade autorizada; autorização isolada não baixa estoque. |

## Relacionamentos

- `<<include>>` UC-G05-06 — validação obrigatória do lote antes da autorização/saída.
- `<<extend>>` UC-G05-01 — extensão no passo 7 quando o consumo se refere a item controlado; a extensão realiza a saída única. O farmacêutico também pode iniciar a análise da autorização antes do consumo.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| ItemEstoque / Lote / Maleta | Identificadores, classificação, validade, status, saldo por maleta | G05 |
| AutorizacaoDispensacao | `idAutorizacao`, `dataHora`, `justificativa`, `status`, `responsavelAutorizacao`, referências à maleta, item, lote, prontuário e quantidade autorizada | G05 |
| MovimentacaoEstoque | Identificador, tipo, quantidade, data/hora, via, responsável, prontuário e vínculo à autorização | G05; C4 |
| Prontuário / consumo | Campos obrigatórios do C4 | G03 |
| Evento sensível | Campos C5, designação `CONTROLADO_DISPENSADO` e resultado | G05 → G06 |

O evento C5 contém `evento_id` imutável, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado` e `justificativa` quando exigida. A designação do evento segue o catálogo; a correspondência com o enum `tipo` segue o ADR-G05-04.

## Critérios de aceite

- [ ] Sem autorização válida não existe baixa de controlado.
- [ ] A autorização parcial é registrada antes da saída e a quantidade efetiva não excede o limite aprovado.
- [ ] Uma autorização antecipada, isoladamente, não altera o saldo.
- [ ] O saldo inicial de 5 e consumo autorizado de 1 resultam em saldo 4, não 3.
- [ ] Saída contém lote, prontuário, profissional e autorização.
- [ ] A baixa em campo é modelada com alvo de até 3 s após existir autorização e dados válidos (RNF-G05-01).
- [ ] Evento de sucesso ou negativa sensível preserva resultado e autoria.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-02 | Lote, Maleta, MovimentacaoEstoque | DS-G05-03, DS-G05-01 | CT-G05-01, CT-G05-03 |
| RF-G05-03 | Lote, ItemEstoque | DS-G05-03 | CT-G05-02, CT-G05-03 |
| RF-G05-04 | AutorizacaoDispensacao, MovimentacaoEstoque | DS-G05-03 | CT-G05-01, CT-G05-02 |
| RF-G05-08 | AutorizacaoDispensacao, MovimentacaoEstoque | DS-G05-03 | CT-G05-01, CT-G05-02 |

## Observações de consistência

Não há exceção que permita dispensação sem autorização, conforme limitação já declarada no README. A extensão não autoriza retroativamente um consumo já realizado. A decisão clínica continua com G03. A quantidade autorizada e as referências necessárias ainda precisam ser incorporadas ao modelo estrutural; a regra de autorização não substitui a validação sanitária.
