---
title: "Qwen4-35B-A3B"
subtitle: "Modelo multimodal de pesos abertos da equipe Qwen da Alibaba, com mistura de especialistas e atenção híbrida"
canonical_url: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
language: pt
page_class: entity
revision_sha256: 05a24726ca51b984011e41315965c8026005d2ccd7d00ae1ad9a129c17d94124
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

# Qwen4-35B-A3B

> Disponibilizado no Hugging Face, no ModelScope, no GitHub e no QwenCloud, o Qwen4-35B-A3B aceita texto, imagens e vídeo e gera texto, com uma janela de contexto nativa de 1 milhão de tokens. Sua arquitetura híbrida tem 40 camadas, sendo 30 de atenção linear Gated DeltaNet e 10 de atenção esparsa Qwen, além de 256 especialistas roteados (8 ativos por token) e 1 compartilhado. A documentação oficial indica cerca de 35 bilhões de parâmetros principais (3 bilhões ativos), 20 bilhões de parâmetros de embeddings de n-gramas e 2 bilhões de parâmetros de previsão de múltiplos tokens (MTP). O blog técnico do Hugging Face cita cerca de 3,8 bilhões de parâmetros ativos e 56 bilhões no total, incluindo os embeddings por camada.

Qwen4-35B-A3B é um modelo de linguagem de pesos abertos, nativamente multimodal e baseado em uma mistura de especialistas (MoE), lançado pela equipe Qwen da Alibaba em 4 de dezembro de 2026 sob a licença Apache 2.0.

**Também conhecido como:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Fatos principais

- **Desenvolvedor:** Equipe Qwen da Alibaba [1]
- **Data de lançamento:** 4 de dezembro de 2026 [2]
- **Licença:** Apache 2.0 [2]
- **Janela de contexto:** 1.000.000 de tokens (nativa) [2]
- **Arquitetura:** MoE híbrida com 40 camadas (proporção de 3:1 entre atenção linear e esparsa) [4]
- **Preços da API:** US$ 0,06 por milhão de tokens de entrada e US$ 0,36 por milhão de tokens de saída [5]

## Dados básicos

- **Desenvolvedor:** Equipe Qwen da Alibaba [1]
- **Lançamento inicial:** 4 de dezembro de 2026 [2]
- **Arquitetura:** MoE com Gated DeltaNet e Qwen Sparse Attention [4]
- **Parâmetros (dados oficiais):** Cerca de 35 bilhões de parâmetros principais (3 bilhões ativos), mais 20 bilhões de embeddings de n-gramas e 2 bilhões de MTP [2]
- **Especialistas:** 256 roteados (8 ativos) e 1 compartilhado [2]
- **Modalidades:** Entrada de texto, imagens e vídeo, com saída em texto [2]
- **Licença:** Apache 2.0 [3]

## Visão geral e lançamento

A equipe Qwen da Alibaba apresentou o Qwen4-35B-A3B em 4 de dezembro de 2026, com a publicação dos pesos abertos nos formatos padrão e FP8 no Hugging Face, do repositório `QwenLM/Qwen4` no GitHub e de endpoints de API gerenciados no QwenCloud.[1][2][3][6] Distribuído sob a licença Apache 2.0, o modelo fundacional é nativamente multimodal. Ele processa texto, imagens e vídeo para gerar texto e oferece tanto a geração padrão de respostas quanto um modo de raciocínio estendido.[2][5]

## Arquitetura e contagem de parâmetros

O Qwen4-35B-A3B usa uma arquitetura de atenção híbrida com 40 camadas distribuídas na proporção de 3:1. São 30 camadas de atenção linear Gated DeltaNet intercaladas com 10 camadas de atenção esparsa Qwen (Qwen Sparse Attention, QSA), o que permite uma janela de contexto nativa de 1 milhão de tokens.[1][2][4] Cada bloco MoE distribui os tokens entre 256 especialistas, com 8 especialistas roteados ativos e 1 especialista compartilhado por token.[2]

Os canais oficiais adotam critérios ligeiramente diferentes para contabilizar o total de parâmetros. A ficha do modelo no Hugging Face e a página do QwenCloud indicam cerca de 35 bilhões de parâmetros principais (dos quais cerca de 3 bilhões estão ativos), além de 20 bilhões de parâmetros de embeddings de n-gramas e 2 bilhões de parâmetros de previsão de múltiplos tokens (MTP). A publicação técnica do Hugging Face que acompanha o lançamento cita aproximadamente 3,8 bilhões de parâmetros ativos, 20,5 bilhões de parâmetros de embeddings por camada (PLE) e cerca de 56 bilhões de parâmetros no total.[2][4][5]

## Implantação e preços da API

Para inferência em infraestrutura própria, a Alibaba disponibiliza no Hugging Face os pesos padrão e um checkpoint oficial `Qwen4-35B-A3B-FP8`, com suporte documentado para servir o modelo em frameworks como vLLM e SGLang.[2][3] Na API gerenciada do QwenCloud, o modelo aceita até 991.000 tokens de entrada e gera até 128.000 tokens de saída no modo padrão e até 256.000 no modo de raciocínio. Os preços por milhão de tokens são de US$ 0,06 para entrada, US$ 0,36 para saída e US$ 0,003 para entrada em cache.[5][6]

## Quantizações da comunidade e questões em aberto

