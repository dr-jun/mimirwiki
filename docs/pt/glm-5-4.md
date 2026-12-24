---
title: "GLM-5.4"
subtitle: "Modelo multimodal de programação Loop Transformer de pesos abertos da Z.ai com contexto de 1 milhão de tokens"
canonical_url: https://mimirwiki.com/pt/wiki/glm-5-4
language: pt
page_class: entity
revision_sha256: ddb0763fb591fd19d41403bb23ec955e13c386993aed3652c7336abe6d861c52
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/pt/wiki/glm-5-4.md
  txt: https://mimirwiki.com/pt/wiki/glm-5-4.txt
  json: https://mimirwiki.com/pt/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/pt/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/pt/wiki/glm-5-4](https://mimirwiki.com/pt/wiki/glm-5-4)

# GLM-5.4

> Já disponível via Vercel AI Gateway (1º de dezembro de 2026), AutoClaw (3 de dezembro) e Amazon Bedrock (4 de dezembro), o GLM-5.4 teve os pesos oficiais do modelo e a licença independente GLM-5.4 License publicados no Hugging Face (`zai-org/GLM-5.4`) em 23 de dezembro de 2026. A licença permite uso comercial gratuito, exceto para provedores de MaaS cuja receita conjunta do licenciado e afiliadas ultrapasse US$ 1 bilhão em quaisquer 12 meses consecutivos, os quais devem primeiro ser aprovados na revisão de segurança da Z.AI. O SGLang lista 60 receitas verificadas e 21 não verificadas.

O GLM-5.4 é um modelo multimodal principal de programação e raciocínio em múltiplas etapas desenvolvido pela Z.ai sobre uma arquitetura Loop Transformer (`glm_loop`), com 78 camadas físicas únicas de linguagem executadas ao longo de 106 passagens de camada por passagem direta (`26 + 28×2 + 24`), suportando uma janela de contexto de 1 milhão de tokens e até 128 mil tokens de saída.

**Também conhecido como:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## Fatos principais

- **Desenvolvedora e pesos:** Z.ai; pesos abertos no Hugging Face em 23 de dez. de 2026 (em 2026-12-23) [8]
- **Contagem de camadas Loop:** 78 camadas únicas / 106 passagens (26+28×2+24) [10]
- **Escala (SGLang):** ~744B alvo (~754B c/ MTP), ~42B ativos [13]
- **Contexto e saída:** 1M de tokens de entrada, máx. 128K de saída (mxfp8/bf16) [10]
- **Condição da licença:** Revisão de segurança para provedores MaaS >US$ 1B/12m [11]

## Dados básicos

- **Desenvolvedora:** Z.ai [9]
- **Arquitetura:** Loop Transformer (glm_loop, 78 únicas / 106 passagens) [10]
- **Escala da estrutura base:** ~744B alvo (~754B incl. MTP), ~42B ativos [13]
- **Pesos publicados:** 2026-12-23T11:21:22Z (Hugging Face) (em 2026-12-23) [8]
- **Licença:** GLM-5.4 License (atualizada em 2026-12-23T15:32:13Z) [8]
- **Contexto / saída máx.:** 1M de tokens (1.048.576) / 128K tokens [12]
- **Modalidades de entrada:** Vídeo, imagem, texto, arquivo (saída: texto) [12]
- **Lançamento no Bedrock:** 4 de dezembro de 2026 (somente CRIS) [3]
- **Preços no Bedrock:** Global US$ 1,40/US$ 4,40; EUA US$ 1,54/US$ 4,84 por 1M [3]

## Arquitetura Loop Transformer e modalidades do GLM-5.4

