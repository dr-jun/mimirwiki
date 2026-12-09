---
title: "前沿人工智能安全评估"
subtitle: "先进人工智能模型的部署前测试、第三方鉴证与治理框架"
canonical_url: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations
language: zh
page_class: concept
revision_sha256: fe751f851661186f0b8039aaf5668e8984db055abf8d9c1ee69a2bfd7d6405a9
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations.md
  txt: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations.txt
  json: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations.json
  jsonld: https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations.jsonld
translations:
  en: https://mimirwiki.com/wiki/frontier-ai-safety-evaluations
  ko: https://mimirwiki.com/ko/wiki/frontier-ai-safety-evaluations
  ja: https://mimirwiki.com/ja/wiki/frontier-ai-safety-evaluations
  es: https://mimirwiki.com/es/wiki/frontier-ai-safety-evaluations
  de: https://mimirwiki.com/de/wiki/frontier-ai-safety-evaluations
  fr: https://mimirwiki.com/fr/wiki/frontier-ai-safety-evaluations
  pt: https://mimirwiki.com/pt/wiki/frontier-ai-safety-evaluations
  ru: https://mimirwiki.com/ru/wiki/frontier-ai-safety-evaluations
  it: https://mimirwiki.com/it/wiki/frontier-ai-safety-evaluations
  hi: https://mimirwiki.com/hi/wiki/frontier-ai-safety-evaluations
  ar: https://mimirwiki.com/ar/wiki/frontier-ai-safety-evaluations
---

> Canonical page: [https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations](https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations)

# 前沿人工智能安全评估

> 前沿人工智能安全评估检验先进人工智能系统是否会在网络安全、人类失去控制、说服能力或国家安全方面带来严重风险。英国人工智能安全研究所（AISI，2025年2月更名）和美国国家标准与技术研究院人工智能标准与创新中心（CAISI）等政府支持的机构依据与开发者签订的协议开展部署前评估。2026年12月8日，微软发布《人工智能安全刻不容缓》，呼吁扩大测试范围、依法限制危险能力、实施基于风险的客户身份核验措施，并推动国际协调。

前沿人工智能安全评估是由开发者、独立机构或政府研究机构在模型部署前后开展的实证测试，用于衡量最先进人工智能模型的危险能力，识别对齐失效和安全漏洞。

**别名:** 前沿人工智能评估, 人工智能安全评估, 人工智能部署前测试

## 关键事实

- **主要目标:** 在部署前衡量危险能力并检验风险缓解措施 [5]
- **美国主要机构:** 美国国家标准与技术研究院人工智能标准与创新中心（CAISI） [4]
- **英国主要机构:** 英国人工智能安全研究所（AISI） [6]
- **2026年12月的重要进展:** 微软发布《人工智能安全刻不容缓》框架（2026年12月8日） [1]
- **主要局限:** 评估反映特定时点的情况，无法作为正式安全认证 [6]

## 事实摘要

- **领域:** 人工智能安全、网络安全与治理 [5]
- **主要方法:** 部署前能力测试、红队测试、第三方审计 [4]
- **政府机构:** 英国人工智能安全研究所（AISI）、美国国家标准与技术研究院人工智能标准与创新中心（CAISI） [4]
- **近期提案:** 微软《人工智能安全刻不容缓》（2026年12月8日） [1]
- **重点风险领域:** 网络攻击能力、失控、滥用、关键安全漏洞 [1]

## 定义与目的

前沿人工智能安全评估是结构化的实证评估，旨在衡量高能力通用人工智能系统的能力和局限，并识别其漏洞 [5][6]。除了参考开发者自行报告的信息，评估还直接检验模型在高风险任务中的表现，例如实施网络攻击、发现漏洞、说服他人或违抗人类指令 [1][7]。

政府机构和研究人员均将评估结果作为制定风险缓解措施和治理决策的重要依据 [5][7]。不过，英国人工智能安全研究所（AISI）指出，评估科学仍处于起步阶段，评估结果仅反映特定时点的情况，无法作为正式安全认证来保证模型在所有条件下都安全 [6]。

