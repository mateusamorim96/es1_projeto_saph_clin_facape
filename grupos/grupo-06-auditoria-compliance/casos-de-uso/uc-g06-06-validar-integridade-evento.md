# UC-G06-06 — Validar Integridade do Evento

> Caso de uso **incluído** por UC-G06-01. Não é iniciado diretamente por ator.

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-06 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | — (incluído em UC-G06-01) |
| **Atores secundários** | Módulo de origem (recebe o resultado) |
| **Objetivo** | Garantir que só entra na trilha evento completo, mínimo e não duplicado |
| **Requisitos rastreados** | RF-G06-03, RF-G06-04, RF-G06-05 |
| **Prioridade** | essencial |

## Pré-condições

- Evento recebido com `recebido_em` registrado (UC-G06-01, passo 2).

## Pós-condições

- **Sucesso:** evento marcado como válido, ou como duplicado idempotente.
- **Falha:** evento rejeitado com lista de motivos; nada anexado à trilha.

## Fluxo principal

1. O sistema localiza o `codigo_evento` no catálogo e obtém suas regras.
2. O sistema confere os campos obrigatórios do C5 v1.1 (`evento_id`,
   `codigo_evento`, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`,
   `ocorrido_em`, `resultado`) e, quando o código exige, `chamado_id`.
3. O sistema exige `justificativa` quando `resultado` é `NEGADO` ou `ERRO`, ou
   quando o código exige (ex.: `PRIORIDADE_RECLASSIFICADA`).
4. O sistema confere que nenhum campo pertence à lista de conteúdo clínico
   proibido (ADR-G06-02) e que a justificativa tem no máximo 500 caracteres.
5. O sistema confere que `ocorrido_em` não está no futuro (tolerância de 2 min).
6. O sistema verifica que o `evento_id` ainda não existe na trilha.
7. O sistema devolve "válido" ao UC-G06-01.

## Fluxos alternativos

### FA-01 — Duplicado idêntico

- **Condição:** no passo 6, `evento_id` existe com conteúdo idêntico.
- **Passos:** 1. O sistema devolve "duplicado idempotente".
- **Reconvergência:** UC-G06-01, FA-01.

## Fluxos de exceção

### FE-01 — Código desconhecido, campo ausente ou justificativa ausente

- **Condição:** falha nos passos 1, 2 ou 3.
- **Passos:** 1. O sistema devolve `NEGADO` com cada motivo
  (`CODIGO_DESCONHECIDO`, `CAMPO_OBRIGATORIO_AUSENTE`, `JUSTIFICATIVA_AUSENTE`).
- **Estado final:** evento não registrado.

### FE-02 — Conteúdo clínico no evento

- **Condição:** falha no passo 4.
- **Passos:** 1. O sistema devolve `NEGADO` com `CONTEUDO_NAO_PERMITIDO` e o
  nome do campo.
- **Estado final:** evento não registrado; o conteúdo recusado não é guardado.

### FE-03 — Conteúdo divergente para o mesmo `evento_id`

- **Condição:** no passo 6, `evento_id` existe com conteúdo diferente.
- **Passos:** 1. O sistema devolve `NEGADO`. 2. Dispara UC-G06-08 com
  `CONFLITO_DE_IDEMPOTENCIA`.
- **Estado final:** original preservado.

## Regras de negócio aplicadas

| Regra | Aplicação |
| --- | --- |
| RN-09 | passo 2 — autor, ação, entidade e horário obrigatórios |
| RN-02 | passo 3 — reclassificação exige justificativa |
| RN-11 | passo 4 — minimização |

## Relacionamentos

- Incluído por **UC-G06-01**.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| CodigoEvento | `exige_justificativa`, `exige_chamado` | catálogo do G06 |
| EventoAuditoria | campos do C5 | módulo de origem |

## Critérios de aceite

- [ ] Nenhum evento sem os campos obrigatórios chega à trilha.
- [ ] Nenhum campo clínico chega à trilha.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-03 | `EventoAuditoria`, `CodigoEvento` | DS-G06-02 | CT-G06-05 |
| RF-G06-04 | `EventoAuditoria` | DS-G06-02 | CT-G06-03, CT-G06-04 |
| RF-G06-05 | `EventoAuditoria` | DS-G06-02 | CT-G06-05 |
