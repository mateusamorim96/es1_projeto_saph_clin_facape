# ADR-G06-01 — Trilha somente de inclusão, com encadeamento por hash

## Status

`aceito`

Data: 2026-12-01
Decisores: integrantes do G06

## Contexto

A RN-09 exige que cada ação sensível gere evento **imutável** (autor, ação,
entidade, horário), e a pergunta 7 do contexto pede que eventos sejam provados
anos depois da ocorrência. O tema do G06 alerta para "garantir imutabilidade sem
inventar tecnologia fora do escopo". Ao mesmo tempo, em campo acontecem erros
reais de registro (horário digitado errado, entidade errada) que precisam ser
corrigidos. Fontes: `contexto-do-sistema.md` (RN-09, §8), `temas-grupos.md` (G6),
glossário ("imutabilidade — apenas complementado").

## Decisão

O sistema modela a trilha como uma sequência **somente de inclusão**: cada
`EventoAuditoria` recebe `sequencia` crescente e `hash_evento` calculado sobre o
próprio conteúdo e o `hash_evento` do anterior (`hash_anterior`); correções são
novos eventos `RetificacaoEvento` que referenciam o original.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A — Evento editável com histórico de versões | correção simples | o registro "verdadeiro" muda; qualquer perfil com edição pode reescrever a história | viola RN-09 e o glossário |
| B — Marcar como "bloqueado" após gravação (flag) | simples | a flag pode ser desmarcada; não há como provar que nada mudou | não gera prova verificável |
| C — Definir armazenamento específico (banco WORM, blockchain) | imutabilidade física | é decisão de stack, fora do escopo (`arquitetura-modular.md` §7) | fora do escopo da disciplina |
| D — **Inclusão + encadeamento + retificação** (escolhida) | prova verificável em qualquer recorte; correção sem apagar | exige percorrer a cadeia para verificar | — |

## Consequências

**Positivas**

- Qualquer alteração em um evento antigo quebra a cadeia a partir dele e é
  detectada (UC-G06-02 FE-02, UC-G06-09 FE-01).
- O relatório exportado pode ser conferido fora do sistema.
- Correções ficam visíveis: o auditor vê o original e a retificação lado a lado.

**Negativas / custos**

- A verificação de um intervalo exige recalcular os hashes desse intervalo
  (custo considerado no RNF-G06-01).
- Os módulos de origem não podem "consertar" um evento: precisam publicar
  `EVENTO_RETIFICADO` com justificativa.

**Impactos em outros grupos**

- G1 a G5 passam a usar o código `EVENTO_RETIFICADO` para correções
  (registrado no catálogo, ADR-G06-04).

## Como verificar

- Diagrama de classes: `EventoAuditoria` sem operação de alteração;
  `RetificacaoEvento` herda de `EventoAuditoria`.
- Máquina de estados `me-g06-02`: `Registrado` sem transição de alteração.
- CT-G06-01 (encadeamento), CT-G06-02 (tentativa de alteração) e CT-G06-08
  (adulteração detectada na exportação).
