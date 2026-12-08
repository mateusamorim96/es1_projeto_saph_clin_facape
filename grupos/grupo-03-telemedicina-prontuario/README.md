# G03 — Telemedicina e Prontuário Pré-Hospitalar

> Grupo responsável pelo subprocesso **Teleorientação, ficha pré-hospitalar digital e pré-admissão** do SAPH-Clin.
> Módulo: M2 — Telemedicina Regulada e Prontuário Integrado
> Entrega atual: **M3** (E1 a E7) — modelagem completa, 16 casos de teste verificados e 4 wireframes.
> Defesa (M4): materiais em [`defesa/`](defesa/).

## Integrantes

| Nome | Matrícula | Papel no grupo (proposta, o grupo ajusta) |
| --- | --- | --- |
| Luccas Amaro de Castro Alencar | 26249 | requisitos e escopo (E1, E2) |
| Tulio Alves Torres | 26831 | casos de uso e diagramas (E3) |
| Geliton Fernandes de Almeida Filho | 26643 | rastreabilidade, testes e relatório (E6, E7) |

Cada integrante deve ter commits reais no PR (regra de avaliação do professor).

## E1 · Visão e escopo do módulo

**Problema que o módulo resolve.** A informação clínica produzida na rua não chega estruturada ao
hospital: a recepção redigita tudo na chegada e a reserva do leito crítico atrasa. O módulo M2 registra
o que o médico regulador orienta, o que a equipe mede e faz em campo (ficha pré-hospitalar digital) e
transforma esse registro em um pedido de pré-admissão enviado **antes** de a ambulância chegar.

**Onde o módulo começa.** Quando existe um chamado classificado com despacho ativo: o contrato C2
`despacho_ativo` (de G2) abre a ficha. A teleorientação sem viatura também começa aqui (ver Q3).

**Onde o módulo termina.**
- Ao publicar o C3 `pedido_pre_admissao` para G4 e registrar a resposta (reservado ou negado).
- Ao publicar o C4 `consumo_farmaco` para G5, uma vez por fármaco administrado.
- Ao publicar os eventos sensíveis (C5) para G6: `TELEORIENTACAO_REGISTRADA`, `RECUSA_ASSINADA` e `PRONTUARIO_ACESSADO`.
- Ao disponibilizar a ficha consolidada à `EquipeReceptora` (passagem de plantão digital).

**Atores.** `MedicoRegulador`, `EquipeIntervencao`, `EquipeReceptora`.

**Entidades do módulo.** `Teleorientacao`, `Prontuario`, `RegistroSinaisVitais`, `Procedimento`,
`ConsumoFarmaco`, `PreAdmissao` e `RecusaAtendimento` (confirmada no M2, ADR-G03-04).

**Fora do escopo.**
- Decidir o despacho (G2) e a prioridade clínica (G1): este módulo herda a prioridade e nunca a recalcula.
- Aceitar ou negar a reserva de leito (G4) e dar baixa no estoque (G5).
- Criar trilha de auditoria própria ou a assinatura digital (G6): este módulo publica eventos e referencia a assinatura.
- Prontuário hospitalar definitivo, prescrição intra-hospitalar, faturamento e implementação real de APIs ou bancos.

**Premissas adotadas.**

| ID | Premissa | Fonte ou motivo |
| --- | --- | --- |
| P1 | A prioridade do chamado chega ao G3 pelo C2 e é somente leitura. Hoje o C2 não a carrega; a proposta de incluí-la está no ADR-G03-01. Se for recusada, o plano B é consultar G1 por `chamado_id`. | ARQ, C2 e C3; Q1; ADR-G03-01 |
| P2 | O `eta_hospital` é informado pela equipe ou pelo regulador, pois nenhum contrato o fornece. | ARQ, C2 só traz `eta_local`; ver Q2 |
| P3 | A recusa exige três evidências: assinatura do paciente (ou representante), testemunha e ciência do médico regulador. | RN-10 e DEF (Módulo 4); ver Q4 |
| P4 | G4 responde ao C3 com "reservado" ou "negado". O contrato só descreve explicitamente o "negado". | ARQ, C3 |
| P5 | O consentimento do paciente à telemedicina é dispensado em emergência médica. | Res. CFM 2.314/2022, art. 15, parágrafo único (leitura oficial feita pelo grupo; revisão humana do artigo ainda pendente) |
| P6 | A Res. CFM 2.314/2022 não define "teleorientação". O grupo trata a teleorientação como ato de telemedicina registrado pelo médico regulador e aplica os campos do art. 13. | Res. CFM 2.314/2022; decisão do grupo, registrada no ADR-G03-05 |

