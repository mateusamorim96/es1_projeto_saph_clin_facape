# Dicionário de Dados — G02 · Despacho e Frota de Viaturas (E4)

Complementa o diagrama `diagramas/diagrama-classes-despacho.puml` / `.png`. Cada classe e atributo do diagrama está descrita aqui, junto com as enumerações usadas como tipo.

**Fontes das regras:** README do grupo 02 (RF-G02-01..08, RNF-G02-01..04), casos de uso UC-G02-01..03, `docs/contexto-do-sistema.md` (RN-03, RN-04), `docs/arquitetura-modular.md` (contratos C1, C2, C5) e `docs/temas-grupos.md` (entidades centrais do G2).

**Convenções**
- **Obrigatório:** Sim = sempre preenchido. Não = pode ficar vazio. Cond. = obrigatório sob a condição descrita.
- Atributos com sufixo `_id` são identificadores únicos gerados pelo sistema.
- Atributos marcados `readOnly` pertencem a outro módulo e são apenas consumidos pelo G2.

---

## 1. Visão geral das classes

| Classe | Tipo | Módulo dono | Requisitos relacionados |
|---|---|---|---|
| Viatura | Abstrata | G2 | RF-G02-02, 03, 05, 06 |
| ViaturaUSB | Concreta (herda de Viatura) | G2 | RF-G02-02 |
| ViaturaUSA | Concreta (herda de Viatura) | G2 | RF-G02-02, 06; RN-03 |
| Base | Concreta | G2 | RF-G02-02, 07 |
| Equipe | Concreta | G2 | RF-G02-03, 04; RN-03 |
| MembroEquipe | Concreta | G2 | RF-G02-03; RN-03 |
| Despacho | Concreta | G2 | RF-G02-03, 04, 06, 08; RN-04 |
| HistoricoEstadoViatura | Concreta | G2 | RF-G02-05 |
| RegistroIndisponibilidade | Concreta | G2 | RF-G02-07 |
| Chamado | Referência externa | **G1** | RF-G02-01, 02, 06 |

---

## 2. Classes

### 2.1 Viatura (abstrata)
Veículo de atendimento pré-hospitalar da frota. Percorre o ciclo de estados controlado pelo G2 (RF-G02-05).

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| viatura_id | Identificador | Sim | Identificador único da viatura. |
| placa | Texto | Sim | Placa do veículo. Única na frota. |
| estado | EstadoViatura | Sim | Estado atual no ciclo de vida. Inicia em DISPONIVEL. Só muda por transição válida. |
| localizacao_atual | Localizacao | Sim | Última posição conhecida. Usada para ordenar por proximidade (RF-G02-02). |

**Relacionamentos:** lotada em 1 Base; tripulada por 0..1 Equipe; registra 0..* HistoricoEstadoViatura; participa de 0..* Despacho (no máximo 1 ativo, RN-04).

### 2.2 ViaturaUSB
Unidade de Suporte Básico. Atende ocorrências de menor gravidade. Não adiciona atributos próprios; a distinção é de tipo e de regra de recomendação.

### 2.3 ViaturaUSA
Unidade de Suporte Avançado. Indicada para ocorrências de prioridade Vermelho ou Laranja (RF-G02-02). Não adiciona atributos próprios.
**Regra RN-03:** só pode ser despachada se a Equipe vinculada tiver Médico, Enfermeiro e Condutor Socorrista.

### 2.4 Base
Local de lotação das viaturas. Usada para calcular proximidade e para redirecionar frota de outra base (RF-G02-07).

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| base_id | Identificador | Sim | Identificador único da base. |
| nome | Texto | Sim | Nome da base operacional. |
| localizacao | Localizacao | Sim | Posição da base. |

**Relacionamentos:** lota 0..* Viaturas.

### 2.5 Equipe
Tripulação vinculada a uma viatura.

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| equipe_id | Identificador | Sim | Identificador único da equipe. |
| status_disponibilidade | StatusEquipe | Sim | Situação atual da equipe. Só DISPONIVEL permite novo despacho. |

**Relacionamentos:** composta por 1..* MembroEquipe; vinculada a 0..1 Viatura; designada em 0..* Despacho.

### 2.6 MembroEquipe
Profissional que integra uma equipe.

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| membro_id | Identificador | Sim | Identificador único do profissional. |
| nome | Texto | Sim | Nome do profissional. |
| papel | PapelMembro | Sim | Função na tripulação. Base para a verificação da RN-03. |

**Relacionamentos:** pertence a exatamente 1 Equipe (composição: sem a equipe, o membro não existe no contexto do G2).

