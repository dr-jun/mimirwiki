---
title: "Superserve"
subtitle: "दीर्घकालिक AI एजेंटों के लिए ओपन-सोर्स Apache-2.0 SDKs, CLI और MCP सर्वर वाला Firecracker microVM सैंडबॉक्स प्लेटफ़ॉर्म"
canonical_url: https://mimirwiki.com/hi/wiki/superserve
language: hi
page_class: entity
revision_sha256: c931c63859e333f5e7e1701c0a32a2d3fdee1682694d7300db86cd732db62529
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/superserve.md
  txt: https://mimirwiki.com/hi/wiki/superserve.txt
  json: https://mimirwiki.com/hi/wiki/superserve.json
  jsonld: https://mimirwiki.com/hi/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  ar: https://mimirwiki.com/ar/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/hi/wiki/superserve](https://mimirwiki.com/hi/wiki/superserve)

# Superserve

> Superserve की वेबसाइट और GitHub रिपॉजिटरी के अनुसार, यह प्लेटफ़ॉर्म Claude Code, Codex, Cursor, OpenCode, Hermes और OpenClaw जैसे एजेंट हार्नेस को पृथक वर्चुअल मशीनों के साथ लक्षित करता है, जिनकी प्रबंधित सेवा की बिलिंग $20/माह से शुरू होती है (सीमित निःशुल्क ट्रायल के साथ)। Apache-2.0 रिपॉजिटरी में होस्टेड Firecracker सर्वर रनटाइम के बजाय क्लाइंट SDKs, CLI, MCP सर्वर और कंसोल कोड शामिल हैं। प्रदर्शन बेंचमार्क और अनुपालन (compliance) संबंधी दावे परियोजना की सामग्री से लिए गए हैं और समीक्षित स्रोतों में स्वतंत्र रूप से ऑडिट नहीं किए गए हैं।

Superserve लंबी अवधि तक चलने वाले कृत्रिम बुद्धिमत्ता (AI) एजेंटों के लिए Firecracker माइक्रोवीएम पर निर्मित एक क्लाउड सैंडबॉक्स प्लेटफ़ॉर्म है, जो स्थायी डिस्क, संरक्षित VM स्थिति के साथ रोकने और फिर से शुरू करने की सुविधा, स्नैपशॉट फ़ोर्किंग, आउटबाउंड (ईग्रेस) नियम और क्रेडेंशियल-स्वैपिंग सीक्रेट्स ब्रोकर प्रदान करता है। इसका सार्वजनिक GitHub रिपॉजिटरी (superserve-ai/superserve) Apache-2.0 के अंतर्गत लाइसेंस प्राप्त है और TypeScript तथा Python SDK, कमांड-लाइन इंटरफ़ेस (CLI), मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) सर्वर, वेब कंसोल और दस्तावेज़ीकरण वितरित करता है।

**अन्य नाम:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## मुख्य तथ्य

- **ओपन-सोर्स दायरा / लाइसेंस:** Apache-2.0 (SDKs, CLI, MCP सर्वर, कंसोल, दस्तावेज़; सर्वर रनटाइम शामिल नहीं) [1]
- **समर्थित SDK भाषाएँ:** TypeScript (@superserve/sdk 0.15.0) और Python (superserve 0.15.0, Python >=3.9) [2]
- **CLI / MCP पैकेज:** @superserve/cli (2.0.0) और @superserve/mcp (0.8.0) [1]
- **प्रबंधित मूल्य निर्धारण (वेबसाइट):** सीमित निःशुल्क ट्रायल; सशुल्क प्लान $20/माह से शुरू ($20 का उपयोग शामिल) (स्थिति 2026-12-23) [3]
- **VPC परिनियोजन (Deployment):** AWS, GCP, या Azure VPC (प्रारंभिक-भागीदार ऑनबोर्डिंग; कोई सार्वजनिक सेल्फ़-होस्ट रनटाइम नहीं) [3]
- **GitHub रिपॉजिटरी:** 533 स्टार्स, 63 फ़ोर्क्स (10 अक्टूबर 2025 को निर्मित; 22 दिसंबर 2026 को पुश किया गया) (स्थिति 2026-12-23) [1]

## बुनियादी जानकारी

