# CT-G05-01 — Dispensar controlado com autorização e lote válido

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-01 |
| **Requisito rastreado** | RF-G05-01, RF-G05-02, RF-G05-04, RF-G05-08; RNF-G05-01, RNF-G05-02, RNF-G05-03 |
| **Caso de uso** | UC-G05-01, UC-G05-02, UC-G05-06 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Verificar que o consumo de controlado com lote válido e autorização previamente registrada gera uma única baixa, preserva a rastreabilidade e comunica o evento sensível ao G06.

## Pré-condições

- `MAL-01` vinculada à equipe e ao atendimento, contendo o item controlado `MORFINA-10MG`, lote `L-2027-01`, estado `Disponivel`, saldo 5, validade futura e estoque mínimo 2.
- Prontuário `PR-01` ativo no G03; `PROF-01` identificado como `EquipeIntervencao` e `FARM-01` como `FarmaceuticoHospitalar`, ambos com permissão correspondente.
- G06 disponível no cenário principal. Não existe saída registrada para o consumo em análise.
- Os identificadores e valores são dados fictícios de teste.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `item_id` | MORFINA-10MG |
| `lote` | L-2027-01 |
| `quantidade` | 1 unidade |
| `via` | intravenosa (valor semântico do enum acordado no C4) |
| `horario` | 2026-12-08T10:00:00-03:00 |
| `responsavel_id` | PROF-01 |
| `prontuario_id` | PR-01 |
| Autorização | AUT-01, autorizada por FARM-01 às 09:59, para o mesmo item, lote, maleta, prontuário e quantidade 1 |
| Saldo inicial | 5 unidades |

## Passos

1. Registrar AUT-01 pelo UC-G05-02 antes do recebimento de C4 (FA-04); consultar o saldo.
2. Receber os sete campos do C4 pelo UC-G05-01. Resolver a maleta pelo vínculo existente, sem acrescentar campo ao contrato.
3. Validar o lote pelo UC-G05-06 e executar a extensão condicional UC-G05-02 (FA-01 do UC-G05-01), conferindo a autorização anterior ao consumo.
4. Confirmar a saída e consultar a `MovimentacaoEstoque`, o saldo do lote e o limite restante da autorização.
5. Conferir o evento `CONTROLADO_DISPENSADO` encaminhado ao G06, conforme C5.
6. Reapresentar o mesmo consumo com vínculo inequívoco à movimentação já criada (UC-G05-01, FA-02); consultar novamente o saldo, a movimentação e o evento.
7. Em execução independente, restaurar o cenário inicial e simular G06 indisponível após o registro da saída (UC-G05-02, FE-05). Restabelecer G06 e reentregar o evento; verificar a deduplicação por `evento_id`.
8. Conferir o alvo de desempenho previsto no modelo: intervalo entre recebimento dos dados válidos com autorização disponível e confirmação da baixa local. Medir efetivamente apenas quando houver meio de observar os tempos.

## Resultado esperado

- A autorização antecipada não reduz o saldo: permanece 5 até a confirmação do consumo.
- Uma única saída reduz o saldo de 5 para 4; o limite restante de AUT-01 é zero. A saída referencia AUT-01 e preserva os sete campos do C4, incluindo responsável e prontuário.
- O evento possui `evento_id`, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em` e `resultado` igual a `SUCESSO`; o mapeamento da designação para `tipo=DISPENSACAO` segue a proposta do ADR-G05-04.
- A reapresentação inequivocamente vinculada retorna a movimentação existente, sem nova baixa, consumo adicional da autorização ou novo evento de dispensação.
- Com G06 indisponível, a saída permanece confirmada, o saldo fica em 4 e o evento fica a entregar. A reentrega conserva identificador e horário do fato e não duplica o evento na auditoria nem a saída.
- O alvo do RNF-G05-01 é confirmação local em até 3 segundos, após dados válidos e autorização disponível; o tempo efetivo não pode ser demonstrado apenas pelos diagramas.

## Resultado obtido

não executado

## Critério de aceite

Passa na verificação funcional se, nos cenários principal, de repetição e de indisponibilidade, cada consumo confirmado produzir exatamente uma saída, saldo final 4, autorização com limite consumido uma vez, vínculos C4 completos e evento conforme os campos C5, com reentrega sem duplicidade. Falha se qualquer condição funcional não for satisfeita.

Para RNF-G05-01, passa somente se o intervalo medido for de até 3 segundos; falha se exceder. Sem medição, o RNF permanece não executado, e não se declara aprovação de desempenho.

## Observações

Referências: ADR-G05-01, ADR-G05-02 e ADR-G05-04; DS-G05-01 e DS-G05-03. O vínculo inequívoco é pré-condição do cenário de repetição: C4 não possui identificador único de consumo e igualdade de campos não prova duplicidade. O mapeamento C5 e a interpretação da janela de 3 segundos exigem confirmação. A sequência e o modelo estrutural ainda precisam refletir autorização, C4 e reentrega para permitir verificação integral.
