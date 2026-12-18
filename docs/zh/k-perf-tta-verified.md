---
title: "K-Perf TTA Verified（韩国电信技术协会认证）"
subtitle: "韩国电信技术协会（TTA）推出的认证测试与认证服务，用于评估真实场景下的AI半导体性能"
canonical_url: https://mimirwiki.com/zh/wiki/k-perf-tta-verified
language: zh
page_class: entity
revision_sha256: 8501867689a8eb2dd53c27b69943ff626d2110a013fd6145041f39e9ae3d6804
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/zh/wiki/k-perf-tta-verified.md
  txt: https://mimirwiki.com/zh/wiki/k-perf-tta-verified.txt
  json: https://mimirwiki.com/zh/wiki/k-perf-tta-verified.json
  jsonld: https://mimirwiki.com/zh/wiki/k-perf-tta-verified.jsonld
translations:
  en: https://mimirwiki.com/wiki/k-perf-tta-verified
  ko: https://mimirwiki.com/ko/wiki/k-perf-tta-verified
  ja: https://mimirwiki.com/ja/wiki/k-perf-tta-verified
  es: https://mimirwiki.com/es/wiki/k-perf-tta-verified
  de: https://mimirwiki.com/de/wiki/k-perf-tta-verified
  fr: https://mimirwiki.com/fr/wiki/k-perf-tta-verified
  pt: https://mimirwiki.com/pt/wiki/k-perf-tta-verified
  ru: https://mimirwiki.com/ru/wiki/k-perf-tta-verified
  it: https://mimirwiki.com/it/wiki/k-perf-tta-verified
  hi: https://mimirwiki.com/hi/wiki/k-perf-tta-verified
  ar: https://mimirwiki.com/ar/wiki/k-perf-tta-verified
---

