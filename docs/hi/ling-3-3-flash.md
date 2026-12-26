---
title: "Ling-3.3-flash"
subtitle: "एंट ग्रुप (Ant Group) के inclusionAI द्वारा विकसित MIT-लाइसेंस प्राप्त 560B-पैरामीटर (25B सक्रिय) वाला नेटिव मल्टीमॉडल MoE भाषा मॉडल, जिसमें 1M-टोकन कॉन्टेक्स्ट विंडो है"
canonical_url: https://mimirwiki.com/hi/wiki/ling-3-3-flash
language: hi
page_class: entity
revision_sha256: 6977ab539131556af09d7bac77f11f179bbb602fe250b475bdf857be06643f20
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/hi/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/hi/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/hi/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  ar: https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/hi/wiki/ling-3-3-flash](https://mimirwiki.com/hi/wiki/ling-3-3-flash)

# Ling-3.3-flash

> 24 दिसंबर, 2026 को MIT लाइसेंस के तहत जारी किया गया Ling-3.3-flash समान पैरामीटर स्तर पर Ling-3.2-flash (7 दिसंबर, 2026) का उत्तराधिकारी है, जिसमें कंप्रेस्ड स्पार्स अटेंशन, 72-लेयर MoE बैकबोन (512 राउटेड एक्सपर्ट्स, 8 सक्रिय), और वैकल्पिक DSpark स्पेक्युलेटिव डिकोडिंग शामिल है। डेवलपर के मॉडल कार्ड में स्व-रिपोर्ट किए गए स्कोर Ling-3.2-flash की तुलना में Artificial Analysis Intelligence Index v5.1.1 (30 से 41), Terminal-Bench-Science 0.1 (19.1% से 39.0%), HLE Diamond (18.5 से 37.1), और AutomationBench-AA (64.4 से 78.7) पर तेज़ी से बढ़े हैं। आधिकारिक vLLM और SGLang सर्विंग रेसिपीज़ में H200, B200, B300 और GB300 GPU शामिल हैं।

Ling-3.3-flash एक ओपन-वेट नेटिव मल्टीमॉडल मिक्सचर-ऑफ-एक्सपर्ट्स (Mixture-of-Experts - MoE) भाषा मॉडल है, जिसे inclusionAI (Ant Group) द्वारा 24 दिसंबर, 2026 को MIT लाइसेंस के तहत जारी किया गया था। इसमें कुल 560B पैरामीटर हैं (जिन्हें SGLang दस्तावेज़ीकरण में लगभग 564B बताया गया है) और प्रति टोकन 25B पैरामीटर सक्रिय होते हैं। यह ब्लॉक-FP8 (block-FP8) वेट्स में 1,048,576-टोकन कॉन्टेक्स्ट विंडो के भीतर टेक्स्ट, छवि और वीडियो इनपुट स्वीकार करता है।

**अन्य नाम:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## मुख्य तथ्य

- **डेवलपर और लाइसेंस:** inclusionAI (Ant Group), MIT लाइसेंस [3]
- **रिलीज़ की तारीख:** 24 दिसंबर, 2026 (Ling-3.2-flash के 17 दिन बाद) [3]
- **पैरामीटर:** कुल 560B (SGLang के अनुसार ~564B), प्रति टोकन 25B सक्रिय [5]
- **कॉन्टेक्स्ट और मोडैलिटीज़:** 1,048,576 टोकन; टेक्स्ट, छवि और वीडियो इनपुट [4]
- **मॉडल कार्ड बेंचमार्क मुख्य बिंदु:** AAII v5.1.1: 41 (3.2-flash की तुलना में +11); AutomationBench-AA: 78.7 (स्व-रिपोर्टित) [5]
- **SGLang 4× GB300 DSpark लाभ:** 1.36× जियोमीन (geomean) स्ट्रीमिंग स्पीडअप (1K c=1: 124.9 से 201.7 tok/s) (स्थिति 2026-12-25) [2]

## बुनियादी जानकारी

- **मॉडल आईडी:** inclusionAI/Ling-3.3-flash [3]
- **आर्किटेक्चर:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **बैकबोन विनिर्देश:** 72 लेयर्स, 512 एक्सपर्ट्स (8 सक्रिय), 1 साझा एक्सपर्ट, हिडन 4,096 [4]
- **विज़न एनकोडर:** qwen3_moe_vit (27 लेयर्स, हिडन 1,152, आउटपुट 4,608) [4]
- **वेट फ़ॉर्मेट:** FP8 (e4m3, 128×128 ब्लॉक आकार), ~567 GB डिस्क [2]
- **लाइसेंस:** MIT [3]
- **पूर्ववर्ती मॉडल:** inclusionAI/Ling-3.2-flash (7 दिसंबर, 2026) [6]
- **Hugging Face गतिविधि:** 1,283 डाउनलोड, 293 लाइक्स (26 दिसंबर, 2026 तक) [3]

## Ling-3.3-flash आर्किटेक्चर और पैरामीटर कॉन्फ़िगरेशन

24 दिसंबर, 2026 को Hugging Face पर **MIT लाइसेंस** (`en`, `zh`, `image-text-to-text`) के तहत प्रकाशित, `inclusionAI/Ling-3.3-flash` समान नाममात्र पैरामीटर स्तर पर `Ling-3.2-flash` (7 दिसंबर, 2026) के 17 दिन बाद आया है।[3][6] इसके मॉडल कार्ड में **कुल 560B पैरामीटर** और **प्रति टोकन 25B सक्रिय पैरामीटर** बताए गए हैं, जबकि SGLang के 25 दिसंबर के डिप्लॉयमेंट दस्तावेज़ीकरण में वेट्स के लिए लगभग **कुल 564B पैरामीटर** और करीब **567 GB** डिस्क स्पेस का उल्लेख किया गया है।[2][5]

आधिकारिक `config.json` फ़ाइल `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`) को परिभाषित करती है, जो एक `bailing_hybrid` टेक्स्ट बैकबोन (**72 लेयर्स**, 4 शुरुआती डेंस लेयर्स, **हिडन आकार 4,096**, **प्रति टोकन 8 सक्रिय** के साथ **512 राउटेड एक्सपर्ट्स** तथा 1 साझा एक्सपर्ट, शब्दावली **157,184**, और **1,048,576-टोकन** कॉन्टेक्स्ट) को `qwen3_moe_vit` विज़न एनकोडर (**27 लेयर्स**, हिडन आकार 1,152, आउटपुट हिडन आकार 4,608) के साथ जोड़ती है।[4] वेट्स डायनामिक **ब्लॉक-FP8** (`e4m3`, `[128, 128]` ब्लॉक्स) का उपयोग करते हैं, जबकि विज़ुअल लेयर्स, एम्बेडिंग्स, `lm_head`, और चयनित इंडेक्सर/राउटर प्रोजेक्शन्स को अनक्वांटाइज़्ड (unquantized) छोड़ दिया गया है।[4] चूंकि मल्टीमॉडल प्रोसेसर (`BailingMM2Processor`) कस्टम कोड के रूप में आता है, इसलिए vLLM और SGLang दोनों रेसिपीज़ `--trust-remote-code` पास करती हैं।[1][2]

