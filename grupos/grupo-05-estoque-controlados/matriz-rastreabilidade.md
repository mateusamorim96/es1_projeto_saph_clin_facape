# Matriz de Rastreabilidade — G05

Os vínculos abaixo utilizam os seis casos de uso, seis ADRs e cinco casos de teste revisados. As classes e sequências referenciam os arquivos existentes; o status parcial indica que o modelo gráfico ainda não representa integralmente os detalhes da especificação revisada. Nenhum teste foi executado. Os protótipos não fazem parte das colunas exigidas para esta matriz.

## Requisitos funcionais

| RF | Descrição curta | Caso de uso | Classe(s) | Sequência | Caso de teste | Status |
| --- | --- | --- | --- | --- | --- | --- |
| RF-G05-01 | Registro de consumo em campo (C4) | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md) | `ItemEstoque`, `Lote`, `Maleta`, `MovimentacaoEstoque` | [DS-G05-01](diagramas/sequencia-01-registrar-consumo.pdf) | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md) | Parcial — campos C4 e vínculo inequívoco não estão completos no modelo. |
| RF-G05-02 | Saldo por item, lote e maleta; vínculo da dispensação | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md), [UC-G05-06](casos-de-uso/uc-g05-06-validar-lote-e-validade.md) | `ItemEstoque`, `Lote`, `Maleta`, `MovimentacaoEstoque` | [DS-G05-01](diagramas/sequencia-01-registrar-consumo.pdf), [DS-G05-03](diagramas/sequencia-03-dispensar-controlado.png) | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md), [CT-G05-03](testes/ct-g05-03-fronteira-validade-e-alerta.md) | Parcial — saldo por maleta e vínculos da saída a completar. |
| RF-G05-03 | Validação de lote e bloqueio de saída inválida | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md), [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md), [UC-G05-06](casos-de-uso/uc-g05-06-validar-lote-e-validade.md) | `ItemEstoque`, `Lote` | [DS-G05-01](diagramas/sequencia-01-registrar-consumo.pdf), [DS-G05-02](diagramas/sequencia-02-bloquear-item.pdf), [DS-G05-03](diagramas/sequencia-03-dispensar-controlado.png) | [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md), [CT-G05-03](testes/ct-g05-03-fronteira-validade-e-alerta.md), [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md) | Parcial — validação e bloqueio existem; alinhar transições e regra de validade. |
| RF-G05-04 | Autorização farmacêutica antes da baixa | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md) | `MovimentacaoEstoque`, `AutorizacaoDispensacao` | [DS-G05-01](diagramas/sequencia-01-registrar-consumo.pdf), [DS-G05-03](diagramas/sequencia-03-dispensar-controlado.png) | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md), [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md) | Parcial — autorização consta em DS-G05-03; falta alinhamento com DS-G05-01 e limites autorizados. |
| RF-G05-05 | Reposição de maleta conforme saldo e autorização | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-03](casos-de-uso/uc-g05-03-solicitar-reposicao-maleta.md) | `ItemEstoque`, `Lote`, `Maleta`, `MovimentacaoEstoque` | [DS-G05-04](diagramas/sequencia-04-solicitar-reposicao.png) | [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md) | Parcial — solicitação e recebimento autorizado não estão integralmente modelados. |
| RF-G05-06 | Travamento por vencimento ou suspeita sanitária | [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md) | `Lote`, `MovimentacaoEstoque` | [DS-G05-02](diagramas/sequencia-02-bloquear-item.pdf) | [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md) | Parcial — bloqueio representado; completar sinalização imediata e falha C5. |
| RF-G05-07 | Conciliação de estoque e registro de divergências | [UC-G05-05](casos-de-uso/uc-g05-05-conciliar-estoque-maleta.md) | `ItemEstoque`, `Lote`, `Maleta`, `MovimentacaoEstoque` | [DS-G05-05](diagramas/sequencia-05-conciliar-estoque.png) | [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md) | Parcial — comparação representada; registro e tratamento da divergência a completar. |
| RF-G05-08 | Eventos sensíveis e reentrega ao G06 | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md), [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md), [UC-G05-05](casos-de-uso/uc-g05-05-conciliar-estoque-maleta.md) | `Lote`, `Maleta`, `MovimentacaoEstoque`, `AutorizacaoDispensacao` | [DS-G05-01](diagramas/sequencia-01-registrar-consumo.pdf), [DS-G05-02](diagramas/sequencia-02-bloquear-item.pdf), [DS-G05-03](diagramas/sequencia-03-dispensar-controlado.png), [DS-G05-05](diagramas/sequencia-05-conciliar-estoque.png) | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md), [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md), [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md), [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md) | Parcial — comunicação representada; reentrega e mapeamento C5 a validar. |