O GLM-5.4 é o primeiro modelo da Z.ai construído sobre uma arquitetura Loop Transformer (`model_type: "glm_loop"`, arquitetura `GlmLoopForConditionalGeneration`).[1][10] No `config.json`, a estrutura base de texto (`glm_loop_text`) possui `num_hidden_layers: 78`, compreendendo **`loop_prelude_layers: 26`**, **`loop_layers: 28`** e **`loop_coda_layers: 24`** (`26 + 28 + 24 = 78` camadas decodificadoras físicas únicas, correspondendo a 78 entradas em `layer_types` e `mlp_layer_types`).[10] Com **`loop_cycles: 2`**, as 28 camadas intermediárias são executadas duas vezes por passagem direta (forward pass), resultando em **`26 + (28 × 2) + 24 = 106` execuções de camada** na ordem de processamento, em vez de 106 camadas distintas de pesos.[10] Os principais valores de configuração incluem `dtype: "bfloat16"`, `hidden_size: 6144`, `num_attention_heads: 64`, `n_routed_experts: 256`, `num_experts_per_tok: 8`, `first_k_dense_replace: 3`, `loop_swa_window: 128`, `max_position_embeddings: 1048576` (1M de tokens), `num_nextn_predict_layers: 1`, `vocab_size: 154880` e metadados de quantização `mxfp8` (`fmt: "e4m3"`, `scale_fmt: "ue8m0"`, `weight_block_size: [1, 32]`); o codificador de visão (`glm_loop_vision`) utiliza `hidden_size: 1024`, `out_hidden_size: 6144` e `depth: 24`.[10]

A Z.ai afirma no cartão do modelo (model card) e na documentação que o GLM-5.4 atinge níveis de inteligência comparáveis a **modelos de 2T a 3T de parâmetros**; trata-se de uma alegação da desenvolvedora sem verificação independente de terceiros.[9][12] A documentação da API da Z.ai lista entradas de vídeo, imagem, texto e arquivo, saída de texto, comprimento de contexto de 1M de tokens, máximo de 128K tokens de saída e configurações recomendadas de `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` e `thinking.clear_thinking: false`.[12]

## Pesos abertos, auto-hospedagem e licença do GLM-5.4

Em **23 de dezembro de 2026**, a Z.ai publicou os pesos abertos oficiais do GLM-5.4 no Hugging Face (`zai-org/GLM-5.4`), marcando a liberação dos pesos de um modelo já oferecido via APIs em nuvem no início de dezembro, e não o lançamento inédito de um modelo.[7][8] A API de commits do repositório registra o commit inicial (`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`) em **`2026-12-23T11:21:22.000Z`** e um commit `Update LICENSE` (`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`) em **`2026-12-23T15:32:13.000Z`**.[8] O cartão do modelo lista suporte para execução local via **SGLang**, **vLLM**, **TokenSpeed** e **Transformers**.[9]

O guia de implantação do SGLang caracteriza o GLM-5.4 como um modelo MoE multimodal LoopLM de **~744B de parâmetros-alvo** (**~754B** incluindo o módulo NextN MTP de 1 camada na camada física 78), com **~42B de parâmetros ativos físicos** (**~56B** de parâmetros ativos equivalentes em computação ao longo da passagem expandida), atenção esparsa de banco duplo MLA + DSA e MTP integrado.[13] As imagens de contêiner cobrem NVIDIA Blackwell e Hopper (`lmsysorg/sglang:glm-5.4`), AMD Instinct MI350X/MI355X (`lmsysorg/sglang-rocm:glm-5.4`), Google Cloud TPU7x (`lmsysorg/sglang-tpu:glm-5.4`) e PPUs T-HEAD Zhenwu M890/810E (`lmsysorg/sglang-ppu:glm-5.4`).[13] Os contextos ativos testados relatados pelo SGLang incluem **991K** em Blackwell MXFP8, **1M** nativo em Blackwell NVFP4, **~256K a 320K** em 8x H200 FP8, até **964K** (KV `fp8_e4m3`) ou **578K** (pool de KV `bfloat16`) em um único nó Zhenwu M890 MXFP4-FP8, **1M** (`1.80M` KV `bfloat16`) em dois nós M890 FP8 PP3, e **100K a 120K** de entrada (`128K` KV `bfloat16`) em 16x Zhenwu 810E W8A8 INT8.[13] Em **81 receitas distribuídas por 11 opções de hardware**, o SGLang marca **60 como Verificadas (Verified)** e **21 como Não Verificadas (Not Verified)**; especificamente, **as receitas para `B200`, `GB200`, `H100`, `MI350X` e `MI355X` estão listadas como Não Verificadas**, de modo que o suporte listado de imagem não significa que a verificação esteja concluída.[13]

