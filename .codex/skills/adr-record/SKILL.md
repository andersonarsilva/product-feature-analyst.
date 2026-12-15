---
name: adr-record
metadata:
  author: Anderson Silva (andersonarsilva)
description: Geracao de ADRs (Architecture Decision Records) a partir das decisoes identificadas em um RFC ou TDD. Use quando o agente precisar registrar decisoes arquiteturais tomadas, uma por arquivo, no formato Nygard/MADR, com contexto, criterios, opcoes consideradas, decisao, justificativa, consequencias e links para PRD, TDD, RFC e ADRs relacionados.
---

# ADR - Architecture Decision Record

Esta skill e a fonte unica da estrutura do ADR. Ela cobre a Etapa 9 do `AGENTS.md`.

## Regra principal

Um ADR registra **uma unica decisao arquitetural ja tomada**, com o contexto que a justificou.
Um arquivo por decisao. Nunca agrupe varias decisoes no mesmo arquivo.

ADR e imutavel: quando a decisao muda, cria-se um ADR novo com status `Aceita` e o anterior passa a
`Substituida`, apontando para o novo. Nao reescreva a historia de um ADR aceito.

## Entrada obrigatoria

- RFC da versao concluido em `v<N>/rfc/`, com a secao 7 (`Decisoes que viram ADR`) preenchida.
- Na falta do RFC, a secao 17 do TDD da versao (`Decisoes arquiteturais candidatas`).

Se nenhuma das duas existir, interrompa e informe que a Etapa 8 precisa ser concluida antes.

## Protocolo obrigatorio

Execute nesta ordem, sem pular passos:

1. **Ler** a secao `Decisoes que viram ADR` do RFC. Complemente com a secao 17 do TDD se houver decisao
   que ficou de fora.
2. **Consolidar** a lista, eliminando duplicatas e decisoes que na verdade sao a mesma escolha.
3. **Confirmar com o usuario.** Apresente a lista consolidada e use `AskUserQuestion` com `multiSelect`
   para o usuario marcar quais decisoes viram ADR. Uma opcao por decisao, com o titulo curto no `label`
   e o resumo no `description`.
4. **Gerar** um arquivo por decisao confirmada, numerando sequencialmente.
5. **Informar** ao usuario a lista de arquivos criados e atualizar `docs/indice.md` e o `historico.md`.

Nao gere nenhum arquivo antes do passo 3. Decisao nao confirmada nao vira ADR.

## Numeracao e caminho do arquivo

`docs/specs/<demanda>_<produto>_<titulo>/v<N>/adr/<nnnn>-<slug-da-decisao>.md`

A numeracao e **por projeto**, a mesma regra dos RFCs: cada pasta de demanda em `docs/specs/` tem a sua
sequencia, que comeca em `0001`. A sequencia vale para a demanda inteira, somando todas as versoes (`v1`,
`v2`, ...); ADRs de outras demandas nao entram na conta. Para descobrir o
proximo numero, liste os ADRs da pasta da demanda, por exemplo com
`find docs/specs/<demanda>_<produto>_<titulo> -path '*adr/[0-9][0-9][0-9][0-9]-*.md'`, pegue o maior
prefixo numerico e some 1, com quatro digitos. Sem ADR anterior na demanda, use `0001`. Ao gerar varios
ADRs de uma vez, numere em sequencia continua.

Como o numero so e unico dentro da demanda, toda referencia a um ADR de outra demanda (relacionados,
substituicao) usa o caminho do arquivo, e nao apenas o numero.

Nunca reaproveite um numero ja usado na demanda, mesmo de um ADR rejeitado ou substituido.

O slug e o titulo da decisao em `kebab-case`, sem acentos, curto e no infinitivo ou substantivado.

Exemplo: `docs/specs/1453_alma_memoria-da-alma/v1/adr/0001-usar-fila-sqs-para-o-envio-assincrono.md`

Uma nova versao da demanda nao copia ADRs: eles continuam validos na versao de origem. Decisao revista
gera ADR novo na versao atual, e o antigo passa a `Substituida`.

## Estrutura obrigatoria

```markdown
# ADR-<nnnn> - <Titulo da decisao>

| Campo | Valor |
| ----- | ----- |
| Numero | <nnnn> |
| Status | Aceita |
| Data | <YYYY-MM-DD> |
| Decisores | <nomes ou A definir> |
| Produto | <produto> |
| Cliente | <cliente> |
| Demanda | <numero> |
| Versao | v<N> |
| Tags | <lista curta separada por virgula> |

## Contexto

## Forcas e criterios de decisao

## Opcoes consideradas

### Opcao 1 - <nome>

- Pros:
- Contras:

### Opcao 2 - <nome>

- Pros:
- Contras:

## Decisao

## Justificativa

## Consequencias

### Positivas
### Negativas
### Neutras

## Como verificar a conformidade

## Links

- PRD: `<caminho-do-prd>`
- TDD: `<caminho-do-tdd>`
- RFC: `<caminho-do-rfc>`
- ADRs relacionados: `<caminhos ou Nenhum>`
```

Status validos: `Proposta`, `Aceita`, `Rejeitada`, `Substituida`.
Use `Aceita` quando o usuario confirmou a decisao no passo 3, e `Proposta` quando a decisao foi
confirmada como candidata mas ainda depende de aprovacao de terceiros.

## Qualidade do conteudo

- O contexto deve ser suficiente para alguem entender a decisao daqui a um ano, sem abrir o RFC.
- Pelo menos duas opcoes consideradas. Uma opcao unica indica que a decisao nao era uma decisao.
- Consequencias negativas sao obrigatorias: toda decisao arquitetural custa alguma coisa.
- `Como verificar a conformidade` deve ser observavel: um teste, uma revisao de codigo, um alerta.
- Nao invente decisores. Se nao houver informacao, use `A definir`.

## Checklist de qualidade

- [ ] Lista consolidada apresentada e confirmada pelo usuario antes de escrever.
- [ ] Um arquivo por decisao.
- [ ] Numeracao por projeto, sequencial continua a partir do maior ADR da demanda (`0001` se for o primeiro), sem reaproveitar numeros.
- [ ] Todas as secoes presentes em cada arquivo.
- [ ] Pelo menos duas opcoes por ADR.
- [ ] Consequencias negativas preenchidas.
- [ ] Links para PRD, TDD e RFC preenchidos.
- [ ] `docs/indice.md` (coluna `Documentos` da secao `Specs`) e `historico.md` atualizados.