### 2.7 Despacho
Registro da designação de uma viatura e de uma equipe para um chamado classificado. Central do módulo.

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| despacho_id | Identificador | Sim | Identificador único do despacho. |
| tipo | TipoDespacho | Sim | INICIAL no primeiro despacho do chamado; APOIO_AVANCADO quando é acionado reforço (RF-G02-06). |
| status | StatusDespacho | Sim | Inicia em ATIVO. Passa a ENCERRADO (UC-G02-03) ou CANCELADO. |
| timestamp_despacho | DataHora | Sim | Momento em que o despacho foi confirmado. Mede o RNF-G02-01. |
| justificativa | Texto | Cond. | Obrigatória quando a viatura escolhida diverge da recomendação do sistema (UC-G02-01, FA-01). |
| eta_local | Duração | Não | Tempo estimado de chegada ao local. |
| desfecho | DesfechoAtendimento | Cond. | Obrigatório ao encerrar (status = ENCERRADO). |
| unidade_destino | Texto | Cond. | Unidade hospitalar de destino. Obrigatória quando desfecho = ENTREGA_HOSPITALAR. |
| encerrado_em | DataHora | Cond. | Preenchido ao encerrar. |
| motivo_cancelamento | Texto | Cond. | Obrigatório quando status = CANCELADO (UC-G02-03, FE-01). |

**Relacionamentos:** refere-se a 1 Chamado (por `chamado_id`); usa 1 Viatura; designa 1 Equipe.
**Regras:** RN-04 (no máximo 1 despacho ativo por viatura); tipo APOIO_AVANCADO exige ViaturaUSA e reaproveita o mesmo `chamado_id` do despacho inicial.

### 2.8 HistoricoEstadoViatura
Registro de cada transição de estado de uma viatura, para rastreabilidade (RF-G02-05).

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| registro_id | Identificador | Sim | Identificador único do registro. |
| estado_anterior | EstadoViatura | Sim | Estado antes da transição. |
| estado_novo | EstadoViatura | Sim | Estado após a transição. Deve ser uma transição válida do ciclo. |
| ocorrido_em | DataHora | Sim | Momento da transição. |

**Relacionamentos:** pertence a 1 Viatura (composição).

### 2.9 RegistroIndisponibilidade
Alerta e decisão do Médico Regulador quando não há viatura compatível disponível (RF-G02-07; UC-G02-01 FE-01; UC-G02-02 FE-01). Guarda a justificativa para auditoria.

| Atributo | Tipo | Obrigatório | Descrição e restrições |
|---|---|---|---|
| registro_id | Identificador | Sim | Identificador único do registro. |
| tipo_suporte_requerido | TipoViatura | Sim | Tipo de viatura que não pôde ser alocado. |
| conduta | CondutaIndisponibilidade | Sim | Decisão tomada pelo regulador. |
| justificativa | Texto | Sim | Justificativa textual obrigatória (RF-G02-07). |
| registrado_em | DataHora | Sim | Momento do registro. |

**Relacionamentos:** refere-se a 1 Chamado (por `chamado_id`).

### 2.10 Chamado (referência externa, dono: G1)
Pertence ao módulo G1 (Contrato C1). O G2 não cria nem altera o chamado: referencia-o por `chamado_id` e consome os campos do evento `chamado_classificado`. A prioridade nunca é recalculada pelo G2.

| Atributo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| chamado_id | Identificador | Sim | Identificador do chamado, atribuído pelo G1. |
| prioridade | PrioridadeManchester | Sim | Classificação recebida via C1. Somente leitura. |
| queixa_principal | Texto | Sim | Queixa registrada na triagem. Somente leitura. |
| localizacao | Localizacao | Sim | Local da ocorrência. Somente leitura. |
| triagem_em | DataHora | Sim | Momento da classificação. Somente leitura. |

---

## 3. Enumerações

| Enumeração | Valores | Significado |
|---|---|---|
| **EstadoViatura** | DISPONIVEL | Livre para despacho. |
| | DESLOCANDO_PARA_SINISTRO | Em rota para o local da ocorrência. |
| | NO_LOCAL | Equipe atendendo no local. |
| | EM_TRANSITO_PARA_HOSPITAL | Transportando o paciente. |
| | EM_DESCONTAMINACAO_REPOSICAO | Em limpeza e reposição de insumos; ainda não liberada. |
| **TipoViatura** | USB, USA | Suporte Básico ou Suporte Avançado. |
| **StatusDespacho** | ATIVO, ENCERRADO, CANCELADO | Situação do despacho. |
| **TipoDespacho** | INICIAL, APOIO_AVANCADO | Primeiro despacho do chamado ou reforço avançado. |
| **DesfechoAtendimento** | ENTREGA_HOSPITALAR | Paciente entregue em unidade hospitalar. |
| | CONCLUIDO_NO_LOCAL | Atendimento concluído sem transporte. |
| | OBITO_CONSTATADO | Óbito constatado no local. |
| **StatusEquipe** | DISPONIVEL, EM_ATENDIMENTO, INDISPONIVEL | Situação da equipe. |
| **PapelMembro** | MEDICO, ENFERMEIRO, CONDUTOR_SOCORRISTA | Funções exigidas pela RN-03. |
| **CondutaIndisponibilidade** | REDIRECIONAR_FROTA_OUTRA_BASE | Acionar viatura de outra base. |
| | ALTERAR_TIPO_SUPORTE | Trocar o tipo de suporte, com justificativa. |
| | TELEORIENTACAO_G3 | Devolver o chamado à teleorientação no G3. |
| | AGUARDAR_NA_FILA | Manter o chamado na fila até haver recurso. |
| **PrioridadeManchester** *(externa, G1)* | VERMELHO, LARANJA, AMARELO, VERDE, AZUL | Classificação de risco recebida via C1. |

