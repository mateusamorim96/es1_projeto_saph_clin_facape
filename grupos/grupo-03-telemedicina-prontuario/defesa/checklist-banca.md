# Checklist da Banca (M4) — G03

> Use antes, durante e depois da defesa. Itens de código entre crases são comandos; o resto é conferência.
> Referências: [`roteiro-banca.md`](roteiro-banca.md), [`apresentacao.md`](apresentacao.md),
> [`perguntas-respostas.md`](perguntas-respostas.md).

## 1. Uma semana antes

- [ ] PR do M3 mesclado ou green, sem conflito com a base.
- [ ] Branch da entrega atualizada com a base e sem arquivo fora de `grupos/grupo-03-telemedicina-prontuario/`.
- [ ] Validador local aprovado nos três marcos:
      `python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M1`
      `python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M2`
      `python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --marco M3`
- [ ] Escopo conferido contra a base: `python3 scripts/check_entrega.py --grupo grupo-03-telemedicina-prontuario --base origin/main --marco M3`
- [ ] Cada integrante tem commits reais no PR e sabe apontar os próprios arquivos.
- [ ] PDF da apresentação gerado a partir de `apresentacao.md` (Marp) e conferido em tela cheia.
- [ ] Wireframes exportados e legíveis em projetor: `prototipos/wf-g03-01` a `wf-g03-04` (`.png`).
- [ ] Nenhum arquivo temporário, `__pycache__`, `.DS_Store` ou export sem fonte no repositório.

## 2. Na véspera

- [ ] Ensaio cronometrado em 12 a 15 minutos, com a divisão do [`roteiro-banca.md`](roteiro-banca.md).
- [ ] Ensaio do bloco de perguntas: cada integrante responde duas perguntas de [`perguntas-respostas.md`](perguntas-respostas.md).
- [ ] Abas do navegador abertas na ordem do roteiro:
      README · matriz · diagramas · prototipos · testes · ADR.
- [ ] Repositório clonado na máquina da apresentação, sem depender de rede do evento.
- [ ] PDF da apresentação também no pendrive ou na nuvem, como reserva.
- [ ] Cronômetro e aviso de tempo combinados (por exemplo, 3 min, 7 min e 11 min).

## 3. No dia

- [ ] Chegar com 15 minutos de antecedência e testar projetor, resolução e áudio.
- [ ] Confirmar que o README abre na seção "Estado da entrega".
- [ ] Confirmar que os PNG dos wireframes abrem em tela cheia sem perda de legibilidade.
- [ ] Deixar aberto o `matriz-rastreabilidade.md` no exemplo RF-G03-10.
- [ ] Celular no silencioso; notificações do notebook desligadas.

## 4. Durante

- [ ] Cada integrante fala apenas o próprio bloco e passa a palavra de forma explícita.
- [ ] Toda afirmação numérica vem com "medido" ou "alvo de implementação".
- [ ] Toda mudança de contrato vem com o ADR e o grupo dono.
- [ ] Toda pergunta aberta é devolvida com a questão registrada (Q1 a Q5) e o plano.
- [ ] Se o tempo apertar, cortar a demonstração do repositório, nunca a declaração de limitações.
- [ ] Terminar com o encerramento de 30 s do roteiro.

## 5. Plano de contingência

| Situação | Ação |
| --- | --- |
| Projetor não reconhece o notebook | Usar o PDF no pendrive; a apresentação não depende de internet. |
| Repositório não abre | Mostrar o PDF e os wireframes exportados; declarar que as fontes estão no PR. |
| Pergunta sobre item aberto | Responder com a questão registrada e o plano, sem inventar contrato. |
| Integrante ausente | O bloco é coberto pelo integrante seguinte; o ausente justifica na avaliação. |
| Tempo estourado | Encerrar no bloco 3 e passar direto para as perguntas. |

## 6. Depois

- [ ] Registrar as perguntas feitas pela banca e as respostas dadas.
- [ ] Abrir issue ou ADR para cada correção pedida pelo professor.
- [ ] Atualizar o README se a banca apontar divergência de estado.
- [ ] Confirmar que o repositório ficou no estado apresentado (sem alteração não commitada).
