---
title: "FLUNG 8B"
subtitle: "Modelo de fluxo de linguagem da Black Forest Labs que gera texto por remoção iterativa e paralela de ruído em blocos de 128 tokens"
canonical_url: https://mimirwiki.com/pt/wiki/flung-8b
language: pt
page_class: entity
revision_sha256: a5f726eb83121cc1fe6326cdd9edba8d1ab9306bb31039ffba75e1937167c860
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/flung-8b.md
  txt: https://mimirwiki.com/pt/wiki/flung-8b.txt
  json: https://mimirwiki.com/pt/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/pt/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/pt/wiki/flung-8b](https://mimirwiki.com/pt/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B é um modelo de fluxo de linguagem com pesos abertos, treinado do zero pela Black Forest Labs com cerca de 1 trilhão de tokens de texto de código aberto e lançado em 3 de dezembro de 2026 sob a licença CC-BY-NC-4.0. Enquanto modelos autorregressivos geram um token por passagem direta, o FLUNG 8B remove ruído em paralelo em blocos de 128 tokens. Nos testes dos desenvolvedores, atingiu de 2 a 4 tokens por passagem direta e até 6,5 com parada antecipada.

FLUNG 8B, cujo nome combina FLUx e laNGuage, é um modelo de fluxo de linguagem desenvolvido pela empresa alemã Black Forest Labs e lançado em 3 de dezembro de 2026. O modelo gera texto refinando iterativamente, em paralelo, blocos de 128 tokens por meio de correspondência variacional de fluxo (variational flow matching).

**Também conhecido como:** FLUNG, Black Forest Labs FLUNG 8B

## Fatos principais

- **Desenvolvedora:** Black Forest Labs (Alemanha) [1]
- **Data de lançamento:** 2026-12-03 (arXiv:2612.06003) (em 2026-12-08) [4]
- **Método de treinamento:** Correspondência variacional de fluxo (cerca de 1 trilhão de tokens de dados abertos) [4]
- **Tamanho do bloco e velocidade:** Blocos de 128 tokens, com até 6,5 tok/fwd com parada antecipada (em 2026-12-03) [1]
- **Licença:** CC-BY-NC-4.0 (uso não comercial) (em 2026-12-08) [6]

## Dados básicos

- **Desenvolvedora:** Black Forest Labs [1]
- **Data de lançamento:** 2026-12-03 [1]
- **Tipo de modelo:** Modelo de fluxo de linguagem (correspondência variacional de fluxo) [4]
- **Dados de treinamento:** Cerca de 1 trilhão de tokens (somente dados de código aberto) [4]
- **Tamanho do bloco:** 128 tokens [1]
- **Taxa de geração em paralelo:** 2 a 4 tok/fwd (4,8 a 6,5 com parada antecipada) [1]
- **Licença:** CC-BY-NC-4.0 [6]
- **Preprint e pesos:** arXiv:2612.06003 / Hugging Face [2]

## Diferenças entre o FLUNG 8B e os modelos de linguagem autorregressivos

Os grandes modelos de linguagem autorregressivos convencionais geram texto sequencialmente, produzindo um único token por passagem direta pela rede neural.[1] Apresentado pela Black Forest Labs em 3 de dezembro de 2026 junto com o preprint `arXiv:2612.06003`, o FLUNG 8B (FLUx + laNGuage) é um modelo de fluxo de linguagem treinado do zero por correspondência variacional de fluxo com cerca de 1 trilhão de tokens de texto de código aberto.[1][4]

Durante a geração, o FLUNG 8B remove iterativamente o ruído de blocos de 128 tokens em paralelo, em contraste com a previsão de um token por vez.[1] Segundo a Black Forest Labs, em uma comparação controlada com modelos de 1 bilhão de parâmetros, usando os mesmos dados, tokenizador e recursos computacionais, o modelo de fluxo preservou melhor a qualidade durante a decodificação paralela do que os modelos de difusão discreta usados como referência.[1][4]

## Testes dos desenvolvedores e tokens por passagem direta

Na avaliação da Black Forest Labs, a métrica de tokens por passagem direta (tok/fwd) mede quantos tokens de saída são gerados, em média, a cada passagem pela rede neural ao processar um bloco de 128 tokens. Modelos autorregressivos produzem 1 tok/fwd.[1] Com 64 etapas de remoção de ruído por bloco de 128 tokens, o FLUNG 8B gera cerca de 2 tok/fwd, chegando a cerca de 4 tok/fwd com 32 etapas. Interromper o processamento assim que a saída do bloco se estabiliza eleva a taxa a 4,8 tok/fwd com um máximo de 64 etapas e a até 6,5 tok/fwd com um máximo de 32 etapas. A destilação reduziu em até 13 vezes o número de passagens diretas em relação ao modelo professor completo.[1][4]

