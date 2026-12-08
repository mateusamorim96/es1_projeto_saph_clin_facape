# UC-G05-03 — Solicitar Reposição de Maleta

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-03 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | FarmaceuticoHospitalar |
| **Atores secundários** | EquipeIntervencao |
| **Objetivo** | Registrar e acompanhar a necessidade de reposição e garantir que a entrada física seja autorizada e rastreável. |
| **Requisitos rastreados** | RF-G05-05 |
| **Prioridade** | essencial |

## Pré-condições

- A maleta e o item possuem cadastro e identificação.
- Existe redução de saldo ou necessidade manual de reposição identificada.
- O farmacêutico possui perfil para autorizar reposição.

## Pós-condições

- **Sucesso:** Solicitação registrada para maleta, item e quantidade; se aprovada e efetivada, a entrada por lote é registrada.
- **Falha:** Nenhuma entrada é registrada sem aprovação e entrega física válida; consumo anterior permanece preservado.

## Fluxo principal

1. O sistema identifica a necessidade de reposição após redução do saldo da maleta.
2. O sistema consulta o saldo utilizável do item, considerando os lotes disponíveis.
3. O sistema compara o saldo com o estoque mínimo configurado.
4. O sistema calcula a quantidade necessária para recompor o saldo ao mínimo configurado.
5. O sistema verifica se existe solicitação aberta para a mesma necessidade.
6. O sistema registra a solicitação de reposição com maleta, item, quantidade e origem da necessidade.
7. O sistema disponibiliza a solicitação ao farmacêutico hospitalar.
8. O farmacêutico analisa a solicitação e registra a aprovação, a quantidade autorizada e o responsável.
9. O farmacêutico confirma o recebimento físico dos itens e identifica lote e validade.
10. O sistema verifica os dados do lote recebido e impede sua disponibilização quando vencido ou suspeito.
11. O sistema registra `MovimentacaoEstoque` de entrada no lote da maleta pela quantidade recebida e aprovada.
12. O sistema atualiza a situação da solicitação e confirma a reposição efetivada.

## Fluxos alternativos

### FA-01 — Sem necessidade de reposição

- **Condição:** No passo 3, saldo utilizável superior ao estoque mínimo e sem solicitação manual.
- **Passos:**
  1. O sistema informa que não há reposição automática necessária.
- **Reconvergência / estado final:** Encerra sem criar solicitação.

### FA-02 — Solicitação manual

- **Condição:** O farmacêutico identifica necessidade por consumo, redução ou conciliação.
- **Passos:**
  1. O farmacêutico informa maleta, item, quantidade positiva e justificativa.
  2. O sistema verifica o saldo e identifica a necessidade manual.
- **Reconvergência / estado final:** Retorna ao passo 5.

### FA-03 — Saldo igual ao mínimo

- **Condição:** No passo 3, o saldo é igual ao mínimo.
- **Passos:**
  1. O sistema sinaliza o limite atingido.
  2. O sistema mantém o alerta e permite que o farmacêutico informe quantidade positiva de reposição; não cria solicitação de quantidade zero.
- **Reconvergência / estado final:** Retorna ao passo 5 com quantidade positiva definida; sem quantidade, permanece apenas a sinalização.

### FA-04 — Solicitação aberta

- **Condição:** No passo 5, já existe solicitação para a mesma necessidade.
- **Passos:**
  1. O sistema apresenta a solicitação existente.
  2. O farmacêutico revisa a quantidade ainda necessária, sem duplicar a demanda.
- **Reconvergência / estado final:** Retorna ao passo 7.

### FA-05 — Solicitação registrada, entrega futura

- **Condição:** Após o passo 7 ou 8, ainda não há aprovação ou entrega física.
- **Passos:**
  1. O sistema mantém a situação da solicitação para acompanhamento.
- **Reconvergência / estado final:** Encerra a etapa atual; retoma no passo 8 ou 9 conforme a situação.

