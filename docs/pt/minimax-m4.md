---
title: "MiniMax M4"
subtitle: "Modelo de base nativamente multimodal com arquitetura de mistura de especialistas, lançado pela MiniMax em dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/minimax-m4
language: pt
page_class: entity
revision_sha256: 8cbe8b042598e1b6b689723b9a70d7719452fb047eb42876283e2435649f2595
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/minimax-m4.md
  txt: https://mimirwiki.com/pt/wiki/minimax-m4.txt
  json: https://mimirwiki.com/pt/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/pt/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/pt/wiki/minimax-m4](https://mimirwiki.com/pt/wiki/minimax-m4)

# MiniMax M4

> O MiniMax M4 é o modelo principal da MiniMax, apresentado em 3 de dezembro de 2026. Nativamente multimodal, usa uma arquitetura de mistura de especialistas (MoE) com 2,74 trilhões de parâmetros, dos quais 66 bilhões são ativados por token, e uma janela de contexto de 1 milhão de tokens. Foi projetado para operar em ecossistemas com diferentes tipos de chips sob restrições de capacidade computacional. Em 6 de dezembro de 2026, estava disponível pela API da MiniMax (US$ 0,80 por milhão de tokens de entrada e US$ 3,10 por milhão de tokens de saída), pelo M Plan e pelo MiniMax Code, com a disponibilização dos pesos abertos anunciada para uma data posterior.

O MiniMax M4 (identificador do modelo: MiniMax-M4) é um modelo de inteligência artificial nativamente multimodal com arquitetura de mistura de especialistas (Mixture-of-Experts, MoE), desenvolvido pela MiniMax, empresa sediada em Xangai. Tem 2,74 trilhões de parâmetros no total, 66 bilhões de parâmetros ativos por token e uma janela de contexto de 1 milhão de tokens.

**Também conhecido como:** MiniMax-M4

## Fatos principais

- **Desenvolvedor:** MiniMax (Xangai, China) [7]
- **Data de lançamento:** 2026-12-03 (API e plataforma) [3]
- **Número de parâmetros:** 2,74 trilhões no total, com 66 bilhões ativos por token (MoE) [1]
- **Janela de contexto:** 1.000.000 de tokens [5]
- **Preços da API:** US$ 0,80 por milhão de tokens de entrada e US$ 3,10 por milhão de tokens de saída (em 2026-12-03) [4]

## Dados básicos

- **Desenvolvedor:** MiniMax [1]
- **Identificador do modelo:** MiniMax-M4 [5]
- **Arquitetura:** Mistura de especialistas (MoE) nativamente multimodal [1]
- **Total de parâmetros:** 2,74 trilhões [1]
- **Parâmetros ativos:** 66 bilhões por token [1]
- **Janela de contexto:** 1.000.000 de tokens [5]
- **Compatibilidade da API:** Compatível com as APIs da Anthropic e da OpenAI [5]
- **Disponibilidade dos pesos:** Disponibilização dos pesos abertos anunciada para uma data posterior (em 2026-12-06) [5]

## Arquitetura do MiniMax M4 e projeto sob restrições computacionais

O MiniMax M4 é um modelo nativamente multimodal com arquitetura de mistura de especialistas (MoE) que contém 2,74 trilhões de parâmetros no total e ativa 66 bilhões por token. Isso permite manter uma alta capacidade do modelo sem incorrer no custo de uma inferência densa a cada token.[1][5][7] O modelo oferece uma janela de contexto de 1.000.000 de tokens e permite ajustar a profundidade do raciocínio por meio do parâmetro `effort`.[5]

Em uma publicação de pesquisa de 4 de dezembro de 2026, a MiniMax afirmou que o M4 foi desenvolvido por meio do projeto conjunto de hardware e software para diferentes famílias de chips. A empresa introduziu componentes de arquitetura como MSA2 e MFlashKV para reduzir a dependência da capacidade da memória de alta largura de banda (HBM) e equilibrar a eficiência do treinamento e da inferência, pois o aprendizado por reforço e a avaliação representaram de 30% a 40% do total de recursos computacionais empregados em pesquisa e desenvolvimento.[1]

## Acesso à API do MiniMax M4, preços e disponibilidade dos pesos

A MiniMax lançou o MiniMax M4 em 3 de dezembro de 2026 pela API da MiniMax, pelas assinaturas do M Plan e pelo MiniMax Code, com endpoints compatíveis com a API da Anthropic (`https://api.minimax.io/anthropic`) e com a da OpenAI (`https://api.minimax.io/v1`).[3][5]

Segundo a documentação de preços da MiniMax de 3 de dezembro de 2026, o MiniMax-M4 custa US$ 0,80 por milhão de tokens de entrada, US$ 3,10 por milhão de tokens de saída e US$ 0,05 por milhão de tokens lidos do cache de prompts. Para o MiniMax-M3.1-Flash, os preços são de US$ 0,15 por milhão de tokens de entrada e US$ 0,60 por milhão de tokens de saída.[4] Embora a MiniMax apresente o M4 como seu principal modelo de pesos abertos e mantenha um repositório público no GitHub com o relatório técnico, a documentação oficial indica que os pesos do modelo ainda serão disponibilizados para download.[2][5][6]