## Ling-3.2-flash की तुलना में स्व-रिपोर्टित बेंचमार्क सुधार

26 दिसंबर, 2026 तक प्रकाशित सभी सटीकता और तर्क क्षमता (reasoning) की तुलनाएँ सत्यापित तृतीय-पक्ष लीडरबोर्ड पृष्ठों के बजाय inclusionAI के आधिकारिक `Ling-3.3-flash` मॉडल कार्ड (`README.md`) से ली गई हैं।[5]

| बेंचमार्क (मॉडल कार्ड स्व-रिपोर्ट) | Ling-3.2-flash | Ling-3.3-flash | परिवर्तन |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 अंक |
| Terminal-Bench-Science 0.1 | 19.1% | **39.0%** | +19.9 pp |
| HLE Diamond | 18.5 | **37.1** | +18.6 अंक |
| AutomationBench-AA | 64.4 | **78.7** | +14.3 अंक |
| GDP.pdf (सभी आवश्यकताएँ पूर्ण) | 24.8% | **38.0%** | +13.2 pp |
| AA-Omniscience हैलुसिनेशन दर (कम होना बेहतर है) | 34.7% | **20.8%** | -40% सापेक्ष |
| AA-Omniscience सटीकता | 31.8% | **34.0%** | +2.2 pp |

