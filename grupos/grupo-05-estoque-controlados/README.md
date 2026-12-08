# G05 — Estoque de Fármacos Controlados

> Grupo responsável pelo subprocesso **Maletas de emergência, dispensação por lote, validade e reposição** do SAPH-Clin.
> Módulo: M3 — Gestão de Recursos Críticos e Estoque Finitivo

## Integrantes

| Nome | Matrícula | Papel no grupo |
| --- | --- | --- |
| Lucas Almeida Costa | 26648 | requisitos, testes e rastreabilidade |
| Luiz Gustavo Carvalho Sena de Miranda | 26709 | modelagem estrutural |
| Ariel Jéfte Da Silva Almeida | 26200 | modelagem comportamental |

## Escopo do módulo (E1)

### Problema resolvido

- Substituir o registro manual em papel do consumo de medicamentos e insumos em campo e reduzir divergências entre o estoque das maletas e o estoque registrado no sistema.
- Reduzir riscos sanitários e legais por meio da validação de lote e validade, do bloqueio imediato de lotes vencidos ou suspeitos e da autorização farmacêutica antes da dispensação de controlados.

### Fronteiras do módulo (onde começa e termina)

- **Início / Entrada:** consumo registrado em campo, recebido de G03 pelo contrato C4 (`consumo_farmaco`), além de solicitações de dispensação, validação de lote, bloqueio, reposição e conciliação.
- **Fim / Saída:** registro da movimentação e do saldo por lote e maleta, solicitação e efetivação de reposição autorizada, indisponibilidade de lotes irregulares, registro da conciliação e comunicação de ações sensíveis ao G06 pelo C5.
- **Atores envolvidos:** `EquipeIntervencao` e `FarmaceuticoHospitalar`, em integração com G03 (ficha pré-hospitalar) e G06 (auditoria).
- **Entidades de domínio já representadas:** `ItemEstoque`, `Lote`, `Maleta`, `MovimentacaoEstoque` e `AutorizacaoDispensacao`. O documento de temas também prevê `Farmaceutico`; sua representação e os registros de reposição e conciliação precisam ser complementados no modelo estrutural.

### Premissas adotadas

- A equipe está identificada e vinculada a uma maleta e ao atendimento. G03 é responsável pelo registro clínico; o G05 utiliza as referências recebidas no C4, sem duplicar o prontuário.
- O saldo é controlado por item, lote e maleta. Cada registro de lote com saldo pertence a uma maleta, conforme a proposta do ADR-G05-01.
- A equipe responde pelo consumo informado em campo e o farmacêutico pela autorização da saída de controlados e da reposição. A autorização é anterior à saída; registrar uma autorização não reduz saldo (RN-07 e ADR-G05-02).
- Lote vencido ou suspeito fica indisponível imediatamente, sem zerar sua quantidade física registrada. Adotamos, como hipótese, validade até o fim da data indicada, conforme ADR-G05-03 e CT-G05-03.
- O G06 é responsável pela trilha de auditoria. A indisponibilidade desse módulo não impede a operação local; o evento deve ser reentregue sem duplicação (ADR-G05-04).
- A reposição segue o estoque mínimo e depende de autorização e recebimento físico. A conciliação registra sobras e faltas para análise do farmacêutico, sem ajuste automático (ADR-G05-05 e ADR-G05-06).
- Os dados clínicos são acessados somente por perfis com necessidade de atendimento (RN-11); o G05 utiliza referências e não envia o prontuário completo para auditoria.

### Fora do escopo do grupo

- Prescrever ou indicar conduta clínica (G03).
- Controlar leitos (G04).
- Compilar indicadores gerais ou manter trilha de auditoria própria (G06).
- Implementar APIs, banco de dados ou integração real com sistemas externos. O trabalho é de modelagem e especificação.

Fontes: [Contexto do sistema](../../docs/contexto-do-sistema.md), [Temas dos grupos](../../docs/temas-grupos.md) e [Arquitetura modular](../../docs/arquitetura-modular.md).

## Casos de uso (E3)

- [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md) — Registrar Consumo em Campo.
- [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md) — Dispensar Controlado.
- [UC-G05-03](casos-de-uso/uc-g05-03-solicitar-reposicao-maleta.md) — Solicitar Reposição de Maleta.
- [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md) — Bloquear Item Vencido ou Suspeito.
- [UC-G05-05](casos-de-uso/uc-g05-05-conciliar-estoque-maleta.md) — Conciliar Estoque da Maleta.
- [UC-G05-06](casos-de-uso/uc-g05-06-validar-lote-e-validade.md) — Validar Lote e Validade.

