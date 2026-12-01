# UC-G06-07 — Verificar Perfil de Acesso

> Caso de uso **incluído** por UC-G06-02, UC-G06-03, UC-G06-05 e UC-G06-11.

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-07 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | — (incluído) |
| **Atores secundários** | — |
| **Objetivo** | Decidir se o papel do usuário permite a ação pedida, para a finalidade informada, na data atual |
| **Requisitos rastreados** | RF-G06-10 |
| **Prioridade** | essencial |

## Pré-condições

- Usuário identificado (autenticação fora do escopo, `arquitetura-modular.md` §7).

## Pós-condições

- **Sucesso:** ação autorizada.
- **Falha:** ação negada com motivo; o caso de uso que incluiu registra o evento
  com resultado `NEGADO`.

## Fluxo principal

1. O sistema recebe usuário, ação (ex.: `CONSULTAR_TRILHA`) e finalidade.
2. O sistema obtém o `PerfilAcesso` vigente do usuário (ativo e dentro da
   vigência).
3. O sistema procura uma `Permissao` com o recurso e a ação pedidos.
4. O sistema confere que a finalidade informada está entre as finalidades da
   permissão.
5. O sistema devolve "autorizado".

## Fluxos alternativos

### FA-01 — Ação sem finalidade (assinatura)

- **Condição:** ações de assinatura não exigem finalidade.
- **Passos:** 1. O sistema pula o passo 4.
- **Reconvergência:** passo 5.

## Fluxos de exceção

### FE-01 — Perfil inexistente, inativo ou vencido

- **Condição:** falha no passo 2.
- **Passos:** 1. O sistema devolve "negado: perfil inválido".
- **Estado final:** ação negada.

### FE-02 — Permissão ou finalidade ausente

- **Condição:** falha nos passos 3 ou 4.
- **Passos:** 1. O sistema devolve "negado" com o motivo.
- **Estado final:** ação negada.

## Regras de negócio aplicadas

| Regra | Aplicação |
| --- | --- |
| RN-11 | passos 3 e 4 |
| Segregação de funções (ADR-G06-06) | Administrador não tem `CONSULTAR_TRILHA`; Auditor não tem `MANTER_PERFIL` |

## Relacionamentos

- Incluído por UC-G06-02, UC-G06-03, UC-G06-05 e UC-G06-11.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| PerfilAcesso | papel, vigência, ativo | este módulo |
| Permissao | recurso, ação, finalidades | este módulo |

## Critérios de aceite

- [ ] Perfil vencido nunca autoriza.
- [ ] Finalidade fora da lista nunca autoriza.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-10 | `PerfilAcesso`, `Permissao` | DS-G06-03, DS-G06-04 | CT-G06-07 |
