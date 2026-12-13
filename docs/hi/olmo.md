---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Allen Institute for AI का ओपन लैंग्वेज मॉडल परिवार जो वेट्स, प्रशिक्षण डेटा और कोड जारी करता है"
canonical_url: https://mimirwiki.com/hi/wiki/olmo
language: hi
page_class: entity
revision_sha256: a11cd32a1f960a77afa47a6cb1e7c7e98dd98361c7f572308134cf9476509afd
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/olmo.md
  txt: https://mimirwiki.com/hi/wiki/olmo.txt
  json: https://mimirwiki.com/hi/wiki/olmo.json
  jsonld: https://mimirwiki.com/hi/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/hi/wiki/olmo](https://mimirwiki.com/hi/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> फरवरी 2024 के एक शोध पत्र में पहली बार प्रस्तुत Olmo परिवार को Ai2 द्वारा ओपन वेट्स, Dolma प्रशिक्षण डेटा और प्रशिक्षण कोड के साथ विकसित किया गया है। 10 दिसंबर 2026 को NeurIPS में Ai2 और Google Cloud ने अगली पीढ़ी के Olmo की प्रारंभिक झलक साझा की: यह 72.6 बिलियन कुल और 4.1 बिलियन सक्रिय पैरामीटर वाला मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) मॉडल है, जिसे 3,072 Google Cloud TPU v4 चिप्स पर 17.8 दिनों में 14 ट्रिलियन टोकन पर प्री-ट्रेन किया गया है; इसका पोस्ट-प्रशिक्षण जारी है और 2027 की शुरुआत में इसे जारी करने का लक्ष्य है।

Olmo (Open Language Model, मूल रूप से OLMo लिखा गया) Allen Institute for AI (Ai2) द्वारा विकसित ओपन लैंग्वेज मॉडल का एक परिवार है, जो पुनरुत्पादनीय भाषा-मॉडल विज्ञान को समर्थन देने के लिए मॉडल वेट्स के साथ प्रशिक्षण डेटा, प्रशिक्षण कोड और मूल्यांकन विधियां भी जारी करता है।

**अन्य नाम:** Olmo, OLMo, Open Language Model

## मुख्य तथ्य

- **विकासकर्ता:** Allen Institute for AI (Ai2) [1]
- **पहला शोध पत्र:** 1 फरवरी 2024 (arXiv:2402.00838) [4]
- **अगली पीढ़ी की संरचना:** 72.6B कुल / 4.1B सक्रिय MoE (स्थिति 2026-12-10) [1]
- **TPU प्री-प्रशिक्षण:** 17.8 दिनों में 14T टोकन (3,072 TPU v4) [1]
- **लक्षित रिलीज़:** 2027 की शुरुआत (पोस्ट-प्रशिक्षण जारी) (स्थिति 2026-12-13) [1]

## बुनियादी जानकारी

- **विकासकर्ता:** Allen Institute for AI (Ai2) [1]
- **प्रारंभिक रिलीज़:** फरवरी 2024 (OLMo शोध पत्र) [4]
- **ओपन घटक:** वेट्स, Dolma डेटा, प्रशिक्षण कोड [1]
- **अगली पीढ़ी के पैरामीटर:** 72.6B कुल / प्रति टोकन 4.1B सक्रिय [1]
- **प्रशिक्षण हार्डवेयर:** 3,072 Google Cloud TPU v4 चिप्स [1]
- **वर्तमान चरण:** पोस्ट-प्रशिक्षण (लक्ष्य 2027 की शुरुआत) (स्थिति 2026-12-13) [1]

## ओपन-साइंस मिशन और मॉडल वंश

Allen Institute for AI (Ai2) ने वाणिज्यिक भाषा मॉडलों के बढ़ते बंद स्वरूप के जवाब में 1 फरवरी 2024 के एक शोध पत्र (`arXiv:2402.00838`) में OLMo (Open Language Model) पेश किया, जिसमें मॉडल वेट्स के साथ प्रशिक्षण डेटा (Dolma), प्रशिक्षण कोड और मूल्यांकन सूट जारी किए गए।[1][3][4] फरवरी 2024 के बाद से प्रत्येक Olmo रिलीज़ में ये सभी घटक शामिल रहे हैं ताकि बाहरी शोधकर्ता डेटा का ऑडिट कर सकें, प्रशिक्षण को दोहरा सकें और मॉडल के व्यवहार का प्रत्यक्ष अध्ययन कर सकें।[1][3]