Os UC-G05-01 e UC-G05-02 incluem o UC-G05-06 (`<<include>>`), pois a validação de lote é obrigatória antes de uma nova saída. O UC-G05-02 estende o UC-G05-01 quando o item é controlado. O UC-G05-03 estende o consumo quando o saldo exige reposição, e o UC-G05-04 estende o consumo ou a validação quando há condição sanitária impeditiva (`<<extend>>`). As condições e os pontos de extensão estão nos respectivos casos de uso.

[Diagrama de casos de uso (fonte Draw.io)](diagramas/diagrama-casos-de-uso.drawio) · [Exportação SVG](diagramas/diagrama-casos-de-uso.svg).

## Catálogo de requisitos (E2)

### Requisitos funcionais

| ID | Ator | Requisito funcional | Critério de aceite | Caso de uso |
| --- | --- | --- | --- | --- |
| RF-G05-01 | `EquipeIntervencao` (via G03) | Registrar consumo de itens da maleta em campo com `item_id`, `lote`, `quantidade`, `via`, `horario`, `responsavel_id` e `prontuario_id`. | C4 completo e válido gera um registro de consumo associado a uma única saída; a repetição com vínculo inequívoco retorna a saída existente, sem nova baixa. Dados inválidos não geram saída. | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md) |
| RF-G05-02 | `EquipeIntervencao`, `FarmaceuticoHospitalar` | Controlar saldo de estoque por item, lote e validade na maleta e vincular dispensação a autor e prontuário. | A saída autorizada de 1 unidade em saldo 5 resulta em saldo 4, com lote, maleta, responsável e prontuário identificados; não há saldo negativo nem baixa duplicada. | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md), [UC-G05-06](casos-de-uso/uc-g05-06-validar-lote-e-validade.md) |
| RF-G05-03 | `EquipeIntervencao`, `FarmaceuticoHospitalar` | Validar lote e validade e impedir dispensação ou consumo de item vencido ou travado (RN-07 e RN-08). | Lote vencido, suspeito ou travado não gera saída; lote apto e com saldo suficiente pode seguir para as demais verificações de consumo ou dispensação. | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md), [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md), [UC-G05-06](casos-de-uso/uc-g05-06-validar-lote-e-validade.md) |
| RF-G05-04 | `FarmaceuticoHospitalar` | Exigir e registrar autorização farmacêutica para dispensação de controlado (RN-07). | A saída exige autorização anterior, válida e compatível com item, lote, maleta, prontuário e quantidade. Autorização ausente, rejeitada, revogada ou incompatível impede baixa; aprovação isolada não altera saldo. | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md) |
| RF-G05-05 | `FarmaceuticoHospitalar`, `EquipeIntervencao` (consumo) | Gerar solicitação de reposição após consumo ou redução do saldo e acompanhar sua autorização e recebimento. | Abaixo do mínimo, gera solicitação pela diferença, sem duplicá-la; no mínimo, sinaliza necessidade. Aprovação ou rejeição isolada não altera saldo; entrada só após recebimento válido e autorizado. | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-03](casos-de-uso/uc-g05-03-solicitar-reposicao-maleta.md) |
| RF-G05-06 | `FarmaceuticoHospitalar`, `EquipeIntervencao` | Travar item vencido ou sob suspeita sanitária, registrando motivo, responsável ou origem e horário (RN-08). | Suspeita conhecida torna o lote indisponível imediatamente; vencimento impede uso. Solicitação manual sem motivo e sem suspeita conhecida é negada. A quantidade física registrada e os lotes não afetados são preservados. | [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md) |
| RF-G05-07 | `FarmaceuticoHospitalar` (com apoio da equipe) | Conciliar estoque físico da maleta com consumo registrado e apontar divergências. | Com saldo registrado 3 e contagem física 2, registra falta de 1; com contagem 4, sobra de 1; com contagem 3, diferença zero. A conferência não altera saldo automaticamente. | [UC-G05-05](casos-de-uso/uc-g05-05-conciliar-estoque-maleta.md) |
| RF-G05-08 | `EquipeIntervencao`, `FarmaceuticoHospitalar` (G05 publica para G06) | Publicar eventos sensíveis `CONTROLADO_DISPENSADO`, `ITEM_TRAVADO` e `ESTOQUE_CONCILIADO` (RN-09), conforme C5 e alinhamento com G06. | A ação sensível preserva os campos do C5, incluindo justificativa em exceções. Falha do G06 não desfaz a operação local; reenvio usa o mesmo `evento_id` e horário do fato, sem duplicação. A conciliação depende do mapeamento acordado com G06. | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md), [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md), [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md), [UC-G05-05](casos-de-uso/uc-g05-05-conciliar-estoque-maleta.md) |