A licença independente **GLM-5.4 License** (`Copyright (c) 2026 Z.AI`, contato `glmlicense@z.ai`) concede direitos gratuitos para usar, copiar, modificar, mesclar, publicar, distribuir, sublicenciar, vender, implantar, ajustar (fine-tune) e criar obras derivadas, desde que os avisos de direitos autorais e de permissão sejam mantidos e as leis aplicáveis sejam cumpridas ("NO ESTADO EM QUE SE ENCONTRA" / "AS IS", sem garantia).[11] Nos termos da **Cláusula 2**, **"Modelo como Serviço" (Model as a Service, MaaS)** significa conceder a terceiros acesso à inferência ou ao ajuste fino de modelos de linguagem (como via API) permitindo controle significativo sobre entradas, parâmetros ou dados de treinamento, excluindo explicitamente **(a)** produtos para usuários finais com capacidades do modelo incorporadas exclusivamente dentro de recursos ou estruturas específicas, e **(b)** o mero repasse de requisições para modelos hospedados por terceiros.[11] Se o **licenciado ou qualquer uma de suas afiliadas** operar um negócio de MaaS **e a receita agregada do licenciado e de suas afiliadas exceder 1 bilhão de dólares americanos** (ou equivalente) ao longo de **quaisquer 12 meses consecutivos**, o licenciado **deve ser aprovado na revisão de segurança da Z.AI antes de utilizar o Software ou obras derivadas para qualquer finalidade comercial**, com escopo e método de revisão "razoavelmente determinados pela Z.AI".[11]

## Disponibilidade do GLM-5.4 no Amazon Bedrock: disponibilidade geral em 4 de dez. vs. guia em 18 de dez.

Duas datas distintas de publicação da AWS em dezembro de 2026 marcam o lançamento do GLM 5.4 no Amazon Bedrock: a AWS anunciou a disponibilidade geral (GA) para clientes corporativos elegíveis em **4 de dezembro de 2026** e publicou seu guia prático de implementação para console, API em Python e OpenCode em **18 de dezembro de 2026**.[1][2][3]

O Bedrock **não** oferece suporte à inferência sob demanda dentro de uma única Região (in-Region) para o GLM 5.4. Os chamadores devem utilizar um dos dois perfis de inferência entre Regiões (cross-Region inference, CRIS):[2][3]

| Perfil de inferência | ID do modelo | Escopo de roteamento | Entrada / Saída (por 1M de tokens) | Leitura / gravação em cache (30 min) |
| --- | --- | --- | --- | --- |
| CRIS Global | `global.zai.glm-5.4` | Regiões comerciais da AWS suportadas mundialmente | US$ 1,40 / US$ 4,40 | US$ 0,26 / US$ 1,75 [2][3] |
| CRIS geográfico dos EUA | `us.zai.glm-5.4` | Restrito às Regiões da AWS suportadas nos EUA | US$ 1,54 / US$ 4,84 | US$ 0,286 / US$ 1,925 [2][3] |

Os recursos do Bedrock suportados no `bedrock-runtime` incluem streaming de resposta, cache de prompt implícito e explícito (APIs Responses e Chat Completions), Guardrails, avaliação de modelos, gerenciamento de prompts, Flows e Agents.[3] O acesso é restrito a clientes elegíveis; a AWS orienta as equipes interessadas a entrarem em contato com sua equipe de contas.[3] Observe que, em 24 de dezembro de 2026, o cartão do modelo no AWS Bedrock ainda exibia sua nota provisória anterior informando que a licença do GLM 5.3 se aplica até que uma licença do GLM 5.4 seja publicada no Hugging Face, embora a Z.ai tenha publicado a GLM-5.4 License independente no Hugging Face em 23 de dezembro de 2026.[3][11]

## Disponibilidade do GLM-5.4 na Z.ai, na Vercel e em ferramentas de programação

