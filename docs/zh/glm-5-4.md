---
title: "GLM-5.4"
subtitle: "Z.ai 推出的具有 1M 上下文窗口的开放权重多模态 Loop Transformer 编程模型"
canonical_url: https://mimirwiki.com/zh/wiki/glm-5-4
language: zh
page_class: entity
revision_sha256: eb4c728591ad9d71a540d594540e3617d92d30fad0dac2ddd4e6cd3824e6d2a2
date_modified: 2026-12-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 13
alternates:
  md: https://mimirwiki.com/zh/wiki/glm-5-4.md
  txt: https://mimirwiki.com/zh/wiki/glm-5-4.txt
  json: https://mimirwiki.com/zh/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/zh/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/zh/wiki/glm-5-4](https://mimirwiki.com/zh/wiki/glm-5-4)

# GLM-5.4

> GLM-5.4 先后上线 Vercel AI Gateway（2026 年 12 月 1 日）、AutoClaw（12 月 3 日）和 Amazon Bedrock（12 月 4 日），随后于 2026 年 12 月 23 日在 Hugging Face（`zai-org/GLM-5.4`）上发布了官方模型权重和独立的 GLM-5.4 许可证（GLM-5.4 License）。该许可证允许免费商业使用，但如果模型即服务（MaaS）提供商的被许可方及其关联公司在任意连续 12 个月内的总营收超过 10 亿美元，则必须先通过 Z.AI 的安全审查。SGLang 列出了 60 项已验证和 21 项未验证的部署方案。

GLM-5.4 是由 Z.ai 基于循环 Transformer（Loop Transformer）架构（`glm_loop`）开发的旗舰级多模态编程与多步推理模型，拥有 78 个独立的物理语言层，在每次前向传播中执行 106 次层计算（`26 + 28×2 + 24`），支持 100 万（1M）词元（token）的上下文窗口和最高 128K 的输出词元。

**别名:** GLM 5.4, zai.glm-5.4, zai-org/GLM-5.4, Z.ai GLM-5.4, GLM-Loop

## 关键事实

- **开发方与权重:** Z.ai；2026 年 12 月 23 日于 Hugging Face 开放权重 (截至 2026-12-23) [8]
- **循环层数:** 78 个独立物理层 / 106 次层计算 (26+28×2+24) [10]
- **模型规模 (SGLang):** 约 744B 目标参数（含 MTP 约 754B），约 42B 激活参数 [13]
- **上下文与输出:** 1M 词元输入，最高 128K 词元输出 (mxfp8/bf16) [10]
- **许可条件:** 连续 12 个月营收超 10 亿美元的 MaaS 提供商需通过安全审查 [11]

## 事实摘要

- **开发方:** Z.ai [9]
- **架构:** Loop Transformer (glm_loop，78 个独立层 / 106 次计算) [10]
- **主干规模:** 约 744B 目标参数（含 MTP 约 754B），约 42B 激活参数 [13]
- **权重发布时间:** 2026-12-23T11:21:22Z (Hugging Face) (截至 2026-12-23) [8]
- **许可证:** GLM-5.4 License（更新于 2026-12-23T15:32:13Z） [8]
- **上下文 / 最大输出:** 1M 词元 (1,048,576) / 128K 词元 [12]
- **输入模态:** 视频、图像、文本、文件（输出：文本） [12]
- **Bedrock 上线时间:** 2026 年 12 月 4 日（仅限 CRIS） [3]
- **Bedrock 定价:** 全球 $1.40/$4.40；美国 $1.54/$4.84（每百万词元） [3]

## GLM-5.4 Loop Transformer 架构与模态

