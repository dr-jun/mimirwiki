---
title: "世界动作模型（WAM）"
subtitle: "一种预测场景变化及机器人应采取动作的机器人人工智能模型"
canonical_url: https://mimirwiki.com/zh/wiki/world-action-model
language: zh
page_class: concept
revision_sha256: 791b293d6144be12f3eb46e3e23214a752a0ebeaca68367fb3385217783fa04c
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/zh/wiki/world-action-model.md
  txt: https://mimirwiki.com/zh/wiki/world-action-model.txt
  json: https://mimirwiki.com/zh/wiki/world-action-model.json
  jsonld: https://mimirwiki.com/zh/wiki/world-action-model.jsonld
translations:
  en: https://mimirwiki.com/wiki/world-action-model
  ko: https://mimirwiki.com/ko/wiki/world-action-model
  ja: https://mimirwiki.com/ja/wiki/world-action-model
  es: https://mimirwiki.com/es/wiki/world-action-model
  de: https://mimirwiki.com/de/wiki/world-action-model
  fr: https://mimirwiki.com/fr/wiki/world-action-model
  pt: https://mimirwiki.com/pt/wiki/world-action-model
  ru: https://mimirwiki.com/ru/wiki/world-action-model
  it: https://mimirwiki.com/it/wiki/world-action-model
  hi: https://mimirwiki.com/hi/wiki/world-action-model
  ar: https://mimirwiki.com/ar/wiki/world-action-model
---

