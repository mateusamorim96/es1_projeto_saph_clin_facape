# Dicionário de Dados: G01 Regulação e Triagem

SAPH-Clin · Módulo M1 — Regulação e Despacho de Urgência · Entregável 2 (Modelagem Estrutural)

Este dicionário descreve semanticamente as classes, atributos, enumeração e relacionamentos do diagrama de classes de domínio do grupo G01.

## 1. Classes

### 1.1 Chamado

Registro único de uma ocorrência de emergência, aberto por um TASI a partir da ligação de um solicitante. Concentra o ciclo de vida da ocorrência no módulo G01 e liga todas as triagens feitas sobre ela.

| Atributo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `idChamado` | int | Sim | Identificador único do chamado. |
| `dataHoraAbertura` | DateTime | Sim | Data e hora em que o TASI abriu o chamado. Preenchido pelo sistema. |
| `localizacao` | String | Sim | Local da ocorrência informado pelo solicitante. |
| `queixaPrincipal` | String | Sim | Motivo principal da ligação, descrito com o vocabulário do glossário do domínio (RNF-G01-05). |
| `status` | StatusChamado | Sim | Estado atual do chamado no ciclo de vida. |
| `motivoCancelamento` | String | Só se cancelado | Justificativa do cancelamento. Obrigatório para cancelar (UC-G01-04). |
| `dataHoraCancelamento` | DateTime | Só se cancelado | Momento do cancelamento. Preenchido pelo sistema. |

| Operação | Descrição |
| --- | --- |
| `cancelar(motivo, responsavel)` | Altera o status para `CANCELADO` e registra motivo, responsável e data/hora. Só é permitida se o status for `ABERTO` ou `EM_TRIAGEM`. |

### 1.2 Solicitante

Pessoa que faz a ligação e comunica a ocorrência. Não é necessariamente a vítima: pode ser um familiar, uma testemunha ou o próprio paciente.

| Atributo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `idSolicitante` | int | Sim | Identificador único do solicitante. |
| `nome` | String | Sim | Nome informado pelo solicitante. |
| `telefone` | String | Sim | Telefone de contato. Dado pessoal protegido por perfil de acesso (RNF-G01-03, LGPD). |

### 1.3 Triagem

Registro de uma avaliação de risco feita sobre um chamado. Cada reclassificação cria uma nova triagem, sem apagar as anteriores, e esse conjunto forma o histórico (RN-02).

| Atributo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `idTriagem` | int | Sim | Identificador único da triagem. |
| `dataHora` | DateTime | Sim | Momento do registro. Preenchido pelo sistema. |
| `justificativa` | String | Na reclassificação | Justificativa clínica. Obrigatória na reclassificação (UC-G01-03, FE-01). |
| `tipoTriagem` | String | Sim | Indica se é a triagem inicial ou uma reclassificação. |

A triagem mais recente do chamado é a **classificação atual**. Essa informação não fica guardada no `Chamado`, para que o histórico não se perca.

### 1.4 ClassificacaoRisco

Nível de risco do Protocolo de Manchester que uma triagem pode atribuir. É uma tabela de referência, com os cinco níveis fixos.

| Atributo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `idClassificacao` | int | Sim | Identificador único do nível. |
| `nivel` | String | Sim | Nome do nível de prioridade. |
| `cor` | String | Sim | Cor do protocolo: Vermelho, Laranja, Amarelo, Verde ou Azul. |
| `descricao` | String | Não | Descrição clínica do nível. |

### 1.5 ProfissionalRegulacao (abstrata)

Superclasse com os dados comuns aos profissionais que operam o módulo. Não é instanciada diretamente.

| Atributo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `idProfissional` | int | Sim | Identificador único do profissional. |
| `nome` | String | Sim | Nome completo. |
| `matricula` | String | Sim | Matrícula interna. Identifica o TASI, que não tem CRM. |
| `ativo` | boolean | Sim | Indica se o profissional pode atuar. |

### 1.6 TASI

