---
title: "Theta (Weight Space Labs)"
subtitle: "直接在神经网络权重上训练的Transformer变分自编码器系列"
canonical_url: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
language: zh
page_class: entity
revision_sha256: 650ba3a104e01589f28ac367a6b3f4c31b6ae48db583f65ee3c33c8e3dd3acfb
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/zh/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/zh/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/zh/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/zh/wiki/weight-space-labs-theta](https://mimirwiki.com/zh/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta是Weight Space Labs于2026年12月8日在MIT License下发布的开放权重Transformer自编码器系列(包含200M、1B和3B参数规格)。模型在50,000个精选Hugging Face神经网络(总计约1,700亿个256权重token)上训练，可将权重以2倍压缩率映射至可微潜在空间，用于模型嵌入、权重重建与潜在空间优化。

Theta是由Weight Space Labs开发的Transformer变分自编码器系列，可将已训练神经网络的权重编码至紧凑且可微的潜在空间，并解码回可用权重。该系列于2026年12月8日基于MIT License发布，包含200M、1B和3B三种规格，其中Theta-3B在50,000个精选Hugging Face模型上训练而成。

**别名:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## 关键事实

- **开发者:** Weight Space Labs (与圣加仑大学合作) [1]
- **发布日期:** 2026-12-08 [1]
- **模型规格:** Theta-200M、Theta-1B、Theta-3B [3]
- **训练数据集:** 50,000个精选Hugging Face模型(约1,700亿token) [1]
- **许可证:** MIT License [2]

## 事实摘要

- **开发者:** Weight Space Labs (联合创始人 Damian Borth、Boris Knyazev) [4]
- **研究合作方:** 圣加仑大学 (University of St.Gallen) [1]
- **发布日期:** 2026-12-08 [1]
- **检查点:** Theta-200M、Theta-1B、Theta-3B [3]
- **架构:** 带LAPE的Transformer变分自编码器 (cVAE) [1]
- **分词方式:** 每token含256个权重; 128维潜在向量(2倍压缩) [1]
- **训练数据:** 从320万+模型池中精选的50,000个模型(约1,700亿权重token) [1]
- **许可证:** MIT License (代码与检查点) [2]
- **分发渠道:** GitHub (weightspacelabs/theta) 与 Hugging Face [2]

## Theta概述与权重空间学习背景

Theta是一组面向神经网络权重的基础模型系列，由首席执行官Damian Borth(University of St.Gallen)与首席技术官Boris Knyazev(University of Montreal)于2026年创立的初创公司Weight Space Labs联合University of St.Gallen研究人员开发，并于2026年12月8日发布。[1][4] Weight Space Labs表示获得了Lyceum、DCAI和Nebius的算力支持，以及SPRIND Next Frontier AI Challenge的资助，并基于MIT License在GitHub和Hugging Face上发布了代码(`wsl-theta`)与检查点(Theta-200M、Theta-1B和Theta-3B)。[2][3][4]

Theta建立在权重空间学习(weight space learning)之上，该研究领域将已训练模型的权重视为一种数据模态。[1][4] 其直接学术前身包括SANE(Schurholt等人于2024年6月14日提交至arXiv并被ICML 2024录用)，它引入了基于序列token的网络权重超表征，以及Falk等人的后续研究(arXiv，2025年10月2日)，该研究表明权重编码器可以在Hugging Face等公开模型库中的异构模型上训练，而不仅限于实验室生成的模型集合。[1][5][6] 这些早期论文确立了研究脉络，但并非对Theta自身基准测试的独立验证。[1]

## Theta架构、权重分词与LAPE

Theta采用对称的pre-norm Transformer变分自编码器(cVAE)架构，在包含2,048个权重token(每个窗口524,288个权重)的窗口上运行。[1] 每个权重矩阵按行(即按神经元)切分为256维权重token，若某一行不足以填满最后一个token则进行零填充; 在该方案下，拥有2,560万参数的ResNet-50约对应100,000个token。[1] 编码器将每个256权重token压缩为128维高斯潜在向量(原始权重的2倍压缩)，解码器则从潜在空间重建权重。[1]

为了在不使用手工设计置换等变层的情况下处理训练集中的2,345种不同架构类别，Theta将正弦`[row, column]`索引与语言增强位置嵌入(LAPE)结合，后者使用文本编码器对每个张量的模块名称与形状进行嵌入。[1] 此外，模型描述的512维文本嵌入通过自适应LayerNorm(AdaLN)调制每个解码器模块，并在10%的训练样本中随机丢弃以支持无条件解码。[1]

## Theta训练数据集与计算规模

Weight Space Labs从2026年11月11日超过320万个Hugging Face仓库的快照中筛选构建了Theta训练集。[1] 在934,000个以safetensors格式存储权重并附带参数量元数据的模型中，团队依据热度、原创性、影响力和文档完整度四项等权重指标对候选模型打分，并排除了重复上传、量化检查点以及超过200 GB的检查点。[1]

最终数据集包含50,000个精选模型，总计约1,700亿个权重token，均衡覆盖文本、视觉、视觉语言(VLM)及其他(包括语音、音频、强化学习策略与时间序列)四个领域，涵盖57项Hugging Face官方流水线任务中的55项，模型规模中位数为2.82亿参数(不含7B-70B大语言模型检查点)。[1] 根据联合创始人于2026年12月9日在Nebius Science发表的技术文章，每个Theta主干模型都在单台8xH100 GPU节点上基于1,700亿token训练了80,000步，其中Theta-3B采用FP8精度耗时约9天半。[4]

## Theta公开评估结果与已知局限

Weight Space Labs在三项任务上评估了预训练Theta检查点: 模型嵌入、结合精炼的2倍压缩权重重建以及潜在空间优化。[1][3] 在全部50,000个训练模型中，即使不提供标签，模型在Theta潜在空间中的最近邻有94%属于同一领域。[1][4] 在原始平均top-1准确率为77.7%的六个视觉分类器上，Theta-3B直接解码后的平均top-1准确率为55.0%，经过10步潜在空间精炼后提升至65.3%(其中ImageNet ResNet-50原始为76.3%，直接解码60.4%，10步后67.4%; ImageNet ViT-S原始为79.4%，直接解码0.8%，10步后30.6%)。[3]

在潜在优化(在潜在变量而非原始权重上运行Adam)中，Theta-3B在CIFAR-10 CNN(2.11倍; 带壳层约束的Theta-200M为2.81倍)、CIFAR-10上的小型ViT(1.20倍)和Higgs MLP(1.24倍)上相对Adam实现了1.46倍的几何平均步数加速。[3] 作者明确指出，目前权重重建尚未无损，训练加速比也未随模型规模一致扩展，且权重空间评估基准仍较为碎片化。[4] 大语言模型重建质量、生产运行成本以及第三方独立复现均尚未得到验证。[1][3][4]

## 常见问题

### Weight Space Labs的Theta是什么？

Theta是2026年12月8日在MIT License下发布的开放权重Transformer变分自编码器系列(Theta-200M、Theta-1B和Theta-3B)。它将已训练神经网络的权重编码进紧凑的2倍压缩潜在空间，并解码回可用权重。 [1][2][3]

### Theta-3B是在哪些数据上训练的？

Theta-3B在50,000个开放权重神经网络(总计约1,700亿个256权重token)上训练，这些模型从2026年11月11日超过320万个Hugging Face模型的快照中精选而来，覆盖文本、视觉、视觉语言及其他领域。 [1]

### Theta能否无精度损失地重建神经网络？

不能。在Weight Space Labs公布的六个视觉模型评估(原始平均top-1准确率77.7%)中，Theta-3B直接解码后的top-1准确率为55.0%，经过10步潜在空间精炼后为65.3%，存在明显的压缩损失。 [3][4]

### Theta如何处理不同的神经网络架构？

Theta按行将权重矩阵切分为256权重token，并将正弦行列索引与LAPE(语言增强位置嵌入)结合。LAPE使用文本编码器对每个张量的名称和形状进行编码，使模型能够识别2,345种架构类别中的层类型。 [1]

### Theta与SANE和HuggingSANE有何关系？

Theta直接延续了引入序列权重token超表征的SANE(2024年)以及在Hugging Face异构模型上训练权重编码器的Falk等人研究(2025年，HuggingSANE)，并将其扩展到50,000个多领域模型、3B参数、变分潜在空间与文本条件控制。 [1][5][6]

## 可引用的句子

- Weight Space Labs于2026年12月8日基于MIT License通过GitHub和Hugging Face发布了Theta-200M、Theta-1B和Theta-3B。 [1][2][3]
- Theta-3B在从超过320万个仓库中精选出的50,000个Hugging Face模型(总计约1,700亿个256权重token)上训练而成。 [1]
- Theta使用带语言增强位置嵌入(LAPE)的Transformer变分自编码器，将256维权重token以2倍压缩率编码为128维高斯潜在变量。 [1]
- 在Weight Space Labs对六个视觉分类器(原始平均top-1准确率77.7%)的评估中，Theta-3B直接解码的top-1准确率为55.0%，经过10步潜在精炼后达到65.3%。 [3][4]
- Theta-3B在单台8xH100 GPU节点上以FP8精度基于1,700亿权重token训练了80,000步，耗时约9天半。 [4]
- 在Weight Space Labs的潜在优化测试中，Theta-3B在CIFAR-10 CNN、小型ViT和Higgs MLP上相对Adam实现了1.46倍的几何平均步数加速。 [3]

## 时间线

- 2024-06-14: Schurholt、Mahoney和Borth向arXiv提交SANE论文，提出基于序列token的权重空间表征方法。 [5]
- 2025-10-02: Falk等人向arXiv提交后续论文，证明可在Hugging Face等公开模型库中的异构模型上进行权重空间表征学习。 [6]
- 2026-12-08: Weight Space Labs基于MIT License在GitHub和Hugging Face上发布Theta-200M、Theta-1B和Theta-3B的检查点与代码。 [1][2][3]
- 2026-12-09: Weight Space Labs联合创始人Damian Borth与Boris Knyazev在Nebius Science发表技术概述，详述Theta的FP8训练过程及未解决的局限性。 [4]

## 来源

1. Introducing Theta. Weight Space Labs. 发布于 2026-12-08. https://weightspacelabs.ai/theta/ (访问于 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (访问于 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (访问于 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). 发布于 2026-12-09. https://nebius.science/stories/theta-foundation-model (访问于 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). 发布于 2024-06-14. https://arxiv.org/abs/2406.09997 (访问于 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). 发布于 2025-10-02. https://arxiv.org/abs/2510.02096 (访问于 2026-12-10; tier 2: academic or news)

## 引用本页

Mimirwiki. "Theta (Weight Space Labs)." 版本 650ba3a1, 2026-12-10. https://mimirwiki.com/zh/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/zh/wiki/weight-space-labs-theta](https://mimirwiki.com/zh/wiki/weight-space-labs-theta)