**Referência estrutural:** [Diagrama de classes](diagramas/diagrama-classes.pdf) e [dicionário de dados](diagramas/dicionario-dados.md). Os registros de reposição, conciliação e divergência e a representação de `Farmaceutico` ainda não estão completos no modelo; por isso não aparecem na coluna de classes como se já existissem.

**Referências complementares:** a [máquina de estados do lote](diagramas/maquina-estados-lote.pdf) complementa RF-G05-03 e RF-G05-06; o [diagrama de atividades da conciliação](diagramas/atividades-conciliacao-estoque.pdf) complementa RF-G05-07. O UC-G05-06 utiliza as sequências dos casos que o incluem, sem sequência própria.

## Requisitos não funcionais

| RNF | Métrica e alvo | Como é verificado | Status |
| --- | --- | --- | --- |
| RNF-G05-01 | Registrar e confirmar localmente a baixa de controlado em campo em até 3 s, contados do recebimento dos dados válidos com autorização disponível até a confirmação local. | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md), passo 8: medir o intervalo definido. | Não executado — sem medição de desempenho. |
| RNF-G05-02 | Preservar em 100% dos registros de consumo o vínculo lote → paciente (referência ao prontuário) → profissional responsável, com os campos obrigatórios do C4. | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md): conferir os vínculos e os sete campos do C4 da movimentação. Verificar a cobertura dos registros quando houver execução. | Não executado — atributos e vínculos ainda precisam de representação completa. |
| RNF-G05-03 | Zero dispensações de controlado sem autorização válida registrada anteriormente e compatível com a saída. | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md) e [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md): conferir autorização anterior à saída, negativas sem baixa e aprovação parcial. | Não executado — fluxos textuais e testes especificados. |
| RNF-G05-04 | Apresentar alerta em 100% dos lotes aptos com 0 a 30 dias de validade restante; não alertar por proximidade acima de 30 dias, conforme hipótese de validade adotada. | [CT-G05-03](testes/ct-g05-03-fronteira-validade-e-alerta.md): verificar D+31, D+30, D+1, D e o bloqueio em D+1 do lote que vence em D. | Não executado — hipótese do dia de validade a confirmar. |
| RNF-G05-05 | Atender a 100% dos itens aplicáveis de um checklist de dados e registros obrigatórios, a ser validado pelo grupo com base na Portaria SVS/MS 344/1998 e na RDC 22/2014 citadas pelo professor. | Revisão humana da redação vigente e da aplicabilidade das normas; confrontar cada item aplicável com dicionário, registros de movimentação, autorização e eventos. [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md), [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md) e [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md) fornecem evidências de domínio, não prova normativa. | Não verificado — checklist normativo ainda não validado. |

## Decisões relacionadas aos requisitos

| ADR | RFs relacionados | Verificação prevista |
| --- | --- | --- |
| [ADR-G05-01](adr/adr-g05-01-estoque-modelado-por-lote.md) | RF-G05-01, RF-G05-02, RF-G05-03 | [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md) e [CT-G05-03](testes/ct-g05-03-fronteira-validade-e-alerta.md); revisão de saldo por maleta e de identificação do lote no modelo. |
| [ADR-G05-02](adr/adr-g05-02-autorizacao-antes-da-baixa-de-controlado.md) | RF-G05-01, RF-G05-02, RF-G05-04 | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md) e [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md). |
| [ADR-G05-03](adr/adr-g05-03-bloqueio-de-itens.md) | RF-G05-03, RF-G05-06 | [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md), [CT-G05-03](testes/ct-g05-03-fronteira-validade-e-alerta.md) e [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md). |
| [ADR-G05-04](adr/adr-g05-04-integracao-g03-g06.md) | RF-G05-01, RF-G05-08 | [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md), [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md), [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md) e [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md); alinhamento C4/C5. |
| [ADR-G05-05](adr/adr-g05-05-reposicao-autorizada.md) | RF-G05-05 | [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md). |
| [ADR-G05-06](adr/adr-g05-06-conciliacao-sem-ajuste-automatico.md) | RF-G05-07, RF-G05-08 | [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md). |

Os ADRs permanecem com status `proposto`, até validação pelo grupo.

## Contratos de módulo consumidos

| Contrato | Origem | Uso no módulo | Campo crítico |
| --- | --- | --- | --- |
| C4 `consumo_farmaco` | G03 (registro de campo) | Entrada do UC-G05-01; informa consumo e vínculo clínico para a movimentação única. RF-G05-01 e RF-G05-02. | `item_id`, `lote`, `quantidade`, `via`, `horario`, `responsavel_id`, `prontuario_id` (obrigatórios) |

