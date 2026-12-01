# Matriz de Rastreabilidade — G06

> Modelo: `docs/templates/matriz-rastreabilidade.md`.
> Cadeia: requisito → caso de uso → classe → sequência → caso de teste.
> Diagramas em `diagramas/` (DS = sequência, ME = máquina de estados).

## Requisitos funcionais

| RF | Descrição curta | Caso de uso | Classe(s) | Sequência | Caso de teste | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RF-G06-01 | Registrar evento sensível com ator, papel, entidade, horário do fato e resultado | UC-G06-01 | `EventoAuditoria`, `CodigoEvento` | DS-G06-01 | CT-G06-01 | modelado e verificado |
| RF-G06-02 | Rejeitar alteração ou exclusão; correção só por retificação | UC-G06-01 | `EventoAuditoria`, `RetificacaoEvento`, `AlertaCompliance` | DS-G06-02 | CT-G06-02 | modelado e verificado |
| RF-G06-03 | Validar campos obrigatórios e justificativa condicional | UC-G06-06 | `EventoAuditoria`, `CodigoEvento` | DS-G06-02 | CT-G06-05 | modelado e verificado |
| RF-G06-04 | Idempotência por `evento_id`; conflito gera alerta | UC-G06-06 | `EventoAuditoria`, `AlertaCompliance` | DS-G06-02 | CT-G06-03, CT-G06-04 | modelado e verificado |
| RF-G06-05 | Rejeitar conteúdo clínico no evento (minimização) | UC-G06-06 | `EventoAuditoria` | DS-G06-01, DS-G06-02 | CT-G06-05 | modelado e verificado |
| RF-G06-06 | Encadear eventos por hash e verificar integridade | UC-G06-01, UC-G06-09 | `EventoAuditoria`, `RelatorioConformidade` | DS-G06-01, DS-G06-03 | CT-G06-01, CT-G06-08 | modelado e verificado |
| RF-G06-07 | Consultar trilha por chamado, ator, código e período, com finalidade | UC-G06-02 | `ConsultaTrilha`, `EventoAuditoria` | DS-G06-03 | CT-G06-06 | modelado e verificado |
| RF-G06-08 | Registrar cada consulta como `TRILHA_CONSULTADA` | UC-G06-02 | `ConsultaTrilha` | DS-G06-03 | CT-G06-06, CT-G06-07 | modelado e verificado |
| RF-G06-09 | Exportar relatório de conformidade com hash de verificação | UC-G06-09 | `RelatorioConformidade` | DS-G06-03 | CT-G06-08 | modelado e verificado |
| RF-G06-10 | Verificar perfil, permissão e finalidade antes de ações privilegiadas | UC-G06-07 | `PerfilAcesso`, `Permissao` | DS-G06-03, DS-G06-04 | CT-G06-07 | modelado e verificado |
| RF-G06-11 | Assinar conduta excepcional com assinatura qualificada do médico regulador | UC-G06-03 | `TermoAssinatura`, `AssinaturaDigital` | DS-G06-04 | CT-G06-09 | modelado e verificado |
| RF-G06-12 | Exigir paciente (ou responsável) e testemunha no termo de recusa | UC-G06-03 | `TermoAssinatura`, `AssinaturaDigital` | DS-G06-04 | CT-G06-10 | modelado e verificado |
| RF-G06-13 | Calcular tempo de resposta, chamado→leito (RN-12) e porta-leito | UC-G06-04 | `IndicadorTempo`, `MedicaoIndicador` | DS-G06-06 | CT-G06-11 | modelado e verificado |
| RF-G06-14 | Calcular taxa de reserva negada, ocupação, consumo por 1.000 e reclassificações | UC-G06-04 | `IndicadorTaxa`, `MedicaoIndicador` | DS-G06-06 | CT-G06-12 | modelado e verificado |
| RF-G06-15 | Alertar divergência de estoque e reserva negada acima do limiar | UC-G06-08 | `AlertaCompliance`, `MedicaoIndicador` | DS-G06-06 | CT-G06-12, CT-G06-13 | modelado e verificado |
| RF-G06-16 | Tratar cada `PRONTUARIO_ACESSADO` como evento sensível auditável | UC-G06-05 | `EventoAuditoria` | DS-G06-05 | CT-G06-14 | modelado e verificado |
| RF-G06-17 | Alertar acesso a prontuário sem vínculo de atendimento | UC-G06-05, UC-G06-08 | `AlertaCompliance` | DS-G06-05 | CT-G06-14 | modelado e verificado |
| RF-G06-18 | Alertar classificação de risco acima de 4 min (RN-01) | UC-G06-04, UC-G06-08 | `IndicadorTempo`, `AlertaCompliance` | DS-G06-06 | CT-G06-15 | modelado e verificado |
| RF-G06-19 | Tratar alerta com parecer, responsável e encerramento | UC-G06-10 | `AlertaCompliance` | DS-G06-07 | CT-G06-16 | modelado e verificado |
| RF-G06-20 | Manter perfis com vigência, segregação e registro na trilha | UC-G06-11 | `PerfilAcesso`, `Permissao` | DS-G06-08 | CT-G06-17 | modelado e verificado |

## Cobertura de requisitos não funcionais

