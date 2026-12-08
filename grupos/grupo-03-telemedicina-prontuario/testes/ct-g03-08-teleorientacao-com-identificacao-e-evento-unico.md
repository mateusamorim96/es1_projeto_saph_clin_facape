# CT-G03-08 — Teleorientação registrada com identificação do médico e evento único

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-08 |
| **Requisito rastreado** | RF-G03-01, RF-G03-02, RNF-G03-05 |
| **Caso de uso** | UC-G03-01 |
| **Tipo** | funcional / conformidade |
| **Prioridade** | alta |

## Objetivo

Garante que a teleorientação guarda autor, horário do fato, destinatário, conteúdo e identificação
profissional exigida pela norma, e que cada gravação gera exatamente um evento.

## Pré-condições

- Chamado classificado e despacho ativo (contrato C2), com `chamado_id` válido.
- Médico regulador autenticado, com nome e CRM no cadastro.
- Cenário (d) executado com G6 indisponível; os demais com G6 disponível.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `destinatario_tipo` | `EQUIPE` |
| `conteudo` | orientação sobre imobilização e transporte |
| `medico_nome`, `medico_crm` | dados do regulador autenticado |
| `evento_id` | gerado uma vez e reutilizado no reenvio |

## Passos

1. O regulador registra a teleorientação e confirma.
2. Confere os campos gravados na `Teleorientacao`.
3. Consulta o evento `TELEORIENTACAO_REGISTRADA` publicado.
4. Reenvia o mesmo evento com o mesmo `evento_id`.
5. No cenário (d), repete a gravação com G6 indisponível e observa a fila de entrega.

## Resultado esperado

- A `Teleorientacao` tem `medico_nome`, `medico_crm`, `ocorrida_em`, `destinatario_tipo`, `conteudo`
  e `emitida_por_telemedicina = verdadeiro`.
- Existe exatamente um evento por teleorientação; o reenvio do mesmo `evento_id` não cria cópia.
- Com G6 indisponível, a teleorientação é gravada e o evento fica na fila, sem bloquear o atendimento.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-06. Evidências: dicionário de dados, seções 2.6 e 2.9
(campos de identificação e `evento_id` imutável); DS-G03-01, com o ramo FE-03 de G6 indisponível;
UC-G03-01, fluxo principal e FE-03; RNF-G03-05 (identificação em 100% das teleorientações).

## Critério de aceite

Passa se os campos de identificação estão presentes, existe um único evento por teleorientação e o
reenvio é idempotente. Falha se faltar campo obrigatório ou houver evento duplicado.

## Observações

A verificação é de modelagem: não há implementação neste projeto. O alvo do RNF-G03-05 é estrutural
(campos presentes em 100% das teleorientações) e foi conferido no dicionário, não por execução de código.