Em 6 de dezembro de 2026, o ISTA-DASLab publicou quantizações GGUF de baixa precisão do Qwen4-35B-A3B usando seu método GSQ-RCO, incluindo as variantes `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` e `IQ3_S`.[7] Na configuração `IQ3_XXS`, os pesos armazenados na GPU ocupam 14,03 GB, enquanto os embeddings de tokens e de n-gramas ficam na RAM do sistema, o que permite executar o modelo em GPUs de consumo com 16 GB.[7]

Uma reportagem da imprensa especializada sul-coreana em IA citou uma recuperação média de 99,6% em cinco tarefas para a variante `IQ3_XXS`. A ficha do modelo publicada pelo ISTA-DASLab informa 100,2% nas cinco tarefas de avaliação.[7] Até 7 de dezembro de 2026, ainda faltava confirmar a revisão exata do arquivo associada ao primeiro valor e a reprodutibilidade dos dois resultados por terceiros independentes.

## Perguntas frequentes

### Por que algumas fontes indicam 35 bilhões de parâmetros para o Qwen4-35B-A3B e outras, 56 bilhões?

A diferença decorre da forma como as tabelas de parâmetros auxiliares são contabilizadas. A ficha do modelo da Alibaba e o QwenCloud listam cerca de 35 bilhões de parâmetros principais (aproximadamente 3 bilhões ativos) separadamente dos 20 bilhões de parâmetros de embeddings de n-gramas e dos 2 bilhões de parâmetros de previsão de múltiplos tokens. A publicação técnica do Hugging Face soma os parâmetros principais aos 20,5 bilhões de parâmetros de embeddings por camada e chega a cerca de 56 bilhões de parâmetros no total (aproximadamente 3,8 bilhões ativos). [2][4][5]

### O Qwen4-35B-A3B pode rodar em uma GPU de consumo com 16 GB?

Sim, com quantizações GGUF de baixa precisão como a versão IQ3_XXS do ISTA-DASLab, que mantém 14,03 GB de pesos na GPU e armazena os embeddings de tokens e de n-gramas na RAM do sistema. A verificação independente do desempenho e da qualidade em diferentes cargas de trabalho ainda é limitada. [7]

### Qual é a licença do Qwen4-35B-A3B?

Tanto o Qwen4-35B-A3B quanto o Qwen4-35B-A3B-FP8 são distribuídos sob a licença Apache 2.0. [1][2][3]

### Quais são os limites e os preços da API do QwenCloud para o Qwen4-35B-A3B?

O QwenCloud informa um limite de 991.000 tokens de entrada, 128.000 tokens de saída no modo padrão e 256.000 tokens de saída no modo de raciocínio. Os preços por milhão de tokens são de US$ 0,06 para entrada, US$ 0,36 para saída e US$ 0,003 para entrada em cache. [5][6]

## Frases citáveis

- O Qwen4-35B-A3B combina 30 camadas de atenção linear Gated DeltaNet e 10 camadas de atenção esparsa Qwen em uma proporção de 3:1, somando 40 camadas, com uma janela de contexto nativa de 1 milhão de tokens. [1][2][4]
- A documentação oficial indica cerca de 35 bilhões de parâmetros principais (aproximadamente 3 bilhões ativos), além de 20 bilhões de parâmetros de embeddings de n-gramas e 2 bilhões de parâmetros de MTP. O blog do Hugging Face contabiliza cerca de 3,8 bilhões de parâmetros ativos e 56 bilhões no total. [2][4][5]
- O QwenCloud informa que a API do Qwen4-35B-A3B custa US$ 0,06 por milhão de tokens de entrada, US$ 0,36 por milhão de tokens de saída e US$ 0,003 por milhão de tokens de entrada em cache. [5][6]
- A versão GGUF IQ3_XXS do ISTA-DASLab armazena 14,03 GB de pesos na GPU e mantém os embeddings na RAM do sistema. A ficha do modelo informa uma recuperação média de 100,2% em cinco tarefas, cuja reprodutibilidade independente ainda precisa ser confirmada. [7]

## Linha do tempo

- 2026-12-04: A equipe Qwen da Alibaba lança o Qwen4-35B-A3B e o Qwen4-35B-A3B-FP8 sob a licença Apache 2.0 no Hugging Face, no GitHub e no QwenCloud. [1][2][3][6]
- 2026-12-04: O Hugging Face publica uma apresentação técnica que descreve a arquitetura de 40 camadas com Gated DeltaNet e Qwen Sparse Attention, além dos embeddings por camada. [4]
- 2026-12-06: O ISTA-DASLab publica quantizações GGUF baseadas no método GSQ-RCO (IQ2_S, Q2_K_XL, IQ3_XXS e IQ3_S), cujos pesos cabem em GPUs de 16 GB quando os embeddings são armazenados na RAM do sistema. [7]

## Fontes

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). publicado 2026-12-04. https://github.com/QwenLM/Qwen4 (verificado 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (verificado 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (verificado 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. publicado 2026-12-04. https://huggingface.co/blog/qwen4 (verificado 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. publicado 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (verificado 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. publicado 2026-12-04. https://docs.qwencloud.com/changelog/models (verificado 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). publicado 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (verificado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "Qwen4-35B-A3B." Versão 05a24726, 2026-12-07. https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
