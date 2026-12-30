---
title: "韩国智能体 AI 隐私指南"
subtitle: "2026 年隐私法如何适用于 AI 助手"
canonical_url: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines
language: zh
page_class: entity
revision_sha256: e0a27d0580b8ec4d50b6700cc7367c951b61667a1375703aa9038b08664021e8
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines.md
  txt: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines.txt
  json: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines.json
  jsonld: https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines.jsonld
translations:
  en: https://mimirwiki.com/wiki/korea-pipc-agentic-ai-guidelines
  ko: https://mimirwiki.com/ko/wiki/korea-pipc-agentic-ai-guidelines
  ja: https://mimirwiki.com/ja/wiki/korea-pipc-agentic-ai-guidelines
  es: https://mimirwiki.com/es/wiki/korea-pipc-agentic-ai-guidelines
  de: https://mimirwiki.com/de/wiki/korea-pipc-agentic-ai-guidelines
  fr: https://mimirwiki.com/fr/wiki/korea-pipc-agentic-ai-guidelines
  pt: https://mimirwiki.com/pt/wiki/korea-pipc-agentic-ai-guidelines
  ru: https://mimirwiki.com/ru/wiki/korea-pipc-agentic-ai-guidelines
  it: https://mimirwiki.com/it/wiki/korea-pipc-agentic-ai-guidelines
  hi: https://mimirwiki.com/hi/wiki/korea-pipc-agentic-ai-guidelines
  ar: https://mimirwiki.com/ar/wiki/korea-pipc-agentic-ai-guidelines
---

> Canonical page: [https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines](https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines)

# 韩国智能体 AI 隐私指南

> 韩国智能体 AI 隐私指南指出，即使 AI 助手自行处理个人数据，提供或使用该助手的企业仍需承担法律责任。当用户要求助手预订酒店时，只要符合法定条件，服务方无需在每次传输数据时重新获取同意。PIPC 建议在执行付款或删除等不可逆操作前先向用户确认，或在预先批准的限额内执行。当用户请求删除数据时，运营方还需检查记忆摘要、原始聊天记录和缓存。该指南是对现行法律的解释，并未创设新的法定义务。

韩国智能体 AI (agentic AI) 隐私指南阐明了在 AI 助手为用户预订服务或购物时，隐私法应如何适用。韩国个人信息保护委员会 (Personal Information Protection Commission, PIPC) 于 2026 年 12 月 28 日发布了该指南，涵盖能够规划任务并调用外部服务的智能体 AI 系统。

**别名:** PIPC 智能体 AI 指南, 韩国 AI 智能体隐私指导方针, 에이전틱 AI 개인정보 처리 안내서, 에이전틱 AI 안내서, AI 에이전트 개인정보 가이드라인

## 关键事实

- **发布机构与日期:** 韩国个人信息保护委员会 (PIPC)，2026 年 12 月 28 日 [1]
- **法律性质:** 对现行隐私法的实务解释；不创设新义务 [1]
- **责任主体:** 根据实际控制权与使用目的，由服务提供方或企业运营方承担 [1]
- **预订数据传输:** 符合第 17 条第 4 款标准或已获事前同意时，无需重复获取同意 [1]
- **记忆删除规则:** 关闭记忆功能仅停止新增存储；删除操作必须清除摘要、聊天记录和缓存 [1]
- **审查周期与联系方式:** 每三年审查一次；PIPC AI 隐私团队电话：02-2100-3072 [1]

## 事实摘要

- **发布机构:** 韩国个人信息保护委员会 (PIPC) [1]
- **发布日期:** 2026 年 12 月 28 日 [1]
- **法律依据:** 韩国《个人信息保护法》 [1]
- **法律地位:** 解释性指南与实务建议 [1]
- **配套更新:** 《AI 隐私风险管理模型》（2026 年 12 月 28 日修订） [3]
- **咨询程序:** 自 2026 年 2 月起设立政策协商会；访谈了 16 家企业与机构 [3]
- **审查周期:** 每 3 年 [1]
- **联系方式:** PIPC AI 隐私团队 (02-2100-3072) [1]

## AI 助手的法律责任归属

韩国个人信息保护委员会 (PIPC) 指出，AI 智能体是不具备独立法律人格的技术工具。[1] 因此，开发、运营或使用 AI 助手的企业需承担法律义务，具体归属取决于哪一方实际决定数据的使用方式。[1][4] 个人信息控制者决定数据的使用方式与目的，而处理者仅为控制者执行受托任务。[1] 下表展示了 PIPC 以购物助手为例说明的各企业可能承担的角色。[1]

| 企业 | 在购物助手中的角色 | 可能的法律角色 |
| --- | --- | --- |
| 企业 A | 开发并运营购物助手 | 个人信息控制者 |
| 企业 B | 通过 API 提供 AI 模型 | 数据处理者 |
| 商城 C | 接收订单以销售并发货 | 独立控制者 |

