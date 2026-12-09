---
title: "Cohere Transcribe 2"
subtitle: "Família de modelos de reconhecimento automático de fala da Cohere, com pesos abertos sob a licença Apache 2.0 e marcações de tempo por palavra"
canonical_url: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
language: pt
page_class: entity
revision_sha256: 62a40266b98528d73ae30083c0acfbe9f668625c67f53fe6f4f7986d0d74983b
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/pt/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/pt/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/pt/wiki/cohere-transcribe-2](https://mimirwiki.com/pt/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 é uma família de modelos de reconhecimento de fala lançada em 7 de dezembro de 2026 sob a licença Apache 2.0. Inclui o modelo de 2 bilhões de parâmetros (cohere-transcribe-2.0) e o Nano de 450 milhões (cohere-transcribe-2.0-nano). Ambos transcrevem 14 idiomas, incluindo o coreano, geram marcações de tempo por palavra com resolução de 10 ms na mesma passagem pelo codificador e oferecem modos de transcrição literal e limpa. A Cohere informa taxas de erro de palavras (WER) em inglês de 4,39% para o modelo de 2 bilhões e de 5,22% para o Nano.

Cohere Transcribe 2 é uma família de modelos de reconhecimento automático de fala (ASR, na sigla em inglês) com pesos abertos, lançada pela Cohere em 7 de dezembro de 2026 sob a licença Apache 2.0. Inclui um modelo-base de 2 bilhões de parâmetros (cohere-transcribe-2.0) e um modelo compacto de 450 milhões de parâmetros (cohere-transcribe-2.0-nano), com suporte a 14 idiomas, incluindo o coreano, detecção automática de idioma e marcações de tempo por palavra.

**Também conhecido como:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Fatos principais

- **Data de lançamento:** 2026-12-07 [1]
- **Tamanhos dos modelos:** 2 bilhões de parâmetros (base) e 450 milhões (Nano) [3]
- **Licença:** Apache 2.0 [3]
- **Idiomas compatíveis:** 14 idiomas (incluindo o coreano) [3]
- **Taxa de erro de palavras (WER) divulgada para o inglês:** 4,39% (2 bilhões de parâmetros) / 5,22% (Nano) [1]

## Dados básicos

- **Desenvolvedor:** Cohere / Cohere Labs [5]
- **Data de lançamento:** 2026-12-07 [1]
- **Identificadores dos modelos:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Número de parâmetros:** 2 bilhões (base) e 450 milhões (Nano, cerca de 0,5 bilhão no resumo do artigo) [3]
- **Licença:** Apache 2.0 (pesos abertos e acesso via API) [3]
- **Idiomas:** 14 idiomas (EN, KO, JA, ZH, AR e 9 entre idiomas europeus e vietnamita [VI]) [3]
- **Resolução das marcações de tempo:** 10 ms por palavra (sem alinhador separado) [7]
- **Limite de tamanho de arquivo na API:** 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Modelos e licenciamento do Cohere Transcribe 2

A Cohere lançou o Cohere Transcribe 2 em 7 de dezembro de 2026. A empresa disponibilizou os pesos no Hugging Face sob a licença Apache 2.0, além de oferecer acesso à API hospedada pelo endpoint Audio Transcriptions da Cohere e implantações dedicadas no Model Vault.[1][3][4][5][6] A família reúne dois modelos que recebem áudio e retornam texto, com o mesmo esquema de API: `cohere-transcribe-2.0` (2 bilhões de parâmetros), voltado à transcrição de alta precisão de reuniões, conteúdos de mídia e gravações com ruído ou captadas à distância, e `cohere-transcribe-2.0-nano` (450 milhões de parâmetros, arredondados para 0,5 bilhão no resumo do artigo técnico), voltado a notebooks, celulares, dispositivos de borda e cargas de trabalho de alto volume.[2][3][7]

## Recursos, idiomas e limitações do Cohere Transcribe 2

Tanto o Cohere Transcribe 2 quanto o Transcribe 2 Nano oferecem suporte a 14 idiomas: inglês, francês, alemão, italiano, espanhol, português, grego, neerlandês, polonês, chinês mandarim, japonês, coreano, vietnamita e árabe.[3] A API aceita arquivos de áudio de até 25 MB nos formatos FLAC, MP3, MPEG, MPGA, OGG e WAV.[3]

Em relação ao modelo de primeira geração `cohere-transcribe-03-2026`, os novos recursos incluem marcações de início e fim de cada palavra com resolução de 10 ms, geradas diretamente na mesma passagem pelo codificador, sem um alinhador separado, e detecção automática de idioma (`language=auto`). Também é possível escolher entre o modo de transcrição literal (`verbatim`), que preserva as disfluências da fala, e o modo de transcrição limpa (`clean`), que remove palavras de preenchimento.[2][7] As cabeças do codificador que geram as marcações de tempo também permitem executar o alinhamento forçado de forma independente.[7] A documentação oficial da Cohere informa que os modelos Cohere Transcribe são voltados à transcrição de fala em texto e não oferecem diarização de locutores nem tradução de fala.[3]

## Resultados de referência e taxa de processamento divulgados para o Cohere Transcribe 2

Segundo a publicação de lançamento de 7 de dezembro de 2026 e o relatório técnico da Cohere, o `cohere-transcribe-2.0` obteve uma taxa média de erro de palavras (WER, na sigla em inglês) de 4,39% em sete conjuntos de dados públicos em inglês no Open ASR Leaderboard do Hugging Face. O resultado representa uma redução de 1,87 ponto percentual (30% menos erros) em relação ao `cohere-transcribe-03-2026`, que obteve WER de 6,26%.[1][2] A Cohere informou WER de 5,22% em inglês para o `cohere-transcribe-2.0-nano`, que tem aproximadamente um quarto do número de parâmetros.[1][2]

Em seis idiomas europeus no Open ASR Leaderboard, a Cohere informou WER média de 2,55% para o modelo de 2 bilhões de parâmetros e de 3,77% para o Nano. No FLEURS, a WER média do modelo de 2 bilhões foi de 2,99% em 14 idiomas.[1] Com o agrupamento de quadros de áudio no processamento pelo codificador no vLLM, o artigo técnico da Cohere relatou uma taxa de processamento de 4 a 7 vezes a dos modelos abertos concorrentes de ASR com suporte a marcações de tempo por palavra.[7] Como as métricas de avaliação variam de acordo com o idioma, os valores de WER em inglês não podem ser aplicados diretamente à precisão da transcrição em coreano.[1][3]

## Aspectos do Cohere Transcribe 2 ainda sem confirmação em dezembro de 2026

Até 8 de dezembro de 2026, todas as métricas publicadas de precisão, alinhamento forçado (FA-Bench) e taxa de processamento no vLLM provinham dos materiais de lançamento e do relatório técnico da própria Cohere.[1][7] Ainda não havia confirmação da reprodução dos resultados por terceiros independentes, da precisão da transcrição em coreano em produção com diferentes microfones e em diferentes domínios, nem da latência do Transcribe 2 Nano medida localmente em dispositivos de consumo específicos.[1][7]

## Perguntas frequentes

### Qual é a diferença entre o Cohere Transcribe 2 e o Transcribe 2 Nano?

O Cohere Transcribe 2 (cohere-transcribe-2.0) tem 2 bilhões de parâmetros e prioriza a precisão (WER divulgada de 4,39% em inglês). O Transcribe 2 Nano (cohere-transcribe-2.0-nano) tem 450 milhões de parâmetros (WER divulgada de 5,22% em inglês) e é voltado a notebooks, celulares, dispositivos de borda e cargas de trabalho de alto volume. Ambos oferecem suporte aos mesmos 14 idiomas e aos mesmos recursos de marcação de tempo. [1][2][3]

### O Cohere Transcribe 2 oferece suporte ao coreano e a marcações de tempo por palavra?

Sim. Tanto o modelo de 2 bilhões de parâmetros quanto o Nano oferecem suporte a 14 idiomas, incluindo o coreano, e à detecção automática de idioma. Ambos geram marcações de início e fim de cada palavra com resolução de 10 ms na mesma passagem pelo codificador. [2][3][7]

### O Cohere Transcribe 2 oferece diarização de locutores ou tradução de áudio?

Não. A documentação oficial da Cohere informa que seus modelos Transcribe são dedicados ao reconhecimento automático de fala e não oferecem diarização de locutores nem tradução de fala. [3]

### É possível hospedar o Cohere Transcribe 2 em infraestrutura própria sob uma licença aberta?

Sim. Os pesos do cohere-transcribe-2.0 e do cohere-transcribe-2.0-nano estão disponíveis no Hugging Face sob a licença Apache 2.0. Ambos podem ser servidos com o vLLM e também estão disponíveis por meio da API hospedada pela Cohere. [3][5][6][7]

## Frases citáveis

- Em 7 de dezembro de 2026, a Cohere lançou o cohere-transcribe-2.0 (2 bilhões de parâmetros) e o cohere-transcribe-2.0-nano (450 milhões de parâmetros) sob a licença Apache 2.0. [1][3][5][6]
- Os dois modelos Cohere Transcribe 2 oferecem suporte a 14 idiomas, incluindo o coreano, detecção automática de idioma, modos de transcrição literal e limpa e marcações de tempo por palavra com resolução de 10 ms. [2][3][7]
- A Cohere divulgou uma WER média em sete conjuntos de dados em inglês de 4,39% para o Transcribe 2 e de 5,22% para o Transcribe 2 Nano, ante 6,26% para o cohere-transcribe-03-2026. [1][2]
- O artigo técnico da Cohere relata uma taxa de processamento no vLLM de 4 a 7 vezes a dos modelos abertos concorrentes de ASR com marcações de tempo por palavra, além da possibilidade de executar o alinhamento forçado de forma independente. [7]
- A API Audio Transcriptions da Cohere aceita arquivos de até 25 MB nos formatos FLAC, MP3, MPEG, MPGA, OGG e WAV. [3]

## Linha do tempo

- 2026-03-01: A Cohere lança o cohere-transcribe-03-2026, seu modelo de reconhecimento de fala de primeira geração com 2 bilhões de parâmetros. [3]
- 2026-07-01: A Cohere lança o cohere-transcribe-arabic-07-2026, uma versão do modelo de primeira geração ajustada para o árabe. [3]
- 2026-12-07: A Cohere lança o Cohere Transcribe 2 (2 bilhões de parâmetros) e o Transcribe 2 Nano (450 milhões) sob a licença Apache 2.0, com marcações de tempo por palavra e detecção automática de idioma, e publica um relatório técnico. [1][2][7]

## Fontes

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. publicado 2026-12-07. https://cohere.com/blog/transcribe-2 (verificado 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. publicado 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (verificado 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. publicado 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (verificado 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. publicado 2026-12-07. https://docs.cohere.com/v2/docs/models (verificado 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). publicado 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (verificado 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). publicado 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (verificado 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. publicado 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (verificado 2026-12-08; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Cohere Transcribe 2." Versão 62a40266, 2026-12-08. https://mimirwiki.com/pt/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/pt/wiki/cohere-transcribe-2](https://mimirwiki.com/pt/wiki/cohere-transcribe-2)
