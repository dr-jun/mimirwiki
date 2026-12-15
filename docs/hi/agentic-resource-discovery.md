---
title: "एजेंटिक रिसोर्स डिस्कवरी (ARD)"
subtitle: "AI क्लाइंट्स को इनवोकेशन से पहले बाहरी टूल, स्किल, MCP सर्वर और एजेंट खोजने में सक्षम बनाने वाला ओपन फेडरेटेड डिस्कवरी विनिर्देश"
canonical_url: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
language: hi
page_class: concept
revision_sha256: c57df3889aeaf7cbbfccbee2a5196b4bd5dce3d2f1928f2c9346900c293bd056
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/hi/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/hi/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/hi/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/hi/wiki/agentic-resource-discovery](https://mimirwiki.com/hi/wiki/agentic-resource-discovery)

# एजेंटिक रिसोर्स डिस्कवरी (ARD)

> 26 अगस्त 2026 को प्रपोजल v0.91 (Google और Hugging Face के योगदानकर्ताओं तथा R.V. Guha द्वारा लिखित) के रूप में प्रकाशित ARD, /.well-known/ard.json मैनिफेस्ट और POST /search क्वेरी के माध्यम से AI Catalog (/.well-known/ai-catalog.json) के साथ जुड़ता है। 14 दिसंबर 2026 को Google Developers Blog ने SAP Agent Gateway, AWS, Microsoft और GitHub, Cisco, Snowflake, Hugging Face तथा Google के बीच इकोसिस्टम तालमेल और MIT Media Lab व Cisco Outshift के साथ क्रिप्टोग्राफिक ट्रस्ट पर संयुक्त शोध को रेखांकित किया।

एजेंटिक रिसोर्स डिस्कवरी (ARD) एक ओपन डिस्कवरी विनिर्देश है जो AI क्लाइंट्स को एजेंट, MCP सर्वर, स्किल, प्लगइन और API जैसी बाहरी क्षमताओं को कॉल करने से पहले फेडरेटेड डिस्कवरी सेवाओं से उनके बारे में पूछताछ करने की सुविधा देता है। ARD निष्पादन से ठीक पहले के चरण में काम करता है और मशीन-पठनीय AI Catalog सूचियों पर आधारित है।

**अन्य नाम:** ARD, Agentic Resource Discovery, Agent Resource Discovery

## मुख्य तथ्य

- **विनिर्देश संस्करण:** v0.91 प्रपोजल (26 अगस्त 2026) (स्थिति 2026-12-15) [3]
- **Well-Known मैनिफेस्ट:** /.well-known/ard.json और /.well-known/ai-catalog.json [1]
- **अनुक्रमित संसाधन प्रकार:** एजेंट प्लगइन, स्किल, MCP सर्वर, A2A एजेंट [1]
- **IETF ड्राफ्ट स्थिति:** व्यक्तिगत Internet-Draft (30 अक्टू. 2026; RFC नहीं) (स्थिति 2026-12-15) [6]
- **इकोसिस्टम तालमेल:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (स्थिति 2026-12-15) [1]

## बुनियादी जानकारी

- **विनिर्देश का नाम:** एजेंटिक रिसोर्स डिस्कवरी (ARD) [2]
- **संक्षिप्त नाम:** ARD [2]
- **प्रपोजल संस्करण:** v0.91 (दिनांक 26 अगस्त 2026) [3]
- **v0.91 के लेखक:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **सहयोगी परत:** AI Catalog (ai-catalog.io) [4]
- **विवरण प्रारूप:** JSON-LD नोड और नेमस्पेस [3]
- **IETF प्रविष्टि:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **दायरे की सीमा:** केवल इनवोकेशन-पूर्व खोज (निष्पादन रनटाइम नहीं) [2]

## एजेंटिक रिसोर्स डिस्कवरी का उद्देश्य और AI Catalog के साथ संबंध

एजेंटिक रिसोर्स डिस्कवरी (ARD) यह परिभाषित करता है कि AI क्लाइंट्स किसी कार्य को निष्पादित करने से पहले डिस्कवरी सेवाओं ('finders') से यह कैसे पूछते हैं कि उस कार्य के लिए कौन-सी बाहरी क्षमताएं उपलब्ध हैं।[2][3] ARD स्पष्ट रूप से कोई निष्पादन रनटाइम नहीं है और यह MCP, A2A या Agent Skills जैसे प्रोटोकॉल की जगह नहीं लेता; जब क्लाइंट को उपयुक्त प्रविष्टि मिल जाती है, तो वह उस संसाधन को उसके अपने मूल प्रोटोकॉल और एक्सेस नियंत्रणों के माध्यम से कॉल करता है।[1][2]

ARD अपने सहयोगी AI Catalog विनिर्देश के ऊपर काम करता है: प्रकाशक `/.well-known/ai-catalog.json` पर मशीन-पठनीय संसाधन सूचियां प्रकाशित करते हैं, जबकि ARD JSON-LD विवरणों का उपयोग करके खोज-तैयार मैनिफेस्ट (`/.well-known/ard.json`), रनटाइम `POST /search` क्वेरी और अनेक स्वतंत्र finders के बीच फेडरेटेड रेफरल को परिभाषित करता है।[1][3][4][5]

## एजेंटिक रिसोर्स डिस्कवरी द्वारा अनुक्रमित संसाधन प्रकार

Google Developers Blog के 14 दिसंबर 2026 के विवरण के अनुसार, AI Catalog और ARD finders वर्तमान में चार मुख्य संसाधन श्रेणियों को अनुक्रमित करते हैं ताकि क्लाइंट किसी वर्कफ़्लो के लिए केवल आवश्यक टूल या एजेंट ही क्रमिक रूप से लोड कर सकें।[1]

| संसाधन प्रकार | पैकेजिंग / डिस्क्रिप्टर | ARD इसे कैसे हल करता है | स्रोत |
| --- | --- | --- | --- |
| एजेंट प्लगइन | वैकल्पिक `skills/` और `mcp.json` सहित `plugin.json` मैनिफेस्ट | लोड करने से पहले बंडल खोज के लिए अनुक्रमित | [1] |
| एजेंट स्किल | `SKILL.md` निर्देश और मल्टी-फाइल बंडल | क्रमिक प्रकटीकरण के लिए `representativeQueries` के माध्यम से रैंकिंग | [1] |
| MCP क्लाइंट और सर्वर | MCP Server Cards | `POST /search` दूरस्थ ट्रांसपोर्ट एंडपॉइंट और प्रोटोकॉल संस्करण हल करता है | [1] |
| A2A एजेंट | Agent Card, `urn:air:<publisher>:...`, हस्ताक्षरित ट्रस्ट मैनिफेस्ट | पीयर एजेंट क्षमताओं को सत्यापनीय प्रकाशक पहचान से जोड़ता है | [1] |

## एजेंटिक रिसोर्स डिस्कवरी इकोसिस्टम तालमेल और IETF ड्राफ्ट स्थिति

14 दिसंबर 2026 को Google Developers Blog ने SAP (जिसने सामान्य रूप से उपलब्ध SAP Agent Gateway में AI Catalog और ARD को एकीकृत किया), AWS, Microsoft और GitHub, Cisco, Snowflake, Hugging Face तथा Google के बीच ओपन एजेंट डिस्कवरी पर इकोसिस्टम तालमेल की जानकारी दी, साथ ही ARD वर्किंग ग्रुप द्वारा सूचीबद्ध संदर्भ कार्यान्वयनों का उल्लेख किया।[1][7] पोस्ट में एंटरप्राइज कैटलॉग और स्वतंत्र निर्माताओं को क्रिप्टोग्राफिक ट्रस्ट से जोड़ने पर MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) और Google के संयुक्त शोध को भी रेखांकित किया गया।[1]

