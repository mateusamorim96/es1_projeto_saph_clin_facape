# UC-G06-04 — Calcular Indicadores Operacionais

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-04 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | Relógio do sistema (disparo a cada 15 min) |
| **Atores secundários** | Auditor (consulta o painel de indicadores) |
| **Objetivo** | Medir a qualidade do serviço a partir dos eventos da trilha, de forma reproduzível, e sinalizar desvios |
| **Requisitos rastreados** | RF-G06-13, RF-G06-14, RF-G06-18 (e, via extensão, RF-G06-15) |
| **Prioridade** | essencial |

## Pré-condições

- Indicadores ativos cadastrados (README, seção "Indicadores").
- Eventos de marco recebidos dos módulos de origem (catálogo estendido,
  ADR-G06-04).

## Pós-condições

- **Sucesso:** uma `MedicaoIndicador` por indicador ativo para a janela, com
  valor, quantidade de eventos de base e quantidade de casos incompletos.
- **Falha:** a medição da janela é registrada como "indefinida" com o motivo;
  a janela seguinte recalcula.

## Fluxo principal

1. O relógio do sistema dispara a janela de cálculo.
2. O sistema seleciona os indicadores ativos.
3. Para cada indicador, o sistema obtém da trilha os eventos dos códigos
   definidos no indicador, dentro do período de referência.
4. Para `IndicadorTempo`, o sistema pareia o evento de início e o de fim pelo
   `chamado_id`, usando `ocorrido_em` (horário do fato), e calcula o percentil
   definido (P90).
5. Para `IndicadorTaxa`, o sistema calcula numerador ÷ denominador × fator.
6. O sistema registra a `MedicaoIndicador`.
7. O sistema compara o valor com o `limiar_alerta`; se não cruzar, segue para o
   próximo indicador.
8. O sistema atualiza o painel de indicadores (WF-G06-02).

## Fluxos alternativos

### FA-01 — Indicador cruza o limiar

- **Condição:** no passo 7, o valor cruza o limiar no sentido definido.
- **Passos:** 1. O sistema executa **UC-G06-08 Emitir Alerta de Compliance**
  (`<<extend>>`) com a `medicao_id` como evidência.
- **Reconvergência:** retorna ao passo 3 para o próximo indicador.

### FA-02 — Classificação fora do prazo (RN-01)

- **Condição:** no passo 4 do indicador "Classificação acima de 4 min",
  algum chamado tem `CHAMADO_CLASSIFICADO` mais de 4 min após `CHAMADO_ABERTO`,
  ou não tem classificação 4 min após a abertura.
- **Passos:** 1. O sistema emite um alerta `CLASSIFICACAO_FORA_DO_PRAZO` por
  chamado (UC-G06-08).
- **Reconvergência:** retorna ao passo 6.

### FA-03 — Auditor consulta a base de um indicador

- **Condição:** o auditor solicita os eventos que compõem uma medição.
- **Passos:** 1. O sistema executa UC-G06-02 com os filtros da medição.
- **Reconvergência:** encerra.

## Fluxos de exceção

### FE-01 — Caso incompleto

- **Condição:** no passo 4, existe evento de início sem evento de fim (ex.:
  paciente ainda não ocupou leito).
- **Passos:** 1. O caso é contado em `qtde_casos_incompletos` e não entra no
  percentil. 2. Na janela seguinte é reavaliado.
- **Estado final:** medição válida com a indicação de casos incompletos.

### FE-02 — Evento de fim anterior ao de início

- **Condição:** `ocorrido_em` do fim é menor que o do início (erro de relógio
  na origem).
- **Passos:** 1. O caso é excluído do cálculo e contado como incompleto.
  2. O sistema emite alerta de severidade BAIXA para correção na origem por
  retificação (UC-G06-01, FA-02).
- **Estado final:** medição preservada sem o caso inconsistente.

### FE-03 — Denominador zero

- **Condição:** no passo 5, o denominador é zero (ex.: nenhuma reserva no período).
- **Passos:** 1. O valor é registrado como indefinido e não gera alerta.
- **Estado final:** medição "indefinida".

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-12 | passo 4 — o indicador principal mede chamado → leito ocupado |
| RN-01 | FA-02 — classificação em até 4 min |
| Ordem pelo horário do fato (`arquitetura-modular.md` §6) | passo 4 |

## Relacionamentos

- `<<extend>>` por **UC-G06-08 Emitir Alerta de Compliance** — opcional,
  quando a medição cruza o limiar (FA-01, FA-02).

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| Indicador (`IndicadorTempo`, `IndicadorTaxa`) | definição e limiar | este módulo |
| MedicaoIndicador | valor e bases | este módulo |
| EventoAuditoria | `codigo_evento`, `chamado_id`, `ocorrido_em` | trilha |

## Critérios de aceite

- [ ] Indicador recalculado com no máximo 15 min de defasagem (RNF-G06-04).
- [ ] A mesma janela, recalculada, produz o mesmo valor (reprodutibilidade).
- [ ] Casos incompletos são contados e exibidos, nunca descartados em silêncio.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-13 | `IndicadorTempo`, `MedicaoIndicador` | DS-G06-06 | CT-G06-11 |
| RF-G06-14 | `IndicadorTaxa`, `MedicaoIndicador` | DS-G06-06 | CT-G06-12 |
| RF-G06-18 | `IndicadorTempo`, `AlertaCompliance` | DS-G06-06 | CT-G06-15 |
