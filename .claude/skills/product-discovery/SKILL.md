---
name: product-discovery
metadata:
  author: Anderson Silva (andersonarsilva)
description: Analise de demandas comerciais para discovery de produto. Use quando o agente precisar transformar uma solicitacao de cliente em entendimento claro de produto, consultar a base do repositorio, identificar objetivo de negocio, usuarios impactados, riscos, dependencias, premissas e lacunas, e montar a fila de perguntas antes de gerar PRD ou plano tecnico.
---

# Product Discovery

Esta skill cobre a Etapa 2 do `AGENTS.md`. Ela so roda depois do intake concluido e da pasta da versao criada com o `historico.md`. Ativacao, loop de perguntas, classificacao e gates ficam no `AGENTS.md`.

## Entrada

Os campos do intake: numero da demanda, titulo, descricao, owner, produto e, se houver, descricao complementar. Se faltar algum campo obrigatorio, devolva o controle ao intake.

Em uma nova versao (`v<N+1>`), a entrada inclui tambem o PRD da versao anterior e o motivo da mudanca: concentre o discovery no que mudou.

## Fontes de contexto

Consulte nesta ordem e abra apenas o que for relevante:

1. `docs/indice.md`: secao `Specs`, com produto, cliente, palavras-chave e sistemas.
2. `docs/catalogo.json`: produtos e clientes canonicos.
3. Pastas de `docs/specs/` relacionadas, comecando pelo `historico.md` e pelo `prd/prd.md` da versao mais recente.
5. Se existirem: `knowledge-base/`, `product/`, `requirements/`, `README.md`, `demanda.md`.

## Procedimento

1. Confirmar a feature ou capacidade pedida e inferir o cliente pelo catalogo. Se o cliente nao puder ser inferido com seguranca, ele vira pergunta `[Bloqueante · Negocio]`.
2. Reescrever a necessidade em linguagem clara e objetiva.
3. Separar fatos informados, premissas e inferencias.
4. Identificar problema, objetivo de negocio, usuarios impactados, escopo funcional provavel, restricoes, riscos, dependencias e lacunas.
5. Transformar cada lacuna em pergunta objetiva, classificada nos dois eixos do `AGENTS.md` (prioridade e tipo).

Para nao deixar lacunas, cubra os tres tipos:

- **Negocio**: quem usa, qual problema resolve, qual indicador deve mudar.
- **Tecnica**: sistemas impactados, integracoes internas e externas, seguranca, auditoria, SLA, compliance.
- **Operacional**: processo atual, processo manual, times que executam.

## Saida

Apresente ao usuario uma analise com estas secoes e registre um resumo dela no `historico.md`:

```markdown
## Resumo executivo

## Descricao ampliada

## Fatos identificados

## Premissas

## Usuarios impactados

## Objetivo de negocio

## Riscos e dependencias

## Fila de perguntas

1. [Bloqueante · Tecnica] <pergunta objetiva> — <por que a resposta importa, em uma frase>
2. [Recomendavel · Negocio] <pergunta objetiva> — <por que a resposta importa, em uma frase>
```

A fila e a entrada da Etapa 3. Mostre-a como visao geral, mas faca as perguntas uma por vez, como define o loop.