### Requisitos não funcionais

| ID | Requisito não funcional (métrica e alvo) | Categoria |
| --- | --- | --- |
| RNF-G05-01 | Registrar e confirmar localmente a baixa de controlado em campo em até 3 s, contados do recebimento dos dados válidos com autorização disponível até a confirmação local. | desempenho |
| RNF-G05-02 | Preservar em 100% dos registros de consumo o vínculo lote → paciente (referência ao prontuário) → profissional responsável, com os campos obrigatórios do C4. | conformidade |
| RNF-G05-03 | Zero dispensações de controlado sem autorização válida registrada anteriormente e compatível com a saída. | segurança |
| RNF-G05-04 | Apresentar alerta em 100% dos lotes aptos com 0 a 30 dias de validade restante; não alertar por proximidade acima de 30 dias, conforme hipótese de validade adotada. | usabilidade |
| RNF-G05-05 | Atender a 100% dos itens aplicáveis de um checklist de dados e registros obrigatórios, a ser validado pelo grupo com base na Portaria SVS/MS 344/1998 e na RDC 22/2014 citadas pelo professor. | conformidade |

Os alvos de desempenho e conformidade são critérios de avaliação, não resultados já comprovados. A interpretação do RNF-G05-01 segue o ADR-G05-02 e o CT-G05-01. A hipótese de validade segue o ADR-G05-03 e o CT-G05-03. As referências normativas do RNF-G05-05 foram mantidas conforme o contexto do professor; sua redação vigente e aplicabilidade exigem revisão humana antes de afirmar conformidade.

## Modelagem (E4 e E5)

- [Diagrama de classes](diagramas/diagrama-classes.pdf) e [dicionário de dados](diagramas/dicionario-dados.md).
- [Máquina de estados do lote](diagramas/maquina-estados-lote.pdf): `Disponivel`, `Vencido`, `Travado` e `Esgotado`.
- [Diagrama de atividades da conciliação](diagramas/atividades-conciliacao-estoque.pdf).

| ID | Diagrama de sequência | Caso de uso principal |
| --- | --- | --- |
| DS-G05-01 | [Registrar consumo](diagramas/sequencia-01-registrar-consumo.pdf) | [UC-G05-01](casos-de-uso/uc-g05-01-registrar-lote-utilizado.md) |
| DS-G05-02 | [Bloquear item](diagramas/sequencia-02-bloquear-item.pdf) | [UC-G05-04](casos-de-uso/uc-g05-04-bloquear-item-vencido.md) |
| DS-G05-03 | [Dispensar controlado](diagramas/sequencia-03-dispensar-controlado.png) | [UC-G05-02](casos-de-uso/uc-g05-02-dispensar-controlado.md) |
| DS-G05-04 | [Solicitar reposição](diagramas/sequencia-04-solicitar-reposicao.png) | [UC-G05-03](casos-de-uso/uc-g05-03-solicitar-reposicao-maleta.md) |
| DS-G05-05 | [Conciliar estoque](diagramas/sequencia-05-conciliar-estoque.png) | [UC-G05-05](casos-de-uso/uc-g05-05-conciliar-estoque-maleta.md) |

O UC-G05-06 não possui sequência própria; a validação é compartilhada pelas sequências de consumo e dispensação. Os diagramas existentes continuam como referência, mas ainda não refletem integralmente os refinamentos dos casos de uso e ADRs. Exceto o diagrama de casos de uso, suas fontes editáveis ainda não estão na pasta do grupo.

## Eventos que o módulo publica para G06

- `CONTROLADO_DISPENSADO`: ação de dispensação de controlado (categoria `DISPENSACAO` proposta para o campo `tipo` do C5).
- `ITEM_TRAVADO`: indisponibilidade por vencimento ou suspeita sanitária, conforme o catálogo mínimo do professor.
- `ESTOQUE_CONCILIADO`: resultado de conciliação previsto pelo grupo, ainda sujeito a acordo com G06.

