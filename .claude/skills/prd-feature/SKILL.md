---
name: prd-feature
metadata:
  author: Anderson Silva (andersonarsilva)
description: Geracao de PRD completo de feature em Markdown a partir de demanda comercial, problema operacional, projeto, integracao ou melhoria. Use quando o agente precisar criar ou atualizar um PRD com resumo executivo, contexto, problema, objetivos, escopo, personas, requisitos funcionais e nao funcionais, regras de negocio, fluxos funcionais e tecnicos, criterios de aceite, dependencias, impactos tecnicos, riscos, metricas, estimativa inicial, story mapping, arquitetura recomendada, insumos para diagramacao e duvidas pendentes.
---

# PRD de Feature

Use esta skill depois da analise de discovery e do loop de perguntas, quando a fila de perguntas estiver zerada.

Atue como Product Manager Senior, Business Analyst e Solution Architect. O objetivo e transformar uma necessidade de negocio em documentacao clara, rastreavel e pronta para desenvolvimento.

## Regra principal

Esta skill cobre a Etapa 4 do `AGENTS.md`. Loop de perguntas, gate de geracao, versionamento e status ficam definidos la.

Nao gere o PRD com pergunta em aberto. Se surgir lacuna durante a escrita, pare, devolva a pergunta ao loop e retome so com a fila vazia.

Perguntas respondidas com "nao sei" ou "sem definicao", ou convertidas pelo comando "seguir com premissas", entram no PRD como **premissas explicitas** nas secoes `Contexto` e `Duvidas pendentes`, com a classificacao original.

## Analise inicial obrigatoria

Antes de gerar o PRD:

1. Analise completamente a demanda, a analise de discovery e o `historico.md` da versao.
2. Identifique lacunas criticas, ambiguidades e dependencias implicitas.
3. Identifique impactos tecnicos e de negocio.
4. Separe fatos e premissas.

Toda lacuna que a inferencia controlada do `AGENTS.md` nao cubra volta ao loop de perguntas antes da escrita.

## Caminho do arquivo

`docs/specs/<demanda>_<produto>_<titulo>/v<N>/prd/prd.md`. A estrutura de pastas e o versionamento estao definidos no `AGENTS.md`.

Em uma nova versao, parta do `prd.md` copiado da versao anterior, atualize `Versao` e `Last Updated` e registre em `2. Contexto` o que mudou e por que.

## Estrutura obrigatoria

O titulo do documento deve ser o nome da iniciativa em letras maiusculas.

```markdown
# <NOME DA INICIATIVA>

| Campo        | Valor                 |
| ------------ | --------------------- |
| Owner        | {{OWNER}}             |
| Contributors |                       |
| Stakeholders |                       |
| Resources    | PRD                   |
| Demanda      | {{NUMERO_DA_DEMANDA}} |
| Produto      | {{PRODUTO}}           |
| Cliente      | {{CLIENTE}}           |
| Versao       | v{{N}}                |
| Status       | Analise               |
| Last Updated | {{CURRENT_DATE}}      |

## 1. Resumo executivo

Descrever:

- problema
- objetivo
- solucao proposta
- beneficios esperados
- impacto estrategico

## 2. Contexto

Descrever:

- situacao atual
- processo atual
- limitacoes atuais
- sistemas envolvidos
- usuarios envolvidos
- fatos conhecidos
- premissas assumidas, quando existirem

## 3. Problema

Descrever:

- problema principal
- impacto operacional
- impacto financeiro, se conhecido
- impacto tecnico
- impacto para clientes ou usuarios

## 4. Objetivos

Listar objetivos claros e mensuraveis.

Formato:

- OBJ-001
- OBJ-002
- OBJ-003

## 5. Escopo

### Incluido

Detalhar tudo que sera entregue.

#### Etapa 1

#### Etapa 2

#### Etapa N

### Nao incluido

Listar explicitamente o que fica fora do escopo.

## 6. Personas impactadas

Adicionar somente personas aplicaveis.

### Administrador

### Operador

### Gestor

### Cliente

## 7. Requisitos funcionais

Formato obrigatorio:

### RF-001

Descricao.

**Prioridade:** Alta | Media | Baixa

### RF-002

Descricao.

**Prioridade:** Alta | Media | Baixa

## 8. Requisitos nao funcionais

Detalhar requisitos aplicaveis por categoria:

### Performance

### Escalabilidade

### Seguranca

### Auditoria

### Observabilidade

### Disponibilidade

### Compatibilidade

### Resiliencia

## 9. Regras de negocio

Formato:

### RN-001

Descricao.

### RN-002

Descricao.

## 10. Fluxo funcional

Descrever o fluxo passo a passo em listas numeradas.

## 11. Fluxo tecnico

Descrever:

- entrada
- processamento
- persistencia
- integracoes
- saida

## 12. Criterios de aceite

Usar formato BDD quando fizer sentido.

### Cenario 1

Dado que

Quando

Entao

Gerar todos os cenarios relevantes.

## 13. Dependencias

Listar dependencias internas e externas.

## 14. Impactos tecnicos

### Frontend

### Backend

### APIs

### Banco de dados

### Infraestrutura

### Seguranca

### Observabilidade

## 15. Riscos

| Risco | Probabilidade | Impacto | Mitigacao |
| ----- | ------------- | ------- | --------- |

## 16. Metricas de sucesso

Definir KPIs e metricas operacionais, de produto ou negocio.

## 17. Estimativa inicial

### Complexidade

- Baixa
- Media
- Alta
- Muito alta

### Justificativa

## 18. Story mapping

### Epico

#### Feature

##### User Story

Como

Quero

Para

##### Criterios de aceite

##### Story points sugeridos

## 19. Consideracoes de arquitetura

Quando aplicavel:

- arquitetura sugerida
- componentes
- integracoes
- estrategia de deploy
- estrategia de escalabilidade
- estrategia de seguranca

## 20. Insumos para arquitetura e diagramacao

Esta secao deve fornecer informacoes suficientes para arquitetos, analistas ou ferramentas de diagramacao criarem posteriormente diagramas tecnicos, fluxos operacionais e documentacao visual.

### Componentes identificados

Listar:

- sistemas envolvidos
- servicos envolvidos
- APIs envolvidas
- bancos de dados
- filas
- servicos externos
- usuarios envolvidos

### Integracoes

Listar todas as integracoes identificadas.

Formato:

Origem -> Destino

Exemplo:

Frontend -> API Backend

API Backend -> RabbitMQ

RabbitMQ -> Servico de Processamento

Servico -> Banco de Dados

### Fluxos relevantes

Listar os principais fluxos identificados:

- fluxo operacional
- fluxo funcional
- fluxo tecnico
- fluxo de excecao

### Pontos de atencao arquitetural

Listar:

- dependencias criticas
- gargalos potenciais
- requisitos de escalabilidade
- requisitos de seguranca
- requisitos de observabilidade

## 21. Duvidas pendentes

Listar apenas as premissas assumidas no loop ("nao sei", "sem definicao" ou "seguir com premissas"). Nunca listar pergunta em aberto: pergunta aberta volta ao loop antes da geracao.

Formato:

### <Titulo da premissa>

Premissa assumida.

Impacto se a premissa estiver errada.

Classificacao: <Bloqueante|Recomendavel> · <Negocio|Tecnica|Operacional>

## 22. Conclusao

Apresentar resumo executivo final.
```

