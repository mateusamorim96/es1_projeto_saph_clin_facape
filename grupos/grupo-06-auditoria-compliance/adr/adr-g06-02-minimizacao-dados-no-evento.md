# ADR-G06-02 — Evento de auditoria carrega só identificadores (minimização LGPD)

## Status

`aceito`

Data: 2026-12-01
Decisores: integrantes do G06

## Contexto

Dado de saúde é dado pessoal sensível (LGPD, art. 5º, II) e o tratamento deve
se limitar ao mínimo necessário para a finalidade (art. 6º, III). A trilha é
imutável (ADR-G06-01): **um dado clínico gravado nela nunca mais sai**. O tema
do G06 aponta como risco "deixar de definir o que não pode ser registrado", e o
escopo do grupo exclui "armazenar conteúdo clínico completo (só referência por
identificador)". Fontes: LGPD (redação a confirmar pelo grupo), RN-11,
`grupos/grupo-06-auditoria-compliance/README.md` (fora do escopo).

## Decisão

O sistema modela o `EventoAuditoria` com **identificadores e metadados da
ação**, nunca com conteúdo clínico; a validação (UC-G06-06) rejeita o evento que
trouxer campo da lista de proibidos, e a `justificativa` é limitada a 500
caracteres e orientada a não conter dados clínicos.

**Pode ser registrado:** `evento_id`, código, tipo, `ator_id`, papel,
entidade, `entidade_id`, `chamado_id`, horários, resultado, justificativa
administrativa, módulo e versão do contrato.

**Não pode ser registrado (lista de proibidos):** nome, CPF, endereço ou
telefone do paciente ou solicitante; queixa principal; sinais vitais;
diagnóstico ou hipótese; procedimentos; fármaco e dose administrada; texto da
teleorientação; imagens; geolocalização precisa do paciente.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A — Evento com "cópia" do registro afetado (antes/depois) | auditor vê tudo sem consultar outro módulo | duplica dado sensível em local imutável; impossível atender eliminação ou correção | viola minimização e o escopo do grupo |
| B — Evento com conteúdo, mas mascarado | parte do dado legível | máscara reversível ainda é dado pessoal; regras de máscara variam | complexidade sem ganho real |
| C — **Só identificadores** (escolhida) | trilha não vira segunda base clínica | auditor precisa do módulo de origem para ver o conteúdo, com acesso próprio auditado | — |

## Consequências

**Positivas**

- A trilha pode ter retenção longa sem acumular dado clínico.
- Vazamento da trilha expõe "quem fez o quê", não "o que o paciente tem".

**Negativas / custos**

- A investigação de mérito clínico exige abrir a ficha no G3, o que gera
  `PRONTUARIO_ACESSADO` e passa pela auditoria de acesso (UC-G06-05).
- A justificativa em texto livre depende de orientação ao usuário; o sistema
  limita o tamanho, mas não interpreta o texto.

**Impactos em outros grupos**

- G1 a G5 não podem enviar dados clínicos no C5; G3 deve publicar
  `PRONTUARIO_ACESSADO` apenas com `prontuario_id`.

## Como verificar

- Dicionário de dados: nenhum atributo clínico em `EventoAuditoria`.
- Atividade `atividade-validacao-evento`: decisão "contém campo de conteúdo
  clínico?".
- CT-G06-05 (evento com sinais vitais rejeitado).
