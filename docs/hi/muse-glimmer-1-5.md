---
title: "Muse Glimmer 1.5"
subtitle: "Meta का 30B Apache 2.0 ओपन-वेट्स मल्टीमोडल मॉडल, जो स्थानीय एजेंटिक और कोडिंग वर्कफ़्लो के लिए बनाया गया है"
canonical_url: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
language: hi
page_class: entity
revision_sha256: 048a617dbbc5a1c33893dd4ba19159af9e2ce0c916fecacde86fb27709a9d4ff
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/hi/wiki/muse-glimmer-1-5](https://mimirwiki.com/hi/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta ने Muse Glimmer 1.5 को Hugging Face और dev.meta.ai पर BF16 फ़ुल प्रिसिजन (59.6 GB) में जारी किया है, साथ में क्वांटाइज़ेशन-अवेयर-ट्रेन्ड 4-बिट चेकपॉइंट (GGUF, NVFP4, INT4), ExecuTorch एक्सपोर्ट, DFlash-2 स्पेक्युलेटिव-डिकोडिंग ड्राफ़्टर और ओपन-सोर्स muse-inference इंजन। यह टेक्स्ट, इमेज और वीडियो इनपुट स्वीकार करता है और इसका रीज़निंग प्रयास (low से xhigh तक) नियंत्रित किया जा सकता है। 4-बिट KV-कैश क्वांटाइज़ेशन के साथ यह 32 GB RAM में 10 लाख टोकन की कॉन्टेक्स्ट विंडो में फ़िट होता है, हालाँकि विविध उपभोक्ता मशीनों पर वास्तविक गति का आकलन व्यापक स्वतंत्र परीक्षण के बाद ही होगा।

Muse Glimmer 1.5 एक 30-अरब-पैरामीटर डेंस मल्टीमोडल ओपन-वेट्स भाषा मॉडल है, जिसे Meta ने 18 दिसंबर 2026 को Apache 2.0 लाइसेंस के तहत जारी किया। इसे उपभोक्ता हार्डवेयर पर स्थानीय कोडिंग और बहु-चरणीय एजेंटिक वर्कफ़्लो के लिए बनाया गया है।

**अन्य नाम:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## मुख्य तथ्य

- **रिलीज़ की तारीख:** 18 दिसंबर 2026 [1]
- **आर्किटेक्चर और आकार:** 30B डेंस मल्टीमोडल (टेक्स्ट, इमेज, वीडियो) [1]
- **लाइसेंस:** Apache 2.0 (ओपन वेट्स) [1]
- **कॉन्टेक्स्ट और मेमोरी:** 1M टोकन लगभग 21.8-22.1 GiB में (वेट्स + 4-बिट KV कैश) [1]
- **स्थानीय रनटाइम:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## बुनियादी जानकारी

- **डेवलपर:** Meta [1]
- **रिलीज़ की तारीख:** 18 दिसंबर 2026 [1]
- **पैरामीटर:** 30 अरब (डेंस) [1]
- **मोडैलिटी:** टेक्स्ट, इमेज, वीडियो इनपुट [8]
- **लाइसेंस:** Apache 2.0 [1]
- **क्वांटाइज़ेशन फ़ॉर्मेट:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **स्पेक्युलेटिव ड्राफ़्टर:** DFlash-2 (असिस्टेंट चेकपॉइंट) [8]

## मॉडल डिज़ाइन और रिलीज़ का दायरा

18 दिसंबर 2026 को पेश किया गया Muse Glimmer 1.5, Muse Glimmer 1.0 के समान 30-अरब-पैरामीटर डेंस आर्किटेक्चर को बनाए रखता है, जबकि कोडिंग, रीज़निंग और बहु-चरणीय एजेंटिक क्षमताओं में काफ़ी सुधार करता है।[1][6] यह मूल टेक्स्ट, इमेज और वीडियो इनपुट स्वीकार करता है, `low` से `xhigh` तक समायोज्य रीज़निंग प्रयास का समर्थन करता है, और Muse Glimmer 1.0 के साथ scaffold और harness संगतता बनाए रखता है।[1][8]

Meta ने वेट्स को permissive Apache 2.0 लाइसेंस के तहत Hugging Face और `dev.meta.ai` पर जारी किया है, साथ में `muse-inference` भी, जो PyTorch, ExecuTorch और Helion पर आधारित एक ओपन-सोर्स स्थानीय इनफ़रेंस इंजन है।[1] Meta के अनुसार, मॉडल का मूल्यांकन Meta Superintelligence Scaling Framework के तहत किया गया और प्रकाशन से पहले उसने रिलीज़ सीमाएँ पूरी कीं।[1]

## वितरण फ़ॉर्मेट और हार्डवेयर मेमोरी

Meta ने Muse Glimmer 1.5 संग्रह में आठ रिपॉज़िटरी प्रकाशित कीं, ताकि डेवलपर अपने रनटाइम और GPU के अनुरूप फ़ॉर्मेट चुन सकें।[8]

| चेकपॉइंट | फ़ॉर्मेट | आकार (मॉडल + DFlash-2 ड्राफ़्टर) | मुख्य उपयोग का मामला |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17.4 GB + 1.9 GB | Apple Silicon, CPU, AMD/Intel और pre-Blackwell GPU पर `llama.cpp` [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA ModelOpt safetensors | 17.4 GB + 1.9 GB | Blackwell+ NVIDIA GPU पर `SGLang` / `vLLM` [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | Packed INT4 safetensors | 16.0 GB + 1.8 GB | इंजन लेखक और कस्टम कन्वर्टर (मानक सीधे लोड नहीं) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | ExecuTorch export | लक्ष्य के अनुसार भिन्न | `muse-inference` स्थानीय डिप्लॉयमेंट [8] |
| `Muse-Glimmer-1.5-30B` | BF16 safetensors | 59.6 GB + 5.5 GB | पूर्ण-प्रिसिजन शोध और फ़ाइन-ट्यूनिंग [2][8] |

Meta की क्वांटाइज़ेशन तालिका के अनुसार, 10 लाख टोकन के 4-बिट KV कैश के साथ वेट्स INT4 में लगभग 22.1 GiB (16 बेंचमार्क पर औसतन 2.0% सटीकता में गिरावट) और NVFP4 में 21.8 GiB (1.3% गिरावट) घेरते हैं, लगभग 2.5 से 3.5 GiB रनटाइम कम्प्यूट और एक्टिवेशन बफ़र को छोड़कर।[1] Meta नोट करता है कि 24 GiB GPU 512K कॉन्टेक्स्ट में फ़िट होते हैं, या विज़न एनकोडर को CPU पर ऑफ़लोड करने पर 1M कॉन्टेक्स्ट में, जबकि 32 GB RAM पूरे 1M कॉन्टेक्स्ट को समाहित करती है।[1]

## रिपोर्ट किए गए बेंचमार्क स्कोर

`xhigh` रीज़निंग सेटिंग पर Meta ने एजेंटिक, कोडिंग, मल्टीमोडल और बहुभाषी मूल्यांकन में Muse Glimmer 1.0 (`high`) की तुलना में तीव्र सुधार रिपोर्ट किए।[1][6]

| बेंचमार्क | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (कोडिंग) | 74.1 | 4.4 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 21.2 |
| FrontierCode-AA 2.0 | 26.2 | 1.3 | 16.1 |
| AutomationBench-AA | 65.0 | 6.8 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 28.9 |
| AA-Briefcase v1.1 (Elo) | 1,547 | 480 | 1,485 |
| OSWorld v2.1 (मल्टीमोडल) | 32.1 | 1.9 | 17.2 |
| VideoMME v2 | 66.0 | 52.3 | 62.8 |

Meta की मूल्यांकन पद्धति का नोट बताता है कि तृतीय-पक्ष मॉडलों का मूल्यांकन सामान्य सेटिंग्स के साथ किया गया था, जो हर प्रदाता के लिए विशेष रूप से ट्यून नहीं की गई थीं, इसलिए ये स्कोर प्रदाता-अनुकूलित प्रदर्शन को प्रतिबिंबित नहीं कर सकते।[7] Artificial Analysis के प्रकाशित Intelligence Index पर, Meta के ब्लॉग ने v5.0.2 स्कोर (88.65M आउटपुट टोकन पर 34) का हवाला दिया, जबकि TestingCatalog ने Artificial Analysis द्वारा v5.1 पर रिपोर्ट किया गया स्कोर 31 उद्धृत किया।[1][6]

## थ्रूपुट के दावे और असत्यापित सीमाएँ

Meta ने NVIDIA RTX 5090 (NVFP4 और INT4), A100, AMD MI300X और Apple M5 Max पर प्रीफ़िल और डिकोड थ्रूपुट वक्र प्रकाशित किए, जिनमें RTX 5090 (NVFP4) 128 इनपुट टोकन पर 258.6 डिकोड tok/s और 2K इनपुट टोकन पर 12.9K प्रीफ़िल tok/s तक पहुँचता दिखाई देता है।[1] हालाँकि, Meta की `GETTING_STARTED.md` चेतावनी देती है कि इनफ़रेंस इंजनों में upstream समर्थन अभी draft pull requests के ज़रिए आ रहा है, इसलिए उन बदलावों के merge होने तक उपयोगकर्ता इष्टतम गति की अपेक्षा न करें।[8]

विविध उपभोक्ता लैपटॉप, पुराने GPU और केवल-CPU सेटअप पर वास्तविक गति, निरंतर मेमोरी उपयोग और टूल-उपयोग की विश्वसनीयता Meta के प्रकाशित बेंचमार्क के बाहर अभी असत्यापित हैं।

## अक्सर पूछे जाने वाले प्रश्न

### Muse Glimmer 1.5 किस लाइसेंस का उपयोग करता है?

Meta ने Muse Glimmer 1.5 को Apache 2.0 ओपन-वेट्स लाइसेंस के तहत जारी किया है। [1][6]

### उपभोक्ताओं को कौन-सा Hugging Face चेकपॉइंट चुनना चाहिए?

Meta Apple Silicon, CPU, AMD/Intel और pre-Blackwell GPU पर llama.cpp के लिए Muse-Glimmer-1.5-30B-GGUF (17.4 GB + 1.9 GB बंडल्ड ड्राफ़्टर) की सिफ़ारिश करता है, और Blackwell+ NVIDIA GPU पर SGLang या vLLM के लिए NVFP4 की। INT4 चेकपॉइंट इंजन लेखकों और कस्टम कन्वर्टर के लिए है। [3][4][5][8]

### 10 लाख टोकन के कॉन्टेक्स्ट के लिए कितनी मेमोरी चाहिए?

4-बिट KV-कैश क्वांटाइज़ेशन के साथ, वेट्स प्लस 1M KV कैश लगभग 21.8 GiB (NVFP4) से लेकर लगभग 22.1 GiB (INT4) तक लेते हैं, लगभग 2.5-3.5 GiB रनटाइम बफ़र को छोड़कर। Meta के अनुसार 32 GB RAM 1M कॉन्टेक्स्ट में फ़िट होती है, जबकि 24 GiB GPU 512K कॉन्टेक्स्ट में, या विज़न एनकोडर के CPU ऑफ़लोडिंग के साथ 1M में फ़िट होते हैं। [1]

### क्या स्वतंत्र हार्डवेयर बेंचमार्क पहले से उपलब्ध हैं?

इन रिलीज़-दिवस स्रोतों में अभी नहीं। Meta यह भी नोट करता है कि upstream इंजन एकीकरण अभी जारी है और उन बदलावों के लागू होने पर गति में सुधार हो सकता है। [8]

## उद्धृत करने योग्य वाक्य

- 18 दिसंबर 2026 को Meta ने Muse Glimmer 1.5 जारी किया, जो Apache 2.0 लाइसेंस के तहत एक 30-अरब-पैरामीटर डेंस मल्टीमोडल मॉडल (टेक्स्ट, इमेज, वीडियो) है। [1][8]
- Meta पाँच मुख्य वेरिएंट वितरित करता है: BF16 (59.6 GB), GGUF Q4_K (17.4 GB), NVFP4 (17.4 GB), पैक्ड INT4 (16.0 GB) और ExecuTorch, जो DFlash-2 स्पेक्युलेटिव-डिकोडिंग ड्राफ़्टर के साथ आते हैं। [2][3][4][5][8]
- 4-बिट KV-कैश क्वांटाइज़ेशन के साथ, वेट्स प्लस 1M कॉन्टेक्स्ट लगभग 21.8 GiB (NVFP4, 1.3% गिरावट) या 22.1 GiB (INT4, 2.0% गिरावट) लेते हैं, लगभग 2.5-3.5 GiB रनटाइम बफ़र को छोड़कर। [1]
- xhigh रीज़निंग प्रयास पर Meta DeepSWE v1.1 को 74.1, Terminal-Bench 4.1-AA को 34.9 और AutomationBench-AA को 65.0 रिपोर्ट करता है। [1]
- Meta की मूल्यांकन पद्धति नोट करती है कि तृतीय-पक्ष बेसलाइन ऐसी सामान्य सेटिंग्स के साथ चलाए गए थे, जो हर प्रदाता के लिए विशेष रूप से ट्यून नहीं थीं। [7]
- Meta GETTING_STARTED.md में चेतावनी देता है कि upstream इंजन समर्थन अभी आ रहा है और अभी इष्टतम गति की अपेक्षा नहीं करनी चाहिए। [8]

## समयरेखा

- 2026-12-04: Meta ने अपने रिलीज़ तुलना चार्ट में उपयोग किए गए Artificial Analysis Intelligence Index v5.0.2 स्कोर लिए। [7]
- 2026-12-18: Meta ने Muse Glimmer 1.5 के वेट्स (BF16, GGUF, NVFP4, INT4, ExecuTorch), DFlash-2 ड्राफ़्टर और muse-inference को Apache 2.0 के तहत जारी किया। [1][2][8]

## स्रोत

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. प्रकाशित 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (जांचा गया 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). प्रकाशित 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (जांचा गया 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). प्रकाशित 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (जांचा गया 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). प्रकाशित 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (जांचा गया 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). प्रकाशित 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (जांचा गया 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. प्रकाशित 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (जांचा गया 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (जांचा गया 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). प्रकाशित 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (जांचा गया 2026-12-19; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Muse Glimmer 1.5." संस्करण 048a617d, 2026-12-19. https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/hi/wiki/muse-glimmer-1-5](https://mimirwiki.com/hi/wiki/muse-glimmer-1-5)
