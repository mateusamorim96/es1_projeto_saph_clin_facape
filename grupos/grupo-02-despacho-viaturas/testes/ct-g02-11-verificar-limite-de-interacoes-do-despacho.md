# CT-G02-11 — Verificar limite de interações do despacho

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-11 |
| **Requisito rastreado** | RNF-G02-05 |
| **Caso de uso** | UC-G02-01 |
| **Tipo** | não funcional / usabilidade |
| **Prioridade** | média |

## Objetivo

Verificar se o protótipo permite selecionar e confirmar a viatura recomendada em até três interações.

## Pré-condições

- Chamado triado já está selecionado na tela da Central de Regulação.
- Há uma viatura recomendada disponível.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Estado inicial | Chamado selecionado, lista de recomendações visível |
| Ações contadas | Interações necessárias para escolher a viatura e confirmar o despacho |

## Passos

1. Percorrer o fluxo no protótipo sem executar integrações.
2. Contar as interações após a seleção do chamado.
3. Conferir se a confirmação apresenta recurso recomendado e ETA.

## Resultado esperado

O Médico Regulador seleciona a viatura recomendada e confirma o despacho em no
máximo três interações após selecionar o chamado triado.

## Resultado obtido

Não executado com usuários: avaliação prevista por inspeção do wireframe; não há
interface implementada.

## Critério de aceite

O fluxo visível no protótipo respeita o limite de três interações e não exige
navegação para outra tela para confirmar uma recomendação normal.

## Observações

Base: RNF-G02-05, protótipo `prototipos/prototipo-central-regulacao.svg` e
ADR-G02-03.
