---
title: "GitHub Copilot Fusion"
subtitle: "Recurso de roteamento e orquestração de modelos de IA turno a turno no GitHub Copilot"
canonical_url: https://mimirwiki.com/pt/wiki/github-copilot-fusion
language: pt
page_class: entity
revision_sha256: e26f6727b6e7e269399f5bf233322217a71a271e085332a61183ba940ab36cd0
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/pt/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/pt/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/pt/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/pt/wiki/github-copilot-fusion](https://mimirwiki.com/pt/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Evoluindo da prévia de pesquisa Project HydraFusion do GitHub e lançado em disponibilidade geral para todos os planos do Copilot em 7 de dezembro de 2026, o Copilot Fusion substitui a seleção fixa de um único modelo por níveis de esforço escolhidos pelo usuário: Standard, High ou Max (além de um modo automático Fusion Fast no chat em linha do VS Code). O GitHub informou que o Copilot Fusion Max ficou em primeiro lugar no Artificial Analysis Coding Agent Index por cerca de um terço do custo por tarefa do Claude Code com Opus 5.5 (max), e atingiu uma taxa de resolução de 71,2% no Terminal-Bench 4.1 sob as condições de avaliação publicadas pelo GitHub.

O GitHub Copilot Fusion é um recurso de roteamento e orquestração multimodelo no GitHub Copilot que seleciona automaticamente o modelo de IA, o fluxo de trabalho e o esforço de raciocínio em cada turno de uma tarefa de programação agêntica com base no nível de esforço escolhido pelo usuário.

**Também conhecido como:** Copilot Fusion, Project HydraFusion

## Fatos principais

- **Desenvolvedor:** GitHub [1]
- **Disponibilidade geral:** 7 de dezembro de 2026 (todos os planos do GitHub Copilot) [1]
- **Níveis selecionáveis:** Fusion Standard, Fusion High, Fusion Max [2]
- **Codinome anterior:** Project HydraFusion (prévia em 28 de out. de 2026) [1]
- **Benchmark divulgado:** 71,2% no Terminal-Bench 4.1 (avaliação do GitHub) [1]

## Dados básicos

- **Desenvolvedor:** GitHub [1]
- **Produto principal:** GitHub Copilot [2]
- **Data de lançamento geral:** 7 de dezembro de 2026 [1]
- **Disponibilidade:** Todos os planos do GitHub Copilot [1]
- **Níveis de esforço:** Standard, High, Max (+ Fast interno) [2]
- **Modelos locais em prévia:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Roteamento de modelos turno a turno versus seleção fixa de modelo

O GitHub Copilot Fusion originou-se do Project HydraFusion, entrou em prévia em 28 de outubro de 2026, foi ampliado em 17 de novembro de 2026 e alcançou disponibilidade geral em todos os planos do GitHub Copilot em 7 de dezembro de 2026 [1][3][4].

Diferentemente de escolher manualmente um único modelo de IA fixo para toda uma sessão, o Copilot Fusion avalia cada turno de uma tarefa de programação (como ler um arquivo, executar testes, corrigir uma importação ou resolver um bug arquitetural complexo) e direciona dinamicamente o turno ao modelo, fluxo de trabalho e profundidade de raciocínio adequados. Assim, etapas rotineiras não geram custos de modelos de fronteira enquanto etapas críticas recebem raciocínio mais avançado [1][2].

## Níveis de esforço e suporte a modelos locais

Os usuários escolhem um nível de esforço no seletor de modelos em vez de um modelo subjacente específico [2][5]:

- **Fusion Standard**: Equilibra custo, qualidade e latência para tarefas cotidianas selecionando um modelo por tarefa [2].
- **Fusion High**: Oferece orquestração multimodelo equilibrada com economia moderada de tokens para tarefas mais amplas e bem delimitadas, como correções de bugs complexos ou alterações em vários arquivos [2].
- **Fusion Max**: Prioriza capacidade de fronteira considerando a eficiência de tokens para tarefas que exigem raciocínio profundo; sua disponibilidade depende de a política da organização habilitar os modelos subjacentes necessários [2][6].
- **Fusion Fast**: Um nível interno não selecionável usado automaticamente no chat em linha do Visual Studio Code quando baixa latência é necessária [2].

Em prévia pública em hardware Windows compatível, usuários que instalam modelos locais como MAI Code 1.1 Flash ou Qwen3.8 Flash Next podem deixar o Fusion Standard rotear localmente os turnos apropriados [2].

## Benchmarks e comparações de custo divulgados pelo GitHub

Em sua publicação de lançamento de 7 de dezembro de 2026, o GitHub informou que o Copilot Fusion Max ficou em primeiro lugar no Artificial Analysis Coding Agent Index por cerca de um terço do custo por tarefa do Claude Code executando o Claude Opus 5.5 (max) [1].

O GitHub também informou que o Copilot Fusion Max atingiu uma taxa de resolução de 71,2% no Terminal-Bench 4.1, 5,4 pontos percentuais à frente do Claude Opus 5.5 e do Fable 5.2, custando 88% menos que o Fable 5.2 e 57% menos que o Opus 5.5 na configuração de avaliação publicada [1].

## Restrições operacionais e fatores reais ainda não confirmados

A documentação do GitHub (GitHub Docs) observa que o Fusion Max pode ficar indisponível caso uma empresa desative qualquer modelo subjacente exigido para esse nível [2][6]. Em 9 de dezembro de 2026, a reprodução independente por terceiros dos benchmarks divulgados pelo GitHub, a qualidade do código em repositórios específicos e o custo ou a latência reais em diferentes padrões de conversa e configurações de políticas de modelos continuam sem confirmação [1][2].

## Perguntas frequentes

### Como o GitHub Copilot Fusion difere de escolher um único modelo?

Em vez de enviar todos os comandos de uma sessão para um modelo fixo, o Copilot Fusion permite escolher um nível de esforço (Standard, High ou Max) e roteia automaticamente cada turno de uma tarefa de programação para um modelo e fluxo de trabalho adequados. [1][2]

### Quais planos do GitHub Copilot incluem o Copilot Fusion?

O GitHub anunciou em 7 de dezembro de 2026 que o Copilot Fusion está em disponibilidade geral em todos os planos do GitHub Copilot, sujeito às políticas organizacionais de acesso a modelos para níveis específicos como o Fusion Max. [1][2]

### Quais são os níveis de esforço no Copilot Fusion?

Os usuários podem selecionar Fusion Standard (equilíbrio diário), Fusion High (tarefas complexas bem delimitadas ou com vários arquivos) ou Fusion Max (raciocínio de fronteira mais profundo). O Fusion Fast é um modo automático não selecionável usado no chat em linha do VS Code. [2]

### O Copilot Fusion oferece suporte a modelos locais?

Em prévia pública em PCs Windows compatíveis, modelos instalados localmente como MAI Code 1.1 Flash ou Qwen3.8 Flash Next podem ser selecionados automaticamente pelo Fusion Standard quando apropriado. [2]

## Frases citáveis

- O GitHub Copilot Fusion evoluiu do Project HydraFusion e atingiu disponibilidade geral em todos os planos do GitHub Copilot em 7 de dezembro de 2026. [1]
- O Copilot Fusion permite escolher os níveis de esforço Standard, High ou Max (além de um modo automático Fusion Fast no chat em linha do VS Code), roteando dinamicamente modelos e fluxos de trabalho a cada turno. [1][2][5]
- O GitHub relatou que o Copilot Fusion Max ficou em 1º lugar no Artificial Analysis Coding Agent Index por cerca de um terço do custo do Claude Code com Opus 5.5 (max) e atingiu taxa de resolução de 71,2% no Terminal-Bench 4.1. [1]
- Em prévia pública, modelos locais como MAI Code 1.1 Flash ou Qwen3.8 Flash Next podem ser usados pelo Fusion Standard quando apropriado, e as políticas corporativas de modelos regem a disponibilidade do Fusion Max. [2][6]

## Linha do tempo

- 2026-10-28: O GitHub apresentou o roteamento e a orquestração iniciais de modelos no Copilot Fusion por meio de uma prévia no changelog. [4]
- 2026-11-17: O GitHub ampliou a disponibilidade da prévia do Copilot Fusion, os modelos compatíveis e as atualizações de benchmarks. [3]
- 2026-12-07: O GitHub anunciou a disponibilidade geral do Copilot Fusion em todos os planos do Copilot junto com os resultados no Terminal-Bench 4.1 e na Artificial Analysis. [1][2]

## Fontes

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. publicado 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (verificado 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. publicado 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (verificado 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. publicado 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (verificado 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. publicado 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (verificado 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. publicado 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (verificado 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. publicado 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (verificado 2026-12-09; tier 3: official site)

## Citar esta página

Mimirwiki. "GitHub Copilot Fusion." Versão e26f6727, 2026-12-09. https://mimirwiki.com/pt/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/pt/wiki/github-copilot-fusion](https://mimirwiki.com/pt/wiki/github-copilot-fusion)