**Questões em aberto (a levar ao professor ou a decidir em ADR).**

| ID | Questão | Impacto |
| --- | --- | --- |
| Q1 | O C2 não traz `prioridade`, mas o C3 a exige "herdada da triagem". G3 consulta G1 por `chamado_id` ou o contrato C2 passa a incluir o campo? | Mudança de contrato exige ADR e aviso a G1 e G2. **Proposta:** [ADR-G03-01](adr/adr-g03-01-prioridade-herdada-no-c2.md). |
| Q2 | Quem fornece o `eta_hospital`? G2 só entrega `eta_local`. | O prazo da reserva em G4 depende desse campo. |
| Q3 | Como a teleorientação entra em G3 quando não há viatura (sem despacho)? Não há contrato G1/G2 → G3 para esse caso. | O contexto (pergunta 3) e a definição (diagrama de atividades) preveem o desvio para telemedicina. **Proposta:** [ADR-G03-05](adr/adr-g03-05-teleorientacao-vinculada-ao-chamado-com-despacho-opcional.md). |
| Q4 | De quem é a assinatura na recusa? A RN-10 diz só "assinatura e testemunha"; a definição cita a assinatura do médico regulador. E se o paciente se recusa a assinar? | Define os estados de `RecusaAtendimento` (FA-02 do UC-G03-04). **Proposta:** [ADR-G03-04](adr/adr-g03-04-recusa-de-atendimento-como-entidade-com-tres-evidencias.md). |
| Q5 | O envio da pré-admissão é ação sensível (RN-09), mas não há evento correspondente no catálogo de G6. Criar `PRE_ADMISSAO_SOLICITADA`? | Mudança de catálogo exige ADR e aviso a G6. |

**Respostas iniciais às perguntas de domínio do G3.** Resumo (detalhe em [`requisitos.md`](requisitos.md), seção 3):
- *O que registrar antes da chegada?* Sinais vitais com horário de coleta, prioridade herdada, necessidade de leito e ETA.
- *E se a rede cair?* A ficha continua utilizável offline e sincroniza sem duplicar; o pedido fica no estado `PENDENTE_DE_ENVIO`.
- *Como garantir sigilo?* Acesso por perfil, evento para cada acesso, dado clínico cifrado e bloqueio por inatividade.

## Documentos entregues

