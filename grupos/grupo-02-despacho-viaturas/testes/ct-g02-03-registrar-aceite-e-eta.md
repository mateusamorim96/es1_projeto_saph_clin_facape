# CT-G02-03 — Registrar aceite da equipe e ETA

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-03 |
| **Requisito rastreado** | RF-G02-04 |
| **Caso de uso** | UC-G02-01 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Verificar que o aceite da equipe registra e publica o ETA e o início do deslocamento.

## Pré-condições

- Existe despacho confirmado e a equipe de intervenção recebeu a notificação.
- O deslocamento está sendo iniciado pela equipe.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Despacho | `DSP-101` |
| Aceite | confirmado por `EQ-01` |
| ETA | duração estimada recebida no aceite |

## Passos

1. A equipe confirma o recebimento do chamado no terminal móvel.
2. Registra o ETA estimado.
3. Consultar o despacho e a atualização publicada em C2.

## Resultado esperado

O despacho guarda o ETA atual e o timestamp exato do início do deslocamento; a
atualização de `despacho_ativo` para G3 contém o ETA.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

Após o aceite, `eta_local` está preenchido no despacho e na atualização C2, com
registro do início do deslocamento.

## Observações

Base: RF-G02-04, contrato C2 e UC-G02-01. O terminal de campo está representado
em `prototipos/prototipo-terminal-equipe.svg`.
