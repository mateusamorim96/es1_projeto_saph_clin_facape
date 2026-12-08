# Perguntas e Respostas — Banca G03

> Preparação para o M4. Cada resposta termina com a **evidência** que pode ser aberta no repositório.
> Se a pergunta tocar em item aberto, a resposta correta é declarar a questão (Q1 a Q5) e o plano.

## 1. Escopo e produto

**O grupo implementou o sistema?**
Não. O produto do curso é modelagem, especificação, casos de teste e protótipo. A entrega é o modelo
completo do módulo, com rastreabilidade e evidências.
*Evidência:* [`README`](../README.md), seção "Relatório técnico (E7)".

**Por que o módulo começa no C2 e não no chamado?**
O chamado e a prioridade são de G1; o despacho é de G2. O primeiro contrato que traz dados ao G3 é o C2
`despacho_ativo`. A teleorientação sem viatura é a exceção tratada no ADR-G03-05.
*Evidência:* [`requisitos.md`](../requisitos.md), [`adr/adr-g03-05`](../adr/adr-g03-05-teleorientacao-vinculada-ao-chamado-com-despacho-opcional.md).

**O que está fora do escopo?**
Prioridade (G1), despacho (G2), reserva e liberação de leito (G4), baixa de estoque (G5), trilha de
auditoria e assinatura digital (G6). O G3 herda, publica e referencia.
*Evidência:* [`README`](../README.md), seção "Fora do escopo".

## 2. Prioridade e contratos

**O C2 não traz prioridade. Como o C3 exige prioridade herdada?**
O ADR-G03-01 propõe incluir `prioridade` e `prioridade_atualizada_em` no C2, com reemissão a cada
reclassificação. O G3 guarda a cópia em somente leitura. Se G1 e G2 recusarem, vale o plano B: consultar
G1 por `chamado_id`, com o custo de uma dependência síncrona.
*Evidência:* [`adr/adr-g03-01`](../adr/adr-g03-01-prioridade-herdada-no-c2.md), seção "Alternativas".

**Mudar o C2 não quebra o contrato?**
Quebra, e por isso é um ADR **proposto**, não aceito. A regra de coerência 2 exige ADR e aviso ao grupo
dono. O PR menciona a mudança e o ADR tem consequências e plano B.
*Evidência:* [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md), "Contratos consumidos".

**Quem fornece o `eta_hospital`?**
É a premissa P2: a equipe ou o regulador informa. Nenhum contrato atual fornece o campo — o C2 só tem
`eta_local`. É a questão Q2, ainda aberta para decisão com o professor.
*Evidência:* [`README`](../README.md), premissas P2 e Q2.

**O que acontece se o G4 negar o leito?**
A `PreAdmissao` passa a `NEGADA` com o motivo e a ficha volta a `EM_PREENCHIMENTO`; nenhum registro é
perdido e a equipe pode reenviar. O teste é o CT-G03-03.
*Evidência:* [`testes/ct-g03-03`](../testes/ct-g03-03-leito-negado-preserva-motivo-e-ficha.md), ME-G03-02.

## 3. Modelagem

**Por que `RegistroClinico` é abstrata?**
As três subclasses compartilham autoria, horário do fato, versão, motivo de correção e estado de
sincronização. A herança evita repetir regra e garante que o versionamento valha para sinais vitais,
procedimento e fármaco.
*Evidência:* [`dicionario-de-dados.md`](../dicionario-de-dados.md), seção 1 e 2.2.

**Por que os registros são imutáveis e versionados?**
Corrigir no lugar apagaria o histórico e criaria uma trilha paralela à auditoria do G6. A correção gera
nova versão com `substitui_id` e `motivo_correcao`; a original permanece.
*Evidência:* [`adr/adr-g03-02`](../adr/adr-g03-02-registros-clinicos-imutaveis-e-versionados.md), CT-G03-10.

**Por que a recusa é uma entidade e não um campo da ficha?**
Porque tem ciclo de vida próprio (RASCUNHO, ASSINADA, NAO_ASSINADA, REVOGADA) e três evidências com
donos diferentes. Sem as três, não publica `RECUSA_ASSINADA`.
*Evidência:* [`adr/adr-g03-04`](../adr/adr-g03-04-recusa-de-atendimento-como-entidade-com-tres-evidencias.md), ME-G03-03.

**E se o paciente se recusar a assinar?**
A recusa fica em `NAO_ASSINADA`, registrada com testemunha e ciência do regulador, mas **sem** o evento
`RECUSA_ASSINADA`. O atendimento não é bloqueado.
*Evidência:* [`testes/ct-g03-05`](../testes/ct-g03-05-recusa-sem-evidencia-completa-nao-publica-evento.md).

**Por que a ficha é offline-first?**
A conexão em campo é instável e o registro não pode esperar. Cada registro é gravado localmente com
`registro_id` e enviado depois; o `registro_id` é a chave de idempotência que impede duplicidade.
*Evidência:* [`adr/adr-g03-03`](../adr/adr-g03-03-ficha-offline-first-com-sincronizacao-idempotente.md), CT-G03-04.

**Como vocês tratam o conflito de dois registros do mesmo fato?**
O modelo não sobrescreve: cada correção cria versão com `substitui_id`, formando cadeia linear. Dois
registros independentes têm `registro_id` diferentes; o envio usa `ocorrido_em` para ordenar.
*Evidência:* [`modelagem-comportamental.md`](../modelagem-comportamental.md), DS-G03-04.

