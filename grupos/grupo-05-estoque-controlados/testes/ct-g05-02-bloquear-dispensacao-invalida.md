# CT-G05-02 — Bloquear dispensação de lote vencido, travado ou sem autorização

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-02 |
| **Requisito rastreado** | RF-G05-03, RF-G05-04, RF-G05-08; RNF-G05-03 |
| **Caso de uso** | UC-G05-01, UC-G05-02, UC-G05-06 |
| **Tipo** | exceção |
| **Prioridade** | alta |

## Objetivo

Verificar que lotes inválidos ou autorizações ausentes, rejeitadas, revogadas ou incompatíveis impedem a baixa de controlados, sem comprometer outros lotes aptos.

## Pré-condições

- `MAL-01` contém `MORFINA-10MG`, com lotes `L-VENC` (validade passada), `L-TRAV` (Travado por suspeita sanitária) e `L-OK` (Disponivel, validade futura), saldo 3 em cada lote.
- Atendimento ativo `PR-01`, equipe `PROF-01`, farmacêutico `FARM-01` e G06 disponível.
- C4 completo e válido, exceto a condição testada. A autorização, quando válida, está registrada antes do consumo e corresponde a item, lote, maleta e prontuário.
- Cada cenário parte de uma cópia independente do estado inicial.

## Dados de entrada

| Caso | Lote | Autorização / quantidade | Resultado esperado |
| --- | --- | --- | --- |
| A | L-VENC | registrada; 1 | Negada: `LOTE_VENCIDO` |
| B | L-TRAV | registrada; 1 | Negada: `LOTE_TRAVADO` |
| C | L-OK | ausente; 1 | Negada: sem autorização |
| D | L-OK | rejeitada; 1 | Negada: autorização rejeitada |
| E | L-OK | revogada; 1 | Negada: autorização revogada |
| F | L-OK | autorização de outro lote; 1 | Negada: autorização incompatível |
| G | L-OK | autorizada para 1; consumo 2 | Negada: limite autorizado excedido |
| H | L-OK | autorização válida para 4; consumo 4 | Negada: saldo insuficiente |
| I | L-OK | autorização válida para 1; consumo 1 | Aceita (controle positivo) |
| J | L-OK | solicitação 4, aprovação parcial 2, consumo 2 | Aceita apenas após registro da aprovação parcial |

## Passos

1. Para A a H, informar C4 pelo UC-G05-01 e percorrer as validações do UC-G05-06 e UC-G05-02.
2. Consultar a resposta, saldo, movimentações e limite de autorização quando existente; verificar o registro sensível da negativa e o motivo.
3. No cenário B, consultar o motivo sanitário do lote travado e o estado de outro lote.
4. Executar I com autorização válida para comprovar que o bloqueio não afeta indevidamente lotes aptos.
5. Executar J pelo UC-G05-02 (FA-02): registrar aprovação parcial antes da saída; conferir saldo antes da confirmação e após o C4 correspondente.

## Resultado esperado

- A a H: baixa negada, saldo 3 preservado no lote testado, nenhuma nova saída e nenhum consumo do limite da autorização. O motivo da recusa corresponde à condição testada.
- As tentativas sensíveis negadas preservam autoria, entidade, horário e justificativa, com `resultado=NEGADO`, para envio pelo C5 segundo ADR-G05-04. Não são eventos de dispensação bem-sucedida.
- O motivo de travamento de L-TRAV permanece consultável; os demais lotes mantêm seus próprios estados e saldos.
- I: uma saída autorizada reduz o saldo de L-OK de 3 para 2.
- J: a aprovação parcial de 2 não reduz saldo por si só; somente a saída confirmada de 2 reduz saldo de 3 para 1, vinculada à autorização parcial registrada.

## Resultado obtido

não executado

## Critério de aceite

Passa se A a H forem negados com saldo e limite autorizado preservados e sem saída indevida, com negativa sensível justificada; I produzir uma única baixa de 1 e J uma única baixa de 2 precedida por autorização parcial. Falha se qualquer cenário contrariar seu resultado esperado ou se outro lote sofrer alteração indevida.

## Observações

Referências: ADR-G05-01, ADR-G05-02, ADR-G05-03 e ADR-G05-04; DS-G05-01 e DS-G05-03. Cenários adicionais decorrem das exceções FE-01 a FE-03 e da dispensação parcial FA-02 do UC-G05-02. O contrato não fixa códigos de erro para todas as negativas; verifica-se o significado da resposta, sem inventar enum contratual. O mapeamento de eventos de negativa precisa de alinhamento com G06.
