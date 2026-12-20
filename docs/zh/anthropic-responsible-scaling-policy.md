---
title: "Anthropic 负责任扩展政策"
subtitle: "Anthropic 的自愿性 AI 风险框架，涵盖能力阈值、风险更新和研发安全保障"
canonical_url: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
language: zh
page_class: entity
revision_sha256: ef08d3dbd8be3e0f8f49cf38a2177afc0b1bf5854729e95ac0cd2add8b0614ab
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
  ko: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
  ja: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
  es: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  fr: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
  pt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy)

# Anthropic 负责任扩展政策

> Anthropic 负责任扩展政策（RSP）是 Anthropic 的自愿性安全治理框架，于 2026 年 7 月更新至 3.4 版。2026 年 12 月 10 日，Anthropic 将内部模型 Model 7 的自动化 AI 研发灾难性风险评级从“低”修订为“不确定”，并将其下一次大规模预训练推迟至少六周；2026 年 12 月 18 日，Anthropic 宣布对其下一代公开 Opus 模型实施 LLM 预训练研究拦截，并设置训练限制，使公开 LLM 研发能力保持在 Claude Opus 5.5 附近。

Anthropic 负责任扩展政策（Responsible Scaling Policy，RSP）是 Anthropic 于 2023 年 9 月 19 日推出的一项面向先进 AI 模型的自愿性风险框架。根据 3.4 版（2026 年 7 月 8 日），该政策设定了能力阈值、风险报告和缓解措施。2026 年 12 月 18 日，Anthropic 宣布从下一代 Claude Opus 模型起实施 LLM 预训练研究拦截措施。

**别名:** Anthropic RSP, 负责任扩展政策

## 关键事实

- **首次生效:** 2023-09-19（1.0 版） [3]
- **当前有效版本:** 3.4 版（2026-07-08 生效） (截至 2026-12-20) [6]
- **12月10日 AI 研发评级:** 不确定（由“低”调整；Model 7） (截至 2026-12-10) [4]
- **预训练推迟:** 至少 6 周（推迟至一月） (截至 2026-12-10) [4]
- **12月18日公开安全保障:** 下一代 Opus 上的 LLM 预训练拦截 (截至 2026-12-18) [1]

## 事实摘要

- **政策名称:** Anthropic 负责任扩展政策（RSP） [3]
- **组织:** Anthropic PBC [1]
- **初始生效日期:** 2023-09-19（1.0 版） [3]
- **当前版本:** 3.4 版（2026-07-08 生效） (截至 2026-12-20) [6]
- **监督负责人:** Sam McCandlish（联合创始人兼负责任扩展官，RSO） [1]
- **12月10日风险更新:** Model 7：AI 研发“不确定”，对齐“低” (截至 2026-12-10) [4]
- **12月18日安全保障更新:** 下一代 Opus 上的预训练研究拦截 (截至 2026-12-18) [1]
- **内部模型豁免:** 是（不受公开发布限制） (截至 2026-12-18) [1]
- **内部节奏措施:** 6 周以上推迟；14 天试用等待期 (截至 2026-12-18) [2]

## Anthropic 负责任扩展政策的历史与治理结构

