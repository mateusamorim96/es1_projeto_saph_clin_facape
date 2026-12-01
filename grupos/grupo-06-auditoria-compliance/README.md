# G06 — Auditoria, Compliance e Indicadores

> Grupo responsável pelo subprocesso **Modelo de evento imutável, assinatura, indicadores e acesso a dado sensível** do SAPH-Clin.
> Módulo: M4 — Auditoria, Rastreabilidade e Conformidade

## Integrantes

| Nome | Matrícula | Papel no grupo |
| --- | --- | --- |
| João Henrique Marques dos Reis | 25657 | acumula os papéis (requisitos, modelagem estrutural e comportamental, testes e rastreabilidade) |

> **Entrega individual.** Os demais integrantes do G06 desistiram da disciplina
> e, por orientação do professor, o módulo foi desenvolvido por um único aluno.

## Estado da entrega

| Artefato | M1 (Aula 18) | M2 (Aula 24) | M3 (Aula 27) | Onde está |
| --- | --- | --- | --- | --- |
| E1 Visão e escopo | entregue | — | — | este README, §E1 |
| E2 Catálogo RF/RNF | entregue | — | — | este README, §E2 |
| E3 Casos de uso | entregue | — | — | `casos-de-uso/`, `diagramas/diagrama-casos-de-uso.*` |
| E4 Classes + dicionário | — | entregue | — | `diagramas/diagrama-classes-dominio.*`, `dicionario-de-dados.md` |
| E5 Sequência + estados + atividades | — | entregue | — | `diagramas/ds-g06-*`, `me-g06-*`, `atividade-*` |
| E6 ADRs, matriz e testes | — | entregue | entregue | `adr/`, `matriz-rastreabilidade.md`, `testes/` |
| E7 Protótipos + relatório | — | — | entregue | `prototipos/`, este README, §E7 |

Atualize esta tabela a cada PR: é o primeiro lugar onde o professor olha.

---

## E1 · Visão e escopo do módulo

### Problema que o módulo resolve

Hoje "não há trilha de decisão: é impossível provar quem autorizou o quê"
(`contexto-do-sistema.md` §2). O G06 dá ao SAPH-Clin três capacidades
transversais:

1. **Prova:** uma trilha imutável e verificável de cada ação sensível dos
   módulos G1 a G5 (RN-09), consultável por chamado, ator e período.
2. **Evidência de autoria:** assinatura de condutas excepcionais do médico
   regulador e de termos de recusa com testemunha (RN-10).
3. **Medida e alerta:** indicadores calculados a partir dos próprios eventos
   (tempo do chamado ao leito, RN-12) e alertas de compliance, incluindo o
   controle de acesso a dado clínico exigido pela LGPD (RN-11).

O G06 **não é "o grupo do log"** (`temas-grupos.md`): ele define o modelo de
evento que os outros grupos usam e é dono dos indicadores de operação.

### Fronteiras

- **Começa** quando um módulo de origem publica um fato consumado pelo contrato
  C5 `evento_sensivel` (ou quando um ator do G06 pede consulta, assinatura,
  auditoria ou perfil).
- **Termina** quando o fato está na trilha, o indicador está recalculado e, se
  for o caso, o alerta foi tratado com parecer.

### Atores

| Ator | Papel no módulo |
| --- | --- |
| Módulo de origem (G1–G5) | publica eventos sensíveis |
| Relógio do sistema | dispara o cálculo de indicadores a cada 15 min |
| `Auditor` | consulta a trilha, audita acessos, trata alertas, exporta relatórios |
| `Administrador` | mantém perfis de acesso; designa auditor em alerta escalado (ADR-G06-06) |
| `MedicoRegulador` | assina condutas excepcionais |
| `EquipeIntervencao` | colhe assinaturas do termo de recusa em campo |

### Entidades de domínio (donas do módulo)