- **परियोजना का नाम:** Superserve [3]
- **रिपॉजिटरी:** github.com/superserve-ai/superserve [1]
- **रिपॉजिटरी लाइसेंस:** Apache License 2.0 [1]
- **मोनोरेपो स्टैक:** Bun workspaces, Turborepo, uv, Next.js 16 कंसोल, Mintlify दस्तावेज़ [2]
- **SDKs:** TypeScript (@superserve/sdk), Python (superserve) [2]
- **वर्चुअलाइज़ेशन (वेबसाइट का दावा):** NVMe स्टोरेज वाले बेयर-मेटल होस्ट पर Firecracker microVMs [3]
- **एजेंट एकीकरण (वेबसाइट):** Claude Code, Codex, Cursor, LangChain, OpenCode, Kilo Code, Hermes, OpenClaw, Agno [3]
- **अनुपालन स्थिति (वेबसाइट का दावा):** HIPAA अनुपालक बताया गया; SOC 2 Type II ऑडिट में (स्थिति 2026-12-23) [3]
- **वेबसाइट:** https://www.superserve.ai/ [3]

## अवलोकन और ओपन-सोर्स दायरा

**Superserve** एक क्लाउड सैंडबॉक्स प्लेटफ़ॉर्म है जिसे दीर्घकालिक कृत्रिम बुद्धिमत्ता (AI) एजेंटों के लिए डिज़ाइन किया गया है, जिन्हें कई चरणों (turns), दिनों या सप्ताहों तक स्थायी वातावरण की आवश्यकता होती है।[3] परियोजना की वेबसाइट और उत्पाद निर्देशिका सूची के अनुसार, प्रत्येक सैंडबॉक्स NVMe स्टोरेज द्वारा समर्थित बेयर-मेटल होस्ट पर एक **Firecracker microVM** (एक हल्की वर्चुअलाइज़ेशन तकनीक) के रूप में चलता है, जो इसे अन्य सैंडबॉक्स और डेवलपर की स्थानीय मशीन से अलग रखता है।[3][7]

सार्वजनिक GitHub रिपॉजिटरी (`superserve-ai/superserve`, 10 अक्टूबर 2025 को निर्मित; 23 दिसंबर 2026 तक 533 स्टार्स और 63 फ़ोर्क्स) के निरीक्षण से दायरे में एक महत्वपूर्ण अंतर सामने आता है:[1][2] - **क्या ओपन सोर्स है (Apache-2.0)**: `packages/` में `cli` (`@superserve/cli`), `mcp` (`@superserve/mcp`), `python-sdk` (`superserve`, Python >=3.9), `sdk` (`@superserve/sdk`), `ui`, `tailwind-config`, और `typescript-config` शामिल हैं; `apps/` में `console` (Next.js 16 डैशबोर्ड), `mcp`, और `ui-docs` हैं; इसके अलावा `docs/` (Mintlify) और एंड-टू-एंड परीक्षण (end-to-end tests) शामिल हैं, जिन्हें Bun workspaces, Turborepo, और uv के साथ प्रबंधित किया जाता है।[1][2] इसी प्रकार परियोजना की वेबसाइट भी बताती है कि "TypeScript और Python SDKs, CLI, तथा MCP सर्वर Apache-2.0 के तहत GitHub पर उपलब्ध हैं।"[3] - **सार्वजनिक रिपॉजिटरी में क्या नहीं है**: होस्टेड Firecracker microVM हाइपरवाइज़र और कंट्रोल-प्लेन सर्वर रनटाइम रिपॉजिटरी में सूचीबद्ध नहीं हैं।[1] निजी अवसंरचना (private infrastructure) के लिए, वेबसाइट ओपन-सोर्स सेल्फ़-होस्टिंग दस्तावेज़ीकरण के बजाय प्रारंभिक भागीदारों के एक छोटे समूह के लिए AWS, GCP, या Azure पर **"अपने स्वयं के VPC में परिनियोजित करें" (Deploy in your own VPC)** का वर्णन करती है।[3]

## विशेषताएँ, MCP सर्वर और सुरक्षा नियंत्रण (परियोजना के दावे)

