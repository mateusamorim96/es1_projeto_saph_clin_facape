# CT-G03-14 — Wireframe atende alvo de toque e fluxo de sinais vitais

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-14 |
| **Requisito rastreado** | RNF-G03-04 |
| **Caso de uso** | UC-G03-02 |
| **Tipo** | não funcional (usabilidade) |
| **Prioridade** | média |

## Objetivo

Verifica no wireframe da ficha que cada controle interativo tem alvo de toque de pelo menos 44 × 44 px e
que o registro de um conjunto de sinais vitais cabe em até 8 toques.

## Pré-condições

- Wireframe WF-01 (ficha em campo) e WF-02 (pré-admissão) disponíveis em `prototipos/`.
- Régua de medição do wireframe em pixels, com a moldura de tablet em 1024 × 768.

## Dados de entrada

| Medida | Alvo |
| --- | --- |
| alvo de toque | ≥ 44 × 44 px |
| toques para sinais vitais | ≤ 8 |
| tempo com 3 testadores | ≤ 45 s (meta de campo) |

## Passos

1. Mede cada botão, campo e seletor do WF-01.
2. Conta os toques do fluxo "abrir ficha → registrar sinais vitais → salvar".
3. Confere o mesmo critério nos controles do WF-02.
4. Registra a meta de tempo para o teste com 3 pessoas.

## Resultado esperado

- Nenhum controle interativo abaixo de 44 × 44 px.
- O fluxo de sinais vitais usa no máximo 8 toques.
- O wireframe deixa explícito o caminho para o teste com 3 testadores.

## Resultado obtido

Passou na verificação do wireframe em 2026-12-06: os alvos desenhados têm 44 px ou mais e o fluxo de
sinais vitais cabe em 8 toques (WF-01, com as anotações de medida). A medição de 45 s com 3 testadores
não foi executada; é uma validação de campo declarada como limitação no relatório técnico.

## Critério de aceite

Passa se cada controle do wireframe tem alvo ≥ 44 × 44 px e o fluxo cabe em 8 toques. Falha se
algum controle ficar abaixo do alvo ou o fluxo exigir mais toques.

## Observações

O alvo de 44 px coincide com o critério WCAG 2.5.5 e com a semente do professor. O tempo de 45 s é
premissa do grupo e depende de teste com pessoas reais, fora do alcance da modelagem.
