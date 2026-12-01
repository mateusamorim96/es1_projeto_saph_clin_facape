# UC-G06-08 — Emitir Alerta de Compliance

> Caso de uso de **extensão** de UC-G06-01, UC-G06-04 e UC-G06-05.

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-08 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | — (disparado por extensão) |
| **Atores secundários** | Auditor (notificado) |
| **Objetivo** | Transformar uma violação ou desvio detectado em um alerta rastreável com evidência |
| **Requisitos rastreados** | RF-G06-15, RF-G06-17, RF-G06-18 |
| **Prioridade** | essencial |

## Pontos de extensão

| Caso de uso base | Condição de extensão | Tipo de alerta |
| --- | --- | --- |
| UC-G06-01 | conflito de idempotência ou tentativa de alteração | `CONFLITO_DE_IDEMPOTENCIA`, `TENTATIVA_ALTERACAO_EVENTO` |
| UC-G06-02 | quebra de encadeamento | `QUEBRA_DE_ENCADEAMENTO` |
| UC-G06-04 | medição cruza o limiar, ou classificação acima de 4 min | `RESERVA_NEGADA_ACIMA_LIMIAR`, `DIVERGENCIA_ESTOQUE`, `CLASSIFICACAO_FORA_DO_PRAZO` |
| UC-G06-05 | acesso sem vínculo | `ACESSO_SEM_VINCULO` |

## Pré-condições

- Condição de extensão satisfeita no caso de uso base.

## Pós-condições

- **Sucesso:** `AlertaCompliance` em estado `Aberto`, com evidências
  (eventos e, se houver, medição); evento `ALERTA_COMPLIANCE` na trilha;
  auditores de plantão notificados.
- **Falha:** não se aplica; se a notificação falhar, o alerta continua `Aberto`
  no painel.

## Fluxo principal

1. O caso de uso base informa o tipo, a severidade e as evidências.
2. O sistema procura um alerta `Aberto` ou `EmAnalise` do mesmo tipo sobre a
   mesma entidade.
3. Não existindo, o sistema cria o `AlertaCompliance` em estado `Aberto`.
4. O sistema anexa o evento `ALERTA_COMPLIANCE` à trilha.
5. O sistema notifica os auditores de plantão.

## Fluxos alternativos

### FA-01 — Alerta já aberto para o mesmo fato

- **Condição:** no passo 2, existe alerta aberto para o mesmo tipo e entidade.
- **Passos:** 1. O sistema agrega a nova evidência ao alerta existente.
- **Reconvergência:** encerra sem criar alerta novo.

## Fluxos de exceção

### FE-01 — Alerta crítico sem análise

- **Condição:** alerta de severidade CRITICA permanece `Aberto` por 60 min.
- **Passos:** 1. O sistema muda o estado para `Escalado` e notifica o
  Administrador (máquina de estados `me-g06-01`).
- **Estado final:** alerta `Escalado`.

## Regras de negócio aplicadas

| Regra | Aplicação |
| --- | --- |
| RN-01, RN-07, RN-11, RN-09 | origem das condições de extensão |

## Relacionamentos

- `<<extend>>` de UC-G06-01, UC-G06-04 e UC-G06-05 (e, por FE-02, de UC-G06-02).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| AlertaCompliance | tipo, severidade, estado, evidências | este módulo |

## Critérios de aceite

- [ ] Cada alerta referencia pelo menos um evento da trilha.
- [ ] O mesmo fato não gera dois alertas abertos.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-15 | `AlertaCompliance`, `MedicaoIndicador` | DS-G06-06 | CT-G06-12, CT-G06-13 |
| RF-G06-17 | `AlertaCompliance` | DS-G06-05 | CT-G06-14 |
| RF-G06-18 | `AlertaCompliance` | DS-G06-06 | CT-G06-15 |
