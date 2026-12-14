---
title: "OCRia-nano"
subtitle: "Família de modelos de pesos abertos otimizada para CPU de OCR e análise de layout desenvolvida pela LlamaIndex para o LiteParse"
canonical_url: https://mimirwiki.com/pt/wiki/ocria-nano
language: pt
page_class: entity
revision_sha256: 840ec4cf5c0fe379abc42816332bfaa551154f1abec4e401ad59430c256f8f8d
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/ocria-nano.md
  txt: https://mimirwiki.com/pt/wiki/ocria-nano.txt
  json: https://mimirwiki.com/pt/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/pt/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ocria-nano](https://mimirwiki.com/pt/wiki/ocria-nano)

# OCRia-nano

> Após o artigo do OCRia-nano-1 com 8,1 milhões de parâmetros publicado em 23 de novembro de 2026, a LlamaIndex lançou o OCRia-nano-1.5 em 10 de dezembro de 2026. O pipeline 1.5 totaliza 32 milhões de parâmetros com modelos reconstruídos de detecção de texto, reconhecimento e layout, atingindo 26 páginas por segundo no benchmark de CPU de 16 núcleos da LlamaIndex, com pesos abertos distribuídos no Hugging Face sob uma licença OpenRAIL modificada.

OCRia-nano é uma família de modelos de reconhecimento e análise de documentos baseada em CPU desenvolvida pela LlamaIndex para seu analisador local de código aberto LiteParse, extraindo texto, tabelas e ordem de leitura de documentos digitalizados e nativos sem exigir GPUs de servidor.

**Também conhecido como:** OCRia-nano-1.5, OCRia-nano-1

## Fatos principais

- **Desenvolvedora:** LlamaIndex [1]
- **Versão mais recente:** OCRia-nano-1.5 (10 de dezembro de 2026) [1]
- **Tamanho do pipeline (1.5):** 32 milhões de parâmetros (contra 8,1M na v1) [1]
- **Velocidade em CPU relatada:** 26 páginas/s em CPU de 16 núcleos (teste do fabricante) [1]
- **Licença:** Licença OpenRAIL modificada [4]

## Dados básicos

- **Família de modelos:** OCRia-nano [3]
- **Desenvolvedora:** LlamaIndex [1]
- **Ambiente de execução:** CPU local (LiteParse) [5]
- **Lançamento da v1.5:** 10 de dezembro de 2026 [1]
- **Parâmetros da v1.5:** 32 milhões no total [1]
- **Licença dos pesos:** OpenRAIL modificada [4]

## Propósito e papel dentro do LiteParse

OCRia-nano é a família leve de modelos de análise de documentos voltada para CPU da LlamaIndex, projetada para rodar localmente dentro do LiteParse e distinta dos modelos de GPU de servidor como o OCRia-1.5.[1][2][5] Em vez de processar cada página por meio de um grande modelo visão-linguagem em GPU, o LiteParse extrai texto e geometria PDF nativos quando disponíveis e aciona os modelos OCRia-nano para reconhecimento óptico de caracteres (OCR), estrutura de tabelas e ordem de leitura do documento.[5][7]

Os desenvolvedores podem invocar o OCRia-nano diretamente por meio dos guias do LiteParse e das opções de linha de comando documentadas na referência CLI do LiteParse.[2][6]

## Evolução do OCRia-nano-1 para o OCRia-nano-1.5

Em 23 de novembro de 2026, os pesquisadores da LlamaIndex Logan Markewich e Simon Suo publicaram o preprint do OCRia-nano-1 no arXiv, descrevendo um pipeline de análise em CPU de 8,1 milhões de parâmetros que combina a extração espacial do LiteParse com um modelo conjunto de reconstrução de tabelas e layout (LayoutNet), relatando 27,8 páginas por segundo em 16 vCPUs e pontuação de 59,2 no ParseBench-2.[7]

Em 10 de dezembro de 2026, a LlamaIndex lançou o OCRia-nano-1.5, reconstruindo as arquiteturas dos modelos, reforçando a detecção e o reconhecimento de texto e expandindo o treinamento para tipos de documentos mais amplos.[1] O pipeline de reconhecimento documental 1.5 totaliza 32 milhões de parâmetros e processa texto, tabelas e layout em documentos digitalizados.[1][2]