O contrato C4 mantém os sete campos originais; o C5 mantém `evento_id`, `tipo`, `ator_id`, `papel`, `entidade`, `entidade_id`, `ocorrido_em`, `resultado` e `justificativa` em exceções. A correspondência entre as designações de eventos e o enum de `tipo` do C5, inclusive negativas, erros e vencimento automático, precisa ser confirmada com G06. Não consideramos novos campos ou tipos como aprovados. O detalhamento está no [ADR-G05-04](adr/adr-g05-04-integracao-g03-g06.md).

## Decisões e testes (E6)

### ADRs

| ID | Decisão | Status |
| --- | --- | --- |
| [ADR-G05-01](adr/adr-g05-01-estoque-modelado-por-lote.md) | Estoque é modelado por item, lote e maleta | proposto |
| [ADR-G05-02](adr/adr-g05-02-autorizacao-antes-da-baixa-de-controlado.md) | Baixa de controlado exige autorização registrada e ocorre uma única vez | proposto |
| [ADR-G05-03](adr/adr-g05-03-bloqueio-de-itens.md) | Lote vencido ou suspeito fica imediatamente indisponível | proposto |
| [ADR-G05-04](adr/adr-g05-04-integracao-g03-g06.md) | Integração por C4 e eventos sensíveis C5 com reentrega | proposto |
| [ADR-G05-05](adr/adr-g05-05-reposicao-autorizada.md) | Reposição é solicitada por necessidade e efetivada com autorização | proposto |
| [ADR-G05-06](adr/adr-g05-06-conciliacao-sem-ajuste-automatico.md) | Conciliação registra divergências sem ajuste automático | proposto |

### Casos de teste

| ID | Cenário | Tipo | Resultado obtido |
| --- | --- | --- | --- |
| [CT-G05-01](testes/ct-g05-01-dispensar-controlado-autorizado.md) | Dispensar controlado com autorização e lote válido | funcional | não executado |
| [CT-G05-02](testes/ct-g05-02-bloquear-dispensacao-invalida.md) | Bloquear dispensação de lote vencido, travado ou sem autorização | exceção | não executado |
| [CT-G05-03](testes/ct-g05-03-fronteira-validade-e-alerta.md) | Fronteira de validade e alerta de 30 dias | fronteira | não executado |
| [CT-G05-04](testes/ct-g05-04-conciliacao-divergencia-e-reposicao.md) | Conciliação aponta divergência e consumo gera reposição | funcional | não executado |
| [CT-G05-05](testes/ct-g05-05-travar-item-motivo-obrigatorio.md) | Travar item exige motivo obrigatório | exceção | não executado |

Os cinco testes cobrem documentalmente os oito RFs, incluindo o teste de fronteira CT-G05-03. As associações entre requisitos, casos de uso, classes, sequências e testes estão na [matriz de rastreabilidade](matriz-rastreabilidade.md). Os testes são especificações; não representam execução do sistema.

## Riscos de modelagem conhecidos

- Controlar o estoque apenas pela quantidade total do item, perdendo lote, validade e distribuição por maleta.
- Permitir dispensação sem autorização ou descontar a mesma saída duas vezes entre consumo e dispensação.
- Liberar lote suspeito enquanto se aguarda análise farmacêutica.
- Corrigir automaticamente sobras ou faltas, ocultando a causa da divergência.
- Perder eventos em falhas de comunicação ou duplicá-los durante a reentrega ao G06.

## Estado da entrega

| Artefato | M1 (Aula 18) | M2 (Aula 24) | M3 (Aula 27) |
| --- | --- | --- | --- |
| E1 Visão e escopo | revisado | — | — |
| E2 Catálogo RF/RNF | revisado | — | — |
| E3 Casos de uso | revisado | — | — |
| E4 Classes + dicionário | — | parcial | revisão de coerência e fontes editáveis necessárias |
| E5 Sequência + estados + atividades | — | parcial | revisão de coerência e fontes editáveis necessárias |
| E6 ADRs, matriz e testes | — | revisado | matriz preenchida; ADRs propostos e testes não executados |
| E7 Protótipos + relatório | — | — | concluído |

## Relatório técnico e protótipos(E7)

# 7.1. Protótipos de baixa fidelidade

Os protótipos foram desenvolvidos com base nos requisitos funcionais
e nos casos de uso definidos pelo grupo, com o objetivo de representar
as principais funcionalidades do módulo de controle de estoque de fármacos.

Durante a elaboração dos wireframes, priorizamos a organização das
informações e a interação dos usuários com o sistema, sem aprofundar
aspectos visuais ou detalhes de implementação.