Superserve की वेबसाइट, ब्लॉग घोषणाओं और तृतीय-पक्ष निर्देशिका सारांशों के अनुसार, यह प्लेटफ़ॉर्म निम्नलिखित क्षमताएँ प्रदान करता है:[3][4][6][7] - **पॉज़, रिज़्यूम और स्नैपशॉट फ़ोर्किंग (Pause, resume, and snapshot forking)**: पॉज़ करने पर मेमोरी, चल रही प्रक्रियाएँ और फ़ाइलसिस्टम स्थिति डिस्क पर चेकपॉइंट हो जाती हैं तथा निष्क्रिय अवस्था में कंप्यूट बिलिंग रुक जाती है; बाद के कमांड या `connect()` कॉल सैंडबॉक्स को फिर से शुरू (resume) करते हैं। स्नैपशॉट समानांतर रन या मूल्यांकन के लिए एक साझा तैयार स्थिति से स्वतंत्र फ़ोर्क बनाने की अनुमति देते हैं।[3][7] - **प्रोग्रामेबल नेटवर्किंग**: यह CIDR और डोमेन ईग्रेस अनुमति/अस्वीकृति सूचियों (allow/deny lists), आउटबाउंड HTTP/HTTPS अनुरोध लॉगिंग (अनुमत, अवरुद्ध या विफल), और सार्वजनिक या टोकन-गेटेड प्रीव्यू URLs का समर्थन करता है।[3][7] - **सीक्रेट्स ब्रोकर (Secrets broker)**: परियोजना के ब्लॉग और मार्केटप्लेस विवरण में कहा गया है कि API कुंजियाँ (API keys) सीधे सैंडबॉक्स के अंदर नहीं रखी जाती हैं; इसके बजाय, एनवायरनमेंट वेरिएबल्स में प्रॉक्सी टोकन होते हैं, और वास्तविक क्रेडेंशियल्स केवल स्वीकृत आउटबाउंड होस्ट के लिए नेटवर्क एज (network edge) पर बदले जाते हैं, साथ ही उपयोग का ऑडिट भी किया जाता है।[4][7] - **इंटरफ़ेस और एकीकरण**: यह TypeScript, Python, REST API, CLI (`superserve mcp serve`), और `@superserve/mcp` (CorpusIQ में `SUPERSERVE_API_KEY` या `~/.superserve/config.json` के माध्यम से CLI लॉगिन का उपयोग करके stdio MCP सेटअप के लिए प्रलेखित) का समर्थन करता है।[3][6] मई और नवंबर 2026 के बीच प्रकाशित ब्लॉग पोस्ट Harbor/Terminal-Bench मूल्यांकन, Cursor Cloud Agents, Phaser, Claude Managed Agents, Hermes, और OpenClaw के साथ एकीकरण का वर्णन करते हैं।[4] - **मूल्य निर्धारण और अनुपालन विवरण**: Superserve का कहना है कि उपयोगकर्ता सीमित निःशुल्क ट्रायल (कार्ड की आवश्यकता नहीं) से शुरुआत कर सकते हैं, जिसमें सशुल्क प्लान **$20/माह** से शुरू होते हैं ($20 का उपयोग शामिल है), साथ ही Pro और Enterprise टियर भी उपलब्ध हैं।[3] इसकी वेबसाइट पर इसे **"HIPAA अनुपालक" (HIPAA compliant)** और **"SOC 2 Type II ऑडिट में" (SOC 2 Type II in audit)** बताया गया है तथा एक ट्रस्ट सेंटर का लिंक दिया गया है।[3]

## पैकेज संस्करण और असत्यापित तुलनाएँ

23 दिसंबर 2026 तक, GitHub रिपॉजिटरी की `main` ब्रांच में `@superserve/sdk` **0.15.0**, Python `superserve` **0.15.0**, `@superserve/cli` **2.0.0**, और `@superserve/mcp` **0.8.0** सूचीबद्ध हैं।[1] daily.dev पर एक पुरानी कम्युनिटी पोस्ट (14 मई 2026) में पुराने SDK संस्करण `0.6.0` का संदर्भ दिया गया था।[5]

Superserve के होमपेज पर **"ComputeSDK, Oct 23, 2026"** को श्रेय दिया गया एक स्टार्टअप-विलंबता (startup-latency) चार्ट प्रदर्शित है, जो 100 समवर्ती (concurrent) सैंडबॉक्स में `create()` से पहले कमांड तक का माध्यिका समय (median time) दर्शाता है (Superserve के लिए `0.41 s`, जबकि सूचीबद्ध मान Cloudflare के लिए `0.68 s`, Vercel के लिए `0.72 s`, Modal के लिए `1.07 s`, Daytona के लिए `1.09 s`, E2B के लिए `1.44 s`, और Google Cloud Run के लिए `3.12 s` हैं)।[3] चूँकि इस समीक्षा में अंतर्निहित ComputeSDK परीक्षण कार्यप्रणाली, हार्डवेयर कॉन्फ़िगरेशन और कच्चे डेटासेट (raw dataset) को स्वतंत्र रूप से खोला या सत्यापित नहीं किया गया था, इसलिए इन आँकड़ों को स्वतंत्र रूप से स्थापित प्रदर्शन रैंकिंग के बजाय केवल **परियोजना द्वारा प्रदर्शित दावों** के रूप में दर्ज किया गया है।[3]