GLM-5.4 是 Z.ai 首款基于循环 Transformer（Loop Transformer）架构构建的模型（`model_type: "glm_loop"`，架构为 `GlmLoopForConditionalGeneration`）。[1][10] 在 `config.json` 中，文本主干网络（`glm_loop_text`）的 `num_hidden_layers: 78` 由 **`loop_prelude_layers: 26`**（前导层）、**`loop_layers: 28`**（循环层）和 **`loop_coda_layers: 24`**（尾声层）组成（`26 + 28 + 24 = 78` 个独立的物理解码器层，与 `layer_types` 和 `mlp_layer_types` 中的 78 个条目相对应）。[10] 在 **`loop_cycles: 2`** 的设置下，中间的 28 层在每次前向传播中运行两次，按处理顺序共计产生 **`26 + (28 × 2) + 24 = 106` 次层执行**，而非拥有 106 个独立的权重层。[10] 关键配置参数包括 `dtype: "bfloat16"`、`hidden_size: 6144`、`num_attention_heads: 64`、`n_routed_experts: 256`、`num_experts_per_tok: 8`、`first_k_dense_replace: 3`、`loop_swa_window: 128`、`max_position_embeddings: 1048576`（1M 词元）、`num_nextn_predict_layers: 1`、`vocab_size: 154880` 以及 `mxfp8` 量化元数据（`fmt: "e4m3"`、`scale_fmt: "ue8m0"`、`weight_block_size: [1, 32]`）；视觉编码器（`glm_loop_vision`）则采用 `hidden_size: 1024`、`out_hidden_size: 6144` 和 `depth: 24`。[10]

Z.ai 在其模型卡片和文档中表示，GLM-5.4 达到了与 **2T 至 3T 参数模型**相当的智能水平；这属于开发方声明，尚无独立的第三方验证。[9][12] Z.ai 的 API 文档列出了视频、图像、文本和文件输入，文本输出，1M 词元上下文长度，最高 128K 输出词元，以及推荐的参数设置：`temperature: 1`、`top_p: 0.95`、`reasoning_effort: max`、`thinking.type: enabled` 和 `thinking.clear_thinking: false`。[12]

## GLM-5.4 开放权重、私有化部署与许可证

**2026 年 12 月 23 日**，Z.ai 在 Hugging Face（`zai-org/GLM-5.4`）上发布了 GLM-5.4 的官方开放权重，这标志着该款早在 12 月初已通过云端 API 提供的模型正式开放权重，而非全新模型的首次亮相。[7][8] 代码库提交记录 API 显示，初始提交（`cd20088dd857fdd2f08cf7a040e7d82a1133e32c`）的时间为 **`2026-12-23T11:21:22.000Z`**，而 `Update LICENSE` 提交（`e123c583d8cea643b7fec941d9b4b925a4ca4c2b`）的时间为 **`2026-12-23T15:32:13.000Z`**。[8] 模型卡片列出了通过 **SGLang**、**vLLM**、**TokenSpeed** 和 **Transformers** 进行本地推理部署的支持。[9]

SGLang 的部署指南将 GLM-5.4 描述为一款目标参数量**约 744B** 的 LoopLM 多模态混合专家（MoE）模型（若包含位于第 78 个物理层的 1 层 NextN MTP 多词元预测模块则为**约 754B**），具有**约 42B 物理激活参数**（在展开的计算路径上等效计算激活参数为**约 56B**），采用双库（dual-bank）MLA + DSA 稀疏注意力机制以及内置的 MTP。[13] 容器镜像涵盖 NVIDIA Blackwell 和 Hopper（`lmsysorg/sglang:glm-5.4`）、AMD Instinct MI350X/MI355X（`lmsysorg/sglang-rocm:glm-5.4`）、Google Cloud TPU7x（`lmsysorg/sglang-tpu:glm-5.4`）以及平头哥（T-HEAD）真武（Zhenwu）M890/810E PPU（`lmsysorg/sglang-ppu:glm-5.4`）。[13] SGLang 报告的实测可用上下文长度包括：Blackwell MXFP8 上的 **991K**、Blackwell NVFP4 上的原生 **1M**、8x H200 FP8 上的**约 256K 至 320K**、单节点真武 M890 MXFP4-FP8 上的最高 **964K**（`fp8_e4m3` KV）或 **578K**（`bfloat16` KV 池）、双节点 M890 FP8 PP3 上的 **1M**（`1.80M` `bfloat16` KV），以及 16x 真武 810E W8A8 INT8 上的 **100K 至 120K** 输入（`128K` `bfloat16` KV）。[13] 在涵盖 **11 种硬件选择的 81 项部署方案（recipes）**中，SGLang 将 **60 项标记为已验证（Verified）**，**21 项标记为未验证（Not Verified）**；具体而言，**`B200`、`GB200`、`H100`、`MI350X` 和 `MI355X` 的部署方案被列为未验证**，因此列出镜像支持并不代表验证工作已经完成。[13]