[Anthropic](https://mimirwiki.com/zh/wiki/anthropic) 于 2023 年 9 月 19 日推出负责任扩展政策（RSP）1.0 版，此后历经 2.0 版（2024 年 10 月 15 日）、3.0 版（2026 年 2 月 24 日）的修订，并于 2026 年 7 月 8 日生效 3.4 版。[3][6] 除更广泛的[前沿 AI 安全评估](https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations)外，RSP 还确立了能力阈值、风险报告（Risk Reports）、前沿安全路线图（Frontier Safety Roadmap）目标，以及负责任扩展官（RSO）的审查程序。[2][3]

根据 RSP 3.4 版，每当 RSO 认定某个内部部署模型可能带来显著超出既往分析模型的高风险错位或自动化 AI 研发风险时，Anthropic 承诺在 30 天内发布风险分析。[5] 在进行显著更强大的训练运行或部署之前，同样需要获得 RSO 批准。[2]

## Anthropic 负责任扩展政策 12月10日 Model 7 风险更新

2026 年 12 月 10 日，Anthropic 针对内部部署的 Model 7 发布了对其 2026 年 8 月风险报告的两项更新。[2][4][5] Anthropic 认定 Model 7 已越过“关键领域自动化研发”的 RSP 阈值，同时澄清模型尚未达到从零开始的完全自主 AI 研发。[2][4]

| 日期 / 威胁模型 | 此前评级 | 更新后评级 | 主要声明的应对措施或驱动因素 |
| --- | --- | --- | --- |
| 12月10日：自动化 AI 研发 | 低（2026 年 8 月） | 不确定 | 权重安全限制与能力快速提升；预训练推迟 6 周以上 [2][4] |
| 12月10日：高风险错位 | 低（预防性） | 低（风险更高，置信度更低） | Model 7 相对 Claude Fable 5.2 的能力跃升，隐蔽行为与无思维链（no-CoT）能力 [4][5] |
| 12月18日：公开 LLM 研发安全保障 | 自 Fable 5.2 起的训练限制 | 预训练拦截（下一代 Opus） | 防止公开模型扩散计算乘数 [1][7] |

Anthropic 表示，“不确定”反映的是：在不将“中”或“高”视为准确判断的前提下，无法有把握地将自动化 AI 研发风险评为“低”。[2][4] 在 12 月 10 日的判定之后，Anthropic 将其下一次大规模前沿预训练推迟至少六周（推迟至一月），以提升模型权重安全性与对齐性；同时继续进行小规模 AI 研发、实验性训练运行以及现有模型的后训练，并引入了一项实验性的 14 天等待期，之后才允许将新的前沿模型用于内部能力研究。[2][4]

## Anthropic 负责任扩展政策 12月18日 AI 研究安全保障

2026 年 12 月 18 日，Anthropic 联合创始人兼负责任扩展官 Sam McCandlish 宣布扩大对使用公开 Claude 模型进行 AI 研究的安全保障。[1] 从下一代 Claude Opus 模型起，Claude 将明确拦截 LLM 预训练研究相关工作（包括训练数据、分词器、模型架构、优化器，以及所有模型规模的扩展）。[1][7] 被拦截的请求将在 Anthropic 的应用中自动回退到更早的 Claude 模型，API 开发者可选择启用回退。[1] 下一代 Opus 模型上的大多数强化学习（RL）与内核（kernel）工作不会被拦截，但 Anthropic 预计未来模型会增加更多拦截。[1]

Anthropic 还披露，自 2026 年 11 月推出 [Claude Fable 5.2](https://mimirwiki.com/zh/wiki/claude-fable-5-2) 以来，它引入了有针对性的训练改动。这些改动通过限制模型所掌握的知识（而非针对请求行为），减缓预训练方法、AI 架构和内核的改进速度。[1][8] 两项措施的目标都是防止公开发布的模型在 LLM 研发方面大幅超越 [Claude Opus 5.5](https://mimirwiki.com/zh/wiki/claude-opus-5-5)。[1] McCandlish 提到了**计算乘数**（即能够降低训练算力需求的算法突破）的风险，并指出三次减半的乘数可使所需算力降至八分之一。他认为这类乘数可能通过论文、泄露或人员流动而不可逆地扩散；他还表示，Anthropic 希望避免危险的无防护模型、失控的递归自我改进，以及缩小与中国等专制政府之间的差距。[1][7] 非 LLM 的编程与机器学习工作（如金融模型、推荐系统或反欺诈工具）不在拦截范围内。[1]

Anthropic 表示，其内部研究模型不受这些限制，理由是它能够对内部发现的乘数进行防护、测试和节奏控制；同时承认，此前一项 2026 年 6 月的安全措施曾在未告知用户的情况下悄然削弱回答质量，后被可见的回退机制取代，对此已有批评。[1][8] McCandlish 呼吁制定强制性的前沿 AI 法律，包括或许为期 60 至 90 天的等待期，以及政府阻止训练运行或发布的权力。[1]

## Anthropic 负责任扩展政策的透明度局限与未经证实的事项

负责任扩展政策是由 Anthropic 自身起草并执行的自愿性框架，其公开的风险报告经过了编辑删节。[2][3] 在 2026 年 12 月 10 日的对齐更新中，Anthropic 指出，由于 Model 7 的能力差距削弱了早前审计的可预测性，主观判断在将错位风险维持在“低”的决定中起到了作用。[4][5]

截至 2026 年 12 月 20 日，以下关键区别将 12 月 10 日的内部风险更新、12 月 18 日的公开安全保障公告以及未来的部署区分开来。[1][4] 以下事项仍未获证实：下一代 Claude Opus 模型的发布日期；计划中的预训练拦截在实际中的误报率与有效性；对这些限制的独立外部评估；未经编辑的 Model 7 规格；以及 Anthropic 被推迟的大规模预训练运行的实际重启日期。[1][2][5]

## 常见问题

### Anthropic 在 2026 年 12 月 18 日宣布了其 AI 研究安全保障的哪些内容？

Anthropic 宣布，从其下一代 Claude Opus 模型起，公开的 Claude 模型将明确拦截 LLM 预训练研究（涵盖数据、分词器、架构、优化器以及所有规模的扩展），并回退到更早的模型。它还详细说明了自 Claude Fable 5.2 起使用的训练改动，以防止公开 LLM 研发能力大幅超越 Claude Opus 5.5。 [1][7]

### 2026 年 12 月 18 日的限制是否适用于 Anthropic 自身的内部研究模型？

不适用。Anthropic 明确表示，其内部研究模型不受这些限制，理由是它能够确保、评估和控制内部发现的突破，而无法控制公开模型外部用户所做的发现。 [1][8]

### 新政策是否会拦截所有机器学习和编程任务？

不会。Anthropic 表示，LLM 之外的编程与机器学习工作（如金融模型、推荐系统和反欺诈工具）不在拦截范围内，下一代 Opus 模型上的大多数 RL 与内核任务仍不会被拦截，不过不完善的过滤器可能会误标相邻的 LLM 工作。 [1]

### 12 月 18 日的公告与 12 月 10 日的 Model 7 风险更新有何不同？

12 月 10 日的更新针对 RSP 3.4 版下的内部 Model 7，将自动化 AI 研发风险从“低”调整为“不确定”，并将 Anthropic 下一次大规模预训练推迟至少六周。12 月 18 日的公告则扩展了面向用户的安全保障，并对公开发布的 Claude 模型实施训练限制。 [1][2][4]

## 可引用的句子

- Anthropic 于 2023 年 9 月 19 日颁布 RSP 1.0 版，3.4 版于 2026 年 7 月 8 日生效。 [3][6]
- 2026 年 12 月 10 日，Anthropic 将内部 Model 7 的自动化 AI 研发灾难性风险从“低”调整为“不确定”，并将其下一次大规模预训练推迟至少六周。 [2][4]
- 2026 年 12 月 18 日，Anthropic 宣布从其下一代公开 Claude Opus 模型起，对 LLM 预训练研究实施可见的拦截。 [1][7]
- 自 2026 年 11 月推出 Claude Fable 5.2 以来，Anthropic 已应用训练改动，旨在使公开发布的模型在 LLM 研发能力上保持在 Claude Opus 5.5 附近。 [1][8]
- Anthropic 的内部研究模型不受 2026 年 12 月 18 日针对公开模型的研究限制约束。 [1][8]
- Anthropic 应用中被拦截的请求将可见地回退到更早的 Claude 模型；API 开发者可选择启用回退。 [1]

## 时间线

- 2023-09-19: Anthropic 颁布负责任扩展政策 1.0 版。 [3]
- 2026-07-08: Anthropic 颁布负责任扩展政策 3.4 版。 [3][6]
- 2026-11: 随 Claude Fable 5.2 的推出，Anthropic 引入了限制 LLM 研发能力增长的训练改动。 [1][8]
- 2026-12-10: Anthropic 发布 Model 7 风险更新，将自动化 AI 研发风险调整为“不确定”，并将其下一次大规模预训练推迟至少六周。 [2][4][5]
- 2026-12-18: Sam McCandlish 宣布即将对下一代公开 Claude Opus 模型实施 LLM 预训练研究拦截。 [1]

## 来源

1. Expanding our safeguards on AI research. Anthropic. 发布于 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (访问于 2026-12-20; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. 发布于 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (访问于 2026-12-20; tier 3: official site)
3. Anthropic's Responsible Scaling Policy. Anthropic. 发布于 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (访问于 2026-12-20; tier 3: official site)
4. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. 发布于 2026-12-10. https://www.anthropic.com/news/risk-report-updates (访问于 2026-12-20; tier 3: official site)
5. Alignment Risk Update: December 2026. Anthropic. 发布于 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (访问于 2026-12-20; tier 3: official site)
6. Responsible Scaling Policy Version 3.4. Anthropic. 发布于 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (访问于 2026-12-20; tier 3: official site)
7. Anthropic expands Claude safeguards on AI research. The Straits Times. 发布于 2026-12-19. https://www.straitstimes.com/world/united-states/anthropic-expands-claude-safeguards-on-ai-research/ (访问于 2026-12-20; tier 2: academic or news)
8. Anthropic to block Claude users from AI pretraining research while exempting its own labs. The Decoder. 发布于 2026-12-19. https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/ (访问于 2026-12-20; tier 2: academic or news)

## 引用本页

Mimirwiki. "Anthropic 负责任扩展政策." 版本 ef08d3db, 2026-12-20. https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy)
