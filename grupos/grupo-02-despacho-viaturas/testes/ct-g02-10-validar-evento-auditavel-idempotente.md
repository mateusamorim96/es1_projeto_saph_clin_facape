# CT-G02-10 — Validar evento auditável e idempotente

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-10 |
| **Requisito rastreado** | RF-G02-08, RNF-G02-04 |
| **Caso de uso** | UC-G02-01, UC-G02-02 |
| **Tipo** | não funcional / conformidade |
| **Prioridade** | alta |

## Objetivo

Verificar conteúdo, imutabilidade, idempotência e prazo do evento de auditoria.

## Pré-condições

- É possível confirmar um despacho inicial e um despacho de apoio avançado.
- O consumidor C5 aceita o contrato `evento_sensivel`.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Operações | `VIATURA_DESPACHADA` e `SUPORTE_AVANCADO_ACIONADO` |
| Identificador | `evento_id` único por fato |
| Prazo | Até 2 segundos após a confirmação |

## Passos

1. Confirmar cada operação e capturar horário de confirmação e evento emitido.
2. Conferir os campos obrigatórios do C5 e o timestamp do fato.
3. Reenviar cada evento com o mesmo `evento_id`.
4. Tentar alterar o registro emitido.

## Resultado esperado

- Cada operação gera evento com `evento_id`, tipo, ator/papel, entidade/identificador, `ocorrido_em` e resultado.
- O evento é emitido em até 2 segundos, com timestamp do fato e justificativa quando aplicável.
- A repetição do mesmo `evento_id` não cria duplicata; o evento registrado não pode ser alterado.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

100% das operações testadas possuem um evento imutável e idempotente dentro do
limite definido.

## Observações

Base: RF-G02-08, RNF-G02-04, contrato C5 e ADR-G02-01.