TPU पर नई पीढ़ी को प्रशिक्षित करने से पहले, Google Cloud ने सितंबर 2026 में दिखाया कि वह MaxText का उपयोग करके Cloud TPU पर Olmo 3 7B के प्री-प्रशिक्षण और मध्य-प्रशिक्षण को दोहरा सकता है, जो Ai2 के मूल PyTorch परिणामों से मेल खाता था और Olmo विधि की पोर्टेबिलिटी को प्रमाणित करता था।[1][7]

## दिसंबर 2026 की अगली पीढ़ी का MoE आर्किटेक्चर

10 दिसंबर 2026 को अटलांटा में आयोजित NeurIPS में Ai2 और Google Cloud ने Olmo के अगले संस्करण के प्रारंभिक विवरण साझा किए।[1][2][6] यह मॉडल मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) आर्किटेक्चर का उपयोग करता है जिसमें 72.6 बिलियन कुल पैरामीटर और प्रति टोकन 4.1 बिलियन सक्रिय पैरामीटर हैं: प्रत्येक MoE परत हर टोकन को 256 राउटेड एक्सपर्ट्स में से 8 तक और एक साझा एक्सपर्ट तक भेजती है जो प्रत्येक टोकन को प्रोसेस करता है।[1]

Olmo Hybrid पर आधारित यह आर्किटेक्चर 7:1 के हाइब्रिड अटेंशन अनुपात में दो अटेंशन तंत्रों को जोड़ता है, जिसमें प्रत्येक आठवीं परत पिछले टोकनों पर पूर्ण अटेंशन लागू करती है।[1] Ai2 के प्रारंभिक मूल्यांकनों में, प्री-ट्रेन्ड मॉडल ने लगभग 70% कम प्रशिक्षण कंप्यूट का उपयोग करते हुए Olmo 3 32B के बराबर या उससे बेहतर प्रदर्शन किया।[1]

## Google Cloud TPU v4 प्री-प्रशिक्षण चरण

Ai2 ने मॉडल आर्किटेक्चर, Dolma प्रशिक्षण डेटा, प्रशिक्षण विधि और मूल्यांकन तैयार किए, जबकि Google Cloud ने TPU v4 हार्डवेयर उपलब्ध कराया और JAX, MaxText, Cloud Pathways (768 होस्ट पर सिंगल-कंट्रोलर), Pallas कस्टम कर्नेल तथा Google Kubernetes Engine (GKE) में हार्डवेयर-सचेत सह-डिज़ाइन पर सहयोग किया।[1][5]

3,072 Google Cloud TPU v4 चिप्स के एकल स्लाइस का उपयोग करते हुए टीम ने 17.8 दिनों (422 वास्तविक घंटों) में 14 ट्रिलियन टोकन पर मॉडल को प्री-ट्रेन किया।[1] इन 422 घंटों में से 406.5 घंटे (96.3%) प्रशिक्षण चरणों में, 7.0 घंटे (1.7%) चेकपॉइंटिंग और मूल्यांकन में, और 8.4 घंटे (2.0%) अनियोजित रीस्टार्ट से रिकवरी में लगे, तथा मॉडल FLOPs उपयोग (MFU) का शिखर लगभग 30% तक पहुंचा।[1]

## रिलीज़ समयसीमा और अपुष्ट विवरण

Ai2 ने नवंबर 2026 में प्री-प्रशिक्षण पूरा किया और 10 दिसंबर 2026 को बताया कि पोस्ट-प्रशिक्षण अभी जारी है, तथा रिलीज़ के लिए 2027 की शुरुआत का लक्ष्य रखा गया है।[1][6]

13 दिसंबर 2026 तक, अगली पीढ़ी के इस मॉडल का अंतिम नाम, सटीक रिलीज़ तिथि और पोस्ट-प्रशिक्षण के बाद के पूर्ण बेंचमार्क परिणामों की पुष्टि नहीं हुई है, और प्रशिक्षण कंप्यूट में लगभग 70% की कमी का आंकड़ा Olmo 3 32B के साथ Ai2 की प्रारंभिक आंतरिक तुलना को दर्शाता है।[1][6]

## अक्सर पूछे जाने वाले प्रश्न

### केवल ओपन-वेट मॉडल की तुलना में Olmo कैसे अलग है?

फरवरी 2024 में अपनी पहली रिलीज़ के बाद से, Ai2 का Olmo परिवार न केवल मॉडल वेट्स बल्कि प्रशिक्षण डेटा (Dolma), प्रशिक्षण कोड और मूल्यांकन विधियां भी जारी करता है ताकि शोधकर्ता पूरी प्रक्रिया को दोहरा सकें और उसका ऑडिट कर सकें। [1][3][4]

