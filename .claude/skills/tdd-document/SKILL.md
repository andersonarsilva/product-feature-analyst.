---
name: tdd-document
metadata:
  author: Anderson Silva (andersonarsilva)
description: Geracao de TDD (Technical Design Document) a partir de um PRD ja concluido. Use quando o agente precisar transformar requisitos de produto em desenho tecnico da solucao, com visao de arquitetura, componentes, modelo de dados, contratos de API, fluxos, integracoes, seguranca, performance, observabilidade, rollout, estrategia de testes, alternativas tecnicas e as decisoes arquiteturais candidatas que alimentam RFC e ADRs.
---

# TDD - Technical Design Document

Esta skill e a fonte unica da estrutura do TDD. Ela cobre a Etapa 7 do `AGENTS.md`.

## Regra principal

O TDD descreve **como** a solucao sera construida. O PRD descreve **o que** e **por que**.
Nao repita o PRD: referencie-o e derive dele.

Nao gere o TDD antes de zerar a fila de perguntas desta etapa.

## Entrada obrigatoria

- PRD e planejamento da versao concluidos em `v<N>/prd/`.
- Demanda, produto, cliente, owner e versao herdados do PRD e do `historico.md`.

Se o PRD nao existir, interrompa e informe que a Etapa 4 precisa ser concluida antes.

## Processo de descoberta

Antes de escrever o arquivo, monte uma fila de perguntas e rode o loop da Etapa 3 do `AGENTS.md`, com a
mesma classificacao em dois eixos e o registro de cada pergunta e resposta no `historico.md`.

Temas que normalmente geram perguntas nesta etapa:

- Stack, linguagem, framework e versao dos servicos envolvidos.
- Onde a feature roda: monolito, servico existente, servico novo, worker, lambda.
- Banco de dados, volume esperado, retencao e necessidade de migracao.
- Contratos de API e eventos: quem chama quem, sincrono ou assincrono.
- Autenticacao, autorizacao e dados sensiveis trafegados.
- Ambiente, pipeline de deploy e estrategia de rollback.
- Limites de terceiros: rate limit, SLA, janela de manutencao.

Respostas "nao sei" viram **premissa explicita** na secao `Duvidas pendentes`, com a classificacao
original. Pergunta aberta nunca entra no documento: ela volta ao loop antes da escrita.

## Inferencia controlada

Pode inferir: padroes tecnicos comuns do stack encontrado, camadas de aplicacao, necessidade de indices
obvios, logs e metricas padrao, riscos tecnicos conhecidos.

Nao pode inventar: nomes de servicos, endpoints, tabelas, filas ou topicos que nao foram informados nem
existem no repositorio; SLAs; requisitos regulatorios; limites contratuais de terceiros.

## Caminho do arquivo

`docs/specs/<demanda>_<produto>_<titulo>/v<N>/tdd/tdd.md`, na mesma versao do PRD de origem. A estrutura
de pastas esta definida no `AGENTS.md`.

## Estrutura obrigatoria

Use exatamente esta estrutura, nesta ordem.

```markdown
# TDD - <TITULO DA FEATURE EM MAIUSCULAS>

| Campo | Valor |
| ----- | ----- |
| Owner | <owner do intake> |
| Produto | <produto> |
| Cliente | <cliente> |
| Demanda | <numero> |
| Versao | v<N> |
| PRD de origem | `<caminho-do-prd>` |
| Status | Analise |
| Last Updated | <YYYY-MM-DD> |

## 1. Resumo tecnico

## 2. Contexto e vinculo com o PRD

## 3. Objetivos tecnicos e nao objetivos

### Objetivos tecnicos
### Nao objetivos

## 4. Requisitos tecnicos derivados

- **RT-001** - <descricao> (origem: RF-001)

## 5. Visao da arquitetura

## 6. Componentes e responsabilidades

| Componente | Responsabilidade | Novo ou existente |
| ---------- | ---------------- | ----------------- |

## 7. Modelo de dados

### Entidades
### Campos
### Indices
### Migracoes

## 8. Contratos de API e eventos

### Endpoints
### Eventos e mensagens
### Erros

## 9. Fluxos e sequencia

## 10. Integracoes externas

## 11. Seguranca e privacidade

## 12. Performance e escalabilidade

## 13. Observabilidade

### Logs
### Metricas
### Alertas

## 14. Migracao, rollout e rollback

## 15. Estrategia de testes

## 16. Alternativas tecnicas consideradas

| Alternativa | Pros | Contras | Situacao |
| ----------- | ---- | ------- | -------- |

## 17. Decisoes arquiteturais candidatas

| # | Decisao | Opcao recomendada | Alternativas |
| - | ------- | ----------------- | ------------ |

## 18. Riscos tecnicos

| Risco | Probabilidade | Impacto | Mitigacao |
| ----- | ------------- | ------- | --------- |

## 19. Duvidas pendentes

- **<titulo>** - <descricao> | Impacto: <impacto> | Classificacao: <Bloqueante|Recomendavel> · <Negocio|Tecnica|Operacional>

## 20. Conclusao
```

A secao 17 e o contrato com as skills `rfc-document` e `adr-record`: e dela que sai a lista de decisoes
levada ao RFC e, depois, aos ADRs. Nunca entregue o TDD com a secao 17 vazia sem justificar.

## Qualidade do conteudo

- Seja especifico: nomes reais de componentes, tabelas, filas e endpoints quando conhecidos.
- Toda decisao tecnica relevante precisa de justificativa em uma frase.
- Todo `RT-` deve rastrear um `RF-` ou `RNF-` do PRD, ou declarar que e requisito derivado do desenho.
- Marque claramente o que e premissa e o que e fato.
- Diagramas em texto (listas de passos ou blocos de codigo) sao aceitos; nao dependa de imagem.

## Checklist de qualidade

- [ ] Fila de perguntas zerada antes da escrita.
- [ ] Arquivo salvo em `v<N>/tdd/tdd.md`, na mesma versao do PRD.
- [ ] Todas as 20 secoes presentes.
- [ ] Requisitos derivados rastreados ao PRD.
- [ ] Secao 17 preenchida com decisoes acionaveis.
- [ ] Premissas registradas na secao 19 com a classificacao original.
- [ ] `docs/indice.md` (coluna `Documentos` da secao `Specs`) e `historico.md` atualizados.
