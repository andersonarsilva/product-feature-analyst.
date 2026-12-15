---
name: rfc-document
metadata:
  author: Anderson Silva (andersonarsilva)
description: Geracao de RFC (Request for Comments) a partir de um TDD ja concluido. Use quando o agente precisar submeter uma proposta tecnica a revisao, com sumario, motivacao, proposta detalhada, alternativas descartadas, impacto em times e sistemas, plano de adocao, questoes abertas e a lista de decisoes arquiteturais que devem virar ADRs.
---

# RFC - Request for Comments

Esta skill e a fonte unica da estrutura do RFC. Ela cobre a Etapa 8 do `AGENTS.md`.

## Regra principal

O RFC e um documento de **proposta submetida a revisao**. Ele existe para que outras pessoas concordem,
discordem ou proponham alternativas antes da implementacao.

Diferenca dos documentos vizinhos:

- PRD: o que e por que, do ponto de vista de produto.
- TDD: como a solucao sera construida.
- RFC: a proposta em discussao, com as alternativas e o impacto em quem nao esta no time.
- ADR: o registro imutavel de uma decisao ja tomada.

Nao gere o RFC antes de zerar a fila de perguntas desta etapa.

## Entrada obrigatoria

- TDD da versao concluido em `v<N>/tdd/tdd.md`.
- PRD de origem e `historico.md` da mesma versao.

Se o TDD nao existir, interrompa e informe que a Etapa 7 precisa ser concluida antes.

## Processo de descoberta

Rode o loop de perguntas da Etapa 3 do `AGENTS.md`, com a classificacao em dois eixos e o registro de
cada pergunta e resposta no `historico.md`.

Temas que normalmente geram perguntas nesta etapa:

- Quem sao os revisores e quem aprova a proposta.
- Prazo de revisao e criterio de aceite da proposta.
- Times e sistemas afetados fora do escopo direto da feature.
- Compatibilidade retroativa e necessidade de migracao de dados ou de clientes.
- Estrategia de adocao: big bang, feature flag, rollout por cliente.
- Quais alternativas ja foram descartadas por decisao previa, e por quem.

Respostas "nao sei" viram premissa explicita na secao `Questoes abertas`, com a classificacao original.
Pergunta sem resposta nao entra no documento: ela volta ao loop antes da escrita.

## Numeracao e caminho do arquivo

`docs/specs/<demanda>_<produto>_<titulo>/v<N>/rfc/rfc-<nnnn>.md`

A numeracao e **por projeto**: cada pasta de demanda em `docs/specs/` tem a sua sequencia, que comeca
em `0001`. A sequencia vale para a demanda inteira, somando todas as versoes (`v1`, `v2`, ...); RFCs de
outras demandas nao entram na conta. Para descobrir o proximo numero, liste
os RFCs da pasta da demanda, por exemplo com
`find docs/specs/<demanda>_<produto>_<titulo> -name 'rfc-[0-9][0-9][0-9][0-9].md'`, pegue o maior prefixo
numerico e some 1, com quatro digitos. Sem RFC anterior na demanda, use `0001`.

Nunca reaproveite um numero ja usado na demanda, mesmo que o RFC correspondente tenha sido rejeitado.

Exemplo: `docs/specs/1453_alma_memoria-da-alma/v1/rfc/rfc-0001.md`

## Estrutura obrigatoria

```markdown
# RFC-<nnnn> - <TITULO DA PROPOSTA EM MAIUSCULAS>

| Campo | Valor |
| ----- | ----- |
| RFC | <nnnn> |
| Autor | <owner do intake> |
| Produto | <produto> |
| Cliente | <cliente> |
| Demanda | <numero> |
| Versao | v<N> |
| Status | Rascunho |
| Revisores | <nomes ou A definir> |
| PRD de origem | `<caminho-do-prd>` |
| TDD de origem | `<caminho-do-tdd>` |
| Data | <YYYY-MM-DD> |

## 1. Sumario

## 2. Motivacao

## 3. Proposta detalhada

## 4. Alternativas consideradas

| Alternativa | Pros | Contras | Por que foi descartada |
| ----------- | ---- | ------- | ---------------------- |

## 5. Impacto

### Times
### Sistemas
### Compatibilidade
### Migracao

## 6. Plano de adocao

## 7. Decisoes que viram ADR

| # | Decisao | Opcao recomendada | Alternativas |
| - | ------- | ----------------- | ------------ |

## 8. Questoes abertas

- **<titulo>** - <descricao> | Impacto: <impacto> | Classificacao: <Bloqueante|Recomendavel> · <Negocio|Tecnica|Operacional>

## 9. Referencias
```

Status validos: `Rascunho`, `Em revisao`, `Aceita`, `Rejeitada`, `Substituida`.
Um RFC recem gerado nasce como `Rascunho`.

A secao 7 e o contrato com a skill `adr-record`. Ela deve consolidar as decisoes candidatas da secao 17
do TDD mais qualquer decisao nova surgida no loop de perguntas desta etapa. Cada linha precisa ser uma
decisao acionavel, com uma opcao recomendada e pelo menos uma alternativa real.

## Qualidade do conteudo

- Escreva para quem nao participou do discovery: o RFC circula fora do time.
- Toda alternativa descartada precisa dizer por que foi descartada, nao apenas que foi.
- Impacto vago nao serve: nomeie times, sistemas e clientes afetados.
- Nao declare a proposta aceita. Quem aceita e o revisor.

## Checklist de qualidade

- [ ] Fila de perguntas zerada antes da escrita.
- [ ] Numero obtido a partir do maior RFC existente na pasta da demanda (`0001` se for o primeiro).
- [ ] Todas as 9 secoes presentes.
- [ ] Secao 4 com o motivo de cada descarte.
- [ ] Secao 7 com decisoes acionaveis, herdadas da secao 17 do TDD.
- [ ] Status `Rascunho` no documento recem gerado.
- [ ] `docs/indice.md` (coluna `Documentos` da secao `Specs`) e `historico.md` atualizados.