### FA-06 — Reposição rejeitada

- **Condição:** O farmacêutico não autoriza a solicitação.
- **Passos:**
  1. O farmacêutico registra o motivo da rejeição.
  2. O sistema atualiza a situação da solicitação.
- **Reconvergência / estado final:** Sem entrada de estoque.

## Fluxos de exceção

### FE-01 — Maleta ou item inexistente

- **Condição:** A identificação informada não corresponde a cadastro válido.
- **Passos:**
  1. O sistema informa a inconsistência.
  2. O sistema impede a criação ou efetivação da solicitação incorreta.
- **Estado final:** Nenhuma entrada ou solicitação inválida.

### FE-02 — Dados insuficientes

- **Condição:** Faltam identificação, quantidade positiva ou dados do lote na entrega.
- **Passos:**
  1. O sistema aponta os dados ausentes.
  2. O sistema mantém o registro válido existente e impede a etapa incompleta.
- **Estado final:** Não ocorre entrada irregular.

### FE-03 — Entrega irregular

- **Condição:** Lote recebido vencido, sob suspeita ou quantidade superior à aprovada.
- **Passos:**
  1. O sistema impede a disponibilização da entrega irregular.
  2. O farmacêutico registra a ocorrência e trata o lote identificado conforme UC-G05-04 quando aplicável.
- **Estado final:** Sem entrada disponível indevida; solicitação mantém situação para análise.

### FE-04 — Perfil sem permissão

- **Condição:** O ator não possui perfil ou necessidade de acesso à informação solicitada.
- **Passos:**
  1. O sistema nega a operação.
  2. O sistema registra a tentativa sensível, sem expor dados clínicos desnecessários.
- **Estado final:** Nenhuma movimentação ou alteração de domínio é realizada.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RF-G05-05 | Passos 1 a 7 — gerar solicitação após consumo ou redução do saldo. |
| Regra derivada — ADR-G05-05 | Saldo utilizável ≤ estoque mínimo sinaliza necessidade; quantidade positiva obrigatória. |
| Glossário-base — Reposição | Reposição autorizada pelo farmacêutico antes da entrada. |
| RN-08 | Passo 10 — lote irregular não fica disponível. |

## Relacionamentos

- `<<extend>>` UC-G05-01 — extensão após a baixa quando o saldo atinge ou fica abaixo do mínimo.
- UC-G05-05 pode originar solicitação manual após análise farmacêutica; não implica ajuste automático de divergência.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Maleta / ItemEstoque / Lote | Identificadores, `estoqueMinimo`, saldo utilizável, validade, status | G05 |
| Solicitação de reposição (registro de domínio a modelar) | Identificador, maleta, item, quantidade solicitada/aprovada/recebida, origem, status, responsável, justificativa e horários | G05 |
| MovimentacaoEstoque | Tipo entrada, lote, maleta, quantidade, data/hora, responsável e referência à solicitação | G05 |

## Critérios de aceite

- [ ] Saldo acima do mínimo não gera solicitação automática.
- [ ] Saldo no mínimo sinaliza necessidade; abaixo do mínimo é calculada quantidade positiva.
- [ ] A mesma necessidade não cria solicitações abertas duplicadas.
- [ ] A solicitação é disponibilizada ao farmacêutico.
- [ ] Nenhuma entrada é efetivada sem aprovação e recebimento identificado.
- [ ] Recebimento de lote vencido ou suspeito não aumenta saldo utilizável.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-05 | Maleta, ItemEstoque, Lote, MovimentacaoEstoque | DS-G05-04 | CT-G05-04 |

## Observações de consistência

O limite e a recomposição ao mínimo são propostas de detalhamento da regra já existente. O CT-G05-04 deve explicitar o estoque mínimo (por exemplo, 5 para saldo após consumo de 3) para que a reposição esperada de 2 unidades seja verificável. O registro de solicitação precisa ser incorporado ao diagrama de classes e ao dicionário.
