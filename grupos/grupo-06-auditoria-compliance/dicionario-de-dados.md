# Dicionário de Dados — G06 (Auditoria, Compliance e Indicadores)

> Acompanha [`diagramas/diagrama-classes-dominio.puml`](diagramas/diagrama-classes-dominio.puml)
> ([imagem](diagramas/diagrama-classes-dominio.png)).
> Entidades de outros grupos aparecem **apenas por identificador**
> (`chamado_id` do G1, `prontuario_id` do G3, `entidade_id` de qualquer módulo),
> conforme `requisitos-entrega-av2.md` §6, regra 1.

## Tipos básicos usados

| Tipo | Significado |
| --- | --- |
| Identificador | valor único gerado pelo dono da entidade |
| Referencia | identificador de entidade de outro módulo ou de um ator; não carrega dados do referenciado |
| DataHora | data e hora com fuso; eventos usam o horário do fato |
| Texto, Inteiro, Decimal, Booleano, Data | tipos conceituais, sem definição de tecnologia |

---

## EventoAuditoria `<<imutável>>`

**Significado:** registro de um fato sensível consumado em qualquer módulo do
SAPH-Clin. É a unidade da trilha de auditoria (RN-09).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `evento_id` | Identificador | obrigatório, único | gerado pela origem; base da idempotência |
| `codigo_evento` | CodigoEvento | obrigatório; deve existir no catálogo | fato específico (ex.: `LEITO_NEGADO`) — C5 v1.1 |
| `tipo` | TipoEvento | obrigatório | categoria do C5 |
| `ator_id` | Referencia | obrigatório | quem executou; `Sistema` quando automático |
| `papel` | Papel | obrigatório | papel do ator no momento do fato |
| `entidade` | Texto | obrigatório | nome da entidade afetada (ex.: `Despacho`) |
| `entidade_id` | Referencia | obrigatório | identificador da entidade afetada |
| `chamado_id` | Referencia | 0..1; obrigatório se o código exigir | correlação por chamado — C5 v1.1 |
| `ocorrido_em` | DataHora | obrigatório; até 2 min no futuro | horário do fato; usado em ordenação e indicadores |
| `recebido_em` | DataHora | preenchido pelo G06 | horário de recepção |
| `resultado` | ResultadoEvento | obrigatório | `SUCESSO`, `NEGADO`, `ERRO` |
| `justificativa` | Texto | 0..1; até 500 caracteres; obrigatória se `NEGADO`/`ERRO` ou se o código exigir | motivo administrativo, sem dado clínico |
| `modulo_origem` | Texto | obrigatório | G1 a G6 |
| `versao_contrato` | Texto | obrigatório | `1.1` |
| `sequencia` | Inteiro | único, crescente, atribuído pelo G06 | posição na trilha |
| `hash_anterior` | Texto | atribuído pelo G06 | `hash_evento` do evento de sequência anterior |
| `hash_evento` | Texto | atribuído pelo G06 | resumo do conteúdo + `hash_anterior` (ADR-G06-01) |

**Operações:** `verificarEncadeamento()`. Não existem operações de alteração
ou exclusão.
**Política de retenção:** no mínimo 5 anos a partir de `ocorrido_em` (RNF-G06-03).
**Relacionamentos:** classificado por 1 `CodigoEvento`; pode ser retificado por
0..* `RetificacaoEvento`; é evidência de `AlertaCompliance` e base de
`MedicaoIndicador`; retornado por `ConsultaTrilha`.

## RetificacaoEvento (herda de EventoAuditoria)

**Significado:** evento que corrige outro sem alterá-lo (código `EVENTO_RETIFICADO`).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `motivo` | Texto | obrigatório | por que o original estava errado |

**Relacionamentos:** retifica exatamente 1 `EventoAuditoria`, que permanece intacto.

## CodigoEvento

**Significado:** item do catálogo de eventos mantido pelo G06. Torna o catálogo
extensível sem alterar classes (RNF-G06-09).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `codigo` | Texto | único | ex.: `VIATURA_DESPACHADA` |
| `descricao` | Texto | obrigatório | o fato registrado |
| `modulo_dono` | Texto | obrigatório | único módulo autorizado a publicar o código |
| `exige_justificativa` | Booleano | — | ex.: verdadeiro para `PRIORIDADE_RECLASSIFICADA` |
| `exige_chamado` | Booleano | — | se `chamado_id` é obrigatório |
| `motivo_sensibilidade` | Texto | obrigatório | por que o fato é sensível |

## ConsultaTrilha

