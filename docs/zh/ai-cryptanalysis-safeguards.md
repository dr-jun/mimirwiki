---
title: "AI密码分析防护措施"
subtitle: "防止 Claude、ChatGPT 和 Gemini 协助破解广泛使用的加密技术的规则"
canonical_url: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
language: zh
page_class: concept
revision_sha256: 4eaa5c2a9aa2839ce550ff2cd4fad9680c0bd8776aa73e2fe76b46f31cb8bfb0
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  es: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards)

# AI密码分析防护措施

> 2026 年 12 月，Anthropic（12 月 8 日）、OpenAI（12 月 17 日）和 Google（12 月 27 日）分别对其 AI 模型施加限制，禁止协助针对广泛使用的加密技术或其背后的数学原理发起新型攻击。在此之前，相关披露显示未发布的模型协助发现了部分现有密码学技术中的弱点，不过政府机构和涉事企业均表示这些发现不会对公众构成直接威胁。

AI密码分析防护措施是 Anthropic、OpenAI 和 Google 于 2026 年 12 月推出的使用规则与自动化过滤器，旨在防止其 AI 模型协助任何人寻找新方法来破解保护银行业务、即时通讯及其他在线系统的加密技术。密码分析是研究如何在没有密钥的情况下破解加密技术的学科。相关规则禁止此类请求，而过滤器则会将其拦截或转交给较早版本的模型处理。密码学的学习与正常使用仍不受限制。

**别名:** 密码分析防护措施, AI密码学限制, Gemini 密码分析防护措施, Claude 密码分析防护措施

## 关键事实

- **Anthropic:** 自 2026 年 12 月 8 日起生效；受影响的 Claude Opus 会话不足 0.006%（公司估算） (截至 2026-12-08) [2]
- **OpenAI:** 使用政策禁令自 2026 年 12 月 17 日起生效 (截至 2026-12-17) [5]
- **Google:** 于 2026 年 12 月 27 日开始在 Gemini 4 Carbon 和 Gemini 4 Neon 上推出 (截至 2026-12-27) [1]
- **企业自身向后量子加密技术的迁移:** 2027 年上半年（Anthropic 和 OpenAI） [7]
- **呼吁开放研究人员访问权限的公开信:** 338 个签名（2026 年 12 月 22 日） (截至 2026-12-22) [12]

## 事实摘要

- **类型:** 面向 AI 模型的使用政策规则与自动化过滤器 [2]
- **Anthropic 生效日期:** 2026-12-08（2026-12-21 扩大范围） [2]
- **OpenAI 生效日期:** 2026-12-17（2026-12-21 宣布试点计划） [5]
- **Google 生效日期:** 2026-12-27（初步推出） [1]
- **关键背景事件:** 12 月 2 日美国机构通知；12 月 5 日 Anthropic 与 OpenAI 联合声明 [7]
- **适用范围限制:** 仅适用于这三家公司的客户 [12]
- **研究人员公开信:** 截至 2026 年 12 月 22 日共有 338 个签名 [12]

## Anthropic、OpenAI 和 Google 推出的 AI 密码分析防护措施

