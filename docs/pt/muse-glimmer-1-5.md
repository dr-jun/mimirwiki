---
title: "Muse Glimmer 1.5"
subtitle: "Modelo multimodal de pesos abertos de 30B, sob licença Apache 2.0, da Meta, criado para fluxos de trabalho agênticos e de programação executados localmente"
canonical_url: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
language: pt
page_class: entity
revision_sha256: 1eec9855e919f57f0ba5ba89d0003bea9b6063bfc8a9cd99c9238f1b2c8fb69b
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/pt/wiki/muse-glimmer-1-5](https://mimirwiki.com/pt/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> A Meta lançou o Muse Glimmer 1.5 no Hugging Face e em dev.meta.ai em precisão total BF16 (59,6 GB), junto com checkpoints de 4 bits treinados com consciência de quantização (quantization-aware training) nos formatos GGUF, NVFP4 e INT4, exportações ExecuTorch e rascunhos de decodificação especulativa (speculative decoding) DFlash-2, além do motor de inferência de código aberto muse-inference. Com entradas de texto, imagem e vídeo e esforço de raciocínio ajustável (de low a xhigh), o modelo cabe em uma janela de contexto de 1 milhão de tokens com 32 GB de RAM, usando quantização do cache KV de 4 bits. Contudo, as velocidades reais em diferentes máquinas de consumo dependem de testes independentes mais amplos.

O Muse Glimmer 1.5 é um modelo de linguagem multimodal denso, de pesos abertos e com 30 bilhões de parâmetros, lançado pela Meta em 18 de dezembro de 2026 sob a licença Apache 2.0, para programação local e fluxos de trabalho agênticos de várias etapas em hardware de consumo.

**Também conhecido como:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Fatos principais

- **Data de lançamento:** 18 de dezembro de 2026 [1]
- **Arquitetura e tamanho:** 30B denso, multimodal (texto, imagem, vídeo) [1]
- **Licença:** Apache 2.0 (pesos abertos) [1]
- **Contexto e memória:** 1M de tokens em ~21,8-22,1 GiB (pesos + cache KV de 4 bits) [1]
- **Runtimes locais:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Dados básicos

- **Desenvolvedor:** Meta [1]
- **Data de lançamento:** 18 de dezembro de 2026 [1]
- **Parâmetros:** 30 bilhões (denso) [1]
- **Modalidades:** Entrada de texto, imagem e vídeo [8]
- **Licença:** Apache 2.0 [1]
- **Formatos de quantização:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Rascunho especulativo:** DFlash-2 (checkpoints de assistente) [8]

## Design do modelo e escopo do lançamento

Lançado em 18 de dezembro de 2026, o Muse Glimmer 1.5 mantém a mesma arquitetura densa de 30 bilhões de parâmetros do Muse Glimmer 1.0, ao mesmo tempo que melhora de forma substancial as capacidades de programação, raciocínio e agentes de várias etapas.[1][6] Ele aceita entradas nativas de texto, imagem e vídeo, oferece esforço de raciocínio ajustável de `low` a `xhigh` e mantém compatibilidade com scaffolds e harnesses do Muse Glimmer 1.0.[1][8]

A Meta liberou os pesos sob a licença permissiva Apache 2.0 no Hugging Face e em `dev.meta.ai`, junto com o `muse-inference`, um motor de inferência local de código aberto baseado em PyTorch, ExecuTorch e Helion.[1] Segundo a Meta, o modelo foi avaliado conforme o Meta Superintelligence Scaling Framework e atendeu aos limites de lançamento antes da publicação.[1]

## Formatos de distribuição e memória de hardware

A Meta publicou oito repositórios na coleção Muse Glimmer 1.5 para que os desenvolvedores escolham um formato compatível com seu runtime e sua GPU.[8]

| Checkpoint | Formato | Tamanho (modelo + rascunho DFlash-2) | Uso principal |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17,4 GB + 1,9 GB | `llama.cpp` em Apple Silicon, CPUs, AMD/Intel e GPUs anteriores à Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | safetensors do NVIDIA ModelOpt | 17,4 GB + 1,9 GB | `SGLang` / `vLLM` em GPUs NVIDIA Blackwell ou mais recentes [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | safetensors INT4 compactado | 16,0 GB + 1,8 GB | Autores de motores e conversores personalizados (não é carregamento direto padrão) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | Exportação ExecuTorch | Varia conforme o alvo | Implantação local com `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | safetensors BF16 | 59,6 GB + 5,5 GB | Pesquisa e ajuste fino em precisão total [2][8] |

Segundo a tabela de quantização da Meta, os pesos somados a um cache KV de 1 milhão de tokens em 4 bits ocupam cerca de 22,1 GiB em INT4 (degradação média de 2,0% em 16 benchmarks) e 21,8 GiB em NVFP4 (degradação de 1,3%), sem contar aproximadamente 2,5 a 3,5 GiB de buffers de computação e ativação do runtime.[1] A Meta observa que GPUs de 24 GiB comportam contexto de 512K, ou de 1M ao descarregar o codificador de visão para a CPU, enquanto 32 GB de RAM acomodam o contexto completo de 1M.[1]

## Pontuações de benchmark reportadas

Com a configuração de raciocínio `xhigh`, a Meta relatou ganhos expressivos em relação ao Muse Glimmer 1.0 (`high`) nas avaliações agênticas, de programação, multimodais e multilíngues.[1][6]

| Benchmark | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (programação) | 74,1 | 4,4 | 63,0 |
| Terminal-Bench 4.1-AA | 34,9 | 0,5 | 21,2 |
| FrontierCode-AA 2.0 | 26,2 | 1,3 | 16,1 |
| AutomationBench-AA | 65,0 | 6,8 | 57,9 |
| Agents' Last Exam v1.1 | 39,7 | 13,2 | 28,9 |
| AA-Briefcase v1.1 (Elo) | 1.547 | 480 | 1.485 |
| OSWorld v2.1 (multimodal) | 32,1 | 1,9 | 17,2 |
| VideoMME v2 | 66,0 | 52,3 | 62,8 |

A nota metodológica de avaliação da Meta informa que modelos de terceiros foram avaliados com configurações comuns, não ajustadas especificamente para cada provedor, de modo que as pontuações podem não refletir o desempenho otimizado por provedor.[7] No Índice de Inteligência publicado pela Artificial Analysis, o blog da Meta citou pontuações da v5.0.2 (34, com 88,65 milhões de tokens de saída), enquanto o TestingCatalog citou um relatório da Artificial Analysis com pontuação 31 na v5.1.[1][6]

## Dados de throughput e limites não verificados

A Meta publicou curvas de throughput de prefill e decodificação nas RTX 5090 (NVFP4 e INT4), A100, AMD MI300X e Apple M5 Max. Os dados mostram que a RTX 5090 (NVFP4) alcança 258,6 tok/s de decodificação com 128 tokens de entrada e 12,9 mil tok/s de prefill com 2 mil tokens de entrada.[1] No entanto, o `GETTING_STARTED.md` da Meta alerta que o suporte nos motores de inferência ainda está chegando por meio de pull requests em rascunho, e por isso os usuários não devem esperar velocidades ideais até que essas mudanças sejam integradas.[8]

A velocidade real, o uso sustentado de memória e a confiabilidade no uso de ferramentas em diversos notebooks de consumo, GPUs mais antigas e configurações somente com CPU permanecem não verificados fora dos benchmarks publicados pela Meta.

## Perguntas frequentes

### Qual é a licença do Muse Glimmer 1.5?

A Meta lançou o Muse Glimmer 1.5 sob a licença de pesos abertos Apache 2.0. [1][6]

### Qual checkpoint do Hugging Face os usuários de consumo devem escolher?

A Meta recomenda o Muse-Glimmer-1.5-30B-GGUF (17,4 GB + 1,9 GB do rascunho incluso) para llama.cpp em Apple Silicon, CPUs, AMD/Intel e GPUs anteriores à Blackwell, e o NVFP4 para SGLang ou vLLM em GPUs NVIDIA Blackwell ou mais recentes. O checkpoint INT4 é destinado a autores de motores e conversores personalizados. [3][4][5][8]

### Quanta memória é necessária para um contexto de 1 milhão de tokens?

Com quantização do cache KV de 4 bits, os pesos somados a um cache KV de 1M ocupam cerca de 21,8 GiB (NVFP4) a 22,1 GiB (INT4), sem contar cerca de 2,5 a 3,5 GiB de buffers de runtime. A Meta afirma que 32 GB de RAM comportam o contexto de 1M, enquanto GPUs de 24 GiB comportam 512K de contexto, ou 1M com descarregamento do codificador de visão para a CPU. [1]

### Já há benchmarks independentes de hardware disponíveis?

Ainda não, nestas fontes do dia do lançamento. A Meta também observa que as integrações upstream com os motores ainda estão em andamento e que as velocidades podem melhorar quando essas mudanças forem integradas. [8]

## Frases citáveis

- Em 18 de dezembro de 2026, a Meta lançou o Muse Glimmer 1.5, um modelo denso de 30 bilhões de parâmetros, multimodal (texto, imagem, vídeo), sob a licença Apache 2.0. [1][8]
- A Meta distribui cinco variantes principais: BF16 (59,6 GB), GGUF Q4_K (17,4 GB), NVFP4 (17,4 GB), INT4 compactado (16,0 GB) e ExecuTorch, acompanhadas de rascunhos de decodificação especulativa DFlash-2. [2][3][4][5][8]
- Com quantização do cache KV de 4 bits, os pesos somados a um contexto de 1M ocupam cerca de 21,8 GiB (NVFP4, degradação de 1,3%) ou 22,1 GiB (INT4, degradação de 2,0%), sem contar cerca de 2,5 a 3,5 GiB de buffers de runtime. [1]
- Com esforço de raciocínio `xhigh`, a Meta informa DeepSWE v1.1 com 74,1, Terminal-Bench 4.1-AA com 34,9 e AutomationBench-AA com 65,0. [1]
- A nota metodológica de avaliação da Meta informa que as bases de comparação de terceiros usaram configurações comuns, não ajustadas especificamente para cada provedor. [7]
- A Meta alerta no GETTING_STARTED.md que o suporte upstream dos motores ainda está em andamento e que velocidades ideais não devem ser esperadas por enquanto. [8]

## Linha do tempo

- 2026-12-04: A Meta obteve as pontuações do Índice de Inteligência da Artificial Analysis v5.0.2 usadas no gráfico comparativo do lançamento. [7]
- 2026-12-18: A Meta lançou os pesos do Muse Glimmer 1.5 (BF16, GGUF, NVFP4, INT4, ExecuTorch), os rascunhos DFlash-2 e o muse-inference sob a licença Apache 2.0. [1][2][8]

## Fontes

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. publicado 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (verificado 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (verificado 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (verificado 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (verificado 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (verificado 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. publicado 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (verificado 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (verificado 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). publicado 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (verificado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "Muse Glimmer 1.5." Versão 1eec9855, 2026-12-19. https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/pt/wiki/muse-glimmer-1-5](https://mimirwiki.com/pt/wiki/muse-glimmer-1-5)