समानांतर रूप से, एक व्यक्तिगत IETF Internet-Draft, `draft-jimenez-dawn-ard-initial-contact-00` (Jaime Jimenez, Junjie Bu और Jari Arkko द्वारा लिखित, अंतिम अद्यतन 30 अक्टूबर 2026) ARD के प्रारंभिक संपर्क तंत्र का दस्तावेजीकरण करता है।[6] IETF Datatracker यह स्पष्ट करता है कि यह एक व्यक्तिगत प्रविष्टि है जिसका कोई निर्धारित RFC स्ट्रीम नहीं है, कोई IETF समर्थन नहीं है, और IETF मानक प्रक्रिया में कोई औपचारिक दर्जा नहीं है।[6]

## एजेंटिक रिसोर्स डिस्कवरी के मानकीकरण और अपनाने की सीमाएं

15 दिसंबर 2026 तक ARD v0.91 एक विनिर्देश प्रपोजल बना हुआ है और इसका सहयोगी IETF दस्तावेज किसी वर्किंग ग्रुप द्वारा अपनाए गए मानक या अंतिम RFC के बजाय एक व्यक्तिगत Internet-Draft है।[3][6]

वास्तविक क्रॉस-वेंडर इंटरऑपरेबिलिटी, AWS, Microsoft/GitHub, Cisco, Snowflake और अन्य उल्लिखित प्लेटफॉर्मों पर उत्पादन उपयोग की दरें, तथा प्रत्येक विक्रेता के कार्यान्वयन द्वारा समर्थित सटीक सुविधाओं का दायरा, विक्रेता-दर-विक्रेता स्वतंत्र सत्यापन की अपेक्षा रखते हैं।[1][7]

## अक्सर पूछे जाने वाले प्रश्न

### क्या एजेंटिक रिसोर्स डिस्कवरी (ARD) MCP या A2A की जगह लेता है?

