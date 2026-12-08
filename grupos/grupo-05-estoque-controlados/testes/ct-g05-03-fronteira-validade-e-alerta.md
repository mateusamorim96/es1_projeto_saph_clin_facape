# CT-G05-03 — Fronteira de validade e alerta de 30 dias

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G05-03 |
| **Requisito rastreado** | RF-G05-02, RF-G05-03; RNF-G05-04 |
| **Caso de uso** | UC-G05-01, UC-G05-02, UC-G05-06 |
| **Tipo** | fronteira |
| **Prioridade** | alta |

## Objetivo

Verificar o limite de 30 dias para alerta e a transição para indisponibilidade por vencimento, conforme a hipótese de validade durante o dia inteiro registrada pelo grupo.

## Pré-condições

- Data de referência D = 2026-12-08; maleta `MAL-01` com quatro lotes controlados do mesmo item, inicialmente `Disponivel`, saldo 3 em cada lote e sem suspeita sanitária.
- Para cada tentativa, C4 completo e autorização farmacêutica válida, previamente registrada e compatível com o respectivo lote, prontuário e quantidade de uma unidade. Nas tentativas do dia seguinte, usar nova autorização compatível para isolar o efeito da validade.
- G06 disponível; não há outro impedimento para a dispensação.

## Dados de entrada

| Lote | Validade | Data de teste | Alerta esperado | Baixa esperada |
| --- | --- | --- | --- | --- |
| L-31 | 2027-01-08 (D+31) | D | não | aceita |
| L-30 | 2027-01-07 (D+30) | D | sim | aceita |
| L-01 | 2026-12-09 (D+1) | D | sim | aceita |
| L-00 | 2026-12-08 (D) | D | sim | aceita |
| L-00 | 2026-12-08 (D) | D+1 | vencido, não utilizável | negada |

## Passos

1. Executar a verificação diária de validade em D e consultar alertas por lote.
2. Validar cada lote pelo UC-G05-06 e tentar consumir uma unidade em D pelos UC-G05-01 e UC-G05-02.
3. Consultar o saldo de cada lote depois das tentativas.
4. Avançar a data de referência para D+1, verificar novamente L-00 e tentar nova saída, com autorização compatível.
5. Consultar o estado e saldo de L-00, confirmando que o vencimento impede a nova baixa.

## Resultado esperado

- Em D, L-31 não gera alerta; L-30, L-01 e L-00 geram alerta de validade próxima. O alerta isoladamente não impede baixa válida.
- As quatro saídas em D são aceitas e cada saldo passa de 3 para 2, segundo a hipótese de validade até o fim do dia.
- Em D+1, L-00 é identificado como `Vencido` e fica indisponível; a tentativa retorna `LOTE_VENCIDO`, sem saída adicional e com saldo físico registrado igual a 2.

## Resultado obtido

não executado

## Critério de aceite

Passa, sob a hipótese declarada, se os alertas surgirem a partir de 30 dias inclusive, as quatro saídas de D forem aceitas e a nova saída de L-00 em D+1 for negada sem alterar o saldo. Falha se existir desvio no limite de alerta, bloqueio antecipado ou aceitação após a validade.

## Observações

Referências: UC-G05-06 (FA-01 e FE-02), UC-G05-04 (FA-02), ADR-G05-03, DS-G05-01/03 e máquina de estados do lote. A regra de validade durante o próprio dia é hipótese original do CT-G05-03, ainda sujeita à confirmação do grupo e professor. Não representa validação normativa. Se a hipótese mudar, atualizar este teste, os casos de uso e a máquina de estados em conjunto.