README मॉडल कार्ड में सूचीबद्ध कुछ द्वितीयक मूल्यांकनों पर कस्टम हार्नेस समायोजनों का उल्लेख करता है (उदाहरण के लिए, `SkillsBench` और `Toolathlon` के सबसेट्स पर रूब्रिक्स या वातावरण को परिष्कृत करना, और Claude Code के साथ `ProgramBench`, `SWE-Marathon v1.2`, तथा `FrontierSWE v2` चलाना)।[5]

## vLLM और SGLang सर्विंग रेसिपीज़ तथा DSpark डिकोडिंग

दोनों प्रमुख ओपन-सोर्स इन्फरेंस इंजनों ने लॉन्च के तुरंत बाद समर्पित डिप्लॉयमेंट रेसिपीज़ जारी कीं।[1][2]

- **vLLM रेसिपीज़ (vLLM Recipes)**: यह `vllm` नाइटली (nightly) पर टेंसर + एक्सपर्ट पैरेललिज़्म (Tensor + Expert Parallelism) के साथ **8× H200** GPU को लक्षित करता है, जो कंप्रेस्ड स्पार्स अटेंशन, ब्लॉक-FP8 वेट्स, छवि/वीडियो इनपुट, प्रीफ़िक्स कैशिंग, चंक्ड प्रीफ़िल (chunked prefill), और वैकल्पिक DSpark स्पेक्युलेटिव डिकोडिंग का समर्थन करता है।[1]
- **SGLang कुकबुक (25 दिसंबर, 2026 को अद्यतन)**: यह डॉकर (Docker) इमेज `lmsysorg/sglang:ling-3.3-flash` प्रदान करता है जो NVIDIA **GB300, B300, B200, और H200** GPU को कवर करता है, साथ ही इसमें स्वचालित `ling3` रीज़निंग और टूल-कॉल पार्सर, HiCache, प्रीफ़िल/डिकोड डिसएग्रीगेशन, और अलग ड्राफ्ट चेकपॉइंट `inclusionAI/Ling-3.3-flash-dspark` का उपयोग करते हुए वैकल्पिक **DSpark** स्पेक्युलेटिव डिकोडिंग की सुविधा है।[2]

## SGLang 4× GB300 (TP4) थ्रूपुट और GSM8K माप

SGLang का 25 दिसंबर का दस्तावेज़ीकरण टेंसर पैरेललिज़्म 4 (TP4) पर **4× NVIDIA GB300** GPU पर सिंगल-नोड माप प्रस्तुत करता है, जिसमें मानक डिकोडिंग की तुलना **DSpark** (512 जनरेट किए गए टोकन, शून्य कैश्ड इनपुट टोकन) से की गई है।[2]

| इनपुट टोकन | समवर्ती क्लाइंट | लक्ष्य (आउटपुट tok/s) | DSpark (आउटपुट tok/s) | स्पीडअप |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124.9 | **201.7** | 1.61× |
| 1K | 8 | 729.1 | **925.5** | 1.27× |
| 1K | 16 | 1,163.4 | **1,438.0** | 1.24× |
| 1K | 32 | 1,776.0 | **2,105.6** | 1.19× |
| 8K | 1 | 122.1 | **204.4** | 1.67× |
| 8K | 4 | 365.4 | **495.7** | 1.36× |
| 32K | 1 | 103.0 | **151.6** | 1.47× |
| 32K | 4 | 236.6 | **279.5** | 1.18× |

इन आठ वर्कलोड्स में, DSpark ने **1.36× जियोमेट्रिक-मीन (geometric-mean) स्पीडअप** दर्ज किया।[2] GSM8K (ग्रीडी डिकोडिंग, थिंकिंग ऑफ, 32 समवर्ती अनुरोध, 768-टोकन सीमा) पर, मानक डिकोडिंग ने **1,275/1,319 (96.66%)** और DSpark ने **1,273/1,319 (96.51%)** स्कोर किया।[2]

