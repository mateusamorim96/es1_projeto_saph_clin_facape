# CT-G05-05 — Travar item exige motivo obrigatório

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-05 |
| **Requisito rastreado** | RF-G05-06, RF-G05-08 (também RF-G05-03) |
| **Caso de uso** | UC-G05-04, UC-G05-01, UC-G05-06 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Verificar que o travamento manual exige motivo, que suspeita sanitária conhecida impede uso imediatamente e que a ação é rastreável sem reduzir a quantidade física registrada.

## Pré-condições

- `MAL-01` contém `MORFINA-10MG`, lote `L-SUSP` inicialmente `Disponivel`, validade futura, saldo 3; lote `L-OK` disponível do mesmo item, saldo 3.
- `FARM-01` autenticado como `FarmaceuticoHospitalar` e `PROF-01` como `EquipeIntervencao`, com permissão para as respectivas ações.
- Para tentativa de consumo, existe C4 completo e autorização válida anterior ao consumo, de modo que a restrição sanitária seja a causa da recusa.
- G06 disponível no cenário principal; cada cenário utiliza estado inicial independente, salvo quando indicado.

## Dados de entrada

| Caso | Lote | Ator | Motivo / condição |
| --- | --- | --- | --- |
| A | L-SUSP | FARM-01 | vazio, sem suspeita conhecida |
| B | L-SUSP | FARM-01 | suspeita sanitária: embalagem violada |
| C | L-INEXISTENTE | FARM-01 | suspeita sanitária |
| D | L-SUSP | PROF-01 | suspeita sinalizada em campo, ainda sem detalhamento |
| E | L-SUSP | FARM-01 | motivo válido, G06 indisponível |

## Passos

1. No caso A, tentar travamento manual sem motivo; consultar resposta, estado, saldo e informação de negativa.
2. No caso B, registrar o motivo e concluir o travamento; conferir autoria, horário, estado, saldo e informação do evento.
3. Ainda em B, tentar consumir uma unidade de L-SUSP com autorização válida; consultar saldo e resposta. Confirmar que L-OK permanece apto.
4. No caso C, tentar travar lote inexistente; consultar resposta e confirmar que nenhum lote existente foi alterado.
5. No caso D, sinalizar suspeita em campo sem detalhamento (UC-G05-04, FE-03); antes de qualquer análise farmacêutica, tentar consumir o lote.
6. No caso E, simular falha de entrega ao G06 após o travamento; consultar estado local e reentregar o mesmo evento quando G06 voltar, conforme FE-04.

## Resultado esperado

- A: operação manual negada, sistema exige motivo, estado `Disponivel` e saldo 3 preservados; negativa sensível com `resultado=NEGADO` e justificativa.
- B: lote `Travado` com motivo, autor FARM-01 e horário do fato; saldo físico registrado continua 3; evento `ITEM_TRAVADO` vinculado à ação. Consumo é negado com `LOTE_TRAVADO`; L-OK permanece disponível e sem alteração de saldo.
- C: lote não localizado, falha registrada quando identificável, sem modificar outros lotes.
- D: lote imediatamente `Travado`, com motivo inicial de suspeita sinalizada, autoria PROF-01 e horário; farmacêutico é informado para análise/complementação. Consumo negado mesmo antes da avaliação; saldo físico registrado permanece 3.
- E: o lote continua `Travado` e indisponível apesar da falha de comunicação. Reentrega mantém `evento_id` e `ocorrido_em`, sem repetir a alteração de estado.
- Para as ações sensíveis, os campos C5 obrigatórios e a justificativa em exceções são preservados; o mapeamento de `ITEM_TRAVADO` ao enum de `tipo` depende do acordo previsto no ADR-G05-04.

## Resultado obtido

não executado

## Critério de aceite

Passa na verificação de domínio se A for negado sem travar lote sem condição conhecida, B e D impedirem consumo imediatamente com motivo, autoria e horário, C não afetar lotes existentes e E preservar o bloqueio durante a indisponibilidade. Em B, D e E, o saldo físico registrado deve permanecer 3. Falha se qualquer condição esperada não ocorrer.

A verificação de integração passa somente se as ações sensíveis forem representadas conforme C5 acordado, com negativa justificada e reentrega sem duplicidade; falha se o contrato acordado for violado. Sem mapeamento confirmado, a integração permanece não executada.

## Observações

Referências: UC-G05-04 (FA-01, FE-01 a FE-04), UC-G05-06, ADR-G05-01, ADR-G05-03 e ADR-G05-04; DS-G05-02 e máquina de estados do lote. A distinção entre tentativa manual sem motivo e suspeita já conhecida preserva RN-08 e impede que falta de detalhamento permita consumo. O mapeamento de ITEM_TRAVADO e negativas com G06 ainda deve ser confirmado.
