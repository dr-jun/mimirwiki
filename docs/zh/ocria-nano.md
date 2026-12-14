---
title: "OCRia-nano"
subtitle: "LlamaIndex为开源本地解析器LiteParse推出的CPU优化开源权重文档OCR与版面解析模型系列"
canonical_url: https://mimirwiki.com/zh/wiki/ocria-nano
language: zh
page_class: entity
revision_sha256: 27906631eb9740089afb8c8f3aabcf14f198ef4711d13bf48efd38557441d0f6
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/ocria-nano.md
  txt: https://mimirwiki.com/zh/wiki/ocria-nano.txt
  json: https://mimirwiki.com/zh/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/zh/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ocria-nano](https://mimirwiki.com/zh/wiki/ocria-nano)

# OCRia-nano

> 继2026年11月23日发布810万参数的OCRia-nano-1论文之后，LlamaIndex于2026年12月10日推出了OCRia-nano-1.5。1.5版流水线总计3,200万参数，重建了文本检测、识别和版面模型，在LlamaIndex的16核CPU基准测试中达到每秒26页的速度，其开源权重依据修改版OpenRAIL许可证发布于Hugging Face。

OCRia-nano是LlamaIndex为其开源本地解析器LiteParse开发的基于CPU的文档识别与解析模型系列，无需服务器GPU即可从扫描文档和原生文档中提取文本、表格和阅读顺序。

**别名:** OCRia-nano-1.5, OCRia-nano-1

## 关键事实

- **开发者:** LlamaIndex [1]
- **最新版本:** OCRia-nano-1.5 (2026年12月10日) [1]
- **流水线规模 (1.5):** 3,200万参数 (v1为810万) [1]
- **报告CPU速度:** 16核CPU上每秒26页 (开发者测试) [1]
- **许可证:** 修改版OpenRAIL许可证 [4]

## 事实摘要

- **模型系列:** OCRia-nano [3]
- **开发者:** LlamaIndex [1]
- **目标运行环境:** 本地CPU (LiteParse) [5]
- **v1.5 发布日期:** 2026年12月10日 [1]
- **v1.5 参数量:** 总计3,200万 [1]
- **权重许可证:** 修改版OpenRAIL [4]

## 用途及在LiteParse中的作用

OCRia-nano是LlamaIndex专为在LiteParse内部本地运行而设计的轻量级、面向CPU的文档解析模型系列，区别于OCRia-1.5等服务器级GPU模型。[1][2][5] LiteParse并非将每一页都送入GPU上的大型视觉语言模型处理，而是在可行时先提取原生PDF文本和几何结构，再调用OCRia-nano模型进行光学字符识别(OCR)、表格结构解析和文档阅读顺序重建。[5][7]

开发者可以通过LiteParse指南以及LiteParse CLI参考文档中记录的命令行选项直接调用OCRia-nano。[2][6]

## 从OCRia-nano-1到OCRia-nano-1.5的演进

2026年11月23日，LlamaIndex研究人员Logan Markewich和Simon Suo在arXiv上发布了OCRia-nano-1预印本，介绍了一个810万参数的CPU解析流水线，该流水线将LiteParse空间提取与联合表格及版面重建模型(LayoutNet)相结合，在16 vCPU上报告速度为每秒27.8页，在ParseBench-2上的得分为59.2。[7]

2026年12月10日，LlamaIndex发布了OCRia-nano-1.5，重建了模型架构，增强了文本检测和识别能力，并将训练扩展到更广泛的文档类型。[1] 1.5版文档识别流水线总计3,200万参数，可处理扫描文档中的文本、表格和版面。[1][2]

## 开发者基准测试条件与许可协议

在2026年12月10日的发布博客中，LlamaIndex报告OCRia-nano-1.5在其16核CPU基准测试环境下的吞吐量为每秒26页。[1] 该数据反映的是开发者在16核CPU配置下的测试结果，而非在所有消费级或服务器处理器上都能保证的速度。[1]

模型权重托管于Hugging Face (`llamaindex/OCRia-nano`，更新于2026年12月10日)，依据仓库`LICENSE`文件中提供的修改版OpenRAIL许可证分发。[3][4]

## 未确认的跨硬件与多语言可复现性

截至2026年12月14日，OCRia-nano-1.5在多样化文档类型、非英语语言、含噪扫描件以及不同CPU架构下是否能够复现开发者报告的每秒26页吞吐量与准确度，尚未经过独立第三方基准测试的验证。[1][3]

## 常见问题

### OCRia-nano-1.5处理哪些文档元素？

OCRia-nano-1.5是面向LiteParse的3,200万参数CPU流水线，可从扫描文档和原生文档中提取文本、表格以及版面与阅读顺序。 [1][2][5]

### 每秒26页的速度是在什么条件下测得的？

LlamaIndex于2026年12月10日宣布，在其自有的16核CPU基准测试中测得OCRia-nano-1.5的处理速度为每秒26页。 [1]

### OCRia-nano-1.5与OCRia-nano-1有何不同？

OCRia-nano-1 (2026年11月23日arXiv论文)采用810万参数流水线，而OCRia-nano-1.5 (2026年12月10日)将架构重建为3,200万参数，并强化了文本检测和识别能力。 [1][7]

### OCRia-nano模型权重适用什么许可证？

托管在Hugging Face (llamaindex/OCRia-nano)上的公开模型权重依据修改版OpenRAIL许可证分发。 [3][4]

## 可引用的句子

- LlamaIndex于2026年12月10日发布了OCRia-nano-1.5，作为LiteParse的3,200万参数CPU端OCR和版面解析流水线。 [1][2][5]
- LlamaIndex报告称，OCRia-nano-1.5在其16核CPU基准测试中每秒可处理26页。 [1]
- 此前的OCRia-nano-1 arXiv论文 (2026年11月23日)介绍了一个结合LiteParse与LayoutNet的810万参数CPU解析流水线。 [7]
- 托管在Hugging Face (llamaindex/OCRia-nano)上的公开OCRia-nano权重受修改版OpenRAIL许可证约束。 [3][4]

## 时间线

- 2026-11-23: LlamaIndex研究人员发布OCRia-nano-1 arXiv论文，详细介绍面向LiteParse的810万参数CPU解析流水线。 [7]
- 2026-12-10: LlamaIndex发布OCRia-nano-1.5 (3,200万参数，16核CPU每秒26页)并更新Hugging Face模型仓库。 [1][3]

## 来源

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. 发布于 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (访问于 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (访问于 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). 发布于 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (访问于 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (访问于 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (访问于 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (访问于 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. 发布于 2026-11-23. https://arxiv.org/abs/2611.38018 (访问于 2026-12-14; tier 2: academic or news)

## 引用本页

Mimirwiki. "OCRia-nano." 版本 27906631, 2026-12-14. https://mimirwiki.com/zh/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/zh/wiki/ocria-nano](https://mimirwiki.com/zh/wiki/ocria-nano)
