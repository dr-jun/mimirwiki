---
title: "MolmoWeb 2"
subtitle: "Ai2 采用强化学习训练并公开训练方案的视觉网页智能体系列"
canonical_url: https://mimirwiki.com/zh/wiki/molmoweb-2
language: zh
page_class: entity
revision_sha256: cdcb54a4d19028c0d573907512a0e1f379f1898724fa2c8d9a583bdaf5e7d325
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/zh/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/zh/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/zh/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  es: https://mimirwiki.com/es/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/zh/wiki/molmoweb-2](https://mimirwiki.com/zh/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2 是艾伦人工智能研究所（Ai2）于 2026 年 12 月 2 日以 Apache-2.0 许可证发布的开放视觉网页智能体系列，提供 40 亿、90 亿和 270 亿参数版本。该系列基于 Qwen3.5 和 Qwen3.6 多模态模型，经过两阶段监督微调和真实网站上的强化学习，并公开了模型权重、数据集、训练代码和评测工具。

MolmoWeb 2 是艾伦人工智能研究所（Allen Institute for AI，Ai2）于 2026 年 12 月 2 日发布的视觉网页智能体系列，公开了训练方案，提供 40 亿、90 亿和 270 亿参数三个版本。给定自然语言任务后，MolmoWeb 2 智能体查看浏览器截图，并以结构化工具调用的形式输出点击、输入、滚动和页面跳转等浏览器操作。

**别名:** MolmoWeb2, 몰모웹 2

## 关键事实

- **开发机构:** 艾伦人工智能研究所（Allen Institute for AI，Ai2） [1]
- **发布日期:** 2026-12-02 [1]
- **参数规模:** 40 亿、90 亿和 270 亿参数 [2]
- **许可证:** Apache-2.0 (截至 2026-12-07) [3]

## 事实摘要

- **开发机构:** 艾伦人工智能研究所（Ai2），另有华盛顿大学（UW）和卡内基梅隆大学（CMU）的共同作者参与 [2]
- **发布日期:** 2026-12-02 [1]
- **前代产品:** MolmoWeb（发布于 2026-03-24） [6]
- **参数规模:** 40 亿（Qwen3.5-4B）、90 亿（Qwen3.5-9B）、270 亿（Qwen3.6-27B） [5]
- **输入模态:** 任务文本、最近 30 步的文本记录、当前浏览器截图 [5]
- **输出格式:** 一段思考文本和一次 computer_use 工具调用（坐标范围为 0 至 1000） [5]
- **许可证:** Apache-2.0 (截至 2026-12-07) [3]
- **代码仓库:** github.com/allenai/molmoweb [5]

## MolmoWeb 2 概述与发布沿革

艾伦人工智能研究所（Ai2）于 2026 年 12 月 2 日发布 MolmoWeb 2。它是第一代开放视觉网页智能体 MolmoWeb 的后续版本。第一代 MolmoWeb 于 2026 年 3 月 24 日推出，完整代码库于同年 4 月 10 日发布。[1][6] 第一代 MolmoWeb 主要从操作演示中学习浏览器自动化。MolmoWeb 2 加入了在真实网站上进行的强化学习（RL），扩充了安全训练，并继续公开完整的训练方案。[1][2]

Ai2 以 Apache-2.0 许可证发布了三个参数规模（40 亿、90 亿和 270 亿）的模型权重，在 Hugging Face 上公布了第一和第二阶段的中间检查点，并在 GitHub 的 `allenai/molmoweb` 仓库中提供训练数据集、数据生成流程、训练脚本和评测框架。[1][3][4][5] 早期的 MolmoWeb 1 代码保留在 `v1.0` 标签和 `molmoweb1` 分支，已停止更新。[5]

## MolmoWeb 2 的架构、训练数据与强化学习

