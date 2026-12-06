# Matriz de Rastreabilidade — G02

Matriz alinhada ao catálogo RF/RNF da seção 2 do [README do G02](README.md).
Os nomes das classes correspondem ao dicionário de dados e aos diagramas
existentes; os contratos C1, C2 e C5 são definidos em
[`docs/arquitetura-modular.md`](../../docs/arquitetura-modular.md).

## Requisitos funcionais

| RF | Descrição curta | Caso de uso | Classe(s) | Sequência / modelo | Caso de teste | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RF-G02-01 | Recepcionar chamado classificado e ordenar fila por gravidade | UC-G02-01 | Chamado (referência), Despacho | DS-G02-01 | CT-G02-01 | coberto |
| RF-G02-02 | Recomendar tipo compatível e ordenar viaturas por proximidade | UC-G02-01, UC-G02-05 | Chamado (referência), ViaturaUSB, ViaturaUSA, Base, Equipe | DS-G02-01 | CT-G02-01, CT-G02-08 | coberto |
| RF-G02-03 | Confirmar despacho de viatura e equipe | UC-G02-01 | Despacho, Viatura, Equipe | DS-G02-01 | CT-G02-02, CT-G02-07 | coberto |
| RF-G02-04 | Registrar aceite da equipe e atualizar ETA | UC-G02-01 | Despacho, Equipe | DS-G02-01 | CT-G02-03 | coberto |
| RF-G02-05 | Controlar transições do ciclo de vida da viatura | UC-G02-03, UC-G02-04 | Viatura, HistoricoEstadoViatura | DS-G02-03, diagrama-estados-viatura | CT-G02-04 | coberto |
| RF-G02-06 | Acionar USA em apoio ao chamado em atendimento | UC-G02-02 | Despacho, ViaturaUSA, Equipe, Chamado (referência) | DS-G02-02 | CT-G02-05 | coberto |
| RF-G02-07 | Tratar indisponibilidade de frota com decisão justificada | UC-G02-01, UC-G02-02, UC-G02-04 | RegistroIndisponibilidade, Base, Chamado (referência) | DS-G02-04 | CT-G02-06 | coberto |
| RF-G02-08 | Publicar eventos sensíveis de despacho e apoio avançado | UC-G02-01, UC-G02-02 | Despacho | DS-G02-01, DS-G02-02 | CT-G02-02, CT-G02-05, CT-G02-10 | coberto |

## Requisitos não funcionais

| RNF | Métrica e alvo | Como é verificado | Caso(s) de teste | Status |
| --- | --- | --- | --- | --- |
| RNF-G02-01 | Listagem e cálculo de proximidade para prioridade VERMELHO em até 1,5 s com até 30 chamados simultâneos | Medir a consulta completa no cenário de carga definido, sem incluir integração externa de tráfego | CT-G02-08 | coberto |
| RNF-G02-02 | 100% das tentativas concorrentes pela mesma viatura são bloqueadas; zero despachos duplicados | Submeter confirmações concorrentes e conferir os despachos ativos por viatura | CT-G02-07 | coberto |
| RNF-G02-03 | 100% dos despachos locais prosseguem sem bloqueio síncrono em falha de G3/G6; retentativa em até 5 s | Indisponibilizar cada consumidor e medir confirmação local e reentrega | CT-G02-09 | coberto |
| RNF-G02-04 | 100% dos despachos e acionamentos USA geram evento imutável, idempotente e com timestamp do fato até 2 s após confirmação | Comparar confirmação e evento C5; reenviar o mesmo evento_id e verificar que não duplica | CT-G02-10 | coberto |
| RNF-G02-05 | Confirmação de despacho exige no máximo 3 interações após selecionar o chamado | Contar as interações do fluxo principal no protótipo da Central de Regulação | CT-G02-11 | coberto |

## Contratos de módulo consumidos

| Contrato | Origem | Uso no módulo | Campo crítico |
| --- | --- | --- | --- |
| C1 `chamado_classificado` | G1 | Entrada da fila, classificação recebida e recomendação operacional | `chamado_id`, `prioridade`, `localizacao`, `triagem_em` |

## Contratos de módulo fornecidos

| Contrato | Destino | Uso no módulo | Campo crítico |
| --- | --- | --- | --- |
| C2 `despacho_ativo` | G3 | Comunicar o despacho confirmado e o ETA após aceite | `despacho_id`, `chamado_id`, `viatura_id`, `tipo`, `equipe_id`, `eta_local` |
| C5 `evento_sensivel` | G6 | Auditar despacho e acionamento de suporte avançado | `evento_id`, `tipo`, `ator_id`/`papel`, `entidade`/`entidade_id`, `ocorrido_em`, `resultado`, `justificativa` quando aplicável |

## Pendências e riscos conhecidos

| Item | Impacto | Tratamento |
| --- | --- | --- |
| A definição de prioridade e a composição mínima de equipe devem permanecer sob responsabilidade dos contratos e regras de domínio vigentes; o G2 não reclassifica o chamado | Evita decisão clínica ou duplicação de responsabilidade pelo G2 | Conferir C1 e RN-03 na revisão dos casos de uso antes da implementação |
| Os limites de desempenho e entrega são critérios de projeto, não medições de uma implementação | Não há sistema executável neste trabalho de modelagem | Executar CT-G02-07 a CT-G02-11 quando houver implementação; até lá, revisar os cenários e protótipos |

## Cobertura final

- Cada RF-G02-01 a RF-G02-08 possui caso de uso, modelo/fluxo e caso de teste associado.
- Cada RNF-G02-01 a RNF-G02-05 tem métrica, procedimento de verificação e caso de teste.
- CT-G02-07 cobre concorrência e a fronteira de dupla alocação (RN-04).
- Os protótipos e suas fontes estão em [`prototipos/`](prototipos/).
