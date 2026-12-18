---
title: "Mistral 5"
subtitle: "A familia de modelos MoE multimodais de pesos abertos NemoChonk da Mistral AI, lancada em previa com Nano e Flash"
canonical_url: https://mimirwiki.com/pt/wiki/mistral-5
language: pt
page_class: entity
revision_sha256: 80b3a51fb8d23aa956be4ad7468ac44b4e40017b513d330be82fc1469a54dcf6
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/mistral-5.md
  txt: https://mimirwiki.com/pt/wiki/mistral-5.txt
  json: https://mimirwiki.com/pt/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/pt/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/pt/wiki/mistral-5](https://mimirwiki.com/pt/wiki/mistral-5)

# Mistral 5

> Pre-treinados em conjunto com a NVIDIA atraves da Coalizao Nemotron, ambos os modelos de previa aceitam entradas de texto e imagem, produzem saidas de texto, suportam uma janela de contexto de 1 milhao de tokens e oferecem esforco de raciocinio ajustable (baixo, alto, maximo). O Mistral 5 Nano possui 95.2B parametros totais e 6.7B ativos para rodar em uma unica GPU H100 ou H200, enquanto o Mistral 5 Flash escala para 422.1B parametros totais e 24.1B ativos. Ambos utilizano a Licenca de Pesos Abertos do Ecossistema Mistral 5, exigindo um acordo comercial separado para fornecedores de Model-as-a-Service ou organizacoes que ultrapassem 1 bilhao de dolares em receita consecutiva de 12 meses.

O Mistral 5 (tambem apelidado de NemoChonks) e uma familia de modelos de IA de mistura de especialistas (MoE) multimodal de pesos abertos revelada em previa pela empresa francesa de IA Mistral AI em 17 de dezembro de 2026, comecando com o Mistral 5 Nano e o Mistral 5 Flash.

**Também conhecido como:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, Mistral 5 portugues

## Fatos principais

- **Desenvolvedor:** Mistral AI (pre-treinado em conjunto com a NVIDIA via Coalizao Nemotron) [2]
- **Data de lancamento da previa:** 17 de dezembro de 2026 (previas Nano e Flash) [1]
- **Tamanho do Mistral 5 Nano:** 95.2B totais / 6.7B parametros ativos (1x H100 ou H200) [2]
- **Tamanho do Mistral 5 Flash:** 422.1B totais / 24.1B parametros ativos (8x H100 / 4x H200 / 2x B200 ou B300) [3]
- **Contexto e modalidades:** Janela de contexto de 1M de tokens; entrada de texto e imagem, saida de texto [2]

## Dados básicos

- **Desenvolvedor:** Mistral AI (com NVIDIA) [1]
- **Data da previa:** 17 de dezembro de 2026 [1]
- **Modelos em previa:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **Arquitetura:** Mistura de Especialistas (MoE), tokenizador n4-v6 (~262k vocabulario) [2]
- **Janela de contexto:** 1.000.000 tokens [2]
- **Licenca:** Licenca de Pesos Abertos do Ecossistema Mistral 5 (MIT modificada) [4]

## Visao geral e previa de dezembro de 2026

Em 17 de dezembro de 2026, o laboratorio frances de IA Mistral AI anunciou a previa de sua familia de modelos Mistral 5, oficialmente apelidada de NemoChonks, lancando pesos abertos para o Mistral 5 Nano e o Mistral 5 Flash[1][6]. Ambos os modelos foram pre-treinados em conjunto com a NVIDIA atraves da Coalizao Nemotron e sao projetados para fornecer capacidades de raciocinio e programacao de classe de fronteira com pegadas de parametros ativos menores do que os modelos de fronteira de pesos abertos concorrentes[1][2][3]. Reportagens independentes do TechCrunch citaram o vice-presidente de ciencia da Mistral, Pierre Stock, afirmando que o lancamento chega quatro meses apos o Mistral Flash 4 e visa a competencia de pesos abertos contra os principais laboratorios de IA chineses, incluindo o DeepSeek[6].

## Arquitetura e especificacoes do modelo

Ambas as variantes de previa do Mistral 5 usam uma arquitetura de mistura de especialistas (MoE) esparsa com o tokenizador n4-v6 (aproximadamente 262.000 de vocabulario), aceitam entradas de texto e imagem para produzir saidas de texto, suportam uma janela de contexto de 1 milhao de tokens e expoem controles de esforco de raciocinio por requisicao (baixo, alto e maximo, padrao para alto)[2][3]. O Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) contem 95,2 bilhoes de parametros totais com 6,7 bilhoes de parametros ativos em precisao MXFP4 e esta dimensionado para servir em uma unica GPU NVIDIA H100 ou H200[2]. O Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) escala para 422,1 bilhoes de parametros totais com 24,1 bilhoes de parametros ativos, visando cargas de trabalho de agentes e programacao em varias etapas em hardware 8x H100, 4x H200, 2x B200 ou 2x B300[3]. A Mistral tambem publicou um repositorio dedicado no GitHub que suporta implantacao auto-hospedada de ambos os pontos de verificacao de previa[5].

## Licenca de Pesos Abertos do Ecossistema Mistral 5