独立的 **GLM-5.4 许可证**（GLM-5.4 License，`Copyright (c) 2026 Z.AI`，联系方式 `glmlicense@z.ai`）免费授予使用、复制、修改、合并、发布、分发、再许可、销售、部署、微调及创作衍生作品的权利，前提是保留版权和许可声明并遵守适用法律（按“原样”即 "AS IS" 提供，不附带任何担保）。[11] 根据**第 2 条（Clause 2）**，**“模型即服务”（"Model as a Service"，简称 MaaS）**是指向第三方提供语言模型推理或微调访问权限（例如通过 API），使其能够对输入、参数或训练数据进行实质性控制，但明确排除 **(a)** 模型能力仅嵌入在特定功能或框架（harnesses）中的终端用户产品，以及 **(b)** 单纯将请求转发至他人托管的模型的行为。[11] 如果**被许可方或其任何关联公司**经营 MaaS 业务，**且被许可方及其关联公司在任意连续 12 个月内的总营收超过 10 亿美元**（或等值其他货币），则被许可方**在将本软件或衍生作品用于任何商业目的之前，必须先通过 Z.AI 的安全审查**，审查范围和方式“由 Z.AI 合理决定”。[11]

## GLM-5.4 在 Amazon Bedrock 上的可用性：12 月 4 日正式上线与 12 月 18 日实施指南

2026 年 12 月的两个不同 AWS 发布日期标志着 GLM 5.4 在 Amazon Bedrock 上的推广进程：AWS 于 **2026 年 12 月 4 日**宣布面向符合条件的企业客户正式上线（GA），并于 **2026 年 12 月 18 日**发布了控制台实操、Python API 及 OpenCode 实施指南。[1][2][3]

Bedrock **不**支持对 GLM 5.4 进行区域内（in-Region）按需推理。调用方必须使用以下两种跨区域推理（CRIS）配置文件之一：[2][3]

| 推理配置文件 | 模型 ID | 路由范围 | 输入 / 输出（每百万词元） | 缓存读取 / 写入（30 分钟） |
| --- | --- | --- | --- | --- |
| 全球 CRIS (Global CRIS) | `global.zai.glm-5.4` | 全球受支持的商用 AWS 区域 | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| 美国地理 CRIS (US geographic CRIS) | `us.zai.glm-5.4` | 仅限受支持的美国 AWS 区域 | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

`bedrock-runtime` 上受支持的 Bedrock 功能包括流式响应、隐式与显式提示词缓存（Responses 和 Chat Completions API）、护栏（Guardrails）、模型评估、提示词管理、工作流（Flows）以及智能体（Agents）。[3] 访问权限仅向符合条件的客户开放；AWS 指引有意向的团队联系其客户团队。[3] 值得注意的是，截至 2026 年 12 月 24 日，尽管 Z.ai 已于 2026 年 12 月 23 日在 Hugging Face 上发布了独立的 GLM-5.4 许可证，但 AWS Bedrock 的模型卡片仍显示早前的临时说明，即在 Hugging Face 发布 GLM 5.4 许可证之前适用 GLM 5.3 许可证。[3][11]

## GLM-5.4 在 Z.ai、Vercel 及编程工具中的生态上线

在上线 Bedrock 和开放权重之前，GLM-5.4 已于 2026 年 12 月 1 日在 Vercel AI Gateway 上线（`zai/glm-5.4`，提供零数据保留即 Zero Data Retention 路由选项），并于 2026 年 12 月 3 日在 AutoClaw 中推出；Z.ai 在 AutoClaw 中重点介绍了用于读取屏幕截图或报告的原生视觉输入功能，以及将完整项目文档加载至其 1M 词元上下文窗口的能力。[5][7] Z.ai 还通过 ZCode 为 GLM-5.4 提供了专门的智能体编程（agentic coding）文档。[6] AWS 则重点展示了扩展编程场景，包括游戏开发、视频创作以及 3D 与机械模型设计。[1]

## GLM-5.4 待确认事项