`EventoAuditoria` (com `RetificacaoEvento` e `CodigoEvento`), `ConsultaTrilha`,
`RelatorioConformidade`, `TermoAssinatura`, `AssinaturaDigital`,
`PerfilAcesso`, `Permissao`, `Indicador` (com `IndicadorTempo`,
`IndicadorTaxa` e `MedicaoIndicador`) e `AlertaCompliance`. Detalhes em
[`dicionario-de-dados.md`](dicionario-de-dados.md).

### Fora do escopo do grupo

- Executar a regulação, o despacho, a reserva ou a dispensação (módulos de origem).
- Armazenar conteúdo clínico (só referência por identificador, ADR-G06-02).
- Conciliar quantidades de estoque (G5); o G06 detecta pareamento ausente.
- Definir stack de armazenamento, fornecedor de certificado ou autenticação
  (`arquitetura-modular.md` §7).
- Registrar o termo de recusa na ficha clínica (G3 guarda o `termo_id`).

### Premissas adotadas

| ID | Premissa | Onde é usada |
| --- | --- | --- |
| P-01 | Volume de referência: 300 chamados/dia × cerca de 15 eventos = 4.500 eventos/dia (cerca de 135.000/mês); pico de 120 eventos/min | RNF-G06-01, RNF-G06-07 |
| P-02 | Retenção mínima de 5 anos para eventos sensíveis (semente do professor; a validar) | RNF-G06-03 |
| P-03 | Acesso à ficha é aceito até 24 h após o encerramento do chamado (fechamento de registros) | UC-G06-05 |
| P-04 | Plantões de 12 h (07h–19h e 19h–07h) para o indicador de reclassificações | IND-07 |
| P-05 | Limiares iniciais dos indicadores são valores de partida do grupo, configuráveis | §Indicadores |
| P-06 | Os módulos G1–G5 adotam o C5 v1.1 e publicam os marcos do ADR-G06-04 | ADR-G06-03, ADR-G06-04 |

### Restrições normativas consideradas

| Referência | Efeito no módulo | Situação |
| --- | --- | --- |
| LGPD (Lei 13.709/2018): art. 5º, II; art. 6º, I, III, VII e X; art. 37 | dado de saúde sensível; finalidade, necessidade, segurança, responsabilização; registro das operações | redação a conferir pelo grupo |
| MP 2.200-2/2001 (ICP-Brasil) e Lei 14.063/2020 (níveis de assinatura eletrônica) | níveis de assinatura por tipo de termo (ADR-G06-05) | redação a conferir pelo grupo |
| Portaria SVS/MS 344/1998 e RDC ANVISA 22/2014 | o G06 só registra os eventos de controlados; a regra é do G5 | referência do contexto |

---

## E2 · Catálogo de requisitos

### Requisitos funcionais

