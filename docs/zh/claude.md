---
title: "Claude"
subtitle: "由Anthropic, PBC开发的AI助手与大语言模型系列"
canonical_url: https://mimirwiki.com/zh/wiki/claude
language: zh
page_class: entity
revision_sha256: 8f0e702b8e2464c274106ccf4e7c76ead7d0b7ea49294bede24d8c1c916ef1f6
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 21
alternates:
  md: https://mimirwiki.com/zh/wiki/claude.md
  txt: https://mimirwiki.com/zh/wiki/claude.txt
  json: https://mimirwiki.com/zh/wiki/claude.json
  jsonld: https://mimirwiki.com/zh/wiki/claude.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude
  ko: https://mimirwiki.com/ko/wiki/claude
  ja: https://mimirwiki.com/ja/wiki/claude
  es: https://mimirwiki.com/es/wiki/claude
  de: https://mimirwiki.com/de/wiki/claude
  fr: https://mimirwiki.com/fr/wiki/claude
  pt: https://mimirwiki.com/pt/wiki/claude
  ru: https://mimirwiki.com/ru/wiki/claude
  it: https://mimirwiki.com/it/wiki/claude
  hi: https://mimirwiki.com/hi/wiki/claude
  ar: https://mimirwiki.com/ar/wiki/claude
---

