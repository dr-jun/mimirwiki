---
title: "Ling-3.3-flash"
subtitle: "Modelo de linguagem MoE multimodal nativo de 560B parâmetros (25B ativos) sob licença MIT da inclusionAI do Ant Group, com janela de contexto de 1M tokens"
canonical_url: https://mimirwiki.com/pt/wiki/ling-3-3-flash
language: pt
page_class: entity
revision_sha256: 531bfaef83b5ee7df9e57662d4f367d2030c412a846ac4ebe73bc5ecd295a084
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/pt/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/pt/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/pt/wiki/ling-3-3-flash](https://mimirwiki.com/pt/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Lançado em 24 de dezembro de 2026 sob a licença MIT, o Ling-3.3-flash sucede o Ling-3.2-flash (7 de dezembro de 2026) na mesma escala de parâmetros, com atenção esparsa comprimida, um backbone MoE de 72 camadas (512 especialistas roteados, 8 ativos) e decodificação especulativa DSpark opcional. No model card da desenvolvedora, as pontuações autorrelatadas subiram expressivamente em relação ao Ling-3.2-flash no Artificial Analysis Intelligence Index v5.1.1 (de 30 para 41), Terminal-Bench-Science 0.1 (de 19,1% para 39,0%), HLE Diamond (de 18,5 para 37,1) e AutomationBench-AA (de 64,4 para 78,7). Receitas oficiais de implantação em vLLM e SGLang cobrem GPUs H200, B200, B300 e GB300.

O Ling-3.3-flash é um modelo de linguagem multimodal nativo de pesos abertos com arquitetura Mixture-of-Experts (MoE), lançado pela inclusionAI (Ant Group) em 24 de dezembro de 2026 sob a licença MIT, com 560B parâmetros totais (descrito como ~564B na documentação do SGLang) e 25B ativos por token. Ele aceita entradas de texto, imagem e vídeo em uma janela de contexto de 1.048.576 tokens com pesos em formato block-FP8.

**Também conhecido como:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## Fatos principais

- **Desenvolvedor e Licença:** inclusionAI (Ant Group), licença MIT [3]
- **Data de Lançamento:** 24 de dezembro de 2026 (17 dias após o Ling-3.2-flash) [3]
- **Parâmetros:** 560B no total (~564B segundo o SGLang), 25B ativos por token [5]
- **Contexto e Modalidades:** 1.048.576 tokens; entrada de texto, imagem e vídeo [4]
- **Destaques de Benchmarks no Model Card:** AAII v5.1.1: 41 (+11 vs 3.2-flash); AutomationBench-AA: 78,7 (autorrelatado) [5]
- **Ganho com DSpark em 4× GB300 no SGLang:** Aceleração média geométrica de 1,36× em streaming (1K c=1: de 124,9 para 201,7 tok/s) (em 2026-12-25) [2]

## Dados básicos

- **ID do Modelo:** inclusionAI/Ling-3.3-flash [3]
- **Arquitetura:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **Especificações do Backbone:** 72 camadas, 512 especialistas (8 ativos), 1 especialista compartilhado, dimensão oculta 4.096 [4]
- **Codificador de Visão:** qwen3_moe_vit (27 camadas, dimensão oculta 1.152, saída 4.608) [4]
- **Formato de Pesos:** FP8 (e4m3, tamanho de bloco 128×128), ~567 GB em disco [2]
- **Licença:** MIT [3]
- **Predecessor:** inclusionAI/Ling-3.2-flash (7 de dezembro de 2026) [6]
- **Atividade no Hugging Face:** 1.283 downloads, 293 curtidas (em 26 de dez. de 2026) [3]

## Arquitetura e configuração de parâmetros do Ling-3.3-flash

Publicado no Hugging Face em 24 de dezembro de 2026 sob a **licença MIT** (`en`, `zh`, `image-text-to-text`), o `inclusionAI/Ling-3.3-flash` chega 17 dias após o `Ling-3.2-flash` (7 de dezembro de 2026) mantendo a mesma escala nominal de parâmetros.[3][6] Seu model card informa **560B parâmetros totais** e **25B parâmetros ativos por token**, enquanto a documentação de implantação do SGLang de 25 de dezembro cita aproximadamente **564B parâmetros totais** e cerca de **567 GB** de espaço em disco para os pesos.[2][5]

O arquivo `config.json` oficial define `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`), combinando um backbone de texto `bailing_hybrid` (**72 camadas**, 4 camadas densas iniciais, **dimensão oculta de 4.096**, **512 especialistas roteados** com **8 ativos por token** mais 1 especialista compartilhado, vocabulário de **157.184** e contexto de **1.048.576 tokens**) com um codificador de visão `qwen3_moe_vit` (**27 camadas**, dimensão oculta de 1.152 e dimensão oculta de saída de 4.608).[4] Os pesos utilizam **block-FP8** dinâmico (`e4m3`, blocos `[128, 128]`), mantendo camadas visuais, embeddings, `lm_head` e projeções selecionadas de indexador/roteador sem quantização.[4] Como o processador multimodal (`BailingMM2Processor`) é distribuído como código personalizado, tanto as receitas do vLLM quanto as do SGLang passam o argumento `--trust-remote-code`.[1][2]

