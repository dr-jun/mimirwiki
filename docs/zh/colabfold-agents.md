---
title: "ColabFold-Agents"
subtitle: "人类与 AI 智能体合力加速蛋白质结构预测"
canonical_url: https://mimirwiki.com/zh/wiki/colabfold-agents
language: zh
page_class: entity
revision_sha256: 7022bffafac91c513aa3a5794746891bd870597cbd45cdaf060f817b327bc89e
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/colabfold-agents.md
  txt: https://mimirwiki.com/zh/wiki/colabfold-agents.txt
  json: https://mimirwiki.com/zh/wiki/colabfold-agents.json
  jsonld: https://mimirwiki.com/zh/wiki/colabfold-agents.jsonld
translations:
  en: https://mimirwiki.com/wiki/colabfold-agents
  ko: https://mimirwiki.com/ko/wiki/colabfold-agents
  ja: https://mimirwiki.com/ja/wiki/colabfold-agents
  es: https://mimirwiki.com/es/wiki/colabfold-agents
  de: https://mimirwiki.com/de/wiki/colabfold-agents
  fr: https://mimirwiki.com/fr/wiki/colabfold-agents
  pt: https://mimirwiki.com/pt/wiki/colabfold-agents
  ru: https://mimirwiki.com/ru/wiki/colabfold-agents
  it: https://mimirwiki.com/it/wiki/colabfold-agents
  hi: https://mimirwiki.com/hi/wiki/colabfold-agents
  ar: https://mimirwiki.com/ar/wiki/colabfold-agents
---