A maleta é identificada pelo vínculo com a equipe e o atendimento. O C4 não possui identificador único de consumo. A identificação inequívoca da saída deve ser definida internamente ou alinhada com G03 por ADR, sem presumir duplicidade apenas pela igualdade de campos. Ver ADR-G05-01, ADR-G05-02, ADR-G05-04 e CT-G05-01.

## Contratos de módulo fornecidos

| Contrato | Destino | Campo crítico | Estabilidade |
| --- | --- | --- | --- |
| C5 `evento_sensivel` | G06 | `evento_id`, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado`; `justificativa` obrigatória em exceções | Estrutura oficial preservada; mapeamento das designações do grupo ainda sujeito a acordo com G06. |

O RF-G05-08 utiliza C5 nos UC-G05-01, UC-G05-02, UC-G05-04 e UC-G05-05. O catálogo mínimo prevê `CONTROLADO_DISPENSADO` e `ITEM_TRAVADO`. A categoria `DISPENSACAO` para o primeiro é proposta; a representação do segundo e de negativas, erros e vencimento automático precisa de confirmação. `ESTOQUE_CONCILIADO` é uma proposta do grupo, não um novo tipo aprovado. O evento conserva seu identificador e horário do fato na reentrega, sem nova operação de estoque. Ver ADR-G05-04 e CT-G05-01, CT-G05-02, CT-G05-04 e CT-G05-05.

## Rastreabilidade até os indicadores do G06 

| Indicador (definição do professor) | RFs relacionados | Origem dos dados e verificação |
| --- | --- | --- |
| Consumo por 1.000 atendimentos: dispensações ÷ atendimentos × 1.000 | RF-G05-01, RF-G05-02 | C4, vínculo com prontuário e saída única registrada em MovimentacaoEstoque; CT-G05-01 verifica a saída sem duplicação. O total de atendimentos e o cálculo pertencem ao G06, em integração com os módulos responsáveis. |
| Divergência de estoque: valor absoluto de consumido menos baixado, por maleta | RF-G05-01, RF-G05-02, RF-G05-07 | Consumo C4, movimentações por maleta e registros de conciliação; CT-G05-01 verifica consumo e baixa única e CT-G05-04 verifica diferenças físicas. O indicador do professor compara consumido e baixado; a diferença física menos saldo registrado do UC-G05-05 é informação complementar, não a mesma fórmula. |

Fonte: [Arquitetura modular, seção 5](../../docs/arquitetura-modular.md). A matriz identifica a contribuição de G05 aos indicadores; o cálculo, a disponibilidade efetiva dos dados e a integração com G06 ainda não foram demonstrados.

## Pendências e riscos

| Item | Impacto | Prazo interno |
| --- | --- | --- |
| Rever classes e dicionário (saldo por maleta, farmacêutico, campos C4, autorização, registros de reposição e conciliação). | E4 e coerência entre requisitos e modelo. | Revisão do modelo antes da banca. |
| Alinhar sequências, atividades e estados aos UCs revisados e adicionar as fontes editáveis dos oito diagramas anteriores. | E4/E5; diagramas sem fonte não contam na avaliação. | Revisão do modelo antes da banca. |
| Confirmar regra do dia da validade e alvos refinados dos RNFs; verificar as normas citadas no RNF-G05-05. | CT-G05-03, RNFs e conformidade. | Revisão pelo grupo antes da banca. |
| Validar propostas dos ADRs, identificação do consumo com G03 e mapeamento de eventos com G06. | Coerência modular, idempotência e indicadores. | Antes da validação final dos contratos. |
| Conferir os casos de teste com a modelagem e registrar somente resultados realmente obtidos. | E6; sem execução não há comprovação de resultado ou desempenho. | Após revisão do modelo. |

Os prazos acima indicam a ordem de revisão sugerida, sem estabelecer datas ou compromissos que o grupo ainda não confirmou.

## Checklist final

- [x] Cada RF tem caso de uso associado.
- [x] Cada caso de uso tem classes associadas na rastreabilidade (a cobertura estrutural ainda é parcial).
- [ ] Cada fluxo crítico tem diagrama de sequência coerente com a especificação revisada.
- [x] Cada RF tem pelo menos um caso de teste associado.
- [ ] Nenhuma lacuna de modelagem ou verificação no M3: a matriz está preenchida, mas as limitações acima continuam abertas.
- [ ] Contratos consumidos e fornecidos validados com os grupos envolvidos: campos oficiais conferidos com a [arquitetura modular](../../docs/arquitetura-modular.md), mapeamento C5 e vínculo de consumo ainda a confirmar.