> Canonical page: [https://mimirwiki.com/zh/wiki/claude](https://mimirwiki.com/zh/wiki/claude)

# Claude

> Claude是Anthropic旗舰级大语言模型与助手应用系列，于2023年3月推出，基于Constitutional AI训练。其产品线包括Haiku、Sonnet、Opus、Fable 5.2与Mythos 5.2，可通过claude.ai、Claude Code、Anthropic API、Amazon Bedrock及Google Cloud Vertex AI访问。Anthropic还于2024年11月创建了Model Context Protocol（MCP）。2026年12月8日，Anthropic更新了使用政策（Usage Policy），并在Opus 5.5、Fable 5.2和Mythos 5.2上部署了密码分析网络安全防护措施，禁止利用模型开发破解常用加密算法的新方法。

Claude是由Anthropic, PBC开发的大语言模型与AI助手产品系列，于2023年3月首次发布，采用Constitutional AI方法训练。该系列通过claude.ai、移动应用、Claude Code及云端API提供服务，配备主动安全防护措施，覆盖个人消费、编程与企业级工作流。

**别名:** Claude AI, Claude.ai, Claude Platform

## 关键事实

- **开发商:** Anthropic, PBC（美国加利福尼亚州旧金山） [1]
- **首次公开发布:** 2023-03-14 [3]
- **最新模型:** Claude Fable 5.2、Opus 5.5、Sonnet 5.5与Haiku 5.5 (截至 2026-11-23) [4]
- **上下文窗口:** 全部四款最新模型均为100万token（最大输出128K token） (截至 2026-11-23) [4]
- **个人订阅方案:** Free（$0）、Pro（按年计费每月$17或按月$20）、Max（每月$100）、Ultra（每月$200） (截至 2026-11-23) [6]

## 事实摘要

- **开发商:** Anthropic, PBC（特拉华州公益公司） [1]
- **首次公开发布:** 2023-03-14（Claude与Claude Instant） [3]
- **模型系列:** Haiku、Sonnet、Opus、Fable、Mythos (截至 2026-11-23) [4]
- **最新模型:** Claude Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5 (截至 2026-11-23) [4]
- **上下文窗口与最大输出:** 1,000,000输入token；128,000输出token（最新模型） (截至 2026-11-23) [4]
- **知识与训练数据截止日期:** 2026年6月（Fable 5.2、Opus 5.5、Sonnet 5.5、Haiku 5.5） (截至 2026-11-23) [4]
- **API基础token定价:** 每百万输入/输出token从$0.10/$0.50（Haiku 5.5）至$8/$40（Fable 5.2） (截至 2026-11-23) [5]
- **平台与客户端:** Web、桌面端、iOS、Android、Claude Code与Claude Platform API (截至 2026-11-23) [6]
- **云平台:** Amazon Bedrock、Claude Platform on AWS、Google Cloud、Microsoft Foundry (截至 2026-11-23) [4]
- **对齐方法:** Constitutional AI（监督式自我修订与RLAIF） [2]
- **集成协议:** Model Context Protocol（MCP），2024-11-25开源 [11]
- **支持地区:** 185个列明国家与地区及其属地（政策生效日期2026-11-12） (截至 2026-11-23) [14]

## Claude概述、发布历程与产品阵容

Claude由[Anthropic](https://mimirwiki.com/zh/wiki/anthropic), PBC开发，该公司是一家注册于特拉华州的公益公司，主要行政办公地址位于美国加利福尼亚州旧金山548 Market Street, PMB 90375, San Francisco, California 94104。[1] 根据2026年11月17日向[SEC EDGAR](https://mimirwiki.com/zh/wiki/sec-edgar)提交的Form S-1第3号修订文件，Anthropic由联合创始人Dario Amodei（首席执行官）和Daniela Amodei（总裁）领导。[1] 在与Notion、Quora（通过Poe）、DuckDuckGo（用于DuckAssist）以及Juni Learning、Robin AI和AssemblyAI等早期合作伙伴完成封闭Alpha测试后，Anthropic于2023年3月14日正式公开发布Claude。[3]

在2023年3月发布时，Claude通过聊天界面和开发者控制台API提供两个版本：Claude以及更轻量、成本更低的Claude Instant。[3] Anthropic表示，初始版本可处理摘要、搜索、协作写作、问答和编程等任务。[3]

截至2026-11-23，Anthropic的产品概览列出了围绕Claude模型构建的完整产品套件，包括Web、桌面端、iOS和Android上的Claude聊天应用、Claude Code、Claude Cowork、Claude Duet（开放候补名单的研究预览版）、Claude Platform、Claude Tag，以及面向专业领域的Claude Security和Claude Science。[6][7] Claude各应用已记录的功能包括Artifacts、Design、Docs、Slides、Data、Sheets and Whiteboards（测试版）、Connectors、Plugins、Skills、Extensions、Voice mode、Web search、Research、任务调度、Claude in Chrome、Claude for Google Workspace和Claude for Microsoft 365。[6][7] 2026年9月，Anthropic开始将Claude Cowork与Claude.ai合并为单一应用程序，使用户能够在同一对话中自由切换聊天问答与多步骤桌面任务。[1]

## Claude模型阵容与技术规格

Anthropic在Models API（`GET /v1/models`）的`line`字段中将Claude模型划分为五个模型系列：`haiku`、`sonnet`、`opus`、`fable`和`mythos`。[4] 截至2026-11-23，Claude Platform Docs列出了当前阵容中的四款模型：Claude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5和Claude Haiku 5.5。[4] 这四款模型均支持文本和图像输入、文本输出，以及多语言处理、视觉理解、工具调用和自适应思考。[4]

| 模型 | Claude API ID | 上下文窗口 | 最大输出 | 思考模式与默认强度 | 知识截止日期 | 最早退役日期 |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | `claude-fable-5-2` | 1M token | 128K token | 自适应（始终开启），高 | 2026年6月 | 2027年11月9日 |
| Claude Opus 5.5 | `claude-opus-5-5` | 1M token | 128K token | 自适应（始终开启），中 | 2026年6月 | 2027年9月22日 |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | 1M token | 128K token | 自适应，高 | 2026年6月 | 2027年9月28日 |
| Claude Haiku 5.5 | `claude-haiku-5-5` | 1M token | 128K token | 自适应，中 | 2026年6月 | 2027年10月7日 |

在Claude Platform Docs中，Anthropic将Claude Fable 5.2定位为高难度推理和长周期智能体任务，将Claude Opus 5.5定位为通用工作负载以及长时间运行的智能体编程与知识工作，将Claude Sonnet 5.5定位为兼顾速度与能力，将Claude Haiku 5.5定位为分类、提取和路由等高吞吐、低延迟敏感型任务。[4] 四款模型的可靠知识截止日期与训练数据截止日期均标注为2026年6月。[4]

截至2026-11-23，Claude Platform Docs还与当前四款模型并列列出了其他及早期模型：Claude Mythos 5.2、Claude Fable 5.1和5、Claude Mythos 5.1和5、Claude Opus 5、4.8、4.7、4.6、4.5、4.1和4、Claude Sonnet 5、4.6、4.5和4，以及Claude Haiku 4.5。[4] 包括Claude Opus 4.5、Claude Sonnet 4.5、Claude Sonnet 4和Claude Haiku 4.5在内的早期模型具备200,000 token上下文窗口和64,000 token最大输出，而Claude Opus 4.1和Claude Opus 4具备200,000 token上下文窗口和32,000 token最大输出。[4]

开发者可通过`GET /v1/models`端点以编程方式查询模型规格，该端点支持按生命周期阶段（`active`、`deprecated`或`retired`）筛选，并返回`max_input_tokens`、`max_tokens`、`line`以及`capabilities`对象（涵盖`thinking.types.disabled`、`thinking.types.between_tools`、`server_tools`即网络搜索与代码执行，以及编程式工具调用等设置）。[4] Anthropic的Form S-1/A-3还定义了Claude的多项能力，包括计算机操作（通过点击、输入和导航应用程序来观察并与图形用户界面交互）以及交错思考（在单次响应的连续工具调用之间插入独立的推理步骤）。[1]

## Claude Platform API定价与开发者功能

Claude Platform上的Claude API用量按每百万token（MTok）以美元计费，涵盖基础输入、基础输出、提示词缓存和批处理费率。[5] 截至2026-11-23，Claude Platform Docs公布了当前四款模型的以下费率。[5]

| 模型 | 基础输入 | 基础输出 | 缓存写入（5分钟 / 1小时） | 缓存命中 | 批处理输入 / 输出 |
| --- | --- | --- | --- | --- | --- |
| Claude Fable 5.2 | $8 / MTok | $40 / MTok | $10 / $16 per MTok | $0.20 / MTok | $4 / $20 per MTok |
| Claude Opus 5.5 | $4 / MTok | $20 / MTok | $5 / $8 per MTok | $0.20 / MTok | $2 / $10 per MTok |
| Claude Sonnet 5.5 | $2 / MTok | $10 / MTok | $2.50 / $4 per MTok | $0.10 / MTok | $1 / $5 per MTok |
| Claude Haiku 5.5（100K token及以下提示词） | $0.10 / MTok | $0.50 / MTok | $0.125 / $0.20 per MTok | $0.01 / MTok | $0.05 / $0.25 per MTok |
| Claude Haiku 5.5（超过100K token提示词） | $0.50 / MTok | $2.50 / MTok | $0.625 / $1 per MTok | $0.05 / MTok | $0.25 / $1.25 per MTok |

提示词缓存对基础输入价格应用固定倍率：5分钟缓存写入为1.25倍，1小时缓存写入为2倍；缓存读取倍率在Fable 5.2、Mythos 5.2、Fable 5.1和Mythos 5.1上为0.025倍，在Opus 5.5和Sonnet 5.5上为0.05倍，在所有其他模型上为0.1倍。[5] Batch API为异步请求的输入和输出token提供50%折扣。[5] Fast mode在受支持的模型上以双倍标准价格（Fable 5.2和Mythos 5.2为$16/$80 per MTok，Opus 5.5为$8/$40 per MTok，Opus 5和Opus 4.8为$10/$50 per MTok）提供高达2.5倍的每秒输出token速率，且不可与Batch API叠加使用。[5]

对于Claude 4.6及更高模型，通过`inference_geo: "us"`参数选择仅限美国境内推理时，第一方API、Claude Platform on AWS、Anthropic托管的Google Cloud部署以及Microsoft Foundry中的Azure US Data Zone Standard部署的所有token计费类别均适用1.1倍倍率。[5] Anthropic文档指出，Claude 4.7及更高模型（以及Claude Mythos Preview）使用新版分词器，与Claude Sonnet 4.6及更早模型相比，相同文本生成的token数量约多出30%。[5] 在2026-11-23列出的其他模型中，每MTok基础输入与输出价格分别为：Claude Mythos 5.2为$8/$40，Fable 5.1、Fable 5、Mythos 5.1和Mythos 5为$10/$50，Opus 5至Opus 4.5为$5/$25，Opus 4.1和Opus 4为$15/$75，Sonnet 5为$2/$10，Sonnet 4.6至Sonnet 4为$3/$15，Haiku 4.5为$1/$5。[5]

除token费率外，截至2026-11-23，`claude.com/pricing`还列出了三项Claude Platform功能的单独收费：Managed Agents按每活跃运行会话小时$0.08收费（另计标准token费率），Web search按每1,000次搜索$10收费（不含token用量），沙盒Python代码执行为每个组织每天免费50小时，超出部分按每容器每小时$0.05收费。[6]

截至2026-11-23，Claude API在组织级别执行消费上限和速率限制，指标包括每分钟请求数（RPM）、每分钟输入token数（ITPM）和每分钟输出token数（OTPM），超限时返回HTTP 429响应。[12] 标准用量层级的月度消费上限为：Start为$500 USD，Build为$1,000 USD，Scale为$200,000 USD，新账户可能从Evaluation层级起步；默认ITPM限制仅计算未缓存的`input_tokens`和`cache_creation_input_tokens`而不计入`cache_read_input_tokens`，Managed Agents对创建端点施加300 RPM限制，对读取端点施加1,200 RPM限制。[12] 截至2026-11-23，Anthropic公布了用于防火墙白名单的固定入站IP段`160.79.104.0/23`、`153.61.224.0/22`及IPv6段`2607:6bc0::/48`，以及用于MCP工具调用、网络搜索和网页抓取等出站请求的IPv4段`160.79.104.0/21`和`153.61.208.0/20`。[13]

## Claude个人、团队、企业与教育方案

Claude通过`claude.com/pricing`公布的订阅方案面向个人用户、团队、大型机构和高校提供服务。[6] 截至2026-11-23，定价页面列出了四个个人层级（Free、Pro、Max和Ultra）、包含Standard和Premium席位的Team层级、提供自助购买与销售协助选项的Enterprise层级，以及面向全校的Education方案。[6]

| 方案 | 标示价格（USD） | 计费方式 | 已记录额度与功能 |
| --- | --- | --- | --- |
| Free | $0 | 免费 | 有限的5小时和每周用量；Sonnet和Haiku模型；Web、桌面、iOS和Android聊天；Artifacts、Design、Slides、Docs、网络搜索、代码执行、Voice mode、最多5个Projects |
| Pro | 年付每月$17（预付$200）或月付$20 | 按月或按年 | 1倍基准5小时和每周用量；新增Opus访问权限、通过用量额度使用Fable、Claude Code、Claude Science、Claude Data、Sheets and Whiteboards（测试版）、Research、任务调度、Claude in Chrome、Microsoft 365与Outlook |
| Max | 每月$100 | 按月 | Pro方案5倍的5小时和每周用量；Fable最高可用每周限额的50%；每月$100 API额度；新功能抢先体验及高流量时段优先访问 |
| Ultra | 每月$200 | 按月 | 已验证账户无5小时限制；Pro方案10倍的每周用量；Fable最高可用每周限额的50%；每月$200 API额度；新功能抢先体验及高流量时段优先访问 |
| Team | Standard：年付每席位每月$20（月付$25）；Premium：年付每席位每月$100（月付$125） | 按月或按年（2至150席位） | 支持混配席位；Premium提供Standard 5倍用量及最高占每周限额50%的Fable；新增Claude Cowork、Claude Tag、Enterprise search、项目共享、SSO、域名验证、集中计费、用量分析、每月最高$500共享API额度 |
| Enterprise | 每席位每月$20基础费 + 按API费率计收用量 | 按年（最低20席位） | 新增组织与用户消费上限、基于角色的访问控制、SCIM、审计日志、Compliance API、自定义数据保留、域名接管、网络级访问控制、IP白名单、HIPAA就绪方案、推理钩子、Claude Security（测试版） |

在个人方案（Free、Pro、Max和Ultra）中，Anthropic将模型训练设为可选择退出（opt-out），而在Team和Enterprise方案中，客户内容默认排除在模型训练之外。[6] 所有层级均标明根据模型不同提供最高100万token上下文窗口，用量上限取决于所选模型、对话长度和文件大小。[6]

销售协助型Enterprise方案增加了自助Enterprise未包含的选项，包括AWS Marketplace采购渠道、咨询服务、承诺消费阶梯激励、试用、达到消费门槛后的客户成功支持以及账期发票结算。[6] Anthropic还为高校提供覆盖学生与教职工的优惠Education方案，包含学术研究与学习模式及专用API额度，价格未公开列示。[6]

根据2026年11月12日生效的Anthropic支持地区政策（Supported Regions Policy），Claude应用（Claude.ai、Claude Code和Cowork）、Claude API以及通过云平台和授权经销商提供的Claude模型仅在185个列明国家和地区及其属地与托管地提供服务。[14] 该政策排除了物理位于未列明地区的个人，以及在未列明地区注册成立、设立总部或由其控股或控制的实体的访问。[14]

## Claude Code、Claude Cowork与云平台可用性

Claude Code是Anthropic的智能体编程工具，于2025年2月首次作为研究预览版提供。[1][8] 根据Anthropic的Form S-1/A-3和官方GitHub仓库（`anthropics/claude-code`），Claude Code运行在终端、IDE中或通过GitHub上的`@claude`提及运行，能够在持久化本地或沙盒云执行环境中通过自然语言命令检查代码库、规划、编写、测试和调试代码并管理Git工作流。[1][8] Anthropic的Form S-1/A-3提到，NASA工程师曾使用Claude Code为火星漫游车Perseverance规划和编写导航指令。[1]

截至2026-11-23，GitHub上的公开仓库`anthropics/claude-code`已获得156.8k星标、25.1k分支和1,110次提交。[8] 截至2026-11-23，仓库README列出的安装方式包括macOS和Linux上的Shell脚本（`curl -fsSL https://claude.ai/install.sh | bash`）和Homebrew cask（`brew install --cask claude-code`），以及Windows上的PowerShell脚本（`irm https://claude.ai/install.ps1 | iex`）和WinGet（`winget install Anthropic.ClaudeCode`），而通过npm（`@anthropic-ai/claude-code`）安装已标记为弃用。[8] 为将该智能体架构延伸至桌面知识工作，Anthropic于2026年1月发布了研究预览版Claude Cowork，用于读取文件、操作应用程序并在用户桌面上执行多步骤工作流，并于2026年9月开始将Claude Cowork与Claude.ai进行合并。[1]

除Anthropic第一方API外，Claude模型还通过主要云平台分发。[4][5] 在Amazon Web Services上，Claude模型可通过Amazon Bedrock（列出Claude Fable 5.2、Opus 5.5、Sonnet 5.5和Haiku 5.5等当前版本，并与支持最长连续运行8小时的自主智能体服务Amazon Bedrock AgentCore集成）以及Claude Platform on AWS获取。[4][5][9] 在Google Cloud上，Claude模型通过Gemini Enterprise Agent Platform上的Model Garden提供Google托管和Anthropic托管两种部署方式，截至2026-11-23覆盖Fable 5至5.2、Opus 4.5至5.5、Sonnet 4.5至5.5以及Haiku 4.5和5.5。[4][5][10] Claude模型还可通过Microsoft Foundry在Azure上使用。[4][5]

截至2026-11-23，云端计费模式因渠道而异。[5] 在合作伙伴运营的平台（Amazon Bedrock和Google Cloud上由Google托管的Claude Models）上，云服务商直接向客户开票，且Claude 4.5及更高模型的区域或多区域端点较全局端点加收10%溢价。[5] 在Anthropic运营的市场平台（通过AWS Marketplace提供的Claude Platform on AWS，以及通过Azure Marketplace提供的Microsoft Foundry中的Claude）上，Anthropic按标准美元费率计价token用量，按每CCU $0.01 USD折算为Claude Consumption Units（CCU），按小时上报CCU并按月后付结算。[5]

Anthropic还发布了面向Claude 5代模型的智能体测试框架（agent harness，即在模型外围提供工具、提示词和审查步骤的软件层）工程指南。[19][20] 在2026年7月24日的工程博客中，Anthropic报告称，针对Claude Opus 5和Claude Fable 5等模型移除了Claude Code超过80%的系统提示词后，内部编程评估未出现可测量的性能损失，开发范式正从固定规则转向基于上下文的判断与通过技能进行的渐进式披露。[19][20] 在2026年12月8日的实践指南中，Anthropic使用Claude Opus 5.5在44张工单的模拟技术支持基准上评估了框架反模式：增加审查模型检查每次工具调用使每张工单平均成本上升约89%且未提高准确率；增加在退款或升级后要求重新查询的验证流程使成本上升约23%且无准确率收益；强制委托专业子智能体使成本上升约55%；过小的6,000 token班次预算仅解决了41%（90张中的37张）的班次后期工单，而在40,000 token预算下解决率达100%（90张中的90张）。[19] Anthropic指出上述数据特定于其基准测试环境，并推出了`/doctor prompt-audit`、`/claude-api prompt-audit`和`/claude-api harness-audit`命令用于检查提示词和框架。[19]

## Constitutional AI、MCP与网络安全防护

Claude模型采用Constitutional AI方法进行对齐，该方法由Anthropic的Yuntao Bai及50位共同作者于2022年12月15日在arXiv论文《Constitutional AI: Harmlessness from AI Feedback》中提出。[2][9] 该方法通过一份书面规则或原则清单提供人类监督，训练分为两个阶段。[2] 在监督学习阶段，初始模型生成输出，依据书面原则对其进行批评和修订，并在修订后的响应上进行微调。[2] 在被称为基于AI反馈的强化学习（RLAIF）的强化学习阶段，AI模型评估成对的采样响应以构建偏好数据集，基于该数据集训练偏好模型，并将该偏好模型作为强化学习的奖励信号。[2] 两个阶段均可使用思维链（chain-of-thought）推理，使助手在面对有害请求时能够解释其拒绝理由。[2]

在Anthropic于2026年11月17日提交的Form S-1/A-3中，Constitutional AI被定义为依据一套称为Claude宪章（Claude's constitution）的书面原则来训练模型，该宪章围绕四项优先事项构建：广泛安全、广泛合乎伦理、遵守Anthropic准则以及真正有用。[1] 通过这一流程，模型依据可审计的书面原则对自身响应进行评估、批评和修订。[1]

Claude还通过[Model Context Protocol](https://mimirwiki.com/zh/wiki/model-context-protocol)（MCP）连接外部工具与数据系统。MCP是由Anthropic的David Soria Parra和Justin Spahr-Summers创建、并于2024年11月25日开源的开放标准。[11] MCP定义了一种客户端-服务器架构，数据源通过MCP服务器暴露访问能力，AI应用作为MCP客户端维持双向连接。[11] 发布时，Anthropic公开了MCP规范与SDK，为所有Claude.ai方案的Claude Desktop应用添加了本地MCP服务器支持，并发布了面向Google Drive、Slack、GitHub、Git、Postgres和Puppeteer等系统的开源预构建MCP服务器。[11] Anthropic的发布公告列举了Block和Apollo作为早期集成MCP的企业，以及Zed、Replit、Codeium和Sourcegraph等合作开发工具公司。[11]

2026年12月8日，Anthropic更新了使用政策（Acceptable Use Policy）并部署了扩展网络安全防护，禁止使用Claude开发破解常用加密算法的新方法或改进方法，或求解其安全性所依赖的底层数学问题。[15][16] 该防护措施已在Claude Opus 5.5、Fable 5.2和Mythos 5.2上面向所有客户（包括Cyber Verification Program参与者）上线，Anthropic估计受影响的Opus会话不足0.006%。[15] 此次更新紧随2026年12月2日美国ONCD、NSA和CISA就前沿模型密码学能力发布的联合政府声明，以及2026年12月5日Anthropic与OpenAI发布的联合声明（该声明披露了在未发布模型测试中发现的数学弱点，但不影响NIST后量子密码标准）。[17][18] Anthropic表示，这些控制措施无意阻止标准加密实现或密码代码中的漏洞修复，但部分存在交叉的数论或复杂性研究可能会触发误报。[15] BBC News在2026年12月9日的独立报道中援引了Anthropic首席架构师Sam McCandlish的观点，强调安全防护需与不断提升的密码学能力保持同步。[21]

## 常见问题

### 截至2026-11-23，最新的Claude模型有哪些？

截至2026-11-23，Claude Platform Docs列出了当前阵容中的四款模型：Claude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5和Claude Haiku 5.5。这四款模型均支持100万token上下文窗口、最高128,000输出token、自适应思考、视觉、工具调用以及2026年6月的知识截止日期。 [4]

### Claude订阅方案的费用是多少？

截至2026-11-23，Claude提供四个个人层级：Free（$0）、Pro（年付$200折合每月$17，或按月支付$20）、Max（每月$100）和Ultra（每月$200）。面向2至150个席位的Team方案中，Standard席位按年计费每席位每月$20（按月$25），Premium席位按年计费每席位每月$100（按月$125）；Enterprise方案按年计费每席位每月$20起（最低20席位），另按API费率计收用量费用。 [6]

### Claude API的token价格是多少？

截至2026-11-23，Claude API每百万输入与输出token的基础价格为：Claude Fable 5.2为$8和$40，Claude Opus 5.5为$4和$20，Claude Sonnet 5.5为$2和$10。Claude Haiku 5.5针对100,000 token及以下提示词的定价为输入$0.10、输出$0.50，超过100,000 token的提示词为输入$0.50、输出$2.50。Batch API对输入和输出token费率均提供50%折扣。 [5]

### 什么是Claude Code？哪些方案包含该功能？

Claude Code是Anthropic于2025年2月作为研究预览版发布的智能体编程工具，可在终端、IDE中或通过GitHub上的@claude提及运行，用于规划、编写、测试、调试代码以及管理Git工作流。截至2026-11-23，Claude Code包含在Pro、Max、Ultra、Team和Enterprise方案中，不包含在Free方案中。 [1][6][8]

### 哪些云平台提供Claude模型？

截至2026-11-23，Claude模型在Amazon Web Services上通过Amazon Bedrock和Claude Platform on AWS提供，在Google Cloud上通过Gemini Enterprise Agent Platform上的Model Garden（支持Google托管和Anthropic托管部署）提供，在Azure上通过Microsoft Foundry提供。在Amazon Bedrock和Google托管的Google Cloud部署中，Claude 4.5及更高模型的区域或多区域端点较全局端点加收10%溢价。 [4][5][9][10]

### Constitutional AI和Model Context Protocol与Claude有何关系？

Constitutional AI由Anthropic研究人员于2022年12月提出，通过监督学习和基于AI反馈的强化学习（RLAIF），训练Claude模型依据书面原则对自身输出进行评估、批评和修订。Model Context Protocol（MCP）由Anthropic于2024年11月25日开源，是一项开放的客户端-服务器标准，用于将包括Claude Desktop在内的Claude应用连接到外部数据源和工具。 [1][2][11]

### Claude在2026年12月推出的密码分析安全防护是什么？

2026年12月8日，Anthropic更新了使用政策，并在Claude Opus 5.5、Fable 5.2和Mythos 5.2上启用了网络安全防护，禁止使用Claude开发破解常用加密算法的新方法或改进方法。标准的加密实现和漏洞修复仍被允许。 [15][16]

## 可引用的句子

- Anthropic, PBC于2023年3月14日通过聊天界面和开发者API正式公开发布Claude与Claude Instant。 [3]
- 截至2026-11-23，最新Claude模型阵容包括Claude Fable 5.2、Claude Opus 5.5、Claude Sonnet 5.5和Claude Haiku 5.5，均提供100万token上下文窗口和最高128,000输出token。 [4]
- 截至2026-11-23，标准Claude API每百万输入与输出token定价为：Fable 5.2为$8和$40，Opus 5.5为$4和$20，Sonnet 5.5为$2和$10，Haiku 5.5（100,000 token及以下提示词）为$0.10和$0.50。 [5]
- 截至2026-11-23，Claude个人订阅方案价格为Free（$0）、Pro（按年计费每月$17，按月$20）、Max（每月$100）和Ultra（每月$200）。 [6]
- Anthropic分别于2025年2月以研究预览版发布Claude Code，于2026年1月以研究预览版发布Claude Cowork。 [1]
- 截至2026-11-23，Claude模型已在Amazon Bedrock、Claude Platform on AWS、Google Cloud和Microsoft Foundry上线。 [4][5][9][10]
- Anthropic研究人员于2022年12月15日向arXiv提交了Constitutional AI论文，阐述监督式自我修订和基于AI反馈的强化学习（RLAIF）。 [2]
- Anthropic于2024年11月25日开源了Model Context Protocol（MCP）规范、SDK及Claude Desktop本地服务器支持。 [11]
- 2026年12月8日，Anthropic更新了使用政策并在Claude Opus 5.5、Fable 5.2和Mythos 5.2上部署密码分析安全防护，以阻止破解常用加密算法的新方法，预计受影响的Opus会话不足0.006%。 [15][16]
- 2026年12月8日，Anthropic在基于Claude Opus 5.5的44张工单模拟技术支持基准测试中报告，对每次工具调用进行审查会使每张工单的平均成本增加约89%，且未提升准确率。 [19]

## 时间线

- 2022-12-15: Anthropic的Yuntao Bai与50位共同作者向arXiv提交论文《Constitutional AI: Harmlessness from AI Feedback》。 [2]
- 2023-03-14: 在与早期合作伙伴完成封闭Alpha测试后，Anthropic通过聊天界面和开发者API正式公开发布Claude与Claude Instant。 [3]
- 2024-11-25: Anthropic开源Model Context Protocol（MCP），发布规范、SDK、预构建服务器以及Claude Desktop本地MCP支持。 [11]
- 2025-02: Anthropic以研究预览版发布编程智能体Claude Code。 [1]
- 2026-01: Anthropic以研究预览版发布面向多步骤桌面工作流的Claude Cowork。 [1]
- 2026-09: Anthropic开始将Claude Cowork和Claude.ai合并为统一应用程序。 [1]
- 2026-11-17: Anthropic, PBC向美国证券交易委员会（SEC）提交Form S-1注册声明第3号修订文件。 [1]
- 2026-12-05: 继12月2日美国政府发布公告后，Anthropic与OpenAI发表联合声明，披露在未发布模型测试中发现常用加密算法存在数学弱点。 [17][18]
- 2026-12-08: Anthropic更新使用政策，并面向所有客户在Claude Opus 5.5、Fable 5.2和Mythos 5.2上部署密码分析网络安全防护。 [15][16]
- 2026-12-08: Anthropic发布智能体框架评估指南，指出在模拟技术支持基准测试中审查每次工具调用会使每张工单成本增加约89%且无准确率提升，同时发布harness-audit和prompt-audit命令。 [19]

## 来源

1. Anthropic, PBC - S-1/A-3. U.S. Securities and Exchange Commission (EDGAR). 发布于 2026-11-17. https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm (访问于 2026-12-09; tier 1: government or public registry)
2. [2212.08073] Constitutional AI: Harmlessness from AI Feedback. arXiv (Bai et al., Anthropic). 发布于 2022-12-15. https://arxiv.org/abs/2212.08073 (访问于 2026-12-09; tier 2: academic or news)
3. Introducing Claude \ Anthropic. Anthropic. 发布于 2023-03-14. https://www.anthropic.com/news/introducing-claude (访问于 2026-12-09; tier 3: official site)
4. Models overview - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/overview (访问于 2026-12-09; tier 3: official site)
5. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (访问于 2026-12-09; tier 3: official site)
6. Plans & pricing | Claude by Anthropic. Anthropic. https://claude.com/pricing (访问于 2026-12-09; tier 3: official site)
7. Claude | The AI assistant for work. Anthropic. https://claude.com/product/overview (访问于 2026-12-09; tier 3: official site)
8. GitHub - anthropics/claude-code: Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows - all through natural language commands. · GitHub. Anthropic (GitHub). https://github.com/anthropics/claude-code (访问于 2026-12-09; tier 3: official site)
9. Claude by Anthropic - Models in Amazon Bedrock - AWS. Amazon Web Services. https://aws.amazon.com/bedrock/anthropic/ (访问于 2026-12-09; tier 3: official site)
10. Anthropic's Claude on Google Cloud models | Gemini Enterprise Agent Platform | Google Cloud Documentation. Google Cloud. https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/partner-models/claude (访问于 2026-12-09; tier 3: official site)
11. Introducing the Model Context Protocol \ Anthropic. Anthropic. 发布于 2024-11-25. https://www.anthropic.com/news/model-context-protocol (访问于 2026-12-09; tier 3: official site)
12. Rate limits - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/api/rate-limits (访问于 2026-12-09; tier 3: official site)
13. IP addresses - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/api/ip-addresses (访问于 2026-12-09; tier 3: official site)
14. Supported Regions Policy \ Anthropic. Anthropic. 发布于 2026-11-12. https://www.anthropic.com/supported-countries (访问于 2026-12-09; tier 3: official site)
15. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic (Claude Changelog). 发布于 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (访问于 2026-12-09; tier 3: official site)
16. Anthropic Usage Policy. Anthropic. 发布于 2026-12-08. https://www.anthropic.com/legal/aup (访问于 2026-12-09; tier 3: official site)
17. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 发布于 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (访问于 2026-12-09; tier 3: official site)
18. Joint Statement on Recent Advances in Cryptographic Capabilities and Importance of Coordination Across Industries. White House ONCD, NSA, and CISA. 发布于 2026-12-02. https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf (访问于 2026-12-09; tier 1: government or public registry)
19. Unhobbling agent harnesses / claude.dev Blog. Anthropic (claude.dev Blog). 发布于 2026-12-08. https://claude.dev/blog/unhobbling-agent-harnesses/ (访问于 2026-12-10; tier 3: official site)
20. The new rules of context engineering for Claude 5 generation models / claude.dev Blog. Anthropic (claude.dev Blog). 发布于 2026-07-24. https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/ (访问于 2026-12-10; tier 3: official site)
21. Anthropic tries to block Claude AI from being used to crack security systems - BBC News. BBC News. 发布于 2026-12-09. https://www.bbc.co.uk/news/articles/cmg46px4gee7o (访问于 2026-12-10; tier 2: academic or news)

## 引用本页

Mimirwiki. "Claude." 版本 8f0e702b, 2026-12-10. https://mimirwiki.com/zh/wiki/claude
---

Canonical page: [https://mimirwiki.com/zh/wiki/claude](https://mimirwiki.com/zh/wiki/claude)
