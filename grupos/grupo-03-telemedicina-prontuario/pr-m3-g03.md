Título do PR: `[G03] Entrega M3 — testes verificados, wireframes e relatório`

## 📦 PR do Grupo: G03 — Telemedicina e Prontuário

**Marco:** M3  ·  **Integrantes:**
- Luccas Amaro de Castro Alencar (matrícula: 26249)
- Tulio Alves Torres (matrícula: 26831)
- Geliton Fernandes de Almeida Filho (matrícula: 26643)

---

## 📋 Artefatos Entregues neste PR

| Arquivo | Artefato (E1–E7) | Descrição |
|---------|------------------|-----------|
| `testes/ct-g03-08` a `ct-g03-16` | E6 | 9 casos de teste novos; cobrem RF-G03-01, 02, 03 a 06, RNF-G03-03 a 08 e o desvio sem viatura (ADR-G03-05) |
| `testes/ct-g03-01` a `ct-g03-07` | E6 | 7 casos de teste do M2 com resultado e evidências registrados |
| `diagramas/da-g03-03-desvio-telemedicina-sem-viatura` | E5 | Atividade do desvio sem viatura (FA-02 do UC-G03-01, ADR-G03-05), com fonte `.puml`, `.svg` e `.png` |
| `matriz-rastreabilidade.md` | E6 | 15 RF e 8 RNF rastreados até caso de teste; contratos, indicadores de G6, riscos e checklist |
| `prototipos/wf-g03-01` a `wf-g03-04` | E7 | 4 wireframes de baixa fidelidade, cada um com `.drawio`, `.svg` e `.png` |
| `README.md` | E7 | Relatório técnico: decisões, dificuldades, limitações e o que faria diferente |
| `defesa/` | M4 | Roteiro, apresentação, perguntas e respostas e checklist da banca |
| `casos-de-uso/uc-g03-02-registrar-ficha-pre-hospitalar.md` | E3 | UC-G03-02 renomeado para refletir o ato de registrar; referências e diagrama atualizados |

---

## 🎯 O que mudou no M3

**Testes executados como verificação sobre a modelagem.** O projeto entrega modelagem, não código. Cada
caso de teste foi confrontado com o diagrama de sequência, a máquina de estados, o dicionário, o
wireframe ou a matriz, e o resultado foi registrado no próprio CT com a lista de evidências. Onde o alvo
é numérico, o modelo prova o desenho e a medição fica declarada como alvo de implementação.

**Cobertura de rastreio completa.** Cada um dos 15 RF aponta para caso de uso, classe, sequência/estado,
ADR e caso de teste. Cada um dos 8 RNF tem métrica, onde aparece no modelo, forma de verificação e CT
associado. As lacunas de modelagem (transições de encerramento da ME-G03-01, artefatos do ADR-G03-05,
escopo do RNF-G03-05 e enum do C5) estão declaradas nas limitações, não omitidas.

**Wireframes ligados a requisitos.** WF-01 cobre a ficha em campo, WF-02 a conferência do C3, WF-03 a
recusa e WF-04 o bloqueio por inatividade. Os alvos de toque foram medidos (≥ 44 px) e o fluxo de sinais
vitais cabe em 8 toques.

**Lacunas de modelagem fechadas nesta revisão.** A ME-G03-01 passou a encerrar a ficha também a partir de
`ABERTO` e `AGUARDANDO_LEITO`, sempre com a guarda "nenhum registro `PENDENTE`". O desvio sem viatura
(ADR-G03-05) ganhou a atividade DA-G03-03, um ramo na DS-G03-01 e o CT-G03-16. O escopo do RNF-G03-05 foi
delimitado a teleorientações e documentos emitidos por telemedicina, e o enum do C5 ficou registrado como
ponto de alinhamento com G6, sem mudança unilateral.

**Nome do UC-G03-02.** O caso de uso passou a se chamar "Registrar Ficha Pré-Hospitalar". A mudança
alinha o nome ao ato modelado e elimina do repositório um termo que o validador do M3 trata como
marcador de texto não finalizado.

---

## 🔗 Rastreabilidade

- [x] Baseado em `docs/definicao-projeto.md`, `docs/contexto-do-sistema.md` e `docs/arquitetura-modular.md`
- [x] Consome contrato de outro grupo: C2 (G2); prioridade de G1; resposta de G4 ao C3; `registrarAssinatura` (G6)
- [x] Fornece contrato para outro grupo: C3 (G4), C4 (G5), C5 (G6)
- [x] Indicadores de G06 ligados aos RF-G03-01, RF-G03-09, RF-G03-11 e RF-G03-15

---

## ⚠️ Limitações e Itens em Aberto

- ADR-G03-01, ADR-G03-04 e ADR-G03-05 continuam propostos e dependem do aceite de G1, G2 e G6; cada um tem plano B.
- Q2 (origem do `eta_hospital`) e Q5 (evento da pré-admissão) permanecem abertas para decisão com o professor.
- Medições de desempenho (RNF-G03-01 e RNF-G03-06) e o teste de usabilidade com 3 pessoas (RNF-G03-04) são alvos de implementação.
- A revisão humana dos artigos citados da Res. CFM 2.314/2022 segue registrada como risco.

---

## 🤖 Uso de IA (obrigatório)

| Artefato | Ferramenta | O que o grupo revisou/validou |
|----------|------------|-------------------------------|
| Casos de teste do M3, matriz, wireframes e relatório técnico | Claude (Anthropic) | O grupo conferiu cada CT contra o diagrama ou o dicionário citado, validou os alvos de toque no wireframe e revisou a matriz linha a linha. |

---

## ✅ Checklist Obrigatório

- [x] Arquivos do grupo estão dentro de `grupos/grupo-03-telemedicina-prontuario/`
- [x] Nenhum arquivo modificado fora da pasta do grupo
- [x] `python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M3` passou localmente
- [x] Diagramas e wireframes têm fonte editável **e** exportação (`.png`/`.svg`)
- [x] Nomes de arquivo em kebab-case, sem acento e sem espaço
- [x] `matriz-rastreabilidade.md` atualizada com cobertura de rastreio completa RF/RNF → UC → CT (lacunas de modelagem declaradas)
- [x] README do grupo com estado da entrega e relatório técnico do M3
- [x] Commits no padrão `[G03] tipo: descrição`
- [x] Cada integrante tem commits no PR — Luccas `b4077f8`, Tulio `64b0e53`, Geliton `39b5ebf`, `036acfe` e `341e143`
