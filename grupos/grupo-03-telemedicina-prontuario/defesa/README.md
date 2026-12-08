# Materiais da Banca (M4) — G03

> Defesa pública do módulo M2 (Aulas 29–30). Estes materiais não são artefato de CI; existem para
> organizar a apresentação e o bloco de perguntas.

| Material | Para que serve |
| --- | --- |
| [`roteiro-banca.md`](roteiro-banca.md) | Divisão de fala, sequência em 12–15 min, demonstração e frases de segurança |
| [`apresentacao.md`](apresentacao.md) | Slides em Markdown compatível com Marp (16 telas) |
| [`perguntas-respostas.md`](perguntas-respostas.md) | Perguntas prováveis com resposta curta e evidência no repositório |
| [`checklist-banca.md`](checklist-banca.md) | Conferência antes, durante e depois da defesa |

## Narrativa em uma frase

O G03 leva a informação pré-hospitalar do C2 ao C3 com registros versionados, ficha offline, recusa com
três evidências e acesso auditado; os 15 RF e os 8 RNF estão rastreados até casos de teste e as
limitações estão declaradas.

## Como gerar os slides

```bash
npx @marp-team/marp-cli defesa/apresentacao.md --pdf
npx @marp-team/marp-cli defesa/apresentacao.md --html
```

Se o Marp não estiver disponível, o arquivo abre como Markdown e os blocos separados por `---` viram
slides na exportação.
