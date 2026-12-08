# CT-G03-13 — Dado clínico cifrado e bloqueio por inatividade

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-13 |
| **Requisito rastreado** | RNF-G03-03, RNF-G03-08 |
| **Caso de uso** | UC-G03-02 (FE-04) |
| **Tipo** | não funcional (segurança) |
| **Prioridade** | alta |

## Objetivo

Garante que o modelo identifica cada campo clínico para cifra e que a ficha se bloqueia após no máximo
2 min de inatividade sem expor dado do paciente.

## Pré-condições

- Ficha `F1` aberta no tablet, com sinais vitais, procedimento e fármaco.
- Wireframe da tela de bloqueio disponível em `prototipos/wf-g03-04-bloqueio-inatividade`.
- Dicionário de dados com a marcação dos campos clínicos.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| inatividade | 2 min |
| dado exibido na tela bloqueada | nenhum |
| retomada | reautenticação |

## Passos

1. Inspeciona o dicionário e confirma que cada campo clínico está identificado para cifra.
2. Deixa a ficha sem interação por 2 min.
3. Observa a tela de bloqueio e confere se há dado de paciente visível.
4. Reautentica e verifica se o rascunho em edição foi preservado.

## Resultado esperado

- 100% dos campos clínicos estão identificados no dicionário para cifra em repouso e em trânsito.
- A tela bloqueia em até 2 min, sem exibir nome, sinais vitais ou qualquer conteúdo clínico.
- A reautenticação retoma o ponto anterior sem perda do rascunho.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-06. Evidências: dicionário de dados, marcação de dado
clínico e minimização dos eventos; UC-G03-02, FE-04; wireframe WF-04 (tela de bloqueio); RNF-G03-03 e
RNF-G03-08.

## Critério de aceite

Passa se o modelo cobre 100% dos campos clínicos e a tela de bloqueio não expõe conteúdo. Falha se algum
campo clínico ficar sem classificação ou se a tela bloqueada mostrar dado do paciente.

## Observações

A cifra concreta (algoritmo e gestão de chaves) é decisão de implementação e fica fora do escopo de
modelagem; o teste verifica a cobertura do requisito no modelo e no protótipo.