**Significado:** registro de cada consulta à trilha, autorizada ou negada
(LGPD art. 37; RF-G06-08). Gera `TRILHA_CONSULTADA`.

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `consulta_id` | Identificador | único | — |
| `solicitante_id` | Referencia | obrigatório | quem consultou |
| `finalidade` | FinalidadeConsulta | obrigatório | base legal da consulta |
| `filtro_chamado_id` / `filtro_ator_id` | Referencia | ao menos um filtro, ou código do evento | — |
| `periodo_inicio` / `periodo_fim` | DataHora | até 30 dias por consulta | — |
| `realizada_em` | DataHora | — | — |
| `total_resultados` | Inteiro | ≥ 0 | — |

**Relacionamentos:** autorizada por 1 `PerfilAcesso`; retorna 0..* eventos;
pode exportar 0..1 `RelatorioConformidade`.

## RelatorioConformidade

**Significado:** recorte da trilha exportado com prova de integridade.

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `relatorio_id` | Identificador | único | — |
| `gerado_em` | DataHora | — | — |
| `hash_relatorio` | Texto | obrigatório | muda se qualquer caractere mudar |
| `integridade_verificada` | Booleano | — | resultado de `verificarEncadeamento()` no intervalo |

**Relacionamentos:** composto por 1 `ConsultaTrilha` (não existe sem ela).

## TermoAssinatura

**Significado:** documento a ser assinado para conduta excepcional ou recusa de
atendimento (definição do projeto, módulo 4; RN-10).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `termo_id` | Identificador | único | referenciado pelo G3 na ficha |
| `tipo` | TipoTermo | obrigatório | `CONDUTA_EXCEPCIONAL`, `RECUSA_ATENDIMENTO` |
| `chamado_id` | Referencia | obrigatório | G1 |
| `prontuario_id` | Referencia | 0..1; obrigatório em recusa | G3 |
| `resumo_conduta` | Texto | obrigatório; sem dado clínico detalhado | — |
| `hash_conteudo` | Texto | fixo após criação | o que foi assinado |
| `estado` | EstadoTermo | `AguardandoAssinaturas`, `Concluido`, `Incompleto` | ver `me-g06-03` |
| `criado_em` / `concluido_em` | DataHora | — | — |

**Operações:** `assinaturasExigidas()` (por tipo, ADR-G06-05), `estaCompleto()`.
**Relacionamentos:** contém 1..* `AssinaturaDigital` (composição).

## AssinaturaDigital `<<imutável>>`

**Significado:** evidência de autoria sobre o `hash_conteudo` de um termo.

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `assinatura_id` | Identificador | único | — |
| `signatario_id` | Referencia | 0..1 | presente para profissionais; ausente para paciente e testemunha |
| `nome_signatario` | Texto | obrigatório | — |
| `papel_signatario` | PapelSignatario | obrigatório | — |
| `nivel` | NivelAssinatura | mínimo definido pelo tipo de termo | — |
| `certificado_ref` | Texto | obrigatório se `QUALIFICADA` | referência ao certificado, sem definir fornecedor |
| `hash_assinado` | Texto | igual ao `hash_conteudo` do termo | — |
| `assinado_em` | DataHora | — | — |

**Relacionamentos:** pertence a 1 `TermoAssinatura`; cada assinatura concluída
gera evento na trilha.

## PerfilAcesso

**Significado:** conjunto de permissões de um papel, com vigência (RN-11).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `perfil_id` | Identificador | único | — |
| `papel` | Papel | obrigatório | — |
| `nome` | Texto | — | — |
| `exige_vinculo_atendimento` | Booleano | — | se o acesso a dado clínico depende de vínculo com o chamado |
| `vigencia_inicio` / `vigencia_fim` | Data | fim opcional | alteração = nova versão com nova vigência |
| `ativo` | Booleano | — | — |

**Restrições:** nenhum perfil reúne `CONSULTAR_TRILHA` e `MANTER_PERFIL`
(ADR-G06-06). **Relacionamentos:** compõe 1..* `Permissao`.

## Permissao

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `recurso` | Texto | obrigatório | ex.: `TRILHA`, `TERMO`, `PERFIL` |
| `acao` | Texto | obrigatório | ex.: `CONSULTAR_TRILHA`, `ASSINAR_CONDUTA`, `REGISTRAR_RECUSA`, `MANTER_PERFIL` |
| `finalidades` | FinalidadeConsulta[*] | vazio quando a ação não exige finalidade | — |

## Indicador (abstrata)

