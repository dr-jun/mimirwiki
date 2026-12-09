---
title: "FLUNG 8B"
subtitle: "Black Forest Labs 开发的语言流模型，通过对每个含 128 个词元的块进行迭代并行去噪来生成文本"
canonical_url: https://mimirwiki.com/zh/wiki/flung-8b
language: zh
page_class: entity
revision_sha256: 579c8a0eae77460277ec9b212613dd79a42b6d1b70e5810f586449b32c2a2619
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/flung-8b.md
  txt: https://mimirwiki.com/zh/wiki/flung-8b.txt
  json: https://mimirwiki.com/zh/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/zh/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  hi: https://mimirwiki.com/hi/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/zh/wiki/flung-8b](https://mimirwiki.com/zh/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B 是 Black Forest Labs 使用约 1 万亿个开源文本词元从头训练的开放权重语言流模型，于 2026 年 12 月 3 日按 CC-BY-NC-4.0 许可发布。自回归模型每次前向传播生成 1 个词元，FLUNG 8B 则对含 128 个词元的块进行并行去噪。在开发者基准测试中，该模型每次前向传播生成 2 至 4 个词元，启用提前停止后最高可达 6.5 个。

FLUNG 8B（名称由 FLUx 和 laNGuage 组合而成）是德国 Black Forest Labs 开发的语言流模型，于 2026 年 12 月 3 日发布。该模型采用变分流匹配，通过并行迭代细化每个含 128 个词元的块来生成文本。

**别名:** FLUNG, Black Forest Labs FLUNG 8B

## 关键事实

- **开发者:** Black Forest Labs（德国） [1]
- **发布日期:** 2026-12-03（arXiv:2612.06003） (截至 2026-12-08) [4]
- **训练方法:** 变分流匹配（约 1 万亿个开源词元） [4]
- **块大小与生成速度:** 每块 128 个词元，启用提前停止后每次前向传播最多生成 6.5 个词元 (截至 2026-12-03) [1]
- **许可证:** CC-BY-NC-4.0（非商业性使用） (截至 2026-12-08) [6]

## 事实摘要

- **开发者:** Black Forest Labs [1]
- **发布日期:** 2026-12-03 [1]
- **模型类型:** 语言流模型（变分流匹配） [4]
- **训练数据:** 约 1 万亿个词元（仅使用开源数据） [4]
- **块大小:** 128 个词元 [1]
- **并行生成吞吐量:** 每次前向传播生成 2 至 4 个词元（启用提前停止后为 4.8 至 6.5 个） [1]
- **预印本与权重:** arXiv:2612.06003 / Hugging Face [6]
- **Preprint / Weights:** arXiv:2612.06003 / Hugging Face [2]

## FLUNG 8B 与自回归语言模型的区别

标准的自回归大型语言模型按顺序生成文本，神经网络每次前向传播只输出一个词元。[1] Black Forest Labs 于 2026 年 12 月 3 日推出 FLUNG 8B（FLUx + laNGuage），并同时发布预印本 `arXiv:2612.06003`。该语言流模型采用变分流匹配，使用约 1 万亿个开源文本词元从头训练。[1][4]

生成文本时，FLUNG 8B 以 128 个词元为一块，在块内并行执行多轮去噪。[1] Black Forest Labs 报告称，在一项参数量为 10 亿的对照实验中，各模型使用相同的数据、分词器和计算预算。采用并行解码时，语言流模型比用作基线的离散扩散模型更能保持输出质量。[1][4]

## 开发者基准测试与每次前向传播生成的词元数

在 Black Forest Labs 的评估中，每次前向传播生成的词元数（tok/fwd）衡量生成一个含 128 个词元的块时，神经网络平均每次前向传播产生多少输出词元。自回归模型的这一指标为 1 tok/fwd。[1] 对每个含 128 个词元的块执行 64 步去噪时，FLUNG 8B 的生成速率约为 2 tok/fwd，执行 32 步时约为 4 tok/fwd。启用提前停止后，模型会在该块的输出趋于稳定时停止去噪，步数上限为 64 时达到 4.8 tok/fwd，步数上限为 32 时最高达到 6.5 tok/fwd。与完整的教师模型相比，蒸馏后所需的前向传播次数最低可降至原来的约十三分之一。[1][4]

