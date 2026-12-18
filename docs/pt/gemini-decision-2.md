---
title: "Gemini Decision 2"
subtitle: "Modelo de decisão multimodal do Google DeepMind que gera pontuações de probabilidade e rubrica em passagem única em texto, imagens, áudio, vídeo e PDFs"
canonical_url: https://mimirwiki.com/pt/wiki/gemini-decision-2
language: pt
page_class: entity
revision_sha256: 8a878f4f8b29760253cf0eb75d89848d63b93b972226fbb90c557c5ee2470436
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/pt/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/pt/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/pt/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  ru: https://mimirwiki.com/ru/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/gemini-decision-2](https://mimirwiki.com/pt/wiki/gemini-decision-2)

# Gemini Decision 2

> Anunciado em 15 de dezembro de 2026 como o sucessor do Gemini Decision 1 (lançado em 11 de novembro de 2026), o Gemini Decision 2 oferece suporte a três tipos de perguntas (sim/não, múltipla escolha e pontuação por rubrica) por US$ 0,10 por 1 milhão de tokens de entrada e taxas de zero tokens de saída. Disponível por meio da API Gemini Decisions no Google AI Studio, do Gemini para empresas (visualização pública) e de gateways como o Vercel AI Gateway, ele exige que os desenvolvedores recalibrem os limites de probabilidade ao fazer a atualização.

O Gemini Decision 2 é um modelo de decisão de IA multimodal lançado pelo Google DeepMind que avalia uma entrada compartilhada (texto, imagem, áudio, vídeo ou PDF) em relação a perguntas de classificação ou rubricas definidas pelo usuário e retorna pontuações de probabilidade estruturadas em uma única passagem, sem gerar texto livre.

**Também conhecido como:** Google Gemini Decision 2, google/gemini-decision-2

## Fatos principais

- **Desenvolvedor:** Google DeepMind [1]
- **Data de Lançamento:** 15 de dezembro de 2026 (em 2026-12-17) [1]
- **Entradas Suportadas:** Texto nativo, imagem, áudio, vídeo e PDF [1]
- **Preço da API:** US$ 0,10 por 1M de tokens de entrada; taxas de US$ 0 para tokens de saída (em 2026-12-16) [1]
- **Tipos de Perguntas:** Sim/não (booleano), múltipla escolha e pontuação por rubrica [6]

## Dados básicos

- **Nome do Modelo:** Gemini Decision 2 [1]
- **Desenvolvedor:** Google DeepMind [1]
- **Data de Lançamento:** 15 de dezembro de 2026 [1]
- **Predecessor:** Gemini Decision 1 (11 de novembro de 2026) [6]
- **Tipo de Saída:** Probabilidade em passagem única e pontuações de rubrica (sem prosa) [6]
- **Preços:** US$ 0,10 / 1M de tokens de entrada; tokens de saída gratuitos (camada gratuita no AI Studio) [6]
- **Disponibilidade:** Google AI Studio, Gemini para empresas (visualização), Vercel AI Gateway [1]

## Pontuação probabilística em passagem única versus chatbots generativos

Ao contrário dos chatbots conversacionais que geram respostas token por token, o Gemini Decision 2 lê uma entrada compartilhada (texto, imagem, áudio, vídeo ou PDF) junto com um conjunto fixo de perguntas definidas pelo usuário e gera pontuações de probabilidade estruturadas para cada opção em uma única passagem.[1][4][6] A API Decisions oferece suporte a três formatos de perguntas: julgamentos binários de sim/não, roteamento de múltipla escolha (`choice`) e pontuação numérica de rubrica (`score`).[4][5][6]

Em sua postagem de lançamento em 15 de dezembro de 2026, o Google DeepMind relatou que o Gemini Decision 2 obteve 13 pontos a mais do que o Gemini Decision 1 no Artificial Analysis Decision Index, operando com maior velocidade, e observou que mais de 30 bilhões de decisões haviam sido pontuadas por meio da API Gemini Decisions desde o lançamento do Decision 1 em 11 de novembro de 2026.[1][6]

## Modelo de preços, disponibilidade na plataforma e recalibração de limites

O Gemini Decision 2 mantém a estrutura de preços do Gemini Decision 1 de US$ 0,10 por 1 milhão de tokens de entrada com encargos de US$ 0 para tokens de saída (além de uma camada gratuita no Google AI Studio), cobrando os tokens de entrada compartilhados uma vez por solicitação, independentemente de quantas perguntas estejam anexadas; o processamento em lote e o cache de contexto não são suportados.[1][6]

| Integração / Aspecto | Comportamento Documentado | Fonte |
| --- | --- | --- |
| Plataformas Google | Disponível no Google AI Studio e em visualização pública via Gemini para empresas / Google Cloud | [1][2][3] |
| Gateways de Terceiros | Suportado via Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI e outros | [5][6] |
| Calibração de Limites | A Vercel observa que as probabilidades booleanas agora abrangem toda a faixa de 0 a 1 e a confiança da pontuação reflete o agrupamento de previsões, portanto, as equipes que realizarem a atualização devem revisar os limites existentes | [5] |

