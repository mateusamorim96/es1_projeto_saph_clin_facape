# Roteiro da Banca — G03 Telemedicina e Prontuário

> **Marco M4 · defesa pública (Aulas 29–30).**
> Objetivo: em 12 a 15 minutos, provar que o módulo M2 está modelado, rastreado e coerente com os
> contratos, e que o grupo sabe explicar as decisões e as limitações.
> Materiais de apoio: [`apresentacao.md`](apresentacao.md), [`perguntas-respostas.md`](perguntas-respostas.md)
> e [`checklist-banca.md`](checklist-banca.md).

## 1. Divisão de fala

| Integrante | Bloco | Tempo |
| --- | --- | --- |
| Luccas | Problema, escopo, requisitos e premissas | 3 min |
| Tulio | Casos de uso, classes e comportamento | 4 min |
| Geliton | Rastreabilidade, testes, wireframes e limitações | 4 min |
| Grupo | Perguntas da banca | 4 min |

Cada integrante precisa dominar o próprio bloco **e** saber apontar onde está a evidência no repositório.

## 2. Sequência da apresentação

### Bloco 1 — Problema e escopo (Luccas, 3 min)

1. **Abrir com a dor, não com a solução.** A informação clínica produzida na rua chega desorganizada ao
   hospital; a recepção redigita e o leito crítico demora a ser reservado.
2. **Mostrar onde o módulo começa e termina.** Começa no C2 `despacho_ativo` (G2) e termina no C3 para
   G4, no C4 para G5 e nos eventos C5 para G6.
3. **Dizer o que está fora do escopo.** Prioridade é de G1, reserva é de G4, baixa de estoque é de G5,
   auditoria é de G6. O G3 herda, publica e referencia — não recalcula nem duplica.
4. **Apontar as premissas P1 a P6 e as questões Q1 a Q5** no [`README`](../README.md). Duas frases: a
   prioridade vem no C2 por proposta de ADR; o `eta_hospital` é premissa P2.

### Bloco 2 — Modelagem (Tulio, 4 min)

1. **Casos de uso:** 8 UCs, com `<<include>>` de UC-G03-05 (validar prioridade) em UC-G03-03 e três
   `<<extend>>` a partir de UC-G03-02. Justificar cada relacionamento em uma frase.
2. **Classes:** 9 classes, `RegistroClinico` abstrata com três subclasses. Mostrar que
   `Teleorientacao`, `Prontuario`, `PreAdmissao` e `RecusaAtendimento` são entidades de domínio, não
   tabelas.
3. **Sequência:** abrir DS-G03-04 (ficha offline) e DS-G03-02 (pré-admissão). Destacar os ramos de
   exceção e a publicação única do C3.
4. **Estados:** mostrar as guardas do `Prontuario` (encerrar só sem registro pendente) e da
   `RecusaAtendimento` (ASSINADA só com três evidências).
5. **Fechar com os ADRs:** 5 decisões, 2 aceitas e 3 propostas; cada proposta tem plano B.

### Bloco 3 — Rastreabilidade, testes e protótipos (Geliton, 4 min)

1. **Abrir a matriz** e mostrar uma linha completa: RF-G03-10 → UC-G03-05 → `PreAdmissao`/`Prontuario`
   → DS-G03-02/DA-G03-01 → ADR-G03-01 → CT-G03-01 e CT-G03-02.
2. **Explicar como os testes foram executados:** verificação sobre a modelagem, com evidência registrada
   em cada CT. Não há código; onde o alvo é numérico, a medição é alvo de implementação.
3. **Mostrar um teste de fronteira:** CT-G03-09 (C2 duplicado não abre outra ficha) ou CT-G03-07 (ficha
   no tamanho máximo).
4. **Demonstrar os wireframes:** WF-01 (ficha em campo), WF-02 (conferência do C3), WF-03 (recusa) e
   WF-04 (bloqueio). Destacar alvo de toque ≥ 44 px e prioridade somente leitura.
5. **Declarar as limitações sem rodeio:** medições de desempenho, teste com 3 pessoas, aceite dos ADRs
   propostos e as questões Q2 e Q5.

### Bloco 4 — Perguntas (grupo, 4 min)

- Quem perguntou responde primeiro; outro integrante complementa com a evidência.
- Se a resposta não estiver fechada, dizer **"é uma questão em aberto, registrada em Q2/Q5"** e explicar
  o plano. Não inventar contrato.

## 3. Roteiro de demonstração no repositório

Abrir as abas nesta ordem antes de começar:

1. `grupos/grupo-03-telemedicina-prontuario/README.md` — estado e premissas.
2. `grupos/grupo-03-telemedicina-prontuario/matriz-rastreabilidade.md` — prova de rastreio.
3. `grupos/grupo-03-telemedicina-prontuario/diagramas/` — fontes e exportações.
4. `grupos/grupo-03-telemedicina-prontuario/prototipos/` — os quatro PNG.
5. `grupos/grupo-03-telemedicina-prontuario/testes/` — dois CTs de fronteira.
6. `grupos/grupo-03-telemedicina-prontuario/adr/` — ADR-G03-01 e ADR-G03-04.

## 4. Frases de segurança

- **Sobre não ter código:** "O produto do curso é modelagem, especificação, casos de teste e protótipo.
  Por isso a execução dos testes é uma verificação sobre a modelagem, com evidência registrada."
- **Sobre prioridade:** "A prioridade é do G1. O G3 recebe no C2 e usa somente leitura; a proposta de
  incluir o campo está no ADR-G03-01, com plano B de consulta a G1."
- **Sobre contrato alterado:** "Mudança de contrato entra por ADR e é avisada ao grupo dono. Os três ADRs
  propostos estão nesse estado justamente porque dependem de aceite."
- **Sobre indicador de G6:** "Quatro requisitos alimentam indicadores operacionais: tempo de resposta,
  tempo porta-leito, taxa de reserva negada e auditoria de acesso a prontuário."

## 5. O que não fazer

- Não ler slide: o slide é apoio, a fala é a evidência.
- Não dizer que o sistema "está pronto" ou "foi implementado".
- Não defender medição numérica que não foi feita; declarar como alvo de implementação.
- Não culpar outro grupo por lacuna de contrato; mostrar a proposta de ADR e o plano B.
- Não passar de 15 minutos; o bloco de perguntas é parte da nota.

## 6. Encerramento (30 s)

"Resumindo: o G03 modela o ciclo da informação pré-hospitalar do C2 ao C3, com registros versionados,
ficha offline, recusa com três evidências e acesso auditado. Os 15 requisitos funcionais e os 8 não
funcionais estão rastreados até casos de teste, os 4 wireframes fixam a estrutura das telas e as
limitações estão declaradas. Obrigado."
