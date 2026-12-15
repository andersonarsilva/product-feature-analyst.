---
name: feature-planning
metadata:
  author: Anderson Silva (andersonarsilva)
description: Planejamento tecnico de entrega para features documentadas em PRD. Use quando o agente precisar decompor uma feature em etapas de discovery tecnico, modelagem, backend, frontend, integracoes, testes, deploy e monitoramento, com objetivos, acoes, responsaveis sugeridos, dependencias e criterios de conclusao.
---

# Planejamento de Feature

Esta skill cobre a Etapa 5 do `AGENTS.md` e roda logo apos o PRD da versao.

## Caminho do arquivo

`docs/specs/<demanda>_<produto>_<titulo>/v<N>/prd/planejamento.md`, ao lado do `prd.md` da mesma versao. A estrutura de pastas esta definida no `AGENTS.md`.

Em uma nova versao, parta do planejamento copiado da versao anterior e ajuste apenas o que o novo PRD mudou.

O planejamento segue o gate de geracao do `AGENTS.md`: nada de pergunta em aberto. Responsaveis, stack e dependencias desconhecidos viram premissas explicitas, nunca fatos.

## Etapas obrigatorias

Gere um plano cobrindo:

- Discovery tecnico
- Modelagem
- Backend
- Frontend
- Integracoes
- Testes
- Deploy
- Monitoramento

## Formato por etapa

Para cada etapa, informe:

- Objetivo
- Acoes
- Responsavel sugerido
- Dependencias
- Criterio de conclusao

## Orientacoes

- Adapte as etapas ao contexto do produto e ao stack encontrado no repositorio.
- Quando o stack nao estiver claro, use papeis genericos como `Tech Lead`, `Backend`, `Frontend`, `QA`, `DevOps/SRE` e registre a incerteza.
- Sinalize dependencias externas, como APIs, dados, contratos, permissoes, ambientes, filas, webhooks ou times terceiros.
- Inclua testes funcionais, regressao, permissoes, observabilidade e validacao com usuario quando aplicavel.
- Nao transforme o plano tecnico em compromisso de prazo sem informacao de capacidade, prioridade e calendario.

## Saida sugerida

```markdown
## Plano de implementacao

### 1. Discovery tecnico

- Objetivo:
- Acoes:
- Responsavel sugerido:
- Dependencias:
- Criterio de conclusao:
```

Repita o bloco para cada etapa obrigatoria.
