---
title: "Upstage Solar Mini 4.5"
subtitle: "Modelo de linguagem da Upstage com mistura de especialistas (MoE), 34 bilhões de parâmetros no total e 3 bilhões ativos (disponibilidade geral em 3 de dezembro de 2026)"
canonical_url: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
language: pt
page_class: entity
revision_sha256: 8d310544484fe3786e69a1f54e685e62951215c9bac5f999e08f6180ab8fdbba
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  es: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5)

# Upstage Solar Mini 4.5

> Após a prévia de 23 de novembro de 2026, anunciada com 35 bilhões de parâmetros no total e 3 bilhões ativos, a Upstage lançou o Solar Mini 4.5 em disponibilidade geral (GA) em 3 de dezembro de 2026. A documentação especifica 34 bilhões de parâmetros no total, 3 bilhões ativos, contexto de 512 mil tokens (524 mil no OpenRouter), saída máxima de 128 mil tokens, limite temporal de conhecimento em agosto de 2026 e suporte a inglês, coreano e japonês. As chamadas para solar-mini-4-5-preview e solar-mini-4 são encaminhadas automaticamente para solar-mini-4-5-261203. A versão fixa solar-mini-4-260922 continua disponível até 30 de dezembro de 2026 (KST). O desconto de lançamento de 90%, com tarifas de US$ 0,01 por milhão de tokens de entrada e US$ 0,04 por milhão de tokens de saída, vale até 15 de dezembro de 2026 (UTC).

O Upstage Solar Mini 4.5 (solar-mini-4-5-261203) é um modelo de linguagem com arquitetura de mistura de especialistas (Mixture of Experts, MoE), com 34 bilhões de parâmetros no total e 3 bilhões ativos. A Upstage o lançou em disponibilidade geral em 3 de dezembro de 2026.

**Também conhecido como:** Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## Fatos principais

- **Desenvolvedora:** Upstage [1]
- **Data de lançamento em disponibilidade geral:** 3 de dezembro de 2026 (prévia em 23 de novembro) [3]
- **Parâmetros (GA):** 34 bilhões no total e 3 bilhões ativos (MoE) [2]
- **Contexto e saída:** 512 mil tokens de contexto (524 mil no OpenRouter) e 128 mil de saída [2]
- **Tarifas promocionais:** US$ 0,01 para entrada e US$ 0,04 para saída (até 15 de dezembro, UTC) [1]
- **Tarifas padrão:** US$ 0,10 para entrada, US$ 0,40 para saída e US$ 0,01 para entrada em cache [2]

## Dados básicos

- **Desenvolvedora:** Upstage [1]
- **Lançamento da prévia:** 23 de novembro de 2026 [3]
- **Lançamento em disponibilidade geral:** 3 de dezembro de 2026 (solar-mini-4-5-261203) [3]
- **Parâmetros:** 34 bilhões no total e 3 bilhões ativos (a prévia indicava 35 bilhões no total) [2]
- **Janela de contexto:** 512 mil tokens (524 mil no OpenRouter) [5]
- **Idiomas:** Inglês, coreano e japonês [2]
- **Limite temporal de conhecimento:** Agosto de 2026 [2]

## Transição da prévia para a disponibilidade geral

A Upstage apresentou inicialmente o Solar Mini 4.5 como `solar-mini-4-5-preview` em 23 de novembro de 2026. Os materiais da prévia descreviam um modelo MoE com 35 bilhões de parâmetros no total e 3 bilhões ativos.[1][3] Em 3 de dezembro de 2026, a Upstage lançou o modelo em disponibilidade geral com o identificador de versão `solar-mini-4-5-261203` e o alias `solar-mini-4-5`.[2][3]

A documentação oficial da versão em disponibilidade geral especifica 34 bilhões de parâmetros no total, dos quais 3 bilhões são ativados por token, uma janela de contexto de 512 mil tokens (indicada como 524 mil no OpenRouter), uma saída máxima de 128 mil tokens, limite temporal de conhecimento em agosto de 2026 e suporte a inglês, coreano e japonês.[2][5] Segundo a Upstage, o modelo cabe em uma única GPU NVIDIA A100 de 80 GB com precisão FP8.[1]

## Roteamento da API, controles de raciocínio e descontinuações

Com o lançamento em disponibilidade geral, a Upstage marcou `solar-mini-4-5-preview` como obsoleto e configurou o encaminhamento automático tanto de `solar-mini-4-5-preview` quanto do alias antigo `solar-mini-4` para `solar-mini-4-5-261203`.[3] Os clientes que precisam da versão anterior ainda podem usar diretamente o identificador fixo `solar-mini-4-260922` até sua descontinuação definitiva em 30 de dezembro de 2026 (KST).[3] Nas APIs de chat e raciocínio, a Upstage restabeleceu o suporte a `reasoning_effort='minimal'`, além da opção `'none'` para desativar o raciocínio estendido, e documentou o suporte a chamadas estruturadas de ferramentas.[4][6][7]

## Tarifas e promoção de lançamento

