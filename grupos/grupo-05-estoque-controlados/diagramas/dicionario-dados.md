# Dicionário de Dados — G05

## 1. Identificação

| Campo | Descrição |
|---|---|
| **Projeto** | SAPH-Clin |
| **Grupo** | G05 — Estoque de Fármacos Controlados |
| **Módulo** | M3 — Gestão de Recursos Críticos e Estoque Finitivo |
| **Artefato** | E4 — Dicionário de Dados |
| **Versão** | 1.0 |

## 2. Objetivo

Este documento apresenta o dicionário de dados do módulo G05 — Estoque de Fármacos Controlados, descrevendo as entidades, atributos, tipos de dados, finalidades e restrições utilizadas na modelagem do sistema.

O objetivo é padronizar a compreensão das informações utilizadas no controle de estoque das maletas de emergência, considerando itens, lotes, validade, movimentações e autorizações de dispensação.

O documento foi elaborado com base no diagrama de classes do G05.

## 3. Entidades do módulo

O módulo G05 possui cinco entidades principais:

| Entidade | Descrição |
|---|---|
| ItemEstoque | Representa os medicamentos e insumos cadastrados no estoque. |
| Lote | Representa os lotes dos itens, permitindo controlar validade, quantidade disponível e situação. |
| Maleta | Representa a maleta de emergência que armazena os itens utilizados pelas equipes de intervenção. |
| MovimentacaoEstoque | Registra as entradas, saídas e ajustes realizados no estoque. |
| AutorizacaoDispensacao | Registra as solicitações e autorizações relacionadas à dispensação de medicamentos controlados. |

## 4. Dicionário de atributos

### 4.1. Entidade: ItemEstoque

**Descrição:** representa os medicamentos e insumos cadastrados no estoque do módulo, armazenando informações de identificação, descrição, unidade de medida, estoque mínimo e situação.

| Atributo | Tipo de dado | Obrigatório | Descrição |
|---|---|---|---|
| idItem | Integer | Sim | Identificador único do item no estoque. |
| nome | String | Sim | Nome do medicamento ou insumo. |
| descricao | String | Não especificado | Descrição complementar do item. |
| unidadeMedida | String | Sim | Unidade utilizada para controlar a quantidade do item. |
| estoqueMinimo | Integer | Sim | Quantidade mínima definida para o controle de reposição. |
| status | String | Sim | Situação atual do item no estoque. |

**Restrições e observações:**
- `idItem` identifica o item de forma única.
- `estoqueMinimo` é utilizado para verificar a necessidade de reposição.
- `status` permite representar a situação do item no estoque.
- O item deve estar associado aos seus respectivos lotes para permitir o controle de validade e quantidade disponível.

### 4.2. Entidade: Lote

**Descrição:** representa um lote de determinado item do estoque, permitindo controlar sua identificação, fabricação, validade, quantidade disponível e situação sanitária.

| Atributo | Tipo de dado | Obrigatório | Descrição |
|---|---|---|---|
| idLote | Integer | Sim | Identificador único do lote. |
| numeroLote | String | Sim | Número de identificação do lote do fabricante. |
| dataFabricacao | Date | Sim | Data de fabricação do lote. |
| dataValidade | Date | Sim | Data de validade do lote. |
| quantidadeDisponivel | Integer | Sim | Quantidade disponível do lote no estoque. |
| status | String | Sim | Situação atual do lote. |

**Restrições e observações:**
- `idLote` identifica o lote de forma única.
- `numeroLote` permite identificar o lote do fabricante.
- `dataValidade` deve ser utilizada para impedir o consumo ou a dispensação de lotes vencidos.
- `quantidadeDisponivel` deve ser atualizada conforme as movimentações de estoque.
- `status` representa a situação do lote.

**Estados identificados na máquina de estados:**

| Estado | Descrição |
|---|---|
| Disponivel | Lote válido e com saldo disponível. |
| Vencido | Lote cuja data de validade foi atingida. |
| Travado | Lote bloqueado após confirmação de bloqueio com motivo. |
| Esgotado | Lote cuja quantidade disponível chegou a zero. |

### 4.3. Entidade: Maleta

**Descrição:** representa a maleta de emergência utilizada pelas equipes de intervenção, permitindo identificar sua localização, situação e última conferência.

| Atributo | Tipo de dado | Obrigatório | Descrição |
|---|---|---|---|
| idMaleta | Integer | Sim | Identificador único da maleta. |
| Identificacao | String | Sim | Identificação da maleta no sistema. |
| localizacao | String | Sim | Localização atual da maleta. |
| status | String | Sim | Situação atual da maleta. |
| dataUltimaConferencia | Date | Não especificado | Data da última conferência do estoque da maleta. |

**Restrições e observações:**
- `idMaleta` identifica a maleta de forma única.
- `Identificacao` permite reconhecer a maleta.
- `localizacao` identifica onde a maleta está armazenada ou disponibilizada.
- `status` representa a situação operacional da maleta.
- `dataUltimaConferencia` auxilia no acompanhamento das conferências realizadas.

### 4.4. Entidade: MovimentacaoEstoque

**Descrição:** registra as movimentações realizadas no estoque, permitindo acompanhar entradas, saídas e ajustes nas quantidades dos itens.

| Atributo | Tipo de dado | Obrigatório | Descrição |
|---|---|---|---|
| idMovimentacao | Integer | Sim | Identificador único da movimentação. |
| tipo | String | Sim | Tipo da movimentação realizada. |
| quantidade | Integer | Sim | Quantidade movimentada. |
| dataHora | DateTime | Sim | Data e horário em que a movimentação ocorreu. |
| justificativa | String | Não especificado | Motivo ou justificativa da movimentação. |