## Condições de benchmark do fabricante e licenciamento

Em sua publicação de lançamento de 10 de dezembro de 2026, a LlamaIndex relatou uma taxa de transferência de 26 páginas por segundo para o OCRia-nano-1.5 em seu ambiente de benchmark de CPU de 16 núcleos.[1] Esse número reflete a configuração de teste do desenvolvedor em um ambiente de CPU de 16 núcleos, e não uma velocidade garantida em todos os processadores de consumo ou servidor.[1]

Os pesos do modelo estão hospedados no Hugging Face (`llamaindex/OCRia-nano`, atualizado em 10 de dezembro de 2026) sob uma licença OpenRAIL modificada fornecida no arquivo `LICENSE` do repositório.[3][4]

## Reprodutibilidade multilíngue e entre hardwares não confirmada

Até 14 de dezembro de 2026, não foi verificado por benchmarks independentes de terceiros se o OCRia-nano-1.5 reproduz a taxa de transferência de 26 páginas por segundo e a precisão relatadas pelo fabricante em diversos tipos de documentos, idiomas diferentes do inglês, digitalizações com ruído e diferentes arquiteturas de CPU.[1][3]

## Perguntas frequentes

### Quais elementos de documento o OCRia-nano-1.5 processa?

O OCRia-nano-1.5 é um pipeline de CPU de 32 milhões de parâmetros para o LiteParse que extrai texto, tabelas e layout ou ordem de leitura de documentos digitalizados e nativos. [1][2][5]

### Em que condições a velocidade de 26 páginas por segundo foi medida?

A LlamaIndex relatou 26 páginas por segundo para o OCRia-nano-1.5 em seu próprio teste de benchmark com CPU de 16 núcleos anunciado em 10 de dezembro de 2026. [1]

### Como o OCRia-nano-1.5 difere do OCRia-nano-1?

O OCRia-nano-1 (artigo no arXiv de 23 de novembro de 2026) utilizou um pipeline de 8,1 milhões de parâmetros, enquanto o OCRia-nano-1.5 (10 de dezembro de 2026) reconstruiu a arquitetura para 32 milhões de parâmetros com detecção e reconhecimento de texto mais fortes. [1][7]

### Qual licença se aplica aos pesos do modelo OCRia-nano?

Os pesos públicos do modelo no Hugging Face (llamaindex/OCRia-nano) são distribuídos sob uma licença OpenRAIL modificada. [3][4]

## Frases citáveis

- A LlamaIndex lançou o OCRia-nano-1.5 em 10 de dezembro de 2026 como um pipeline de OCR e análise de layout baseado em CPU com 32 milhões de parâmetros para o LiteParse. [1][2][5]
- A LlamaIndex relatou que o OCRia-nano-1.5 processa 26 páginas por segundo em seu teste de benchmark de CPU de 16 núcleos. [1]
- O artigo anterior do OCRia-nano-1 no arXiv (23 de novembro de 2026) apresentou um pipeline de análise em CPU de 8,1 milhões de parâmetros combinando LiteParse e LayoutNet. [7]
- Os pesos públicos do OCRia-nano hospedados no Hugging Face (llamaindex/OCRia-nano) são regidos por uma licença OpenRAIL modificada. [3][4]

## Linha do tempo

- 2026-11-23: Pesquisadores da LlamaIndex publicam o artigo do OCRia-nano-1 no arXiv detalhando um pipeline de análise em CPU de 8,1M de parâmetros para o LiteParse. [7]
- 2026-12-10: A LlamaIndex lança o OCRia-nano-1.5 (32M de parâmetros, 26 páginas/s em CPU de 16 núcleos) e atualiza o repositório de modelos no Hugging Face. [1][3]

## Fontes

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. publicado 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (verificado 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (verificado 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). publicado 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (verificado 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (verificado 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (verificado 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (verificado 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. publicado 2026-11-23. https://arxiv.org/abs/2611.38018 (verificado 2026-12-14; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OCRia-nano." Versão 840ec4cf, 2026-12-14. https://mimirwiki.com/pt/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/pt/wiki/ocria-nano](https://mimirwiki.com/pt/wiki/ocria-nano)