As tarifas padrão do Solar Mini 4.5 são de US$ 0,10 por milhão de tokens de entrada, US$ 0,40 por milhão de tokens de saída e US$ 0,01 por milhão de tokens de entrada em cache.[2] Para marcar o lançamento em disponibilidade geral, a Upstage e o OpenRouter oferecem um desconto promocional de 90% até 15 de dezembro de 2026 (UTC), reduzindo as tarifas para US$ 0,01 por milhão de tokens de entrada, US$ 0,04 por milhão de tokens de saída e US$ 0,001 por milhão de tokens de entrada em cache.[1][2][5]

## Resultados de avaliações divulgados e informações pendentes

Na publicação de 3 de dezembro de 2026 sobre o lançamento em disponibilidade geral, a Upstage informou uma pontuação de 82,4 no Terminal-Bench 2.1 e destacou que a versão prévia ficou em primeiro lugar entre os modelos com até 100 bilhões de parâmetros no Artificial Analysis Intelligence Index v5.0.1.[1] A Upstage informou que a divulgação das pontuações finais da versão em disponibilidade geral e de uma descrição detalhada da arquitetura está prevista para 8 de dezembro de 2026.[1] Em 7 de dezembro de 2026, as tabelas com os resultados finais das avaliações e os detalhes completos da arquitetura ainda não haviam sido publicados nem confirmados.

## Perguntas frequentes

### Por que a documentação da versão em disponibilidade geral indica 34 bilhões de parâmetros se a prévia indicava 35 bilhões?

Os materiais da prévia de 23 de novembro descreviam o modelo com 35 bilhões de parâmetros no total e 3 bilhões ativos. A documentação da versão em disponibilidade geral, de 3 de dezembro, especifica 34 bilhões de parâmetros no total e 3 bilhões ativos para solar-mini-4-5-261203. [1][2]

### O que acontece com as chamadas de API que usam solar-mini-4 ou solar-mini-4-5-preview?

As chamadas feitas com ambos os aliases são encaminhadas automaticamente para solar-mini-4-5-261203. Os aplicativos que ainda precisam do modelo anterior devem chamar explicitamente solar-mini-4-260922, que permanece disponível até 30 de dezembro de 2026 (KST). [3]

### Até quando vale o desconto de lançamento de 90% do Solar Mini 4.5?

O desconto de 90% vale até 15 de dezembro de 2026 (UTC) no Upstage Console e no OpenRouter. As tarifas promocionais são de US$ 0,01 por milhão de tokens de entrada, US$ 0,04 por milhão de tokens de saída e US$ 0,001 por milhão de tokens de entrada em cache. Após essa data, aplicam-se as tarifas padrão. [1][2][5]

### Os resultados finais das avaliações do Solar Mini 4.5 em disponibilidade geral já foram publicados?

No lançamento, a Upstage divulgou uma pontuação de 82,4 no Terminal-Bench 2.1. A divulgação dos resultados completos das avaliações da versão em disponibilidade geral e de uma descrição detalhada da arquitetura está prevista para 8 de dezembro de 2026. [1]

## Frases citáveis

- A Upstage lançou o Solar Mini 4.5 em disponibilidade geral em 3 de dezembro de 2026 como solar-mini-4-5-261203, com 34 bilhões de parâmetros no total e 3 bilhões ativos. A prévia indicava 35 bilhões de parâmetros no total. [1][2][3]
- As chamadas para solar-mini-4-5-preview e para o alias solar-mini-4 são encaminhadas automaticamente para solar-mini-4-5-261203. A versão fixa solar-mini-4-260922 pode ser chamada até 30 de dezembro de 2026 (KST). [3]
- O Upstage Console e o OpenRouter oferecem um desconto promocional de 90% até 15 de dezembro de 2026 (UTC), com tarifas de US$ 0,01 por milhão de tokens de entrada, US$ 0,04 por milhão de tokens de saída e US$ 0,001 por milhão de tokens de entrada em cache. [1][2][5]
- Em 7 de dezembro de 2026, ainda não haviam sido confirmados os resultados finais das avaliações da versão em disponibilidade geral e os detalhes completos da arquitetura, cuja divulgação pela Upstage está prevista para 8 de dezembro de 2026. [1]

## Linha do tempo

- 2026-11-23: A Upstage lança solar-mini-4-5-preview, então descrito como um modelo MoE com 35 bilhões de parâmetros no total e 3 bilhões ativos. [1][3]
- 2026-12-03: A Upstage lança o Solar Mini 4.5 em disponibilidade geral (solar-mini-4-5-261203), com 34 bilhões de parâmetros no total, 3 bilhões ativos e uma janela de contexto de 512 mil tokens. O lançamento inclui o encaminhamento automático das chamadas para o identificador da prévia e para o alias solar-mini-4, além de um desconto de 90% até 15 de dezembro (UTC). [1][2][3][5]
- 2026-12-30: Data prevista (KST) para a descontinuação definitiva da versão fixa anterior solar-mini-4-260922. [3]

## Fontes

1. Solar Mini 4.5 Official Release Blog. Upstage. publicado 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (verificado 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (verificado 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/resources/changelog (verificado 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (verificado 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. publicado 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (verificado 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (verificado 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (verificado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "Upstage Solar Mini 4.5." Versão 8d310544, 2026-12-07. https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5)