如果外部模型提供商利用接收到的用户数据来训练自身模型，该数据传输可能构成向第三方提供个人信息，需要独立的法律依据。[1] 据《京乡新闻》(Kyunghyang Shinmun) 和 BizWatch 报道，若用户故意指示助手违反隐私法，责任认定方式可能会有所不同。[2][5]

## AI 预订或购物时的同意规则

PIPC 在问答部分解释称，AI 助手在预订酒店时，并非每次发送用户姓名和联系方式前都需要弹出新的同意提示。[1] 根据韩国《个人信息保护法》第 17 条第 4 款，满足四项条件时，企业无需额外获取同意即可共享数据。[1] 这四项检验标准包括：与原始目的的相关性、用户的可预见性、不会不当损害用户利益，以及具备安全保障措施。[1]

当此类数据传输持续发生时，运营方必须在隐私政策中公布其评估标准，并由隐私保护负责人监督合规情况。[1] 此外，运营方也可以在用户注册时告知接收方类别，并就经常性传输预先获取同意。[1] 对已批准的外部工具清单进行预先评估后，除非出现新工具或新用途，否则运营方无需在每次调用时重复进行法律审查。[1]

## PIPC 建议向用户确认的操作

PIPC 在整份指南中区分了具有约束力的法定义务与建议性实务做法。[1] 对于付款、删除或发送敏感信息等不可逆或高影响步骤，PIPC 建议事先获取用户确认，或在预先批准的限额内操作。[1] 下表总结了 PIPC 的酒店预订示例，运营方可根据各自服务的风险等级进行调整。[1]

| AI 助手任务 | 确认方式示例 |
| --- | --- |
| 查询日程、搜索酒店 | 在允许范围内自主运行 |
| 起草预订请求消息 | 自主起草；由用户核对结果 |
| 向酒店发送姓名和联系方式 | 发送前确认，或在预先批准的范围内操作 |
| 致电酒店 | 需事先批准；限制口头透露的细节 |
| 确认预订并付款 | 事先确认，或遵循预先批准的限额 |
| 取消预订并删除记录 | 视可逆程度事先确认 |

对于直接控制网页浏览器的 AI 智能体，PIPC 建议在输入密码或支付凭证时将控制权交还给用户。[1] PIPC 还对提示词注入 (prompt injection) 发出警告，即隐藏在网页中的恶意指令可能会诱导 AI 泄露个人数据。[1]

## 记忆存储、删除权与邮件访问

PIPC 举例说明了如何区分长期偏好与一次性数据。[1] 助手可以保留靠窗座位或无烟房等偏好以供日后预订使用，但应在任务完成后删除支付详情和提取的邮件正文。[1]

PIPC 的问答部分指出，仅提供记忆关闭开关并不能满足用户的法定删除请求，因为关闭记忆只会停止未来的数据存储。[1] 当用户请求删除时，运营方需要检查记忆摘要、原始聊天记录、搜索索引和缓存，并移除所请求的数据。[1] 即使在用户授予全部邮件或日历访问权限的情况下，助手也必须严格限于既定任务目的，仅使用所需的最少数据。[1][4]

## 适用范围、境外服务与未来法律更新

PIPC 表示，2026 年 12 月 28 日发布的指南旨在针对智能体 AI 解释现行隐私法，并不施加新的法定义务。[1][7] 据《电子新闻》(Electronic Times) 报道，PIPC 在访谈了 16 家国内外企业和机构后，自 2026 年 2 月起通过公私政策协商会起草了该指南。[3] 同日，PIPC 还修订了其《AI 隐私风险管理模型》。[3]

据《京乡新闻》报道，向韩国用户提供服务的境外运营方（如 Meta 和 Pickle）同样适用韩国隐私标准。[2] BizWatch 援引 PIPC 一位局长的话称，对于 Meta 的 Muse 或 Pickle 等服务，运营智能体的企业承担主要责任。[5] PIPC 计划每三年审查一次该指南；据 Nocut News 报道，对于现行法律无法完全解决的问题，PIPC 将推动法律修订。[1][6] 相关咨询可联系 PIPC 的 AI 隐私团队，电话为 02-2100-3072。[1]

## 常见问题

### 根据韩国智能体 AI 隐私指南，当 AI 助手滥用数据时由谁负责？

根据韩国智能体 AI 隐私指南，即使 AI 自主决定操作步骤，提供、运营或部署该 AI 助手的企业仍需承担隐私法责任。责任归属取决于实际的数据控制权和使用目的，但用户故意发出的违法指令可能会按不同方式评估。 [1][2][5]

### 韩国智能体 AI 隐私指南是否要求每次预订都必须获得同意？

韩国智能体 AI 隐私指南指出，在满足法定条件时，AI 助手无需在每次预订酒店或购物时重新获取同意。服务方可根据第 17 条第 4 款的标准，或在涵盖接收方类别的事前同意下，共享最少量的预订信息。 [1]

### 根据韩国智能体 AI 隐私指南，AI 助手能否未经询问直接付款？