| ID | Ator | Requisito | Critério de aceite | Fonte |
| --- | --- | --- | --- | --- |
| RF-G06-01 | Módulo de origem | Registrar evento sensível com `evento_id`, código, ator, papel, entidade, horário do fato e resultado | evento válido gera exatamente 1 registro com `sequencia` única | RN-09, C5 |
| RF-G06-02 | Qualquer perfil | Rejeitar alteração ou exclusão de evento; correção só por evento de retificação | tentativa responde NEGADO, original intacto, alerta CRITICA | RN-09, ADR-G06-01 |
| RF-G06-03 | Módulo de origem | Validar campos obrigatórios e exigir justificativa em resultado NEGADO/ERRO ou quando o código exigir | evento incompleto é rejeitado com motivo | RN-02, RN-09, C5 |
| RF-G06-04 | Módulo de origem | Garantir idempotência por `evento_id`: reenvio idêntico não duplica; conteúdo divergente é rejeitado e alertado | contagem de registros por `evento_id` = 1 | `arquitetura-modular.md` §6 |
| RF-G06-05 | Módulo de origem | Rejeitar evento que contenha campo de conteúdo clínico | 0 campos clínicos na trilha | RN-11, LGPD art. 6º III, ADR-G06-02 |
| RF-G06-06 | Sistema / Auditor | Encadear cada evento ao anterior por hash e verificar a integridade de qualquer intervalo | adulteração de 1 evento é apontada na sequência exata | RN-09, ADR-G06-01 |
| RF-G06-07 | Auditor | Consultar a trilha por chamado, ator, código e período (até 30 dias por consulta), com finalidade declarada | resultado em ordem de `sequencia`, sem dado clínico | semente do professor, LGPD art. 6º I |
| RF-G06-08 | Sistema | Registrar cada consulta, autorizada ou negada, como `TRILHA_CONSULTADA` | 1 evento por consulta | LGPD art. 37 |
| RF-G06-09 | Auditor | Exportar relatório de conformidade com hash de verificação e resultado da integridade | relatório alterado muda o hash | RN-09, pergunta 7 do contexto |
| RF-G06-10 | Sistema | Verificar perfil vigente, permissão e finalidade antes de consulta, assinatura, auditoria e manutenção de perfis | perfil vencido ou sem permissão nunca autoriza | RN-11 |
| RF-G06-11 | MedicoRegulador | Assinar conduta excepcional com assinatura qualificada, vinculada ao chamado | termo concluído só com assinatura qualificada; evento `ASSINATURA_REGISTRADA` | definição do projeto (M4), ADR-G06-05 |
| RF-G06-12 | EquipeIntervencao | Registrar termo de recusa com assinatura do paciente (ou responsável) e de testemunha; bloquear conclusão sem testemunha | termo sem testemunha nunca chega a `Concluido` | RN-10 |
| RF-G06-13 | Relógio do sistema | Calcular tempo de resposta, tempo chamado→leito e tempo porta-leito (P90) pelo horário do fato | casos incompletos contados à parte | RN-12, ADR-G06-04 |
| RF-G06-14 | Relógio do sistema | Calcular taxa de reserva negada, ocupação da Sala Vermelha, consumo de controlados por 1.000 atendimentos e reclassificações por plantão | valor reproduzível a partir dos eventos de base | `arquitetura-modular.md` §5 |
| RF-G06-15 | Sistema | Emitir alerta de divergência de estoque e de reserva negada acima do limiar | alerta só quando o limiar é ultrapassado | semente do professor, RN-05, RN-07 |
| RF-G06-16 | G3 / Auditor | Tratar cada acesso a prontuário (`PRONTUARIO_ACESSADO`) como evento sensível auditável | 100% dos acessos classificados | RN-11, LGPD |
| RF-G06-17 | Sistema | Emitir alerta de acesso a prontuário sem vínculo de atendimento ou fora da janela | acesso sem vínculo sempre alertado | RN-11 |
| RF-G06-18 | Sistema | Emitir alerta para chamado classificado após 4 min do acolhimento | 4:00 cumpre; 4:01 alerta | RN-01 |
| RF-G06-19 | Auditor | Tratar alerta com responsável, parecer obrigatório e encerramento | alerta sem parecer não encerra | decisão do grupo |
| RF-G06-20 | Administrador | Manter perfis com vigência e segregação de funções, registrando `PERFIL_ALTERADO` | autoalteração negada; cada alteração registrada | ADR-G06-06 |

> Os 8 requisitos-semente do professor foram mantidos, refinados ou divididos:
> a semente RF-G06-01 virou RF-01 + RF-03; a de alerta (RF-07 original) virou
> RF-15 + RF-17 + RF-18; foram acrescentados RF-05, RF-06, RF-08, RF-09, RF-10,
> RF-12, RF-14, RF-19 e RF-20.

### Requisitos não funcionais