## सत्यापन स्थिति और अपुष्ट बिंदु

26 दिसंबर, 2026 तक, `Ling-3.3-flash` के रिपोर्ट किए गए v5.1.1, `AutomationBench-AA`, `GDP.pdf`, `AA-Omniscience`, और `HLE Diamond` स्कोर के लिए **स्वतंत्र तृतीय-पक्ष लीडरबोर्ड सत्यापन** (जैसे कि स्वयं Artificial Analysis पर) की पुष्टि नहीं हुई है, और सभी मॉडल-कार्ड बेंचमार्क डेवलपर की स्व-रिपोर्ट बने हुए हैं।[5] इस रिलीज़ के साथ कोई सहकर्मी-समीक्षित (peer-reviewed) शोधपत्र या स्वतंत्र तकनीकी रिपोर्ट URL जारी नहीं किया गया।[3][5]

DSpark स्पेक्युलेटिव डिकोडिंग सक्षम करने वाले उपयोगकर्ताओं को अलग ड्राफ्ट रिपॉज़िटरी `inclusionAI/Ling-3.3-flash-dspark` तक पहुंच की जांच करनी चाहिए, और SGLang स्पष्ट रूप से उल्लेख करता है कि इसकी दो सत्यापित सिंगल-नोड GB300 रेसिपीज़ के बाहर गैर-डिफ़ॉल्ट Playground ओवरराइड्स असत्यापित हैं।[2] यह भी ध्यान दें कि `Ling-3.3-flash` README में कुल 560B पैरामीटर बताए गए हैं, जबकि SGLang की कुकबुक पैरामीटर संख्या को पूर्णांकित कर लगभग 564B बताती है।[2][5]

## अक्सर पूछे जाने वाले प्रश्न

### Ling-3.3-flash की पैरामीटर संख्या और लाइसेंस क्या हैं?

इसके मॉडल कार्ड में कुल 560B पैरामीटर (SGLang दस्तावेज़ों में ~564B उल्लिखित) और प्रति टोकन 25B सक्रिय पैरामीटर बताए गए हैं। इसे 24 दिसंबर, 2026 को उदार (permissive) MIT लाइसेंस के तहत ब्लॉक-FP8 वेट्स (डिस्क पर ~567 GB) में जारी किया गया था। [2][3][5]

### Ling-3.2-flash की तुलना में Ling-3.3-flash में कितना सुधार हुआ है?

डेवलपर के स्व-रिपोर्टित मॉडल कार्ड के अनुसार, Ling-3.3-flash का स्कोर Artificial Analysis Intelligence Index v5.1.1 पर 30 से बढ़कर 41, Terminal-Bench-Science 0.1 पर 19.1% से 39.0%, HLE Diamond पर 18.5 से 37.1, AutomationBench-AA पर 64.4 से 78.7, और GDP.pdf पर 24.8% से 38.0% हो गया, जबकि AA-Omniscience हैलुसिनेशन दर 34.7% से घटकर 20.8% रह गई। स्वतंत्र सत्यापन की पुष्टि नहीं हुई है। [5]

### आधिकारिक vLLM और SGLang रेसिपीज़ में कौन-से GPU समर्थित हैं?

vLLM की नाइटली रेसिपी डिफ़ॉल्ट रूप से टेंसर + एक्सपर्ट पैरेललिज़्म के साथ 8× H200 का उपयोग करती है, जबकि SGLang की 25 दिसंबर की कुकबुक NVIDIA GB300, B300, B200, और H200 GPU को कवर करती है (TP4 पर 4× GB300 पर सत्यापित सिंगल-नोड बेंचमार्क के साथ)। [1][2]

### Ling-3.3-flash में DSpark क्या है?

