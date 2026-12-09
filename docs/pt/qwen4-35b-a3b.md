---
title: "Qwen4-35B-A3B"
subtitle: "Modelo multimodal de mistura de especialistas (MoE) com pesos abertos e atenção híbrida, desenvolvido pela equipe Qwen da Alibaba"
canonical_url: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
language: pt
page_class: entity
revision_sha256: d10661ef5624c0c0fbce7080362f1be59dd69eeea8a68e324757a14100f660f4
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

> Canonical page: [https://mimirwiki.com/pt/wiki/qwen4-35b-a3b](https://mimirwiki.com/pt/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Disponibilizado no Hugging Face, no GitHub e no QwenCloud, o Qwen4-35B-A3B aceita texto, imagens e vídeos e tem uma janela de contexto nativa de 1 milhão de tokens. A arquitetura híbrida de 40 camadas combina 30 camadas Gated DeltaNet e 10 camadas Qwen Sparse Attention, com 256 especialistas roteados, dos quais 8 ficam ativos por token, e 1 especialista compartilhado. O ISTA-DASLab publicou versões GGUF para GPUs de 16 GB, e a Atomic Chat divulgou uma demonstração em que afirma ter executado uma versão de 2 bits em um iPhone 16 Pro com transferência de dados para a memória flash.

O Qwen4-35B-A3B é um modelo de linguagem com pesos abertos, multimodalidade nativa e arquitetura de mistura de especialistas (MoE), lançado pela equipe Qwen da Alibaba em 4 de dezembro de 2026 sob a licença Apache 2.0.

**Também conhecido como:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Fatos principais

- **Desenvolvedor:** Equipe Qwen da Alibaba [1]
- **Data de lançamento:** 2026-12-04 [2]
- **Licença:** Apache 2.0 [2]
- **Janela de contexto:** 1.000.000 de tokens (nativa) [2]
- **Preços da API:** US$ 0,06 por milhão de tokens de entrada e US$ 0,36 por milhão de tokens de saída (em 2026-12-08) [5]

## Dados básicos

- **Desenvolvedor:** Equipe Qwen da Alibaba [1]
- **Lançamento inicial:** 2026-12-04 [2]
- **Arquitetura:** MoE com Gated DeltaNet e Qwen Sparse Attention [4]
- **Parâmetros (dados oficiais):** Cerca de 35 bilhões de parâmetros principais (cerca de 3 bilhões ativos), mais 20 bilhões de parâmetros de n-gramas e 2 bilhões de MTP [2]
- **Especialistas:** 256 roteados (8 ativos) e 1 compartilhado [2]
- **Modalidades:** Entrada de texto, imagem e vídeo, com saída em texto [2]
- **Licença:** Apache 2.0 [3]
- **Demonstrações de execução local:** GGUF do ISTA-DASLab para GPU de 16 GB e demonstração da Atomic Chat no iPhone [7]

## Visão geral e lançamento do Qwen4-35B-A3B

A equipe Qwen da Alibaba apresentou o Qwen4-35B-A3B em 4 de dezembro de 2026. A equipe publicou os pesos abertos nos formatos padrão e FP8 no Hugging Face, disponibilizou o repositório `QwenLM/Qwen4` no GitHub e ofereceu endpoints de API gerenciados no QwenCloud.[1][2][3][6] Sob a licença Apache 2.0, o Qwen4-35B-A3B é um modelo de base nativamente multimodal que processa texto, imagens e vídeos para gerar texto, com suporte à geração padrão e a um modo de raciocínio estendido.[2][5]

## Arquitetura e contagem de parâmetros do Qwen4-35B-A3B

O Qwen4-35B-A3B usa uma arquitetura de atenção híbrida com 40 camadas na proporção de 3 para 1. São 30 camadas de atenção linear Gated DeltaNet intercaladas com 10 camadas de atenção esparsa Qwen Sparse Attention (QSA), o que permite uma janela de contexto nativa de 1 milhão de tokens.[1][2][4] Cada bloco MoE seleciona 8 especialistas ativos entre os 256 disponíveis para roteamento e usa 1 especialista compartilhado por token.[2]

Os canais oficiais adotam critérios diferentes para a contagem de parâmetros. A ficha do modelo no Hugging Face e a página do QwenCloud descrevem cerca de 35 bilhões de parâmetros principais (cerca de 3 bilhões ativos), mais 20 bilhões de parâmetros de embeddings de n-gramas e 2 bilhões de parâmetros de predição de múltiplos tokens (MTP). O blog técnico do Hugging Face cita aproximadamente 3,8 bilhões de parâmetros ativos, 20,5 bilhões de parâmetros de embeddings por camada (PLE) e cerca de 56 bilhões de parâmetros no total.[2][4][5]

## Implantação do Qwen4-35B-A3B e preços da API

Para executar a inferência do Qwen4-35B-A3B em infraestrutura própria, a Alibaba disponibiliza os pesos padrão e o checkpoint oficial `Qwen4-35B-A3B-FP8` no Hugging Face, com suporte documentado para servir o modelo com vLLM e SGLang.[2][3] Em 8 de dezembro de 2026, a API gerenciada do QwenCloud oferecia para o modelo um limite de 991.000 tokens de entrada, um limite de 128.000 tokens de saída padrão e um limite de 256.000 tokens de saída em modo de raciocínio. Os preços eram de US$ 0,06 por milhão de tokens de entrada, US$ 0,36 por milhão de tokens de saída e US$ 0,003 por milhão de tokens de entrada em cache.[5][6]

## Quantizações da comunidade e demonstrações de execução local do Qwen4-35B-A3B

Em 6 de dezembro de 2026, o ISTA-DASLab publicou quantizações GGUF de baixa precisão do Qwen4-35B-A3B produzidas com seu método GSQ-RCO, incluindo as variantes `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` e `IQ3_S`.[7] Na configuração `IQ3_XXS`, os pesos residentes na GPU ocupam 14,03 GB, enquanto os embeddings de tokens e de n-gramas são transferidos para a RAM do sistema, permitindo o uso de GPUs de consumo de 16 GB. A ficha do modelo disponível online informa uma recuperação média de 100,2% em cinco tarefas. A reprodução desse resultado por terceiros independentes ainda não foi confirmada.[7]

Também em 6 de dezembro de 2026, às 18h41 UTC, a equipe da Atomic Chat publicou um vídeo no qual afirma executar o Qwen4-35B-A3B localmente em um iPhone 16 Pro.[8][9] Segundo a publicação da Atomic Chat, seus desenvolvedores quantizaram o modelo para uma versão GGUF de 2 bits e 24 GB, que, segundo eles, preserva 80% da precisão original. A equipe afirmou ter executado o modelo dentro do limite de 8 GB de RAM ao transferir os pesos dos especialistas e uma tabela Engram de 12 GB para a memória flash.[8] Não há evidências de que o arquivo usado na demonstração da Atomic Chat seja o mesmo checkpoint da versão GGUF publicada pelo ISTA-DASLab. Até 8 de dezembro de 2026, a metodologia usada para chegar aos 80% de precisão declarados, a disponibilidade do arquivo da demonstração para download público, a taxa de processamento de tokens, o comportamento térmico e da bateria e a compatibilidade com outros dispositivos ainda não haviam sido verificados de forma independente.[7][8]

## Perguntas frequentes

### Por que diferentes fontes indicam 35 bilhões ou 56 bilhões de parâmetros para o Qwen4-35B-A3B?

A ficha do modelo da Alibaba e o QwenCloud contabilizam cerca de 35 bilhões de parâmetros principais (cerca de 3 bilhões ativos) separadamente dos 20 bilhões de parâmetros de embeddings de n-gramas e dos 2 bilhões de parâmetros de predição de múltiplos tokens. O blog do Hugging Face soma os parâmetros principais aos 20,5 bilhões de parâmetros de embeddings por camada e chega a cerca de 56 bilhões de parâmetros no total (cerca de 3,8 bilhões ativos). [2][4][5]

### O Qwen4-35B-A3B pode ser executado em uma GPU de consumo de 16 GB?

Sim. Uma opção é a versão IQ3_XXS do ISTA-DASLab, uma quantização GGUF de baixa precisão que mantém 14,03 GB de pesos na GPU e transfere os embeddings de tokens e de n-gramas para a RAM do sistema. A verificação independente da qualidade em diferentes cargas de trabalho ainda é limitada. [7]

### Como a Atomic Chat afirma ter executado o Qwen4-35B-A3B localmente em um iPhone 16 Pro?

Em uma publicação no X em 6 de dezembro de 2026, os desenvolvedores da Atomic Chat afirmaram ter usado uma quantização GGUF de 2 bits e 24 GB e transferido os pesos dos especialistas e uma tabela Engram de 12 GB para a memória flash para respeitar o limite de 8 GB de RAM. A precisão declarada de 80%, a velocidade e a disponibilidade do arquivo ainda não foram verificadas de forma independente. [8][9]

### Qual é a licença do Qwen4-35B-A3B e quais são os preços da API no QwenCloud?

Tanto o Qwen4-35B-A3B quanto o Qwen4-35B-A3B-FP8 usam a licença Apache 2.0. O QwenCloud informa preços de US$ 0,06 por milhão de tokens de entrada, US$ 0,36 por milhão de tokens de saída e US$ 0,003 por milhão de tokens de entrada em cache. [2][3][5][6]

## Frases citáveis

- O Qwen4-35B-A3B tem 40 camadas e combina 30 camadas de atenção linear Gated DeltaNet com 10 camadas Qwen Sparse Attention em uma proporção de 3 para 1, com janela de contexto nativa de 1 milhão de tokens. [1][2][4]
- A documentação oficial indica cerca de 35 bilhões de parâmetros principais (cerca de 3 bilhões ativos), mais 20 bilhões de parâmetros de embeddings de n-gramas e 2 bilhões de parâmetros de MTP. O blog do Hugging Face contabiliza cerca de 3,8 bilhões de parâmetros ativos e 56 bilhões de parâmetros no total. [2][4][5]
- O QwenCloud informa que a API do Qwen4-35B-A3B custa US$ 0,06 por milhão de tokens de entrada, US$ 0,36 por milhão de tokens de saída e US$ 0,003 por milhão de tokens de entrada em cache. [5][6]
- A versão GGUF IQ3_XXS do ISTA-DASLab mantém 14,03 GB de pesos na GPU, armazena os embeddings na RAM do sistema e informa, na ficha do modelo, uma recuperação média de 100,2% em cinco tarefas. [7]
- Em 6 de dezembro de 2026, a Atomic Chat afirmou ter executado uma versão GGUF de 2 bits e 24 GB do Qwen4-35B-A3B em um iPhone 16 Pro com um limite de 8 GB de RAM, transferindo os pesos dos especialistas e uma tabela Engram de 12 GB para a memória flash. Os dados de precisão e desempenho são declarações dos desenvolvedores. [8][9]

## Linha do tempo

- 2026-12-04: A equipe Qwen da Alibaba lança o Qwen4-35B-A3B e o Qwen4-35B-A3B-FP8 sob a licença Apache 2.0 no Hugging Face, no GitHub e no QwenCloud. [1][2][3][6]
- 2026-12-04: O Hugging Face publica uma visão geral técnica da arquitetura de 40 camadas que combina Gated DeltaNet e Qwen Sparse Attention. [4]
- 2026-12-06: O ISTA-DASLab publica quantizações GGUF produzidas com o método GSQ-RCO que mantêm 14,03 GB de pesos em GPUs de 16 GB e os embeddings na RAM do sistema. [7]
- 2026-12-06: A Atomic Chat publica uma demonstração em que afirma ter executado localmente uma versão GGUF de 2 bits e 24 GB do Qwen4-35B-A3B em um iPhone 16 Pro, com transferência de dados para a memória flash. [8]

## Fontes

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). publicado 2026-12-04. https://github.com/QwenLM/Qwen4 (verificado 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (verificado 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (verificado 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. publicado 2026-12-04. https://huggingface.co/blog/qwen4 (verificado 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. publicado 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (verificado 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. publicado 2026-12-04. https://docs.qwencloud.com/changelog/models (verificado 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). publicado 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (verificado 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). publicado 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (verificado 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. publicado 2026-12-08. https://atomic.chat/ (verificado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "Qwen4-35B-A3B." Versão d10661ef, 2026-12-08. https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/pt/wiki/qwen4-35b-a3b](https://mimirwiki.com/pt/wiki/qwen4-35b-a3b)
