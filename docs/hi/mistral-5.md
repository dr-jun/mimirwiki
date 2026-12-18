---
title: "Mistral 5"
subtitle: "Mistral AI का NemoChonk ओपन-वेट मल्टीमॉडल MoE मॉडल परिवार, Nano और Flash पूर्वावलोकन के साथ अनावरण किया गया"
canonical_url: https://mimirwiki.com/hi/wiki/mistral-5
language: hi
page_class: entity
revision_sha256: eaad44e352fc3e0b6a5a6a29c4913d10ddd81a334c7ba21ec2fe4a9b790a5d52
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/mistral-5.md
  txt: https://mimirwiki.com/hi/wiki/mistral-5.txt
  json: https://mimirwiki.com/hi/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/hi/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/hi/wiki/mistral-5](https://mimirwiki.com/hi/wiki/mistral-5)

# Mistral 5

> Nemotron गठबंधन के माध्यम से NVIDIA के साथ संयुक्त रूप से पूर्व-प्रशिक्षित, दोनों पूर्वावलोकन मॉडल टेक्स्ट और इमेज इनपुट स्वीकार करते हैं, टेक्स्ट आउटपुट उत्पन्न करते हैं, 1 मिलियन टोकन संदर्भ विंडो का समर्थन करते हैं, और ट्यूनेबल तर्क प्रयास (निम्न, उच्च, अधिकतम) प्रदान करते हैं। Mistral 5 Nano में एकल H100 या H200 GPU पर चलने के लिए 95.2B कुल और 6.7B सक्रिय पैरामीटर हैं, जबकि Mistral 5 Flash 422.1B कुल और 24.1B सक्रिय पैरामीटर तक स्केल करता है। दोनों Mistral 5 Ecosystem Open-Weight License का उपयोग करते हैं, जिसके लिए Model-as-a-Service प्रदाताओं या लगातार 12 महीने के राजस्व में 1 बिलियन डॉलर से अधिक कमाने वाले संगठनों के लिए एक अलग वाणिज्यिक समझौते की आवश्यकता होती है।

Mistral 5 (जिसे NemoChonks भी कहा जाता है) फ्रांसीसी AI कंपनी Mistral AI द्वारा 17 दिसंबर, 2026 को पूर्वावलोकन में अनावरण किया गया ओपन-वेट मल्टीमॉडल मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) AI मॉडल परिवार है, जिसकी शुरुआत Mistral 5 Nano और Mistral 5 Flash से होती है।

**अन्य नाम:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, मिस्ट्रल 5

## मुख्य तथ्य

- **डेवलपर:** Mistral AI (Nemotron गठबंधन के माध्यम से NVIDIA के साथ संयुक्त रूप से पूर्व-प्रशिक्षित) [2]
- **पूर्वावलोकन रिलीज़ तिथि:** 17 दिसंबर, 2026 (Nano और Flash पूर्वावलोकन) [1]
- **Mistral 5 Nano आकार:** 95.2B कुल / 6.7B सक्रिय पैरामीटर (1x H100 या H200) [2]
- **Mistral 5 Flash आकार:** 422.1B कुल / 24.1B सक्रिय पैरामीटर (8x H100 / 4x H200 / 2x B200 या B300) [3]
- **संदर्भ और तौर-तरीके:** 1M-टोकन संदर्भ विंडो; टेक्स्ट और इमेज इनपुट, टेक्स्ट आउटपुट [2]

## बुनियादी जानकारी

- **डेवलपर:** Mistral AI (NVIDIA के साथ) [1]
- **पूर्वावलोकन तिथि:** 17 दिसंबर, 2026 [1]
- **पूर्वावलोकन किए गए मॉडल:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **आर्किटेक्चर:** मिक्सचर-ऑफ-एक्सपर्ट्स (MoE), n4-v6 टोकनाइज़र (~262k शब्दावली) [2]
- **संदर्भ विंडो:** 1,000,000 टोकन [2]
- **लाइसेंस:** Mistral 5 Ecosystem Open-Weight License (संशोधित MIT) [4]

## अवलोकन और दिसंबर 2026 पूर्वावलोकन

