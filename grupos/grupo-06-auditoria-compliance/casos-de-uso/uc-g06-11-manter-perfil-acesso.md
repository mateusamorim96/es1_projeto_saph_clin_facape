# UC-G06-11 — Manter Perfil de Acesso

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-11 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Administrador |
| **Atores secundários** | — |
| **Objetivo** | Criar, alterar a vigência ou desativar perfis de acesso e suas permissões, com registro na trilha |
| **Requisitos rastreados** | RF-G06-20 (e, via inclusão, RF-G06-10) |
| **Prioridade** | importante |

## Pré-condições

- Administrador identificado.

## Pós-condições

- **Sucesso:** perfil criado ou alterado; evento `PERFIL_ALTERADO` com o estado
  anterior e o novo (somente identificadores e permissões).
- **Falha:** perfil inalterado; tentativa registrada.

## Fluxo principal

1. O Administrador seleciona o perfil a criar ou alterar.
2. O sistema **verifica o perfil de acesso** do Administrador para
   `MANTER_PERFIL` (UC-G06-07, `<<include>>`).
3. O Administrador informa papel, permissões, finalidades e vigência.
4. O sistema confere a regra de segregação (ADR-G06-06): nenhum perfil recebe
   ao mesmo tempo `CONSULTAR_TRILHA` e `MANTER_PERFIL`.
5. O sistema grava a nova versão do perfil (a versão anterior fica preservada
   pela vigência).
6. O sistema anexa `PERFIL_ALTERADO` à trilha.

## Fluxos alternativos

### FA-01 — Desativar perfil

- **Condição:** desligamento ou afastamento do profissional.
- **Passos:** 1. O sistema define `vigencia_fim` = data atual e `ativo = falso`.
- **Reconvergência:** passo 6.

## Fluxos de exceção

### FE-01 — Alteração do próprio perfil

- **Condição:** o Administrador tenta alterar o perfil que ele mesmo usa.
- **Passos:** 1. O sistema nega e registra `PERFIL_ALTERADO` com `NEGADO`.
- **Estado final:** perfil inalterado.

### FE-02 — Combinação proibida de permissões

- **Condição:** no passo 4, a combinação viola a segregação.
- **Passos:** 1. O sistema recusa e indica as permissões conflitantes.
- **Estado final:** perfil inalterado.

## Regras de negócio aplicadas

| Regra | Aplicação |
| --- | --- |
| RN-11 | passo 3 — perfis definem quem acessa dado sensível |
| RN-09 | passo 6 |

## Relacionamentos

- `<<include>>` **UC-G06-07 Verificar Perfil de Acesso** — obrigatório porque
  alterar perfis é, em si, uma ação privilegiada.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| PerfilAcesso, Permissao | papel, permissões, vigência | este módulo |

## Critérios de aceite

- [ ] Cada alteração de perfil gera `PERFIL_ALTERADO`.
- [ ] Nenhum perfil reúne `CONSULTAR_TRILHA` e `MANTER_PERFIL`.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-20 | `PerfilAcesso`, `Permissao` | DS-G06-08 | CT-G06-17 |
