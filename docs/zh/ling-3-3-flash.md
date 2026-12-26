---
title: "Ling-3.3-flash"
subtitle: "蚂蚁集团 inclusionAI 发布的 MIT 许可证 5600 亿参数（250 亿激活参数）原生多模态混合专家（MoE）语言模型，支持 100 万词元上下文窗口"
canonical_url: https://mimirwiki.com/zh/wiki/ling-3-3-flash
language: zh
page_class: entity
revision_sha256: 596bf664aeaef804f5915e48e1a711cbeed572dce2e948be625a17d590fe69cd
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/zh/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/zh/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ling-3-3-flash](https://mimirwiki.com/zh/wiki/ling-3-3-flash)

# Ling-3.3-flash

> Ling-3.3-flash 于 2026 年 12 月 24 日基于 MIT 许可证发布，作为 Ling-3.2-flash（2026 年 12 月 7 日发布）的继任模型，保持了相同的参数规模，采用压缩稀疏注意力机制、72 层 MoE 骨干网络（512 个路由专家，每次激活 8 个）以及可选的 DSpark 投机解码技术。在开发者的模型卡中，其自报得分相较于 Ling-3.2-flash 大幅提升：Artificial Analysis Intelligence Index v5.1.1 从 30 升至 41，Terminal-Bench-Science 0.1 从 19.1% 升至 39.0%，HLE Diamond 从 18.5 升至 37.1，AutomationBench-AA 从 64.4 升至 78.7。官方的 vLLM 和 SGLang 部署方案支持 H200、B200、B300 和 GB300 GPU。

Ling-3.3-flash 是由蚂蚁集团旗下 inclusionAI 于 2026 年 12 月 24 日在 MIT 许可证下发布的开放权重原生多模态混合专家（Mixture-of-Experts，MoE）语言模型，总参数量为 5600 亿（SGLang 文档描述为约 5640 亿），每个词元（token）激活 250 亿参数。该模型采用分块 FP8（block-FP8）权重格式，可在 1,048,576 个词元的上下文窗口内接收文本、图像和视频输入。

**别名:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## 关键事实

- **开发者与许可证:** inclusionAI（蚂蚁集团），MIT 许可证 [3]
- **发布日期:** 2026 年 12 月 24 日（距 Ling-3.2-flash 发布 17 天） [3]
- **参数规模:** 总参数 5600 亿（SGLang 记录为约 5640 亿），每词元激活 250 亿 [5]
- **上下文与模态:** 1,048,576 个词元；支持文本、图像和视频输入 [4]
- **模型卡基准测试亮点:** AAII v5.1.1：41（较 3.2-flash 提升 11 分）；AutomationBench-AA：78.7（自报数据） [5]
- **SGLang 4× GB300 DSpark 增益:** 1.36× 几何平均流式加速比（1K 输入且并发数 c=1 时：从 124.9 提升至 201.7 词元/秒） (截至 2026-12-25) [2]

## 事实摘要

- **模型 ID:** inclusionAI/Ling-3.3-flash [3]
- **架构:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **骨干网络规格:** 72 层，512 个专家（激活 8 个），1 个共享专家，隐藏层维度 4,096 [4]
- **视觉编码器:** qwen3_moe_vit（27 层，隐藏层维度 1,152，输出维度 4,608） [4]
- **权重格式:** FP8（e4m3，128×128 分块大小），磁盘占用约 567 GB [2]
- **许可证:** MIT [3]
- **前代模型:** inclusionAI/Ling-3.2-flash（2026 年 12 月 7 日） [6]
- **Hugging Face 活跃度:** 1,283 次下载，293 次点赞（截至 2026 年 12 月 26 日） [3]

## Ling-3.3-flash 架构与参数配置

`inclusionAI/Ling-3.3-flash` 于 2026 年 12 月 24 日在 Hugging Face 上以 **MIT 许可证**发布（标签为 `en`、`zh`、`image-text-to-text`），距 `Ling-3.2-flash`（2026 年 12 月 7 日）发布仅 17 天，两者保持了相同的标称参数规模。[3][6] 其模型卡标明**总参数量为 5600 亿**，**每词元激活参数量为 250 亿**；而 SGLang 于 12 月 25 日发布的部署文档则指出其**总参数量约为 5640 亿**，权重占用磁盘空间约为 **567 GB**。[2][5]

官方 `config.json` 定义了 `BailingMoeV3VLForConditionalGeneration`（`bailing_moe_v3_vl`）架构，将 `bailing_hybrid` 文本骨干网络（**72 层**，前 4 层为稠密层，**隐藏层大小 4,096**，**512 个路由专家**且**每词元激活 8 个**外加 1 个共享专家，词表大小 **157,184**，以及 **1,048,576 词元**上下文）与 `qwen3_moe_vit` 视觉编码器（**27 层**，隐藏层大小 1,152，输出隐藏层大小 4,608）相结合。[4] 模型权重采用动态**分块 FP8**（`e4m3`，`[128, 128]` 分块），而视觉层、词嵌入层、`lm_head` 以及部分选定的索引器/路由器投影层则保持未量化状态。[4] 由于多模态处理器（`BailingMM2Processor`）以自定义代码形式提供，vLLM 和 SGLang 的部署方案均需传入 `--trust-remote-code` 参数。[1][2]

## 相较于 Ling-3.2-flash 的自报基准测试提升

截至 2026 年 12 月 26 日，所有已公布的准确率与推理能力对比数据均来自 inclusionAI 官方的 `Ling-3.3-flash` 模型卡（`README.md`），而非经核实的第三方排行榜页面。[5]

| 基准测试（模型卡自报数据） | Ling-3.2-flash | Ling-3.3-flash | 变化幅度 |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 分 |
| Terminal-Bench-Science 0.1 | 19.1% | **39.0%** | +19.9 个百分点 |
| HLE Diamond | 18.5 | **37.1** | +18.6 分 |
| AutomationBench-AA | 64.4 | **78.7** | +14.3 分 |
| GDP.pdf（满足全部要求） | 24.8% | **38.0%** | +13.2 个百分点 |
| AA-Omniscience 幻觉率（越低越好） | 34.7% | **20.8%** | 相对降低 40% |
| AA-Omniscience 准确率 | 31.8% | **34.0%** | +2.2 个百分点 |

README 文件指出，模型卡中列出的部分次要评测对测试框架进行了自定义调整（例如，优化了 `SkillsBench` 和 `Toolathlon` 子集的评分标准或运行环境，并使用 Claude Code 运行了 `ProgramBench`、`SWE-Marathon v1.2` 和 `FrontierSWE v2`）。[5]

## vLLM 与 SGLang 部署方案及 DSpark 解码

两大主流开源推理引擎均在模型发布后立即推出了专属部署方案。[1][2]

- **vLLM 部署方案（vLLM Recipes）**：基于 `vllm` 每日构建版（nightly），面向 **8× H200** GPU 采用张量并行与专家并行（Tensor + Expert Parallelism），支持压缩稀疏注意力、分块 FP8 权重、图像/视频输入、前缀缓存（prefix caching）、分块预填充（chunked prefill）以及可选的 DSpark 投机解码。[1]
- **SGLang 部署指南（SGLang Cookbook，2026 年 12 月 25 日更新）**：提供 Docker 镜像 `lmsysorg/sglang:ling-3.3-flash`，适配 NVIDIA **GB300、B300、B200 和 H200** GPU，支持自动 `ling3` 推理与工具调用解析器、HiCache、预填充/解码分离（prefill/decode disaggregation），以及使用独立草稿检查点 `inclusionAI/Ling-3.3-flash-dspark` 的可选 **DSpark** 投机解码。[2]

## SGLang 4× GB300 (TP4) 吞吐量与 GSM8K 实测数据

SGLang 于 12 月 25 日发布的文档报告了在 **4× NVIDIA GB300** GPU 上采用张量并行度 4（TP4）的单节点实测结果，对比了标准解码与 **DSpark**（生成 512 个词元，零缓存输入词元）的性能表现。[2]

| 输入词元数 | 并发客户端数 | 标准解码（输出词元/秒） | DSpark（输出词元/秒） | 加速比 |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124.9 | **201.7** | 1.61× |
| 1K | 8 | 729.1 | **925.5** | 1.27× |
| 1K | 16 | 1,163.4 | **1,438.0** | 1.24× |
| 1K | 32 | 1,776.0 | **2,105.6** | 1.19× |
| 8K | 1 | 122.1 | **204.4** | 1.67× |
| 8K | 4 | 365.4 | **495.7** | 1.36× |
| 32K | 1 | 103.0 | **151.6** | 1.47× |
| 32K | 4 | 236.6 | **279.5** | 1.18× |

在上述八项工作负载中，DSpark 实现了 **1.36× 的几何平均加速比**。[2] 在 GSM8K 测试中（贪婪解码、关闭思考模式、32 个并发请求、768 词元上限），标准解码得分为 **1,275/1,319（96.66%）**，DSpark 得分为 **1,273/1,319（96.51%）**。[2]

## 验证状态与待确认事项

截至 2026 年 12 月 26 日，`Ling-3.3-flash` 所报告的 v5.1.1、`AutomationBench-AA`、`GDP.pdf`、`AA-Omniscience` 和 `HLE Diamond` 分数尚未获得**独立的第三方排行榜验证**（例如 Artificial Analysis 官方榜单本身），模型卡中的所有基准测试结果仍为开发者自报数据。[5] 此次发布未附带经同行评审的论文或独立的技术报告链接。[3][5]

启用 DSpark 投机解码的用户必须确认是否具备对独立草稿仓库 `inclusionAI/Ling-3.3-flash-dspark` 的访问权限；此外，SGLang 明确指出，在其两个已验证的单节点 GB300 方案之外的非默认 Playground 参数覆盖配置均未经验证。[2] 另需注意，`Ling-3.3-flash` 的 README 将总参数量描述为 5600 亿，而 SGLang 部署指南则将参数量四舍五入为约 5640 亿。[2][5]

## 常见问题

### Ling-3.3-flash 的参数量和许可证分别是什么？

其模型卡标明总参数量为 5600 亿（SGLang 文档记为约 5640 亿），每词元激活参数量为 250 亿。该模型于 2026 年 12 月 24 日基于宽松的 MIT 许可证发布，采用分块 FP8 权重格式（磁盘占用约 567 GB）。 [2][3][5]

### 与 Ling-3.2-flash 相比，Ling-3.3-flash 提升了多少？

根据开发者自报的模型卡数据，Ling-3.3-flash 在 Artificial Analysis Intelligence Index v5.1.1 上从 30 升至 41，在 Terminal-Bench-Science 0.1 上从 19.1% 升至 39.0%，在 HLE Diamond 上从 18.5 升至 37.1，在 AutomationBench-AA 上从 64.4 升至 78.7，在 GDP.pdf 上从 24.8% 升至 38.0%，同时将 AA-Omniscience 幻觉率从 34.7% 降至 20.8%。目前尚未确认有独立第三方验证结果。 [5]

### 官方 vLLM 和 SGLang 部署方案支持哪些 GPU？

vLLM 的每日构建版方案默认针对 8× H200 采用张量并行与专家并行，而 SGLang 于 12 月 25 日发布的指南涵盖 NVIDIA GB300、B300、B200 和 H200 GPU（并提供了在 TP4 配置下基于 4× GB300 的已验证单节点基准测试数据）。 [1][2]

### Ling-3.3-flash 中的 DSpark 是什么？

DSpark 是一种可选的投机解码配置，使用独立的草稿检查点 inclusionAI/Ling-3.3-flash-dspark。在 4× GB300 GPU 上，SGLang 测得其在八项工作负载中实现了 1.36× 的几何平均流式加速比，同时保持了几乎一致的 GSM8K 准确率（96.51% 对比 96.66%）。 [2]

### Ling-3.3-flash 能否处理图像和长视频输入？

可以。它是一款原生多模态模型，结合了 27 层视觉编码器与 1,048,576 词元的上下文窗口，支持文本、图像和视频输入（运行 BailingMM2Processor 时需启用 --trust-remote-code）。 [2][4][5]

## 可引用的句子

- inclusionAI（蚂蚁集团）于 2026 年 12 月 24 日在 MIT 许可证下发布了 Ling-3.3-flash，支持文本、图像和视频输入，并具备 1,048,576 词元的上下文窗口。 [3][4][5]
- config.json 定义了采用分块 FP8（e4m3，128×128）量化的 72 层 bailing_hybrid MoE 骨干网络（512 个专家，每词元激活 8 个，隐藏层大小 4,096）以及 27 层 qwen3_moe_vit 视觉编码器。 [4]
- 模型卡自报了相较于 Ling-3.2-flash 在多项指标上的提升，包括 Artificial Analysis Intelligence Index v5.1.1（30 升至 41）、Terminal-Bench-Science 0.1（19.1% 升至 39.0%）、HLE Diamond（18.5 升至 37.1）、AutomationBench-AA（64.4 升至 78.7）以及 AA-Omniscience 幻觉率（34.7% 降至 20.8%）。 [5]
- SGLang 报告称，在采用 TP4 的 4× NVIDIA GB300 GPU 上，DSpark 投机解码在八项工作负载中实现了 1.36× 的几何平均流式加速比（在 1K 输入、并发数为 1 时，输出吞吐量从 124.9 提升至 201.7 词元/秒）。 [2]
- vLLM 部署方案（vLLM Recipes）为 8× H200 GPU 提供了基于每日构建版的服务配置，支持张量并行与专家并行、FP8、压缩稀疏注意力以及可选的 DSpark 解码。 [1]

## 时间线

- 2026-12-07: inclusionAI 在 Hugging Face 上发布 Ling-3.2-flash。 [6]
- 2026-12-24: inclusionAI 在 Hugging Face 上以 MIT 许可证发布 Ling-3.3-flash，具备 5600 亿/250 亿参数的 MoE 规格与 100 万词元上下文窗口。 [3][4][5]
- 2026-12-25: SGLang 更新其 Ling-3.3-flash 部署指南，新增对 DSpark 的支持以及 4× GB300 TP4 吞吐量与 GSM8K 基准测试结果。 [2]

## 来源

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (访问于 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. 发布于 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (访问于 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). 发布于 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (访问于 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). 发布于 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (访问于 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). 发布于 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (访问于 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). 发布于 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (访问于 2026-12-26; tier 3: official site)

## 引用本页

Mimirwiki. "Ling-3.3-flash." 版本 596bf664, 2026-12-26. https://mimirwiki.com/zh/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/zh/wiki/ling-3-3-flash](https://mimirwiki.com/zh/wiki/ling-3-3-flash)