## Ganhos autorrelatados em benchmarks sobre o Ling-3.2-flash

Todas as comparações de precisão e raciocínio publicadas até 26 de dezembro de 2026 provêm do model card oficial (`README.md`) do `Ling-3.3-flash` da inclusionAI, e não de páginas de rankings independentes verificados por terceiros.[5]

| Benchmark (Autorrelato no Model Card) | Ling-3.2-flash | Ling-3.3-flash | Variação |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 pts |
| Terminal-Bench-Science 0.1 | 19,1% | **39,0%** | +19,9 pp |
| HLE Diamond | 18,5 | **37,1** | +18,6 pts |
| AutomationBench-AA | 64,4 | **78,7** | +14,3 pts |
| GDP.pdf (todos os requisitos atendidos) | 24,8% | **38,0%** | +13,2 pp |
| Taxa de alucinação no AA-Omniscience (menor é melhor) | 34,7% | **20,8%** | -40% rel. |
| Precisão no AA-Omniscience | 31,8% | **34,0%** | +2,2 pp |

O README observa ajustes personalizados no ambiente de testes (harness) em algumas avaliações secundárias listadas no model card (por exemplo, refinamento de rubricas ou ambientes em subconjuntos do `SkillsBench` e `Toolathlon`, além da execução do `ProgramBench`, `SWE-Marathon v1.2` e `FrontierSWE v2` com o Claude Code).[5]

## Receitas de serviço em vLLM e SGLang e decodificação DSpark

Os dois principais motores de inferência de código aberto lançaram receitas dedicadas de implantação logo após a estreia do modelo.[1][2]

- **vLLM Recipes**: Projetado para **8× GPUs H200** com Paralelismo de Tensores e de Especialistas (Tensor + Expert Parallelism) na versão nightly do `vllm`, oferecendo suporte a atenção esparsa comprimida, pesos em block-FP8, entradas de imagem/vídeo, cache de prefixo (prefix caching), preenchimento em blocos (chunked prefill) e decodificação especulativa DSpark opcional.[1]
- **SGLang Cookbook (atualizado em 25 de dezembro de 2026)**: Fornece a imagem Docker `lmsysorg/sglang:ling-3.3-flash` cobrindo GPUs NVIDIA **GB300, B300, B200 e H200**, analisadores (parsers) automáticos `ling3` para raciocínio e chamadas de ferramentas, HiCache, desagregação de prefill/decode e decodificação especulativa **DSpark** opcional utilizando o checkpoint de rascunho separado `inclusionAI/Ling-3.3-flash-dspark`.[2]

## Taxa de transferência em 4× GB300 (TP4) no SGLang e medições no GSM8K

A documentação do SGLang de 25 de dezembro relata medições em nó único com **4× GPUs NVIDIA GB300** usando paralelismo de tensores 4 (TP4), comparando a decodificação padrão com o **DSpark** (512 tokens gerados, zero tokens de entrada em cache).[2]

| Tokens de entrada | Clientes simultâneos | Padrão (tok/s de saída) | DSpark (tok/s de saída) | Aceleração |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124,9 | **201,7** | 1,61× |
| 1K | 8 | 729,1 | **925,5** | 1,27× |
| 1K | 16 | 1.163,4 | **1.438,0** | 1,24× |
| 1K | 32 | 1.776,0 | **2.105,6** | 1,19× |
| 8K | 1 | 122,1 | **204,4** | 1,67× |
| 8K | 4 | 365,4 | **495,7** | 1,36× |
| 32K | 1 | 103,0 | **151,6** | 1,47× |
| 32K | 4 | 236,6 | **279,5** | 1,18× |

Nessas oito cargas de trabalho, o DSpark registrou uma **aceleração média geométrica de 1,36×**.[2] No GSM8K (decodificação gulosa, modo de pensamento desativado, 32 requisições simultâneas, limite de 768 tokens), a decodificação padrão obteve **1.275/1.319 (96,66%)** e o DSpark alcançou **1.273/1.319 (96,51%)**.[2]

## Status de verificação e itens não confirmados