韩国智能体 AI 隐私指南建议在付款前要求用户确认，或严格遵循预先批准的金额、收款方和频次限额。对于操作浏览器的智能体，PIPC 还建议让用户直接输入密码和支付信息。 [1]

### 根据韩国智能体 AI 隐私指南，我可以删除 AI 助手记住的内容吗？

韩国智能体 AI 隐私指南指出，用户可以要求删除存储在 AI 助手记忆中的个人数据。关闭记忆功能只会停止未来的存储，因此运营方需要检查摘要、原始聊天记录、搜索索引和缓存，并删除所请求的数据。 [1]

### 韩国智能体 AI 隐私指南是一项新法律吗？

韩国智能体 AI 隐私指南并未增加新的法律或义务，而是阐明现行《个人信息保护法》如何适用于 AI 智能体。PIPC 计划每三年审查一次该指南，且据 Nocut News 报道，PIPC 将针对现行法律的不足之处寻求修法。 [1][6]

### 韩国智能体 AI 隐私指南是否适用于 Meta 的 Muse 等境外服务？

据《京乡新闻》报道，韩国智能体 AI 隐私指南的标准同样适用于向韩国境内用户提供服务的海外提供商，包括 Meta 和 Pickle。BizWatch 援引 PIPC 一位局长的话表示，运营 Muse 或 Pickle 等服务的企业承担主要责任。 [2][5]

## 可引用的句子

- 韩国个人信息保护委员会于 2026 年 12 月 28 日发布智能体 AI 隐私指南，旨在解释现行隐私法，并未创设新的法定义务。 [1][7]
- 根据 PIPC 的指南，即使 AI 自主行动，提供或部署 AI 助手的企业仍需根据实际控制权和目的承担法律责任。 [1][4]
- 当适用第 17 条第 4 款标准或已获取涵盖接收方类别的事前同意时，AI 助手为完成预订而共享最少量的个人数据无需重复获取同意。 [1]
- PIPC 建议对付款和删除等高影响操作采取用户确认或预先批准限额的做法，并建议在 AI 智能体控制网页浏览器时由用户亲自输入密码。 [1]
- PIPC 解释称，关闭记忆功能并不会删除现有记录，处理删除请求意味着需要检查摘要、原始聊天记录、搜索索引和缓存。 [1]
- 据《京乡新闻》和 BizWatch 报道，PIPC 的隐私标准适用于向韩国用户提供服务的境外 AI 助手运营方，例如 Meta 的 Muse 和 Pickle。 [2][5]
- PIPC 在访谈 16 家机构后，自 2026 年 2 月起通过公私政策协商会制定了该指南，并计划每三年审查一次。 [1][3]

## 时间线

- 2026-02: PIPC 开始通过公私政策协商会起草智能体 AI 隐私标准，并访谈了 16 家国内外机构。 [3]
- 2026-12-28: PIPC 发布《智能体 AI 个人信息处理指南》，并修订其《AI 隐私风险管理模型》。 [1][3][7]

## 来源

1. [현재 안내서] 에이전틱 AI 개인정보 처리 안내서. Personal Information Protection Commission. 发布于 2026-12-28. https://pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS217&mCode=G010030000&nttId=12765 (访问于 2026-12-30; tier 1: government or public registry)
2. AI 비서에 쇼핑·예약 맡길 때 매번 개인정보 동의 필요 없다. Kyunghyang Shinmun. 发布于 2026-12-28. https://www.khan.co.kr/article/202612282047005 (访问于 2026-12-30; tier 2: academic or news)
3. 개인정보위, AI 에이전트 개인정보 처리기준 마련…사업자 책임 명확화. Electronic Times. 发布于 2026-12-28. https://www.etnews.com/20261228000266 (访问于 2026-12-30; tier 2: academic or news)
4. 개보위 "AI비서 개인정보 책임은 사업자에…최소 정보만 써야". Herald Business. 发布于 2026-12-28. https://biz.heraldcorp.com/article/10981333 (访问于 2026-12-30; tier 2: academic or news)
5. 개보위 "AI비서 사업자 개인정보 보호 책임". BizWatch. 发布于 2026-12-28. https://news.bizwatch.co.kr/article/mobile/2026/12/28/0014 (访问于 2026-12-30; tier 2: academic or news)
6. AI가 대신 예약·쇼핑…정부, 개인정보 보호 기준 마련. Nocut News. 发布于 2026-12-28. https://www.nocutnews.co.kr/news/6627873 (访问于 2026-12-30; tier 2: academic or news)
7. 개인정보위, '에이전틱 AI' 맞춤형 개인정보 처리 기준 마련. YTN. 发布于 2026-12-28. https://www.ytn.co.kr/_ln/0115_202612281222581171 (访问于 2026-12-30; tier 2: academic or news)

*仅为一般信息，不构成法律意见，不能代替律师咨询。*

## 引用本页

Mimirwiki. "韩国智能体 AI 隐私指南." 版本 e0a27d05, 2026-12-30. https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines
---

Canonical page: [https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines](https://mimirwiki.com/zh/wiki/korea-pipc-agentic-ai-guidelines)
