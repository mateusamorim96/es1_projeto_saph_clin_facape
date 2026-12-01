# CT-G06-09 — Assinar conduta excepcional com certificado

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G06-09 |
| **Requisito rastreado** | RF-G06-11 |
| **Caso de uso** | UC-G06-03 |
| **Tipo** | funcional |
| **Prioridade** | alta |

## Objetivo

Este teste garante que a conduta excepcional só é concluída com assinatura qualificada do médico regulador.

## Pré-condições

- Médico regulador U-041 com perfil vigente e certificado válido.
- Chamado CH-2026-004512 existente.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `tipo` | CONDUTA_EXCEPCIONAL |
| `resumo_conduta` | "despacho de USB com apoio remoto por indisponibilidade de USA" |
| `nível` | QUALIFICADA |

## Passos

1. Abrir o termo.
2. Assinar com o certificado.
3. Tentar alterar o resumo após a assinatura.
4. Consultar a trilha pelo `chamado_id`.

## Resultado esperado

- Termo em `Concluido` com uma `AssinaturaDigital` de `MEDICO_REGULADOR`.
- Alteração do resumo recusada (hash fixo).
- Evento `ASSINATURA_REGISTRADA` com `termo_id` e `chamado_id`.

## Resultado obtido

Verificado sobre a modelagem em 2026-12-01: o comportamento esperado está
representado em DS-G06-04 (primeiro bloco) e máquina de estados `me-g06-03`. **Passou** (verificação teórica; não há
implementação no escopo da disciplina).

## Critério de aceite

Passa se o termo estiver concluído, imutável e registrado na trilha.

## Observações

Base: ADR-G06-05. O exemplo de conduta vem do FA-02 do UC-G02-01 (exemplo do professor).
