# CT-G03-15 — C3 publicado sem chamada síncrona a G1 no caminho crítico

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-15 |
| **Requisito rastreado** | RNF-G03-06 |
| **Caso de uso** | UC-G03-03, UC-G03-05 |
| **Tipo** | não funcional (desempenho) / fronteira |
| **Prioridade** | média |

## Objetivo

Verifica no modelo que o caminho de envio do C3 não depende de chamada síncrona a G1 e que o pedido é
publicado em uma única operação após a confirmação do regulador.

## Pré-condições

- Ficha com sinais vitais e prioridade herdada disponível no `Prontuario`.
- DS-G03-02 e DA-G03-01 disponíveis; cenário de 20 pedidos por minuto como referência.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| taxa de referência | 20 pedidos/min |
| alvo | ≤ 3 s (p95) após a confirmação |
| dependências no caminho | validação local, publicação do C3, resposta de G4 |

## Passos

1. Percorre o DS-G03-02 e marca cada chamada externa no caminho do envio.
2. Confere se a validação de prioridade lê o valor do `Prontuario`, sem consultar G1.
3. Identifica o ponto único de publicação do C3.
4. Compara o desenho com o cenário de 20 pedidos/min.

## Resultado esperado

- O caminho crítico tem uma única publicação do C3 e nenhuma consulta síncrona a G1.
- A validação de prioridade é local ao `Prontuario` (ADR-G03-01).
- O modelo não cria fila ou espera que impeça o alvo de 3 s no cenário de referência.

## Resultado obtido

Passou na análise da modelagem em 2026-12-06: DS-G03-02 mostra a validação local e a publicação única do
C3; ADR-G03-01 remove a consulta síncrona a G1 do caminho; DA-G03-01 não insere espera adicional. A
medição de p95 em 3 s é alvo de implementação e não foi executada, pois o projeto não implementa o
sistema; a limitação está declarada no relatório técnico.

## Critério de aceite

Passa se o caminho crítico tiver uma publicação do C3 e nenhuma dependência síncrona de G1. Falha se o
desenho exigir consulta remota ou múltiplas publicações para concluir um pedido.

## Observações

O valor de 3 s e a taxa de 20 pedidos/min são premissas do grupo, inspiradas no exemplo do professor.
O plano B do ADR-G03-01 (consulta a G1) mudaria este resultado e exigiria reavaliação do RNF-G03-06.