> Canonical page: [https://mimirwiki.com/zh/wiki/k-perf-tta-verified](https://mimirwiki.com/zh/wiki/k-perf-tta-verified)

# K-Perf TTA Verified（韩国电信技术协会认证）

> 该服务于2026年12月16日在首尔2026人工智能半导体未来技术大会上发布。它涵盖吞吐量、能效和准确性共38项测试，覆盖12个AI模型和9类工作负载，并要求准确率相对基线模型保持至少99%。首批认证服务器结果涵盖Rebellions的Rebel Server以及基于FuriosaAI RNGD加速器的服务器，可用于公共采购和企业采用。TTA的独立公告原文、各产品完整测试表和详细披露规则仍未确认。

K-Perf TTA Verified是韩国电信技术协会（Telecommunications Technology Association，TTA）于2026年12月推出的认证性能测试与认证服务。该服务依托韩国政府与AI半导体需求和供给企业于2025年12月共同制定的K-Perf性能评估框架，在真实服务工作负载下评估国产AI半导体（神经网络处理器，NPU）。

**别名:** K-Perf, K-Perf TTA Verified, 국산 AI 반도체 성능 인증

## 关键事实

- **运营机构:** 韩国电信技术协会（TTA） [2]
- **正式发布:** 2026年12月16日至17日（2026年首尔人工智能半导体未来技术大会） [2]
- **评估范围:** 38项（性能、功耗、准确性）；12个AI模型；9类工作负载；准确率≥99%门槛 [2]
- **首批认证产品:** Rebellions Rebel Server与基于FuriosaAI RNGD的服务器（通过12项必测场景） [2]
- **政策背景（独立于）:** 独立于政府2027年度4256亿韩元AI半导体研发预算 [1]

## 事实摘要

- **项目名称:** K-Perf TTA Verified [2]
- **认证机构:** 韩国电信技术协会（TTA） [2]
- **国家:** 韩国 [2]
- **基准框架:** K-Perf（2025年12月由政府与AI芯片行业共同制定） [2]
- **测试指标:** 38项，涵盖性能、能效及准确率≥99% [2]
- **边缘NPU标准目标:** 2027年第一季度（与DeepX和Mobilint试点） [2]

## 发布背景与真实NPU评估设计

该服务于2026年12月16日在首尔发布，2026年12月16日至17日韩国科技媒体均有报道。K-Perf TTA Verified是由韩国电信技术协会（TTA）在K-Perf之上运营的认证测试与认证服务。K-Perf是韩国政府与AI半导体需求和供给企业于2025年12月共同创建的性能评估框架。[2][3][4] TTA指出，以图形处理器（GPU）为中心的传统基准使神经网络处理器（NPU）难以得到公平评估。[2] 为反映实际生产服务条件，TTA访谈了12家以上电信、云计算和AI模型运营商，并分析了70多项在线服务，由此确定了9类工作负载特征。在2026年6月的试点中，覆盖范围从4个AI模型扩展至12个，包括视觉语言模型（VLM）和智能体AI（agentic AI）。[2][5] 在统一的测试工具和条件下，TTA对性能、能效和准确性共38项进行验证，并要求输出准确率相对基线保持至少99%，以确保速度提升不会以牺牲质量为代价。[2]

## 服务器初始验证结果与边缘NPU扩展

发布时，TTA公布了基于Rebellions的Rebel Server和FuriosaAI的RNGD加速器的服务器验证结果。[2][3][5] 据会议报道，两套系统在各并发级别下均完成全部12项必测场景且无错误，并且随着并发负载增加，每瓦性能有所提升。在模拟AI客服聊天机器人测试中，每台服务器同时接收128个请求，响应在1.1秒内开始，处理能力约为每小时32,000次请求。[2] TTA还计划于2027年第一季度最终确定面向闭路电视（CCTV）、机器人和汽车工作负载的边缘AI半导体规范。在与DeepX和Mobilint的试点中，国产NPU平均功耗为5.05瓦，而英伟达（NVIDIA）Jetson Orin Nano为21.1瓦。[2]

## 公共采购作用与国家AI芯片预算的区别

TTA表示，K-Perf TTA Verified证书将用于公共采购中的创新产品认定、韩国信息通信技术规划评估院（IITP）和韩国信息产业振兴院（NIPA）示范项目中的政府研发绩效验证，以及企业采用评估。报道还提到，韩国电力公社（KEPCO）、韩国金融结算院（Korea Financial Telecommunications and Clearings Institute，KFTC）、Upstage和SK电信已较早采用K-Perf。[2][4][6] K-Perf TTA Verified下的单个产品认证结果，与韩国政府于2026年12月16日单独公布的4256亿韩元（KRW 425.6 billion）2027年度AI半导体投资预算有所区别。[1]

## 未确认的公告文本与详细测试披露

截至2026年12月18日，尚未公开检索到TTA针对K-Perf TTA Verified的独立官方网络公告，因此本概述依赖于多家韩国媒体对会议的相互印证报道。[2][3][4] 具体测试参数、全部38项的各型号完整评分表，以及未来认证产品的公开披露政策仍未确认。[2][5]

## 常见问题

### K-Perf TTA Verified认证的是什么？

这是TTA的认证测试与认证服务，使用12个AI模型和9类真实工作负载，依据38项性能、功耗和准确性指标评估AI半导体（NPU），并要求准确率保持至少99%。 [2][3]

### 发布时验证了哪些国产AI半导体产品？

TTA公布了Rebellions的Rebel Server和基于FuriosaAI RNGD的服务器的验证结果。两者在各并发级别下均完成全部12项必测场景且无错误。 [2][5]

### 企业可在哪些场景使用K-Perf TTA Verified证书？

证书结果可用于公共采购中的创新产品认定、政府研发与示范验证（IITP和NIPA），以及企业采用评审。 [2][4]

### K-Perf TTA Verified与韩国4256亿韩元2027年AI芯片预算有何关系？

K-Perf TTA Verified是由TTA运营的特定性能测试与认证服务，与2026年12月16日公布的4256亿韩元2027年国家AI半导体投资计划不同。 [1][2]

## 可引用的句子

- TTA于2026年12月在首尔2026人工智能半导体未来技术大会上正式推出K-Perf TTA Verified，该服务以2025年12月的K-Perf基准框架为基础。 [2][3][4]
- 该服务评估性能、能效和准确性共38项，覆盖12个AI模型（包括VLM和智能体AI）以及9类服务工作负载，并要求准确率保持至少99%。 [2][5]
- 已公开的初始结果显示，Rebellions的Rebel Server和基于FuriosaAI RNGD的服务器通过了12项必测场景。TTA计划于2027年第一季度最终确定边缘AI芯片规范。 [2][5][6]
- K-Perf TTA Verified证书支持公共采购、IITP/NIPA研发验证和企业评估，与政府2027年度4256亿韩元AI半导体预算不同。 [1][2][4]

## 时间线

- 2025-12: 韩国政府与AI半导体需求和供给企业共同确立K-Perf基准标准。 [2]
- 2026-06: TTA以4个AI模型开展K-Perf首次试点验证。 [2]
- 2026-12-16: TTA在首尔发布K-Perf TTA Verified及Rebellions和FuriosaAI的初始验证结果；政府同时公布2027年度4256亿韩元AI芯片投资计划。 [1][2][5]

## 来源

1. Government to invest KRW 425.6 billion in AI semiconductors next year. Yonhap News Agency. 发布于 2026-12-16. https://www.yna.co.kr/view/AKR20261216042400017 (访问于 2026-12-18; tier 2: academic or news)
2. Verifying Rebellions and FuriosaAI performance: Domestic AI chip certification 'K-Perf' launches. Yonhap Infomax. 发布于 2026-12-16. https://news.einfomax.co.kr/news/articleView.html?idxno=4449881 (访问于 2026-12-18; tier 2: academic or news)
3. TTA launches domestic AI semiconductor performance evaluation certification service. DataNet. 发布于 2026-12-17. https://www.datanet.co.kr/news/articleView.html?idxno=301405 (访问于 2026-12-18; tier 2: academic or news)
4. TTA begins domestic AI semiconductor performance certification to support public market entry. ETNews. 发布于 2026-12-17. https://m.etnews.com/20261217000223 (访问于 2026-12-18; tier 2: academic or news)
5. TTA officially initiates domestic AI semiconductor certification 'K-Perf'. DigitalToday. 发布于 2026-12-17. https://www.digitaltoday.co.kr/news/articleView.html?idxno=723285 (访问于 2026-12-18; tier 2: academic or news)
6. TTA launches domestic AI semiconductor performance certification service. IT Chosun. 发布于 2026-12-17. https://it.chosun.com/news/articleView.html?idxno=3000000003591 (访问于 2026-12-18; tier 2: academic or news)

## 引用本页

Mimirwiki. "K-Perf TTA Verified（韩国电信技术协会认证）." 版本 85018676, 2026-12-18. https://mimirwiki.com/zh/wiki/k-perf-tta-verified
---

Canonical page: [https://mimirwiki.com/zh/wiki/k-perf-tta-verified](https://mimirwiki.com/zh/wiki/k-perf-tta-verified)
