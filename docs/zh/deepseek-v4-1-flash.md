---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeek推出的开源权重多模态混合专家（MoE）模型系列，2026年12月14日更新至DeepSeek-V4.1-Flash-1214"
canonical_url: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
language: zh
page_class: entity
revision_sha256: 13744e541c2019567d1fa0acc6566d1a31f4d74c15cf4c95aa5dab067a7323a4
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash](https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> DeepSeek-V4.1-Flash最早于2026年9月10日发布（包含552B基础参数与196B Engram参数，支持1M词元上下文窗口），并于10月更新至1017检查点。2026年12月14日，DeepSeek在网页端、App及API全面升级为DeepSeek-V4.1-Flash-1214，同时保持deepseek-flash API名称与定价不变。基于MIT许可发布的1214版本提升了长周期电脑操作与并行工具调用能力，并在OSWorld V2.1的82任务离线子集上报告取得83.3分。

DeepSeek-V4.1-Flash是DeepSeek在MIT许可证下发布的开源权重多模态混合专家（MoE）模型系列，支持文本与视觉输入，并通过API名称deepseek-flash提供托管调用。

**别名:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## 关键事实

- **开发机构:** DeepSeek [1]
- **最新检查点:** DeepSeek-V4.1-Flash-1214（2026年12月14日） (截至 2026-12-15) [1]
- **API名称与定价:** deepseek-flash（12月14日更新后保持不变） (截至 2026-12-15) [2]
- **模型架构:** 552B基础 + 196B Engram（共748B参数），MoE [7]
- **许可证与上下文:** MIT许可证 / 1M上下文，最大输出384K (截至 2026-12-15) [4]

## 事实摘要

- **模型系列:** DeepSeek-V4.1-Flash [1]
- **类别:** 多模态MoE语言模型 [4]
- **许可证:** MIT（Hugging Face开源权重） [5]
- **API模型名称:** deepseek-flash（指向1214版本） [4]
- **当前版本:** DeepSeek-V4.1-Flash-1214（2026年12月14日） [2]
- **上一版本:** DeepSeek-V4.1-Flash-1017（2026年10月17日） [2]
- **技术报告:** arXiv:2609.19969（2026年9月17日） [7]
- **训练硬件:** 在NVIDIA与Ascend 950DT GPU上联合训练 [2]

## DeepSeek-V4.1-Flash架构与参数构成

DeepSeek于2026年9月10日推出具备原生视觉支持的多模态混合专家（MoE）模型DeepSeek-V4.1-Flash，随后于2026年9月17日发布技术报告（arXiv:2609.19969），并于2026年10月17日发布1017检查点。[1][7] 技术报告明确其参数规模为**5520亿基础参数**与**1960亿Engram参数**（合计7480亿），托管API支持100万词元上下文窗口以及最高384K输出词元。[4][7]

2026年12月初，Axel Labs还演示了在单张24GB RTX 4090 GPU搭配AMD EPYC 9534 CPU及468.1 GiB主机常驻内存的环境下运行1017权重（原始FP8 + MXFP4精度下共748B参数）。[8]

## DeepSeek-V4.1-Flash-1214更新、基准测试与电脑操作

2026年12月14日，DeepSeek在网页端、App和API中将1017版本替换为`DeepSeek-V4.1-Flash-1214`，并指出该模型在NVIDIA与Ascend 950DT GPU上联合训练，以MIT许可证发布于Hugging Face。[1][2][5] API调用方继续使用`deepseek-flash`，定价不变，且同时支持思考（默认）与非思考模式、视觉理解及工具调用。[2][4][6]

| 基准测试（官方报告） | DeepSeek-V4.1-Flash-1214 | 报告测试条件 | 来源 |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | 使用Claude Code测试框架测得的编程智能体分数 | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek 12月14日更新日志 | [2] |
| SWE-sweep | 13.1 | 使用Claude Code测试框架测得的编程智能体分数 | [2] |
| OSWorld V2.1 | 83.3 | 官方离线子集（82项任务，无互联网访问） | [2] |
| THU-ResearchMath | 65.7 | 清华大学65题非公开数据集 | [2] |

DeepSeek表示，`1214`在保持输出长度相近的同时通过并行工具调用缩短了端到端实际运行时间，并增强了长周期电脑操作能力。[1][2] DeepSeek的电脑操作指南明确将模型的屏幕推理与动作规划，同持有权限并执行实际桌面操作的外部智能体框架及本地执行程序区分开来。[1][3]

## DeepSeek-V4.1-Flash开源权重与API接入

开发者既可从Hugging Face自部署MIT许可的`deepseek-ai/DeepSeek-V4.1-Flash-1214`权重，也可通过OpenAI兼容格式（`https://api.deepseek.com`）或Anthropic兼容格式（`https://api.deepseek.com/anthropic`）调用托管的`deepseek-flash`接口。[4][5][6] DeepSeek定价页面列明`deepseek-flash`支持1M上下文、384K最大输出、JSON输出、工具调用、Responses API及视觉输入，价格保持不变（缓存命中输入低谷期低至每百万词元0.003美元 / 高峰期0.006美元）。[4]

## DeepSeek-V4.1-Flash评估说明与未验证事项

2026年12月14日公布的所有基准测试数据均来自DeepSeek自身的发布说明，且对应特定测试框架或子集，包括82项任务的离线OSWorld V2.1子集（无互联网访问）及清华大学非公开数学测试集。[2] DeepSeek方面也指出，尽管1214可与更大规模的开源模型竞争，但与领先的闭源商业模型相比仍存在差距。[1]

截至2026年12月15日，1214基准成绩的独立第三方复现、与竞品的完整套件对比、真实桌面自动化成功率以及在第三方智能体框架中的兼容性尚未经过验证。[2][3]

## 常见问题

### 2026年12月14日的DeepSeek-V4.1-Flash-1214更新带来了哪些变化？

DeepSeek在网页端、App和API中以DeepSeek-V4.1-Flash-1214取代了10月的1017检查点，强化了长周期电脑操作与并行工具调用，同时保持deepseek-flash API名称与定价不变。 [1][2][4]

### DeepSeek-V4.1-Flash-1214权重依据什么许可证发布？

deepseek-ai/DeepSeek-V4.1-Flash-1214的Hugging Face官方模型卡标注为MIT许可证。 [5]

### 报告中的OSWorld V2.1 83.3分是如何评测的？

DeepSeek更新日志说明，该83.3分是在无互联网访问的官方82任务离线子集上测得的，独立第三方的复现尚未得到验证。 [2]

### DeepSeek-V4.1-Flash-1214能否独立控制桌面电脑？

不能。DeepSeek电脑操作指南将模型的屏幕分析与动作决策同持有权限并执行桌面操作的外部智能体框架和本地执行程序区分开来。 [1][3]

## 可引用的句子

- 2026年12月14日，DeepSeek在网页端、App和API中以DeepSeek-V4.1-Flash-1214替换DeepSeek-V4.1-Flash-1017，并保持deepseek-flash API名称与定价不变。 [1][2][4][6]
- DeepSeek-V4.1-Flash-1214在NVIDIA与Ascend 950DT GPU上联合训练，并以MIT许可证发布于Hugging Face。 [2][5]
- DeepSeek报告称，1214通过并行工具调用缩短了实际任务耗时，并在82任务离线OSWorld V2.1子集上取得83.3分，在Terminal Bench 4.1上取得61.1分。 [1][2]
- DeepSeek的电脑操作文档区分了模型的推理能力与实际操控桌面应用的外部智能体框架及本地执行程序。 [1][3]
- 技术报告arXiv:2609.19969指出模型包含552B基础参数与196B Engram参数（共748B），托管API支持1M上下文窗口与384K最大输出。 [4][7]

## 时间线

- 2026-09-10: DeepSeek推出基于MIT许可证的多模态MoE模型DeepSeek-V4.1-Flash。 [1]
- 2026-09-17: DeepSeek提交技术报告arXiv:2609.19969，详细说明552B基础参数加196B Engram参数及1M上下文。 [7]
- 2026-10-17: DeepSeek在Hugging Face与API上发布DeepSeek-V4.1-Flash-1017检查点。 [1][2]
- 2026-12-03: Axel Labs演示在单张24GB RTX 4090及468.1 GiB服务器内存上运行DeepSeek-V4.1-Flash-1017。 [8]
- 2026-12-14: DeepSeek将网页端、App和deepseek-flash API升级为MIT许可的DeepSeek-V4.1-Flash-1214，价格不变并改进电脑操作能力。 [1][2][5]

## 来源

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. 发布于 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (访问于 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. 发布于 2026-12-14. https://api-docs.deepseek.com/updates/ (访问于 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (访问于 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (访问于 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. 发布于 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (访问于 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (访问于 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. 发布于 2026-09-17. https://arxiv.org/html/2609.19969 (访问于 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. 发布于 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (访问于 2026-12-15; tier 3: official site)

## 引用本页

Mimirwiki. "DeepSeek-V4.1-Flash." 版本 13744e54, 2026-12-15. https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash](https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash)
