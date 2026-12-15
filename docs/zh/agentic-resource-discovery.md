---
title: "智能体资源发现 (ARD)"
subtitle: "使AI客户端在调用前能够定位外部工具、技能、MCP服务器与智能体的开放式联邦发现规范"
canonical_url: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
language: zh
page_class: concept
revision_sha256: 3c34a31b8b026c98075f8193b82269e0b86755184d77b66482b9066dd2de4bad
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/zh/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/zh/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/zh/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/zh/wiki/agentic-resource-discovery](https://mimirwiki.com/zh/wiki/agentic-resource-discovery)

# 智能体资源发现 (ARD)

> ARD于2026年8月26日作为v0.91提案发布(由来自Google和Hugging Face的贡献者与R.V. Guha共同撰写)，通过/.well-known/ard.json清单和POST /search查询与AI Catalog(/.well-known/ai-catalog.json)配合使用。2026年12月14日，Google Developers Blog重点介绍了跨SAP Agent Gateway、AWS、Microsoft与GitHub、Cisco、Snowflake、Hugging Face及Google的生态协作，以及与MIT Media Lab和Cisco Outshift开展的密码学信任联合研究。

智能体资源发现 (ARD) 是一项开放式发现规范，允许AI客户端在调用外部智能体、MCP服务器、技能、插件和API等能力之前，向联邦发现服务发起查询。ARD严格处于执行前阶段，并构建在机器可读的AI Catalog清单之上。

**别名:** ARD, Agentic Resource Discovery, Agent Resource Discovery

## 关键事实

- **规范版本:** v0.91 提案 (2026年8月26日) (截至 2026-12-15) [3]
- **Well-Known 清单:** /.well-known/ard.json 与 /.well-known/ai-catalog.json [1]
- **索引资源类型:** 智能体插件、技能、MCP服务器、A2A智能体 [1]
- **IETF 草案状态:** 个人互联网草案 (2026年10月30日；非RFC) (截至 2026-12-15) [6]
- **生态协作:** SAP、AWS、Microsoft/GitHub、Cisco、Snowflake、HF、Google (截至 2026-12-15) [1]

## 事实摘要

- **规范名称:** 智能体资源发现 (ARD) [2]
- **缩写:** ARD [2]
- **提案版本:** v0.91 (日期为2026年8月26日) [3]
- **v0.91 作者:** Junjie Bu (Google)、R.V. Guha、Shaun Smith (HF) [3]
- **配套层级:** AI Catalog (ai-catalog.io) [4]
- **描述格式:** JSON-LD 节点与命名空间 [3]
- **IETF 提交文档:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **范围边界:** 仅限调用前发现 (非运行时环境) [2]

## 智能体资源发现的用途及与AI Catalog的关系

智能体资源发现 (ARD) 定义了AI客户端在执行任何操作之前，如何向发现服务('finder')询问特定任务存在哪些外部能力。[2][3] ARD明确不是执行运行时，也不会替代MCP、A2A或Agent Skills等协议；一旦客户端定位到匹配条目，便会使用该资源自身的原生协议和访问控制对其进行调用。[1][2]

ARD运行在配套的AI Catalog规范之上：发布方在`/.well-known/ai-catalog.json`暴露机器可读的资源清单，而ARD则使用JSON-LD描述来定义可搜索清单(`/.well-known/ard.json`)、运行时`POST /search`查询以及跨多个独立finder的联邦转介。[1][3][4][5]

## 智能体资源发现索引的资源类型

根据Google Developers Blog于2026年12月14日发布的概览，AI Catalog与ARD finder目前索引四大主要资源类别，使客户端能够仅按需渐进式加载工作流所需的工具或智能体。[1]

| 资源类型 | 打包方式 / 描述符 | ARD 如何解析 | 来源 |
| --- | --- | --- | --- |
| 智能体插件 | 包含可选`skills/`和`mcp.json`的`plugin.json`清单 | 为加载前的包发现提供索引 | [1] |
| 智能体技能 | `SKILL.md`指令及多文件包 | 通过`representativeQueries`进行排序以实现渐进式披露 | [1] |
| MCP 客户端与服务器 | MCP Server Card | `POST /search`解析远程传输端点与协议版本 | [1] |
| A2A 智能体 | Agent Card、`urn:air:<publisher>:...`、签名信任清单 | 将对等智能体能力绑定至可验证的发布方身份 | [1] |

## 智能体资源发现的生态协作与IETF草案状态

2026年12月14日，Google Developers Blog报道了围绕开放智能体发现的生态协作，参与方包括SAP(已将AI Catalog和ARD集成至正式发布的SAP Agent Gateway)、AWS、Microsoft与GitHub、Cisco、Snowflake、Hugging Face及Google，同时ARD工作组也列出了参考实现。[1][7] 该文章还重点介绍了MIT Media Lab (Project NANDA)、Cisco Outshift (AGNTCY) 与Google就利用密码学信任连接企业目录与独立构建者的联合研究。[1]

与此同时，一份个人IETF互联网草案`draft-jimenez-dawn-ard-initial-contact-00`(由Jaime Jimenez、Junjie Bu和Jari Arkko撰写，最近更新于2026年10月30日)记录了ARD的初始联系机制。[6] IETF Datatracker指出，这是一份个人提交文档，没有既定的RFC流向，未获得IETF背书，在IETF标准流程中也不具备正式地位。[6]

## 智能体资源发现的标准化与采用限制

截至2026年12月15日，ARD v0.91仍处于规范提案阶段，配套的IETF文档也属于个人互联网草案，而非已采纳的工作组标准或最终RFC。[3][6]

跨厂商的实际互操作性、AWS、Microsoft/GitHub、Cisco、Snowflake及其他所列平台上的生产环境采用率，以及各厂商实现所支持的确切功能范围，均需要按厂商逐一进行独立验证。[1][7]

## 常见问题

### 智能体资源发现 (ARD) 会替代MCP或A2A吗？

不会。ARD严格位于调用之前，用于帮助AI客户端查找外部资源。一旦发现目标，MCP服务器、A2A智能体、技能或API将通过各自原生的协议和访问控制进行调用。 [1][2]

### ARD与AI Catalog如何协同工作？

AI Catalog定义了发布方如何在/.well-known/ai-catalog.json列出资源，而ARD在此基础上定义了/.well-known/ard.json清单、POST /search运行时查询以及跨finder的联邦转介。 [1][4][5]

### ARD是正式的IETF RFC标准吗？

不是。截至2026年12月15日，draft-jimenez-dawn-ard-initial-contact-00(2026年10月30日更新)是一份没有RFC流向或IETF正式背书的个人互联网草案，且ARD规范v0.91仍为提案。 [3][6]

### 2026年12月有哪些平台被提及在围绕ARD进行协作？

2026年12月14日的Google Developers Blog列举了SAP Agent Gateway(正式可用)、AWS、Microsoft与GitHub、Cisco、Snowflake、Hugging Face及Google，以及与MIT Media Lab和Cisco Outshift的联合研究。 [1]

## 可引用的句子

- 智能体资源发现 (ARD) 是一项开放的调用前发现规范(v0.91提案，2026年8月26日)，使用JSON-LD帮助AI客户端定位外部工具、技能、MCP服务器与智能体。 [2][3]
- ARD通过定义/.well-known/ard.json清单、POST /search查询以及跨独立finder的联邦转介，构建在AI Catalog(/.well-known/ai-catalog.json)之上。 [1][4][5]
- 2026年12月14日，Google Developers Blog报道了围绕开放智能体发现的协作，涉及SAP Agent Gateway(正式可用)、AWS、Microsoft与GitHub、Cisco、Snowflake、Hugging Face和Google。 [1]
- MIT Media Lab (Project NANDA)、Cisco Outshift (AGNTCY) 和Google的联合研究探索利用密码学信任连接企业目录与独立构建者。 [1]
- IETF文档draft-jimenez-dawn-ard-initial-contact-00(2026年10月30日更新)是一份没有IETF正式背书或RFC地位的个人互联网草案。 [6]

## 时间线

- 2026-08-26: ARD规范提案v0.91发布，以JSON-LD和命名空间重新阐述了联邦发现描述层。 [3]
- 2026-10-30: 关于ARD初始联系的个人IETF互联网草案draft-jimenez-dawn-ard-initial-contact-00在IETF Datatracker上更新。 [6]
- 2026-12-14: Google Developers Blog详细介绍了ARD与AI Catalog在SAP Agent Gateway中的集成、更广泛的平台协作，以及与MIT Media Lab和Cisco Outshift开展的信任联合研究。 [1]

## 来源

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. 发布于 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (访问于 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (访问于 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. 发布于 2026-08-26. https://agenticresourcediscovery.org/spec/ (访问于 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (访问于 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (访问于 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. 发布于 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (访问于 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (访问于 2026-12-15; tier 3: official site)

## 引用本页

Mimirwiki. "智能体资源发现 (ARD)." 版本 3c34a31b, 2026-12-15. https://mimirwiki.com/zh/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/zh/wiki/agentic-resource-discovery](https://mimirwiki.com/zh/wiki/agentic-resource-discovery)