截至 2026 年 12 月 24 日，针对 Z.ai 声称 GLM-5.4 可媲美 2T 至 3T 参数模型的独立第三方验证、独立的私有化部署吞吐量与总成本基准测试，以及 Bedrock 各区域的真实延迟测量数据均尚未出炉。[2][3][9][12] 在 SGLang 的 81 项硬件部署方案中，仍有 21 项处于**未验证（Not Verified）**状态（涵盖 `B200`、`GB200`、`H100`、`MI350X` 和 `MI355X`）。[13] GLM-5.4 许可证未公布针对 12 个月营收超过 10 亿美元的 MaaS 运营商所要求的安全审查的具体评估标准或时间表；此外，在 12 月 23 日 Hugging Face 发布新许可证后，AWS Bedrock 的模型卡片也尚未更新其引用 GLM 5.3 许可证的临时说明。[3][11]

## 常见问题

### GLM-5.4 的开放权重是什么时候在 Hugging Face 上发布的？

Z.ai 于协调世界时（UTC）2026 年 12 月 23 日 11:21:22 在 Hugging Face（`zai-org/GLM-5.4`）上提交了 GLM-5.4 的初始版本，并于 15:32:13 UTC 更新了独立的 LICENSE 文件。Vercel AI Gateway（12 月 1 日）和 Amazon Bedrock（12 月 4 日）上的云端 API 访问均早于此次开放权重发布。 [1][7][8]

### GLM-5.4 在 config.json 中实际有多少层？

GLM-5.4 拥有 78 个独立的物理解码器层（`loop_prelude_layers: 26`、`loop_layers: 28`、`loop_coda_layers: 24`）。由于中间的 28 层会运行两次（`loop_cycles: 2`），每次前向传播按处理顺序会执行 106 次层计算（`26 + 28×2 + 24 = 106`）。 [10]

### 根据 GLM-5.4 许可证，谁必须通过 Z.AI 的安全审查？

根据第 2 条（Clause 2），如果被许可方或其任何关联公司经营模型即服务（MaaS）业务，使第三方能够对输入、参数或训练数据进行实质性控制，且被许可方及其关联公司在任意连续 12 个月内的总营收超过 10 亿美元，则在商业使用前必须通过 Z.AI 的安全审查。内嵌式的终端用户产品和单纯的请求转发不在此列。 [11]

### 在 SGLang 的 GLM-5.4 指南中，哪些硬件部署方案仍未经过验证？

在涵盖 11 种硬件选择的 81 项部署方案中，SGLang 列出了 60 项已验证（Verified）和 21 项未验证（Not Verified）。未验证组包括 B200、GB200、H100、MI350X 和 MI355X 的部署方案。 [13]

### Bedrock 上的全球（Global）和美国（US）推理配置文件有何不同？

全球配置文件（`global.zai.glm-5.4`）将请求路由至全球受支持的商用 AWS 区域，输入/输出定价为每百万词元 $1.40/$4.40。美国配置文件（`us.zai.glm-5.4`）将推理限制在受支持的美国 AWS 区域内，定价为每百万词元 $1.54/$4.84。系统不支持区域内按需推理。 [2][3]

### 为什么 AWS Bedrock 的模型卡片仍然提及 GLM 5.3 许可证？

截至 2026 年 12 月 24 日，尽管 Z.ai 已于 2026 年 12 月 23 日在 Hugging Face 上发布了独立的 GLM-5.4 许可证，但 AWS Bedrock 模型卡片仍保留了早前的临时说明，称在 GLM 5.4 许可证于 Hugging Face 发布前适用 GLM 5.3 许可证。 [3][11]

## 可引用的句子