## Notas de avaliação técnica independente

Uma revisão técnica de 16 de dezembro de 2026 realizada pelo setor de Serviços de TI de Pesquisa da NYU Shanghai destacou que o Gemini Decision 2 empatou na pontuação máxima do Decision Index com uma latência de 123 ms, observando também que, a US$ 0,10 por milhão de tokens de entrada, ele custa cerca de 2,4 vezes mais do que um modelo concorrente empatado na mesma pontuação de benchmark.[6] Tanto a documentação do Google quanto as análises de terceiros enfatizam que a calibração de probabilidade e os limites de decisão dependem da tolerância a erros de cada implantação.[4][5]

## Escopo do Gemini Decision 2 e itens não verificados

Este artigo baseia-se no anúncio do Google DeepMind de 15 de dezembro de 2026, na documentação e nas notas de lançamento do Google Cloud Gemini Decision 2 e da Decisions API, no registro de alterações da Vercel de 15 de dezembro e na análise técnica da RITS da NYU Shanghai de 16 de dezembro.[1][2][3][4][5][6]

Até 17 de dezembro de 2026, as taxas de erro no mundo real específicas de domínio em implantações de produção de alto risco, auditorias de benchmark independentes de longo prazo e diferenças de preços ou modalidades em gateways de API de terceiros permanecem sem confirmação.[5][6]

## Perguntas frequentes

### Como o Gemini Decision 2 difere de um chatbot Gemini padrão?

Em vez de gerar respostas de texto palavra por palavra, o Gemini Decision 2 avalia uma entrada compartilhada em relação a perguntas fixas de sim/não, múltipla escolha ou rubrica e retorna pontuações de probabilidade em uma única passagem, sem taxas de tokens de saída. [1][6]

### Quais entradas e preços se aplicam ao Gemini Decision 2?

Ele suporta nativamente entradas de texto, imagem, áudio, vídeo e PDF por US$ 0,10 por 1 milhão de tokens de entrada e cobranças de US$ 0 por tokens de saída (com uma camada gratuita no Google AI Studio); os tokens de entrada compartilhados são cobrados uma vez por solicitação. [1][6]

### O que os desenvolvedores devem verificar ao atualizar a partir do Gemini Decision 1?

O registro de alterações da Vercel observa que, embora o formato da solicitação permaneça inalterado, as probabilidades booleanas agora abrangem toda a faixa de 0 a 1 e a confiança da pontuação reflete o agrupamento de previsões, portanto, os limites de probabilidade e confiança existentes devem ser verificados novamente. [5]

### Onde o Gemini Decision 2 está disponível?

Ele está disponível por meio da API Gemini Decisions no Google AI Studio, em visualização pública no Gemini para empresas / Google Cloud e por meio de integrações de terceiros, incluindo Vercel AI Gateway, LangChain e OpenRouter. [1][3][5][6]

## Frases citáveis

- Em 15 de dezembro de 2026, o Google DeepMind lançou o Gemini Decision 2, um modelo de decisão multimodal que oferece suporte a entradas nativas de texto, imagem, áudio, vídeo e PDF. [1][2]
- O Gemini Decision 2 avalia entradas compartilhadas em relação a perguntas fixas de sim/não, múltipla escolha ou pontuação por rubrica em uma única passagem por US$ 0,10 por 1 milhão de tokens de entrada e taxas de US$ 0 para tokens de saída. [1][4][6]
- O Google DeepMind relatou um ganho de 13 pontos no Artificial Analysis Decision Index em comparação com o Gemini Decision 1 e afirmou que mais de 30 bilhões de decisões foram pontuadas desde o lançamento da Decisions API em 11 de novembro de 2026. [1][6]
- A Vercel adicionou google/gemini-decision-2 ao AI Gateway em 15 de dezembro de 2026 e aconselhou os desenvolvedores a verificarem novamente os limites de probabilidade e confiança existentes ao migrar do Decision 1. [5]
- Até 17 de dezembro de 2026, as taxas de erro de produção em domínios especializados e a verificação independente em gateways de implantação de terceiros permanecem sem confirmação. [5][6]

## Linha do tempo

- 2026-11-11: O Google lança a API Gemini Decisions com o Gemini Decision 1. [6]
- 2026-12-15: O Google DeepMind lança o Gemini Decision 2 no Google AI Studio e no Gemini para empresas (visualização pública), com disponibilidade simultânea no Vercel AI Gateway. [1][3][5]

## Fontes

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). publicado 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (verificado 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (verificado 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. publicado 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (verificado 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (verificado 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. publicado 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (verificado 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. publicado 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (verificado 2026-12-17; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Gemini Decision 2." Versão 8a878f4f, 2026-12-17. https://mimirwiki.com/pt/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/gemini-decision-2](https://mimirwiki.com/pt/wiki/gemini-decision-2)
