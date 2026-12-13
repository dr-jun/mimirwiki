---
title: "Clef 2 (Cloudflare)"
subtitle: "Modelo de decisão multimodal de segunda geração com pesos abertos da Cloudflare no Workers AI"
canonical_url: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
language: pt
page_class: entity
revision_sha256: 2ae5b2cefacd4c9bbdb103f3a0fb1ec360374b340cdb5d02c96ad5e7099ccb6d
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/pt/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/pt/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/cloudflare-clef-2](https://mimirwiki.com/pt/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Lançado pela Cloudflare em 11 de dezembro de 2026, o Clef 2 baseia-se em uma arquitetura Qwen4 de mistura de especialistas (MoE) com pesos abertos sob a licença Apache 2.0 no Hugging Face. Ele utiliza a mesma API System One e a mesma cobrança de 0,24 dólar por milhão de tokens de entrada (com custo zero para tokens de saída) que o Clef de primeira geração, amplia a entrada multimodal de 4 para até 32 imagens por solicitação em uma janela de contexto de 65.536 tokens e destina-se a cargas de trabalho de classificação, roteamento, chamada de ferramentas e raciocínio estruturado.

Clef 2 (@cf/cloudflare/clef-2) é o modelo de decisão multimodal de segunda geração com pesos abertos da Cloudflare, lançado em 11 de dezembro de 2026 no Workers AI para avaliar texto, JSON e até 32 imagens por solicitação e retornar probabilidades tipadas entre opções predefinidas em uma única passagem.

**Também conhecido como:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Fatos principais

- **Desenvolvedor:** Cloudflare [1]
- **Data de lançamento:** 11 de dezembro de 2026 [1]
- **ID do modelo no Workers AI:** @cf/cloudflare/clef-2 [2]
- **Arquitetura e licença:** Qwen4 MoE; pesos abertos Apache 2.0 [1]
- **Preço no Workers AI:** US$ 0,24 / 1M tokens de entrada (US$ 0 saída) (em 2026-12-13) [2]

## Dados básicos

- **Desenvolvedor:** Cloudflare [1]
- **ID do modelo:** @cf/cloudflare/clef-2 [2]
- **Arquitetura base:** Qwen4 de mistura de especialistas (MoE) [1]
- **Licença:** Apache 2.0 [3]
- **Janela de contexto:** 65.536 tokens [2]
- **Limite de imagens:** Até 32 imagens por solicitação [1]

## Arquitetura do modelo e lançamento

A Cloudflare apresentou o Clef 2 (`@cf/cloudflare/clef-2`) em 11 de dezembro de 2026, dando sequência ao lançamento em 1 de outubro de 2026 dos modelos de decisão de primeira geração Clef e Clef-flash.[1][4] Ao contrário dos modelos de chat abertos que geram texto livre, um modelo de decisão recebe um estado (texto, JSON ou imagens) junto com um esquema de perguntas tipadas e retorna distribuições de probabilidade sobre todas as opções permitidas em uma única passagem.[2][5]

O Clef 2 passa a adotar uma arquitetura Qwen4 de mistura de especialistas (`qwen4_moe`) e é publicado com pesos abertos no Hugging Face (`Cloudflare/clef-2`) sob a licença Apache 2.0, além de estar disponível de forma hospedada no Cloudflare Workers AI (sem retenção de dados) e por roteamento de terceiros via OpenRouter.[1][2][3][7]

## Entradas multimodais, limites da API e cobrança

O Clef 2 utiliza a mesma API de modelos de decisão System One do Clef de primeira geração e oferece suporte a uma janela de contexto de 65.536 tokens.[1][2][5] Sua capacidade multimodal passa de 4 imagens no Clef original para até 32 imagens por solicitação ao avaliar um conjunto compartilhado de fotos, páginas de documentos ou capturas de tela, enquanto a nota de lançamento da Cloudflare recomenda um limite de 12 imagens quando respostas separadas por imagem são necessárias.[1][2] A API de modelos de decisão suporta até 64 perguntas em uma única solicitação.[5]

No Workers AI, o Clef 2 custa US$ 0,24 por milhão de tokens de entrada, sem cobrança por tokens de saída.[1][2][6] As imagens são redimensionadas para múltiplos de 32 pixels (escaladas entre aproximadamente 65.000 pixels e 1 megapixel) e cobradas como blocos de 32x32 pixels mais 3 tokens de fronteira, com teto de 1.024 tokens por imagem.[2]

## Benchmarks do fornecedor e alegações de velocidade

Em seu registro de alterações de lançamento de 11 de dezembro de 2026, a Cloudflare informou que o Clef 2 responde tipicamente em cerca de 100 milissegundos e opera até 2,7 vezes mais rápido que o Clef de primeira geração em entradas longas.[1] Na lista de benchmarks divulgada pela Cloudflare, o Clef 2 registrou ganhos em relação à primeira geração em classificação, raciocínio e chamada de ferramentas, incluindo 99,4 em BFCL case exact, 96,7 de precisão em When2Call (ante 72,5), 99,8 de precisão em PhishNChips (ante 79,4), 91,0 de precisão em MMLU-Pro (ante 66,0) e 94,9 de precisão em MuSR (ante 83,8).[1]

A Cloudflare também comparou o Clef 2 com modelos de decisão concorrentes, como Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 e Google Gemini Decision 1 em avaliações selecionadas.[1]

## Escopo da verificação independente

Todos os números de latência (resposta típica de ~100 ms e aceleração de até 2,7x em entradas longas) e as pontuações de benchmark publicados no lançamento provêm da própria suíte de avaliação da Cloudflare.[1] Em 13 de dezembro de 2026, benchmarks independentes de terceiros em cargas de trabalho de produção, diferentes quantidades de imagens e volumes reais de tráfego ainda não haviam sido confirmados, e a precisão e a latência reais dependem do desenho da tarefa e do tamanho da solicitação.[1][2]

## Perguntas frequentes

### O que é o Cloudflare Clef 2?

Clef 2 (@cf/cloudflare/clef-2) é o modelo de decisão multimodal de segunda geração com pesos abertos da Cloudflare no Workers AI, que lê texto, JSON e até 32 imagens e retorna probabilidades de opções para perguntas tipadas em uma única passagem. [1][2]

### Qual arquitetura e licença o Clef 2 utiliza?

O Clef 2 é construído sobre uma arquitetura Qwen4 de mistura de especialistas (MoE) e seus pesos são publicados no Hugging Face sob a licença Apache 2.0. [1][3]

### Quanto custa o Clef 2 no Cloudflare Workers AI?

Em 13 de dezembro de 2026, o Workers AI cobra US$ 0,24 por milhão de tokens de entrada pelo Clef 2, sem cobrança por tokens de saída; as imagens de entrada são convertidas em tokens de entrada com limite de 1.024 tokens por imagem. [2][6]

### Quantas imagens o Clef 2 pode processar em uma solicitação?

O Clef 2 aceita até 32 imagens por solicitação (ante 4 no Clef de primeira geração), com a nota de lançamento da Cloudflare orientando o uso de até 12 imagens por solicitação quando respostas separadas por imagem forem necessárias. [1][2]

## Frases citáveis

- A Cloudflare lançou o Clef 2 (@cf/cloudflare/clef-2) em 11 de dezembro de 2026 no Workers AI com pesos abertos Apache 2.0 no Hugging Face baseados em uma arquitetura Qwen4 de mistura de especialistas. [1][2][3]
- O Clef 2 suporta uma janela de contexto de 65.536 tokens e até 32 imagens por solicitação (com 12 imagens indicadas para respostas separadas por imagem), enquanto a API de modelos de decisão processa até 64 perguntas por solicitação. [1][2][5]
- O Workers AI cobra pelo Clef 2 US$ 0,24 por milhão de tokens de entrada com custo zero para tokens de saída, limitando cada imagem tokenizada a 1.024 tokens de entrada. [1][2][6]
- Os benchmarks de lançamento da Cloudflare relatam latência típica de cerca de 100 ms e grandes ganhos de precisão sobre o Clef de primeira geração em tarefas como When2Call, PhishNChips, MMLU-Pro e MuSR. [1]

## Linha do tempo

- 2026-10-01: A Cloudflare apresenta seus modelos de decisão de primeira geração com pesos abertos, Clef e Clef-flash, no Workers AI. [4]
- 2026-12-08: A Cloudflare cria o repositório de modelo com pesos abertos Cloudflare/clef-2 no Hugging Face sob a licença Apache 2.0. [3]
- 2026-12-11: A Cloudflare lança o Clef 2 (@cf/cloudflare/clef-2) no Workers AI com arquitetura base Qwen4 MoE, suporte a 32 imagens e listagem no OpenRouter. [1][2][7]

## Fontes

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. publicado 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (verificado 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (verificado 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). publicado 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (verificado 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. publicado 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (verificado 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. publicado 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (verificado 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. publicado 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (verificado 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. publicado 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (verificado 2026-12-13; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Clef 2 (Cloudflare)." Versão 2ae5b2ce, 2026-12-13. https://mimirwiki.com/pt/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/cloudflare-clef-2](https://mimirwiki.com/pt/wiki/cloudflare-clef-2)