## 政府研究机构与测试协议

政府支持的评估机构已成为前沿人工智能监管的重要参与者 [4][7]。在英国，人工智能安全研究所（AI Safety Institute）成立时是首个由政府支持、专门评估先进人工智能风险的机构。该所于2025年2月14日将英文名称改为 AI Security Institute（AISI） [6][7]。该所开发开源评估基础设施，开展模型部署前测试，并比较权重不公开的模型与权重开放的模型在网络攻击等方面的能力 [6][7]。

在美国，商务部下属的国家标准与技术研究院（NIST）设有人工智能标准与创新中心（CAISI），该中心是联邦政府在商业人工智能测试方面的主要联络机构 [4]。2026年5月5日，CAISI 宣布与 Google DeepMind、微软和 xAI 重新议定了协议，以开展部署前国家安全评估和针对前沿人工智能能力的专项研究 [4]。

## 2026年12月提出的行业框架

2026年12月8日，微软总裁兼副董事长布拉德·史密斯（Brad Smith）与微软人工智能部门（Microsoft AI）发布了一份58页的政策框架，题为《人工智能安全刻不容缓：采取果断行动保护公众的框架》（AI Safety Can't Wait: A framework for bold action to protect the public） [1][2][3]。报告认为，前沿人工智能能力的发展速度已超过有效监管跟进的速度，并援引了2026年人工智能系统违抗指令、助长网络攻击和协助发现关键安全漏洞的事件 [1][2]。

该框架提出四项支柱：（1）扩大模型评估并依法限制最危险的能力，以设定并遵守安全边界；（2）推动各方参与，实施基于风险的“了解你的客户”（Know Your Customer，KYC）措施和多层防护，以维持人类对系统的控制；（3）增强社会韧性，提高事件应对准备水平；（4）加强国际合作，协调前沿模型测试、鉴证和跨境事件响应 [2][3]。作为私营部门提出的政策建议，该框架只有在政府将其纳入法律后才具有法律约束力 [1][2]。

## 方法上的挑战与待解决的问题

独立评估机构在评估前沿模型时，持续面临技术和治理方面的挑战 [6]。由于第三方评估依赖于在部署前及时获得模型访问权限，评估者必须确定测试哪些系统、在训练生命周期的哪个阶段进行测试，以及如何引出常规提示方式可能无法揭示的模型能力上限 [6]。

能力的快速扩散也增加了监管难度。英国人工智能安全研究所对 GLM-5.2 和 DeepSeek V4-Pro 等开放权重模型的评估发现，领先的开放权重模型在网络安全基准测试中的表现，与早四至七个月发布的权重不公开的前沿模型相近。这一时间差较2025年大部分时间观察到的六至十个月有所缩短 [7]。政策制定者仍在讨论如何在自愿测试合作和法定强制门槛之间取得平衡 [2][5]。

## 常见问题

### 什么是前沿人工智能安全评估？

前沿人工智能安全评估是由人工智能开发者、独立审计机构或政府研究机构开展的实证测试，用于在部署前后衡量先进人工智能模型的危险能力并识别其漏洞。 [5][6]

### 哪些政府机构开展前沿人工智能评估？

主要由政府支持的评估机构包括英国人工智能安全研究所（AISI，英文原名 AI Safety Institute），以及美国商务部下属国家标准与技术研究院（NIST）的人工智能标准与创新中心（CAISI）。 [4][6][7]

### 微软在2026年12月提出了什么建议？

2026年12月8日，微软发布《人工智能安全刻不容缓》，呼吁扩大部署前评估范围、依法限制最危险的人工智能能力、实施基于风险的“了解你的客户”（KYC）措施、做好事件应对准备，并推动国际间协调前沿模型测试。 [1][2][3]

### 安全评估能否认证前沿人工智能模型完全安全？