> Canonical page: [https://mimirwiki.com/zh/wiki/world-action-model](https://mimirwiki.com/zh/wiki/world-action-model)

# 世界动作模型（WAM）

> 世界动作模型（WAM）是一种用于机器人的人工智能模型，能够同时预测场景如何变化以及机器人应采取的动作。大多数 WAM 以视频生成模型为起点，而视觉-语言-动作（VLA）模型则以在图像和文本上训练的模型为起点。在 2026 年 12 月的一篇预印本论文中，在 114 项仿真任务里，一个 WAM 在其中 62 项任务上击败了以对等方式构建和训练的 VLA 模型。在同一项研究的真实机器人测试中，另一个 VLA 模型 π0.5 的表现优于上述两者，在 100 次试验中完成了 93 次，而前两者分别完成了 78 次和 72 次。此外，生成未来视频也导致许多 WAM 运行缓慢。

世界动作模型（World action model，简称 WAM）是一种用于机器人的人工智能模型，能够预测机器人前方场景的变化以及机器人应采取的动作。大多数世界动作模型基于训练用于生成视频的模型构建，因此能够从海量视频片段中学习物体的运动规律。这类模型通常与视觉-语言-动作（VLA）模型相比较；后者基于在图像和文本上训练的模型构建，直接从当前画面和指令推导出动作。已发表的对比研究大多出自 2026 年，且并非所有研究都倾向于同一种方案。

**别名:** WAM, World Action Model, 世界动作模型

## 关键事实

- **预测内容:** 未来场景与机器人动作 [1]
- **主要类型:** 级联式（先预测未来，再推导动作）与联合式（同时预测两者） [2]
- **英伟达（NVIDIA）的模型:** DreamZero 与 GR00T 2 (截至 2026-12-27) [1]
- **生成未来视频的耗时（单次测试）:** 每次预测需 399.91 毫秒，而非不生成时的 83.25 毫秒 [8]
- **真实机器人试验完成数（单项研究）:** 各 100 次试验中，WAM 完成 78 次，对等 VLA 完成 72 次，π0.5（VLA）完成 93 次 [8]

## 事实摘要

- **缩写:** WAM [1]
- **领域:** 机器人学、具身智能 [2]
- **预测内容:** 世界未来状态与机器人动作 [2]
- **类型:** 级联式、联合式 [2]
- **常见起点:** 预训练视频模型 [9]
- **该思路的早期实例:** UniPi（2023 年） [4]
- **英伟达模型:** DreamZero、GR00T 2 [1]
- **已发表测试中的其他模型:** LingBot-VA、Cosmos-Policy、Fast-WAM [9]
- **常与之对比的模型:** 视觉-语言-动作（VLA）模型 [9]

## 什么是世界动作模型及其与 VLA 模型的区别

英伟达（NVIDIA）的术语表将世界动作模型描述为一种将世界未来状态与机器人动作一并预测的机器人人工智能模型。[1] 2026 年 5 月发布的一篇综述给出了类似的定义，并将其分为两类：**级联式**（Cascaded）模型先预测未来状态，再据此推导出动作；**联合式**（Joint）模型则同时预测未来状态和动作。[2]

单纯的**世界模型**（world model）预测场景将如何变化，但并不控制机器人。世界动作模型则将这种预测与机器人能够执行的动作联系起来。[12]

|  | 视觉-语言-动作（VLA）模型 | 世界动作模型（WAM） |
| --- | --- | --- |
| 起点 | 在图像和文本上训练的模型[1][9] | 在视频上训练的模型[1][9] |
| 学习内容 | 从当前画面和指令直接推导动作[1][2] | 场景将如何变化，以及相应的动作[1][2] |
| 机器人运行时 | 直接预测动作[1] | 同时预测未来图像，或像 Fast-WAM 那样跳过该步骤以节省时间[7] |
| 已报道的弱点 | 在陌生环境中执行新的物理动作[3] | 生成未来画面时速度较慢；当摄像头角度或机器人初始位置改变时表现较弱[9] |

两者之间的界限并非泾渭分明。2026 年 10 月发布的预印本 JAM 的作者认为，相关争论混淆了三个独立的选择：以哪种预训练模型为起点、是否在预测未来状态的任务上进行训练，以及在机器人实际运行时是否保留这一预测步骤。[11]

## 世界动作模型的历史与知名实例

通过生成视频来控制机器人的构想早于这一名称的出现。**UniPi** 于 2023 年 1 月 31 日发布在 arXiv 上，并在 NeurIPS 2023 会议上发表；它根据文本指令中描述的目标生成一段视频，随后从该视频中提取机器人的动作。[4]

- **DreamZero**（英伟达研究人员，2026 年 2 月 17 日）基于一个拥有 140 亿参数的视频模型构建，每秒可对机器人进行 7 次控制。在作者自己的机器人测试中，它对新任务和新环境的泛化能力是现有 VLA 模型的两倍以上。[3]
- **Fast-WAM**（2026 年 3 月 17 日）在训练期间从未来视频中学习，但在机器人实际运行时并不生成视频。其作者报告每次预测耗时 190 毫秒，比先构想未来画面的 WAM 快 4 倍以上。[7]
- **GR00T 2**（英伟达，2026 年 11 月）同时预测未来视频和机器人动作。英伟达曾于 2026 年 3 月 16 日以 GR00T N2 的名称对其进行过预览展示。[5][6] 该模型使用了 402,730 小时的人类第一视角拍摄视频、10,184 小时的手持夹爪示范数据以及 23,500 小时的遥操作机器人作业数据进行训练。[5] 在机器人从未练习过的 50 项任务上，英伟达报告其在无示范情况下的成功率为 40%，每项任务提供 5 次示范后的成功率达到 95%。[5] 截至 2026 年 12 月 27 日，其项目页面显示代码于 12 月开放获取。[5]

## 世界动作模型与 VLA 模型的对比测试

有两篇预印本直接对比了这两种方法。以下数据均来自作者各自的报告，且两个 arXiv 页面均未提及论文已被期刊或会议录用。[8][9] LIBERO、RoboTwin 和 RoboCasa 是用于测试机器人如何操作物体的仿真任务集合。LIBERO-Plus 和 RoboTwin 2.0-Plus 则在此基础上增加了光照、背景或指令措辞等方面的变化。[8][9]

| 测试项目 | WAM | VLA |
| --- | --- | --- |
| 114 项仿真任务，对等模型（2026 年 12 月）[8] | W-WAM 胜出 62 项任务，平局 20 项 | Q-VLA 在其余任务中胜出 |
| 真实机械臂，4 项任务，每个模型 100 次试验[8] | W-WAM：完成 78 次 | Q-VLA：72 次；**π0.5：93 次** |
| 同一机械臂但带有干扰物体，每个模型 120 次试验[8] | W-WAM：40.0% | Q-VLA：26.7%；**π0.5：68.3%** |
| RoboTwin 2.0-Plus（2026 年 7 月版本）[9] | **LingBot-VA：74.2%**；Fast-WAM：72.7% | π0.5：58.6% |
| LIBERO-Plus（2026 年 7 月版本）[9] | Cosmos-Policy：82.2% | **π0.5：85.7%** |

在 12 月的研究中，W-WAM 和 Q-VLA 使用相同的机器人数据和同类型的动作模块进行训练，因此可以直接对比。另一个 VLA 模型 π0.5 则经过了其自身的早期机器人训练，作者将其作为外部参照。[8] 当研究人员移除 W-WAM 训练中的视频部分后，它在全部六个测试场景中的表现均落后于 Q-VLA。[8]

其他研究尝试对 WAM 进行简化。JAM 仅在训练期间保留对未来的预测，在 LIBERO-Plus 上取得了 64.5% 的得分，而 Fast-WAM 为 55.3%。[11] FAR 直接从固定的图像特征预测动作，并在 LIBERO 上报告了 98.50% 的成绩。[10]

## 世界动作模型的速度与其他局限性

生成未来画面需要耗费时间。在 2026 年 12 月的研究中，让 W-WAM 生成未来视频将其在 LIBERO-Plus 上的成功率从 87.17% 提升到了 90.31%，但每次预测的耗时也从 83.25 毫秒增加到 399.91 毫秒，耗时延长至原来的 4.8 倍。[8] 2026 年 7 月的研究发现，在运行时预测未来状态的 WAM 比仅需 63 毫秒的 π0.5 至少慢 4.8 倍。跳过该步骤的 Fast-WAM 按照其作者自己的计时数据也比 π0.5 慢 3.0 倍。[9]

当光照、图像噪点或物体摆放方式发生变化时，WAM 依然表现稳健，但当摄像头角度或机器人的初始位置改变时，其表现仍然较弱。[9] 英伟达还列出了另外两个问题：在平面视频上训练的模型可能会误判深度，且将模型迁移到外形不同的机器人上仍需额外的训练。[1]

## 常见问题

### 什么是世界动作模型？

世界动作模型（WAM）是一种用于机器人的人工智能模型，能够预测场景将如何变化以及机器人应采取哪些动作。大多数此类模型基于训练用于生成视频的模型构建。 [1][2][9]

### 世界模型与世界动作模型有什么区别？

世界模型预测场景将如何变化。世界动作模型除此之外还会给出机器人应执行的动作，因此可用于控制机器人。 [12]

### WAM 与 VLA 模型有什么区别？

VLA 模型以在图像和文本上训练的模型为起点，直接从当前画面推导出动作。WAM 通常以视频模型为起点，在学习动作的同时学习场景将如何变化。 [1][9]

### 世界动作模型比 VLA 模型更好吗？

这取决于具体的测试。在 2026 年 12 月的一篇预印本论文中，在 114 项仿真任务里，一个 WAM 在其中 62 项任务上击败了以对等方式训练的 VLA 模型。而在真实机器人上，VLA 模型 π0.5 的表现优于上述两者，在 100 次试验中完成了 93 次，而该 WAM 完成了 78 次。 [8]

### 为什么世界动作模型运行较慢？

许多世界动作模型在机器人移动前会先生成未来的图像，这需要大量的计算。在一次测试中，生成未来视频时每次预测耗时 399.91 毫秒，而不生成时仅为 83.25 毫秒。Fast-WAM 及类似设计在机器人实际运行时跳过了这一步骤。 [7][8]

### 英伟达的 GR00T 2 是世界动作模型吗？

是的。英伟达将于 2026 年 11 月推出的 GR00T 2 描述为一种同时预测未来视频和机器人动作的世界动作模型。英伟达曾于 2026 年 3 月以 GR00T N2 的名称对其进行过预览展示。 [5][6]

## 可引用的句子

- 世界动作模型是一种将世界未来状态与机器人动作一并预测的机器人人工智能模型。 [1][2]
- 2026 年 5 月的一篇综述将世界动作模型分为先预测未来的级联式模型，以及同时预测未来和动作的联合式模型。 [2]
- 于 2023 年 1 月发布的 UniPi 生成目标视频，并从该视频中提取机器人动作。 [4]
- 英伟达于 2026 年 11 月推出了 GR00T 2，这是一种在 402,730 小时的人类第一视角视频上训练的世界动作模型。 [5]
- 在 2026 年 12 月的一篇预印本中，世界动作模型 W-WAM 在 114 项仿真任务中的 62 项上击败了对等的 VLA 模型 Q-VLA，另有 20 项平局。 [8]
- 在同一篇预印本的真实机械臂测试中，在各 100 次试验里，VLA 模型 π0.5 完成了 93 次，W-WAM 完成了 78 次，Q-VLA 完成了 72 次。 [8]
- 在 2026 年 12 月的一篇预印本中，生成未来视频使 W-WAM 每次预测的耗时从 83.25 毫秒增加到了 399.91 毫秒。 [8]

## 时间线

- 2023-01-31: 通过生成视频来控制机器人的 UniPi 发布于 arXiv。 [4]
- 2026-02-17: 英伟达研究人员发布了拥有 140 亿参数的世界动作模型 DreamZero。 [3]
- 2026-03-16: 英伟达预览展示了 GR00T N2（后命名为 GR00T 2）。 [6]
- 2026-03-17: Fast-WAM 发布于 arXiv。 [7]
- 2026-05-12: 一篇综述定义了世界动作模型，并将其分为级联式和联合式两类。 [2]
- 2026-11: 英伟达推出 GR00T 2。 [5]
- 2026-12-24: 一篇预印本对以对等方式构建和训练的 WAM 与 VLA 模型进行了对比。 [8]

## 来源

1. What Is a World Action Model (WAM)? | NVIDIA Glossary. NVIDIA. https://www.nvidia.com/en-us/glossary/world-action-model/ (访问于 2026-12-27; tier 3: official site)
2. [2605.12090] World Action Models: The Next Frontier in Embodied AI. arXiv (preprint). 发布于 2026-05-12. https://arxiv.org/abs/2605.12090 (访问于 2026-12-27; tier 2: academic or news)
3. [2602.15922] World Action Models are Zero-shot Policies. arXiv (preprint). 发布于 2026-02-17. https://arxiv.org/abs/2602.15922 (访问于 2026-12-27; tier 2: academic or news)
4. [2302.00111] Learning Universal Policies via Text-Guided Video Generation. arXiv (NeurIPS 2023). 发布于 2023-01-31. https://arxiv.org/abs/2302.00111 (访问于 2026-12-27; tier 2: academic or news)
5. GR00T 2: Scaling Robot Foundation Models for Generalization, Dexterity, and Adaptation. NVIDIA Research. 发布于 2026-11. https://research.nvidia.com/labs/gear/gr00t-2/ (访问于 2026-12-27; tier 3: official site)
6. NVIDIA and Global Robotics Leaders Take Physical AI to the Real World | NVIDIA Newsroom. NVIDIA Newsroom. 发布于 2026-03-16. https://nvidianews.nvidia.com/news/nvidia-and-global-robotics-leaders-take-physical-ai-to-the-real-world (访问于 2026-12-27; tier 3: official site)
7. [2603.16666] Fast-WAM: Do World Action Models Need Test-time Future Imagination?. arXiv (preprint). 发布于 2026-03-17. https://arxiv.org/abs/2603.16666 (访问于 2026-12-27; tier 2: academic or news)
8. [2612.41454] WAM Beats VLA on Most Tasks in a Controlled Comparison. arXiv (preprint). 发布于 2026-12-24. https://arxiv.org/abs/2612.41454 (访问于 2026-12-27; tier 2: academic or news)
9. [2603.22078] Do World Action Models Generalize Better than VLAs? A Robustness Study. arXiv (preprint). 发布于 2026-07-30. https://arxiv.org/abs/2603.22078 (访问于 2026-12-27; tier 2: academic or news)
10. [2612.07966] A Simple World Action Model. arXiv (preprint). 发布于 2026-12-04. https://arxiv.org/abs/2612.07966 (访问于 2026-12-27; tier 2: academic or news)
11. [2610.37219] Vision-Language-Action or World-Action? Just Action Models. arXiv (preprint). 发布于 2026-10-27. https://arxiv.org/abs/2610.37219 (访问于 2026-12-27; tier 2: academic or news)
12. [2607.00836] From World Models to World Action Models: A Concise Tutorial for Robotics. arXiv (preprint). 发布于 2026-07-01. https://arxiv.org/abs/2607.00836 (访问于 2026-12-27; tier 2: academic or news)

## 引用本页

Mimirwiki. "世界动作模型（WAM）." 版本 791b293d, 2026-12-27. https://mimirwiki.com/zh/wiki/world-action-model
---

Canonical page: [https://mimirwiki.com/zh/wiki/world-action-model](https://mimirwiki.com/zh/wiki/world-action-model)