## Avaliações divulgadas pela MiniMax e áreas de aplicação

Segundo a MiniMax, o M4 é voltado a fluxos de trabalho com várias etapas e uso de ferramentas em tarefas de programação, autoaperfeiçoamento recursivo (RSI), projeto de chips e circuitos analógicos, finanças e negócios, uso de computadores, modelagem 3D, jogos e produção de vídeo.[1][5][7] A VentureBeat informou que, entre as 30 avaliações do relatório técnico de 78 páginas da MiniMax, a empresa declarou ter obtido as melhores pontuações entre os modelos de pesos abertos em 27 benchmarks, incluindo 33,0 no FrontierCode-AA 2.0, 44,0 no SWE-Marathon v1.2 e 80,0 no OSWorld v2.1.[7] Essas pontuações vêm de avaliações divulgadas pela própria desenvolvedora, sem reprodução independente por terceiros confirmada.[1][7]

## Detalhes do lançamento ainda sem confirmação em 6 de dezembro de 2026

Em 6 de dezembro de 2026, ainda não havia confirmação da data exata de disponibilização dos pesos do MiniMax M4 para download, dos termos definitivos da licença dos pesos abertos nem da reprodução independente dos resultados dos benchmarks por terceiros.[2][5][7]

## Perguntas frequentes

### Por que o número total de parâmetros do MiniMax M4 difere do número de parâmetros ativos?

O MiniMax M4 usa uma arquitetura de mistura de especialistas (MoE) com 2,74 trilhões de parâmetros no total e ativa apenas 66 bilhões por token para equilibrar a capacidade do modelo e a eficiência da inferência. [1][7]

### Como os desenvolvedores podem acessar o MiniMax M4?

Em 6 de dezembro de 2026, o MiniMax M4 estava disponível pela API paga da MiniMax, com endpoints compatíveis com as APIs da Anthropic e da OpenAI, além do M Plan e do MiniMax Code. Os pesos abertos estavam previstos para download em uma data posterior. [5][7]

### Quais são os preços da API para o MiniMax-M4?

Em 3 de dezembro de 2026, a tabela de preços da API da MiniMax indicava US$ 0,80 por milhão de tokens de entrada, US$ 3,10 por milhão de tokens de saída e US$ 0,05 por milhão de tokens lidos do cache de prompts. [4]

### Os resultados do MiniMax M4 nos benchmarks foram verificados de forma independente?

Não. Os resultados divulgados para as 30 avaliações vêm do relatório técnico e da publicação no blog da própria MiniMax. Em 6 de dezembro de 2026, ainda não havia confirmação de que terceiros tivessem reproduzido os resultados de forma independente. [1][7]

## Frases citáveis

- O MiniMax M4 é um modelo nativamente multimodal com arquitetura de mistura de especialistas, 2,74 trilhões de parâmetros no total, 66 bilhões de parâmetros ativos por token e uma janela de contexto de 1 milhão de tokens. [1][5]
- A MiniMax lançou o MiniMax M4 em 3 de dezembro de 2026 pela API da MiniMax, pelo M Plan e pelo MiniMax Code e anunciou que os pesos seriam disponibilizados para download posteriormente. [3][5]
- Em 3 de dezembro de 2026, os preços da API para o MiniMax-M4 eram de US$ 0,80 por milhão de tokens de entrada, US$ 3,10 por milhão de tokens de saída e US$ 0,05 por milhão de tokens lidos do cache. [4]
- A MiniMax afirmou que o aprendizado por reforço e a avaliação representaram de 30% a 40% do total de recursos computacionais empregados em pesquisa e desenvolvimento durante o desenvolvimento do M4. [1]
- O relatório técnico da MiniMax avalia o M4 em 30 benchmarks, com pontuações divulgadas pela desenvolvedora de 80,0 no OSWorld v2.1 e 44,0 no SWE-Marathon v1.2, entre outras. [7]

## Linha do tempo

- 2026-06-01: A MiniMax lança o MiniMax M3 para raciocínio autônomo em fluxos de trabalho com agentes, programação e tarefas com contextos longos. [3]
- 2026-10-19: A MiniMax lança o MiniMax M3.1 Flash, um modelo multimodal de pesos abertos voltado à programação. [3]
- 2026-12-03: A MiniMax lança o MiniMax M4 em sua plataforma de API, no M Plan e no MiniMax Code, com preços de US$ 0,80 por milhão de tokens de entrada e US$ 3,10 por milhão de tokens de saída. [3][4][5]
- 2026-12-04: A MiniMax Research publica no blog um artigo técnico sobre o MiniMax M4, detalhando o projeto conjunto de hardware e software para diferentes famílias de chips. [1]

## Fontes

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. publicado 2026-12-04. https://www.minimax.io/blog/m4 (verificado 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (verificado 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. publicado 2026-12-03. https://platform.minimax.io/docs/release-notes/models (verificado 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. publicado 2026-12-03. https://platform.minimax.io/docs/pricing/overview (verificado 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. publicado 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (verificado 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (verificado 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. publicado 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (verificado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "MiniMax M4." Versão 8cbe8b04, 2026-12-06. https://mimirwiki.com/pt/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/pt/wiki/minimax-m4](https://mimirwiki.com/pt/wiki/minimax-m4)