| Artefato | Onde |
| --- | --- |
| E1 Visão e escopo | este arquivo |
| E2 Catálogo de requisitos (15 RF, 8 RNF) | [`requisitos.md`](requisitos.md) |
| E3 Diagrama de casos de uso (fonte e exportação) | [`diagramas/diagrama-casos-de-uso-g03.puml`](diagramas/diagrama-casos-de-uso-g03.puml), `.svg`, `.png` |
| E3 Catálogo de casos de uso, relacionamentos e justificativas | [`casos-de-uso/uc-g03-00-catalogo-e-relacionamentos.md`](casos-de-uso/uc-g03-00-catalogo-e-relacionamentos.md) |
| E3 Especificação textual (UC-G03-01 a 08) | [`casos-de-uso/`](casos-de-uso/) |
| E4 Diagrama de classes de domínio (9 classes, herança de `RegistroClinico`) | [`diagramas/diagrama-classes-g03.puml`](diagramas/diagrama-classes-g03.puml), `.svg`, `.png` |
| E4 Dicionário de dados | [`dicionario-de-dados.md`](dicionario-de-dados.md) |
| E5 Diagramas de sequência (6, com exceções e indisponibilidades) | [`diagramas/`](diagramas/) (`ds-g03-*.puml`, `.svg`, `.png`) |
| E5 Máquinas de estado (3: ficha, pré-admissão, recusa) | [`diagramas/`](diagramas/) (`me-g03-*.puml`, `.svg`, `.png`) |
| E5 Diagramas de atividades (3) | [`diagramas/`](diagramas/) (`da-g03-*.puml`, `.svg`, `.png`) |
| E5 Índice, tabelas de transição e coerência | [`modelagem-comportamental.md`](modelagem-comportamental.md) |
| E6 ADRs (5: 3 propostos, 2 aceitos) | [`adr/`](adr/) |
| E6 Casos de teste (16, executados como verificação sobre a modelagem) | [`testes/`](testes/) |
| E6 Matriz de rastreabilidade (RF/RNF → UC → classe → sequência → ADR → teste) | [`matriz-rastreabilidade.md`](matriz-rastreabilidade.md) |
| E7 Protótipos de baixa fidelidade (4 wireframes com fonte editável e imagem) | [`prototipos/`](prototipos/) |
| E7 Relatório técnico (decisões, dificuldades, limitações e o que faria diferente) | seção [Relatório técnico (E7)](#relatório-técnico-e7) deste arquivo |
| M4 Roteiro, apresentação, perguntas e checklist da banca | [`defesa/`](defesa/) |

## E7 · Protótipos de baixa fidelidade

Quatro telas cobrem os fluxos com risco de usabilidade em campo. Cada tela tem fonte editável
`.drawio`, vetor `.svg` e imagem `.png`, medidos na moldura de tablet 1024 × 768.

| Wireframe | Tela | Fluxo e requisito | Fontes |
| --- | --- | --- | --- |
| WF-01 | Ficha pré-hospitalar em campo | Registrar sinais vitais offline, com fila local visível — RF-G03-04, RF-G03-07, RNF-G03-04 | [`wf-g03-01-ficha-em-campo.drawio`](prototipos/wf-g03-01-ficha-em-campo.drawio) · [`.svg`](prototipos/wf-g03-01-ficha-em-campo.svg) · [`.png`](prototipos/wf-g03-01-ficha-em-campo.png) |
| WF-02 | Solicitar pré-admissão | Conferir os seis campos do C3 antes do envio, com prioridade somente leitura — RF-G03-09, RF-G03-10, RNF-G03-06 | [`wf-g03-02-solicitar-pre-admissao.drawio`](prototipos/wf-g03-02-solicitar-pre-admissao.drawio) · [`.svg`](prototipos/wf-g03-02-solicitar-pre-admissao.svg) · [`.png`](prototipos/wf-g03-02-solicitar-pre-admissao.png) |
| WF-03 | Registrar recusa de atendimento | Três evidências e os estados da recusa — RF-G03-12, RF-G03-13, RNF-G03-07 | [`wf-g03-03-registrar-recusa.drawio`](prototipos/wf-g03-03-registrar-recusa.drawio) · [`.svg`](prototipos/wf-g03-03-registrar-recusa.svg) · [`.png`](prototipos/wf-g03-03-registrar-recusa.png) |
| WF-04 | Bloqueio por inatividade | Tela bloqueada sem dado de paciente, com reautenticação — RNF-G03-08 | [`wf-g03-04-bloqueio-inatividade.drawio`](prototipos/wf-g03-04-bloqueio-inatividade.drawio) · [`.svg`](prototipos/wf-g03-04-bloqueio-inatividade.svg) · [`.png`](prototipos/wf-g03-04-bloqueio-inatividade.png) |

**Como os wireframes foram verificados.** O CT-G03-14 mede o alvo de toque (≥ 44 × 44 px) e conta os
toques do fluxo de sinais vitais (≤ 8). O CT-G03-13 confere que a tela de bloqueio (WF-04) não mostra
conteúdo clínico. A medição de tempo com 3 testadores é validação de campo e está declarada como
limitação no relatório abaixo.

## Eventos que o módulo publica para G6

- `TELEORIENTACAO_REGISTRADA`
- `PRONTUARIO_ACESSADO`
- `RECUSA_ASSINADA`

## Riscos de modelagem conhecidos

- Transformar a ficha em prontuário hospitalar completo (fora de escopo).
- Recusa sem evidência de assinatura (RN-10).
- Pré-admissão recalculando prioridade em vez de herdar.
- Tratar o consentimento de telemedicina como obrigatório em emergência (a norma o dispensa; ver P5).
- Bloquear o registro clínico por regra de estoque (P-04).
- Sobrescrever registros em vez de versionar (ADR-G03-02).
- Enum de `tipo` do C5 divergente do contrato de G6; alinhamento pendente, sem mudança unilateral.

## Estado da entrega

| Artefato | M1 (Aula 18) | M2 (Aula 24) | M3 (Aula 27) |
| --- | --- | --- | --- |
| E1 Visão e escopo | entregue v1.0 | — | — |
| E2 Catálogo RF/RNF | entregue v1.0 | — | — |
| E3 Casos de uso | entregue v1.0 | — | — |
| E4 Classes + dicionário | — | entregue v1.0 | — |
| E5 Sequência + estados | — | entregue v1.0 | — |
| E6 ADRs, matriz e testes | — | ADRs, matriz e 7 testes escritos | 16 testes verificados; cobertura de rastreio RF/RNF → UC → CT completa, com as lacunas de modelagem declaradas na seção 5 |
| E7 Protótipos + relatório | — | — | 4 wireframes e relatório técnico entregues |

Atualize esta tabela a cada PR: é o primeiro lugar onde o professor olha.

## Como rodar a validação local

```bash
python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M1
python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M2
python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M3
```

## Estrutura da pasta

```text
grupo-03-telemedicina-prontuario/
├── README.md                  ← este arquivo (escopo, premissas, estado, E7)
├── requisitos.md              ← catálogo de RF e RNF (E2)
├── dicionario-de-dados.md     ← dicionário das classes (E4)
├── modelagem-comportamental.md ← índice e transições de estado (E5)
├── matriz-rastreabilidade.md  ← RF/RNF → UC → Classe → Sequência → ADR → CT
├── pr-m2-g03.md               ← texto do PR do M2
├── pr-m3-g03.md               ← texto do PR do M3
├── relatorio-m1-m2.md         ← registro de execução do M1 e M2
├── casos-de-uso/              ← UC-G03-NN-*.md
├── diagramas/                 ← fonte (.puml) + export (.png/.svg): UC, classes, DS, ME, DA
├── prototipos/                ← 4 wireframes (.drawio + .svg + .png)
├── adr/                       ← ADR-G03-NN-*.md
├── testes/                    ← CT-G03-NN-*.md (16, com resultado e evidências)
└── defesa/                    ← roteiro, apresentação, perguntas e checklist (M4)
```

## Relatório técnico (E7)

### 1. O que o módulo entrega

O M2 do SAPH-Clin é o elo entre o que o médico regulador orienta e o que a equipe faz na rua, antes da
chegada ao hospital. A entrega cobre o ciclo completo em modelagem: requisitos, casos de uso, classes,
sequências, estados, atividades, decisões de arquitetura (ADR), 16 casos de teste e 4 wireframes.
Não há código de produção: a avaliação é sobre a qualidade da modelagem e da rastreabilidade.

### 2. Decisões que moldaram o resultado

| Decisão | Por que | Onde está registrada |
| --- | --- | --- |
| A prioridade chega ao G3 pelo C2 e é somente leitura | O C3 exige prioridade herdada, mas o C2 não a trazia; recalcular no G3 violaria a regra de coerência 4 (prioridade é do G1) | [ADR-G03-01](adr/adr-g03-01-prioridade-herdada-no-c2.md) |
| Registros clínicos imutáveis e versionados | Permite correção sem apagar o histórico e sem criar trilha paralela à auditoria do G6 | [ADR-G03-02](adr/adr-g03-02-registros-clinicos-imutaveis-e-versionados.md) |
| Ficha offline-first com sincronização idempotente | A rede em campo é instável; o registro não pode esperar conexão e o reenvio não pode duplicar | [ADR-G03-03](adr/adr-g03-03-ficha-offline-first-com-sincronizacao-idempotente.md) |
| Recusa como entidade com três evidências | A RN-10 exige evidência; sem as três, a recusa não publica evento | [ADR-G03-04](adr/adr-g03-04-recusa-de-atendimento-como-entidade-com-tres-evidencias.md) |
| Teleorientação vinculada ao chamado, com despacho opcional | O domínio prevê telemedicina sem viatura, mas não havia contrato G1/G2 para esse caso | [ADR-G03-05](adr/adr-g03-05-teleorientacao-vinculada-ao-chamado-com-despacho-opcional.md) |

### 3. Como os testes foram executados

O curso pede modelagem, não implementação. Por isso a execução dos 16 casos de teste foi uma
**verificação sobre a modelagem**: cada CT foi confrontado com o diagrama, a máquina de estados, o
dicionário, o wireframe ou a matriz correspondente, e o resultado foi registrado com as evidências.
Onde o alvo é numérico (tempo de sincronização, tempo de publicação do C3, teste com pessoas), o
modelo prova o desenho e a cobertura; a medição final fica como alvo de implementação.

### 4. Dificuldades encontradas

1. **Contratos com lacuna.** O C2 não trazia prioridade e nenhum contrato fornecia `eta_hospital`.
   A saída foi propor mudanças por ADR (ADR-G03-01) e declarar a premissa P2, em vez de inventar um
   campo e seguir como se o contrato já existisse.
2. **Fronteira entre módulos.** O G3 encosta em G1 (prioridade), G2 (despacho), G4 (leito), G5
   (estoque) e G6 (auditoria). Manter cada dado com seu dono exigiu disciplina: o G3 herda, publica e
   referencia, mas não recalcula nem duplica.
3. **Execução sem código.** Foi preciso definir o que significa "executar" um caso de teste em um
   projeto de modelagem. A solução foi padronizar a evidência em cada CT, o que também deixou claro o
   que ainda depende de medição real.
4. **Nomenclatura e rastreabilidade.** A matriz só funciona quando os identificadores são os mesmos no
   caso de uso, no diagrama, no ADR e no teste. A revisão de consistência consumiu mais tempo do que a
   escrita inicial de cada artefato.

### 5. Limitações conhecidas

- Não há implementação: medições de desempenho (RNF-G03-01 e RNF-G03-06) e o teste de usabilidade com
  3 pessoas (RNF-G03-04) são alvos de implementação, verificados no modelo e no wireframe.
- ADR-G03-01, ADR-G03-04 e ADR-G03-05 estão **propostos**: dependem do aceite de G1, G2 e G6. Cada um
  tem plano B descrito; sem aceite, vale o plano B.
- As questões Q2 (origem do `eta_hospital`) e Q5 (evento da pré-admissão) permanecem abertas e devem
  ser levadas ao professor.
- Os alvos marcados como premissa do grupo (45 s, 8 toques, 2 min de bloqueio, 20 pedidos/min) precisam
  de validação com dados reais antes de virar requisito contratual.
- O RNF-G03-05 foi delimitado a teleorientações e documentos emitidos por telemedicina; os handoffs C3/C4
  não são atos de telemedicina e não carregam nome/CRM do médico.
- O enum de `tipo` do C5 ainda diverge do contrato descrito em `docs/arquitetura-modular.md`; o alinhamento
  com o dono do G6 é pendência declarada e não foi feito unilateralmente.
- A releitura dos artigos citados da Res. CFM 2.314/2022 é uma revisão humana pendente e está
  registrada como risco no README e na matriz.

### 6. O que o grupo faria diferente

- Teria fechado as lacunas de contrato (Q1, Q2, Q3 e Q5) no M1, antes de desenhar as sequências; hoje
  três ADRs propostos carregam esse custo para o fim do projeto.
- Teria feito o teste de usabilidade com 3 pessoas assim que o WF-01 existiu, para trocar a premissa de
  45 s por um número medido.
- Teria mantido um glossário de identificadores desde o início, reduzindo o retrabalho de consistência
  entre UC, diagrama, ADR, teste e matriz.
- Teria separado os ADRs por contrato afetado (C2, C3 e catálogo de eventos do G6) para acelerar o
  aceite pelos grupos donos.

## Defesa (M4)

Os materiais da banca estão em [`defesa/`](defesa/): roteiro de apresentação, slides, perguntas
prováveis com respostas e checklist de entrega. A narrativa recomendada é: problema → decisões de
contrato → demonstração dos wireframes → evidências dos testes → riscos e limitações.