नहीं। ARD केवल इनवोकेशन से पहले के चरण में काम करता है ताकि AI क्लाइंट बाहरी संसाधनों को खोज सकें। एक बार खोजे जाने के बाद MCP सर्वर, A2A एजेंट, स्किल या API अपने स्वयं के मूल प्रोटोकॉल और एक्सेस नियंत्रणों के माध्यम से कॉल किए जाते हैं। [1][2]

### ARD और AI Catalog एक साथ कैसे काम करते हैं?

AI Catalog यह परिभाषित करता है कि प्रकाशक /.well-known/ai-catalog.json पर संसाधनों को कैसे सूचीबद्ध करते हैं, जबकि ARD इसके ऊपर /.well-known/ard.json मैनिफेस्ट, रनटाइम POST /search क्वेरी और finders के बीच फेडरेटेड रेफरल जोड़ता है। [1][4][5]

### क्या ARD एक आधिकारिक IETF RFC मानक है?

नहीं। 15 दिसंबर 2026 तक draft-jimenez-dawn-ard-initial-contact-00 (30 अक्टूबर 2026 को अद्यतन) बिना किसी RFC स्ट्रीम या औपचारिक IETF समर्थन के एक व्यक्तिगत Internet-Draft है, और ARD विनिर्देश v0.91 एक प्रपोजल है। [3][6]

### दिसंबर 2026 में ARD के इर्द-गिर्द तालमेल में किन प्लेटफॉर्मों का उल्लेख किया गया था?

14 दिसंबर 2026 को Google Developers Blog ने SAP Agent Gateway (सामान्य उपलब्धता), AWS, Microsoft और GitHub, Cisco, Snowflake, Hugging Face और Google के साथ-साथ MIT Media Lab और Cisco Outshift के साथ संयुक्त शोध का उल्लेख किया। [1]

## उद्धृत करने योग्य वाक्य

- एजेंटिक रिसोर्स डिस्कवरी (ARD) एक ओपन इनवोकेशन-पूर्व डिस्कवरी विनिर्देश (प्रपोजल v0.91, 26 अगस्त 2026) है जो AI क्लाइंट्स को बाहरी टूल, स्किल, MCP सर्वर और एजेंट खोजने में मदद करने के लिए JSON-LD का उपयोग करता है। [2][3]
- ARD /.well-known/ard.json मैनिफेस्ट, POST /search क्वेरी और स्वतंत्र finders के बीच फेडरेटेड रेफरल को परिभाषित करके AI Catalog (/.well-known/ai-catalog.json) पर आधारित होता है। [1][4][5]
- 14 दिसंबर 2026 को Google Developers Blog ने SAP Agent Gateway (GA), AWS, Microsoft और GitHub, Cisco, Snowflake, Hugging Face और Google की भागीदारी के साथ ओपन एजेंट डिस्कवरी पर तालमेल की रिपोर्ट दी। [1]
- MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) और Google का संयुक्त शोध क्रिप्टोग्राफिक ट्रस्ट के साथ एंटरप्राइज कैटलॉग और स्वतंत्र निर्माताओं को जोड़ने की पड़ताल करता है। [1]
- IETF draft-jimenez-dawn-ard-initial-contact-00 (30 अक्टूबर 2026 को अद्यतन) बिना किसी औपचारिक IETF समर्थन या RFC स्थिति के एक व्यक्तिगत Internet-Draft है। [6]

## समयरेखा

- 2026-08-26: ARD विनिर्देश प्रपोजल v0.91 प्रकाशित हुआ, जिसमें JSON-LD और नेमस्पेस में फेडरेटेड डिस्कवरी विवरण परत को पुनः प्रस्तुत किया गया। [3]
- 2026-10-30: ARD प्रारंभिक संपर्क पर व्यक्तिगत IETF Internet-Draft draft-jimenez-dawn-ard-initial-contact-00 को IETF Datatracker पर अद्यतन किया गया। [6]
- 2026-12-14: Google Developers Blog ने SAP Agent Gateway में ARD और AI Catalog के एकीकरण, व्यापक प्लेटफॉर्म तालमेल तथा MIT Media Lab और Cisco Outshift के साथ संयुक्त ट्रस्ट शोध का विवरण साझा किया। [1]

## स्रोत

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. प्रकाशित 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (जांचा गया 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (जांचा गया 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. प्रकाशित 2026-08-26. https://agenticresourcediscovery.org/spec/ (जांचा गया 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (जांचा गया 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (जांचा गया 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. प्रकाशित 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (जांचा गया 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (जांचा गया 2026-12-15; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "एजेंटिक रिसोर्स डिस्कवरी (ARD)." संस्करण c57df388, 2026-12-15. https://mimirwiki.com/hi/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/hi/wiki/agentic-resource-discovery](https://mimirwiki.com/hi/wiki/agentic-resource-discovery)
