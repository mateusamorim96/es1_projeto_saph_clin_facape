# ADR-G05-04 — Integração por C4 e eventos sensíveis C5 com reentrega

## Status

`proposto`

Data: 2026-12-08 (revisão documental)

Decisores: Lucas Almeida Costa, Luiz Gustavo Carvalho Sena de Miranda e Ariel Jéfte Da Silva Almeida

## Contexto

O G05 recebe consumo de campo por C4 e comunica ações sensíveis ao G06 por C5. A arquitetura modular, seções 3, 4 e 6, exige contrato versionado, `evento_id` imutável, horário do fato, idempotência e reentrega sem bloquear atendimento. RN-09 exige autoria e RN-11 restringe dados clínicos por necessidade de acesso. O README original lista `CONTROLADO_DISPENSADO`, `ITEM_TRAVADO` e `ESTOQUE_CONCILIADO`.

## Decisão

O G05 integra-se por meio dos contratos oficiais C4 e C5, sem assumir responsabilidades clínicas ou de auditoria de outros módulos. C4 contém `item_id`, `lote`, `quantidade`, `via`, `horario`, `responsavel_id` e `prontuario_id`; o G05 valida esses campos e resolve a maleta pelo vínculo já existente. Para C5, registra `evento_id`, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado` (`SUCESSO`, `NEGADO`, `ERRO`) e `justificativa` nas exceções. A entrega utiliza o mesmo identificador e o horário original em cada tentativa, sem repetir a ação de estoque. Se G06 estiver indisponível, o evento fica a entregar e a operação local conserva seu resultado. O G06 é o dono da trilha de auditoria; o G05 mantém apenas a informação necessária ao envio e ao vínculo com sua operação.

A designação do catálogo não deve ser confundida com `resultado` nem automaticamente convertida em novo campo. O C5 oficial enumera `REGULACAO`, `DESPACHO`, `DISPENSACAO`, `RESERVA`, `ACESSO` em `tipo`, mas o catálogo mínimo contém `CONTROLADO_DISPENSADO` e `ITEM_TRAVADO`. A correspondência de `CONTROLADO_DISPENSADO` com a categoria `DISPENSACAO` é proposta; a representação inequívoca de `ITEM_TRAVADO`, de tentativas negadas/erros e da origem automatizada do vencimento precisa ser confirmada com G06. `ESTOQUE_CONCILIADO` é mantido como designação proposta no RF-G05-08, não como extensão já aprovada do contrato. Nenhum campo novo, enum novo ou payload adicional é considerado acordado nesta revisão. O resultado da conciliação fica registrado localmente até ser possível enviá-lo com a representação aprovada.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Comunicação síncrona obrigatória com G06 | Confirmação imediata do recebimento | Falha externa bloqueia atendimento | Contradiz regras de integração |
| B. Auditoria isolada dentro do G05 | Autonomia de registro | Duplica responsabilidade do G06 e fragmenta indicadores | Contradiz fronteiras modulares |
| C. Contratos oficiais e evento reentregável (escolhida) | Integração desacoplada e rastreável | Exige controle do estado da entrega e alinhamento de catálogo | — |

## Consequências

**Positivas**

- Mantém as fronteiras G03, G05 e G06.
- Preserva autoria e resultado de operações sensíveis.
- Falha de entrega não provoca nova baixa nem impede operação local.

**Negativas / custos**

- G05 precisa manter o vínculo entre operação, evento e situação de entrega.
- G06 deve deduplicar por `evento_id`.
- A representação contratual de eventos de bloqueio e conciliação e de atores automatizados exige alinhamento explícito; sem acordo, a interoperabilidade desses casos não está demonstrada.
- Referências clínicas e conteúdo de justificativa devem respeitar RN-11; não enviar prontuário completo.

**Impactos em outros grupos**

- G03: confirmar resolução da maleta e identificação inequívoca de consumo; alteração de C4 somente com ADR e aviso no PR.
- G06: validar mapeamento do catálogo e enum de C5, referências de entidade, origem de ação automática e `ESTOQUE_CONCILIADO`. Mudança no contrato deve ser versionada e comunicada no PR.
- G06 permanece responsável pelos indicadores consumo por 1.000 atendimentos e divergência de estoque.

## Como verificar

Revisar UC-G05-01/02/04/05, DS-G05-01/02/03/05 e CT-G05-01, CT-G05-04 e CT-G05-05. Modelar e testar uma indisponibilidade do G06 e duas entregas do mesmo evento, verificando preservação do resultado local e ausência de duplicação. Conferir campos do C4/C5 com `docs/arquitetura-modular.md`; documentar acordo de integração antes de afirmar conformidade completa.