MolmoWeb 2 系列以 Qwen 多模态模型为基础。MolmoWeb2-4B、MolmoWeb2-9B 和 MolmoWeb2-27B 分别采用 Qwen3.5-4B、Qwen3.5-9B 和 Qwen3.6-27B。[5] 执行任务时，智能体在每一步接收自然语言描述的任务、此前 30 步的文本记录和当前浏览器截图，随后输出一段思考文本和一次 `computer_use` 工具调用。点击坐标归一化到 0 至 1000 的范围。[5]

训练分为三个阶段，依次为第一阶段监督微调（SFT）、第二阶段监督微调，以及在真实网站上的异步强化学习。[2][5] 已发布的监督微调数据集包括 MolmoWebMix2（6.2 万条网页操作轨迹，涵盖长尾网站、跨网站任务和安全拒答）、MolmoWebMix2-Grounding（7.1 万条指向定位与网页元素定位样例）和 MolmoWebMix2-VQA（7.1 万条基于截图的问答样例）。[5] 作者在技术报告中指出，异步强化学习循环结合每次仅调用一次大语言模型（LLM）评判器进行奖励打分，使单步运行速度达到原先的约 3 倍，并带来了基准测试中最大幅度的提升。[2]

## MolmoWeb 2 的基准测试结果与评测条件

Ai2 公布的 MolmoWeb 2 评测在 Browser Use 环境中进行，浏览器视口为 1280×720，每项任务最多执行 100 步，采样温度为 0.7，`top_p` 为 0.8。每项基准测试运行一次，对运行结果评判三次并取平均值。[5] MolmoWeb2-27B（RL）在 Online-Mind2Web 和 Odysseys 上的结果由各基准测试的作者评判，用于各自的官方排行榜。[5]

| 模型（RL） | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2（过程 / 结果） | Odysseys（平均 / 完美完成） |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89.1% | 60.3% | 62.4% | 55.3% / 34.2% | 55.3% / 30.5% |
| MolmoWeb2-9B | 88.5% | 66.8% | 65.8% | 52.7% / 34.5% | 63.2% / 38.5% |
| MolmoWeb2-27B | 94.2% | 75.3% | 68.4% | 67.2% / 41.6% | 73.3% / 46.0% |

对于 270 亿参数版本，强化学习使其在 Online-Mind2Web 上的成功率从第二阶段监督微调后的 64.8% 升至 75.3%，在 Odysseys 上的任务完美完成率从 37.8% 升至 46.0%。[2][5] 据 Ai2 报告，MolmoWeb2-27B 在这些基准测试中优于此前公开训练方案的网页智能体，与 GLM-5.3-Flash、Gemini 2.5 Computer Use 和 GPT-5.4 的表现相当，其 Odysseys 成绩也与 Claude Opus 4.6 公布的 44.5% 接近。发布材料未涵盖独立第三方在其他真实网站上的复现结果。[1][2]

## MolmoWeb 2 的安全训练与软件要求

MolmoWeb 2 在监督微调中加入了拒答训练样例，使智能体能够拒绝协助欺诈或传播错误信息等有害请求。[1][2] 据技术报告，加入拒答数据后，MolmoWeb2-27B 在 WebTailBench-Refusals 上的拒答率从 61.9% 升至 95.5%，SafeArena 安全评分从 38.3 升至 55.8。[2]

在本地运行 `allenai/molmoweb` 代码库需要 Python 3.10 至 3.12（`>=3.10,<3.13`）和 `uv`，以及用于控制浏览器的 Playwright Chromium。[5] 据 Ai2 说明，在配有 GPU 的机器上部署模型权重并提供推理服务时使用 vLLM。仓库文档记载的测试版本为 vLLM 0.19.1 和 `transformers` 5.18.0。[5]

## 常见问题

### 什么是 MolmoWeb 2？

