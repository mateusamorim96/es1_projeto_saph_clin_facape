# ADR-G06-05 — Nível de assinatura definido pelo tipo de termo e pelo papel do signatário

## Status

`aceito` (com verificação normativa pendente pelo grupo, ver "Como verificar")

Data: 2026-12-01
Decisores: integrantes do G06

## Contexto

A definição do projeto exige "assinatura do médico regulador em condutas
excepcionais e recusa de atendimento por parte de pacientes conscientes", e a
RN-10 exige assinatura **e testemunha** na recusa. O médico tem certificado
digital; o paciente e a testemunha, em geral, não. No Brasil, a MP 2.200-2/2001
institui a ICP-Brasil e a Lei 14.063/2020 classifica assinaturas eletrônicas em
simples, avançada e qualificada (esta última com certificado ICP-Brasil).
A redação vigente dessas normas, e de eventual resolução do CFM sobre documentos
médicos eletrônicos, deve ser conferida pelo grupo antes da entrega.

## Decisão

O sistema modela a `AssinaturaDigital` como **evidência** (papel do signatário,
nível, referência do certificado quando houver, hash do conteúdo assinado e
horário) e define o nível mínimo por tipo de termo:
`CONDUTA_EXCEPCIONAL` exige `QUALIFICADA` do `MEDICO_REGULADOR`;
`RECUSA_ATENDIMENTO` exige `PACIENTE` (ou `RESPONSAVEL_LEGAL`) e `TESTEMUNHA`,
nível mínimo `SIMPLES`, coletados no tablet da equipe.

## Alternativas consideradas

| Alternativa | Prós | Contras | Por que foi descartada |
| --- | --- | --- | --- |
| A — Exigir certificado ICP-Brasil de cada signatário | máxima força probatória | paciente e testemunha não têm certificado; a recusa nunca seria registrada | inviável em campo |
| B — Assinatura simples para qualquer signatário, inclusive o médico | uniforme | conduta médica excepcional fica com evidência fraca | risco jurídico |
| C — Registrar só "aceite" num checkbox | rápido | não identifica o signatário; não atende RN-10 | não é assinatura |
| D — **Nível por tipo de termo e papel** (escolhida) | viável em campo e forte onde é possível | dois níveis convivem | — |

## Consequências

**Positivas**

- Recusa registrável em campo, com testemunha obrigatória.
- Conteúdo do termo não muda após a primeira assinatura (hash fixo).

**Negativas / custos**

- Assinatura simples tem menor força probatória; compensada pela testemunha,
  pelo vínculo com o chamado e pelo evento na trilha.
- O sistema não define o fornecedor de certificado nem a tecnologia de captura
  (fora do escopo).

**Impactos em outros grupos**

- **G3:** o UC "Registrar Recusa de Atendimento" consome o UC-G06-03 e guarda o
  `termo_id`.

## Como verificar

- Classe `TermoAssinatura.assinaturasExigidas()` e nota no diagrama de classes.
- Máquina de estados `me-g06-03`.
- CT-G06-09 (conduta com certificado) e CT-G06-10 (recusa sem testemunha).
- **Pendência normativa:** um integrante confere a redação vigente da MP
  2.200-2/2001, da Lei 14.063/2020 e das resoluções do CFM aplicáveis e registra
  o resultado no README antes do PR do M3.
