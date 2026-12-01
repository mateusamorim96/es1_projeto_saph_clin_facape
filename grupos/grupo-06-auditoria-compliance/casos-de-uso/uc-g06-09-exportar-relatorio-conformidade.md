# UC-G06-09 — Exportar Relatório de Conformidade

> Caso de uso de **extensão** de UC-G06-02.

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-09 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Auditor |
| **Atores secundários** | Destinatário externo (juízo, vigilância sanitária), sem acesso ao sistema |
| **Objetivo** | Entregar a terceiros um recorte da trilha que possa ser conferido sem acesso ao sistema |
| **Requisitos rastreados** | RF-G06-09, RF-G06-06 |
| **Prioridade** | importante |

## Ponto de extensão

- UC-G06-02, após o passo 7, quando o auditor solicita exportação.

## Pré-condições

- Consulta autorizada concluída (UC-G06-02) com pelo menos um evento.

## Pós-condições

- **Sucesso:** `RelatorioConformidade` gerado com os eventos da consulta,
  `hash_relatorio` e resultado da verificação de encadeamento; evento
  `RELATORIO_EXPORTADO` na trilha.
- **Falha:** relatório não gerado; motivo registrado.

## Fluxo principal

1. O auditor solicita a exportação da consulta.
2. O sistema verifica o encadeamento de hashes do intervalo.
3. O sistema gera o relatório com: filtros, finalidade, solicitante, eventos
   (sem conteúdo clínico), `hash_evento` de cada um e a data de geração.
4. O sistema calcula o `hash_relatorio` sobre o conteúdo.
5. O sistema anexa `RELATORIO_EXPORTADO` à trilha.
6. O sistema entrega o relatório ao auditor.

## Fluxos alternativos

### FA-01 — Relatório já exportado para a mesma consulta

- **Condição:** a mesma `consulta_id` já tem relatório.
- **Passos:** 1. O sistema entrega o mesmo relatório (mesmo hash) e registra
  nova exportação.
- **Reconvergência:** passo 5.

## Fluxos de exceção

### FE-01 — Encadeamento violado

- **Condição:** no passo 2, o encadeamento não confere.
- **Passos:** 1. O relatório é gerado com `integridade_verificada = falso` e a
  sequência da quebra em destaque. 2. Dispara UC-G06-08
  (`QUEBRA_DE_ENCADEAMENTO`).
- **Estado final:** relatório marcado como não íntegro; alerta aberto.

## Regras de negócio aplicadas

| Regra | Aplicação |
| --- | --- |
| RN-09 | passos 2 e 4 — prova verificável fora do sistema |
| RN-11 | passo 3 — sem conteúdo clínico |

## Relacionamentos

- `<<extend>>` de **UC-G06-02**, condicionado à solicitação do auditor.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| RelatorioConformidade | `hash_relatorio`, `integridade_verificada` | este módulo |

## Critérios de aceite

- [ ] Alterar um caractere do relatório muda o `hash_relatorio`.
- [ ] Cada exportação gera um evento `RELATORIO_EXPORTADO`.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-09 | `RelatorioConformidade` | DS-G06-03 | CT-G06-08 |
| RF-G06-06 | `EventoAuditoria` | DS-G06-03 | CT-G06-08 |
