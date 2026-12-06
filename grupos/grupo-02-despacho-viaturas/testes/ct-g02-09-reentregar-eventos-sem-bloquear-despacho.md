# CT-G02-09 — Reentregar eventos sem bloquear despacho

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G02-09 |
| **Requisito rastreado** | RNF-G02-03 |
| **Caso de uso** | UC-G02-01, UC-G02-02 |
| **Tipo** | não funcional / disponibilidade |
| **Prioridade** | alta |

## Objetivo

Verificar que a indisponibilidade de G3 ou G6 não bloqueia a confirmação local e
que as publicações pendentes são tentadas novamente.

## Pré-condições

- Existe chamado válido e viatura compatível disponível.
- G3 ou G6 está indisponível durante a publicação.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Destinatário indisponível | Testar G3 e G6 separadamente |
| Despacho local | Confirmação válida com viatura e equipe |
| Limite de retentativa | 5 segundos |

## Passos

1. Interromper a comunicação com o destinatário de teste.
2. Confirmar o despacho local.
3. Restaurar o destinatário e observar a retentativa e a entrega.

## Resultado esperado

O despacho local é confirmado sem bloqueio síncrono em ambos os cenários; a
publicação pendente é retentada e entregue em até 5 segundos após a falha elegível.

## Resultado obtido

Não executado em runtime: o escopo do projeto é modelagem, especificação e protótipo.

## Critério de aceite

100% das confirmações locais prosseguem durante a falha de G3/G6 e as retentativas
respeitam o limite de 5 segundos.

## Observações

Base: RNF-G02-03, C2/C5 e ADR-G02-01. A semântica exata de retentativa deve ser
medida na implementação.
