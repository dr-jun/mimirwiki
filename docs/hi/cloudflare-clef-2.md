---
title: "Clef 2 (Cloudflare)"
subtitle: "Workers AI पर Cloudflare का दूसरी पीढ़ी का ओपन-वेट मल्टीमॉडल डिसीजन मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
language: hi
page_class: entity
revision_sha256: 748adcb7b9c50369247541d9aa9f661a6a519bfd94b57c5e26dd5812d7d75b02
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/hi/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/hi/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/hi/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/hi/wiki/cloudflare-clef-2](https://mimirwiki.com/hi/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> 11 दिसंबर 2026 को Cloudflare द्वारा जारी Clef 2, Qwen4 मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) बैकबोन पर आधारित है और इसके ओपन वेट्स Hugging Face पर Apache 2.0 लाइसेंस के तहत उपलब्ध हैं। यह पहली पीढ़ी के Clef के समान System One API और $0.24 प्रति मिलियन इनपुट टोकन (आउटपुट टोकन के लिए शून्य शुल्क) मूल्य निर्धारण का उपयोग करता है, 65,536-टोकन कॉन्टेक्स्ट विंडो में मल्टीमॉडल इनपुट को प्रति अनुरोध 4 से बढ़ाकर अधिकतम 32 छवियों तक ले जाता है, और वर्गीकरण, रूटिंग, टूल कॉलिंग तथा संरचित तर्क कार्यभार के लिए लक्षित है।

Clef 2 (@cf/cloudflare/clef-2) Cloudflare का दूसरी पीढ़ी का ओपन-वेट मल्टीमॉडल डिसीजन मॉडल है, जिसे 11 दिसंबर 2026 को Workers AI पर जारी किया गया ताकि प्रति अनुरोध टेक्स्ट, JSON और अधिकतम 32 छवियों का मूल्यांकन करके एक ही पास में पूर्वनिर्धारित विकल्पों की टाइप्ड प्रायिकताएं लौटाई जा सकें।

**अन्य नाम:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## मुख्य तथ्य

- **डेवलपर:** Cloudflare [1]
- **रिलीज़ तिथि:** 11 दिसंबर 2026 [1]
- **Workers AI मॉडल ID:** @cf/cloudflare/clef-2 [2]
- **आर्किटेक्चर और लाइसेंस:** Qwen4 MoE; Apache 2.0 ओपन वेट्स [1]
- **Workers AI मूल्य:** $0.24 / 1M इनपुट टोकन ($0 आउटपुट) (स्थिति 2026-12-13) [2]

## बुनियादी जानकारी

- **डेवलपर:** Cloudflare [1]
- **मॉडल ID:** @cf/cloudflare/clef-2 [2]
- **बैकबोन:** Qwen4 मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) [1]
- **लाइसेंस:** Apache 2.0 [3]
- **कॉन्टेक्स्ट विंडो:** 65,536 टोकन [2]
- **छवि सीमा:** प्रति अनुरोध अधिकतम 32 छवियां [1]

## मॉडल आर्किटेक्चर और रिलीज़

Cloudflare ने 1 अक्टूबर 2026 को पहली पीढ़ी के Clef और Clef-flash डिसीजन मॉडल लॉन्च करने के बाद 11 दिसंबर 2026 को Clef 2 (`@cf/cloudflare/clef-2`) पेश किया।[1][4] मुक्त-रूप गद्य उत्पन्न करने वाले ओपन-एंडेड चैट मॉडलों के विपरीत, डिसीजन मॉडल एक स्टेट (टेक्स्ट, JSON, या छवियां) और टाइप्ड प्रश्नों का स्कीमा स्वीकार करता है तथा एक ही पास में प्रत्येक अनुमत विकल्प पर प्रायिकता वितरण लौटाता है।[2][5]

Clef 2 अब Qwen4 मिक्सचर-ऑफ-एक्सपर्ट्स (`qwen4_moe`) बैकबोन पर आधारित है और Apache 2.0 लाइसेंस के तहत Hugging Face (`Cloudflare/clef-2`) पर ओपन वेट्स के रूप में प्रकाशित है, साथ ही Cloudflare Workers AI (शून्य डेटा प्रतिधारण के साथ) पर होस्टेड रूप में और OpenRouter के माध्यम से तृतीय-पक्ष रूटिंग द्वारा भी उपलब्ध है।[1][2][3][7]