- Z.ai 于 2026 年 12 月 23 日 11:21:22 UTC 在 Hugging Face (zai-org/GLM-5.4) 上发布了官方 GLM-5.4 开放权重，并于 15:32:13 UTC 更新了其 LICENSE 文件。 [8]
- GLM-5.4 的 config.json 定义了 78 个独立的物理层（26 个前导层 + 28 个循环层 + 24 个尾声层）且 loop_cycles 为 2，从而在每次前向传播中产生 106 次层执行。 [10]
- Z.ai 声称 GLM-5.4 达到了与 2T 至 3T 参数模型相当的智能水平，但未引用针对该声明的独立验证。 [9][12]
- SGLang 将 GLM-5.4 描述为具有约 744B 目标参数（含 1 层 NextN MTP 约 754B）和约 42B 物理激活参数的模型，并列出了 60 项已验证和 21 项未验证的部署方案（未验证包括：B200、GB200、H100、MI350X、MI355X）。 [13]
- 根据 GLM-5.4 许可证第 2 条，被许可方及其关联公司在任意连续 12 个月内总营收超过 10 亿美元的 MaaS 提供商，在商业使用前必须通过 Z.AI 的安全审查。 [11]
- Amazon Bedrock 于 2026 年 12 月 4 日面向符合条件的客户正式上线 GLM 5.4，且严格限定通过全球（每百万词元 $1.40/$4.40）和美国（$1.54/$4.84）跨区域推理配置文件调用。 [1][2][3]
- 截至 2026 年 12 月 24 日，尽管 Hugging Face 已于 12 月 23 日发布了新许可证，AWS Bedrock 的模型卡片仍未更新其引用 GLM 5.3 许可证的临时说明。 [3][11]
- 在 2026 年 12 月早些时候，GLM-5.4 已于 Vercel AI Gateway（12 月 1 日）和 AutoClaw（12 月 3 日）上线。 [5][7]

## 时间线

- 2026-12-01: Vercel 宣布 GLM 5.4 在 Vercel AI Gateway 上线。 [7]
- 2026-12-03: Z.ai AutoClaw 团队宣布具有原生视觉能力和 1M 上下文的 GLM-5.4 在 AutoClaw 上线。 [5]
- 2026-12-04: GLM 5.4 在 Amazon Bedrock 上正式上线（面向符合条件的企业客户）。 [1][3]
- 2026-12-06: 9to5Amazon 汇总了 Bedrock 的定价（全球 $1.40/$4.40）、区域支持和模型 ID。 [4]
- 2026-12-18: AWS 机器学习博客（AWS Machine Learning Blog）发布实施指南，区分了全球与美国跨区域推理配置文件。 [2]
- 2026-12-23: Z.ai 在 Hugging Face 上发布了官方 GLM-5.4 权重（11:21:22 UTC）并更新了独立的 GLM-5.4 许可证（15:32:13 UTC）。 [8][11]

## 来源

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). 发布于 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (访问于 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. 发布于 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (访问于 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. 发布于 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (访问于 2026-12-24; tier 3: official site)
4. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. 发布于 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (访问于 2026-12-19; tier 2: academic or news)
5. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). 发布于 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (访问于 2026-12-19; tier 3: official site)
6. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (访问于 2026-12-19; tier 3: official site)
7. GLM 5.4 now available on AI Gateway. Vercel. 发布于 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (访问于 2026-12-24; tier 3: official site)
8. Hugging Face Commits API (zai-org/GLM-5.4 main). Hugging Face. 发布于 2026-12-23. https://huggingface.co/api/models/zai-org/GLM-5.4/commits/main (访问于 2026-12-24; tier 3: official site)
9. GLM-5.4 Model Card (README.md). Z.ai / Hugging Face. 发布于 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/README.md (访问于 2026-12-24; tier 3: official site)
10. GLM-5.4 config.json. Z.ai / Hugging Face. 发布于 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/config.json (访问于 2026-12-24; tier 3: official site)
11. GLM-5.4 License. Z.ai / Hugging Face. 发布于 2026-12-23. https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE (访问于 2026-12-24; tier 3: official site)
12. GLM-5.4 - Overview. Z.ai Developer Docs. https://docs.z.ai/guides/llm/glm-5.4 (访问于 2026-12-24; tier 3: official site)
13. GLM-5.4 - SGLang Documentation. SGLang. https://docs.sglang.io/cookbook/autoregressive/GLM/GLM-5.4 (访问于 2026-12-24; tier 3: official site)

## 引用本页

Mimirwiki. "GLM-5.4." 版本 eb4c7285, 2026-12-24. https://mimirwiki.com/zh/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/zh/wiki/glm-5-4](https://mimirwiki.com/zh/wiki/glm-5-4)