| ID | Requisito (métrica e alvo) | Categoria |
| --- | --- | --- |
| RNF-G06-01 | Consulta de 30 dias de um chamado ou ator responde em até 5 s (P95), com volume de 135.000 eventos/mês (P-01) | desempenho |
| RNF-G06-02 | 0 alterações aceitas em eventos registrados; 100% das tentativas negadas e alertadas; adulteração de 1 evento detectada em 100% das verificações de encadeamento | segurança (integridade) |
| RNF-G06-03 | Eventos sensíveis retidos por no mínimo 5 anos a partir de `ocorrido_em`; 0 exclusões nesse prazo | conformidade |
| RNF-G06-04 | Indicadores recalculados a cada 15 min; defasagem máxima de 15 min entre o registro do evento e o indicador | desempenho |
| RNF-G06-05 | 0 campos de conteúdo clínico na trilha; 100% dos acessos a prontuário registrados e auditados (LGPD art. 6º III) | conformidade |
| RNF-G06-06 | Recepção de eventos com disponibilidade mensal de 99,5%; 0 eventos perdidos, com reentrega pela origem em até 24 h | disponibilidade |
| RNF-G06-07 | Confirmação do registro de evento em até 1 s (P95) no pico de 120 eventos/min | desempenho |
| RNF-G06-08 | Termo de conduta excepcional assinado em até 3 interações e 60 s pelo médico regulador | usabilidade |
| RNF-G06-09 | Inclusão de novo código de evento exige alteração em 1 artefato (catálogo) e em 0 classes | manutenibilidade |

> A semente RNF-G06-02 ("não pode ser alterado por nenhum perfil") não tinha
> métrica; foi reescrita com alvos verificáveis.

### Catálogo de eventos (dono: G06)

| Código | Origem | Tipo | Exige `chamado_id` | Exige justificativa | Por que é sensível |
| --- | --- | --- | --- | --- | --- |
| `CHAMADO_ABERTO` ¹ | G1 | REGULACAO | sim | não | início da medição (RN-01, RN-12) |
| `CHAMADO_CLASSIFICADO` | G1 | REGULACAO | sim | não | define prioridade clínica |
| `PRIORIDADE_RECLASSIFICADA` | G1 | REGULACAO | sim | sim | muda a fila (RN-02) |
| `CHAMADO_ENCERRADO` ¹ | G1 | REGULACAO | sim | se cancelado | fecha a janela de acesso |
| `VIATURA_DESPACHADA` | G2 | DESPACHO | sim | não | compromete recurso escasso |
| `SUPORTE_AVANCADO_ACIONADO` | G2 | DESPACHO | sim | sim | custo e risco elevados |
| `ATENDIMENTO_INICIADO` ¹ | G2 | DESPACHO | sim | não | marco do tempo de resposta |
| `CHEGADA_HOSPITAL` ¹ | G2 | DESPACHO | sim | não | marco do porta-leito |
| `TELEORIENTACAO_REGISTRADA` | G3 | REGULACAO | sim | não | conduta médica a distância |
| `CONSUMO_REGISTRADO` ¹ | G3 | DISPENSACAO | sim | não | base da divergência de estoque |
| `PRONTUARIO_ACESSADO` | G3 | ACESSO | sim | não | dado sensível (LGPD) |
| `LEITO_RESERVADO` | G4 | RESERVA | sim | não | acesso a recurso crítico |
| `LEITO_NEGADO` | G4 | RESERVA | sim | sim | recurso negado |
| `LEITO_OCUPADO` ¹ | G4 | RESERVA | sim | não | fim do ciclo chamado→leito |
| `LEITO_LIBERADO` ¹ | G4 | RESERVA | não | não | ocupação |
| `CONTROLADO_DISPENSADO` | G5 | DISPENSACAO | não | não | exigência legal (SNGPC) |
| `ITEM_TRAVADO` | G5 | DISPENSACAO | não | sim | risco sanitário |
| `RECUSA_ASSINADA` | G06 | ASSINATURA | sim | se NEGADO | proteção jurídica (RN-10) |
| `ASSINATURA_REGISTRADA` | G06 | ASSINATURA | sim | se ERRO | conduta excepcional |
| `TRILHA_CONSULTADA` | G06 | ACESSO | não | se NEGADO | acesso a dados da trilha |
| `RELATORIO_EXPORTADO` | G06 | ACESSO | não | não | dados saem do sistema |
| `PERFIL_ALTERADO` | G06 | ACESSO | não | sim | muda quem acessa dado sensível |
| `ALERTA_COMPLIANCE` | G06 | COMPLIANCE | não | não | violação detectada |
| `ALERTA_ENCERRADO` | G06 | COMPLIANCE | não | sim (parecer) | decisão sobre violação |
| `EVENTO_RETIFICADO` ¹ | qualquer | o do original | o do original | sim | correção de registro |

