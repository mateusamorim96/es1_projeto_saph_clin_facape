# ADR-G06-06 — Segregação de funções entre Auditor e Administrador

## Status

`aceito`

Data: 2026-12-01
Decisores: integrantes do G06

## Contexto

A definição do projeto agrupa "Auditor / Administrador" como um ator que
"acessa logs, métricas e relatórios". Se a mesma pessoa puder **conceder perfis**
e **consultar a trilha**, ela pode dar a si mesma acesso a dados de pacientes,
consultar e depois retirar o acesso, sem controle independente. A RN-11 limita
dado clínico a quem tem necessidade, e a LGPD (art. 6º, X) pede demonstração de
medidas eficazes (responsabilização).

## Decisão

O sistema separa os papéis: **Auditor** consulta a trilha, audita acessos e
trata alertas, mas não altera perfis; **Administrador** mantém perfis e designa
auditores em alertas escalados, mas não consulta o conteúdo da trilha; nenhum
perfil pode ter `CONSULTAR_TRILHA` e `MANTER_PERFIL` ao mesmo tempo, e ninguém
altera o próprio perfil.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A — Um único papel "Auditor/Administrador" | fiel ao texto da definição; simples | autoconcessão de acesso sem controle | risco LGPD |
| B — Aprovação dupla para cada consulta | controle forte | atrasa apurações urgentes | custo operacional alto |
| C — **Papéis separados + bloqueio de autoalteração** (escolhida) | controle independente com baixo custo | exige ao menos duas pessoas na função | — |

## Consequências

**Positivas**

- Cada concessão de acesso fica registrada (`PERFIL_ALTERADO`) e é auditável
  por outra pessoa.
- Auditor envolvido no fato não analisa o próprio alerta (UC-G06-10 FE-02).

**Negativas / custos**

- A instituição precisa de pelo menos dois profissionais nessas funções.

**Impactos em outros grupos**

- Nenhum contrato alterado. O ator `Administrador` passa a ser usado no G06
  além do `Auditor` do glossário.

## Como verificar

- UC-G06-07 e UC-G06-11; DS-G06-08.
- CT-G06-07 (Administrador tenta consultar a trilha) e CT-G06-17
  (autoalteração de perfil).