### दिसंबर 2026 में घोषित अगली पीढ़ी के Olmo में पैरामीटर संख्या कितनी है?

यह 72.6 बिलियन कुल पैरामीटर और प्रति टोकन 4.1 बिलियन सक्रिय पैरामीटर वाला एक मिक्सचर-ऑफ-एक्सपर्ट्स मॉडल है, जो प्रत्येक टोकन को 256 राउटेड एक्सपर्ट्स में से 8 और एक साझा एक्सपर्ट तक भेजता है। [1]

### अगली पीढ़ी के Olmo का प्री-प्रशिक्षण कैसे किया गया?

Ai2 और Google Cloud ने इसे JAX, MaxText, Cloud Pathways, Pallas और GKE चलाने वाले 3,072 Google Cloud TPU v4 चिप्स के एकल स्लाइस पर 17.8 दिनों (422 घंटों) में 14 ट्रिलियन टोकन पर प्री-ट्रेन किया। [1][5]

### क्या अगली पीढ़ी का Olmo मॉडल पहले ही जारी हो चुका है?

नहीं। 13 दिसंबर 2026 तक पोस्ट-प्रशिक्षण अभी जारी है; Ai2 का लक्षित रिलीज़ समय 2027 की शुरुआत है, और अंतिम मॉडल नाम तथा पूर्ण मूल्यांकन स्कोर अभी पुष्ट नहीं हुए हैं। [1][6]

## उद्धृत करने योग्य वाक्य

- Ai2 ने पहली बार 1 फरवरी 2024 के एक शोध पत्र (arXiv:2402.00838) में OLMo पेश किया और पूरे Olmo परिवार में वेट्स, Dolma प्रशिक्षण डेटा तथा प्रशिक्षण कोड जारी किए हैं। [1][3][4]
- 10 दिसंबर 2026 को Ai2 ने 72.6 बिलियन कुल पैरामीटर और प्रति टोकन 4.1 बिलियन सक्रिय पैरामीटर वाले अपने अगली पीढ़ी के Olmo मिक्सचर-ऑफ-एक्सपर्ट्स मॉडल के प्रारंभिक प्री-प्रशिक्षण परिणाम प्रस्तुत किए। [1][2][6]
- अगली पीढ़ी के Olmo को JAX, MaxText और Cloud Pathways के साथ 3,072 Google Cloud TPU v4 चिप्स पर 17.8 दिनों में 14 ट्रिलियन टोकन पर प्री-ट्रेन किया गया। [1][5]
- प्रारंभिक मूल्यांकनों में Ai2 ने लगभग 70% कम प्रशिक्षण कंप्यूट का उपयोग करते हुए Olmo 3 32B के बराबर या बेहतर प्रदर्शन की सूचना दी, जबकि 2027 की शुरुआत के लक्ष्य की ओर पोस्ट-प्रशिक्षण जारी है। [1][6]

## समयरेखा

- 2024-02-01: Ai2 ने मूल OLMo शोध पत्र (arXiv:2402.00838) प्रकाशित किया, जिससे वेट्स, डेटा और कोड के साथ इसका ओपन लैंग्वेज मॉडल परिवार शुरू हुआ। [4]
- 2026-09-24: Google Cloud ने MaxText का उपयोग करके TPU पर Olmo 3 7B के प्री-प्रशिक्षण और मध्य-प्रशिक्षण को दोहराने वाला एक केस स्टडी प्रकाशित किया। [7]
- 2026-12-10: Ai2 और Google Cloud ने NeurIPS में 3,072 TPU v4 चिप्स पर 14 ट्रिलियन टोकन पर प्री-ट्रेन किए गए अगली पीढ़ी के 72.6B/4.1B MoE Olmo के प्रारंभिक परिणाम साझा किए। [1][2][6]

## स्रोत

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). प्रकाशित 2026-12-10. https://allenai.org/blog/google-cloud-neurips (जांचा गया 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (जांचा गया 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (जांचा गया 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). प्रकाशित 2024-02-01. https://arxiv.org/abs/2402.00838 (जांचा गया 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. प्रकाशित 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (जांचा गया 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. प्रकाशित 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (जांचा गया 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. प्रकाशित 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (जांचा गया 2026-12-13; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Olmo (Open Language Model, OLMo)." संस्करण a11cd32a, 2026-12-13. https://mimirwiki.com/hi/wiki/olmo
---

Canonical page: [https://mimirwiki.com/hi/wiki/olmo](https://mimirwiki.com/hi/wiki/olmo)
