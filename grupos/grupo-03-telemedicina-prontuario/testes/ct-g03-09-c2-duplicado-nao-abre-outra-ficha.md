# CT-G03-09 — C2 duplicado não abre uma segunda ficha

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | CT-G03-09 |
| **Requisito rastreado** | RF-G03-03 |
| **Caso de uso** | UC-G03-02 |
| **Tipo** | fronteira (duplicidade) |
| **Prioridade** | alta |

## Objetivo

Garante que a abertura da ficha é idempotente por `despacho_id`: reenviar o mesmo C2 não cria outra ficha
nem apaga os registros já feitos.

## Pré-condições

- Despacho `D1` ativo, com `chamado_id = C1` e `equipe_id = EQ-07`.
- A ficha `F1` já foi aberta pelo primeiro C2 e tem um `RegistroSinaisVitais`.

## Dados de entrada

| Campo | Valor |
| --- | --- |
| `despacho_id` | `D1` (duas entregas do mesmo contrato) |
| `chamado_id` | `C1` |
| ficha existente | `F1` |

## Passos

1. Entrega o C2 de `D1` uma segunda vez.
2. Consulta as fichas existentes para o chamado.
3. Compara a ficha encontrada com `F1` e verifica os registros.
4. Altera o estado do despacho e entrega o C2 mais uma vez, com o mesmo identificador.

## Resultado esperado

- Existe exatamente uma ficha para `D1`, e ela é `F1`.
- O segundo C2 não cria ficha nova nem reinicia o estado da ficha.
- O `RegistroSinaisVitais` original permanece intacto.

## Resultado obtido

Passou — verificação sobre a modelagem em 2026-12-06. Evidências: ME-G03-01, transição inicial com a
guarda "`despacho_id` ainda sem ficha"; dicionário de dados, seção 2.1 (`despacho_id` único e invariante
"um despacho não gera duas fichas"); DS-G03-04, ramo de abertura idempotente.

## Critério de aceite

Passa se há uma única ficha por `despacho_id` e nenhum registro é perdido no reenvio. Falha se o segundo
C2 criar outra ficha ou reiniciar o estado.

## Observações

Cobre a duplicidade do contrato C2. A idempotência de registro clínico é tratada no CT-G03-04.