Telefonista Auxiliar de Regulação Médica. Atende a ligação, coleta os dados básicos e abre o chamado. **Não decide conduta clínica nem atribui prioridade.** Herda todos os atributos de `ProfissionalRegulacao` e não tem atributos próprios.

### 1.7 MedicoRegulador

Médico responsável pela triagem e pela reclassificação segundo o Protocolo de Manchester. É o único profissional que se liga à `Triagem`. Herda os atributos de `ProfissionalRegulacao`.

| Atributo | Tipo | Obrigatório | Descrição |
| --- | --- | --- | --- |
| `crm` | String | Sim | Número de registro no Conselho Regional de Medicina. |
| `ufCrm` | String | Sim | Estado do registro. Junto com o número, identifica o médico. |

## 2. Enumeração

### StatusChamado

Estados possíveis do chamado, conforme o ciclo de vida definido pelo professor.

| Valor | Descrição | Alterado por |
| --- | --- | --- |
| `ABERTO` | Chamado criado pelo TASI, ainda sem triagem. | G01 |
| `EM_TRIAGEM` | Médico Regulador avaliando o risco. | G01 |
| `VIATURA_DESPACHADA` | Viatura designada ao chamado. | G02 |
| `EM_ATENDIMENTO` | Equipe atendendo no local. | G03 |
| `ENCERRADO` | Atendimento concluído. | Outros módulos |
| `CANCELADO` | Chamado cancelado com motivo registrado. | G01 |

O cancelamento só é permitido nos estados `ABERTO` e `EM_TRIAGEM` (UC-G01-04).

## 3. Relacionamentos

| Relacionamento | Classes | Multiplicidade | Descrição |
| --- | --- | --- | --- |
| realiza | Solicitante → Chamado | 1 para 0..\* | Um solicitante pode fazer vários chamados. Cada chamado tem um solicitante. |
| abre | TASI → Chamado | 1 para 0..\* | O TASI que registrou a ocorrência. Todo chamado tem um TASI de abertura. |
| possui histórico | Chamado → Triagem | 1 para 0..\* | Um chamado acumula todas as triagens e reclassificações. Pode não ter nenhuma enquanto está `ABERTO`. |
| recebe | Triagem → ClassificacaoRisco | 0..\* para 1 | Cada triagem atribui um nível de risco. Um nível pode ser usado em várias triagens. |
| realiza | MedicoRegulador → Triagem | 1 para 0..\* | Toda triagem tem um médico responsável (RN-02). |
| cancelado por | Chamado → ProfissionalRegulacao | 0..\* para 0..1 | Quem cancelou o chamado (TASI ou Médico Regulador). Vazio se o chamado não foi cancelado. |
| duplicado de | Chamado → Chamado | 0..\* para 0..1 | Liga um chamado repetido ao chamado original da mesma ocorrência (RF-G01-04). |
| herança | ProfissionalRegulacao ← TASI, MedicoRegulador | Generalização | TASI e Médico Regulador são tipos de profissional de regulação. |

## 4. Regras que o modelo garante

| Regra | Como o modelo atende |
| --- | --- |
| RN-02: a prioridade não é sobrescrita sem justificativa e responsável | A `Triagem` é uma entidade com histórico, ligada ao `MedicoRegulador`, e tem `justificativa`. |
| O TASI não classifica risco | Só o `MedicoRegulador` se liga à `Triagem`. |
| Histórico completo de classificações (RF-G01-06) | Associação `Chamado` 1 — 0..\* `Triagem`. |
| Cancelamento com motivo e responsável (RF-G01-05) | Atributos de cancelamento no `Chamado` e associação "cancelado por". |

## 5. Pontos a confirmar com o grupo

- **Valores de `tipoTriagem`:** descritos aqui como "inicial ou reclassificação", mas essa regra foi uma interpretação. Confirmar se o grupo adotou esses valores.
- **Estados de outros grupos:** a coluna "Alterado por" da enumeração é uma sugestão. Alinhar com os grupos G02 e G03 se eles realmente mudam esses estados.
