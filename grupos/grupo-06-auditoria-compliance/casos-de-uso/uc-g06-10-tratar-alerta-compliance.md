# UC-G06-10 — Tratar Alerta de Compliance

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-10 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Auditor |
| **Atores secundários** | Administrador (em alertas escalados) |
| **Objetivo** | Analisar um alerta, registrar parecer e encerrá-lo com autoria |
| **Requisitos rastreados** | RF-G06-19 |
| **Prioridade** | importante |

## Pré-condições

- Alerta em estado `Aberto` ou `Escalado`.

## Pós-condições

- **Sucesso:** alerta `Encerrado` com parecer `Procedente` ou `Improcedente`,
  responsável e data; evento `ALERTA_ENCERRADO` na trilha.
- **Falha:** alerta permanece no estado anterior.

## Fluxo principal

1. O auditor seleciona um alerta aberto no painel (WF-G06-02).
2. O sistema atribui o auditor como responsável e muda o estado para `EmAnalise`.
3. O auditor consulta as evidências (UC-G06-02 com finalidade
   `APURACAO_DE_ALERTA`).
4. O auditor registra o parecer e escolhe `Procedente` ou `Improcedente`.
5. O sistema exige parecer não vazio e muda o estado conforme a escolha.
6. O sistema encerra o alerta, anexa `ALERTA_ENCERRADO` e remove o alerta da
   fila de abertos.

## Fluxos alternativos

### FA-01 — Devolver à fila

- **Condição:** o auditor não pode concluir a análise.
- **Passos:** 1. O sistema volta o alerta para `Aberto` e limpa o responsável.
- **Reconvergência:** encerra.

### FA-02 — Alerta escalado

- **Condição:** alerta `Escalado` (crítico sem análise em 60 min).
- **Passos:** 1. O Administrador designa um auditor. 2. O alerta vai para
  `EmAnalise`.
- **Reconvergência:** passo 3.

## Fluxos de exceção

### FE-01 — Encerramento sem parecer

- **Condição:** no passo 5, o parecer está vazio.
- **Passos:** 1. O sistema bloqueia o encerramento e informa o campo obrigatório.
- **Estado final:** alerta em `EmAnalise`.

### FE-02 — Auditor envolvido no fato

- **Condição:** o auditor é o próprio `ator_id` de um evento de evidência.
- **Passos:** 1. O sistema impede que ele assuma o alerta (conflito de interesse).
- **Estado final:** alerta permanece `Aberto`.

## Regras de negócio aplicadas

| Regra | Aplicação |
| --- | --- |
| RN-09 | passo 6 |
| Segregação de funções (ADR-G06-06) | FE-02 |

## Relacionamentos

- Usa UC-G06-02 para consultar evidências (sem `<<include>>`: a consulta é
  opcional quando a evidência já é suficiente no próprio alerta).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| AlertaCompliance | estado, responsável, parecer, encerrado_em | este módulo |

## Critérios de aceite

- [ ] Nenhum alerta chega a `Encerrado` sem parecer.
- [ ] Alerta encerrado não volta a nenhum outro estado.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-19 | `AlertaCompliance` | DS-G06-07 | CT-G06-16 |
