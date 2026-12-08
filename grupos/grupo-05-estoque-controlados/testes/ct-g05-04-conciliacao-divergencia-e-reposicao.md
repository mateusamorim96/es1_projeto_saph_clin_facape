# CT-G05-04 — Conciliação aponta divergência e consumo gera reposição

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-04 |
| **Requisito rastreado** | RF-G05-05, RF-G05-07, RF-G05-08 |
| **Caso de uso** | UC-G05-03, UC-G05-05 (consumo de referência: UC-G05-01 e UC-G05-02) |
| **Tipo** | funcional |
| **Prioridade** | média |

## Objetivo

Verificar que a redução do saldo abaixo do mínimo gera reposição e que a conciliação registra falta ou sobra por lote, sem ajuste automático.

## Pré-condições

- `MAL-01` contém `MORFINA-10MG`, lote `L-OK` disponível, saldo inicial 5 e estoque mínimo 5 unidades. Não há solicitação aberta nem consumos já descontados neste cenário.
- Os consumos são informados por C4 completo e possuem autorização farmacêutica anterior e compatível, conforme UC-G05-01 e UC-G05-02.
- `FARM-01` está identificado como `FarmaceuticoHospitalar`; G06 disponível para o teste contratual quando o mapeamento do evento estiver acordado.
- Contagem física ocorre após a baixa e antes de efetivar qualquer reposição, sem movimentações concorrentes durante a conferência.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| Saldo inicial | 5 |
| Estoque mínimo | 5 |
| Consumo registrado | 2 unidades no total |
| Saldo esperado após consumo | 3 |
| Quantidade de reposição necessária | 2 |
| Contagem física A | 2 (falta) |
| Contagem física B | 3 (sem divergência) |
| Contagem física C | 4 (sobra) |

## Passos

1. Registrar o consumo total de 2 unidades pelo fluxo autorizado; consultar saldo e solicitação gerada pelo UC-G05-03.
2. Consultar novamente a necessidade da mesma reposição enquanto a solicitação está aberta; confirmar que a demanda não é duplicada nem altera saldo.
3. Iniciar o UC-G05-05, fixar saldo de referência 3 e informar contagem física A. Consultar a diferença, o registro de conciliação e o saldo.
4. Repetir a conferência em cenários independentes com contagens B e C e o mesmo saldo de referência, sem efetivar ajustes.
5. Conferir os registros e a informação de auditoria de cada conciliação concluída.
6. Em cópia independente do cenário após consumo, aprovar a solicitação de 2 unidades. Consultar saldo antes do recebimento; confirmar recebimento de 2 unidades de lote válido e consultar saldo e movimentação de entrada. Em outra cópia, rejeitar a solicitação e consultar saldo.
7. Verificar separadamente saldo igual ao mínimo (5) e superior ao mínimo (6), sem pedido manual: conferir a sinalização e ausência de solicitação automática de quantidade zero ou desnecessária.

## Resultado esperado

- O consumo autorizado reduz o saldo de 5 para 3 e gera uma solicitação de reposição de 2 unidades para a maleta e item, sem nova solicitação para a mesma necessidade.
- Conciliação A: diferença `2 - 3 = -1` (falta de uma unidade); B: diferença zero; C: diferença `4 - 3 = +1` (sobra de uma unidade). Cada resultado identifica maleta, item, lote, responsável e horário.
- Nas três conferências, o saldo registrado permanece 3; faltas e sobras ficam registradas para análise do farmacêutico, sem ajuste automático. Eventual ajuste posterior exige autorização, justificativa e registro próprio, preservando a conferência original.
- A conciliação fica vinculada à informação do evento `ESTOQUE_CONCILIADO`. A entrega ao G06 deve respeitar os campos C5 e o mapeamento acordado, sem inventar campo ou enum adicional.
- Aprovação isolada mantém saldo 3; após recebimento físico válido e autorizado, uma entrada de 2 eleva o saldo a 5. Rejeição não gera entrada nem alteração do saldo.
- Saldo igual ao mínimo sinaliza necessidade, sem solicitação de quantidade zero. Acima do mínimo não gera reposição automática.

## Resultado obtido

não executado

## Critério de aceite

Passa na verificação de reposição e conciliação se as quantidades, diferenças, registros, ausência de ajuste automático e efeitos de aprovação, rejeição e recebimento corresponderem integralmente aos resultados esperados. Falha se houver diferença omitida, solicitação indevida/duplicada ou alteração de saldo sem operação autorizada.

A verificação de RF-G05-08 neste cenário passa somente se, após acordo com G06, o evento de conciliação for representado pelo contrato C5 e vinculado ao resultado registrado; falha se a representação acordada for violada. Sem acordo, a verificação de integração permanece não executada.

## Observações

Referências: ADR-G05-05 e ADR-G05-06 (reposição e conciliação), ADR-G05-04 (integração), DS-G05-04, DS-G05-05 e diagrama de atividades de conciliação. Preservam-se os valores do teste original (5, 2 e 3), explicitando o mínimo e a ordem das operações. A classe ou registro da solicitação e da conciliação ainda precisa ser refletido no modelo estrutural. ESTOQUE_CONCILIADO é proposta do README, não evento adicional já aprovado no C5.