17 दिसंबर, 2026 को, फ्रांसीसी AI लैब Mistral AI ने आधिकारिक तौर पर NemoChonks उपनाम वाले अपने Mistral 5 मॉडल परिवार के पूर्वावलोकन की घोषणा की, जिसमें Mistral 5 Nano और Mistral 5 Flash के लिए ओपन वेट जारी किए गए[1][6]। दोनों मॉडल Nemotron गठबंधन के माध्यम से NVIDIA के साथ संयुक्त रूप से पूर्व-प्रशिक्षित किए गए थे और प्रतिस्पर्धी ओपन-वेट फ्रंटियर मॉडल की तुलना में छोटे सक्रिय पैरामीटर पदचिह्न पर फ्रंटियर-श्रेणी के तर्क और कोडिंग क्षमताओं को प्रदान करने के लिए डिज़ाइन किए गए हैं[1][2][3]। TechCrunch द्वारा स्वतंत्र रिपोर्टिंग में Mistral के विज्ञान के VP Pierre Stock के हवाले से कहा गया कि यह रिलीज़ Mistral Flash 4 के चार महीने बाद आती है और DeepSeek सहित प्रमुख चीनी AI लैब्स के खिलाफ ओपन-वेट प्रतिस्पर्धा को लक्षित करती है[6]।

## मॉडल आर्किटेक्चर और विनिर्देश

दोनों Mistral 5 पूर्वावलोकन वेरिएंट n4-v6 टोकनाइज़र (लगभग 262,000 शब्दावली) के साथ एक विरल मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) आर्किटेक्चर का उपयोग करते हैं, टेक्स्ट और इमेज इनपुट स्वीकार करते हैं, टेक्स्ट आउटपुट उत्पन्न करते हैं, 1 मिलियन टोकन संदर्भ विंडो का समर्थन करते हैं, और प्रति-अनुरोध तर्क प्रयास नियंत्रण (निम्न, उच्च और अधिकतम, डिफ़ॉल्ट उच्च) को उजागर करते हैं[2][3]। Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) में MXFP4 परिशुद्धता में 6.7 बिलियन सक्रिय मापदंडों के साथ 95.2 बिलियन कुल पैरामीटर हैं और इसे एकल NVIDIA H100 या H200 GPU पर सेवा देने के लिए आकार दिया गया है[2]। Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) 24.1 बिलियन सक्रिय मापदंडों के साथ 422.1 बिलियन कुल मापदंडों तक स्केल करता है, जो 8x H100, 4x H200, 2x B200, या 2x B300 हार्डवेयर पर एजेंटिक और बहु-चरण कोडिंग वर्कलोड को लक्षित करता है[3]। Mistral ने दोनों पूर्वावलोकन चेकपॉइंट्स की स्व-होस्टेड तैनाती का समर्थन करने वाली एक समर्पित GitHub रिपॉजिटरी भी प्रकाशित की है[5]।

## Mistral 5 Ecosystem Open-Weight License

अनुमति देने वाली Apache 2.0 रिलीज़ के विपरीत, Mistral 5 पूर्वावलोकन Mistral 5 Ecosystem Open-Weight License के तहत वितरित किए जाते हैं, जो MIT लाइसेंस का एक संशोधित संस्करण है[4]। लाइसेंस अधिकांश डेवलपर्स के लिए निःशुल्क उपयोग, संशोधन, फ़ाइन-ट्यूनिंग और वितरण की अनुमति देता है, लेकिन यदि लाइसेंसधारी या उसके सहयोगी Model-as-a-Service व्यवसाय का संचालन करते हैं (API या होस्ट किए गए एंडपॉइंट्स के माध्यम से मॉडल को उजागर करना जहां तीसरे पक्ष इनपुट, पैरामीटर या प्रशिक्षण डेटा को नियंत्रित करते हैं) या किसी भी लगातार 12-महीने की अवधि में कुल राजस्व में 1 बिलियन डॉलर से अधिक कमाने वाले संगठनों के लिए एक अलग वाणिज्यिक समझौते की आवश्यकता होती है[4]। लाइसेंस Model-as-a-Service की परिभाषा से विशिष्ट सुविधाओं में पूरी तरह से एम्बेडेड मॉडल क्षमताओं वाले अंतिम-उपयोगकर्ता उत्पादों को बाहर करता है और उनके अलग-अलग नियमों के तहत Mistral की अपनी होस्ट की गई सेवाओं के माध्यम से उपयोग की अनुमति देता है[4].

## अपरीक्षित विवरण और खुले प्रश्न

18 दिसंबर, 2026 तक, Mistral AI ने अंतिम पोस्ट-पूर्वावलोकन Mistral 5 चेकपॉइंट्स के लिए सामान्य उपलब्धता रिलीज़ तिथि की घोषणा नहीं की है[1][2][3]। विविध हार्डवेयर कॉन्फ़िगरेशन में स्वतंत्र तृतीय-पक्ष बेंचमार्क माप और संशोधित ओपन-वेट लाइसेंस के तहत संगठन-विशिष्ट कानूनी निर्धारण अपरीक्षित बने हुए हैं[4][6].

## अक्सर पूछे जाने वाले प्रश्न

### Mistral 5 Nano और Mistral 5 Flash में क्या अंतर है?

