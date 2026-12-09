---
title: "Amazon Chronos-3"
subtitle: "Família de modelos fundacionais da Amazon para previsão probabilística de séries temporais, sob a licença Apache 2.0"
canonical_url: https://mimirwiki.com/pt/wiki/amazon-chronos-3
language: pt
page_class: entity
revision_sha256: a57eeebdcd40491500a2ee241c57307f489b52e9ac96e090b9d69a8ab8e8ef9f
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/pt/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/pt/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/pt/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/pt/wiki/amazon-chronos-3](https://mimirwiki.com/pt/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Disponível em cinco tamanhos, do chronos-3-tiny (25 milhões de parâmetros) ao chronos-3-large (1,5 bilhão), o Chronos-3 faz previsões zero-shot univariadas, multivariadas e com covariáveis. Em relação ao Chronos-2, amplia o contexto máximo de 8.192 para 32.768 passos e passa de 21 para 103 níveis de quantis (de 0,001 a 0,999). Acrescenta orientação em linguagem natural por meio de um LLM separado que converte descrições de eventos em texto estruturado, além da previsão direta de distribuições para estatísticas agregadas (soma, máximo e mínimo). A publicação no blog, a tag v3.0.0 no GitHub, o pacote 3.0.0 no PyPI e as fichas dos modelos no Hugging Face são datados de 4 de dezembro de 2026. A entrada na seção News do README é de 6 de dezembro de 2026.

Amazon Chronos-3 é uma família de modelos fundacionais de séries temporais (TSFM) com pesos abertos para previsão probabilística, lançada pela Amazon Science em dezembro de 2026 sob a licença Apache 2.0.

**Também conhecido como:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## Fatos principais

- **Desenvolvedor:** Amazon Science [1]
- **Data de lançamento:** 4 de dezembro de 2026 (6 de dezembro na seção News do README) [2]
- **Licença:** Apache 2.0 [2]
- **Tamanhos dos modelos:** 5 tamanhos (25 milhões, 46 milhões, 156 milhões, 473 milhões e 1,5 bilhão de parâmetros) [2]
- **Contexto máximo:** 32.768 passos [5]
- **Níveis de quantis:** 103 níveis (de 0,001 a 0,999) [1]

## Dados básicos

- **Desenvolvedor:** Amazon Science [1]
- **Lançamento inicial:** 4 de dezembro de 2026 (v3.0.0) [3]
- **Predecessores:** Chronos (2024) e Chronos-2 [7]
- **Tamanhos dos modelos:** De tiny (25 milhões de parâmetros) a large (1,5 bilhão) [2]
- **Comprimento do contexto:** Até 32.768 passos [5]
- **Quantis:** 103 níveis (de 0,001 a 0,999) [1]
- **Licença:** Apache 2.0 [2]

## Visão geral e datas de lançamento

Com base na abordagem original do Chronos para séries temporais, apresentada no arXiv em março de 2024 (arXiv:2403.07815), e na de seu sucessor, o Chronos-2, a Amazon Science lançou o Chronos-3 como uma família de modelos com pesos abertos sob a licença Apache 2.0.[1][7] O anúncio no blog da Amazon Science, a tag de lançamento `v3.0.0` do `chronos-forecasting` no GitHub, o pacote `3.0.0` no PyPI e as fichas dos modelos no Hugging Face são datados de 4 de dezembro de 2026. A entrada na seção News do README do repositório no GitHub traz a data de 6 de dezembro de 2026.[1][2][3][4][5][6]

## Variantes dos modelos e especificações ampliadas

O Chronos-3 está disponível em cinco tamanhos para implantação em ambientes que vão da computação de borda aos centros de dados: `chronos-3-tiny` (25 milhões de parâmetros, 49,5 MB), `chronos-3-mini` (46 milhões, 92,9 MB), `chronos-3-small` (156 milhões, 311 MB), `chronos-3-base` (473 milhões, 947 MB) e `chronos-3-large` (1,5 bilhão, 3,02 GB).[2][5][6] Os modelos permitem previsões probabilísticas zero-shot univariadas, multivariadas e com covariáveis. Em relação ao Chronos-2, o Chronos-3 quadruplica a janela máxima de contexto, de 8.192 para 32.768 passos de tempo, e aumenta a resolução das previsões probabilísticas de 21 para 103 níveis de quantis, de 0,001 a 0,999.[1][2][5]

## Orientação em linguagem natural e previsões agregadas

O Chronos-3 introduz dois recursos principais. O primeiro, a orientação em linguagem natural, permite incorporar informações qualitativas sobre feriados, promoções ou interrupções no fornecimento. No fluxo da Amazon, um modelo de linguagem de grande porte (LLM) separado converte descrições de eventos em texto livre em representações textuais estruturadas, que o Chronos-3 processa junto com o histórico numérico.[1][2]

O segundo permite prever diretamente distribuições de probabilidade para estatísticas calculadas ao longo do horizonte de previsão, como a soma, o máximo ou o mínimo. Isso dispensa a agregação posterior, por Monte Carlo, das amostras geradas para cada passo.[1][2][5]

## Limitações atuais e questões em aberto

Na documentação de lançamento, a Amazon indica que o suporte a ajuste fino (fine-tuning) do Chronos-3 estará disponível em breve. Na versão 3.0.0 do `chronos-forecasting`, a inferência zero-shot é o principal modo de uso com suporte.[2][3] Como a orientação em linguagem natural depende de um LLM externo para estruturar notas sobre o domínio de aplicação antes de encaminhá-las ao Chronos-3, permaneciam sem confirmação, em 7 de dezembro de 2026, a precisão em condições reais de produção, a latência e o custo de ponta a ponta, a sensibilidade a erros de conversão do LLM e o cronograma exato para disponibilizar o ajuste fino.[1][2]

## Perguntas frequentes

### Como funciona a orientação em linguagem natural no Chronos-3?

Um LLM separado converte descrições em texto livre de eventos, como feriados ou promoções, em texto estruturado. O Chronos-3 processa esse texto junto com a série temporal numérica para ajustar sua previsão probabilística. [1][2]

### É possível fazer ajuste fino do Chronos-3 na versão 3.0.0?

Ainda não. A documentação de lançamento da Amazon indica que o suporte a ajuste fino estará disponível em breve. A versão 3.0.0 é voltada à previsão zero-shot univariada, multivariada e com covariáveis. [2][3]

### Quais são os tamanhos dos modelos da família Chronos-3?

O Chronos-3 está disponível em cinco checkpoints sob a licença Apache 2.0: tiny (25 milhões de parâmetros, 49,5 MB), mini (46 milhões, 92,9 MB), small (156 milhões, 311 MB), base (473 milhões, 947 MB) e large (1,5 bilhão, 3,02 GB). [2][5][6]

### Quais são as melhorias do Chronos-3 em relação ao Chronos-2?

O Chronos-3 amplia o contexto máximo de 8.192 para 32.768 passos, aumenta a resolução dos quantis de 21 para 103 níveis (de 0,001 a 0,999) e acrescenta orientação em linguagem natural e previsões agregadas diretas. [1][2][5]

## Frases citáveis

- O Amazon Chronos-3 foi lançado sob a licença Apache 2.0 em cinco tamanhos: tiny (25 milhões de parâmetros), mini (46 milhões), small (156 milhões), base (473 milhões) e large (1,5 bilhão). [2][5][6]
- O Chronos-3 amplia o contexto máximo de 8.192 passos no Chronos-2 para 32.768 e fornece previsões em 103 níveis de quantis, de 0,001 a 0,999, ante 21 níveis no Chronos-2. [1][2][5]
- O Chronos-3 acrescenta orientação em linguagem natural, com um LLM externo que converte descrições de eventos em texto estruturado, e previsões diretas para estatísticas agregadas (soma, máximo e mínimo). [1][2]
- Em 7 de dezembro de 2026, ainda estavam sem confirmação a precisão em produção diante de erros de conversão do LLM externo, o custo de ponta a ponta para servir as previsões e a data de disponibilização do ajuste fino do Chronos-3. [1][2]

## Linha do tempo

- 2024-03-12: Pesquisadores da Amazon publicam o artigo original sobre o Chronos (arXiv:2403.07815), que aborda arquiteturas de modelos de linguagem pré-treinados para previsão de séries temporais. [7]
- 2026-12-04: A Amazon Science publica o anúncio do Chronos-3 no blog, a versão v3.0.0 no GitHub, o pacote 3.0.0 no PyPI e cinco checkpoints dos modelos no Hugging Face sob a licença Apache 2.0. [1][3][4][5][6]
- 2026-12-06: O anúncio de lançamento do Chronos-3 é publicado na seção News do README do repositório chronos-forecasting no GitHub. [2]

## Fontes

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. publicado 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (verificado 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). publicado 2026-12-06. https://github.com/amazon-science/chronos-forecasting (verificado 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). publicado 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (verificado 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). publicado 2026-12-04. https://pypi.org/project/chronos-forecasting/ (verificado 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). publicado 2026-12-04. https://huggingface.co/amazon/chronos-3-base (verificado 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). publicado 2026-12-04. https://huggingface.co/amazon/chronos-3-large (verificado 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. publicado 2024-03-12. https://arxiv.org/abs/2403.07815 (verificado 2026-12-07; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Amazon Chronos-3." Versão a57eeebd, 2026-12-07. https://mimirwiki.com/pt/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/pt/wiki/amazon-chronos-3](https://mimirwiki.com/pt/wiki/amazon-chronos-3)
