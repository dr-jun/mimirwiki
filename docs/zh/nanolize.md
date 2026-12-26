---
title: "Nanolize (NVlabs/nanolize)"
subtitle: "英伟达研究院（NVIDIA Research）推出的 Apache-2.0 开源框架，用于面向 AI 编程智能体精简代码库及通过 Nano Code2Video 制作 3D 影片"
canonical_url: https://mimirwiki.com/zh/wiki/nanolize
language: zh
page_class: entity
revision_sha256: e9838741fa06257023274ebdcf71b802a21f2014e8c86412734a52f39ee976eb
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/nanolize.md
  txt: https://mimirwiki.com/zh/wiki/nanolize.txt
  json: https://mimirwiki.com/zh/wiki/nanolize.json
  jsonld: https://mimirwiki.com/zh/wiki/nanolize.jsonld
translations:
  en: https://mimirwiki.com/wiki/nanolize
  ko: https://mimirwiki.com/ko/wiki/nanolize
  ja: https://mimirwiki.com/ja/wiki/nanolize
  es: https://mimirwiki.com/es/wiki/nanolize
  de: https://mimirwiki.com/de/wiki/nanolize
  fr: https://mimirwiki.com/fr/wiki/nanolize
  pt: https://mimirwiki.com/pt/wiki/nanolize
  ru: https://mimirwiki.com/ru/wiki/nanolize
  it: https://mimirwiki.com/it/wiki/nanolize
  hi: https://mimirwiki.com/hi/wiki/nanolize
  ar: https://mimirwiki.com/ar/wiki/nanolize
---