## मल्टीमॉडल इनपुट, API सीमाएं और बिलिंग

Clef 2 पहली पीढ़ी के Clef के समान System One डिसीजन-मॉडल API का उपयोग करता है और 65,536-टोकन कॉन्टेक्स्ट विंडो का समर्थन करता है।[1][2][5] फ़ोटो, दस्तावेज़ पृष्ठों या स्क्रीनशॉट के साझा सेट का मूल्यांकन करते समय इसकी मल्टीमॉडल क्षमता पहली पीढ़ी के Clef की 4 छवियों से बढ़कर प्रति अनुरोध अधिकतम 32 छवियों तक पहुंच जाती है, जबकि प्रत्येक छवि के लिए अलग उत्तर आवश्यक होने पर Cloudflare का लॉन्च नोट 12 छवियों की सीमा की सलाह देता है।[1][2] डिसीजन-मॉडल API एक ही अनुरोध में अधिकतम 64 प्रश्नों का समर्थन करता है।[5]

Workers AI पर, Clef 2 की कीमत $0.24 प्रति मिलियन इनपुट टोकन है और आउटपुट टोकन के लिए कोई शुल्क नहीं है।[1][2][6] छवियों को 32 पिक्सेल के गुणकों में रीसाइज़ किया जाता है (लगभग 65,000 पिक्सेल से 1 मेगापिक्सेल के बीच स्केल करके) और प्रति छवि 1,024 टोकन की अधिकतम सीमा के साथ 32x32-पिक्सेल पैच और 3 बाउंड्री टोकन के रूप में बिल किया जाता है।[2]

## विक्रेता बेंचमार्क और गति के दावे

11 दिसंबर 2026 के अपने रिलीज़ चेंजलॉग में, Cloudflare ने बताया कि Clef 2 आमतौर पर लगभग 100 मिलीसेकंड में उत्तर देता है और लंबे इनपुट पर पहली पीढ़ी के Clef की तुलना में 2.7 गुना तक तेज़ी से चलता है।[1] Cloudflare द्वारा प्रकाशित बेंचमार्क सूची में, Clef 2 ने वर्गीकरण, तर्क और टूल कॉलिंग में पहली पीढ़ी के Clef पर बढ़त दर्ज की, जिसमें BFCL case exact पर 99.4, When2Call सटीकता पर 96.7 (72.5 से ऊपर), PhishNChips सटीकता पर 99.8 (79.4 से ऊपर), MMLU-Pro सटीकता पर 91.0 (66.0 से ऊपर) और MuSR सटीकता पर 94.9 (83.8 से ऊपर) शामिल हैं।[1]

Cloudflare ने चयनित मूल्यांकनों पर Clef 2 की तुलना Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 और Google Gemini Decision 1 जैसे प्रतिस्पर्धी डिसीजन मॉडलों से भी की।[1]

## स्वतंत्र सत्यापन का दायरा

लॉन्च के समय प्रकाशित सभी विलंबता आंकड़े (~100 ms सामान्य प्रतिक्रिया, लंबे इनपुट पर 2.7x तक गति वृद्धि) और बेंचमार्क स्कोर Cloudflare के अपने मूल्यांकन सूट से आए हैं।[1] 13 दिसंबर 2026 तक, उत्पादन कार्यभार, भिन्न छवि संख्याओं और वास्तविक ट्रैफ़िक भार पर स्वतंत्र तृतीय-पक्ष बेंचमार्क की पुष्टि नहीं हुई है, और वास्तविक सटीकता तथा विलंबता कार्य डिज़ाइन और अनुरोध आकार पर निर्भर करती है।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### Cloudflare Clef 2 क्या है?

Clef 2 (@cf/cloudflare/clef-2) Workers AI पर Cloudflare का दूसरी पीढ़ी का ओपन-वेट मल्टीमॉडल डिसीजन मॉडल है, जो टेक्स्ट, JSON और अधिकतम 32 छवियों को पढ़ता है तथा एक ही पास में टाइप्ड प्रश्नों के लिए विकल्प प्रायिकताएं लौटाता है। [1][2]