¹ Código acrescentado pelo G06 ao catálogo mínimo (ADR-G06-04).

### O que **não** pode ser registrado (minimização)

Nome, CPF, endereço ou telefone de paciente ou solicitante; queixa principal;
sinais vitais; diagnóstico ou hipótese; procedimentos; fármaco e dose; texto da
teleorientação; imagens; geolocalização precisa do paciente (ADR-G06-02).

### Indicadores

| Código | Indicador | Tipo | Definição | Limiar inicial (P-05) |
| --- | --- | --- | --- | --- |
| IND-01 | Tempo de resposta | tempo, P90 | `CHAMADO_ABERTO` → `ATENDIMENTO_INICIADO` | acima de 20 min |
| IND-02 | Tempo chamado→leito (RN-12) | tempo, P90 | `CHAMADO_ABERTO` → `LEITO_OCUPADO` | acima de 90 min |
| IND-03 | Tempo porta-leito | tempo, P90 | `CHEGADA_HOSPITAL` → `LEITO_OCUPADO` | acima de 20 min |
| IND-04 | Taxa de reserva negada | taxa, % | `LEITO_NEGADO` ÷ (`LEITO_RESERVADO` + `LEITO_NEGADO`) | acima de 10% |
| IND-05 | Ocupação da Sala Vermelha | taxa, % | leitos com `LEITO_OCUPADO` sem `LEITO_LIBERADO` ÷ leitos operacionais | acima de 90% |
| IND-06 | Consumo de controlados por 1.000 atendimentos | taxa, ×1.000 | `CONTROLADO_DISPENSADO` ÷ `ATENDIMENTO_INICIADO` × 1.000 | informativo |
| IND-07 | Reclassificações por plantão | contagem | `PRIORIDADE_RECLASSIFICADA` por plantão (P-04) | acima de 8 |
| IND-08 | Classificação acima de 4 min (RN-01) | contagem | chamados com `CHAMADO_CLASSIFICADO` mais de 4 min após `CHAMADO_ABERTO` | acima de 0 (alerta por chamado) |
| IND-09 | Divergência de estoque | contagem | `CONSUMO_REGISTRADO` sem `CONTROLADO_DISPENSADO` do mesmo item e prontuário em 24 h | acima de 0 (alerta CRITICA) |

---

## E3 · Casos de uso

Diagrama: [`diagramas/diagrama-casos-de-uso.puml`](diagramas/diagrama-casos-de-uso.puml)
([imagem](diagramas/diagrama-casos-de-uso.png)).