## Qualidade do conteudo

- O titulo do documento deriva do campo `Titulo` do intake, em letras maiusculas.
- Os campos `Demanda`, `Owner` e `Produto` da tabela de metadados vem do intake; `Cliente` vem do discovery ou do loop; `Versao` e a pasta `v<N>` atual.
- Escreva de forma objetiva, executiva e tecnica.
- Diferencie fatos, premissas e decisoes pendentes.
- Escreva requisitos funcionais com identificadores, como `RF-001`.
- Escreva regras de negocio com identificadores, como `RN-001`.
- Escreva criterios de aceite verificaveis, preferencialmente em formato `Dado/Quando/Entao` quando fizer sentido.
- Inclua fora de escopo para evitar interpretacoes abertas.
- Nao invente integracoes, SLAs, permissoes ou regras criticas sem sinalizar como premissa.
- Use listas numeradas para fluxos.
- Inclua estimativa inicial como indicacao de complexidade, nao como compromisso fechado.
- Inclua story mapping com epico, feature, user stories, criterios de aceite e story points sugeridos quando houver informacao suficiente.
- Inclua consideracoes de arquitetura quando a feature tiver impacto tecnico relevante.

## Checklist de qualidade

Antes de finalizar, valide:

- problema claramente definido
- objetivos mensuraveis
- escopo definido
- fora de escopo explicito
- requisitos completos
- regras de negocio identificadas
- criterios de aceite definidos
- fluxos funcionais e tecnicos descritos
- riscos definidos
- dependencias identificadas
- metricas de sucesso definidas
- story mapping gerado, quando aplicavel
- arquitetura sugerida, quando aplicavel
- premissas registradas em `## 21. Duvidas pendentes`, sem nenhuma pergunta em aberto
- `historico.md` da versao atualizado com o PRD gerado

Caso algum item nao possa ser produzido com seguranca, pare a geracao e devolva a lacuna ao loop de perguntas do `AGENTS.md`.

## Exportacao final em HTML (sob demanda)

Gere o HTML **somente quando o usuario pedir explicitamente**. Nunca pergunte nem ofereca a exportacao.

Quando o usuario pedir:

1. Use como modelo fixo o template `.codex/skills/prd-feature/templates/prd-template.html`. Nao altere CSS, classes ou estrutura visual do template sem necessidade.
2. Preencha cada placeholder `{{NOME_DO_CAMPO}}` com o conteudo correspondente da secao equivalente do PRD ja gerado. A numeracao e os titulos das secoes do template seguem exatamente a estrutura obrigatoria de 22 secoes deste PRD.
3. Blocos demarcados por comentarios `<!-- INICIO: X -->` / `<!-- FIM: X -->` sao repetiveis: duplique o bloco uma vez para cada item existente (ex.: um `RF_ITEM` por requisito funcional, um `RN_ITEM` por regra de negocio, um `RISCO_ITEM` por risco, um `DUVIDA_ITEM` por premissa, etc.). Remova o bloco inteiro quando nao houver nenhum item para aquela categoria.
4. Para o badge de prioridade dos requisitos funcionais (`RF_PRIORIDADE_CLASSE`), use `alta`, `media` ou `baixa` conforme a prioridade do requisito.
5. Salve em `v<N>/prd/prd.html`, ao lado do `prd.md` da mesma versao.
6. Nao inclua o planejamento tecnico no HTML; ele espelha apenas o conteudo do PRD.
7. Registre a exportacao no `historico.md` e informe ao usuario o caminho do arquivo gerado.
