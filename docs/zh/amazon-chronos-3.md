---
title: "Amazon Chronos-3"
subtitle: "亚马逊采用 Apache 2.0 许可证发布的概率时间序列基础模型系列"
canonical_url: https://mimirwiki.com/zh/wiki/amazon-chronos-3
language: zh
page_class: entity
revision_sha256: 584e716c73caab06cdb599d721046eda08696c4681cd1fd684ca35dd0c7f1f85
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/zh/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/zh/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/zh/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  hi: https://mimirwiki.com/hi/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/zh/wiki/amazon-chronos-3](https://mimirwiki.com/zh/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Chronos-3 提供五种规格，从 2500 万参数的 chronos-3-tiny 到 15 亿参数的 chronos-3-large，支持单变量、多变量及纳入协变量的零样本预测。与 Chronos-2 相比，最大上下文长度从 8,192 个时间步增至 32,768 个，输出分位数从 21 个增至 103 个（0.001 至 0.999）。它新增自然语言引导，由独立的大语言模型将事件描述转换为结构化文本，并可直接预测总和、最大值和最小值的概率分布。发布博客、GitHub v3.0.0 标签、PyPI 3.0.0 软件包及 Hugging Face 模型卡均标注为 2026 年 12 月 4 日，README 的 News 条目则标注为 12 月 6 日。

Amazon Chronos-3 是 Amazon Science 于 2026 年 12 月以 Apache 2.0 许可证发布的开放权重概率时间序列基础模型（TSFM）系列。

**别名:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## 关键事实

- **开发者:** Amazon Science [1]
- **发布日期:** 2026 年 12 月 4 日（README 的 News 条目标注为 12 月 6 日） [2]
- **许可证:** Apache 2.0 [2]
- **模型规格:** 5 种（2500 万、4600 万、1.56 亿、4.73 亿和 15 亿参数） [2]
- **最大上下文长度:** 32,768 个时间步 [5]
- **分位数水平:** 103 个（0.001 至 0.999） [1]

## 事实摘要

- **开发者:** Amazon Science [1]
- **首次发布:** 2026 年 12 月 4 日（v3.0.0） [3]
- **前代模型:** Chronos（2024 年）、Chronos-2 [7]
- **模型规格:** 从 tiny（2500 万参数）到 large（15 亿参数） [2]
- **上下文长度:** 最多 32,768 个时间步 [5]
- **分位数水平:** 103 个（0.001 至 0.999） [1]
- **许可证:** Apache 2.0 [2]

## 概述与发布日期

Amazon Science 在 2024 年 3 月发表于 arXiv 的初代 Chronos 时间序列框架（arXiv:2403.07815）及其后续版本 Chronos-2 的基础上，推出了采用 Apache 2.0 许可证的开放权重模型系列 Chronos-3。[1][7] Amazon Science 的发布博客、`chronos-forecasting` 的 GitHub 发布标签 `v3.0.0`、PyPI 软件包 `3.0.0` 及 Hugging Face 模型卡均标注为 2026 年 12 月 4 日，而 GitHub 仓库 README 的 News 栏目中对应条目的日期为 2026 年 12 月 6 日。[1][2][3][4][5][6]

## 模型系列与规格扩展

Chronos-3 提供五种参数规模，覆盖从边缘设备到数据中心的部署场景：`chronos-3-tiny`（2500 万参数，49.5 MB）、`chronos-3-mini`（4600 万参数，92.9 MB）、`chronos-3-small`（1.56 亿参数，311 MB）、`chronos-3-base`（4.73 亿参数，947 MB）和 `chronos-3-large`（15 亿参数，3.02 GB）。[2][5][6] 该系列支持单变量、多变量及纳入协变量的零样本概率预测。与 Chronos-2 相比，Chronos-3 将最大上下文窗口从 8,192 个时间步扩大至 32,768 个时间步，达到原来的四倍，同时将概率输出的分位数水平从 21 个增加到 103 个，范围为 0.001 至 0.999。[1][2][5]

## 自然语言引导与聚合预测

Chronos-3 新增两项主要功能。自然语言引导让使用者可以在预测中纳入节假日、促销活动或供应中断等定性信息。在亚马逊的处理流程中，独立的大语言模型将自由形式的事件描述转换为结构化文本，再由 Chronos-3 将其与数值型历史数据一并处理。[1][2]