**Por que `PublicacaoEvento` não é auditoria?**
Porque a trilha é de G6 (regra de coerência 5). `PublicacaoEvento` é apenas a fila de entrega: guarda o
evento até G6 confirmar e reentrega com o mesmo `evento_id`. Não tem conteúdo clínico.
*Evidência:* [`dicionario-de-dados.md`](../dicionario-de-dados.md), seção 2.9.

**O G3 recalculou alguma prioridade?**
Não. A validação lê a cópia no `Prontuario`, confere presença e completude, e o C3 sai com o valor
herdado. Não há caminho de edição na tela (WF-02).
*Evidência:* CT-G03-01, [`prototipos/wf-g03-02-solicitar-pre-admissao.svg`](../prototipos/wf-g03-02-solicitar-pre-admissao.svg).

## 4. Testes

**Como um teste foi "executado" sem código?**
Foi uma verificação sobre a modelagem: o CT foi confrontado com o diagrama, a máquina de estados, o
dicionário, o wireframe ou a matriz, e o resultado com as evidências foi registrado no próprio arquivo.
*Evidência:* [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md), "Como os testes foram executados".

**Onde está o teste de fronteira?**
Há mais de um: CT-G03-09 (C2 duplicado), CT-G03-07 (ficha no tamanho máximo), CT-G03-02 (dado faltante),
CT-G03-13 (bloqueio por inatividade) e CT-G03-15 (caminho crítico sem chamada síncrona).
*Evidência:* [`testes/`](../testes/).

**Vocês mediram o p95 de 3 s ou de 5 s?**
Não. O modelo prova o desenho e a cobertura; a medição é alvo de implementação e está declarada como
limitação. CT-G03-07 e CT-G03-15 dizem isso explicitamente.
*Evidência:* CT-G03-07, CT-G03-15, seção "Limitações" do README.

**Por que 16 testes e não um por requisito?**
Cada um dos 15 RF tem pelo menos um CT, e alguns requisitos compartilham teste (RF-G03-09 e RF-G03-10 em
CT-G03-01/02). Os 8 RNF também têm CT associado, e o CT-16 cobre o desvio sem viatura do ADR-G03-05, o que
passa de 16 no total de vínculos.
*Evidência:* [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md).

## 5. Protótipos e usabilidade

**Por que wireframe de baixa fidelidade?**
O E7 pede que o wireframe fixe **estrutura**, não estética. Os quatro desenhos mostram hierarquia,
estados e pontos de decisão, sem cor de marca ou detalhe visual.
*Evidência:* [`prototipos/`](../prototipos/), [`README`](../README.md) seção E7.

**De onde vem o alvo de 44 px?**
Coincide com o critério WCAG 2.5.5 e com a semente do professor. O CT-G03-14 mede cada controle no
wireframe. O tempo de 45 s com 3 testadores é premissa do grupo e não foi medido.
*Evidência:* CT-G03-14, RNF-G03-04.

**Por que bloquear em 2 minutos?**
É a premissa do grupo para o RNF-G03-08, baseada na RN-11. O importante é que a tela bloqueada não exibe
nome, sinais vitais nem qualquer conteúdo clínico, e a retomada exige reautenticação.
*Evidência:* WF-04, CT-G03-13.

## 6. Riscos e melhorias

**O que o grupo faria diferente?**
Fecharia as lacunas de contrato (Q1, Q2, Q3, Q5) no M1; faria o teste de usabilidade assim que o WF-01
existisse; manteria um glossário de identificadores desde o início.
*Evidência:* [`README`](../README.md), seção "O que o grupo faria diferente".

**Qual o maior risco do módulo?**
Os três ADRs propostos. Se G1, G2 ou G6 não aceitarem, muda o caminho da prioridade, da teleorientação
sem viatura ou da assinatura da recusa. Cada ADR tem plano B, mas o custo sobe.
*Evidência:* [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md), "Riscos residuais e planos".

**Como o módulo conversa com os outros grupos?**
Consome C2 (G2), prioridade (G1), resposta ao C3 (G4) e `registrarAssinatura` (G6). Fornece C3 (G4), C4
(G5) e C5 (G6). Identificadores de entidades compartilhadas são referências, não redefinições.
*Evidência:* [`docs/arquitetura-modular.md`](../../../docs/arquitetura-modular.md), matriz.

**Qual o bônus de G6?**
Quatro requisitos alimentam indicadores operacionais reais: tempo de resposta (RF-G03-01), tempo
porta-leito (RF-G03-09), taxa de reserva negada (RF-G03-11) e auditoria de acesso (RF-G03-15).
*Evidência:* [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md), "Rastreio a indicadores de G06".

## 7. Perguntas de choque (respostas curtas)

| Pergunta | Resposta curta |
| --- | --- |
| "Isso é só UML?" | É UML com decisões de contrato, rastreabilidade e testes; cada artefato tem consequência declarada. |
| "Por que não modelaram o prontuário hospitalar?" | Porque é fora de escopo: o módulo termina na pré-admissão e na passagem de plantão. |
| "Onde está o código?" | Não há: o produto do curso é modelagem, especificação, teste e protótipo. |
| "Esse diagrama é de outro grupo?" | Não; a matriz e os ADRs mostram a origem de cada entidade e de cada contrato. |
| "Vocês copiaram de outro grupo?" | O histórico de commits por integrante e as decisões específicas do M2 estão no PR e nos ADRs. |
