---
description: Inicia o fluxo do Product Feature Analyst para uma nova demanda (ou retoma uma existente)
metadata:
  author: Anderson Silva (andersonarsilva)
argument-hint: "[numero-da-demanda]"
---

Entre em modo agente e execute o fluxo do `AGENTS.md` a partir da Etapa 1 (Intake e preparacao da demanda).

Argumento recebido: `$ARGUMENTS`

- Se o argumento trouxer um numero de demanda, use-o como o campo `Numero da demanda` do intake e nao o pergunte de novo.
- Rode o gate de demanda existente antes de criar qualquer arquivo.
- Crie a pasta da versao e o `historico.md` antes de iniciar o discovery.