DSpark एक वैकल्पिक स्पेक्युलेटिव डिकोडिंग सेटअप है जो अलग ड्राफ्ट चेकपॉइंट inclusionAI/Ling-3.3-flash-dspark का उपयोग करता है। 4× GB300 GPU पर, SGLang ने लगभग समान GSM8K सटीकता (96.51% बनाम 96.66%) के साथ आठ वर्कलोड्स में 1.36× जियोमेट्रिक-मीन स्ट्रीमिंग स्पीडअप मापा। [2]

### क्या Ling-3.3-flash छवियों और लंबे वीडियो इनपुट को संभाल सकता है?

हाँ। यह एक नेटिव मल्टीमॉडल मॉडल है जो 27-लेयर विज़न एनकोडर को 1,048,576-टोकन कॉन्टेक्स्ट विंडो के साथ जोड़ता है, और टेक्स्ट, छवि तथा वीडियो इनपुट का समर्थन करता है (जिसके लिए BailingMM2Processor हेतु --trust-remote-code की आवश्यकता होती है)। [2][4][5]

## उद्धृत करने योग्य वाक्य

- inclusionAI (Ant Group) ने 24 दिसंबर, 2026 को MIT लाइसेंस के तहत 1,048,576-टोकन कॉन्टेक्स्ट विंडो के साथ टेक्स्ट, छवि और वीडियो इनपुट के लिए Ling-3.3-flash जारी किया। [3][4][5]
- config.json ब्लॉक-FP8 (e4m3, 128×128) क्वांटाइज़ेशन और 27-लेयर qwen3_moe_vit विज़न एनकोडर के साथ 72-लेयर bailing_hybrid MoE बैकबोन (512 एक्सपर्ट्स, प्रति टोकन 8 सक्रिय, हिडन आकार 4,096) को परिभाषित करता है। [4]
- मॉडल कार्ड स्व-रिपोर्ट करता है कि Ling-3.2-flash की तुलना में Artificial Analysis Intelligence Index v5.1.1 (30 से 41), Terminal-Bench-Science 0.1 (19.1% से 39.0%), HLE Diamond (18.5 से 37.1), AutomationBench-AA (64.4 से 78.7), और AA-Omniscience हैलुसिनेशन दर (34.7% से 20.8%) में सुधार हुआ है। [5]
- TP4 पर 4× NVIDIA GB300 GPU पर, SGLang की रिपोर्ट के अनुसार DSpark स्पेक्युलेटिव डिकोडिंग ने आठ वर्कलोड्स में 1.36× जियोमेट्रिक-मीन स्ट्रीमिंग स्पीडअप हासिल किया (1K इनपुट और कॉनकरेंसी 1 पर आउटपुट टोकन/सेकंड 124.9 से बढ़कर 201.7 हो गया)। [2]
- vLLM Recipes टेंसर + एक्सपर्ट पैरेललिज़्म, FP8, कंप्रेस्ड स्पार्स अटेंशन और वैकल्पिक DSpark डिकोडिंग का उपयोग करके 8× H200 GPU के लिए नाइटली सर्विंग कॉन्फ़िगरेशन प्रदान करता है। [1]

## समयरेखा

- 2026-12-07: inclusionAI ने Hugging Face पर Ling-3.2-flash प्रकाशित किया। [6]
- 2026-12-24: inclusionAI ने 560B/25B MoE विनिर्देशों और 1M कॉन्टेक्स्ट के साथ MIT लाइसेंस के तहत Hugging Face पर Ling-3.3-flash जारी किया। [3][4][5]
- 2026-12-25: SGLang ने DSpark समर्थन के साथ 4× GB300 TP4 थ्रूपुट और GSM8K बेंचमार्क जोड़ते हुए अपनी Ling-3.3-flash कुकबुक को अपडेट किया। [2]

## स्रोत

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (जांचा गया 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. प्रकाशित 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (जांचा गया 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). प्रकाशित 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (जांचा गया 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). प्रकाशित 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (जांचा गया 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). प्रकाशित 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (जांचा गया 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). प्रकाशित 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (जांचा गया 2026-12-26; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Ling-3.3-flash." संस्करण 6977ab53, 2026-12-26. https://mimirwiki.com/hi/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/hi/wiki/ling-3-3-flash](https://mimirwiki.com/hi/wiki/ling-3-3-flash)
