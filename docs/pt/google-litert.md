---
title: "Google LiteRT"
subtitle: "Runtime multiplataforma de ML no dispositivo e de IA generativa do Google, atualizado com aceleradores de desktop em 17 de dezembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/google-litert
language: pt
page_class: entity
revision_sha256: 7cf725a427dc8ee8f3fe6993f50198e2bda6f74abd5089028e052fec08ad7aa9
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/google-litert.md
  txt: https://mimirwiki.com/pt/wiki/google-litert.txt
  json: https://mimirwiki.com/pt/wiki/google-litert.json
  jsonld: https://mimirwiki.com/pt/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/pt/wiki/google-litert](https://mimirwiki.com/pt/wiki/google-litert)

# Google LiteRT

> Em 17 de dezembro de 2026, o Google apresentou três aceleradores nativos de hardware para desktop no LiteRT para executar o Gemma 4 localmente: NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI na Apple Neural Engine (macOS) e Intel OpenVINO em NPUs Intel (Windows). Benchmarks internos do Google indicaram prefill e decode de contexto longo mais rápidos e grandes reduções de energia em relação aos caminhos de referência, em dispositivos selecionados, mas testes independentes em diferentes hardwares ainda não confirmaram o alcance desses ganhos.

Google LiteRT é um runtime de aprendizado de máquina e de IA generativa no dispositivo, desenvolvido pelo Google AI Edge para implantação de alto desempenho em plataformas móveis, de desktop e de borda (edge).

**Também conhecido como:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Fatos principais

- **Desenvolvedor:** Google AI Edge [4]
- **Data da atualização para desktop:** 17 de dezembro de 2026 [1]
- **Novos backends:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Modelos de demonstração principais:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Repositórios de origem:** github.com/google-ai-edge/LiteRT e LiteRT-LM [6]

## Dados básicos

