---
title: "Anthropic 经济指数"
subtitle: "Anthropic 的实证研究系列与公开数据集，用于衡量人工智能在各职业、任务和地区的应用情况"
canonical_url: https://mimirwiki.com/zh/wiki/anthropic-economic-index
language: zh
page_class: entity
revision_sha256: 3381af8229f74eb1bda47393f4641694c1b1f8b243a1721fbe0377c1e2ed4840
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/anthropic-economic-index.md
  txt: https://mimirwiki.com/zh/wiki/anthropic-economic-index.txt
  json: https://mimirwiki.com/zh/wiki/anthropic-economic-index.json
  jsonld: https://mimirwiki.com/zh/wiki/anthropic-economic-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-economic-index
  ko: https://mimirwiki.com/ko/wiki/anthropic-economic-index
  ja: https://mimirwiki.com/ja/wiki/anthropic-economic-index
  es: https://mimirwiki.com/es/wiki/anthropic-economic-index
  de: https://mimirwiki.com/de/wiki/anthropic-economic-index
  fr: https://mimirwiki.com/fr/wiki/anthropic-economic-index
  pt: https://mimirwiki.com/pt/wiki/anthropic-economic-index
  ru: https://mimirwiki.com/ru/wiki/anthropic-economic-index
  it: https://mimirwiki.com/it/wiki/anthropic-economic-index
  hi: https://mimirwiki.com/hi/wiki/anthropic-economic-index
  ar: https://mimirwiki.com/ar/wiki/anthropic-economic-index
---