**Significado:** definição de uma medida operacional calculada só com eventos
da trilha (ADR-G06-04).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `indicador_id` | Identificador | único | — |
| `codigo` | Texto | único | ex.: `IND-02` |
| `nome`, `unidade` | Texto | — | ex.: "Tempo chamado→leito", "min" |
| `janela_atualizacao_min` | Inteiro | padrão 15 | RNF-G06-04 |
| `limiar_alerta` | Decimal | 0..1 | sem limiar = indicador informativo |
| `sentido_limiar` | Texto | "acima de" ou "abaixo de" | — |

**Operação abstrata:** `calcular(periodo)`. **Relacionamentos:** produz 0..*
`MedicaoIndicador`.

### IndicadorTempo (herda de Indicador)

| Atributo | Tipo | Descrição |
| --- | --- | --- |
| `codigo_evento_inicio` / `codigo_evento_fim` | Texto | marcos pareados por `chamado_id` |
| `percentil` | Inteiro | padrão 90 |

### IndicadorTaxa (herda de Indicador)

| Atributo | Tipo | Descrição |
| --- | --- | --- |
| `codigo_evento_numerador` / `codigo_evento_denominador` | Texto | eventos contados |
| `fator` | Inteiro | 1 para proporção, 100 para %, 1.000 para "por 1.000" |

## MedicaoIndicador

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `medicao_id` | Identificador | único | — |
| `periodo_inicio` / `periodo_fim` | DataHora | — | janela medida |
| `valor` | Decimal | pode ser indefinido (denominador zero) | — |
| `qtde_eventos_base` | Inteiro | ≥ 0 | — |
| `qtde_casos_incompletos` | Inteiro | ≥ 0 | início sem fim, ou fim antes do início |
| `calculada_em` | DataHora | — | — |

**Relacionamentos:** calculada a partir de 1..* eventos; pode disparar alertas.

## AlertaCompliance

**Significado:** violação ou desvio detectado, com evidências e ciclo de
tratamento (ver `me-g06-01`).

| Atributo | Tipo | Restrições | Descrição |
| --- | --- | --- | --- |
| `alerta_id` | Identificador | único | — |
| `tipo` | TipoAlerta | obrigatório | — |
| `severidade` | Severidade | obrigatório | — |
| `descricao` | Texto | — | — |
| `estado` | EstadoAlerta | `Aberto`, `EmAnalise`, `Escalado`, `Procedente`, `Improcedente`, `Encerrado` | — |
| `gerado_em` | DataHora | — | — |
| `responsavel_id` | Referencia | 0..1; não pode ser ator de evidência | — |
| `parecer` | Texto | obrigatório para encerrar | — |
| `encerrado_em` | DataHora | 0..1 | — |

**Relacionamentos:** evidenciado por 1..* `EventoAuditoria`; disparado por 0..1
`MedicaoIndicador`.

---

## Enumerações

| Enumeração | Valores | Observação |
| --- | --- | --- |
| TipoEvento | `REGULACAO`, `DESPACHO`, `DISPENSACAO`, `RESERVA`, `ACESSO`, `ASSINATURA`, `COMPLIANCE` | os dois últimos acrescentados pelo ADR-G06-03 |
| ResultadoEvento | `SUCESSO`, `NEGADO`, `ERRO` | C5 |
| Papel | `TASI`, `MedicoRegulador`, `EquipeIntervencao`, `FarmaceuticoHospitalar`, `EquipeReceptora`, `Auditor`, `Administrador`, `Sistema` | glossário + `Administrador` (ADR-G06-06) |
| TipoTermo | `CONDUTA_EXCEPCIONAL`, `RECUSA_ATENDIMENTO` | — |
| NivelAssinatura | `QUALIFICADA`, `AVANCADA`, `SIMPLES` | Lei 14.063/2020 (a verificar) |
| PapelSignatario | `MEDICO_REGULADOR`, `PACIENTE`, `RESPONSAVEL_LEGAL`, `TESTEMUNHA` | — |
| FinalidadeConsulta | `AUDITORIA_INTERNA`, `APURACAO_DE_ALERTA`, `REQUISICAO_JUDICIAL`, `FISCALIZACAO_SANITARIA`, `DIREITO_DO_TITULAR` | — |
| TipoAlerta | `DIVERGENCIA_ESTOQUE`, `RESERVA_NEGADA_ACIMA_LIMIAR`, `ACESSO_SEM_VINCULO`, `CLASSIFICACAO_FORA_DO_PRAZO`, `TENTATIVA_ALTERACAO_EVENTO`, `CONFLITO_DE_IDEMPOTENCIA`, `QUEBRA_DE_ENCADEAMENTO` | — |
| Severidade | `BAIXA`, `MEDIA`, `ALTA`, `CRITICA` | — |
| EstadoTermo / EstadoAlerta | estados das máquinas `me-g06-03` e `me-g06-01` | — |