- **Desenvolvedor:** Google AI Edge [4]
- **Categoria:** Runtime de inferência de ML e IA generativa no dispositivo [6]
- **Companheiro para LLMs:** LiteRT-LM [7]
- **Backends de desktop (dez. 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **Sistemas-alvo:** Windows, Linux, macOS, dispositivos móveis e de borda [1]
- **Ressalva sobre benchmarks:** Execuções internas do Google (dez. 2026); varia conforme a carga de trabalho [1]

## O que o LiteRT e o LiteRT-LM fazem

LiteRT é o runtime do Google para executar modelos de aprendizado de máquina e de IA generativa no dispositivo em plataformas de borda, oferecendo uma API portátil que dispensa código de compilação específico de cada fornecedor.[1][6] Além da documentação geral do runtime, o Google mantém o LiteRT-LM especificamente para a execução local de grandes modelos de linguagem (LLMs).[7]

Em 17 de dezembro de 2026, o Google anunciou aceleradores nativos de hardware para desktop, desenvolvidos em conjunto com NVIDIA, Apple e Intel, para acelerar a execução local de modelos Gemma 4 de pesos abertos em GPUs e NPUs.[1]

## Três backends de desktop introduzidos em 17 de dezembro de 2026

| Backend | Sistema operacional / alvo de hardware | Modelo Gemma 4 testado | Afirmação de benchmark interno do Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows e Linux (GPUs RTX, por exemplo RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | Prefill de 64k: 7.157 tok/s (1,6x em relação ao llama.cpp; TTFT de 15,1 s para 9,0 s); decode: 159,8 tok/s (1,4x / +48%) [1] |
| Apple Core AI (ANE) | macOS (Neural Engine do MacBook Pro M4 Pro) | Gemma 4 E2B | Sumarização 1,5x mais rápida com consumo de energia 13,2x menor (~92%) em relação ao backend GPU padrão do LiteRT [1][2] |
| Intel OpenVINO toolkit | Windows (NPU Core Ultra Series 3, por exemplo 386H) | Gemma 4 12B | Decode ~1,3x mais rápido, com cerca de metade da energia de decodificação por token no SoC em comparação com a GPU integrada (WebGPU) [1] |

Cada backend tem como alvo uma classe de dispositivo e uma variante de modelo distintas, compilando ou especializando os modelos no primeiro carregamento e armazenando-os em cache localmente.[1]

## Notas sobre memória de contexto longo e portabilidade

Para o Gemma 4 26B-A4B em uma NVIDIA GeForce RTX 5080 com 16 GB de VRAM, o Google observou que os pesos dos especialistas ocupam cerca de 11,6 GB. Por isso, o LiteRT mantém os caches KV na VRAM e transfere o excedente de pesos pela memória mapeada no host via CUDA, o que permite contextos de até 256k (128k e 256k exigem pelo menos 20 GiB de memória livre no host).[1] Em um Microsoft Surface Laptop Ultra com NVIDIA RTX Spark, com contexto de 32k, o Google reportou prefill de 3.687 tok/s (reduzindo o tempo até o primeiro token em 42%, de 14,8 s para 8,6 s) e decode de 72,7 tok/s.[1]

O Google também observou que o TensorRT RTX está disponível como backend opcional no Antigravity SDK, seu kit de ferramentas para agentes de programação, além de guias de integração independentes para Windows e Linux.[1]

## Escopo dos benchmarks e fatores não verificados

Todos os ganhos de velocidade e as cifras de eficiência energética divulgados em 17 de dezembro de 2026 vêm de benchmarks internos do Google, realizados sob configurações específicas de hardware, plano de energia do Windows 11, quantização e cache aquecido (por exemplo, LiteRT-LM com TensorRT RTX 1.7, INT4 em blocos com QAT, comparado com llama.cpp v1.1.1, Unsloth QAT UD-Q4_K_XL, sem o drafter MTP).[1] Se resultados semelhantes se mantêm em outras GPUs, drivers, sistemas operacionais, cargas de trabalho e execuções com cache frio, isso continua não confirmado até que haja benchmarks independentes mais amplos.

## Perguntas frequentes

### Quais aceleradores de desktop o Google adicionou ao LiteRT em dezembro de 2026?

O Google adicionou o NVIDIA TensorRT RTX (Windows/Linux), o Apple Core AI com foco na Apple Neural Engine (macOS) e o Intel OpenVINO com foco nas NPUs Intel Core Ultra Series 3 (Windows). [1]

### Os três backends têm como alvo o mesmo modelo Gemma 4?

Não. O Google apresentou o Gemma 4 26B-A4B no NVIDIA TensorRT RTX, o Gemma 4 E2B no Apple Core AI/Neural Engine e o Gemma 4 12B no Intel OpenVINO/NPU. [1]

### As acelerações de 1,6x e a redução de energia de 13,2x foram verificadas de forma independente?

Não. Esses números vêm de benchmarks internos do Google de dezembro de 2026, com modelos, formatos de quantização, configurações de energia e hardware específicos; os resultados variam conforme a carga de trabalho e o dispositivo. [1]

### Quanta memória do sistema é necessária para um contexto de 256k na RTX 5080?

A nota de rodapé do benchmark do Google informa que executar contextos de 128k e 256k na RTX 5080, com 16 GB de VRAM, exige pelo menos 20 GiB de memória livre no host. [1]

## Frases citáveis

- O Google LiteRT é um runtime de ML e IA generativa no dispositivo, combinado com o LiteRT-LM para implantação local de LLMs. [6][7]
- Em 17 de dezembro de 2026, o Google anunciou os backends aceleradores de desktop NVIDIA TensorRT RTX, Apple Core AI e Intel OpenVINO para o LiteRT. [1]
- No benchmark interno do Google com contexto de 64k em RTX 5080 para o Gemma 4 26B-A4B, o TensorRT RTX 1.7 alcançou prefill de 7.157 tok/s (TTFT de 9,0 s contra 15,1 s no llama.cpp) e decode de 159,8 tok/s (+48%). [1]
- Em um MacBook Pro com M4 Pro, o Google reportou que o Gemma 4 E2B na Neural Engine via Core AI rodou 1,5x mais rápido, com 13,2x menos energia do que o backend GPU padrão do LiteRT. [1][2]
- Na NPU do Intel Core Ultra 9 386H via OpenVINO, o Google reportou que o Gemma 4 12B alcançou decode cerca de 1,3x mais rápido, com aproximadamente metade da energia de decodificação por token no SoC em comparação com a GPU integrada (WebGPU). [1]
- O Google observou que todas as cifras de desktop de dezembro de 2026 refletem benchmarks internos sob condições específicas de quantização e cache aquecido. [1]

## Linha do tempo

- 2026-12-17: O Blog para Desenvolvedores do Google anunciou os aceleradores TensorRT RTX, Apple Core AI e Intel OpenVINO para o LiteRT executando o Gemma 4 no desktop. [1]
- 2026-12-18: A cobertura da imprensa especializada destacou as afirmações divulgadas sobre a latência na RTX 5080 e a redução de energia na Neural Engine do M4 Pro. [2]

## Fontes

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. publicado 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (verificado 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. publicado 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (verificado 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (verificado 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (verificado 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (verificado 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (verificado 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (verificado 2026-12-19; tier 3: official site)

## Citar esta página

Mimirwiki. "Google LiteRT." Versão 7cf725a4, 2026-12-19. https://mimirwiki.com/pt/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/pt/wiki/google-litert](https://mimirwiki.com/pt/wiki/google-litert)
