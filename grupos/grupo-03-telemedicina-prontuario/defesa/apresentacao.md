---
marp: true
theme: default
paginate: true
header: "G03 · Telemedicina e Prontuário Pré-Hospitalar"
footer: "SAPH-Clin · AV2 · M4"
---

# G03 — Telemedicina e Prontuário Pré-Hospitalar

**Módulo M2 · SAPH-Clin**

Luccas Amaro de Castro Alencar · 26249
Tulio Alves Torres · 26831
Geliton Fernandes de Almeida Filho · 26643

---

## O problema

- A informação clínica produzida na rua chega desorganizada ao hospital.
- A recepção redigita o que a equipe já registrou.
- A reserva do leito crítico depende de dados que ainda não chegaram.

**O que o M2 faz:** registra a orientação do regulador, a ficha de campo e o pedido de pré-admissão **antes** de a ambulância chegar.

---

## Onde o módulo começa e termina

**Começa:** chamado classificado com despacho ativo — contrato **C2** `despacho_ativo` (G2).

**Termina:**
- **C3** `pedido_pre_admissao` para G4 (reservado ou negado)
- **C4** `consumo_farmaco` para G5
- **C5** eventos para G6: `TELEORIENTACAO_REGISTRADA`, `RECUSA_ASSINADA`, `PRONTUARIO_ACESSADO`
- ficha consolidada para a `EquipeReceptora`

---

## Fora do escopo (e por quê)

| Atividade | Dono |
| --- | --- |
| Prioridade clínica | G1 — o G3 herda e não recalcula |
| Despacho da viatura | G2 |
| Reserva e liberação de leito | G4 |
| Baixa de estoque por lote | G5 |
| Trilha de auditoria e assinatura digital | G6 |

O G3 **herda, publica e referencia**. Não redefine entidade de outro módulo.

---

## Requisitos

- **15 requisitos funcionais** (RF-G03-01 a 15)
- **8 requisitos não funcionais** (RNF-G03-01 a 08), cada um com métrica e alvo

Exemplos de alvo:
- sincronização da ficha em **≤ 5 s (p95)**
- C3 publicado em **≤ 3 s (p95)** a 20 pedidos/min
- alvo de toque **≥ 44 × 44 px**
- bloqueio por inatividade em **≤ 2 min**
- **0** registros perdidos em queda de conexão

---

## Premissas e questões abertas

**Premissas:** prioridade herdada pelo C2 (P1), `eta_hospital` informado pela equipe (P2), recusa com três evidências (P3), resposta de G4 como reservado/negado (P4), dispensa de consentimento em emergência (P5).

**Questões abertas:**
- **Q2** — quem fornece o `eta_hospital`?
- **Q5** — criar o evento `PRE_ADMISSAO_SOLICITADA` no catálogo de G6?

---

## Casos de uso (8)

- UC-G03-01 Registrar teleorientação
- UC-G03-02 Registrar ficha pré-hospitalar
- UC-G03-03 Solicitar pré-admissão
- UC-G03-04 Registrar recusa de atendimento
- UC-G03-05 Validar prioridade (`<<include>>` de 03)
- UC-G03-06 Registrar consumo de fármaco
- UC-G03-07 Consultar ficha pré-hospitalar
- UC-G03-08 Sincronizar ficha após reconexão

Três `<<extend>>` a partir de UC-G03-02: recusa, fármaco e sincronização.

---

## Classes de domínio (9)

`Teleorientacao` · `Prontuario` · `RegistroClinico` (abstrata) · `RegistroSinaisVitais` · `Procedimento` · `ConsumoFarmaco` · `PreAdmissao` · `RecusaAtendimento` · `PublicacaoEvento`

- `RegistroClinico` concentra autoria, horário do fato, versão e estado de sincronização.
- Referências a outros módulos são **identificadores**, não classes.

---

## Comportamento

**6 sequências** — 4 tratam exceção ou indisponibilidade.
**3 máquinas de estado** — ficha, pré-admissão, recusa.
**3 atividades** — decisões da pré-admissão, da recusa e do desvio sem viatura.

Guardas que importam:
- encerrar a ficha **só sem registro pendente**
- `ASSINADA` **só com as três evidências**
- C3 **publicado uma vez**, com prioridade somente leitura

---

## Decisões registradas (5 ADRs)

| ADR | Decisão | Status |
| --- | --- | --- |
| 01 | Prioridade chega no C2 e é somente leitura | proposto |
| 02 | Registros clínicos imutáveis e versionados | aceito |
| 03 | Ficha offline-first com sincronização idempotente | aceito |
| 04 | Recusa como entidade com três evidências | proposto |
| 05 | Teleorientação vinculada ao chamado, despacho opcional | proposto |

Cada ADR proposto tem **plano B** e depende do aceite do grupo dono.

---

## Rastreabilidade

Cada RF percorre:

**RF → UC → classe → sequência/estado → ADR → caso de teste**

Exemplo — RF-G03-10:
`UC-G03-05` → `PreAdmissao`/`Prontuario` → `DS-G03-02`/`DA-G03-01` → `ADR-G03-01` → `CT-G03-01`, `CT-G03-02`

A matriz cobre **15 RF** e **8 RNF** com rastreio completo até casos de teste; as lacunas de modelagem estão declaradas.

---

## Testes (16)

Execução = **verificação sobre a modelagem**, com evidência registrada em cada CT.

Testes de fronteira em destaque:
- **CT-G03-09** — C2 duplicado não abre outra ficha
- **CT-G03-07** — ficha no tamanho máximo
- **CT-G03-02** — pré-admissão bloqueada por dado faltante
- **CT-G03-13** — bloqueio por inatividade sem expor dado
- **CT-G03-16** — teleorientação sem viatura sem criar chamado

Onde o alvo é numérico, a medição é **alvo de implementação**.

---

## Protótipos (4 wireframes)

**WF-01** — ficha em campo, offline, fila local visível
**WF-02** — conferência do C3, prioridade somente leitura
**WF-03** — recusa com três evidências e estados
**WF-04** — bloqueio por inatividade, sem dado de paciente

Cada tela: fonte `.drawio` + `.svg` + `.png`.
Verificado: alvo de toque **≥ 44 px** e fluxo de sinais vitais em **≤ 8 toques**.

---

## Limitações declaradas

- Sem implementação: desempenho e teste com 3 pessoas são **alvos de implementação**.
- ADR-01, ADR-04 e ADR-05 **propostos**; dependem de G1, G2 e G6.
- Q2 e Q5 seguem abertas para decisão com o professor.
- Alvos marcados como premissa do grupo precisam de validação com dados reais.
- Revisão humana dos artigos da Res. CFM 2.314/2022 está registrada como risco.

---

## Bônus: indicadores de G6

| RF | Indicador |
| --- | --- |
| RF-G03-01 | Tempo de resposta |
| RF-G03-09 | Tempo porta-leito |
| RF-G03-11 | Taxa de reserva negada |
| RF-G03-15 | Auditoria de acesso a prontuário |

---

# Obrigado

**Perguntas?**

Evidências em `grupos/grupo-03-telemedicina-prontuario/`:
`matriz-rastreabilidade.md` · `testes/` · `prototipos/` · `adr/`