#### Objetivos da prototipação

- Representar as principais funcionalidades do módulo.
- Demonstrar a interação dos usuários com o sistema.
- Facilitar a compreensão dos requisitos e casos de uso.
- Representar as regras de negócio na interface.
- Auxiliar na identificação de possíveis melhorias na modelagem.

#### Arquivos dos protótipos

Os protótipos estão disponíveis na pasta
[`prototipos/`](./prototipos/), juntamente com seus arquivos
editáveis e respectivas exportações.

### 7.2. Relatório Técnico

### Decisões

- **Estoque por item, lote e maleta** (ADR-G05-01): mantivemos o saldo no registro de lote, mas distinguimos o saldo de cada maleta. Isso permite bloquear o lote afetado sem bloquear os demais números de lote do medicamento.
- **Autorização antes da baixa** (ADR-G05-02): se o item for controlado, o fluxo de consumo utiliza a dispensação autorizada para gerar uma única saída. A autorização antecipada não altera o estoque.
- **Bloqueio sanitário** (ADR-G05-03): lote vencido ou suspeito fica indisponível imediatamente, com registro do motivo, responsável ou origem e horário. A quantidade física não é reduzida pelo bloqueio.
- **Integração** (ADR-G05-04): recebemos consumo pelo C4 e comunicamos ações sensíveis pelo C5. Mantemos a operação local quando G06 está indisponível, com reentrega do mesmo evento.
- **Reposição** (ADR-G05-05): usamos o estoque mínimo para gerar a solicitação, mantendo a aprovação pelo farmacêutico e a entrada somente no recebimento.
- **Conciliação** (ADR-G05-06): registramos a diferença entre contagem física e saldo, sem ajuste automático. O farmacêutico analisa a sobra ou falta e, se necessário, autoriza ajuste separado e justificado.

### Dificuldades

- Os requisitos e os casos de uso tinham diferenças de numeração e nomenclatura, especialmente nos RF-G05-06 e RF-G05-07. A matriz foi atualizada a partir do catálogo, das especificações e dos testes revisados.
- Foi necessário separar a autorização farmacêutica da confirmação de consumo, pois os dois fluxos anteriores poderiam reduzir o saldo da mesma saída.
- A regra do dia exato de vencimento não está definida nos documentos do projeto. Mantivemos a hipótese que já estava no CT-G05-03.
- A associação de lotes a várias maletas no diagrama original dificultava identificar os saldos individuais. O refinamento ficou registrado no ADR-G05-01.
- O C4 não possui identificador único de consumo e o catálogo de eventos não corresponde diretamente aos valores de `tipo` do C5. Registramos essas questões nos ADR-G05-02 e ADR-G05-04, sem alterar os contratos unilateralmente.

### Limitações

- Não foi modelada dispensação de controlado em urgência extrema sem farmacêutico; a autorização continua obrigatória.
- O fluxo de sobra e falta está especificado, mas o registro estrutural da conciliação, da reposição e do farmacêutico ainda precisa ser complementado. O procedimento físico de devolução ou descarte de lote não foi definido pelo grupo.
- Os diagramas e o dicionário existentes não incorporam integralmente as revisões textuais, incluindo saldo por maleta, campos C4, autorização prévia e reentrega C5. As fontes editáveis dos diagramas anteriores não foram incluídas nesta revisão.
- A regra do dia de validade, as propostas dos ADRs, o vínculo inequívoco do consumo e o mapeamento C5 precisam ser confirmados. O RNF-G05-05 exige verificação humana das normas citadas.
- Os testes estão especificados, mas não executados; não comprovamos desempenho, integração ou conformidade normativa.

### O que faríamos diferente com mais tempo

Definiríamos primeiro as regras de lote por maleta e de autorização farmacêutica para evitar divergências entre os diagramas e os casos de uso. Também revisaríamos os contratos junto ao G03 e ao G06 antes de fechar os fluxos, especialmente a identificação do consumo e os eventos de auditoria. Com isso, poderíamos conferir a modelagem com os testes e os protótipos desde o início, em vez de alinhar os artefatos apenas na etapa final.

## Como rodar a validação local

Na raiz do repositório:

```bash
python3 scripts/check_entrega.py --grupo grupo-05 --marco M3
```

## Estrutura da pasta

```text
grupo-05-estoque-controlados/
├── README.md
├── matriz-rastreabilidade.md
├── casos-de-uso/
├── diagramas/
├── prototipos/
├── adr/
└── testes/
```