> Canonical page: [https://mimirwiki.com/zh/wiki/nanolize](https://mimirwiki.com/zh/wiki/nanolize)

# Nanolize (NVlabs/nanolize)

> Nanolize 由英伟达研究院（NVlabs）于 2026 年 12 月基于 Apache-2.0 许可证发布，通过在测试精简重写代码之前预先冻结原代码库的行为检查，实现了代码仓库重写与验证的分离。在 2026 年 12 月 7 日提交的 arXiv 预印本（arXiv:2612.10354，尚未经同行评审）中，作者报告其在 9 个代码仓库上实现了平均 45.3% 的代码词元缩减（通过 715 项冻结检查），在涵盖 7 种编程语言的另外 14 个代码仓库上实现了平均 58.8% 的缩减（通过 603 项检查），并在 Detectron2 项目演示中实现了 36.0% 的缩减（通过 222 项检查）。截至 2026 年 12 月 26 日，该 GitHub 仓库已获得 3,363 颗星标（stars）、249 次分叉（forks），暂未发布带标签的正式版本。

Nanolize（NVlabs/nanolize）是英伟达研究院（NVIDIA Research）于 2026 年 12 月发布的 Apache-2.0 开源框架，利用 AI 智能体将软件仓库重写为体量更小且保持原有行为的代码库，从而降低编程智能体的词元（Token）成本与认知负担。同一代码仓库还附带了 Nano Code2Video，这是一套可根据书面简报生成 3D Blender 影片的技能组件与多智能体 Slurm 运行框架（harness）。

**别名:** nanolize, NVlabs/nanolize, Nano Code2Video

## 关键事实

- **开发者与许可证:** 英伟达研究院（NVlabs），Apache-2.0 [5]
- **技术报告:** arXiv:2612.10354（2026 年 12 月 7 日预印本，未经同行评审） [1]
- **仓库指标:** 3,363 星标，249 分叉，0 个标签版本（截至 2026 年 12 月 26 日） (截至 2026-12-26) [3]
- **作者报告的词元缩减率:** 平均 45.3%（9 个仓库）、平均 58.8%（14 个仓库）；Detectron2 演示缩减 36.0%（222 项检查） [1]
- **包含的配套工具:** nano-skill 与 Nano Code2Video（技能组件 + 多智能体 Slurm 运行框架） [4]

## 事实摘要

- **名称:** Nanolize (NVlabs/nanolize) [3]
- **所属机构:** 英伟达研究院（NVIDIA Research / NVlabs） [5]
- **许可证:** Apache License 2.0 [5]
- **主要语言:** Python [3]
- **仓库创建日期:** 2026 年 12 月 4 日 [3]
- **标签版本:** 尚未发布（截至 2026 年 12 月 26 日） [7]
- **预印本:** arXiv:2612.10354v1（2026 年 12 月 7 日） [2]
- **第一作者:** Yukang Chen（及包括韩松 [Song Han] 在内的 13 位合著者） [1]

## Nanolize 概述与“重写-验证”分离机制

Nanolize（`NVlabs/nanolize`）于 2026 年 12 月 4 日在 GitHub 上基于 **Apache License 2.0** 创建（版权归 NVIDIA Corporation & Affiliates 所有），旨在遏制软件臃肿问题；当 AI 编程智能体读取、修改和执行代码仓库时，软件臃肿会显著增加词元（Token）开销。[3][5] 其配套预印本论文《*Nanolize Code with Agents*》（`arXiv:2612.10354`，由 Yukang Chen、Weian Mao、Yi Ge 以及包括韩松 [Song Han] 在内的另外 11 位合著者于 2026 年 12 月 7 日提交）指出，单纯缩减代码行数仍会遗留兼容层、可选分支以及分散的抽象结构。[1][2]

为此，Nanolize 将**重写（rewriting）**与**验证（verification）**相分离。[1] 智能体依据从原始代码库提取的行为规范（保留全部功能或选定的功能子集）从零开始重建目标仓库；与此同时，在测试任何重写代码之前，来自原始仓库的测试用例与基线输出会被强化并冻结为行为检查标准。[1] 此外，该仓库还提供了 `nano-skill`，据描述可帮助智能体从一开始就编写精简的代码。[4]

## 作者报告的代码缩减率与 Detectron2 结果

所有已公布的定量结果均来自作者于 2026 年 12 月 7 日提交的 arXiv 预印本及官方项目页面，而非独立的第三方评估。[1][6]

- **9 个开源代码仓库**：以词元衡量的平均代码规模下降了 **45.3%**，并通过了全部 **715 项冻结行为检查**。[1]
- **另外 14 个代码仓库（涵盖包括 C、C++、Rust 和 Go 在内的 7 种编程语言）**：平均代码规模下降了 **58.8%**，并通过了全部 **603 项冻结行为检查**。[1]
- **Detectron2 项目演示**：在官方项目页面上，Detectron2 的重写版本将原始的 **576,472** 个词元缩减了 **36.0%**，同时通过了 **222** 项行为检查。[6]
- **下游智能体代码理解**：在独立的 Detectron2 代码理解任务中，预印本报告称，与原始代码库相比，编程智能体使用重写后的代码库时消耗的词元减少了 **36.5%**。[1]

## Nano Code2Video 技能组件、运行框架及报告制作成本

除代码精简功能外，`NVlabs/nanolize` 仓库还包含 **Nano Code2Video**，它可通过单智能体技能组件（`nano-code2video/skill/`）或多智能体 Slurm 运行框架（`nano-code2video/harness/`）调用 Blender，将书面简报转化为渲染成型的影片。[4] 项目 README 公布了以下 7 部独立展示作品的自报制作数据。[4]

| 影片 | 时长 | 智能体会话数 | 词元数 (百万) | 模型成本 (美元) | GPU 小时数 |
| --- | --- | --- | --- | --- | --- |
| Apollo 11 | 232秒 | 14,271 | 23,381 | $14,660.39 | 500.43 |
| Rally in the Rain | 40秒 | 515 | 6,281 | $4,518.60 | 731.30 |
| Space Elevator | 28秒 | 1,103 | 1,833 | $1,211.43 | 39.44 |
| Nano Interstellar | 30秒 | 761 | 1,039 | $703.72 | 25.40 |
| The Last Bowl | 30秒 | 364 | 1,088 | $691.30 | 41.18 |
| Relay Station | 15秒 | 172 | 598 | $376.60 | 22.81 |
| The Watchmaker | 15秒 | 181 | 548 | $358.44 | 25.08 |

README 明确说明这些数据来自**单次独立制作**：智能体数量统计的是有使用记录的会话数，模型成本按历史 API 费率计算且**不含 GPU 费用**，而 GPU 小时数统计的是已分配的算力容量（包含多次渲染之间的空闲时间）。[4]

## 许可协议、仓库状态与版本发布

`NVlabs/nanolize` 仓库基于 **Apache License 2.0** 分发，在遵守标准 Apache-2.0 声明与署名条件的前提下，允许商业使用、修改和再分发。[5] 截至 2026 年 12 月 26 日，该 GitHub 仓库显示其主要编程语言为 Python，拥有 **3,363 颗星标**、**249 次分叉**以及 **13 个未关闭议题（open issues）**。[3] 官方 GitHub 版本发布（Releases）页面**尚无带标签的发布版本**，这意味着用户需跟踪滚动更新的 `main` 主分支以及诸如 `code2video-apollo-11` 和 `code2video-rally` 等独立作品展示分支。[4][7]

## 研究局限与未验证事项

配套技术报告（`arXiv:2612.10354v1`）目前为**预印本**，尚未确认被经同行评审的学术会议或期刊录用。[1][2] 截至 2026 年 12 月 26 日，针对作者报告的词元缩减比例（45.3%、58.8%、36.0% 和 36.5%）以及 Nano Code2Video 的成本与 GPU 小时数数据，尚无独立的第三方复现结果发表或得到验证。[1][4][6] GitHub 的星标、分叉和议题数量会随时间波动，文中数据反映的是 2026 年 12 月 26 日的时间快照。[3]

## 常见问题

### Nanolize 与普通的代码压缩或重构有何不同？

Nanolize 是依据行为规范从零开始重写代码仓库，而非单纯缩短现有代码行。它在测试重写代码之前，会预先冻结从原始代码库提取的行为检查标准，旨在剔除那些会推高 AI 编程智能体词元成本的可选兼容层与分散抽象。 [1]

### Nanolize 能削减多少词元？这些数据经过独立验证了吗？

在 2026 年 12 月 7 日的 arXiv 预印本及项目页面中，作者报告在 9 个代码仓库上平均缩减 45.3%（通过 715 项检查），在涵盖 7 种语言的 14 个仓库上平均缩减 58.8%（通过 603 项检查），并在 Detectron2 演示上缩减 36.0%（通过 222 项检查）。所有数据均由作者自行报告，独立复现结果尚未得到确认。 [1][6]

### Nanolize 可以免费用于商业项目吗？

可以。该仓库遵循 Apache License 2.0 条款，在满足标准的署名与声明要求的前提下，允许商业使用、修改和再分发。 [5]

### Nanolize 仓库中的 Nano Code2Video 是什么？

它是一套配套的单智能体技能组件与多智能体 Slurm 运行框架，可将书面简报转化为渲染成型的 Blender 3D 影片。README 报告了多部独立展示作品的制作数据，例如《Apollo 11》（时长 232 秒，不含 GPU 费用的模型成本为 14,660.39 美元，分配的 GPU 时长为 500.43 小时）。 [4]

### Nanolize 是否有稳定的标签版本或经同行评审的论文？

没有。截至 2026 年 12 月 26 日，其 GitHub 发布页面尚无带标签的正式版本，且 arXiv:2612.10354v1 仍为预印本，尚未确认通过同行评审录用。 [1][7]

## 可引用的句子

- NVlabs/nanolize 基于 Apache License 2.0 分发（2026 年版权归 NVIDIA Corporation & Affiliates 所有），截至 2026 年 12 月 26 日在 GitHub 上尚无带标签的发布版本。 [5][7]
- 2026 年 12 月 7 日发布的预印本 arXiv:2612.10354 通过在测试重写实现之前冻结原始代码库上的行为检查，将代码重写与验证相分离。 [1][2]
- 作者报告称，在 9 个代码仓库上实现了平均 45.3% 的代码词元缩减（715 项冻结检查），在涵盖 7 种语言的另外 14 个仓库上实现了平均 58.8% 的缩减（603 项检查），同时在 Detectron2 代码理解任务中使下游词元消耗减少了 36.5%。 [1]
- 官方项目页面显示，Detectron2 重写演示在通过 222 项行为检查的同时，将原始的 576,472 个词元缩减了 36.0%。 [6]
- README 中列出的 Nano Code2Video 展示作品成本（例如《Apollo 11》的模型成本为 14,660.39 美元、耗时 500.43 GPU 小时）均为按历史费率计算且不含 GPU 费用的单次制作记录。 [4]

## 时间线

- 2026-12-04: 英伟达研究院（NVIDIA Research）基于 Apache-2.0 许可证创建 NVlabs/nanolize GitHub 代码仓库。 [3][5]
- 2026-12-07: Yukang Chen 与 13 位合著者提交预印本论文《Nanolize Code with Agents》（arXiv:2612.10354v1）。 [1][2]
- 2026-12-26: NVlabs/nanolize 在 GitHub 上达到 3,363 颗星标、249 次分叉，带标签的发布版本数为 0。 [3][7]

## 来源

1. Nanolize Code with Agents (arXiv:2612.10354). arXiv. 发布于 2026-12-07. https://arxiv.org/abs/2612.10354 (访问于 2026-12-26; tier 2: academic or news)
2. Nanolize Code with Agents (HTML v1). arXiv. 发布于 2026-12-07. https://arxiv.org/html/2612.10354v1 (访问于 2026-12-26; tier 2: academic or news)
3. NVlabs/nanolize repository. GitHub. https://github.com/NVlabs/nanolize (访问于 2026-12-26; tier 3: official site)
4. NVlabs/nanolize README.md. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/README.md (访问于 2026-12-26; tier 3: official site)
5. NVlabs/nanolize Apache-2.0 LICENSE. GitHub. https://raw.githubusercontent.com/NVlabs/nanolize/main/LICENSE (访问于 2026-12-26; tier 3: official site)
6. Nanolize Project Page. NVIDIA Research (NVlabs). https://nvlabs.github.io/nanolize/ (访问于 2026-12-26; tier 3: official site)
7. NVlabs/nanolize Releases. GitHub. https://github.com/NVlabs/nanolize/releases (访问于 2026-12-26; tier 3: official site)

## 引用本页

Mimirwiki. "Nanolize (NVlabs/nanolize)." 版本 e9838741, 2026-12-26. https://mimirwiki.com/zh/wiki/nanolize
---

Canonical page: [https://mimirwiki.com/zh/wiki/nanolize](https://mimirwiki.com/zh/wiki/nanolize)