| RNF | Métrica e alvo | Como é verificado | Status |
| --- | --- | --- | --- |
| RNF-G06-01 | Consulta de 30 dias de um chamado ou ator em até 5 s (P95), com 135.000 eventos/mês | CT-G06-06 + DS-G06-03 (filtro por `chamado_id`/`ator_id`, período limitado a 30 dias) | modelado e verificado |
| RNF-G06-02 | 0 alterações aceitas; 100% das tentativas negadas e alertadas; adulteração de 1 evento detectada em 100% das verificações | CT-G06-02, CT-G06-08; ME-G06-02 | modelado e verificado |
| RNF-G06-03 | Retenção de eventos sensíveis por no mínimo 5 anos a partir de `ocorrido_em` | atributo de política no dicionário de dados; ausência de operação de exclusão (ADR-G06-01) | modelado e verificado |
| RNF-G06-04 | Indicadores recalculados a cada 15 min; defasagem máxima de 15 min entre evento e indicador | UC-G06-04, DS-G06-06, CT-G06-11 | modelado e verificado |
| RNF-G06-05 | 0 campos clínicos na trilha; 100% dos acessos a prontuário registrados e auditados | CT-G06-05, CT-G06-14; ADR-G06-02 | modelado e verificado |
| RNF-G06-06 | Recepção de eventos com disponibilidade de 99,5% ao mês; 0 eventos perdidos com reentrega em até 24 h | DS-G06-02 (FE-01), UC-G06-01 (FE-01), CT-G06-03 | modelado e verificado |
| RNF-G06-07 | Confirmação de registro em até 1 s (P95) no pico de 120 eventos/min | DS-G06-01 (validação síncrona curta; indicadores assíncronos) | modelado e verificado |
| RNF-G06-08 | Termo de conduta excepcional assinado em até 3 interações e 60 s | WF-G06-03, DS-G06-04 | modelado e verificado |
| RNF-G06-09 | Novo código de evento exige alteração em 1 artefato (catálogo), 0 classes | `CodigoEvento` como dado (diagrama de classes), ADR-G06-03 | modelado e verificado |

## Contratos de módulo consumidos

| Contrato | Origem | Uso no módulo | Campo crítico |
| --- | --- | --- | --- |
| C5 `evento_sensivel` v1.1 (ADR-G06-03) | G1, G2, G3, G4, G5 | entrada única da trilha | `evento_id`, `codigo_evento`, `ocorrido_em`, `chamado_id` |
| Catálogo de marcos (ADR-G06-04) | G1, G2, G3, G4 | indicadores de tempo e de estoque | `CHAMADO_ABERTO`, `ATENDIMENTO_INICIADO`, `CHEGADA_HOSPITAL`, `LEITO_OCUPADO`, `CONSUMO_REGISTRADO` |

## Contratos de módulo fornecidos

| Contrato | Destino | Campo crítico | Estabilidade |
| --- | --- | --- | --- |
| Catálogo de eventos (`CodigoEvento`) | G1–G5 | `codigo`, `exige_justificativa`, `exige_chamado` | estável (versão 1.1) |
| Serviço de assinatura (UC-G06-03) → `termo_id` | G3 (Registrar Recusa) | `termo_id`, `estado` | estável |
| Relatório de conformidade | Auditor e destinatários externos | `hash_relatorio` | estável |
| Indicadores e alertas | Auditor, gestão | `MedicaoIndicador.valor`, `AlertaCompliance.tipo` | estável |

## Rastreio até indicador (bônus da rubrica)

| Regra / requisito | Indicador do G06 | Eventos de base |
| --- | --- | --- |
| RN-01 (classificação em até 4 min, G1) | Classificação acima de 4 min | `CHAMADO_ABERTO`, `CHAMADO_CLASSIFICADO` |
| RN-02 (reclassificação, G1) | Reclassificações por plantão | `PRIORIDADE_RECLASSIFICADA` |
| RN-05 (reserva de leito, G4) | Taxa de reserva negada | `LEITO_RESERVADO`, `LEITO_NEGADO` |
| RN-07 (dispensação de controlado, G5) | Divergência de estoque; consumo por 1.000 | `CONSUMO_REGISTRADO`, `CONTROLADO_DISPENSADO`, `ATENDIMENTO_INICIADO` |
| RN-11 (acesso a dado clínico) | Acessos sem vínculo | `PRONTUARIO_ACESSADO` |
| RN-12 (chamado ao leito) | Tempo chamado→leito; porta-leito | `CHAMADO_ABERTO`, `CHEGADA_HOSPITAL`, `LEITO_OCUPADO` |

## Itens em aberto e riscos

| Item | Impacto | Prazo interno |
| --- | --- | --- |
| Aceite de G1–G5 para o C5 v1.1 e o catálogo de marcos (ADR-G06-03/04) | sem os marcos, indicadores de tempo mostram casos incompletos | antes do PR do M2 |
| Conferência humana da redação vigente da LGPD, MP 2.200-2/2001 e Lei 14.063/2020 | citação normativa errada contamina os requisitos | antes do PR do M3 |
| Validar com o professor a retenção de 5 anos e a janela de 24 h | premissas do grupo | antes da banca |

## Checklist final

- [x] Cada RF tem caso de uso.
- [x] Cada caso de uso tem classe.
- [x] Cada fluxo crítico tem diagrama de sequência.
- [x] Cada RF tem pelo menos um caso de teste.
- [x] Nenhuma célula vazia na matriz.
- [x] Contratos consumidos/fornecidos conferem com
      [`arquitetura-modular.md`](../../docs/arquitetura-modular.md), com as
      alterações registradas em ADR-G06-03 e ADR-G06-04.
