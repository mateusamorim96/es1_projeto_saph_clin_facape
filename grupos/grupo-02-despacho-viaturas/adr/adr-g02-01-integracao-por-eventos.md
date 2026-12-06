# ADR-G02-01 — Integração assíncrona por eventos

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | ADR-G02-01 |
| **Módulo** | G02 — Despacho e Frota de Viaturas |
| **Decisão** | Integração assíncrona por eventos |
| **Status** | aceito |
| **Data** | 2026-11-30 |
| **Decisores** | Tiago Natanael do Vale Rodrigues, João Miguel dos Santos Barros Barbosa, João Borges |

## Contexto

O G2 consome `chamado_classificado` pelo contrato C1 e publica `despacho_ativo`
para G3 e `evento_sensivel` para G6. O atendimento não pode ficar aguardando
resposta de módulos consumidores indisponíveis. A arquitetura modular determina
integração por evento, reentrega em falha e idempotência por `evento_id`
([`docs/arquitetura-modular.md`](../../../docs/arquitetura-modular.md)); o RNF-G02-03
define retentativa em até 5 segundos.

## Decisão

O G2 confirma localmente o despacho e publica C2/C5 de forma assíncrona, mantendo
entregas pendentes para retentativa sem bloquear o fluxo operacional.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| Chamada síncrona a G3 e G6 durante a confirmação | Resposta imediata dos consumidores | Indisponibilidade externa pode impedir ou atrasar o envio da viatura | Viola o princípio de falha previsível e o RNF-G02-03 |
| Operação local sem publicação posterior | Menos dependências no fluxo | Perde a comunicação com prontuário e auditoria | Não cumpre C2, C5 nem RNF-G02-04 |

## Consequências

**Positivas**

- A confirmação operacional não depende da disponibilidade imediata de G3 ou G6.
- Reentrega e idempotência permitem recuperar falhas sem duplicar eventos.

**Negativas / custos**

- O sistema deve identificar entregas pendentes e tentar novamente dentro do limite especificado.
- A consistência entre módulos é eventual; a interface deve distinguir despacho confirmado de entrega ainda pendente.

**Impactos em outros grupos**

- G3 recebe C2 e G6 recebe C5 conforme contratos existentes; não há alteração de contrato.

## Como verificar

CT-G02-09 verifica continuidade local e retentativa; CT-G02-10 verifica evento C5,
idempotência e prazo. As sequências relacionadas são DS-G02-01 e DS-G02-02.
