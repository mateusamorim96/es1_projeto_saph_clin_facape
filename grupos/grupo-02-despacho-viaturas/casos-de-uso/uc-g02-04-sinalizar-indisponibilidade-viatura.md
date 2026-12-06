# UC-G02-04 — Sinalizar Indisponibilidade da Viatura

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G02-04 |
| **Módulo** | G02 — Despacho e Frota de Viaturas |
| **Ator primário** | EquipeIntervencao |
| **Atores secundários** | MedicoRegulador, Módulo de Auditoria (G6) |
| **Objetivo** | Registrar a indisponibilidade operacional de uma viatura por falha mecânica, sinistro, desfalque de equipe ou necessidade de descontaminação/manutenção, bloqueando novas alocações até sua regularização. |
| **Requisitos rastreados** | RF-G02-05, RF-G02-07, RF-G02-08 |
| **Prioridade** | essencial |

## Pré-condições

- A `Viatura` está cadastrada na frota ativa do módulo G2 e não se encontra previamente marcada como `Baixada / Em Manutenção`.
- O solicitante (`EquipeIntervencao` ou `MedicoRegulador`) está autenticado no sistema com permissão para atualizar o estado da frota.

## Pós-condições

- **Sucesso:** O estado da `Viatura` é alterado para `Indisponível / Em Manutenção` (ou `Em Descontaminação/Reposição`, conforme o motivo), a unidade é removida da fila de despacho ativo, um registro com motivo e timestamp é salvo e, caso haja despacho em andamento afetado, o `MedicoRegulador` é alertado para remanejamento.
- **Falha:** O estado anterior da `Viatura` é mantido e nenhuma alteração é persistida.

## Fluxo principal

1. A EquipeIntervencao ou o MedicoRegulador seleciona a `Viatura` no painel de frota ou terminal móvel e aciona a opção de sinalizar indisponibilidade.
2. O sistema solicita a categoria do motivo (ex.: falha mecânica, acidente/avaria, desfalque de equipe, falta de insumos ou descontaminação) e a justificativa detalhada.
3. O ator preenche o motivo, a justificativa obrigatória e confirma a operação.
4. O sistema verifica se a `Viatura` possui algum `Despacho` ativo no momento.
5. Como a `Viatura` não está vinculada a um despacho ativo, o sistema altera imediatamente seu estado para `Indisponível / Em Manutenção`, bloqueando-a para futuras consultas de disponibilidade (`UC-G02-05`).
6. O sistema registra o evento de alteração de estado na trilha de auditoria e exibe a confirmação na tela.

## Fluxos alternativos

### FA-01 — Viatura com despacho ativo em andamento (remanejamento emergencial)

- **Condição:** No passo 4, o sistema identifica que a `Viatura` está vinculada a um `Despacho` ativo (ex.: pane mecânica durante o deslocamento para o sinistro).
- **Passos:**
  1. O sistema altera o estado da `Viatura` para `Indisponível / Em Manutenção` e desvincula a unidade do `Despacho` atual.
  2. O sistema dispara alerta crítico na tela do MedicoRegulador informando o `chamado_id` afetado e a necessidade de alocação imediata de outra viatura (`UC-G02-01`).
  3. O sistema publica o evento sensível `VIATURA_INDISPONIVEL_EM_DESPACHO` (Contrato C5) para o módulo G6.
- **Reconvergência:** retorna ao passo 6 do fluxo principal.

### FA-02 — Retorno da viatura ao estado Disponível após regularização

- **Condição:** Uma viatura previamente marcada como `Indisponível / Em Manutenção` ou `Em Descontaminação/Reposição` conclui o reparo ou higienização e está apta a operar.
- **Passos:**
  1. O MedicoRegulador ou responsável pela frota seleciona a viatura e aciona a opção `Liberar Viatura para Operação`.
  2. O sistema valida se há equipe ativa vinculada à unidade (`UC-G02-05`).
  3. O sistema atualiza o estado da `Viatura` para `Disponível` e a reintegra à lista de despacho.
- **Reconvergência:** encerra o fluxo alternativo com a viatura apta para novos chamados.

## Fluxos de exceção

### FE-01 — Tentativa de registro sem motivo ou justificativa

- **Condição:** No passo 3, o ator tenta confirmar a indisponibilidade sem selecionar uma categoria de motivo ou deixando a justificativa em branco.
- **Passos:**
  1. O sistema rejeita a submissão e destaca os campos obrigatórios pendentes.
  2. O sistema solicita o preenchimento do motivo e da justificativa antes de prosseguir.
- **Estado final:** O estado da `Viatura` permanece inalterado até o envio válido dos dados.

## Regras de negócio aplicadas

| Regra | Descrição |
| --- | --- |
| Bloqueio de Despacho | Viaturas nos estados `Indisponível / Em Manutenção` ou `Em Descontaminação/Reposição` não podem ser listadas nem selecionadas em `UC-G02-01` ou `UC-G02-02`. |
| Justificativa Obrigatória | Toda transição manual para indisponibilidade exige motivo categorizado e justificativa textual para rastreabilidade operacional. |
| Evento Sensível C5 | Caso a indisponibilidade ocorra durante um despacho ativo, o sistema deve emitir evento sensível para o módulo G6 e notificar o MedicoRegulador. |

## Relacionamentos

- Não possui relacionamentos obrigatórios de `<<include>>` ou `<<extend>>` no diagrama principal.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Viatura | `viatura_id`, `placa`, `tipo`, `estado` | G2 |
| RegistroIndisponibilidade | `registro_id`, `viatura_id`, `motivo`, `justificativa`, `registrado_por`, `data_hora` | G2 |
| Despacho | `despacho_id`, `chamado_id`, `status` (quando afetado) | G2 |

## Critérios de aceite

- [ ] Uma viatura sinalizada como indisponível deixa imediatamente de aparecer como opção de despacho.
- [ ] O sistema impede o registro de indisponibilidade sem motivo e justificativa preenchidos.
- [ ] Se a viatura estiver em atendimento/deslocamento ativo, o MedicoRegulador recebe alerta imediato para despachar outra unidade e o evento é auditado no G6.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G02-05 | `Viatura`, `RegistroIndisponibilidade` | DS-G02-04 | CT-G02-06 |
| RF-G02-07 | `Viatura`, `Despacho` | DS-G02-04 | CT-G02-06 |
| RF-G02-08 | `Viatura` | DS-G02-04 | CT-G02-07 |