Antes dos lançamentos no Bedrock e de pesos abertos, o GLM-5.4 foi disponibilizado no Vercel AI Gateway em 1º de dezembro de 2026 (`zai/glm-5.4`, com opção de roteamento sem retenção de dados, Zero Data Retention) e lançado no AutoClaw em 3 de dezembro de 2026, onde a Z.ai destacou a entrada nativa de visão para leitura de capturas de tela ou relatórios e o carregamento completo da documentação de projetos em sua janela de contexto de 1M de tokens.[5][7] A Z.ai também fornece documentação dedicada de programação agêntica para o GLM-5.4 por meio do ZCode.[6] A AWS destaca cenários avançados de programação, incluindo criação de jogos, produção de vídeos e modelagem 3D e mecânica.[1]

## Itens não confirmados do GLM-5.4

Em 24 de dezembro de 2026, permanecem indisponíveis a verificação independente por terceiros da alegação da Z.ai de que o GLM-5.4 iguala modelos de 2T a 3T de parâmetros, benchmarks independentes de taxa de transferência (throughput) e custo total em auto-hospedagem, bem como medições práticas de latência por Região no Bedrock.[2][3][9][12] Entre as 81 receitas de hardware do SGLang, 21 permanecem **Não Verificadas (Not Verified)** (abrangendo `B200`, `GB200`, `H100`, `MI350X` e `MI355X`).[13] A GLM-5.4 License não publica critérios concretos de avaliação nem prazos para a revisão de segurança exigida pela Z.AI para operadores de MaaS com receita superior a US$ 1 bilhão em 12 meses, e o cartão do modelo no AWS Bedrock ainda não havia atualizado sua nota provisória sobre a licença do GLM 5.3 após a publicação no Hugging Face em 23 de dezembro.[3][11]

## Perguntas frequentes

### Quando os pesos abertos do GLM-5.4 foram publicados no Hugging Face?

A Z.ai registrou o commit inicial do GLM-5.4 no Hugging Face (`zai-org/GLM-5.4`) em 23 de dezembro de 2026 às 11:21:22 UTC e atualizou o arquivo LICENSE independente às 15:32:13 UTC. O acesso via API em nuvem no Vercel AI Gateway (1º de dezembro) e no Amazon Bedrock (4 de dezembro) precedeu o lançamento dos pesos abertos. [1][7][8]

### Quantas camadas o GLM-5.4 realmente possui no config.json?

O GLM-5.4 possui 78 camadas decodificadoras físicas únicas (`loop_prelude_layers: 26`, `loop_layers: 28`, `loop_coda_layers: 24`). Como as 28 camadas intermediárias são executadas duas vezes (`loop_cycles: 2`), cada passagem direta executa 106 passagens de camada na ordem de processamento (`26 + 28×2 + 24 = 106`). [10]

### Quem precisa passar pela revisão de segurança da Z.AI sob a GLM-5.4 License?

Nos termos da Cláusula 2, se um licenciado ou qualquer afiliada operar um negócio de Modelo como Serviço (MaaS) que conceda a terceiros controle significativo sobre entradas, parâmetros ou dados de treinamento, e a receita agregada do licenciado e suas afiliadas exceder US$ 1 bilhão ao longo de quaisquer 12 meses consecutivos, ele deverá passar pela revisão de segurança da Z.AI antes do uso comercial. Produtos finais com recursos incorporados e o simples repasse de requisições estão excluídos. [11]

### Quais receitas de hardware ainda não foram verificadas no guia do GLM-5.4 do SGLang?

Das 81 receitas em 11 opções de hardware, o SGLang lista 60 Verificadas (Verified) e 21 Não Verificadas (Not Verified). O grupo Não Verificado abrange receitas para B200, GB200, H100, MI350X e MI355X. [13]

### Qual é a diferença entre os perfis de inferência Global e dos EUA no Bedrock?

O perfil Global (`global.zai.glm-5.4`) roteia requisições para Regiões comerciais da AWS suportadas em todo o mundo por US$ 1,40/US$ 4,40 por 1M de tokens de entrada/saída. O perfil dos EUA (`us.zai.glm-5.4`) mantém a inferência dentro das Regiões da AWS suportadas nos EUA por US$ 1,54/US$ 4,84 por 1M de tokens. A inferência sob demanda dentro de uma única Região não é suportada. [2][3]

### Por que o cartão do modelo no AWS Bedrock ainda menciona a licença do GLM 5.3?

