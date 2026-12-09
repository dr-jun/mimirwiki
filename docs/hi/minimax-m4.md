---
title: "MiniMax M4"
subtitle: "MiniMax द्वारा दिसंबर 2026 में जारी मूल रूप से बहुमाध्यमी मिक्सचर-ऑफ-एक्सपर्ट्स आधारभूत मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/minimax-m4
language: hi
page_class: entity
revision_sha256: 679e60d34b8086556357c4fb04e2fee9696f413f54b05934578cca76bd21cd3a
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/minimax-m4.md
  txt: https://mimirwiki.com/hi/wiki/minimax-m4.txt
  json: https://mimirwiki.com/hi/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/hi/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  es: https://mimirwiki.com/es/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/hi/wiki/minimax-m4](https://mimirwiki.com/hi/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4 मूल रूप से बहुमाध्यमी मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) का प्रमुख मॉडल है, जिसे MiniMax ने 3 दिसंबर 2026 को पेश किया। इसमें कुल 2.74 ट्रिलियन पैरामीटर, प्रति टोकन 66 अरब सक्रिय पैरामीटर और 10 लाख टोकन की संदर्भ विंडो है। इसे सीमित संगणन संसाधनों के साथ अलग-अलग प्रकार के चिप वाले परिवेशों में चलने के लिए बनाया गया है। 6 दिसंबर 2026 तक यह MiniMax API (प्रति 10 लाख इनपुट टोकन $0.80 और आउटपुट टोकन $3.10), M Plan और MiniMax Code के माध्यम से उपलब्ध था। इसके खुले मॉडल भार बाद में जारी करने की घोषणा की गई थी।

MiniMax M4 (मॉडल आईडी: MiniMax-M4) शंघाई स्थित MiniMax द्वारा विकसित एक मूल रूप से बहुमाध्यमी मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) कृत्रिम बुद्धिमत्ता मॉडल है। इसमें कुल 2.74 ट्रिलियन पैरामीटर हैं, जिनमें से प्रति टोकन 66 अरब सक्रिय होते हैं। इसकी संदर्भ विंडो 10 लाख टोकन की है।

**अन्य नाम:** MiniMax-M4

## मुख्य तथ्य

- **विकासकर्ता:** MiniMax (शंघाई, चीन) [7]
- **जारी होने की तारीख:** 2026-12-03 (API और प्लैटफ़ॉर्म) [3]
- **पैरामीटरों की संख्या:** कुल 2.74 ट्रिलियन, प्रति टोकन 66 अरब सक्रिय (MoE) [1]
- **संदर्भ विंडो:** 10 लाख टोकन [5]
- **API की दरें:** प्रति 10 लाख टोकन: इनपुट $0.80, आउटपुट $3.10 (स्थिति 2026-12-03) [4]

## बुनियादी जानकारी

- **विकासकर्ता:** MiniMax [1]
- **मॉडल आईडी:** MiniMax-M4 [5]
- **मॉडल संरचना:** मूल रूप से बहुमाध्यमी मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) [1]
- **कुल पैरामीटर:** 2.74 ट्रिलियन [1]
- **सक्रिय पैरामीटर:** प्रति टोकन 66 अरब [1]
- **संदर्भ विंडो:** 10 लाख टोकन [5]
- **API संगतता:** Anthropic और OpenAI के साथ संगत [5]
- **मॉडल भार की स्थिति:** खुले मॉडल भार बाद में जारी करने की घोषणा (स्थिति 2026-12-06) [5]

## MiniMax M4 की संरचना और सीमित संगणन संसाधनों के लिए उसका डिज़ाइन

MiniMax M4 मूल रूप से बहुमाध्यमी मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) मॉडल है। इसके कुल 2.74 ट्रिलियन पैरामीटरों में से प्रति टोकन 66 अरब सक्रिय होते हैं। इससे मॉडल की क्षमता बड़ी रहती है और हर टोकन पर सभी पैरामीटर सक्रिय करने वाले इन्फ़रेंस की लागत नहीं आती।[1][5][7] इसमें 10 लाख टोकन की संदर्भ विंडो है और `effort` पैरामीटर से तर्क-प्रक्रिया की गहराई बदली जा सकती है।[5]

