# UC-G06-01 — Registrar Evento Sensível

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-01 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Módulo de origem (G1, G2, G3, G4 ou G5), atuando como sistema |
| **Atores secundários** | Motor de Indicadores (interno), Gestor de Alertas (interno) |
| **Objetivo** | Transformar um fato consumado em outro módulo em um registro imutável, encadeado e consultável da trilha de auditoria |
| **Requisitos rastreados** | RF-G06-01, RF-G06-02, RF-G06-06 (e, via inclusão, RF-G06-03, RF-G06-04, RF-G06-05) |
| **Prioridade** | essencial |

## Pré-condições

- O módulo de origem concluiu uma ação sensível (ex.: `VIATURA_DESPACHADA`) e
  montou a mensagem do contrato C5 `evento_sensivel` v1.1 (ADR-G06-03).
- O `codigo_evento` está cadastrado no catálogo de eventos do G06
  (README, seção "Catálogo de eventos").

## Pós-condições

- **Sucesso:** um `EventoAuditoria` é anexado à trilha com `sequencia`,
  `hash_anterior` e `hash_evento`; a origem recebe `SUCESSO`; o evento fica
  disponível para o Motor de Indicadores na próxima janela de 15 min.
- **Falha:** nada é anexado à trilha; a origem recebe `NEGADO` com o motivo e
  mantém o evento na sua fila de pendentes para corrigir e reenviar com o mesmo
  `evento_id`.

## Fluxo principal

1. O módulo de origem envia o evento sensível pelo contrato C5.
2. O sistema registra o horário de recebimento (`recebido_em`), distinto do
   horário do fato (`ocorrido_em`).
3. O sistema **valida a integridade do evento** (UC-G06-06, `<<include>>`).
4. O sistema atribui o próximo número de `sequencia` da trilha.
5. O sistema calcula o `hash_evento` a partir do conteúdo do evento e do
   `hash_evento` do registro anterior, gravado em `hash_anterior`.
6. O sistema anexa o evento à trilha em operação somente de inclusão.
7. O sistema responde `SUCESSO` à origem com `evento_id` e `sequencia`.
8. O sistema disponibiliza o evento ao Motor de Indicadores (UC-G06-04) e,
   quando o código é `PRONTUARIO_ACESSADO`, à fila de auditoria de acesso
   (UC-G06-05).

## Fluxos alternativos

### FA-01 — Reenvio idempotente

- **Condição:** no passo 3, a validação identifica `evento_id` já registrado
  com conteúdo idêntico (reenvio após timeout).
- **Passos:** 1. O sistema não cria novo registro. 2. O sistema responde
  `SUCESSO` informando a `sequencia` original.
- **Reconvergência:** encerra o caso de uso com sucesso (passo 7 sem os passos
  4 a 6).

### FA-02 — Retificação de evento

- **Condição:** a origem precisa corrigir um evento já registrado (ex.: horário
  digitado errado em campo) e envia um evento com código `EVENTO_RETIFICADO`
  que referencia o `evento_id` original e traz `justificativa`.
- **Passos:** 1. O sistema valida que o evento referenciado existe. 2. O sistema
  registra a retificação como **novo** evento (`RetificacaoEvento`); o original
  permanece intacto.
- **Reconvergência:** retorna ao passo 4.

## Fluxos de exceção

### FE-01 — G06 indisponível

- **Condição:** o receptor não responde dentro do tempo limite.
- **Passos:** 1. A origem mantém o evento em fila local e **não bloqueia o
  atendimento** (`arquitetura-modular.md`, seção 6). 2. A origem reenvia com o
  mesmo `evento_id` até receber confirmação.
- **Estado final:** sem perda de evento; o reenvio cai no fluxo principal ou no
  FA-01.

### FE-02 — Evento inválido

- **Condição:** a validação (UC-G06-06) rejeita o evento por campo obrigatório
  ausente, justificativa ausente, código desconhecido ou conteúdo clínico.
- **Passos:** 1. O sistema responde `NEGADO` com a lista de motivos. 2. Nada é
  anexado à trilha.
- **Estado final:** rejeição contada no registro técnico de recepção.

### FE-03 — Conflito de idempotência

- **Condição:** `evento_id` já registrado com conteúdo **diferente**.
- **Passos:** 1. O sistema responde `NEGADO` e preserva o registro original.
  2. O sistema **emite alerta** `CONFLITO_DE_IDEMPOTENCIA`, severidade ALTA
  (UC-G06-08, `<<extend>>`).
- **Estado final:** alerta `Aberto`; trilha inalterada.

### FE-04 — Tentativa de alterar ou excluir evento

- **Condição:** qualquer perfil ou módulo solicita alteração ou exclusão de um
  evento registrado.
- **Passos:** 1. O sistema recusa, pois a operação não existe no modelo
  (RF-G06-02). 2. O sistema emite alerta `TENTATIVA_ALTERACAO_EVENTO`,
  severidade CRITICA (UC-G06-08).
- **Estado final:** trilha inalterada; tentativa registrada como alerta.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-09 | passos 4 a 6 — ação sensível gera evento imutável com autor, ação, entidade e horário |
| RN-11 | passo 3 (via UC-G06-06) — evento não carrega conteúdo clínico (ADR-G06-02) |
| Idempotência (`arquitetura-modular.md` §6) | FA-01 e FE-03 |
| Ordem pelo horário do fato (`arquitetura-modular.md` §6) | passo 2 — `ocorrido_em` é preservado, `recebido_em` é complementar |

## Relacionamentos

- `<<include>>` **UC-G06-06 Validar Integridade do Evento** — obrigatório porque
  nenhum evento pode entrar na trilha sem conferência de campos, minimização e
  idempotência; sem essa etapa a imutabilidade gravaria erros para sempre.
- `<<extend>>` por **UC-G06-08 Emitir Alerta de Compliance** — opcional,
  ocorre somente quando a validação detecta conflito de idempotência ou
  tentativa de alteração (FE-03, FE-04).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| EventoAuditoria | `evento_id`, `codigo_evento`, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `chamado_id`, `ocorrido_em`, `resultado`, `justificativa` | contrato C5 v1.1 (G1–G5) |
| EventoAuditoria | `recebido_em`, `sequencia`, `hash_anterior`, `hash_evento` | este módulo |
| CodigoEvento | regras do código | catálogo do G06 |

## Critérios de aceite

- [ ] Evento válido gera exatamente um registro, com `sequencia` única e crescente.
- [ ] O `hash_anterior` de cada evento é igual ao `hash_evento` do evento de `sequencia` imediatamente menor.
- [ ] Reenvio com o mesmo `evento_id` e mesmo conteúdo não gera segundo registro.
- [ ] Não existe, no modelo, operação de alteração ou exclusão de evento.
- [ ] Indisponibilidade do G06 não bloqueia o atendimento no módulo de origem.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-01 | `EventoAuditoria`, `CodigoEvento` | DS-G06-01 | CT-G06-01 |
| RF-G06-02 | `EventoAuditoria`, `RetificacaoEvento`, `AlertaCompliance` | DS-G06-02 | CT-G06-02 |
| RF-G06-06 | `EventoAuditoria` | DS-G06-01 | CT-G06-01 |
