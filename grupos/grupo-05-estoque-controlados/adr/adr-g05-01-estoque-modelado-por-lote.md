# ADR-G05-01 — Estoque é modelado por item, lote e maleta

## Status

`proposto`

Data: 2026-12-08 (revisão documental)

Decisores: Lucas Almeida Costa, Luiz Gustavo Carvalho Sena de Miranda e Ariel Jéfte Da Silva Almeida.

## Contexto

Uma maleta pode conter o mesmo medicamento em lotes distintos, com números de fabricação e datas de validade diferentes. A RN-07 exige lote válido para dispensação de controlado e a RN-08 exige indisponibilidade imediata de lote vencido ou suspeito. O C4 exige `lote`, e o RF-G05-02 controla saldo por item, lote e maleta. O modelo original guarda o saldo no `Lote`, mas permite relação entre várias maletas e vários lotes; isso não identifica o saldo de cada maleta.

## Decisão

O sistema mantém `ItemEstoque` separado de `Lote` e identifica a quantidade registrada por item, lote e maleta, sem agregar lotes distintos; como refinamento do modelo original, cada registro de `Lote` com saldo pertence a uma única maleta. O mesmo número de lote do fabricante pode aparecer em maletas diferentes, distinguido pelo identificador do registro e da maleta. Validade, status e saldo permanecem no registro do lote; a quantidade física não é zerada pelo bloqueio, apenas excluída do saldo utilizável. Entradas, saídas e ajustes ficam em `MovimentacaoEstoque`, referenciando o lote e a maleta. A identificação do lote sanitário do fabricante permite localizar os registros afetados em diferentes maletas, sem bloquear outros números de lote do item.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A. Saldo total por item | Cadastro e consulta simples | Perde validade e rastreabilidade por lote | Não atende RN-07, RN-08 e C4 |
| B. Saldo por lote global, compartilhado por maletas | Mantém validade do fabricante | Não identifica a distribuição física por maleta | Conciliação e reposição ficam ambíguas |
| C. Registro de lote por maleta (escolhida) | Preserva a estrutura original e distingue saldos | Repete dados de fabricação em registros de maletas diferentes | — |
| D. Classe associativa de estoque por maleta e lote | Separa dados do fabricante da posição de estoque | Exige uma nova classe e revisão mais ampla dos artefatos | Não selecionada nesta revisão para preservar a estrutura já adotada |

## Consequências

**Positivas**

- Permite conciliar, dispensar e repor por maleta e lote.
- Permite bloquear seletivamente e emitir alertas de validade.
- Distingue quantidade física registrada de quantidade utilizável.

**Negativas / custos**

- G05 precisa garantir consistência das datas de validade de registros do mesmo lote de fabricação.
- A associação Maleta–Lote deve ser revista no diagrama e dicionário: uma maleta tem zero ou mais registros de lote; cada registro pertence a exatamente uma maleta.
- O cadastro de reposição deve identificar a maleta e lote de destino.

**Impactos em outros grupos**

- G03 mantém o campo `lote` de C4; a maleta é resolvida pelo vínculo do atendimento/equipe, sem alterar o contrato por conta própria.
- G06 recebe referência ao registro afetado por meio de C5; informações adicionais exigem alinhamento contratual.

## Como verificar

Revisar UC-G05-01, UC-G05-06, CT-G05-02 e CT-G05-03, diagrama de classes e dicionário. Verificar adicionalmente dois registros com mesmo número de lote em maletas diferentes: a baixa em uma não reduz a outra. Para recolhimento sanitário do mesmo lote de fabricação, verificar a identificação dos registros afetados. Os cenários adicionais ainda não possuem CT próprio.