MolmoWeb 2 是艾伦人工智能研究所（Ai2）于 2026 年 12 月 2 日发布的视觉网页智能体系列，公开了训练方案，提供 40 亿、90 亿和 270 亿参数版本。它通过读取截图并发出结构化的浏览器工具调用，自动完成多步骤网页浏览任务。 [1][3]

### MolmoWeb 2 如何与网页交互？

每一步中，MolmoWeb 2 都会接收自然语言描述的目标、最近 30 步的文本记录和当前浏览器截图，随后输出一段思考文本和一次 computer_use 工具调用，以执行点击、输入、滚动或访问网址等操作。屏幕坐标归一化到 0 至 1000 的范围。 [3][5]

### 强化学习在 MolmoWeb 2 中起了什么作用？

据 Ai2 的技术报告，在真实网站上进行异步强化学习，并通过单次调用大语言模型评判器计算奖励，使单步训练速度达到原先的约 3 倍。MolmoWeb2-27B 在 Online-Mind2Web 上的成功率从 64.8% 升至 75.3%，在 Odysseys 上的任务完美完成率从 37.8% 升至 46.0%。 [2]

### MolmoWeb 2 的模型权重和训练数据集是开源的吗？

是。Ai2 在 Hugging Face 和 GitHub 上以 Apache-2.0 许可证发布了 40 亿、90 亿和 270 亿参数版本的模型权重、监督微调的中间检查点、训练数据集（MolmoWebMix2、MolmoWebMix2-Grounding 和 MolmoWebMix2-VQA）、训练代码和评测框架。 [1][3][4][5]

## 可引用的句子

- Ai2 于 2026 年 12 月 2 日以 Apache-2.0 许可证发布 MolmoWeb 2，提供 40 亿、90 亿和 270 亿参数版本。 [1][3]
- MolmoWeb2-4B、MolmoWeb2-9B 和 MolmoWeb2-27B 分别基于 Qwen3.5-4B、Qwen3.5-9B 和 Qwen3.6-27B。 [5]
- 据 Ai2 报告，MolmoWeb2-27B（RL）在 WebVoyager、Online-Mind2Web 和 DeepShop 上分别取得 94.2%、75.3% 和 68.4% 的成绩，在 Odysseys 上的任务完美完成率为 46.0%。 [2][5]
- 在真实网站上进行的异步强化学习使 MolmoWeb2-27B 在 Online-Mind2Web 上的成功率从 64.8% 升至 75.3%，在 Odysseys 上的任务完美完成率从 37.8% 升至 46.0%。 [2]
- 在监督微调中加入拒答数据后，MolmoWeb2-27B 在 WebTailBench-Refusals 上的拒答率从 61.9% 升至 95.5%，SafeArena 评分从 38.3 升至 55.8。 [2]

## 时间线

- 2026-03-24: Ai2 发布第一代开放视觉网页智能体 MolmoWeb。 [6]
- 2026-04-10: Ai2 发布 MolmoWeb 1 的完整代码库、标注工具和评测框架。 [6]
- 2026-12-02: Ai2 宣布推出 40 亿、90 亿和 270 亿参数版本的 MolmoWeb 2，并发布技术报告、数据集和代码。 [1][2][4]
- 2026-12-05: Ai2 更新 Hugging Face 上的 MolmoWeb2-4B 模型卡，补充完整的训练和评测细节。 [3]

## 来源

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). 发布于 2026-12-02. https://allenai.org/blog/molmoweb2 (访问于 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. 发布于 2026-12. https://allenai.org/papers/molmoweb2 (访问于 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). 发布于 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (访问于 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). 发布于 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (访问于 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (访问于 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). 发布于 2026-03-24. https://allenai.org/blog/MolmoWeb (访问于 2026-12-07; tier 3: official site)

## 引用本页

Mimirwiki. "MolmoWeb 2." 版本 cdcb54a4, 2026-12-07. https://mimirwiki.com/zh/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/zh/wiki/molmoweb-2](https://mimirwiki.com/zh/wiki/molmoweb-2)
