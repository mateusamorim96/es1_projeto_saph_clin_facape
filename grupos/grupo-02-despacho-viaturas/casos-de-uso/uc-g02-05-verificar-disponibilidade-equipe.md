# UC-G02-05 — Verificar Disponibilidade de Equipe

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G02-05 |
| **Módulo** | G02 — Despacho e Frota de Viaturas |
| **Ator primário** | Sistema (acionado via `<<include>>` por `UC-G02-01` e `UC-G02-02`) |
| **Atores secundários** | MedicoRegulador |
| **Objetivo** | Consultar e filtrar as viaturas operacionais aptas para despacho, garantindo que apenas unidades no estado `Disponível` e com tripulação mínima completa e habilitada sejam elegíveis para alocação. |
| **Requisitos rastreados** | RF-G02-02, RF-G02-03, RF-G02-05 |
| **Prioridade** | essencial |

## Pré-condições

- Existe um fluxo solicitante ativo (`UC-G02-01`, `UC-G02-02` ou validação de liberação em `UC-G02-04`) demandando a verificação da frota.
- Os cadastros de `Viatura`, `Equipe` e escalas de plantão do módulo G2 estão acessíveis.

## Pós-condições

- **Sucesso:** O sistema retorna a lista filtrada de viaturas aptas (`Disponível` e com equipe completa compatível com o tipo `USB` ou `USA`), ordenadas por proximidade/ETA até o local do sinistro.
- **Falha:** O sistema retorna lista vazia sinalizando indisponibilidade de unidades ou equipes completas para o tipo solicitado.

## Fluxo principal

1. O caso de uso base (`UC-G02-01` ou `UC-G02-02`) aciona a verificação informando o tipo de suporte exigido (`USB`, `USA` ou ambos) e as coordenadas da `localizacao` da ocorrência.
2. O sistema consulta todas as instâncias de `Viatura` cadastradas no módulo G2 cujo estado atual seja estritamente igual a `Disponível` (descartando unidades em `Deslocando para Sinistro`, `No Local`, `Em Trânsito p/ Hospital`, `Em Descontaminação/Reposição` ou `Indisponível / Em Manutenção`).
3. Para cada `Viatura` disponível, o sistema verifica a `Equipe` vinculada ao turno atual, validando:
   - Se o status de disponibilidade da equipe está ativo;
   - Se a composição mínima obrigatória para o tipo da viatura está completa (condutor socorrista + técnico/enfermeiro para `USB`; condutor socorrista + enfermeiro + médico intervencionista para `USA`).
4. O sistema descarta automaticamente qualquer viatura cuja equipe esteja incompleta ou com restrição operacional.
5. O sistema calcula a distância e o tempo estimado de chegada (ETA) de cada viatura apta até a `localizacao` do chamado e retorna a lista ordenada da mais próxima para a mais distante.

## Fluxos alternativos

### FA-01 — Filtragem exclusiva para Unidade de Suporte Avançado (USA)

- **Condição:** No passo 1, a solicitação tem origem em `UC-G02-02` (Acionar Suporte Avançado) ou em chamado de prioridade máxima (`Vermelho`) que exige suporte avançado.
- **Passos:**
  1. O sistema restringe a consulta exclusivamente a viaturas do tipo `USA`.
  2. O sistema valida a presença obrigatória de médico intervencionista e enfermeiro ativos na escala da `ViaturaUSA`.
- **Reconvergência:** retorna ao passo 4 do fluxo principal.

### FA-02 — Validação de equipe na liberação de viatura (`UC-G02-04`)

- **Condição:** O fluxo é acionado durante a reativação de uma viatura que estava em manutenção ou descontaminação.
- **Passos:**
  1. O sistema verifica apenas se a viatura específica possui equipe completa associada antes de autorizar a transição para `Disponível`.
  2. Caso a equipe esteja completa, retorna validação positiva sem necessidade de cálculo de ETA.
- **Reconvergência:** encerra o subfluxo retornando o status de aptidão para `UC-G02-04`.

## Fluxos de exceção

### FE-01 — Nenhuma viatura disponível ou todas com equipe incompleta

- **Condição:** Nos passos 2 ou 3, nenhuma viatura atende simultaneamente aos critérios de estado `Disponível` e tripulação mínima completa.
- **Passos:**
  1. O sistema registra o resultado vazio da verificação.
  2. O sistema devolve o sinal de indisponibilidade de frota/equipe ao caso de uso chamador (`UC-G02-01` ou `UC-G02-02`) para acionamento do fluxo de contingência/exceção.
- **Estado final:** Nenhuma viatura é bloqueada ou alocada; o controle retorna ao caso de uso principal.

## Regras de negócio aplicadas

| Regra | Descrição |
| --- | --- |
| RN-02 | Somente viaturas no estado `Disponível` podem ser listadas como elegíveis para novo despacho. |
| RN-03 | Uma `USB` exige condutor e profissional de enfermagem; uma `USA` exige condutor, enfermeiro e médico intervencionista completos e ativos no plantão. |
| RN-04 | Viaturas já bloqueadas ou alocadas em outro despacho ativo são excluídas da consulta. |

## Relacionamentos

- Incluído obrigatoriamente (`<<include>>`) por `UC-G02-01` (Despachar Viatura).
- Incluído obrigatoriamente (`<<include>>`) por `UC-G02-02` (Acionar Suporte Avançado).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Viatura | `viatura_id`, `tipo` (`USB`/`USA`), `estado`, `localizacao_atual` | G2 |
| Equipe | `equipe_id`, `viatura_id`, `membros`, `status_disponibilidade` | G2 |
| Chamado | `chamado_id`, `prioridade`, `localizacao` | G1 (Contrato C1) |

## Critérios de aceite

- [ ] O sistema filtra e oculta viaturas que não estejam no estado `Disponível`.
- [ ] O sistema bloqueia a elegibilidade de qualquer `USB` ou `USA` cuja equipe mínima não esteja completa.
- [ ] A lista retornada apresenta as viaturas aptas ordenadas pelo menor ETA até o local da ocorrência.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G02-02 | `Viatura`, `Equipe` | DS-G02-01 | CT-G02-01 |
| RF-G02-03 | `Viatura`, `Equipe` | DS-G02-01, DS-G02-02 | CT-G02-02 |
| RF-G02-05 | `Viatura` | DS-G02-01 | CT-G02-03 |