| UC | Nome | Ator | Especificação |
| --- | --- | --- | --- |
| UC-G06-01 | Registrar Evento Sensível | Módulo de origem | completa |
| UC-G06-02 | Consultar Trilha de Auditoria | Auditor | completa |
| UC-G06-03 | Assinar Conduta Excepcional ou Termo de Recusa | MedicoRegulador, EquipeIntervencao | completa |
| UC-G06-04 | Calcular Indicadores Operacionais | Relógio do sistema | completa |
| UC-G06-05 | Auditar Acesso a Prontuário | Auditor | completa |
| UC-G06-06 | Validar Integridade do Evento | (incluído) | completa |
| UC-G06-07 | Verificar Perfil de Acesso | (incluído) | completa |
| UC-G06-08 | Emitir Alerta de Compliance | (extensão) | completa |
| UC-G06-09 | Exportar Relatório de Conformidade | Auditor (extensão) | completa |
| UC-G06-10 | Tratar Alerta de Compliance | Auditor | completa |
| UC-G06-11 | Manter Perfil de Acesso | Administrador | completa |

**`<<include>>` justificados**

- UC-01 → **UC-06 Validar Integridade**: com trilha imutável, nada pode entrar
  sem validação; um erro gravado seria permanente.
- UC-02, UC-03, UC-05, UC-11 → **UC-07 Verificar Perfil**: cada uma dessas
  ações expõe dado sensível ou concede privilégio (RN-11).

**`<<extend>>` justificados**

- **UC-08 Emitir Alerta** estende UC-01, UC-04 e UC-05: só ocorre quando uma
  condição de violação é detectada (conflito, limiar, acesso sem vínculo).
- **UC-09 Exportar Relatório** estende UC-02: só quando o auditor precisa
  entregar a prova a terceiros.

**Fluxo crítico completo do grupo:** registro de evento (UC-01 + UC-06 +
UC-08), com DS-G06-01 (principal), DS-G06-02 (exceções e indisponibilidade),
máquina de estados ME-G06-02 e atividade de validação.

---

## E4 e E5 · Modelagem

| Artefato | Fonte | Imagem |
| --- | --- | --- |
| Classes de domínio | [`.puml`](diagramas/diagrama-classes-dominio.puml) | [`.png`](diagramas/diagrama-classes-dominio.png) |
| Dicionário de dados | [`dicionario-de-dados.md`](dicionario-de-dados.md) | — |
| DS-G06-01 Registrar evento (principal) | [`.puml`](diagramas/ds-g06-01-registrar-evento-sensivel.puml) | [`.png`](diagramas/ds-g06-01-registrar-evento-sensivel.png) |
| DS-G06-02 Exceções e indisponibilidade | [`.puml`](diagramas/ds-g06-02-evento-rejeitado-e-reentrega.puml) | [`.png`](diagramas/ds-g06-02-evento-rejeitado-e-reentrega.png) |
| DS-G06-03 Consultar trilha e exportar | [`.puml`](diagramas/ds-g06-03-consultar-trilha-e-exportar.puml) | [`.png`](diagramas/ds-g06-03-consultar-trilha-e-exportar.png) |
| DS-G06-04 Assinar termo | [`.puml`](diagramas/ds-g06-04-assinar-termo.puml) | [`.png`](diagramas/ds-g06-04-assinar-termo.png) |
| DS-G06-05 Auditar acesso a prontuário | [`.puml`](diagramas/ds-g06-05-auditar-acesso-prontuario.puml) | [`.png`](diagramas/ds-g06-05-auditar-acesso-prontuario.png) |
| DS-G06-06 Calcular indicadores | [`.puml`](diagramas/ds-g06-06-calcular-indicadores.puml) | [`.png`](diagramas/ds-g06-06-calcular-indicadores.png) |
| DS-G06-07 Tratar alerta | [`.puml`](diagramas/ds-g06-07-tratar-alerta.puml) | [`.png`](diagramas/ds-g06-07-tratar-alerta.png) |
| DS-G06-08 Manter perfil | [`.puml`](diagramas/ds-g06-08-manter-perfil-acesso.puml) | [`.png`](diagramas/ds-g06-08-manter-perfil-acesso.png) |
| ME-G06-01 Estados do AlertaCompliance (ciclo central) | [`.puml`](diagramas/me-g06-01-estados-alerta-compliance.puml) | [`.png`](diagramas/me-g06-01-estados-alerta-compliance.png) |
| ME-G06-02 Estados da recepção de evento | [`.puml`](diagramas/me-g06-02-estados-evento-auditoria.puml) | [`.png`](diagramas/me-g06-02-estados-evento-auditoria.png) |
| ME-G06-03 Estados do TermoAssinatura | [`.puml`](diagramas/me-g06-03-estados-termo-assinatura.puml) | [`.png`](diagramas/me-g06-03-estados-termo-assinatura.png) |
| Atividades: validação de evento | [`.puml`](diagramas/atividade-validacao-evento.puml) | [`.png`](diagramas/atividade-validacao-evento.png) |