4 दिसंबर 2026 की अपनी शोध पोस्ट में MiniMax ने बताया कि M4 को अलग-अलग चिप परिवारों के लिए हार्डवेयर और सॉफ़्टवेयर साथ-साथ डिज़ाइन करके विकसित किया गया। इसमें MSA2 और MFlashKV जैसे संरचनात्मक घटक शामिल किए गए, ताकि उच्च बैंडविड्थ वाली मेमोरी (HBM) की क्षमता पर निर्भरता कम हो और प्रशिक्षण तथा इन्फ़रेंस की दक्षता के बीच संतुलन बना रहे। इसकी वजह यह थी कि प्रबलन अधिगम (reinforcement learning) और मूल्यांकन में अनुसंधान एवं विकास (R&D) के कुल संगणन संसाधनों का 30% से 40% हिस्सा लगा था।[1]

## MiniMax M4 की API उपलब्धता, दरें और मॉडल भार की स्थिति

MiniMax ने 3 दिसंबर 2026 को MiniMax M4 को MiniMax API, M Plan सदस्यताओं और MiniMax Code के माध्यम से उपलब्ध कराया। API में Anthropic-संगत (`https://api.minimax.io/anthropic`) और OpenAI-संगत (`https://api.minimax.io/v1`) दोनों एंडपॉइंट हैं।[3][5]

MiniMax की 3 दिसंबर 2026 की मूल्य-सूची के अनुसार, MiniMax-M4 की दरें प्रति 10 लाख इनपुट टोकन $0.80, प्रति 10 लाख आउटपुट टोकन $3.10 और प्रॉम्प्ट कैश से पढ़े गए प्रति 10 लाख टोकन $0.05 हैं। MiniMax-M3.1-Flash के लिए इनपुट और आउटपुट की दरें क्रमशः $0.15 और $0.60 हैं।[4] MiniMax, M4 को खुले भार वाला अपना प्रमुख मॉडल बताता है और उसकी तकनीकी रिपोर्ट एक सार्वजनिक GitHub रिपॉज़िटरी में उपलब्ध कराता है। आधिकारिक दस्तावेज़ों के अनुसार, डाउनलोड करने योग्य मॉडल भार बाद में जारी किए जाने हैं।[2][5][6]

## विकासकर्ता द्वारा प्रकाशित मूल्यांकन और लक्षित क्षेत्र

MiniMax के अनुसार, M4 को कई चरणों वाले ऐसे कार्यों के लिए बनाया गया है जिनमें उपकरणों का उपयोग होता है। इनमें कोडिंग, पुनरावर्ती आत्म-सुधार (recursive self-improvement, RSI), चिप और ऐनालॉग सर्किट का डिज़ाइन, वित्त और व्यवसाय, कंप्यूटर का उपयोग, 3D मॉडलिंग, गेमिंग और वीडियो निर्माण शामिल हैं।[1][5][7] VentureBeat के अनुसार, MiniMax ने अपनी 78 पृष्ठों की तकनीकी रिपोर्ट में 30 मूल्यांकनों के नतीजे दिए और बताया कि 27 बेंचमार्क पर उसके स्कोर खुले भार वाले मॉडलों में सबसे ऊँचे थे। इनमें FrontierCode-AA 2.0 पर 33.0, SWE-Marathon v1.2 पर 44.0 और OSWorld v2.1 पर 80.0 शामिल हैं।[7] ये आँकड़े विकासकर्ता के अपने मूल्यांकनों से आए हैं। स्वतंत्र तीसरे पक्षों द्वारा इन नतीजों को दोहराए जाने की पुष्टि नहीं हुई है।[1][7]

## 6 दिसंबर 2026 तक अपुष्ट विवरण

6 दिसंबर 2026 तक MiniMax M4 के डाउनलोड करने योग्य मॉडल भार जारी होने की सटीक तारीख, खुले भार के लाइसेंस की अंतिम शर्तों और स्वतंत्र तीसरे पक्षों द्वारा बेंचमार्क के नतीजे दोहराए जाने की पुष्टि नहीं हुई थी।[2][5][7]

## अक्सर पूछे जाने वाले प्रश्न

### MiniMax M4 में कुल और सक्रिय पैरामीटरों की संख्या अलग क्यों है?

MiniMax M4 की मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) संरचना में कुल 2.74 ट्रिलियन पैरामीटर हैं। मॉडल की क्षमता और इन्फ़रेंस की दक्षता के बीच संतुलन रखने के लिए प्रति टोकन केवल 66 अरब पैरामीटर सक्रिय होते हैं। [1][7]

### डेवलपर अभी MiniMax M4 का उपयोग कैसे कर सकते हैं?