**Restrições e observações:**
- `idMovimentacao` identifica a movimentação de forma única.
- `tipo` permite identificar se ocorreu uma entrada, saída ou ajuste.
- `quantidade` representa o valor movimentado.
- `dataHora` permite manter o histórico cronológico das operações.
- `justificativa` registra o motivo da movimentação quando aplicável.
- Toda movimentação deve preservar a rastreabilidade do estoque.

**Operações previstas na entidade:**
- `registrarEntrada()`
- `registrarSaida()`
- `registrarAjuste()`
- `consultarHistorico()`
- `validarMovimentacao()`

### 4.5. Entidade: AutorizacaoDispensacao

**Descrição:** representa o registro de solicitação e autorização farmacêutica para dispensação de medicamentos controlados, mantendo as informações do responsável e da decisão tomada.

| Atributo | Tipo de dado | Obrigatório | Descrição |
|---|---|---|---|
| idAutorizacao | Integer | Sim | Identificador único da autorização. |
| dataHora | DateTime | Sim | Data e horário do registro da autorização. |
| justificativa | String | Sim | Justificativa associada à solicitação ou decisão. |
| status | String | Sim | Situação atual da autorização. |
| responsavelAutorizacao | String | Sim | Identificação do responsável pela autorização. |

**Restrições e observações:**
- `idAutorizacao` identifica a autorização de forma única.
- `dataHora` registra quando a autorização foi solicitada ou processada.
- `justificativa` documenta o motivo relacionado à dispensação.
- `status` representa a situação da autorização.
- `responsavelAutorizacao` identifica o profissional responsável.
- A dispensação de medicamento controlado depende de autorização registrada, conforme RN-07 e RNF-G05-03.

**Operações previstas na entidade:**
- `solicitacao()`
- `autorizar()`
- `rejeitar()`
- `revogar()`
- `consultarStatus()`

## 5. Relacionamentos entre as entidades

Os relacionamentos abaixo seguem as cardinalidades apresentadas no diagrama de classes do G05.

| Entidade de origem | Entidade relacionada | Cardinalidade apresentada |
|---|---|---|
| ItemEstoque | Lote | 1 para 0..* |
| Maleta | MovimentacaoEstoque | 1 para 0..* |
| Lote | MovimentacaoEstoque | 0..* para 0..* |
| Lote | AutorizacaoDispensacao | 0..* para 0..* |
| AutorizacaoDispensacao | MovimentacaoEstoque | 1 para 0..* |

**Observação:** as cardinalidades devem ser interpretadas conforme as associações representadas no diagrama de classes. Os detalhes de implementação e as chaves estrangeiras deverão ser definidos na modelagem de dados, caso sejam exigidos.

## 6. Regras gerais de integridade dos dados

As seguintes regras devem ser respeitadas no módulo:

1. Todo item cadastrado deve possuir identificação única.
2. Cada lote deve possuir identificação e número de lote.
3. A data de validade deve ser considerada nas operações de consumo e dispensação.
4. Lotes vencidos ou travados não podem ser utilizados em operações de consumo ou dispensação.
5. A quantidade disponível do lote deve refletir as movimentações realizadas.
6. A dispensação de medicamentos controlados exige autorização farmacêutica registrada.
7. As movimentações devem possuir identificação, tipo, quantidade e data/hora.
8. As operações sensíveis devem preservar a rastreabilidade necessária para auditoria.
9. O controle de estoque deve considerar a associação entre item, lote e maleta.

## 7. Relação com os requisitos

| Requisito | Entidades relacionadas | Finalidade |
|---|---|---|
| RF-G05-01 | ItemEstoque, Lote, Maleta, MovimentacaoEstoque | Registrar e controlar o consumo de itens por lote. |
| RF-G05-02 | ItemEstoque, Lote, Maleta, MovimentacaoEstoque, AutorizacaoDispensacao | Controlar saldo e registrar dispensação com autor e vínculo ao prontuário. |
| RF-G05-03 | ItemEstoque, Lote | Validar validade e impedir utilização de lotes vencidos ou travados. |
| RF-G05-04 | AutorizacaoDispensacao | Registrar autorização farmacêutica para medicamentos controlados. |
| RF-G05-05 | ItemEstoque, Lote, Maleta, MovimentacaoEstoque | Apoiar a identificação da necessidade de reposição. |
| RF-G05-06 | ItemEstoque, Lote | Permitir o controle de itens vencidos ou sob suspeita sanitária. |
| RF-G05-07 | Maleta, ItemEstoque, Lote, MovimentacaoEstoque | Apoiar a conciliação entre estoque físico e registrado. |
| RF-G05-08 | MovimentacaoEstoque, Lote, AutorizacaoDispensacao | Apoiar a rastreabilidade das operações e eventos sensíveis. |

## 8. Considerações finais

O dicionário de dados documenta as cinco entidades de domínio definidas para o módulo G05, descrevendo seus atributos, tipos e responsabilidades.

Essas informações servem como referência para a implementação futura do módulo e para manter a consistência entre o diagrama de classes, os casos de uso, os diagramas comportamentais, os testes e a matriz de rastreabilidade.

O documento deverá ser atualizado caso ocorram alterações aprovadas no modelo de classes ou nos requisitos do módulo.