# UC-G06-02 — Consultar Trilha de Auditoria

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-02 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Auditor |
| **Atores secundários** | — |
| **Objetivo** | Reconstruir, com prova de integridade, quem fez o quê, quando e com qual resultado em um chamado, por um ator ou em um período |
| **Requisitos rastreados** | RF-G06-07, RF-G06-08 (e, via inclusão, RF-G06-10; via extensão, RF-G06-09) |
| **Prioridade** | essencial |

## Pré-condições

- O auditor está identificado no sistema.
- Existem eventos registrados na trilha (UC-G06-01).

## Pós-condições

- **Sucesso:** o auditor visualiza os eventos filtrados, em ordem de
  `sequencia`, com a situação do encadeamento; uma `ConsultaTrilha` é
  registrada e gera o evento `TRILHA_CONSULTADA`.
- **Falha:** nenhum evento é exibido; a tentativa é registrada como
  `TRILHA_CONSULTADA` com resultado `NEGADO` e motivo.

## Fluxo principal

1. O auditor informa ao menos um filtro (`chamado_id`, `ator_id` ou código do
   evento), o período (início e fim) e a **finalidade** da consulta.
2. O sistema **verifica o perfil de acesso** do auditor para a ação
   `CONSULTAR_TRILHA` com a finalidade informada (UC-G06-07, `<<include>>`).
3. O sistema confere que o período tem no máximo 30 dias.
4. O sistema busca os eventos que atendem aos filtros e os ordena por
   `sequencia`.
5. O sistema verifica o encadeamento de hashes do intervalo retornado.
6. O sistema registra a `ConsultaTrilha` (solicitante, filtros, finalidade,
   total de resultados) e anexa o evento `TRILHA_CONSULTADA` à trilha.
7. O sistema exibe os eventos (somente identificadores, código, ator, papel,
   horário, resultado e justificativa) e a situação "encadeamento íntegro".

## Fluxos alternativos

### FA-01 — Exportar relatório

- **Condição:** após o passo 7, o auditor solicita exportação.
- **Passos:** 1. O sistema executa **UC-G06-09 Exportar Relatório de
  Conformidade** (`<<extend>>`).
- **Reconvergência:** encerra o caso de uso.

### FA-02 — Nenhum evento encontrado

- **Condição:** no passo 4, nenhum evento atende aos filtros.
- **Passos:** 1. O sistema informa "nenhum evento" e sugere ampliar o período
  dentro do limite. 2. A consulta é registrada com `total_resultados = 0`.
- **Reconvergência:** retorna ao passo 1 se o auditor refinar a busca.

### FA-03 — Consulta de período maior que 30 dias

- **Condição:** no passo 3, o período excede 30 dias (ex.: requisição judicial
  sobre um ano).
- **Passos:** 1. O sistema divide a consulta em blocos consecutivos de 30 dias,
  cada um registrado como `ConsultaTrilha` própria.
- **Reconvergência:** retorna ao passo 4 para cada bloco.

## Fluxos de exceção

### FE-01 — Perfil sem permissão ou finalidade incompatível

- **Condição:** no passo 2, o perfil não possui `CONSULTAR_TRILHA` ou a
  finalidade não está entre as permitidas (ex.: Administrador; ADR-G06-06).
- **Passos:** 1. O sistema nega a consulta e informa o motivo. 2. O sistema
  anexa `TRILHA_CONSULTADA` com resultado `NEGADO`.
- **Estado final:** nenhum dado exibido; tentativa auditável.

### FE-02 — Quebra de encadeamento detectada

- **Condição:** no passo 5, o `hash_anterior` de algum evento não confere com o
  `hash_evento` do anterior.
- **Passos:** 1. O sistema exibe os eventos com a marcação "encadeamento
  violado a partir da sequência N". 2. O sistema emite alerta
  `QUEBRA_DE_ENCADEAMENTO`, severidade CRITICA (UC-G06-08).
- **Estado final:** alerta aberto; consulta registrada normalmente.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-09 | passo 5 — a prova de que o registro não foi alterado acompanha a consulta |
| RN-11 | passo 2 — só o papel com necessidade acessa a trilha |
| LGPD art. 6º, I e III (finalidade e necessidade) | passo 1 — finalidade obrigatória; passo 7 — exibição mínima |
| LGPD art. 37 (registro das operações de tratamento) | passo 6 — a consulta também é registrada |

## Relacionamentos

- `<<include>>` **UC-G06-07 Verificar Perfil de Acesso** — obrigatório porque a
  trilha contém identificadores de pacientes e profissionais; nenhuma consulta
  pode ocorrer sem autorização e finalidade (RN-11).
- `<<extend>>` por **UC-G06-09 Exportar Relatório de Conformidade** — opcional,
  apenas quando o auditor precisa entregar a prova a terceiros (FA-01).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| ConsultaTrilha | `solicitante_id`, `finalidade`, filtros, `total_resultados` | este módulo |
| EventoAuditoria | leitura dos campos não clínicos | este módulo |
| PerfilAcesso | papel, permissões, vigência | este módulo |

## Critérios de aceite

- [ ] Consulta de 30 dias de um chamado responde em até 5 s (RNF-G06-01).
- [ ] Cada consulta, autorizada ou negada, gera exatamente um evento `TRILHA_CONSULTADA`.
- [ ] Consulta sem finalidade não é aceita.
- [ ] Nenhum conteúdo clínico é exibido no resultado.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-07 | `ConsultaTrilha`, `EventoAuditoria` | DS-G06-03 | CT-G06-06 |
| RF-G06-08 | `ConsultaTrilha` | DS-G06-03 | CT-G06-06 |
| RF-G06-10 | `PerfilAcesso`, `Permissao` | DS-G06-03 | CT-G06-07 |