Em testes de matemática, programação e seguimento de instruções, a Black Forest Labs relata que o FLUNG 8B iguala ou supera modelos anteriores de difusão discreta de código aberto. O FLUNG 8B iguala ou supera o iLLaDA 8B no GSM8K e em programação, mas fica atrás dele no MATH. No MT-Bench, iguala o LLaDA e o Dream, mas fica atrás do LLaDA 1.5 e do iLLaDA 8B.[1]

## Pesos publicados, configuração e termos da licença

Entre 3 e 4 de dezembro de 2026, a Black Forest Labs publicou no Hugging Face (`black-forest-labs/flung-8b`) os pesos do FLUNG 8B, a configuração do modelo (`config.json`) e a documentação de uso.[2][3][5] Os pesos são distribuídos sob a licença Creative Commons Atribuição-NãoComercial 4.0 Internacional (`cc-by-nc-4.0`), que permite o uso em pesquisa e para fins não comerciais, sem autorizar a implantação comercial irrestrita.[2][6]

## Avaliações independentes ainda não confirmadas

Até 8 de dezembro de 2026, ainda não havia confirmação independente dos resultados apresentados no artigo e na publicação do blog da Black Forest Labs sobre a qualidade do texto gerado pelo FLUNG 8B, a latência medida em tempo real e o custo de disponibilizar o modelo em hardware convencional, nem sobre as vantagens e desvantagens práticas em relação a modelos autorregressivos otimizados.[1][4]

## Perguntas frequentes

### Qual é a diferença entre o FLUNG 8B e os modelos de linguagem autorregressivos?

Os modelos autorregressivos geram um token por passagem direta, em sequência. O FLUNG 8B é um modelo de fluxo de linguagem treinado por correspondência variacional de fluxo que remove ruído em paralelo de blocos de 128 tokens ao longo de várias etapas. [1][4]

### O que a métrica de tokens por passagem direta (tok/fwd) mede no FLUNG 8B?

A métrica indica o número médio de tokens gerados por passagem pela rede neural. Nos testes dos desenvolvedores, o FLUNG 8B gera 2 tok/fwd com 64 etapas por bloco de 128 tokens, 4 tok/fwd com 32 etapas e até 6,5 tok/fwd com parada antecipada. [1]

### Os pesos do FLUNG 8B podem ser usados comercialmente?

Não. O repositório do Hugging Face distribui os pesos do FLUNG 8B sob a licença CC-BY-NC-4.0, que restringe seu uso a fins não comerciais. [2][6]

### O treinamento do FLUNG 8B partiu de um modelo autorregressivo?

Não. Segundo a Black Forest Labs, o FLUNG 8B foi treinado do zero por correspondência variacional de fluxo, com cerca de 1 trilhão de tokens provenientes exclusivamente de dados de código aberto. [1][4]

## Frases citáveis

- A Black Forest Labs lançou o FLUNG 8B e publicou o preprint técnico arXiv:2612.06003 em 3 de dezembro de 2026. [1][4]
- O FLUNG 8B foi treinado do zero por correspondência variacional de fluxo com cerca de 1 trilhão de tokens de texto de código aberto. [4]
- Nos experimentos dos desenvolvedores, o FLUNG 8B remove ruído em paralelo de blocos de 128 tokens e atinge 2 tok/fwd com 64 etapas, 4 tok/fwd com 32 etapas e até 6,5 tok/fwd com parada antecipada. [1]
- Segundo a Black Forest Labs, a destilação do FLUNG reduz em até 13 vezes o número de passagens diretas em relação ao modelo completo. [1][4]
- Os pesos do FLUNG 8B disponíveis no Hugging Face são distribuídos sob a licença de uso não comercial CC-BY-NC-4.0. [2][6]

## Linha do tempo

- 2026-12-03: A Black Forest Labs anuncia o FLUNG 8B e publica o preprint técnico arXiv:2612.06003. [1][4]
- 2026-12-04: Os pesos do modelo, o arquivo config.json e os arquivos da licença CC-BY-NC-4.0 são publicados no Hugging Face (black-forest-labs/flung-8b). [3][5][6]

## Fontes

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. publicado 2026-12-03. https://bfl.ai/research/flung (verificado 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). publicado 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (verificado 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). publicado 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (verificado 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). publicado 2026-12-03. https://arxiv.org/abs/2612.06003 (verificado 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). publicado 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (verificado 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). publicado 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (verificado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "FLUNG 8B." Versão a5f726eb, 2026-12-08. https://mimirwiki.com/pt/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/pt/wiki/flung-8b](https://mimirwiki.com/pt/wiki/flung-8b)