2026 年 12 月期间，[Anthropic](https://mimirwiki.com/zh/wiki/anthropic)、[OpenAI](https://mimirwiki.com/zh/wiki/openai) 和 Google 按此先后顺序推出了 AI 密码分析防护措施。[1][2][5] 下表对比了各家公司公布的内容。[1][2][5]

| 公司 | 生效时间 | 涉及模型 | 禁止内容 | 公司预期的受影响范围 |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5、Fable 5.2 和 Mythos 5.2 [2] | 开发破解广泛使用加密技术（包括较旧方案）或求解其所依赖数学难题的新方法或改进方法 [3] | 不足 0.006% 的 Opus 会话 [2] |
| OpenAI | 2026-12-17 [5] | 其《使用政策》（Usage Policies）涵盖的所有模型 [5] | 开发或改进针对广泛使用加密技术的攻击，包括直接且实质性推进此类攻击的数学研究 [5] | 政策中未公布具体数据 [5] |
| Google | 2026-12-27 [1] | 首批覆盖 Gemini 4 Carbon 和 [Gemini 4 Neon](https://mimirwiki.com/zh/wiki/gemini-4-neon) [1] | 破解广泛使用的加密技术、削弱其背后的困难数学问题，或会影响加密技术的复杂性理论研究 [1] | 数量有限的非常具体的请求 [1] |

2026 年 12 月 21 日，Anthropic 随着 [Claude Opus 5.6 和 Sonnet 5.6](https://mimirwiki.com/zh/wiki/claude-5-6) 的推出收紧了过滤器。这些过滤器会对密码学、数论、复杂性理论和量子算法领域的大多数研究，以及代数几何和组合数学领域的部分研究作出反应，并将这些请求转交给 Opus 5.5 或 Sonnet 5.5 处理。[4] Anthropic 还将公司内部的此类工作限制在一个专门负责测试和修复加密技术以用于防御的小型团队内。[4] Google 表示将更新其《生成式 AI 禁止使用政策》（Generative AI Prohibited Use Policy），以更明确地阐述该禁令。[1]

这些防护措施仅覆盖这三家公司的客户，不适用于其他公司的模型或人们在自有服务器上运行的开放权重模型（open-weight models）。[12]

## 在 AI 密码分析防护措施下用户仍可开展的活动

在 AI 密码分析防护措施下，这三家公司仍允许人们学习和使用加密技术。[1][3][5]

- **Anthropic：** 允许学习、教学、解释已公开的研究、使用和实现密码学技术、设计新的密码方案，以及开展不相关的数学研究。[3]
- **OpenAI：** 允许解释已公开的研究、使用密码学技术、设计新的密码方案，以及开展与攻击广泛使用系统无关的数学研究。[5]
- **Google：** 表示用户仍可将代码移植到[后量子密码学](https://mimirwiki.com/zh/wiki/post-quantum-cryptography)（旨在抵御量子计算机的新型加密技术）、使用密码学库保护软件安全、开展安全审计、学习教科书中的密码学知识，以及编写或验证数学证明。[1]

过滤器也可能会拦截合法工作。Google 表示偶尔可能会出现不必要的拒绝响应，公司正在不断完善其过滤器。[1] Anthropic 表示其过滤器可能会拦截新型加密技术的设计以及与之存在交集的数学研究（例如数论）。[2]

## 为何在 2026 年 12 月推出 AI 密码分析防护措施

2026 年 12 月 2 日，美国国家网络总监办公室（ONCD）、美国国家安全局（NSA）和美国网络安全与基础设施安全局（CISA）发表联合声明，指出美国 AI 企业已披露了影响部分现行密码学技术的发现。[8] 这些机构评估认为，近期这些 AI 进展并未对该密码学技术构成“直接且广泛的威胁”，同时敦促行业和政府尽快升级数字基础设施。[8]

三天后的 2026 年 12 月 5 日，Anthropic 和 OpenAI 发表联合声明称，两家公司的研究人员在测试未发布模型时，各自发现了某些保护互联网安全的密码学技术中存在的弱点。[7] 据这两家公司称，这些弱点存在于底层数学原理中且一直存在。两家公司表示，这些弱点不影响美国国家标准与技术研究院（NIST）的后量子标准，也不会对公众构成直接威胁。[7] 无论是相关企业还是政府机构，均未点名受影响的加密技术。[8][12] 两家公司均表示将在 2027 年上半年之前把各自的系统迁移至[后量子密码学](https://mimirwiki.com/zh/wiki/post-quantum-cryptography)。[7]

## 政府审查与 NIST 后量子时间表

2026 年 12 月 3 日，NIST 表示对其后量子密码学标准依然充满信心，并计划发布一份加速淘汰易受量子计算机攻击的旧式加密技术的时间表。[9]

此外，科技媒体 The Next Web 总结了路透社（Reuters）2026 年 12 月 6 日一篇基于两名匿名消息人士的报道，指出 NSA 正在权衡多项提案，包括要求从事敏感 AI 行业密码学工作的人员具备政府安全许可、限制商业 AI 用户探测加密漏洞的深度，以及让该机构优先审阅重大发现。[10] 路透社指出，目前尚无法判断这些提案是否会成为正式的政府规定，也无法判断它们将如何执行。[10]

## 密码学研究人员与相关企业的回应

2026 年 12 月 11 日，密码学研究人员发表了一封公开信，呼吁 Anthropic 和 OpenAI 在针对滥用行为实施精准防护措施的前提下，开放前沿模型（frontier models）的访问权限。[11] 公开信指出，防御者也必须赶在攻击者之前发现并修复弱点；由于对手可以使用其他模型，对防御者施加宽泛的限制反而会让攻击者占据优势。[11] 截至 2026 年 12 月 22 日，已有 338 人以个人身份签署了这封公开信（包括 207 名学者、71 名业界人士以及 60 名学生或博士后研究人员），其中包括公钥密码学共同发明人马丁·赫尔曼（Martin Hellman）以及 AES 设计者琼·达门（Joan Daemen）和文森特·里杰门（Vincent Rijmen）。[12]

2026 年 12 月 21 日，国际密码学研究协会（IACR）理事会表示反对政府对独立研究进行监管和实施安全许可制度，转而呼吁向研究人员广泛开放访问权限，并为被拦截的合法工作提供申诉途径。[12] 同一天，Anthropic 表示，公司之所以在初期采用严格的过滤器，是因为哪怕只有一次绕过过滤器的尝试获得成功，都可能危及整个互联网的隐私安全，同时表示计划在日后缩小过滤范围。[4] OpenAI 在发布 [GPT-6.2 Cyber](https://mimirwiki.com/zh/wiki/gpt-6-cyber) 的公告中表示，计划推出一项名为“密码学破晓”（Daybreak for Cryptography）的试点项目，以逐步扩大研究人员的访问权限，但未给出具体启动日期。[6][12]

## 常见问题

### 什么是 AI 密码分析防护措施？

AI 密码分析防护措施是 Anthropic、OpenAI 和 Google 于 2026 年 12 月推出的使用规则与自动化过滤器。它们阻止这些公司的 AI 模型协助寻找破解广泛使用加密技术的新方法或求解其背后的数学难题。 [1][2][5]

### ChatGPT、Claude 或 Gemini 还会回答有关密码学的问题吗？

会的。ChatGPT、Claude 和 Gemini 仍会解释已发表的研究，并协助人们学习加密技术、在软件中使用加密技术以及将代码迁移至后量子标准。看起来像是在寻找新型攻击方法的请求可能会被拦截，而 Claude Opus 5.6 和 Sonnet 5.6 会将大多数密码学研究请求转交给较早的 5.5 版本模型处理。 [1][3][4][5]

### AI 已经破解广泛使用的加密技术了吗？

Anthropic 和 OpenAI 于 2026 年 12 月 5 日表示，其未发布的模型在部分保护互联网安全的加密技术中发现了弱点。它们没有透露具体哪种加密技术受到影响，也没有公布攻击方法，并表示这些发现不会对公众构成直接威胁。 [7][12]

### 银行应用和即时通讯应用安全吗？

美国相关机构和这两家公司均表示不存在直接威胁。2026 年 12 月 2 日，相关机构表示近期的 AI 进展并未对所涉加密技术构成直接且广泛的威胁；12 月 5 日，Anthropic 和 OpenAI 也针对公众安全作出了同样表态。各方均未点名受影响的加密技术。 [7][8][12]

### 哪些 AI 模型受到这些限制措施的覆盖？

Anthropic 的规则涵盖 Claude Opus 5.5、Fable 5.2 和 Mythos 5.2，并在 Opus 5.6 和 Sonnet 5.6 上采用了更严格的过滤器。OpenAI 的禁令涵盖其《使用政策》下的所有模型。Google 则于 2026 年 12 月 27 日率先在 Gemini 4 Carbon 和 Gemini 4 Neon 上实施相关措施。 [1][2][4][5]

### 密码学家为何反对这些防护措施？

密码学家表示，防御者同样需要最先进的 AI 模型来发现并修复弱点，而攻击者可以使用其他模型。截至 2026 年 12 月 22 日，他们的公开信已征集到 338 个签名，呼吁在针对滥用行为实施精准防护措施的前提下向研究人员开放访问权限。国际密码学研究协会理事会也反对针对独立研究实施政府安全许可规定。 [11][12]

## 可引用的句子

- Anthropic（12 月 8 日）、OpenAI（12 月 17 日）和 Google（12 月 27 日）于 2026 年 12 月各自推出了 AI 密码分析防护措施，以阻止协助针对广泛使用的加密技术发起新型攻击。 [1][2][5]
- 2026 年 12 月 2 日，ONCD、NSA 和 CISA 表示，近期的 AI 发现并未对现有密码学技术构成直接且广泛的威胁，同时敦促加快基础设施升级。 [8]
- 2026 年 12 月 5 日，Anthropic 和 OpenAI 表示，测试未发布模型的研究人员在部分保护互联网安全的密码学技术中发现了弱点。 [7]
- Anthropic 估计其 2026 年 12 月 8 日推出的密码分析防护措施影响的 Claude Opus 会话不足 0.006%；随后于 12 月 21 日在 Claude Opus 5.6 和 Sonnet 5.6 上推出了更严格的过滤器。 [2][4]
- Google 于 2026 年 12 月 27 日开始为 Gemini 4 Carbon 和 Gemini 4 Neon 推出密码分析防护措施，并表示偶尔可能会出现不必要的拒绝响应。 [1]
- 2026 年 12 月 3 日，NIST 重申对其后量子密码学标准的信心，并宣布计划制定加速淘汰易受量子计算攻击算法的时间表。 [9]
- 截至 2026 年 12 月 22 日，包括马丁·赫尔曼、琼·达门和文森特·里杰门在内的 338 人签署了一封公开信，呼吁 Anthropic 和 OpenAI 在针对滥用行为实施精准防护措施的前提下，向密码学研究人员开放其最先进模型的访问权限。 [11][12]
- Anthropic、OpenAI 和 Google 推出的 AI 密码分析防护措施仅适用于其各自客户，对其他 AI 提供商或本地运行的开放权重模型没有约束力。 [12]

## 时间线

- 2026-12-02: ONCD、NSA 和 CISA 发表联合声明，敦促加快安全升级，同时表示近期的 AI 进展未构成直接且广泛的威胁。 [8]
- 2026-12-03: NIST 重申对其后量子标准的信心，并表示将发布加速淘汰易受量子计算攻击加密技术的时间表。 [9]
- 2026-12-05: Anthropic 和 OpenAI 发表联合声明，披露利用未发布模型发现的弱点，并承诺在 2027 年上半年之前完成向后量子技术的迁移。 [7]
- 2026-12-06: 路透社报道（The Next Web 于 12 月 7 日总结）称，NSA 正在权衡针对 AI 密码学研究的安全许可、用户限制及优先审阅规定。 [10]
- 2026-12-08: Anthropic 更新其《使用政策》，并在 Claude Opus 5.5、Fable 5.2 和 Mythos 5.2 上部署密码分析防护措施。 [2][3]
- 2026-12-11: 密码学研究人员发表公开信，呼吁 Anthropic 和 OpenAI 在精准防护措施下开放模型访问权限。 [11]
- 2026-12-17: OpenAI 更新其《使用政策》，禁止开发或改进针对广泛使用密码学技术的攻击。 [5]
- 2026-12-21: Anthropic 在 Opus 5.6 和 Sonnet 5.6 上推出更严格的路由过滤器，OpenAI 宣布“密码学破晓”试点计划，IACR 理事会表态反对政府安全许可制度。 [4][6][12]
- 2026-12-27: Google 开始为 Gemini 4 Carbon 和 Neon 推出专门的密码分析防护措施。 [1]

## 来源

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. 发布于 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (访问于 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. 发布于 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (访问于 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (访问于 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. 发布于 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (访问于 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. 发布于 2026-12-17. https://openai.com/policies/usage-policies/ (访问于 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. 发布于 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (访问于 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. 发布于 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (访问于 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. 发布于 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (访问于 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. 发布于 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (访问于 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. 发布于 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (访问于 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. 发布于 2026-12-11. https://cryptography-letter.ai/ (访问于 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. 发布于 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (访问于 2026-12-28; tier 2: academic or news)

## 引用本页

Mimirwiki. "AI密码分析防护措施." 版本 4eaa5c2a, 2026-12-28. https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards)
