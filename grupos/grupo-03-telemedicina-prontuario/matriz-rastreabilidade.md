# Matriz de Rastreabilidade — G03

> Versão M3. Os 15 requisitos funcionais e os 8 não funcionais têm caso de uso, classe, diagrama e caso
> de teste. Os 16 casos de teste foram executados como verificação sobre a modelagem (não há código):
> cada `testes/ct-g03-*.md` registra as evidências e o resultado. Requisitos em
> [`requisitos.md`](requisitos.md); classes em [`dicionario-de-dados.md`](dicionario-de-dados.md);
> sequências e estados em [`modelagem-comportamental.md`](modelagem-comportamental.md).

## Requisitos funcionais

| RF | Descrição curta | Caso de uso | Classe(s) | Sequência / Estado | ADR | Caso de teste | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RF-G03-01 | Registrar teleorientação | UC-G03-01 | Teleorientacao | DS-G03-01, DA-G03-03 | ADR-G03-05 | CT-G03-08, CT-G03-16 | verificado (M3) |
| RF-G03-02 | Publicar `TELEORIENTACAO_REGISTRADA` | UC-G03-01 | Teleorientacao, PublicacaoEvento | DS-G03-01, DA-G03-03 | — | CT-G03-08, CT-G03-16 | verificado (M3) |
| RF-G03-03 | Abrir ficha ao receber C2 | UC-G03-02 | Prontuario | DS-G03-04, ME-G03-01 | ADR-G03-01 | CT-G03-09 | verificado (M3) |
| RF-G03-04 | Registrar sinais vitais com histórico | UC-G03-02 | RegistroClinico, RegistroSinaisVitais | DS-G03-04 | ADR-G03-02 | CT-G03-10 | verificado (M3) |
| RF-G03-05 | Registrar procedimentos | UC-G03-02 | RegistroClinico, Procedimento | DS-G03-04 | ADR-G03-02 | CT-G03-11 | verificado (M3) |
| RF-G03-06 | Registrar fármaco e publicar C4 | UC-G03-06 | RegistroClinico, ConsumoFarmaco | DS-G03-04 | ADR-G03-02 | CT-G03-12 | verificado (M3) |
| RF-G03-07 | Ficha disponível offline | UC-G03-02, UC-G03-08 | RegistroClinico | DS-G03-04 | ADR-G03-03 | CT-G03-04 | verificado (M3) |
| RF-G03-08 | Sincronizar sem duplicar | UC-G03-08 | RegistroClinico | DS-G03-04, ME-G03-01 | ADR-G03-03 | CT-G03-04 | verificado (M3) |
| RF-G03-09 | Emitir pedido de pré-admissão (C3) | UC-G03-03 | PreAdmissao, Prontuario, RegistroSinaisVitais | DS-G03-02, ME-G03-02, DA-G03-01 | ADR-G03-01 | CT-G03-01 | verificado (M3) |
| RF-G03-10 | Validar prioridade e completude | UC-G03-05 | PreAdmissao, Prontuario | DS-G03-02, DA-G03-01 | ADR-G03-01 | CT-G03-01, CT-G03-02 | verificado (M3) |
| RF-G03-11 | Tratar resposta de G4 | UC-G03-03 | PreAdmissao | DS-G03-03, ME-G03-02 | — | CT-G03-03 | verificado (M3) |
| RF-G03-12 | Registrar recusa com três evidências | UC-G03-04 | RecusaAtendimento, Prontuario | DS-G03-05, ME-G03-03, DA-G03-02 | ADR-G03-04 | CT-G03-05 | verificado (M3) |
| RF-G03-13 | Publicar `RECUSA_ASSINADA` | UC-G03-04 | RecusaAtendimento, PublicacaoEvento | DS-G03-05 | ADR-G03-04 | CT-G03-05 | verificado (M3) |
| RF-G03-14 | Restringir acesso por perfil | UC-G03-07 | Prontuario | DS-G03-06 | — | CT-G03-06 | verificado (M3) |
| RF-G03-15 | Registrar acesso e publicar `PRONTUARIO_ACESSADO` | UC-G03-07 | Prontuario, PublicacaoEvento | DS-G03-06 | — | CT-G03-06 | verificado (M3) |

## Requisitos não funcionais