Até 26 de dezembro de 2026, a **verificação independente em rankings de terceiros** (como na própria Artificial Analysis) para as pontuações relatadas do `Ling-3.3-flash` na v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience` e `HLE Diamond` ainda não havia sido confirmada, e todos os benchmarks do model card permanecem como autorrelatos da desenvolvedora.[5] Nenhum artigo revisado por pares ou URL de relatório técnico independente acompanhou o lançamento.[3][5]

Os usuários que ativarem a decodificação especulativa DSpark devem verificar o acesso ao repositório separado do modelo de rascunho `inclusionAI/Ling-3.3-flash-dspark`, e o SGLang observa explicitamente que substituições não padronizadas do Playground fora de suas duas receitas verificadas em nó único com GB300 não são verificadas.[2] Vale notar também que o README do `Ling-3.3-flash` descreve 560B parâmetros totais, enquanto o cookbook do SGLang arredonda a contagem para aproximadamente 564B.[2][5]

## Perguntas frequentes

### Quais são a contagem de parâmetros e a licença do Ling-3.3-flash?

Seu model card informa 560B parâmetros totais (a documentação do SGLang aponta ~564B) com 25B ativos por token, lançado em 24 de dezembro de 2026 sob a licença permissiva MIT com pesos em formato block-FP8 (~567 GB em disco). [2][3][5]

### Quanto o Ling-3.3-flash melhorou em relação ao Ling-3.2-flash?

De acordo com o model card autorrelatado pela desenvolvedora, o Ling-3.3-flash subiu de 30 para 41 no Artificial Analysis Intelligence Index v5.1.1, de 19,1% para 39,0% no Terminal-Bench-Science 0.1, de 18,5 para 37,1 no HLE Diamond, de 64,4 para 78,7 no AutomationBench-AA e de 24,8% para 38,0% no GDP.pdf, enquanto reduziu as alucinações no AA-Omniscience de 34,7% para 20,8%. A verificação independente ainda não foi confirmada. [5]

### Quais GPUs são suportadas nas receitas oficiais do vLLM e do SGLang?

A receita nightly do vLLM utiliza por padrão 8× H200 com Paralelismo de Tensores e de Especialistas (Tensor + Expert Parallelism), enquanto o cookbook de 25 de dezembro do SGLang abrange GPUs NVIDIA GB300, B300, B200 e H200 (com benchmarks verificados em nó único em 4× GB300 com TP4). [1][2]

### O que é o DSpark no Ling-3.3-flash?

O DSpark é uma configuração opcional de decodificação especulativa que utiliza o checkpoint de rascunho separado inclusionAI/Ling-3.3-flash-dspark. Em 4× GPUs GB300, o SGLang mediu uma aceleração média geométrica de 1,36× em streaming ao longo de oito cargas de trabalho, mantendo precisão quase idêntica no GSM8K (96,51% contra 96,66%). [2]

### O Ling-3.3-flash consegue processar imagens e entradas de vídeos longos?

Sim. Trata-se de um modelo multimodal nativo que combina um codificador de visão de 27 camadas com uma janela de contexto de 1.048.576 tokens, suportando entradas de texto, imagem e vídeo (exigindo --trust-remote-code para o BailingMM2Processor). [2][4][5]

## Frases citáveis

- A inclusionAI (Ant Group) lançou o Ling-3.3-flash em 24 de dezembro de 2026 sob a licença MIT para entradas de texto, imagem e vídeo com uma janela de contexto de 1.048.576 tokens. [3][4][5]
- O arquivo config.json define um backbone MoE bailing_hybrid de 72 camadas (512 especialistas, 8 ativos por token, dimensão oculta de 4.096) com quantização block-FP8 (e4m3, 128×128) e um codificador de visão qwen3_moe_vit de 27 camadas. [4]
- O model card autorrelata ganhos sobre o Ling-3.2-flash no Artificial Analysis Intelligence Index v5.1.1 (de 30 para 41), Terminal-Bench-Science 0.1 (de 19,1% para 39,0%), HLE Diamond (de 18,5 para 37,1), AutomationBench-AA (de 64,4 para 78,7) e na taxa de alucinação do AA-Omniscience (de 34,7% para 20,8%). [5]
- Em 4× GPUs NVIDIA GB300 com TP4, o SGLang relata que a decodificação especulativa DSpark alcançou uma aceleração média geométrica de 1,36× em streaming ao longo de oito cargas de trabalho (subindo de 124,9 para 201,7 tokens/s de saída com entrada de 1K e concorrência 1). [2]
- O vLLM Recipes fornece uma configuração de serviço nightly para 8× GPUs H200 utilizando Paralelismo de Tensores e de Especialistas, FP8, atenção esparsa comprimida e decodificação DSpark opcional. [1]

## Linha do tempo

- 2026-12-07: A inclusionAI publica o Ling-3.2-flash no Hugging Face. [6]
- 2026-12-24: A inclusionAI lança o Ling-3.3-flash no Hugging Face sob a licença MIT com especificações MoE de 560B/25B e contexto de 1M. [3][4][5]
- 2026-12-25: O SGLang atualiza seu cookbook do Ling-3.3-flash com benchmarks de taxa de transferência em 4× GB300 TP4 e GSM8K, além de suporte ao DSpark. [2]

## Fontes

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (verificado 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. publicado 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (verificado 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). publicado 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (verificado 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). publicado 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (verificado 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). publicado 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (verificado 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). publicado 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (verificado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Ling-3.3-flash." Versão 531bfaef, 2026-12-26. https://mimirwiki.com/pt/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/pt/wiki/ling-3-3-flash](https://mimirwiki.com/pt/wiki/ling-3-3-flash)