Black Forest Labs 报告称，在数学、编程和指令遵循基准测试中，FLUNG 8B 的表现达到或超过了此前的开源离散扩散模型。具体而言，在 GSM8K 和编程测试中，FLUNG 8B 与 iLLaDA 8B 持平或领先，在 MATH 上落后于 iLLaDA 8B。在 MT-Bench 上，FLUNG 8B 与 LLaDA 和 Dream 持平，落后于 LLaDA 1.5 和 iLLaDA 8B。[1]

## 已发布的模型权重、配置和许可条款

Black Forest Labs 于 2026 年 12 月 3 日至 4 日在 Hugging Face（`black-forest-labs/flung-8b`）发布了 FLUNG 8B 的模型权重、模型配置（`config.json`）和使用文档。[2][3][5] 模型权重采用知识共享署名-非商业性使用 4.0 国际许可协议（`cc-by-nc-4.0`）分发，允许研究和非商业性使用，商业部署受到许可限制。[2][6]

## 尚未得到独立验证的性能指标

截至 2026 年 12 月 8 日，相关结果仍仅见于 Black Forest Labs 的论文和博客文章。FLUNG 8B 的输出质量、在标准硬件上实际运行时的端到端延迟和推理服务成本，以及相较于经过优化的自回归模型在实际使用中的取舍，均有待独立第三方评估验证。[1][4]

## 常见问题

### FLUNG 8B 与自回归语言模型有何区别？

自回归模型按顺序生成词元，每次前向传播输出一个词元。FLUNG 8B 是采用变分流匹配训练的语言流模型，通过多个步骤对每个含 128 个词元的块进行并行去噪。 [1][4]

### FLUNG 8B 的每次前向传播生成词元数（tok/fwd）衡量什么？

这一指标衡量神经网络每次前向传播平均生成多少个词元。在开发者测试中，对每个含 128 个词元的块执行 64 步去噪时，FLUNG 8B 达到 2 tok/fwd，执行 32 步时达到 4 tok/fwd，启用提前停止后最高可达 6.5 tok/fwd。 [1]

### FLUNG 8B 的模型权重可以用于商业用途吗？

不可以。Hugging Face 上公开仓库中的 FLUNG 8B 权重采用 CC-BY-NC-4.0 许可，仅限非商业性使用。 [2][6]

### FLUNG 8B 是否使用自回归模型的权重初始化？

没有。Black Forest Labs 表示，FLUNG 8B 采用变分流匹配从头训练，训练数据仅包含约 1 万亿个开源数据词元。 [1][4]

## 可引用的句子

- Black Forest Labs 于 2026 年 12 月 3 日发布了 FLUNG 8B 和技术预印本 arXiv:2612.06003。 [1][4]
- FLUNG 8B 采用变分流匹配，使用约 1 万亿个开源文本词元从头训练。 [4]
- FLUNG 8B 对每个含 128 个词元的块进行并行去噪。在开发者实验中，64 步去噪达到 2 tok/fwd，32 步去噪达到 4 tok/fwd，启用提前停止后最高可达 6.5 tok/fwd。 [1]
- Black Forest Labs 报告称，与完整模型相比，FLUNG 蒸馏后所需的前向传播次数最低可降至原来的约十三分之一。 [1][4]
- Hugging Face 上的 FLUNG 8B 权重按仅限非商业性使用的 CC-BY-NC-4.0 许可分发。 [2][6]

## 时间线

- 2026-12-03: Black Forest Labs 宣布推出 FLUNG 8B，并发布技术预印本 arXiv:2612.06003。 [1][4]
- 2026-12-04: 模型权重、config.json 和 CC-BY-NC-4.0 许可文件在 Hugging Face（black-forest-labs/flung-8b）发布。 [3][5][6]

## 来源

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. 发布于 2026-12-03. https://bfl.ai/research/flung (访问于 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). 发布于 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (访问于 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). 发布于 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (访问于 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). 发布于 2026-12-03. https://arxiv.org/abs/2612.06003 (访问于 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). 发布于 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (访问于 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). 发布于 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (访问于 2026-12-08; tier 3: official site)

## 引用本页

Mimirwiki. "FLUNG 8B." 版本 579c8a0e, 2026-12-08. https://mimirwiki.com/zh/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/zh/wiki/flung-8b](https://mimirwiki.com/zh/wiki/flung-8b)