Ao contrario dos lancamentos permissivos do Apache 2.0, as previas do Mistral 5 sao distribuidas sob a Licenca de Pesos Abertos do Ecossistema Mistral 5, uma versao modificada da licenca MIT[4]. A licenca permite uso gratuito, modificacao, ajuste fino e distribuicao para a maioria dos desenvolvedores, mas exige uma licenca comercial separada da Mistral antes de qualquer uso se o licenciado ou suas afiliadas operarem um negocio de Model-as-a-Service (expondo o modelo por meio de APIs ou endpoints hospedados onde terceiros controlam entradas, parametros ou dados de treinamento) ou gerarem mais de 1 bilhao de dolares em receita agregada em qualquer periodo consecutivo de 12 meses[4]. A licenca exclui produtos de usuario final cujas capacidades de modelo estejam embutidas apenas em recursos especificos da definicao de Model-as-a-Service e permite o uso atraves dos proprios servicos hospedados da Mistral sob seus termos separados[4].

## Aspectos nao confirmados e questoes em aberto

Em 18 de dezembro de 2026, a Mistral AI nao anunciou uma data de lancamento de disponibilidade geral para os pontos de verificacao finais do Mistral 5 apos a previa[1][2][3]. Medicoes de benchmark de terceiros independentes em diversas configuracoes de hardware e determinacoes legais especificas da organizacao sob a licenca modificada de pesos abertos permanecem nao confirmadas[4][6].

## Perguntas frequentes

### Qual e a diferenca entre o Mistral 5 Nano e o Mistral 5 Flash?

O Mistral 5 Nano tem 95.2B totais e 6.7B parametros ativos e cabe em uma unica GPU H100 ou H200, enquanto o Mistral 5 Flash tem 422.1B totais e 24.1B parametros ativos voltados para cargas de trabalho mais pesadas de agentes e programacao em configuracoes de multiplas GPUs. [2][3]

### Quais entradas e comprimento de contexto os modelos de previa do Mistral 5 suportam?

Tanto o Mistral 5 Nano quanto o Mistral 5 Flash aceitam entradas de texto e imagem, geram saidas de texto, suportam uma janela de contexto de 1 milhao de tokens e permitem esforco de raciocinio baixo, alto ou maximo por requisicao. [2][3]

### Quem colaborou com a Mistral AI no pre-treinamento do Mistral 5?

A Mistral AI pre-treinou em conjunto tanto o Mistral 5 Nano Preview quanto o Mistral 5 Flash Preview com a NVIDIA atraves da Coalizao Nemotron. [1][2][3]

### Qualquer empresa pode hospedar por conta propria o Mistral 5 gratuitamente?

A maioria dos desenvolvedores pode usar e modificar os pesos livremente sob a Licenca de Pesos Abertos do Ecossistema Mistral 5, mas fornecedores de Model-as-a-Service e organizacoes com mais de 1 bilhao de dolares em receita agregada consecutiva de 12 meses devem obter uma licenca comercial separada da Mistral. [4]

## Frases citáveis

- A Mistral AI revelou a familia de previa Mistral 5 (NemoChonk) em 17 de dezembro de 2026 com pesos abertos para o Mistral 5 Nano e o Mistral 5 Flash, pre-treinados em conjunto com a NVIDIA atraves da Coalizao Nemotron. [1][2][3]
- O Mistral 5 Nano Preview tem 95.2B totais e 6.7B parametros ativos e roda em uma GPU H100 ou H200, enquanto o Mistral 5 Flash Preview tem 422.1B totais e 24.1B parametros ativos. [2][3]
- Ambos os modelos de previa suportam uma janela de contexto de 1M de tokens, entrada de texto e imagem com saida de texto, o tokenizador n4-v6 (~262k vocabulario) e esforco de raciocinio ajustavel baixo/alto/maximo. [2][3]
- A Licenca de Pesos Abertos do Ecossistema Mistral 5 e uma licenca MIT modificada que exige um acordo comercial separado para fornecedores de Model-as-a-Service ou licenciados que ultrapassem 1 bilhao de dolares em receita agregada consecutiva de 12 meses. [4]

## Linha do tempo

- 2026-12-17: A Mistral AI anuncia as previas do Mistral 5 Nano e do Mistral 5 Flash (NemoChonks) em seu blog, Hugging Face e GitHub. [1][2][3][5][6]

## Fontes

1. Mistral 5. Nano and Flash. Mistral AI. publicado 2026-12-17. https://mistral.ai/news/mistral-5/ (verificado 2026-12-18; tier 3: official site)
2. Cartao do modelo Mistral 5 Nano - NemoChonk 95B (Previa). Mistral AI (Hugging Face). publicado 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (verificado 2026-12-18; tier 3: official site)
3. Cartao do modelo Mistral 5 Flash Preview (NemoChonk 422B). Mistral AI (Hugging Face). publicado 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (verificado 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (verificado 2026-12-18; tier 3: official site)
5. Repositorio oficial Mistral5-NemoChonk-Preview. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (verificado 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. publicado 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (verificado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Mistral 5." Versão 80b3a51f, 2026-12-18. https://mimirwiki.com/pt/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/pt/wiki/mistral-5](https://mimirwiki.com/pt/wiki/mistral-5)
