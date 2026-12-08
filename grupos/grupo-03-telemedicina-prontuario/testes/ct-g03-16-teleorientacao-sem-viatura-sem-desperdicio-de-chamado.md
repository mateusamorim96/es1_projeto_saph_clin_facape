# CT-G03-16 — Teleorientação sem viatura é registrada sem despacho e sem duplicar o chamado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-16 |
| **Requisito rastreado** | RF-G03-01, RF-G03-02 |
| **Caso de uso** | UC-G03-01, fluxo alternativo FA-02 |
| **Tipo** | funcional / fronteira (despacho opcional) |
| **Prioridade** | alta |

## Objetivo

Garante que o desvio por falta de viatura (ADR-G03-05) tem caminho modelado: a teleorientação é registrada
com `chamado_id` e sem `despacho_id`, marca `desvio_sem_viatura = verdadeiro` e não duplica a entidade
`Chamado`, que pertence ao G1.

## Pré-condições

- Chamado classificado `C1` no G1, sem despacho ativo.
- G2 sinaliza indisponibilidade de viatura pelo contrato proposto `sem_viatura_disponivel` (ou o regulador
  seleciona o chamado diretamente na fila de regulação, no plano B).
- Médico regulador autenticado, com nome e CRM no cadastro.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `chamado_id` | `C1` |
| `despacho_id` | ausente |
| `desvio_sem_viatura` | `verdadeiro` |
| `destinatario_tipo` | `SOLICITANTE` |
| `conteudo` | orientação de primeiros cuidados e acionamento de viatura |

## Passos

1. G2 detecta que não há viatura e envia `sem_viatura_disponivel(chamado_id, motivo)` (contrato proposto).
2. O G3 coloca o chamado na fila de regulação e o regulador o seleciona.
3. O regulador registra destinatário e conteúdo.
4. O sistema grava a `Teleorientacao` sem `despacho_id` e com `desvio_sem_viatura = verdadeiro`.
5. O sistema publica `TELEORIENTACAO_REGISTRADA`.
6. Um despacho ativo chega depois pelo C2; o sistema abre a ficha e exibe a orientação anterior do mesmo `chamado_id`.

## Resultado esperado

- Existe uma `Teleorientacao` com `chamado_id = C1`, `despacho_id` ausente e `desvio_sem_viatura = verdadeiro`.
- Nenhuma entidade `Chamado` é criada pelo G3; o registro apenas referencia o `chamado_id` de G1.
- Exatamente um evento `TELEORIENTACAO_REGISTRADA` é publicado por orientação.
- Quando o despacho chega depois, a ficha é aberta uma única vez e referencia a orientação anterior.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-08. Evidências: ADR-G03-05 (decisão e consequências);
UC-G03-01, FA-02; DA-G03-03 (atividade do desvio sem viatura); DS-G03-01, ramo `sem viatura (FA-02)`;
dicionário de dados, seção 2.6 (`despacho_id [0..1]` e `desvio_sem_viatura`); diagrama de classes,
multiplicidade `Prontuario 0..1 — 0..* Teleorientacao`.

## Critério de aceite

Passa se a orientação sem despacho é gravada e publicada sem criar `Chamado` nem duplicar a ficha. Falha se
o G3 exigir `despacho_id`, criar um chamado próprio ou perder a orientação quando o despacho chega depois.

## Observações

O contrato `sem_viatura_disponivel` é **proposto** ao G2; sem aceite, vale o plano B descrito no ADR-G03-05:
o chamado entra na fila de regulação por decisão do regulador. A verificação é de modelagem, não de código.
