# CT-G01-04 — Detecção de Duplicidade

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G01-04 |
| **Requisito rastreado** | RF-G01-04 (Detecção de Duplicidade) |
| **Caso de uso** | UC-G01-01 (Registrar Chamado),  |
| **Tipo** | Fronteira/Concorrência |
| **Prioridade** | alta |

## Objetivo

Evitar o registro duplicado de chamados que relatam a mesma ocorrência.

## Pré-condições

- Dados da ocorrência coletados pelo Acolhimento (para os chamados A e B).
- Nenhum chamado com status "Aberto" na localização `L-01`.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `localizacao` (chamados A e B) | L-01 |
| `queixaPrincipalA.descricao` (A) | engavetamento na avenida |
| `queixaPrincipalB.descricao` (B) | acidente de trânsito na avenida |
| `solicitante` (A) | Solicitante 1 |
| `solicitante` (B) | Solicitante 2 (pessoa diferente) |

## Passos

1. *O Acolhimento envia o chamado A para o TASI.*
2. *O Acolhimento envia o chamado B para o TASI, antes de A ser aberto.*
3. *O TASI recebe `localizacao`,`queixaPrincipal.descricaoA` e `solicitanteA` do chamado A.*
4. *O TASI executa `verificarDuplicidade(L-01)` para A.*
5. *Verifica a lista de chamados similares exibida ao TASI.*
6. *O TASI abre o chamado A (`abrir`), que passa a "Aberto".*
7. *O TASI recebe  `localizacao`,`queixaPrincipal.descricaoB` e `solicitanteB` do chamado B*
8. *O TASI executa `verificarDuplicidade(L-01)` para B.*
9. *Verificar a lista de chamados similares exibida ao TASI.*
10. *O TASI vincula B ao principal A (`vincularDuplicado(A)`).*
11. *O sistema encerra B (`encerrarPorDuplicidade`).*

## Resultado esperado

A é aceito (`Aberto`); B é encerrado por duplicidade com motivo `CHAMADO_DUPLICADO` e vinculado a A como principal; evento `CHAMADO_DUPLICADO`; os dados de B (`Solicitante` e `QueixaPrincipal`) permanecem associados a A.

## Resultado obtido

Idem resultado esperado

## Critério de aceite

*Existe exatamente um chamado ativo por localização*

## Observações
---