## सीमाएँ और अपुष्ट विषय

23 दिसंबर 2026 तक, समीक्षित स्रोतों में निम्नलिखित विषयों की पुष्टि नहीं हुई थी:[1][3] - सैंडबॉक्स आइसोलेशन, साइड-चैनल प्रतिरोध, या पूर्ण SOC 2 Type II प्रमाणन (जिसे वेबसाइट द्वारा "ऑडिट में" सूचीबद्ध किया गया है) का स्वतंत्र तृतीय-पक्ष सुरक्षा ऑडिट।[3] - Pro और Enterprise टियर के लिए पूर्ण मूल्य निर्धारण तालिकाएँ, निःशुल्क-ट्रायल क्रेडिट की सटीक सीमाएँ, और सेवा-स्तर अनुबंध (SLA) की शर्तें।[3] - Superserve के होमपेज पर प्रदर्शित ComputeSDK विलंबता चार्ट का स्वतंत्र पुनरुत्पादन (reproduction) या कच्ची कार्यप्रणाली।[3] - Superserve की प्रबंधित या प्रारंभिक-भागीदार VPC सेवा के बाहर Firecracker बैकएंड चलाने के लिए सार्वजनिक सेल्फ़-होस्टेड परिनियोजन कोड या निर्देश।[1][3]

## अक्सर पूछे जाने वाले प्रश्न

### क्या संपूर्ण Superserve बैकएंड ओपन सोर्स है?

नहीं। Apache-2.0 GitHub रिपॉजिटरी (superserve-ai/superserve) में TypeScript और Python SDKs, CLI, MCP सर्वर, Next.js कंसोल, UI पैकेज, दस्तावेज़ और परीक्षण शामिल हैं। होस्टेड Firecracker microVM रनटाइम और कंट्रोल प्लेन उस रिपॉजिटरी में शामिल नहीं हैं; निजी क्लाउड उपयोग प्रारंभिक-भागीदार VPC ऑनबोर्डिंग के माध्यम से प्रदान किया जाता है। [1][2][3]

### Superserve कौन-सी SDK भाषाएँ और टूल प्रदान करता है?

रिपॉजिटरी में TypeScript (@superserve/sdk 0.15.0), Python (superserve 0.15.0, जिसके लिए Python 3.9 या नया संस्करण आवश्यक है), एक CLI (@superserve/cli 2.0.0), एक MCP सर्वर (@superserve/mcp 0.8.0), और एक REST API शामिल हैं। [1][2][3]

### परियोजना सामग्री के अनुसार Superserve का सीक्रेट्स ब्रोकर कैसे काम करता है?

Superserve के ब्लॉग और मार्केटप्लेस लिस्टिंग के अनुसार, API कुंजियाँ सीधे सैंडबॉक्स के अंदर संग्रहीत नहीं की जाती हैं। एनवायरनमेंट वेरिएबल्स में प्रॉक्सी टोकन होते हैं, और प्लेटफ़ॉर्म उपयोग को लॉग करते हुए केवल स्वीकृत आउटबाउंड होस्ट के लिए नेटवर्क एज पर वास्तविक क्रेडेंशियल को स्वैप करता है। [4][7]

### क्या Superserve को E2B, Modal, या Daytona की तुलना में अधिक तेज़ होने के रूप में स्वतंत्र रूप से सत्यापित किया गया है?

Superserve का होमपेज 23 अक्टूबर 2026 के ComputeSDK चार्ट का हवाला देता है जिसमें 100 समवर्ती सैंडबॉक्स के लिए 0.41 s माध्यिका स्टार्टअप समय सूचीबद्ध है। चूँकि समीक्षित स्रोतों में अंतर्निहित परीक्षण कार्यप्रणाली और कच्चे डेटा को स्वतंत्र रूप से सत्यापित नहीं किया गया था, इसलिए प्रतिस्पर्धी प्लेटफ़ॉर्म की तुलना में Superserve के अधिक तेज़ होने की पुष्टि नहीं हुई है। [3]