直接聚合预测使模型能够直接预测整个预测区间内的总和、最大值或最小值等统计量的概率分布，省去事后对逐时间步采样结果进行蒙特卡洛聚合的步骤。[1][2][5]

## 现有局限与待确认的问题

发布时，亚马逊在文档中将 Chronos-3 的微调功能标为“即将推出”，因此零样本推理是 `chronos-forecasting` v3.0.0 主要支持的工作流程。[2][3] 自然语言引导依赖外部大语言模型先将领域背景说明转换为结构化文本，再传给 Chronos-3。截至 2026 年 12 月 7 日，实际生产环境中的预测准确度、端到端延迟与成本、预测结果对大语言模型转换错误的敏感程度，以及微调功能的确切上线时间仍未得到确认。[1][2]

## 常见问题

### Chronos-3 的自然语言引导如何运作？

独立的大语言模型将节假日或促销活动等事件的自由形式描述转换为结构化文本。Chronos-3 将这些文本与数值型时间序列一并处理，据此调整概率预测结果。 [1][2]

### Chronos-3 在 3.0.0 版中支持微调吗？

暂不支持。亚马逊的发布文档将微调功能标为“即将推出”，因此 3.0.0 版主要支持单变量、多变量及纳入协变量的零样本预测。 [2][3]

### Chronos-3 系列有哪些模型规格？

Chronos-3 以 Apache 2.0 许可证提供五种模型权重：tiny（2500 万参数，49.5 MB）、mini（4600 万参数，92.9 MB）、small（1.56 亿参数，311 MB）、base（4.73 亿参数，947 MB）和 large（15 亿参数，3.02 GB）。 [2][5][6]

### 与 Chronos-2 相比，Chronos-3 有哪些改进？

Chronos-3 将最大上下文长度从 8,192 个时间步增至 32,768 个，将输出分位数水平从 21 个增至 103 个（0.001 至 0.999），并新增自然语言引导和直接聚合预测功能。 [1][2][5]

## 可引用的句子

- Amazon Chronos-3 采用 Apache 2.0 许可证发布，共有五种规格：tiny（2500 万参数）、mini（4600 万参数）、small（1.56 亿参数）、base（4.73 亿参数）和 large（15 亿参数）。 [2][5][6]
- Chronos-3 将最大上下文长度从 Chronos-2 的 8,192 个时间步增至 32,768 个，将输出分位数水平从 Chronos-2 的 21 个增至 103 个，范围为 0.001 至 0.999。 [1][2][5]
- Chronos-3 新增自然语言引导，由外部大语言模型将事件描述转换为结构化文本，同时新增直接聚合预测功能，支持总和、最大值和最小值。 [1][2]
- 截至 2026 年 12 月 7 日，外部大语言模型出现转换错误时的生产环境预测准确度、端到端推理服务成本，以及 Chronos-3 微调功能的发布日期仍未得到确认。 [1][2]

## 时间线

- 2024-03-12: 亚马逊研究人员发表初代 Chronos 论文（arXiv:2403.07815），介绍用于时间序列预测的预训练语言模型架构。 [7]
- 2026-12-04: Amazon Science 发布 Chronos-3 博客文章、GitHub v3.0.0 版本和 PyPI 3.0.0 软件包，并在 Hugging Face 上以 Apache 2.0 许可证发布五种模型权重。 [1][3][4][5][6]
- 2026-12-06: GitHub 上的 chronos-forecasting 仓库在 README 的 News 栏目中发布 Chronos-3 的发布公告。 [2]

## 来源

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. 发布于 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (访问于 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). 发布于 2026-12-06. https://github.com/amazon-science/chronos-forecasting (访问于 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). 发布于 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (访问于 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). 发布于 2026-12-04. https://pypi.org/project/chronos-forecasting/ (访问于 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). 发布于 2026-12-04. https://huggingface.co/amazon/chronos-3-base (访问于 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). 发布于 2026-12-04. https://huggingface.co/amazon/chronos-3-large (访问于 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. 发布于 2024-03-12. https://arxiv.org/abs/2403.07815 (访问于 2026-12-07; tier 2: academic or news)

## 引用本页

Mimirwiki. "Amazon Chronos-3." 版本 584e716c, 2026-12-07. https://mimirwiki.com/zh/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/zh/wiki/amazon-chronos-3](https://mimirwiki.com/zh/wiki/amazon-chronos-3)