| RNF | Métrica e alvo | Onde aparece no modelo | Como foi verificado | Status |
| --- | --- | --- | --- | --- |
| RNF-G03-01 | Sincronização ≤ 5 s (p95), ficha de até 30 + 20 + 10 registros | DS-G03-04; ADR-G03-03 | CT-G03-07 (modelo e dimensionamento) | verificado no modelo; medição é alvo de implementação |
| RNF-G03-02 | 0 registros perdidos em 3 cenários de queda | DS-G03-04; `RegistroClinico.sincronizacao`; ADR-G03-03 | CT-G03-04 | verificado (M3) |
| RNF-G03-03 | 100% dos campos clínicos cifrados | dicionário de dados (campos clínicos identificados) | CT-G03-13 (inspeção do modelo) | verificado (M3) |
| RNF-G03-04 | alvo de toque ≥ 44 px; sinais vitais em ≤ 45 s e ≤ 8 toques | wireframes WF-01 e WF-02 | CT-G03-14 (alvos e toques) | verificado no wireframe; tempo com 3 pessoas é validação de campo |
| RNF-G03-05 | 100% dos registros de telemedicina com nome e CRM, data/hora e indicação de telemedicina (handoffs C3/C4 fora do alvo) | `Teleorientacao.medico_nome`, `medico_crm`, `emitida_por_telemedicina` | CT-G03-08 (inspeção do dicionário) | verificado (M3) |
| RNF-G03-06 | C3 publicado em ≤ 3 s (p95) a 20 pedidos/min | DS-G03-02, DA-G03-01 | CT-G03-15 (análise do caminho crítico) | verificado no modelo; medição é alvo de implementação |
| RNF-G03-07 | 100% dos campos de C3, C4 e C5 conforme o contrato | seção "Mapa de contratos" do dicionário | CT-G03-12 e conferência da matriz | verificado (M3) |
| RNF-G03-08 | bloqueio por inatividade em ≤ 2 min | FE-04 do UC-G03-02; WF-04 | CT-G03-13 | verificado (M3) |

## Casos de uso → diagramas

| UC | Sequência | Estado | Atividade |
| --- | --- | --- | --- |
| UC-G03-01 | DS-G03-01 | — | DA-G03-03 |
| UC-G03-02 | DS-G03-04 | ME-G03-01 | — |
| UC-G03-03 | DS-G03-02, DS-G03-03 | ME-G03-01, ME-G03-02 | DA-G03-01 |
| UC-G03-04 | DS-G03-05 | ME-G03-03 | DA-G03-02 |
| UC-G03-05 | DS-G03-02 | — | DA-G03-01 |
| UC-G03-06 | DS-G03-04 | — | — |
| UC-G03-07 | DS-G03-06 | — | — |
| UC-G03-08 | DS-G03-04 | — | — |

## Decisões (ADR)

| ADR | Decisão | Status | Questão que resolve |
| --- | --- | --- | --- |
| [ADR-G03-01](adr/adr-g03-01-prioridade-herdada-no-c2.md) | A prioridade chega no C2 e é somente leitura | proposto | Q1 |
| [ADR-G03-02](adr/adr-g03-02-registros-clinicos-imutaveis-e-versionados.md) | Registros clínicos imutáveis e versionados | aceito | decisão interna |
| [ADR-G03-03](adr/adr-g03-03-ficha-offline-first-com-sincronizacao-idempotente.md) | Ficha offline-first com sincronização idempotente | aceito | decisão interna |
| [ADR-G03-04](adr/adr-g03-04-recusa-de-atendimento-como-entidade-com-tres-evidencias.md) | Recusa como entidade com três evidências | proposto | Q4 |
| [ADR-G03-05](adr/adr-g03-05-teleorientacao-vinculada-ao-chamado-com-despacho-opcional.md) | Teleorientação vinculada ao chamado, despacho opcional | proposto | Q3 |

## Contratos consumidos

| Contrato | Origem | Uso no módulo | Campo crítico |
| --- | --- | --- | --- |
| C2 `despacho_ativo` | G2 | abre a ficha (RF-G03-03) | `despacho_id`, `chamado_id`, `equipe_id`; `prioridade` se o ADR-G03-01 for aceito |
| `sem_viatura_disponivel` (proposto) | G2 | teleorientação sem despacho (ADR-G03-05) | `chamado_id`, motivo |
| Resposta ao C3 (`reservado` ou `negado`) | G4 | atualiza a pré-admissão (RF-G03-11) | motivo do `negado`, `reserva_ref` |
| `registrarAssinatura` (proposto) | G6 | evidências da recusa (ADR-G03-04) | `assinatura_id` |