### Superserve मूल्य निर्धारण और अनुपालन के बारे में क्या विवरण देता है?

इसकी वेबसाइट पर बिना कार्ड की आवश्यकता वाले एक सीमित निःशुल्क ट्रायल और $20/माह से शुरू होने वाले सशुल्क प्लान ($20 का उपयोग शामिल) सूचीबद्ध हैं, साथ ही बड़े सैंडबॉक्स के लिए Pro और Enterprise टियर भी हैं। इसमें कहा गया है कि यह HIPAA अनुपालक है और SOC 2 Type II वर्तमान में ऑडिट में है। [3]

## उद्धृत करने योग्य वाक्य

- GitHub रिपॉजिटरी superserve-ai/superserve Apache-2.0 के तहत लाइसेंस प्राप्त है और होस्टेड Firecracker सर्वर रनटाइम के बजाय TypeScript (@superserve/sdk 0.15.0) एवं Python (superserve 0.15.0, >=3.9) SDKs, @superserve/cli (2.0.0), @superserve/mcp (0.8.0), कंसोल UI और दस्तावेज़ वितरित करती है। [1][2]
- Superserve अपने सैंडबॉक्स को पॉज़/रिज़्यूम (संरक्षित मेमोरी, प्रक्रियाएँ और डिस्क), स्नैपशॉट फ़ोर्किंग, CIDR/डोमेन ईग्रेस नियम, अनुरोध लॉगिंग और एज क्रेडेंशियल स्वैपिंग का समर्थन करने वाले Firecracker microVMs के रूप में वर्णित करता है। [3][4][7]
- Superserve की वेबसाइट बताती है कि सशुल्क प्लान $20/माह ($20 का उपयोग शामिल) से शुरू होते हैं, निजी क्लाउड परिनियोजन प्रारंभिक-भागीदार AWS/GCP/Azure VPC ऑनबोर्डिंग के माध्यम से होता है, और यह ऑडिट में SOC 2 Type II के साथ HIPAA अनुपालन का दावा करती है। [3]
- Superserve के होमपेज पर ComputeSDK (23 अक्टूबर 2026) को श्रेय दिया गया एक स्टार्टअप-विलंबता चार्ट प्रदर्शित है जिसमें Superserve के लिए 0.41 s सूचीबद्ध है, लेकिन कच्ची कार्यप्रणाली और स्वतंत्र सत्यापन की समीक्षा नहीं की गई थी। [3]
- CorpusIQ stdio ट्रांसपोर्ट का उपयोग करके SUPERSERVE_API_KEY या CLI लॉगिन (~/.superserve/config.json) के माध्यम से @superserve/mcp को कॉन्फ़िगर करने का दस्तावेज़ीकरण करता है। [6]

## समयरेखा

- 2025-10-10: सार्वजनिक GitHub रिपॉजिटरी superserve-ai/superserve बनाई गई। [1]
- 2026-05-14: daily.dev ने पुराने SDK संस्करण 0.6.0 का हवाला देते हुए रिपॉजिटरी को फ़ीचर किया। [5]
- 2026-06-19: Superserve ने Superserve Secrets एज क्रेडेंशियल स्वैपिंग का परिचय देते हुए एक ब्लॉग पोस्ट प्रकाशित किया (12 जून के Claude Managed Agents एकीकरण पोस्ट के बाद)। [4]
- 2026-10-01: Superserve ने Superserve सैंडबॉक्स पर Cursor Cloud Agents चलाने पर एक एकीकरण पोस्ट प्रकाशित किया। [4]
- 2026-11-04: Superserve ने समानांतर क्लाउड सैंडबॉक्स में Harbor और Terminal-Bench मूल्यांकन चलाने पर एक गाइड प्रकाशित की। [4]
- 2026-12-22: superserve-ai/superserve की main ब्रांच में सबसे हालिया कमिट पुश किया गया (23 दिसंबर 2026 को देखा गया)। [1]

## स्रोत

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (जांचा गया 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (जांचा गया 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (जांचा गया 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (जांचा गया 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. प्रकाशित 2026-05-14. https://daily.dev/posts/yba8xuinv (जांचा गया 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (जांचा गया 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (जांचा गया 2026-12-23; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Superserve." संस्करण c931c638, 2026-12-23. https://mimirwiki.com/hi/wiki/superserve
---

Canonical page: [https://mimirwiki.com/hi/wiki/superserve](https://mimirwiki.com/hi/wiki/superserve)