Em 24 de dezembro de 2026, o cartão do modelo no AWS Bedrock ainda exibia uma nota provisória anterior informando que a licença do GLM 5.3 se aplica até que a licença do GLM 5.4 apareça no Hugging Face, embora a Z.ai tenha publicado a GLM-5.4 License independente no Hugging Face em 23 de dezembro de 2026. [3][11]

## Frases citáveis

- A Z.ai publicou os pesos abertos oficiais do GLM-5.4 no Hugging Face (zai-org/GLM-5.4) em 23 de dezembro de 2026 às 11:21:22 UTC e atualizou seu arquivo LICENSE às 15:32:13 UTC. [8]
- O config.json do GLM-5.4 define 78 camadas físicas únicas (26 prelude + 28 loop + 24 coda) e loop_cycles 2, resultando em 106 execuções de camada por passagem direta. [10]
- A Z.ai afirma que o GLM-5.4 alcança inteligência comparável a modelos de 2T a 3T de parâmetros, embora nenhuma verificação independente dessa alegação seja citada. [9][12]
- O SGLang caracteriza o GLM-5.4 com ~744B de parâmetros-alvo (~754B incluindo o NextN MTP de 1 camada) e ~42B de parâmetros ativos físicos, listando 60 receitas Verificadas e 21 Não Verificadas (não verificadas: B200, GB200, H100, MI350X, MI355X). [13]
- Sob a Cláusula 2 da GLM-5.4 License, provedores de MaaS cuja receita agregada do licenciado e afiliadas ultrapasse US$ 1 bilhão em quaisquer 12 meses consecutivos devem ser aprovados na revisão de segurança da Z.AI antes do uso comercial. [11]
- O Amazon Bedrock disponibilizou o GLM 5.4 de forma geral para clientes elegíveis em 4 de dezembro de 2026 estritamente por meio dos perfis de inferência entre Regiões Global (US$ 1,40/US$ 4,40 por 1M) e dos EUA (US$ 1,54/US$ 4,84). [1][2][3]
- Em 24 de dezembro de 2026, o cartão do modelo no AWS Bedrock ainda não havia atualizado sua nota provisória referente à licença do GLM 5.3, apesar da publicação da licença no Hugging Face em 23 de dezembro. [3][11]
- No início de dezembro de 2026, o GLM-5.4 foi lançado no Vercel AI Gateway (1º de dez.) e no AutoClaw (3 de dez.). [5][7]

## Linha do tempo

- 2026-12-01: A Vercel anunciou a disponibilidade do GLM 5.4 no Vercel AI Gateway. [7]
- 2026-12-03: A equipe do Z.ai AutoClaw anunciou o lançamento do GLM-5.4 no AutoClaw com visão nativa e contexto de 1M. [5]
- 2026-12-04: O GLM 5.4 tornou-se geralmente disponível no Amazon Bedrock (clientes corporativos elegíveis). [1][3]
- 2026-12-06: O 9to5Amazon resumiu os preços no Bedrock (US$ 1,40/US$ 4,40 Global), o suporte por Região e os IDs de modelo. [4]
- 2026-12-18: O AWS Machine Learning Blog publicou um guia de implementação distinguindo os perfis de inferência entre Regiões Global e dos EUA. [2]
- 2026-12-23: A Z.ai publicou os pesos oficiais do GLM-5.4 (11:21:22 UTC) e atualizou a licença independente GLM-5.4 License (15:32:13 UTC) no Hugging Face. [8][11]

## Fontes

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). publicado 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (verificado 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. publicado 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (verificado 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. publicado 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (verificado 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. publicado 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (verificado 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publicado 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (verificado 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (verificado 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. publicado 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (verificado 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. publicado 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (verificado 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. publicado 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (verificado 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. publicado 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (verificado 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. publicado 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (verificado 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (verificado 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (verificado 2026-12-24; tier 3: official site)

## Citar esta página

Mimirwiki. "GLM-5.4." Versão ddb0763f, 2026-12-24. https://mimirwiki.com/pt/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/pt/wiki/glm-5-4](https://mimirwiki.com/pt/wiki/glm-5-4)