## Contratos fornecidos

| Contrato | Destino | Campo crítico | Estabilidade |
| --- | --- | --- | --- |
| C3 `pedido_pre_admissao` | G4 | `prontuario_id`, `prioridade`, `necessidade`, `eta_hospital` | estável, com Q2 em aberto |
| C4 `consumo_farmaco` | G5 | `lote`, `item_id`, `prontuario_id` | estável |
| C5 `evento_sensivel` (3 tipos) | G6 | `evento_id`, `tipo`, `ator_id`, `resultado` | estável, com Q5 em aberto |

## Rastreio a indicadores de G06 (bônus)

| RF | Indicador de G06 | Como o requisito alimenta o indicador |
| --- | --- | --- |
| RF-G03-11 | Taxa de reserva negada | cada pedido e seu desfecho ficam registrados e contáveis |
| RF-G03-09 | Tempo porta-leito | horário de envio do pedido e ETA ao hospital |
| RF-G03-01 | Tempo de resposta | horário do fato da teleorientação |
| RF-G03-15 | Auditoria de acesso a prontuário | cada acesso gera evento `PRONTUARIO_ACESSADO` |

## Como os testes foram executados

Não há implementação de software no projeto. A execução de cada CT foi uma **verificação sobre a
modelagem**: o caso de teste foi confrontado com o diagrama, a máquina de estados, o dicionário, o
wireframe ou a matriz correspondente. Cada arquivo em [`testes/`](testes/) registra o resultado e as
evidências. Onde o alvo é numérico (tempo de sincronização, tempo do C3, teste com pessoas), o modelo
prova o desenho e a cobertura, mas a medição final é declarada como alvo de implementação.

## Riscos residuais e planos

| Item | Impacto | Plano |
| --- | --- | --- |
| Aceite de G1 e G2 (ADR-G03-01), G2 (ADR-G03-05) e G6 (ADR-G03-04) | mudam contratos; sem aceite, vale o plano B de cada ADR | levar ao professor e aos grupos donos antes da banca |
| Q2 (origem do `eta_hospital`) e Q5 (evento da pré-admissão) | decisão de contrato ainda aberta | registrar ADR complementar se o professor exigir |
| Alvos numéricos de desempenho e usabilidade | são premissas do grupo | medir na implementação; não bloquear a modelagem |
| Teste de usabilidade com 3 pessoas | não executado | declarado como limitação no relatório técnico |
| RNF-G03-05 x conteúdo do C3 | o RNF fala de documentos de telemedicina; o C3 é handoff e não carrega nome/CRM | alvo restrito a teleorientações e documentos emitidos por telemedicina; C3 fora do escopo do RNF |
| Enum de `tipo` do C5 | `arquitetura-modular.md` usa categorias (`REGULACAO`, `DESPACHO`, ...); o G3 usa nomes de evento | alinhar com o dono do G6 antes do M4; o G3 não muda o contrato unilateralmente |
| Releitura dos artigos citados da Res. CFM 2.314/2022 | RNF-G03-05 e premissas P5 e P6 | revisão humana registrada no relatório técnico |

## Checklist final

- [x] Cada RF tem caso de uso.
- [x] Cada RF tem classe de domínio.
- [x] Cada fluxo crítico tem diagrama de sequência.
- [x] Cada RF tem pelo menos um caso de teste (RF-G03-01 a 15 cobertos por CT-G03-01 a CT-G03-15, com CT-G03-16 específico para o desvio sem viatura).
- [x] Cada RNF tem forma de verificação e caso de teste associado.
- [x] A cobertura de rastreio é completa: cada RF e cada RNF tem caso de uso, classe/diagrama e caso de teste associados.
- [x] As lacunas de modelagem são declaradas e não escondidas: transições de encerramento da ME-G03-01, artefatos do desvio sem viatura (ADR-G03-05), escopo do RNF-G03-05 e divergência do enum de C5. O detalhe está na seção "Riscos residuais e planos" desta matriz e na seção 5 do `README.md`.
- [x] Contratos consumidos e fornecidos conferem com [`arquitetura-modular.md`](../../docs/arquitetura-modular.md), com as lacunas Q1, Q2, Q3 e Q5 declaradas e as propostas marcadas como tais.