Cada diagrama também tem exportação `.svg` com o mesmo nome.

## E6 · Decisões, rastreabilidade e testes

| ADR | Decisão |
| --- | --- |
| [ADR-G06-01](adr/adr-g06-01-trilha-somente-inclusao-encadeada.md) | Trilha somente de inclusão, com encadeamento por hash e retificação |
| [ADR-G06-02](adr/adr-g06-02-minimizacao-dados-no-evento.md) | Evento carrega só identificadores (minimização LGPD) |
| [ADR-G06-03](adr/adr-g06-03-contrato-c5-versao-1-1.md) | Contrato C5 v1.1: `codigo_evento`, `chamado_id`, `versao_contrato` |
| [ADR-G06-04](adr/adr-g06-04-indicadores-derivados-da-trilha.md) | Indicadores só a partir da trilha, com catálogo de marcos |
| [ADR-G06-05](adr/adr-g06-05-niveis-de-assinatura-por-termo.md) | Nível de assinatura por tipo de termo e papel |
| [ADR-G06-06](adr/adr-g06-06-segregacao-de-funcoes.md) | Segregação de funções entre Auditor e Administrador |

- Matriz completa: [`matriz-rastreabilidade.md`](matriz-rastreabilidade.md)
  (20 RF, 9 RNF, sem lacunas).
- Casos de teste: 17 em [`testes/`](testes/); casos de fronteira: CT-G06-03,
  CT-G06-04 (duplicidade), CT-G06-11, CT-G06-12 e CT-G06-15 (limite).

---

## E7 · Protótipos e relatório técnico

### Wireframes (baixa fidelidade, PlantUML Salt)

| Tela | Fonte | Imagem | Casos de uso |
| --- | --- | --- | --- |
| WF-G06-01 Consulta da trilha (desktop) | [`.puml`](prototipos/wf-g06-01-consulta-trilha.puml) | [`.png`](prototipos/wf-g06-01-consulta-trilha.png) | UC-02, UC-09 |
| WF-G06-02 Indicadores e alertas (desktop) | [`.puml`](prototipos/wf-g06-02-indicadores-alertas.puml) | [`.png`](prototipos/wf-g06-02-indicadores-alertas.png) | UC-04, UC-10 |
| WF-G06-03 Assinatura de termo (tablet) | [`.puml`](prototipos/wf-g06-03-assinatura-termo-tablet.puml) | [`.png`](prototipos/wf-g06-03-assinatura-termo-tablet.png) | UC-03 |

### Decisões principais

1. **Imutabilidade sem inventar tecnologia** (ADR-G06-01): a trilha é modelada
   como sequência somente de inclusão com hash encadeado. A prova de que nada
   mudou é verificável em qualquer recorte, inclusive no relatório exportado.
   Correção é retificação, nunca edição.
2. **Minimização como regra de validação** (ADR-G06-02): a lista do que não
   pode ser registrado é aplicada na entrada. Como a trilha é imutável, um dado
   clínico gravado nela nunca mais sairia.
3. **Contrato C5 ampliado** (ADR-G06-03): sem `chamado_id` e sem código
   específico, não era possível consultar por chamado nem calcular a RN-12.
   A mudança é aditiva e compatível com a v1.0.