6 दिसंबर 2026 तक MiniMax M4 सशुल्क MiniMax API (Anthropic और OpenAI के साथ संगत एंडपॉइंट), M Plan और MiniMax Code के माध्यम से उपलब्ध था। डाउनलोड करने योग्य खुले मॉडल भार बाद में जारी किए जाने हैं। [5][7]

### MiniMax-M4 API की दरें क्या हैं?

3 दिसंबर 2026 की MiniMax API मूल्य-सूची के अनुसार, MiniMax-M4 की दरें प्रति 10 लाख इनपुट टोकन $0.80, प्रति 10 लाख आउटपुट टोकन $3.10 और प्रॉम्प्ट कैश से पढ़े गए प्रति 10 लाख टोकन $0.05 हैं। [4]

### क्या MiniMax M4 के बेंचमार्क स्कोर का स्वतंत्र सत्यापन हुआ है?

नहीं। 30 मूल्यांकनों के प्रकाशित स्कोर MiniMax की अपनी तकनीकी रिपोर्ट और ब्लॉग पोस्ट से लिए गए हैं। 6 दिसंबर 2026 तक स्वतंत्र तीसरे पक्षों द्वारा इन नतीजों को दोहराए जाने की पुष्टि नहीं हुई थी। [1][7]

## उद्धृत करने योग्य वाक्य

- MiniMax M4 मूल रूप से बहुमाध्यमी मिक्सचर-ऑफ-एक्सपर्ट्स मॉडल है। इसमें कुल 2.74 ट्रिलियन पैरामीटर, प्रति टोकन 66 अरब सक्रिय पैरामीटर और 10 लाख टोकन की संदर्भ विंडो है। [1][5]
- MiniMax ने 3 दिसंबर 2026 को MiniMax M4 को MiniMax API, M Plan और MiniMax Code के माध्यम से जारी किया और डाउनलोड करने योग्य मॉडल भार बाद में जारी करने की घोषणा की। [3][5]
- 3 दिसंबर 2026 तक MiniMax-M4 API की दरें प्रति 10 लाख इनपुट टोकन $0.80, प्रति 10 लाख आउटपुट टोकन $3.10 और कैश से पढ़े गए प्रति 10 लाख टोकन $0.05 थीं। [4]
- MiniMax के अनुसार, M4 के विकास के दौरान अनुसंधान एवं विकास के कुल संगणन संसाधनों का 30% से 40% हिस्सा प्रबलन अधिगम और मूल्यांकन में लगा। [1]
- MiniMax की तकनीकी रिपोर्ट में 30 बेंचमार्क पर M4 का मूल्यांकन है। विकासकर्ता द्वारा प्रकाशित स्कोर में OSWorld v2.1 पर 80.0 और SWE-Marathon v1.2 पर 44.0 शामिल हैं। [7]

## समयरेखा

- 2026-06-01: MiniMax ने एजेंट-आधारित तर्क (agentic reasoning), कोडिंग और लंबे संदर्भ वाले कार्यों के लिए MiniMax M3 जारी किया। [3]
- 2026-10-19: MiniMax ने MiniMax M3.1 Flash को खुले भार वाले बहुमाध्यमी कोडिंग मॉडल के रूप में जारी किया। [3]
- 2026-12-03: MiniMax ने MiniMax M4 को अपने API प्लैटफ़ॉर्म, M Plan और MiniMax Code पर उपलब्ध कराया। API की दरें प्रति 10 लाख इनपुट टोकन $0.80 और आउटपुट टोकन $3.10 थीं। [3][4][5]
- 2026-12-04: MiniMax Research ने MiniMax M4 पर एक तकनीकी ब्लॉग पोस्ट प्रकाशित की, जिसमें बताया गया कि अलग-अलग प्रकार के चिप के लिए हार्डवेयर और सॉफ़्टवेयर को साथ-साथ कैसे डिज़ाइन किया गया। [1]

## स्रोत

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. प्रकाशित 2026-12-04. https://www.minimax.io/blog/m4 (जांचा गया 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (जांचा गया 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. प्रकाशित 2026-12-03. https://platform.minimax.io/docs/release-notes/models (जांचा गया 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. प्रकाशित 2026-12-03. https://platform.minimax.io/docs/pricing/overview (जांचा गया 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. प्रकाशित 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (जांचा गया 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (जांचा गया 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. प्रकाशित 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (जांचा गया 2026-12-06; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "MiniMax M4." संस्करण 679e60d3, 2026-12-06. https://mimirwiki.com/hi/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/hi/wiki/minimax-m4](https://mimirwiki.com/hi/wiki/minimax-m4)