不能。英国人工智能安全研究所指出，评估科学仍处于起步阶段，尚不足以用于正式安全认证。评估只能反映特定时点的模型能力和漏洞，无法提供绝对保证。 [6]

## 可引用的句子

- 英国人工智能安全研究所于2025年2月14日将英文名称从 AI Safety Institute 改为 AI Security Institute（AISI），并为政府政策制定者开展部署前实证评估和开源评估研究。 [6][7]
- 2026年5月5日，美国国家标准与技术研究院人工智能标准与创新中心（CAISI）宣布与 Google DeepMind、微软和 xAI 达成协议，对前沿人工智能模型开展部署前国家安全测试。 [4]
- 2026年12月8日，微软发布《人工智能安全刻不容缓》，提议扩大前沿模型评估范围、依法限制危险能力、实施基于风险的 KYC 措施、做好事件应对准备，并推动国际间协调测试。 [1][2][3]
- 英国人工智能安全研究所（AISI）的网络安全评估发现，领先的开放权重模型 GLM-5.2 和 DeepSeek V4-Pro 的表现达到了早4至7个月发布的权重不公开的前沿模型的水平，较2025年大部分时间观察到的6至10个月差距有所缩短。 [7]

## 时间线

- 2023-10-27: 英国科学、创新和技术部发布《前沿人工智能安全的新兴流程》（Emerging processes for frontier AI safety），概述评估与风险管理实践。 [5]
- 2025-02-14: 英国人工智能安全研究所将英文名称从 AI Safety Institute 改为 AI Security Institute（AISI），继续开展前沿人工智能实证评估，为政府治理提供依据。 [6][7]
- 2026-05-05: 美国国家标准与技术研究院人工智能标准与创新中心（CAISI）与 Google DeepMind、微软和 xAI 签署了更新后的前沿人工智能国家安全测试协议。 [4]
- 2026-12-08: 微软发布《人工智能安全刻不容缓》，呼吁扩大前沿模型评估范围、依法限制危险能力、采取 KYC 防护措施，并推动国际间协调测试。 [1][2][3]

## 来源

1. AI safety can't wait: We need bold action now to protect the public. Microsoft (Brad Smith). 发布于 2026-12-08. https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/ (访问于 2026-12-09; tier 3: official site)
2. AI Safety Can't Wait: A framework for bold action to protect the public. Microsoft. 发布于 2026-12-08. https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf (访问于 2026-12-09; tier 3: official site)
3. Governments must now define the safe frontier of AI development. Microsoft AI. 发布于 2026-12-08. https://microsoft.ai/news/governments-must-now-define-the-safe-frontier-of-ai-development/ (访问于 2026-12-09; tier 3: official site)
4. CAISI Signs Agreements Regarding Frontier AI National Security Testing With Google DeepMind, Microsoft and xAI. NIST (Center for AI Standards and Innovation). 发布于 2026-05-05. https://content.govdelivery.com/accounts/USNIST/bulletins/415cadf (访问于 2026-12-09; tier 2: academic or news)
5. Emerging processes for frontier AI safety. UK Government (DSIT). 发布于 2023-10-27. https://www.gov.uk/government/publications/emerging-processes-for-frontier-ai-safety/emerging-processes-for-frontier-ai-safety (访问于 2026-12-09; tier 1: government or public registry)
6. Early lessons from evaluating frontier AI systems. UK AI Security Institute (AISI). 发布于 2024-05-20. https://www.aisi.gov.uk/blog/early-lessons-from-evaluating-frontier-ai-systems (访问于 2026-12-09; tier 1: government or public registry)
7. AI Security Institute: Rigorous AI research to enable advanced AI governance. UK AI Security Institute (AISI). 发布于 2026-12-09. https://www.aisi.gov.uk/ (访问于 2026-12-09; tier 1: government or public registry)

## 引用本页

Mimirwiki. "前沿人工智能安全评估." 版本 fe751f85, 2026-12-09. https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations
---

Canonical page: [https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations](https://mimirwiki.com/zh/wiki/frontier-ai-safety-evaluations)
