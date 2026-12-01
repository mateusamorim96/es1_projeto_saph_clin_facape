# UC-G06-05 — Auditar Acesso a Prontuário

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-05 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Auditor |
| **Atores secundários** | G3 (origem dos eventos `PRONTUARIO_ACESSADO`) |
| **Objetivo** | Verificar se cada acesso à ficha pré-hospitalar foi feito por quem tinha necessidade de atendimento (RN-11) |
| **Requisitos rastreados** | RF-G06-16, RF-G06-17 |
| **Prioridade** | essencial |

## Pré-condições

- O G3 publica `PRONTUARIO_ACESSADO` a cada abertura da ficha (contrato C5,
  catálogo mínimo de `arquitetura-modular.md` §4).
- Os eventos operacionais do mesmo chamado estão na trilha.

## Pós-condições

- **Sucesso:** cada acesso do período fica classificado como "justificado" ou
  com alerta `ACESSO_SEM_VINCULO`; o resultado da auditoria gera
  `TRILHA_CONSULTADA` com finalidade `AUDITORIA_INTERNA`.
- **Falha:** auditoria não executada; tentativa registrada com resultado `NEGADO`.

## Fluxo principal

1. O auditor solicita a auditoria de acessos de um período.
2. O sistema **verifica o perfil de acesso** do auditor (UC-G06-07,
   `<<include>>`).
3. O sistema seleciona os eventos `PRONTUARIO_ACESSADO` do período.
4. Para cada acesso, o sistema procura **vínculo de atendimento**: o mesmo
   `ator_id` é autor de outro evento operacional do mesmo `chamado_id`
   (ex.: `TELEORIENTACAO_REGISTRADA`, `CONSUMO_REGISTRADO`,
   `ATENDIMENTO_INICIADO`), ou o papel é `EquipeReceptora` e há
   `LEITO_RESERVADO` para o chamado.
5. O sistema confere a janela temporal: o acesso ocorreu antes de
   `CHAMADO_ENCERRADO` ou até 24 h depois (premissa do grupo).
6. O sistema classifica o acesso como justificado.
7. O sistema apresenta o resumo: total de acessos, justificados e alertas.
8. O sistema registra a auditoria na trilha.

## Fluxos alternativos

### FA-01 — Acesso pelo próprio auditor

- **Condição:** no passo 4, o `ator_id` é um auditor que acessou o dado para
  apurar um alerta.
- **Passos:** 1. O sistema procura uma `ConsultaTrilha` do mesmo auditor com
  finalidade `APURACAO_DE_ALERTA` no mesmo dia. 2. Se existir, o acesso é
  justificado.
- **Reconvergência:** retorna ao passo 6.

## Fluxos de exceção

### FE-01 — Acesso sem vínculo ou fora da janela

- **Condição:** nos passos 4 ou 5, não há vínculo, ou o acesso ocorreu mais de
  24 h após o encerramento.
- **Passos:** 1. O sistema executa **UC-G06-08 Emitir Alerta de Compliance**
  (`<<extend>>`) com tipo `ACESSO_SEM_VINCULO`, severidade ALTA e o
  `evento_id` do acesso como evidência.
- **Estado final:** alerta `Aberto`; o auditor decide se procede (UC-G06-10).

### FE-02 — Perfil sem permissão

- **Condição:** no passo 2, o usuário não é auditor.
- **Passos:** 1. O sistema nega e registra `TRILHA_CONSULTADA` com `NEGADO`.
- **Estado final:** nenhum dado exibido.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-11 | passos 4 e 5 — acesso só com necessidade de atendimento |
| RN-09 | passo 8 — a própria auditoria é auditável |
| LGPD art. 6º, III, VII e X | necessidade, segurança e responsabilização |

## Relacionamentos

- `<<include>>` **UC-G06-07 Verificar Perfil de Acesso** — obrigatório porque a
  auditoria expõe quem acessou o dado de qual paciente.
- `<<extend>>` por **UC-G06-08 Emitir Alerta de Compliance** — opcional,
  somente quando o acesso não tem vínculo (FE-01).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| EventoAuditoria | `PRONTUARIO_ACESSADO` e eventos de vínculo | trilha (G1–G5) |
| AlertaCompliance | `ACESSO_SEM_VINCULO` | este módulo |

## Critérios de aceite

- [ ] Cada `PRONTUARIO_ACESSADO` do período recebe exatamente uma classificação.
- [ ] Acesso sem vínculo sempre gera alerta com o evento como evidência.
- [ ] A auditoria não exibe conteúdo da ficha, só identificadores.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-16 | `EventoAuditoria` | DS-G06-05 | CT-G06-14 |
| RF-G06-17 | `AlertaCompliance` | DS-G06-05 | CT-G06-14 |
