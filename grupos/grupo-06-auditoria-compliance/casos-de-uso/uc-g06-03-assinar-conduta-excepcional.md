# UC-G06-03 — Assinar Conduta Excepcional ou Termo de Recusa

## Identificação

| Campo | Valor |
| --- | --- |
| **ID** | UC-G06-03 |
| **Módulo** | G06 — Auditoria, Compliance e Indicadores |
| **Ator primário** | MedicoRegulador (conduta excepcional) · EquipeIntervencao (termo de recusa) |
| **Atores secundários** | Paciente consciente ou responsável legal, testemunha (signatários, sem acesso ao sistema); G3 (referencia o `termo_id` na ficha) |
| **Objetivo** | Produzir evidência de autoria, íntegra e vinculada ao chamado, para condutas fora do protocolo e para recusas de atendimento |
| **Requisitos rastreados** | RF-G06-11, RF-G06-12 (e, via inclusão, RF-G06-10) |
| **Prioridade** | essencial |

## Pré-condições

- Chamado existente (`chamado_id` do G1).
- Para recusa: atendimento em campo ativo e ficha pré-hospitalar aberta no G3
  (`prontuario_id`), conforme UC "Registrar Recusa de Atendimento" do G3.

## Pós-condições

- **Sucesso:** `TermoAssinatura` em estado `Concluido`, com todas as
  `AssinaturaDigital` exigidas; evento `ASSINATURA_REGISTRADA` (conduta) ou
  `RECUSA_ASSINADA` (recusa) anexado à trilha.
- **Falha:** termo em `AguardandoAssinaturas` ou `Incompleto`, com o motivo
  registrado em evento de resultado `NEGADO` ou `ERRO`.

## Fluxo principal (conduta excepcional)

1. O médico regulador solicita a abertura de um termo de conduta excepcional
   para um chamado e descreve a conduta em resumo, sem dados clínicos
   detalhados (ADR-G06-02).
2. O sistema **verifica o perfil de acesso** do médico para `ASSINAR_CONDUTA`
   (UC-G06-07, `<<include>>`).
3. O sistema cria o `TermoAssinatura` (tipo `CONDUTA_EXCEPCIONAL`, estado
   `AguardandoAssinaturas`) e calcula o `hash_conteudo`.
4. O sistema informa as assinaturas exigidas: uma, do `MEDICO_REGULADOR`, nível
   `QUALIFICADA` (ADR-G06-05).
5. O médico regulador assina com seu certificado digital.
6. O sistema valida o certificado (vigência e titularidade) e registra a
   `AssinaturaDigital` sobre o `hash_conteudo`.
7. O sistema verifica que o termo está completo e altera o estado para
   `Concluido`.
8. O sistema anexa o evento `ASSINATURA_REGISTRADA` (com `termo_id` e
   `chamado_id`) à trilha e confirma ao médico.

## Fluxos alternativos

### FA-01 — Termo de recusa de atendimento

- **Condição:** paciente consciente recusa atendimento ou remoção; o termo é
  aberto pela equipe de intervenção (RN-10).
- **Passos:**
  1. A equipe abre termo do tipo `RECUSA_ATENDIMENTO` com `chamado_id` e
     `prontuario_id`.
  2. O sistema informa as assinaturas exigidas: `PACIENTE` (ou
     `RESPONSAVEL_LEGAL`) e `TESTEMUNHA`, nível mínimo `SIMPLES`.
  3. A equipe coleta a assinatura do paciente; o sistema registra e mantém o
     termo em `AguardandoAssinaturas`.
  4. A equipe coleta a assinatura da testemunha; o sistema registra.
  5. O sistema conclui o termo e anexa `RECUSA_ASSINADA`.
- **Reconvergência:** encerra no passo 8 (com o evento `RECUSA_ASSINADA`).

### FA-02 — Paciente impossibilitado de assinar fisicamente

- **Condição:** paciente consciente, mas sem condição de assinar (ex.: lesão nas
  mãos).
- **Passos:** 1. A equipe registra a recusa verbal com assinatura do
  `RESPONSAVEL_LEGAL` presente ou de uma segunda testemunha, com justificativa.
- **Reconvergência:** retorna ao passo 4 do FA-01.

## Fluxos de exceção

### FE-01 — Certificado inválido ou expirado

- **Condição:** no passo 6, o certificado está vencido, revogado ou não pertence
  ao médico.
- **Passos:** 1. O sistema recusa a assinatura. 2. O sistema anexa
  `ASSINATURA_REGISTRADA` com resultado `ERRO` e motivo.
- **Estado final:** termo permanece em `AguardandoAssinaturas`.

### FE-02 — Recusa sem testemunha

- **Condição:** no FA-01, a equipe tenta encerrar o termo sem a assinatura da
  testemunha.
- **Passos:** 1. O sistema bloqueia a conclusão (RF-G06-12). 2. Se a equipe
  confirma o encerramento, o sistema exige justificativa, muda o termo para
  `Incompleto` e anexa `RECUSA_ASSINADA` com resultado `NEGADO`.
- **Estado final:** termo `Incompleto`, preservado como evidência da tentativa.

### FE-03 — Perfil sem permissão

- **Condição:** no passo 2, o usuário não tem a permissão exigida.
- **Passos:** 1. O sistema nega a abertura do termo e registra o evento com
  resultado `NEGADO`.
- **Estado final:** nenhum termo criado.

## Regras de negócio aplicadas

| Regra | Aplicação neste caso de uso |
| --- | --- |
| RN-10 | FA-01 e FE-02 — recusa exige assinatura e testemunha |
| RN-09 | passo 8 — assinatura gera evento imutável |
| RN-11 | passo 1 — resumo sem conteúdo clínico detalhado |
| MP 2.200-2/2001 e Lei 14.063/2020 | passo 4 — níveis de assinatura (ADR-G06-05; redação a verificar) |

## Relacionamentos

- `<<include>>` **UC-G06-07 Verificar Perfil de Acesso** — obrigatório porque
  somente o médico regulador assina conduta excepcional e somente a equipe
  vinculada ao chamado abre termo de recusa.
- Relação com o G3: o UC "Registrar Recusa de Atendimento" do G3 consome este
  caso de uso e guarda apenas o `termo_id` na ficha.

## Dados manipulados

| Entidade | Dado | Origem |
| --- | --- | --- |
| TermoAssinatura | `tipo`, `resumo_conduta`, `hash_conteudo`, `estado` | este módulo |
| AssinaturaDigital | `papel_signatario`, `nivel`, `certificado_ref`, `hash_assinado` | este módulo |
| Chamado | `chamado_id` | G1 (referência) |
| Prontuario | `prontuario_id` | G3 (referência) |

## Critérios de aceite

- [ ] Termo de recusa sem testemunha nunca chega a `Concluido`.
- [ ] Conduta excepcional só é concluída com assinatura qualificada do médico regulador.
- [ ] Alteração do resumo após a primeira assinatura é impossível (hash fixo).
- [ ] Cada termo concluído gera exatamente um evento na trilha.

## Rastreabilidade

| RF | Classe | Sequência | Teste |
| --- | --- | --- | --- |
| RF-G06-11 | `TermoAssinatura`, `AssinaturaDigital` | DS-G06-04 | CT-G06-09 |
| RF-G06-12 | `TermoAssinatura`, `AssinaturaDigital` | DS-G06-04 | CT-G06-10 |