> Canonical page: [https://mimirwiki.com/zh/wiki/anthropic-economic-index](https://mimirwiki.com/zh/wiki/anthropic-economic-index)

# Anthropic 经济指数

> 该指数与 Hugging Face 上的开放数据集以及 arXiv 上的研究论文一同发布，旨在追踪现实世界中的 AI 应用情况和经济指标。其于 2026 年 12 月 15 日发布的报告（《暗流》（Undercurrents））指出，自 2025 年以来，受 AI 影响最深的美资产业（如 IT 和金融）所在季度的年度劳动生产率增长率，比其他产业快了 6 个百分点；与此同时，受 AI 影响程度较高和较低的工作岗位在失业率和薪资方面的差距保持稳定。Anthropic 明确警告称，AI 可能并非唯一的驱动因素，观测到的共同走势无法证明因果关系。

Anthropic 经济指数（Anthropic Economic Index）是 Anthropic 于 2025 年 2 月推出的一项实证研究项目和公开数据集系列，旨在基于 Claude 的使用数据，衡量人工智能在不同职业、工作任务和地理区域中的应用情况。

**别名:** AEI, Anthropic 经济指数报告

## 关键事实

- **发布方:** Anthropic 经济团队（Anthropic Economics Team） [1]
- **首次推出:** 2025年2月10日 [5]
- **最新报告:** 《暗流》（2026年12月15日） [1]
- **开放数据集:** Hugging Face 上的 Anthropic/EconomicIndex [3]
- **2026年12月核心观察:** 受 AI 影响最大的美国产业四分位数的生产率增长速度加快了 6 个百分点；薪酬和失业差距保持稳定 [1]

## 事实摘要

- **组织:** Anthropic [5]
- **推出时间:** 2025年2月10日 [5]
- **最新发布:** 2026年12月15日（《暗流》及数据发布） [1]
- **数据来源:** Claude 使用记录与经济及调查指标相结合 [1]
- **公共代码库:** huggingface.co/datasets/Anthropic/EconomicIndex [3]
- **方法论注意事项:** 观察性相关关系；并未确立单一的 AI 因果关系 [1]

## 宗旨与系列演进

Anthropic 经济指数于 2025 年 2 月 10 日由 Anthropic 推出，它对匿名的 Claude 使用记录按职业、工作任务和地理区域进行分类，以研究 AI 应用如何与劳动力市场和经济活动产生交互[5]。在最初发布之后，Anthropic 于 2025 年 11 月发布了一篇 arXiv 论文，考察了不均衡的地理和企业 AI 应用情况（`arXiv:2511.15080`）；于 2026 年 1 月发布了一份关于经济基本要素（economic primitives）的报告；并维护着一个随着每份报告更新的开放 Hugging Face 数据集存储库（`Anthropic/EconomicIndex`）[3][4][6]。

## 2026 年 12 月《暗流》报告发现

2026 年 12 月 15 日，Anthropic 发布了《Anthropic 经济指数报告：《暗流》》以及 2026 年 12 月的公开数据[1][2][3]。该报告将 Claude 的使用指标与美国宏观经济和调查数据相结合，发现自 2025 年以来，在受 AI 影响最深的前四分之一美国产业（如 IT 和金融）中，年度劳动生产率的增长速度比其他产业快了 6 个百分点[1]。与此同时，报告发现，自大流行结束以来，受 AI 影响程度高和低的工人在失业率和薪酬方面的差异一直保持稳定[1]。

## 解释局限性与因果关系警告

Anthropic 明确警告称，不应将行业层面的生产率差异完全归因于 AI[1]。由于该指数的任务级 AI 暴露度测量指标源自 Claude 使用日志，并随时间推移比较了广泛的行业群体，因此仅凭观测数据无法将技术投资、商业周期或特定行业需求的并发转变与 AI 的因果效应区分开来[1][2]。

## 未证实的可推广性与长期影响

截至 2026 年 12 月 17 日，Claude 使用模式在多大程度上可以推广到不同地区和企业技术栈的其他 AI 平台用户，以及 AI 应用将对总体就业、工资和持续生产率增长产生何种长期影响，目前仍未得到证实[1][4]。

## 常见问题

### Anthropic 经济指数衡量什么？

它按职业、任务和地区对 Claude 使用数据进行分类，并将这些模式与劳动力市场和经济指标相匹配，同时在 Hugging Face 上发布配套的开放数据集。 [1][3][5]

### 2026 年 12 月 15 日发布的《暗流》报告的主要发现是什么？

自 2025 年以来，受 AI 影响最大的一批美国产业（如 IT 和金融）的年度劳动生产率增长速度比其他产业快了 6 个百分点，而受 AI 影响程度更高和更低的工作岗位之间的失业率和薪酬差距则保持稳定。 [1]

### 该报告是否证明了 AI 导致了 6 个百分点的生产率加速增长？

没有。Anthropic 明确指出，AI 可能不是唯一的起因，各行业之间的观察性共同走势不能被解释为确凿的因果证据。 [1]

### 研究人员在哪里可以访问 Anthropic 经济指数数据集？

Anthropic 在 Hugging Face 的 Anthropic/EconomicIndex 存储库中与其 2026 年 12 月的数据发布说明一同发布了开放数据集和文档。 [2][3]

## 可引用的句子

- Anthropic 于 2025 年 2 月 10 日推出了 Anthropic 经济指数，并在 Hugging Face 的 Anthropic/EconomicIndex 存储库中发布了开放数据集。 [3][5]
- 2026 年 12 月 15 日，Anthropic 发布了《暗流》报告以及分析 AI 使用、生产率、失业率和工资的 2026 年 12 月数据集。 [1][2][3]
- 2026 年 12 月的报告发现，自 2025 年以来，受 AI 影响最深的前四分之一美国产业的年度劳动生产率增长速度比其他产业快 6 个百分点，同时明确警告称 AI 可能并非唯一的起因。 [1]
- 报告观察到，自大流行结束以来，受 AI 影响程度高和低的工人在失业率和薪酬方面的差异一直保持稳定。 [1]

## 时间线

- 2025-02-10: Anthropic 推出 Anthropic 经济指数，以追踪各职业和任务中的 AI 使用情况。 [5]
- 2025-11-19: Anthropic 发布 arXiv 论文 2511.15080，分析不均衡的地理和企业 AI 应用情况。 [4]
- 2026-01: Anthropic 发布关于“经济基本要素”的经济指数报告。 [6]
- 2026-12-15: Anthropic 发布《暗流》报告并更新 Hugging Face 上的公开 EconomicIndex 数据集。 [1][2][3]

## 来源

1. Anthropic Economic Index report: Undercurrents. Anthropic. 发布于 2026-12-15. https://www.anthropic.com/research/economic-index-december-2026-report (访问于 2026-12-17; tier 3: official site)
2. Anthropic Economic Index data release: December 2026. Anthropic. 发布于 2026-12-15. https://www.anthropic.com/research/economic-index-data-release-december-2026 (访问于 2026-12-17; tier 3: official site)
3. Anthropic/EconomicIndex Dataset README. Hugging Face / Anthropic. 发布于 2026-12-15. https://huggingface.co/datasets/Anthropic/EconomicIndex/blob/main/README.md (访问于 2026-12-17; tier 3: official site)
4. Anthropic Economic Index report: Uneven geographic and enterprise AI adoption (arXiv:2511.15080). arXiv. 发布于 2025-11-19. https://arxiv.org/abs/2511.15080 (访问于 2026-12-17; tier 2: academic or news)
5. Introducing the Anthropic Economic Index. Anthropic. 发布于 2025-02-10. https://www.anthropic.com/research/the-anthropic-economic-index (访问于 2026-12-17; tier 3: official site)
6. Economic Index report: Economic primitives. Anthropic. https://www.anthropic.com/research/anthropic-economic-index-january-2026-report (访问于 2026-12-17; tier 3: official site)

## 引用本页

Mimirwiki. "Anthropic 经济指数." 版本 3381af82, 2026-12-17. https://mimirwiki.com/zh/wiki/anthropic-economic-index
---

Canonical page: [https://mimirwiki.com/zh/wiki/anthropic-economic-index](https://mimirwiki.com/zh/wiki/anthropic-economic-index)
