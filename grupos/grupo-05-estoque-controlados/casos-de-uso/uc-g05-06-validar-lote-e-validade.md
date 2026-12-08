# UC-G05-06 — Validar Lote e Validade

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G05-06 |
| **Módulo** | G05 — Estoque de Fármacos Controlados |
| **Ator primário** | EquipeIntervencao ou FarmaceuticoHospitalar (por meio do caso de uso solicitante) |
| **Atores secundários** | G05 — comportamento incluído; G06 por intermédio do UC-G05-04 |
| **Objetivo** | Verificar se o lote identificado está sanitariamente apto a uma nova saída na maleta. |
| **Requisitos rastreados** | RF-G05-02, RF-G05-03 |
| **Prioridade** | essencial |

## Pré-condições

- O caso de uso solicitante fornece maleta, item e identificação do lote.
- Existe uma data de referência para a verificação.

## Pós-condições

- **Sucesso:** A validação retorna lote identificado, validade, situação sanitária, saldo disponível e indicação de aptidão; alerta de vencimento é indicado quando aplicável.
- **Falha:** A validação retorna motivo impeditivo; não cria saída nem altera quantidade.

## Fluxo principal

1. O sistema recebe os identificadores de maleta, item e lote do caso solicitante.
2. O sistema localiza o lote correspondente na maleta.
3. O sistema consulta a data de validade e o estado sanitário.
4. O sistema compara a data de referência com a data de validade.
5. O sistema verifica se existe suspeita sanitária ou travamento registrado.
6. O sistema consulta a quantidade disponível.
7. O sistema verifica se há alerta de vencimento de 30 dias.
8. O sistema retorna a situação válida, saldo e eventual alerta ao caso solicitante.

## Fluxos alternativos

### FA-01 — Validade próxima

- **Condição:** A diferença entre data de validade e data de referência está entre 0 e 30 dias inclusive, pela regra assumida do CT-G05-03.
- **Passos:**
  1. O sistema indica o alerta de vencimento.
- **Reconvergência / estado final:** Retorna ao passo 8 se não houver outra condição impeditiva.

### FA-02 — Lote com saldo zero

- **Condição:** O saldo disponível é zero.
- **Passos:**
  1. O sistema retorna indisponibilidade por esgotamento.
- **Reconvergência / estado final:** A saída é impedida; o caso solicitante decide a próxima ação.

## Fluxos de exceção

### FE-01 — Lote não localizado

- **Condição:** O lote não corresponde ao item e à maleta informados.
- **Passos:**
  1. O sistema retorna `LOTE_INEXISTENTE` ao solicitante.
- **Estado final:** Validação negada, sem saída.

### FE-02 — Lote vencido

- **Condição:** A data de referência é posterior à data de validade, conforme hipótese documentada.
- **Passos:**
  1. O sistema retorna `LOTE_VENCIDO`.
  2. O sistema aciona UC-G05-04 se a indisponibilidade ainda não estiver registrada.
- **Estado final:** Validação negada; lote não utilizável.

### FE-03 — Lote travado ou suspeito

- **Condição:** Existe condição sanitária impeditiva.
- **Passos:**
  1. O sistema retorna `LOTE_TRAVADO`.
  2. O sistema aciona UC-G05-04 se a suspeita ainda não estiver registrada.
- **Estado final:** Validação negada; lote não utilizável.

### FE-04 — Validade ausente ou inconsistente

- **Condição:** A data de validade não pode ser determinada com segurança.
- **Passos:**
  1. O sistema retorna a inconsistência para análise farmacêutica.
- **Estado final:** Validação negada; nenhum consumo ou dispensação é confirmado.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-07 | A validação do lote é obrigatória antes da dispensação de controlado. |
| RN-08 | Lote vencido ou suspeito não é utilizável. |
| RNF-G05-04 | Alerta de vencimento com antecedência de 30 dias. |
| Regra assumida — CT-G05-03 | Lote válido durante o dia da validade, se não houver outro impedimento; confirmação pelo grupo/professor ainda necessária. |

## Relacionamentos

- É incluído por UC-G05-01 e UC-G05-02 (`<<include>>`), pois ambos exigem verificação sanitária.
- Recebe `<<extend>>` de UC-G05-04 quando encontra vencimento ou suspeita ainda não registrada.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Maleta / ItemEstoque | Identificadores e vínculo do lote | G05 |
| Lote | Número, validade, saldo, status e motivo de bloqueio quando existente | G05 |
| Resultado da validação | Aptidão, motivo impeditivo, saldo e alerta | G05 |

## Critérios de aceite

- [ ] Lote válido e disponível retorna aptidão, sem efetuar baixa.
- [ ] Lote vencido ou travado retorna negativa.
- [ ] Lote sem saldo não autoriza saída.
- [ ] Com data de referência D, lotes D+31 não alertam; D+30, D+1 e D alertam pela hipótese adotada.
- [ ] Lote com validade D é impedido em D+1, conforme CT-G05-03; a hipótese não constitui validação normativa.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G05-02 | Lote, Maleta, ItemEstoque | DS-G05-01, DS-G05-03 | CT-G05-03 |
| RF-G05-03 | Lote, ItemEstoque | DS-G05-01, DS-G05-02, DS-G05-03 | CT-G05-02, CT-G05-03 |

## Observações de consistência

O UC não possui sequência independente: seu comportamento deve aparecer nos diagramas dos casos que o incluem. A regra de alerta também se aplica à verificação periódica de validade prevista em CT-G05-03. O dia exato de vencimento é hipótese de modelagem, não interpretação jurídica ou sanitária confirmada.