4. **Indicador só a partir de evento** (ADR-G06-04): cada medição aponta para
   os eventos que a geraram, o que fecha o risco de "indicador que não fecha
   com os eventos de origem" e habilita o bônus de rastreio até indicador.
5. **Assinatura viável em campo** (ADR-G06-05) e **segregação de funções**
   (ADR-G06-06).

### Respostas às perguntas do tema

- **Quais eventos são sensíveis (e por quê)?** Ver "Catálogo de eventos",
  coluna "Por que é sensível".
- **Como garantir imutabilidade sem inventar tecnologia?** ADR-G06-01.
- **Quais indicadores provam qualidade?** IND-01 a IND-09, com destaque para o
  IND-02 (chamado→leito, RN-12).
- **Pergunta 7 do contexto (provar eventos anos depois):** cada evento sensível
  do catálogo, com retenção mínima de 5 anos (P-02) e relatório verificável por
  hash.

### Dificuldades

- A semente do professor pedia consulta "por chamado", mas o C5 não tinha
  `chamado_id`. Resolver isso sem acoplar o G06 às entidades dos vizinhos levou
  ao ADR-G06-03.
- O indicador de divergência de estoque (`|consumido − baixado|`) pressupõe
  quantidades, que a minimização tira da trilha. A saída foi medir pareamento
  de eventos e deixar a conciliação de quantidade com o G5.
- Detectar "vínculo de atendimento" sem conhecer a equipe do despacho: o vínculo
  é inferido pela autoria de eventos do mesmo chamado.

### Limitações conhecidas

- O vínculo inferido por autoria pode gerar falso positivo, por exemplo um
  membro da equipe que abriu a ficha mas não registrou nada. Esses casos viram
  alerta e o auditor decide (`Improcedente`).
- A retenção de 5 anos, a janela de 24 h e os limiares dos indicadores são
  premissas do grupo e precisam de validação.
- As citações normativas (LGPD, MP 2.200-2/2001, Lei 14.063/2020) precisam ser
  conferidas por um integrante na redação vigente antes da entrega final.
- ADR-G06-03 e ADR-G06-04 dependem do aceite dos grupos G1 a G5; até lá, os
  indicadores de tempo ficam com casos incompletos.
- Os casos de teste foram verificados sobre a modelagem, não sobre software
  (fora do escopo da disciplina).

### O que faríamos diferente com mais tempo

- Negociar o C5 v1.1 e os marcos com os outros grupos já antes do M1.
- Modelar a política de retenção como entidade, com prazos por código de evento.
- Validar os wireframes com um auditor ou profissional de regulação real.

---

## Como rodar a validação local

```bash
python3 scripts/check_entrega.py --grupo grupo-06-auditoria-compliance --marco M3
```

Para regenerar as imagens dos diagramas (PlantUML 1.2024.7, Java 8 ou superior):

```bash
java -jar plantuml.jar -charset UTF-8 -tpng -tsvg grupos/grupo-06-auditoria-compliance/diagramas/*.puml grupos/grupo-06-auditoria-compliance/prototipos/*.puml
```

## Estrutura da pasta

```text
grupo-06-auditoria-compliance/
├── README.md                  ← escopo, requisitos, catálogo, relatório, estado
├── matriz-rastreabilidade.md  ← RF → UC → Classe → Sequência → CT
├── dicionario-de-dados.md     ← classes, atributos, restrições, relacionamentos
├── casos-de-uso/              ← uc-g06-01 … uc-g06-11
├── diagramas/                 ← casos de uso, classes, ds-*, me-*, atividade (puml + png + svg)
├── prototipos/                ← wf-g06-01 … wf-g06-03 (puml + png + svg)
├── adr/                       ← adr-g06-01 … adr-g06-06
└── testes/                    ← ct-g06-01 … ct-g06-17
```