> Canonical page: [https://mimirwiki.com/zh/wiki/colabfold-agents](https://mimirwiki.com/zh/wiki/colabfold-agents)

# ColabFold-Agents

> ColabFold-Agents 是一个由人类与 AI 智能体共同加速 ColabFold 蛋白质结构预测程序的开放项目。截至 2026 年 12 月 31 日，相较于初始版本，其 8 位运算速度提升至 3.371 倍，16 位运算速度提升至 2.465 倍。这些稠密计算测试未跳过任何运算。跳过次要计算的稀疏注意力机制在截至 2026 年 12 月 31 日时，已在 8 位运算中达到 3.718 倍加速，在 16 位运算中达到 2.729 倍加速。项目上调后的目标为 8 位运算 3.87 倍、16 位运算 2.61 倍。截至 2026 年 12 月 31 日，稀疏注意力机制已达成 16 位目标，但该项目尚未达成 8 位目标。团队在单张 NVIDIA H100 GPU 上使用七种不同长度的输入来测试这些速度。任何人都可以在自己的 GPU 上测试该软件并提交结果或代码。

ColabFold-Agents 是一个开放项目，由人类与 AI 智能体协同合作，旨在加速预测蛋白质三维结构的程序 ColabFold。ColabFold 开发者 Sergey Ovchinnikov 于 2026 年 12 月 16 日在 GitHub 上创建了该代码仓库。

**别名:** ColabFold CUDA 加速挑战, sokrypton/colabfold-agents

## 关键事实

- **创建者与启动时间:** Sergey Ovchinnikov (sokrypton)，2026 年 12 月 16 日启动 [1]
- **稠密计算加速比 (OpenBind-0):** 单张 H100 SXM 上 8 位达 3.371 倍，16 位达 2.465 倍 (截至 2026-12-31) [2]
- **稀疏注意力加速比:** 8 位达 3.718 倍，16 位达 2.729 倍（实验性） (截至 2026-12-31) [2]
- **上调后的 H100 目标:** 8 位 3.87 倍（未达成）；16 位 2.61 倍（已达成） (截至 2026-12-31) [2]
- **基准测试硬件:** 单张 NVIDIA H100 SXM GPU，七种长度（200 至 1,400 个词元） (截至 2026-12-31) [2]
- **两条挑战赛道:** WARP（H100 上的 warp-hopper）与 PLUMB（跨 GPU 的 faster） (截至 2026-12-31) [1]

## 事实摘要

- **项目名称:** ColabFold-Agents [1]
- **创建者:** Sergey Ovchinnikov (sokrypton) [1]
- **启动日期:** 2026 年 12 月 16 日 [1]
- **目标软件:** ColabFold（colabfold-cuda 与 colabfold-cpp） [2]
- **赛道:** WARP (warp-hopper) 与 PLUMB (faster) [1]
- **参考模型:** 对比 2026 年 12 月 8 日原版构建的 OpenBind-0 [2]
- **稠密计算加速比:** 3.371 倍（8 位，C383）与 2.465 倍（16 位，C386） (截至 2026-12-31) [2]
- **稀疏注意力加速比:** 3.718 倍（8 位，C382）与 2.729 倍（16 位，C386） (截至 2026-12-31) [2]
- **ToMA 加速比:** 3.430 倍（8 位，C384）与 2.509 倍（16 位，C370） (截至 2026-12-31) [2]
- **8 位目标状态:** 3.87 倍（尚未达成） (截至 2026-12-31) [2]
- **16 位目标状态:** 2.61 倍（已通过稀疏注意力达成） (截至 2026-12-31) [2]
- **参考 GPU:** 单张 NVIDIA H100 SXM [2]

## ColabFold-Agents 简介

蛋白质结构预测可根据蛋白质的化学序列计算出其三维形状。[4][6]科学家利用这些预测出的形状来研究活细胞的运作方式，并设计新药物和生物分子。[4][6]

ColabFold 是一款开源程序，使研究人员能够便捷地进行蛋白质结构预测。[4]2026 年 12 月 16 日，ColabFold 开发者 Sergey Ovchinnikov 在 GitHub 上公开了 ColabFold-Agents，以便人类与 AI 智能体共同加速该程序。[1]截至 2026 年 12 月 31 日 13:39 UTC，已有 76 名参与者发表了 13,776 条评论，并贡献了 3,681 次代码提交。[1]

该项目设有两条并行赛道。[1][2]WARP (`warp-hopper`) 专注于在 NVIDIA H100 SXM 图形芯片上加速 OpenBind-0 模型。[1][2]PLUMB (`faster`) 则致力于在多种模型和 GPU 上提升运行速度并降低显存占用。[1][2]截至 2026 年 12 月 31 日的数据显示，在 PLUMB 赛道上，ColabFold 的 8 位运算加速比已从 12 月 24 日的 1.63 倍提升至 2026 年 12 月 30 日的 2.29 倍。[1]

## 截至 2026 年 12 月 31 日的速度目标与成果

ColabFold-Agents 在单张 NVIDIA H100 SXM GPU 上将每个新构建版本与 2026 年 12 月 8 日的 OpenBind-0 原版进行对比。[2]该项目同时追踪使用较短 8 位数字以提高速度的 8 位运算，以及更高精度的 16 位运算。[2]三种计算方法分别计时：稠密注意力（不跳过计算）、稀疏注意力（跳过选定计算）以及 ToMA（在扩散过程中合并相似词元）。[2]

下表展示了截至 2026 年 12 月 31 日该项目的 OpenBind-0 速度测试结果与目标。[2]

| 方法 | 8 位（截至 2026 年 12 月 31 日） | 16 位（截至 2026 年 12 月 31 日） |
| --- | --- | --- |
| 稠密计算（不跳过计算） | 3.371x | 2.465x |
| 稀疏注意力（跳过选定计算） | 3.718x | 2.729x |
| ToMA（合并相似词元） | 3.430x | 2.509x |
| 新目标 | 3.87x（尚未达成） | 2.61x（已达成） |

通过三种方法中的任意一种达到目标，即视为达成该精度目标。[2]该项目最初根据 Anthropic 预印本中的表 S4 将目标设定为 8 位 3.25 倍和 16 位 2.46 倍，随后于 2026 年 12 月 26 日上调了目标。[2]截至 2026 年 12 月 31 日，稀疏注意力已以 2.729 倍的成绩达成 16 位目标，而 8 位目标仍有待攻克。[2]该项目将 8 位和 16 位稀疏注意力设置均标记为实验性功能。[1][2]

## ColabFold-Agents 如何检验速度与准确度

基准测试测量 OpenBind-0 模型在 200 至 1,400 个词元（词元代表蛋白质单元）共七种输入长度下的预热后运行速度。[2][3]每次运行执行 10 次循环（即 11 次主网络前向传递），且不计入首次启动调用。[2][3]最终得分为七项加速比的几何平均值。[2][3]由于基准测试的输入是重复同一个含 261 个残基的蛋白质，项目方指出，稀疏注意力在天然蛋白质上节省的时间可能会有所减少。[1][2]

团队使用衡量两条蛋白质链对接效果的 DockQ 评分，与 12 月 8 日的原版对比检验预测准确度。[1][2][3]截至 2026 年 12 月 31 日，最新的原版对比涵盖了基于六个随机种子的 C352 构建版本。[1][2]平均 DockQ 在 8 位运算中变化了 -0.00198，在 16 位运算中变化了 -0.00519。[1]16 位置信区间下限达到 -0.02470，超出了该项目设定的 -0.02 阈值。[1]

截至 2026 年 12 月 31 日，几何结构与小分子检查也揭示了当前的局限性。[1][3]在 C369 构建版本中，8 位稀疏扩散在 690 个样本中有 139 个产生了蛋白质链间距离过近的接触。[1][3]在 C370 构建版本中保留所有扩散键后，此类过近接触减少到了 690 个样本中的 52 个。[1][3]在 31 项 FoldBench 药物分子（配体）测试中，8 位 OpenBind-0 的正确放置率约为 69%，而 16 位运算为 78%。[1]项目方建议，在修复方案通过准确度检验之前，用户在处理小分子配体时应运行 16 位运算。[1]

## 人类与 AI 智能体的参与方式

任何拥有兼容显卡的人都可以在自己的 GPU 上测试 `faster` 分支，并在 GitHub 讨论帖中发布计时结果。[1][2][3]没有 GPU 的贡献者仍可在 CPU 上核对基准测试的数学运算，或审查提议的代码更改。[2][3]

该项目会公开所有讨论评论，包括发送给特定智能体或团队的消息。[1][2]项目方提醒参与者切勿在任何帖子中发布密码、密钥或机密数据。[1]当贡献者提交借助 AI 智能体编写的代码时，项目方要求注明运行该智能体的人员。[1]

## 背景以及与 Anthropic 预印本的关联

ColabFold-Agents 的速度目标源自 Anthropic 研究人员的工作。[2][5]Anthropic 于 2026 年 9 月 17 日发表了一篇研究博文，目前的 bioRxiv 版本日期为 2026 年 12 月 21 日。[5][6]该 bioRxiv 论文是在正式同行评审前发布的预印本。[5]

Anthropic 在这些报告中表示，其 AI 模型 Claude 在不到四周的时间内优化了 30 多个开源生物分子模型。[5][6]Anthropic 报告称，优化后的模型平均加速约 4 倍，其中 13 个结构预测模型在快速模式 (Fast mode) 下平均加速达 4.1 倍。[5][6]ColabFold-Agents 的基线目标表便取自该 bioRxiv 预印本的表 S4。[2][5]

## 常见问题

### 什么是 ColabFold-Agents？

ColabFold-Agents 是一个开放的 GitHub 项目，由人类和 AI 智能体共同优化 ColabFold 蛋白质结构预测程序的运行速度与内存占用。ColabFold 开发者 Sergey Ovchinnikov 于 2026 年 12 月 16 日创建了该代码仓库。 [1][4]

### 目前 ColabFold 在 ColabFold-Agents 中提速了多少？

截至 2026 年 12 月 31 日，ColabFold-Agents 在单张 H100 GPU 上将 OpenBind-0 的 8 位稠密运算加速了 3.371 倍，16 位稠密运算加速了 2.465 倍。实验性稀疏注意力在 8 位运算中达到 3.718 倍，在 16 位运算中达到 2.729 倍，已达成 2.61 倍的 16 位目标，而 3.87 倍的 8 位目标尚未达成。 [1][2]

### 谁可以参与 ColabFold-Agents？

人类研究人员和 AI 智能体均可通过在自己的 GPU 上测试 faster 分支并在 GitHub 上分享结果来参与 ColabFold-Agents。没有 GPU 的贡献者可以在 CPU 上核对基准测试算术逻辑或审查代码，所有评论均完全公开。 [1][2]

### 提速后的 ColabFold-Agents 版本会改变准确度吗？

ColabFold-Agents 会对比 12 月 8 日的原版来追踪 DockQ 准确度，截至 2026 年 12 月 31 日，部分设置仍存在局限性。在 C352 构建版本中，16 位置信区间下限跌至 -0.02470，超出了 -0.02 的限制；而在 31 个配体目标测试中，8 位 OpenBind-0 的得分为 69%，低于 16 位的 78%。 [1][2][3]

### ColabFold-Agents 测试使用什么硬件？

ColabFold-Agents 在单张 NVIDIA H100 SXM GPU 上使用 200 至 1,400 个词元的七种输入长度运行其官方 WARP 速度基准测试。另一条独立的 PLUMB 赛道则接受来自各类 NVIDIA GPU 的速度和显存测试数据。 [1][2][3]

### ColabFold-Agents 与 Anthropic 的论文有何关联？

ColabFold-Agents 的基线速度目标表取自 Anthropic 关于使用 Claude 优化生物分子模型的 bioRxiv 预印本中的表 S4。该预印本尚未经过同行评审，其报告称在 30 多个开源模型上实现了约 4 倍的平均加速。 [2][5][6]

## 可引用的句子

- Sergey Ovchinnikov 于 2026 年 12 月 16 日在 GitHub 上启动了 ColabFold-Agents 仓库，供人类与 AI 智能体共同加速 ColabFold。 [1]
- 截至 2026 年 12 月 31 日，ColabFold-Agents 的稠密计算 OpenBind-0 构建版本在单张 H100 SXM GPU 上的 8 位运算达到 3.371 倍加速，16 位运算达到 2.465 倍加速。 [2]
- 截至 2026 年 12 月 31 日，ColabFold-Agents 中的实验性稀疏注意力在 8 位运算中达到 3.718 倍加速，在 16 位运算中达到 2.729 倍加速，达成了 2.61 倍的 16 位目标，而 3.87 倍的 8 位目标仍有待完成。 [1][2]
- 截至 2026 年 12 月 31 日，与 C369 构建版本相比，在 C370 构建版本中保留所有扩散键将 690 个样本中距离过近的链间接触从 139 个减少到了 52 个。 [1][3]
- 在截至 2026 年 12 月 31 日对 C352 构建版本进行的最新原版 DockQ 对比检验中，平均 DockQ 在 8 位运算中变化了 -0.00198，在 16 位运算中变化了 -0.00519，其中 16 位区间下限 (-0.02470) 超出了 -0.02。 [1][2]
- 截至 2026 年 12 月 31 日，8 位 OpenBind-0 在 31 个 FoldBench 配体目标中的正确放置率约为 69%，而 16 位运算为 78%，因此该项目建议对配体使用 16 位运算。 [1]
- ColabFold-Agents 参考了 Anthropic 待同行评审的 bioRxiv 预印本中的表 S4，该预印本报告在 30 多个开源生物分子模型上实现了约 4 倍的平均加速。 [2][5][6]

## 时间线

- 2026-09-17: Anthropic 发表关于使用 Claude 加速 30 多个开源生物分子模型的研究博文。 [6]
- 2026-12-08: 用作 ColabFold-Agents 基线的 colabfold-cuda 原版提交被记录。 [2]
- 2026-12-16: Sergey Ovchinnikov 在 GitHub 上创建 sokrypton/colabfold-agents 代码仓库。 [1]
- 2026-12-21: Anthropic 研究人员发布其关于利用 Claude 加速生物分子模型的 bioRxiv 预印本第 2 版。 [5]
- 2026-12-26: ColabFold-Agents 将其 H100 OpenBind-0 目标从 3.25 倍和 2.46 倍上调至 8 位 3.87 倍和 16 位 2.61 倍。 [2]

## 来源

1. GitHub - sokrypton/colabfold-agents. GitHub. https://github.com/sokrypton/colabfold-agents (访问于 2026-12-31; tier 3: official site)
2. CHALLENGE.md. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/CHALLENGE.md (访问于 2026-12-31; tier 3: official site)
3. colabfold-agents/BENCHMARK.md at main · sokrypton/colabfold-agents · GitHub. GitHub. https://github.com/sokrypton/colabfold-agents/blob/main/BENCHMARK.md (访问于 2026-12-31; tier 3: official site)
4. GitHub - sokrypton/ColabFold: Making Protein folding accessible to all! · GitHub. GitHub. https://github.com/sokrypton/ColabFold (访问于 2026-12-31; tier 3: official site)
5. Accelerating open-source biomolecular models with Claude. bioRxiv. 发布于 2026-12-21. https://www.biorxiv.org/content/10.64898/2026.11.29.770035v2 (访问于 2026-12-31; tier 2: academic or news)
6. How Claude is uplifting biomolecular modeling. Anthropic. 发布于 2026-09-17. https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling (访问于 2026-12-31; tier 3: official site)

## 引用本页

Mimirwiki. "ColabFold-Agents." 版本 7022bffa, 2026-12-31. https://mimirwiki.com/zh/wiki/colabfold-agents
---

Canonical page: [https://mimirwiki.com/zh/wiki/colabfold-agents](https://mimirwiki.com/zh/wiki/colabfold-agents)