---

## 4. Tipos de dados

| Tipo | Descrição |
|---|---|
| Identificador | Valor único, gerado pelo sistema. |
| Texto | Cadeia de caracteres. |
| DataHora | Data e hora com fuso horário. |
| Duração | Intervalo de tempo (por exemplo, minutos). |
| Localizacao | Posição geográfica (coordenadas e/ou endereço), conforme o contrato C1. |

---

## 5. Regras de integridade

| Regra | Descrição | Onde se aplica |
|---|---|---|
| RN-03 | Viatura USA só é despachada com equipe completa: Médico, Enfermeiro e Condutor Socorrista. | ViaturaUSA, Equipe, MembroEquipe |
| RN-04 | Uma viatura não pode ter dois despachos ativos ao mesmo tempo. | Viatura, Despacho |
| RI-01 | O estado da viatura só muda por transição válida do ciclo; transições são registradas. | Viatura, HistoricoEstadoViatura |
| RI-02 | Despacho do tipo APOIO_AVANCADO exige ViaturaUSA e o mesmo `chamado_id` do despacho inicial. | Despacho |
| RI-03 | Escolha divergente da recomendação exige `justificativa`. | Despacho |
| RI-04 | Encerramento exige `desfecho` e `encerrado_em`; cancelamento exige `motivo_cancelamento`. | Despacho |
| RI-05 | Cada RegistroIndisponibilidade exige `justificativa` textual. | RegistroIndisponibilidade |
| RI-06 | O G2 não altera dados do Chamado nem recalcula a prioridade. | Chamado (referência) |

---

## 6. Rastreabilidade classe → requisito

| Requisito | Classes envolvidas |
|---|---|
| RF-G02-01 Receber chamado classificado | Chamado (ref.), Despacho |
| RF-G02-02 Recomendar viatura | Viatura, ViaturaUSB, ViaturaUSA, Base, Chamado (ref.) |
| RF-G02-03 Confirmar despacho | Despacho, Viatura, Equipe, MembroEquipe |
| RF-G02-04 Aceite da equipe | Despacho, Equipe |
| RF-G02-05 Controlar estados da viatura | Viatura, EstadoViatura, HistoricoEstadoViatura |
| RF-G02-06 Acionar suporte avançado | Despacho (tipo APOIO_AVANCADO), ViaturaUSA, Chamado (ref.) |
| RF-G02-07 Indisponibilidade de frota | RegistroIndisponibilidade, Base |
| RF-G02-08 Publicar eventos | Despacho (origem dos dados de C2 e C5) |

---

## 7. Decisões de modelagem a confirmar com o grupo

1. **Chamado como referência externa.** Foi modelado apenas com os campos do contrato C1, para o G2 operar a fila e a recomendação sem duplicar a entidade do G1. Se o professor preferir somente `chamado_id` em Despacho, remover a classe e manter o atributo.
2. **Estado "Indisponível" da viatura (UC-G02-04).** Não foi incluído, porque o ciclo de 5 estados foi definido pelo professor. Se o grupo quiser, adicionar o estado em EstadoViatura e registrar a decisão em ADR.
3. **Cancelamento de despacho.** `CANCELADO` e `motivo_cancelamento` foram incluídos por causa do UC-G02-03 (FE-01). Confirmar o comportamento da viatura ao cancelar.
4. **Composição mínima da equipe da USB.** Os documentos definem só a exigência da USA (RN-03). Se a USB tiver exigência própria, estender `PapelMembro` e a regra.
5. **Valores de StatusEquipe e de CondutaIndisponibilidade** foram derivados dos textos do RF-G02-07 e dos casos de uso; revisar se faltam situações.
6. **Atualização do G1 sobre o despacho.** O UC-G02-01 diz que o chamado passa a "Viatura Despachada", mas os contratos C1 a C5 não definem como o G1 é informado. Pode precisar de ADR.