### Clef 2 किस आर्किटेक्चर और लाइसेंस का उपयोग करता है?

Clef 2 Qwen4 मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) बैकबोन पर बना है और इसके वेट्स Hugging Face पर Apache 2.0 लाइसेंस के तहत जारी किए गए हैं। [1][3]

### Cloudflare Workers AI पर Clef 2 की कीमत कितनी है?

13 दिसंबर 2026 तक, Workers AI पर Clef 2 की कीमत $0.24 प्रति मिलियन इनपुट टोकन है और आउटपुट टोकन के लिए कोई शुल्क नहीं है; इनपुट छवियों को प्रति छवि अधिकतम 1,024 टोकन की सीमा के साथ इनपुट टोकन में परिवर्तित किया जाता है। [2][6]

### Clef 2 एक अनुरोध में कितनी छवियां प्रोसेस कर सकता है?

Clef 2 प्रति अनुरोध अधिकतम 32 छवियां स्वीकार करता है (पहली पीढ़ी के Clef में 4 थीं), जबकि प्रति छवि अलग उत्तर आवश्यक होने पर Cloudflare का लॉन्च नोट प्रति अनुरोध अधिकतम 12 छवियों का उपयोग करने का मार्गदर्शन देता है। [1][2]

## उद्धृत करने योग्य वाक्य

- Cloudflare ने 11 दिसंबर 2026 को Workers AI पर Qwen4 मिक्सचर-ऑफ-एक्सपर्ट्स बैकबोन पर आधारित Clef 2 (@cf/cloudflare/clef-2) को Hugging Face पर Apache 2.0 ओपन वेट्स के साथ जारी किया। [1][2][3]
- Clef 2 65,536-टोकन कॉन्टेक्स्ट विंडो और प्रति अनुरोध अधिकतम 32 छवियों (प्रति छवि अलग उत्तर के लिए 12 छवियों के उल्लेख के साथ) का समर्थन करता है, जबकि डिसीजन-मॉडल API प्रति अनुरोध अधिकतम 64 प्रश्नों को संभालता है। [1][2][5]
- Workers AI Clef 2 का बिल $0.24 प्रति मिलियन इनपुट टोकन की दर से करता है जिसमें आउटपुट-टोकन शुल्क शून्य है, और प्रत्येक टोकनाइज्ड छवि को 1,024 इनपुट टोकन पर सीमित रखता है। [1][2][6]
- Cloudflare के लॉन्च बेंचमार्क लगभग 100 ms की सामान्य विलंबता तथा When2Call, PhishNChips, MMLU-Pro और MuSR जैसे कार्यों पर पहली पीढ़ी के Clef की तुलना में बड़े सटीकता लाभ की रिपोर्ट करते हैं। [1]

## समयरेखा

- 2026-10-01: Cloudflare ने Workers AI पर अपने पहली पीढ़ी के ओपन-वेट डिसीजन मॉडल, Clef और Clef-flash पेश किए। [4]
- 2026-12-08: Cloudflare ने Apache 2.0 लाइसेंस के तहत Hugging Face पर Cloudflare/clef-2 ओपन-वेट मॉडल रिपॉजिटरी बनाई। [3]
- 2026-12-11: Cloudflare ने Qwen4 MoE बैकबोन, 32-छवि समर्थन और OpenRouter लिस्टिंग के साथ Workers AI पर Clef 2 (@cf/cloudflare/clef-2) लॉन्च किया। [1][2][7]

## स्रोत

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. प्रकाशित 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (जांचा गया 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (जांचा गया 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). प्रकाशित 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (जांचा गया 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. प्रकाशित 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (जांचा गया 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. प्रकाशित 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (जांचा गया 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. प्रकाशित 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (जांचा गया 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. प्रकाशित 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (जांचा गया 2026-12-13; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Clef 2 (Cloudflare)." संस्करण 748adcb7, 2026-12-13. https://mimirwiki.com/hi/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/hi/wiki/cloudflare-clef-2](https://mimirwiki.com/hi/wiki/cloudflare-clef-2)