Mistral 5 Nano में 95.2B कुल और 6.7B सक्रिय पैरामीटर हैं और यह एकल H100 या H200 GPU पर फिट बैठता है, जबकि Mistral 5 Flash में 422.1B कुल और 24.1B सक्रिय पैरामीटर हैं जो बहु-GPU सेटअप में भारी एजेंटिक और कोडिंग वर्कलोड के लिए लक्षित हैं। [2][3]

### Mistral 5 पूर्वावलोकन मॉडल किन इनपुट और संदर्भ लंबाई का समर्थन करते हैं?

Mistral 5 Nano और Mistral 5 Flash दोनों टेक्स्ट और इमेज इनपुट स्वीकार करते हैं, टेक्स्ट आउटपुट उत्पन्न करते हैं, 1 मिलियन टोकन संदर्भ विंडो का समर्थन करते हैं, और प्रति अनुरोध निम्न, उच्च या अधिकतम तर्क प्रयास की अनुमति देते हैं। [2][3]

### Mistral 5 के पूर्व-प्रशिक्षण पर Mistral AI के साथ किसने सहयोग किया?

Mistral AI ने Nemotron गठबंधन के माध्यम से NVIDIA के साथ संयुक्त रूप से Mistral 5 Nano Preview और Mistral 5 Flash Preview दोनों को पूर्व-प्रशिक्षित किया। [1][2][3]

### क्या कोई भी कंपनी Mistral 5 को मुफ्त में स्व-होस्ट कर सकती है?

अधिकांश डेवलपर Mistral 5 Ecosystem Open-Weight License के तहत वजन का स्वतंत्र रूप से उपयोग और संशोधन कर सकते हैं, लेकिन Model-as-a-Service प्रदाताओं और लगातार 12 महीने के राजस्व में 1 बिलियन डॉलर से अधिक वाले संगठनों को Mistral से एक अलग वाणिज्यिक लाइसेंस प्राप्त करना होगा। [4]

## उद्धृत करने योग्य वाक्य

- Mistral AI ने 17 दिसंबर, 2026 को Nemotron गठबंधन के माध्यम से NVIDIA के साथ संयुक्त रूप से पूर्व-प्रशिक्षित Mistral 5 Nano और Mistral 5 Flash के लिए ओपन वेट के साथ Mistral 5 (NemoChonk) पूर्वावलोकन परिवार का अनावरण किया। [1][2][3]
- Mistral 5 Nano Preview में 95.2B कुल और 6.7B सक्रिय पैरामीटर हैं और यह एक H100 या H200 GPU पर चलता है, जबकि Mistral 5 Flash Preview में 422.1B कुल और 24.1B सक्रिय पैरामीटर हैं। [2][3]
- दोनों पूर्वावलोकन मॉडल 1M-टोकन संदर्भ विंडो, टेक्स्ट आउटपुट के साथ टेक्स्ट और इमेज इनपुट, n4-v6 टोकनाइज़र (~262k शब्दावली), और ट्यूनेबल निम्न/उच्च/अधिकतम तर्क प्रयास का समर्थन करते हैं। [2][3]
- Mistral 5 Ecosystem Open-Weight License एक संशोधित MIT लाइसेंस है जिसके लिए Model-as-a-Service प्रदाताओं या लगातार 12 महीने के कुल राजस्व में 1 बिलियन डॉलर से अधिक के लाइसेंसधारियों के लिए एक अलग वाणिज्यिक समझौते की आवश्यकता होती है। [4]

## समयरेखा

- 2026-12-17: Mistral AI अपने ब्लॉग, Hugging Face और GitHub पर Mistral 5 Nano और Mistral 5 Flash पूर्वावलोकन (NemoChonks) की घोषणा करता है। [1][2][3][5][6]

## स्रोत

1. Mistral 5. Nano and Flash. Mistral AI. प्रकाशित 2026-12-17. https://mistral.ai/news/mistral-5/ (जांचा गया 2026-12-18; tier 3: official site)
2. Mistral 5 Nano - NemoChonk 95B (पूर्वावलोकन) मॉडल कार्ड. Mistral AI (Hugging Face). प्रकाशित 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (जांचा गया 2026-12-18; tier 3: official site)
3. Mistral 5 Flash Preview (NemoChonk 422B) मॉडल कार्ड. Mistral AI (Hugging Face). प्रकाशित 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (जांचा गया 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (जांचा गया 2026-12-18; tier 3: official site)
5. Mistral5-NemoChonk-Preview आधिकारिक रिपॉजिटरी. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (जांचा गया 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. प्रकाशित 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (जांचा गया 2026-12-18; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Mistral 5." संस्करण eaad44e3, 2026-12-18. https://mimirwiki.com/hi/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/hi/wiki/mistral-5](https://mimirwiki.com/hi/wiki/mistral-5)
