---
title: "Google LiteRT"
subtitle: "Google का क्रॉस-प्लैटफ़ॉर्म ऑन-डिवाइस ML और GenAI रनटाइम, 17 दिसंबर 2026 को डेस्कटॉप एक्सेलेरेटर के साथ अद्यतन"
canonical_url: https://mimirwiki.com/hi/wiki/google-litert
language: hi
page_class: entity
revision_sha256: 6b70e4dc5e36da4b94faafa6cbbdcd08be9c65146c5650ba68df120246a3e9f7
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/google-litert.md
  txt: https://mimirwiki.com/hi/wiki/google-litert.txt
  json: https://mimirwiki.com/hi/wiki/google-litert.json
  jsonld: https://mimirwiki.com/hi/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/hi/wiki/google-litert](https://mimirwiki.com/hi/wiki/google-litert)

# Google LiteRT

> 17 दिसंबर 2026 को Google ने LiteRT में Gemma 4 को स्थानीय रूप से चलाने के लिए तीन नए नेटिव डेस्कटॉप हार्डवेयर एक्सेलेरेटर पेश किए: NVIDIA TensorRT RTX (Windows/Linux), Apple Neural Engine पर Apple Core AI (macOS), और Intel NPU पर Intel OpenVINO (Windows)। Google के आंतरिक बेंचमार्क के अनुसार चुने गए उपकरणों पर बेसलाइन पथों की तुलना में लंबे-संदर्भ प्रीफ़िल और डिकोड तेज़ रहे तथा ऊर्जा खपत में भारी कमी आई, लेकिन स्वतंत्र क्रॉस-हार्डवेयर परीक्षणों ने अभी यह पुष्टि नहीं की है कि ये लाभ कितने व्यापक रूप से लागू होते हैं।

Google LiteRT एक ऑन-डिवाइस मशीन लर्निंग और जेनरेटिव AI रनटाइम है, जिसे Google AI Edge ने मोबाइल, डेस्कटॉप और एज प्लेटफ़ॉर्म पर उच्च-प्रदर्शन तैनाती के लिए विकसित किया है।

**अन्य नाम:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## मुख्य तथ्य

- **विकासकर्ता:** Google AI Edge [4]
- **डेस्कटॉप अद्यतन तिथि:** 17 दिसंबर 2026 [1]
- **नए बैकएंड:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **प्रमुख डेमो मॉडल:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **स्रोत रिपॉज़िटरी:** github.com/google-ai-edge/LiteRT और LiteRT-LM [6]

## बुनियादी जानकारी

- **विकासकर्ता:** Google AI Edge [4]
- **श्रेणी:** ऑन-डिवाइस ML और जेनरेटिव AI इनफ़रेंस रनटाइम [6]
- **LLM सहयोगी:** LiteRT-LM [7]
- **डेस्कटॉप बैकएंड (दिसं 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **OS लक्ष्य:** Windows, Linux, macOS, मोबाइल और एज [1]
- **बेंचमार्क सावधानी:** Google के आंतरिक परीक्षण (दिसं 2026); कार्यभार के अनुसार भिन्न [1]

## LiteRT और LiteRT-LM क्या करते हैं

LiteRT Google का ऑन-डिवाइस रनटाइम है, जो विभिन्न एज प्लेटफ़ॉर्म पर मशीन लर्निंग और जेनरेटिव AI मॉडल चलाने के लिए बनाया गया है। यह एक पोर्टेबल API प्रदान करता है, जिससे विक्रेता-विशिष्ट कस्टम कंपाइलेशन कोड की आवश्यकता नहीं पड़ती।[1][6] अपने सामान्य रनटाइम दस्तावेज़ों के साथ, Google स्थानीय बड़े भाषा मॉडल (LLM) के निष्पादन के लिए विशेष रूप से LiteRT-LM का रखरखाव करता है।[7]

17 दिसंबर 2026 को Google ने घोषणा की कि उसने Gemma 4 ओपन-वेट मॉडलों के GPU और NPU पर स्थानीय निष्पादन को तेज़ करने के लिए NVIDIA, Apple और Intel के साथ मिलकर सह-विकसित नेटिव डेस्कटॉप हार्डवेयर एक्सेलेरेटर की घोषणा की।[1]

## 17 दिसंबर 2026 को पेश किए गए तीन डेस्कटॉप बैकएंड

| बैकएंड | OS / हार्डवेयर लक्ष्य | परीक्षित Gemma 4 मॉडल | Google आंतरिक बेंचमार्क दावा |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows और Linux (RTX GPU, जैसे RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | 64k प्रीफ़िल 7,157 टोकन/सेकंड (llama.cpp की तुलना में 1.6x; TTFT 15.1s -> 9.0s), डिकोड 159.8 टोकन/सेकंड (1.4x / +48%) [1] |
| Apple Core AI (ANE) | macOS (MacBook Pro M4 Pro Neural Engine) | Gemma 4 E2B | डिफ़ॉल्ट LiteRT GPU बैकएंड की तुलना में 13.2x कम ऊर्जा के साथ 1.5x तेज़ सारांश (~92%) [1][2] |
| Intel OpenVINO toolkit | Windows (Core Ultra Series 3 NPU, जैसे 386H) | Gemma 4 12B | integrated GPU (WebGPU) की तुलना में लगभग आधी SoC डिकोड ऊर्जा प्रति टोकन पर लगभग 1.3x तेज़ डिकोड [1] |

प्रत्येक बैकएंड एक अलग डिवाइस वर्ग और मॉडल संस्करण को लक्षित करता है, और पहली बार लोड होने पर मॉडलों को कंपाइल या विशेषीकृत करके उन्हें स्थानीय रूप से कैश करता है।[1]

## लंबे संदर्भ की मेमोरी और पोर्टेबिलिटी नोट्स

16 GB VRAM वाले NVIDIA GeForce RTX 5080 पर Gemma 4 26B-A4B के लिए, Google ने नोट किया कि expert weights लगभग 11.6 GB लेते हैं। इसलिए LiteRT KV कैश को VRAM में रखता है और overflow weights को CUDA host-mapped memory के ज़रिए स्ट्रीम करता है, ताकि 256k संदर्भ तक समर्थन मिल सके (128k और 256k के लिए कम से कम 20 GiB मुक्त होस्ट मेमोरी आवश्यक है)।[1] Microsoft Surface Laptop Ultra पर NVIDIA RTX Spark और 32k संदर्भ पर, Google ने 3,687 टोकन/सेकंड प्रीफ़िल रिपोर्ट किया, जिससे पहले टोकन तक का समय 42% घटकर 14.8s से 8.6s हो गया, और 72.7 टोकन/सेकंड डिकोड।[1]

Google ने यह भी नोट किया कि TensorRT RTX उसके Antigravity SDK कोडिंग एजेंट टूलकिट के भीतर एक ऑप्ट-इन बैकएंड के रूप में उपलब्ध है, साथ ही स्टैंडअलोन Windows और Linux इंटीग्रेशन गाइड भी हैं।[1]

## बेंचमार्क का दायरा और असत्यापित कारक

17 दिसंबर 2026 को रिपोर्ट किए गए सभी स्पीडअप और ऊर्जा-दक्षता आंकड़े Google के आंतरिक बेंचमार्क से आते हैं। ये विशिष्ट हार्डवेयर, Windows 11 पावर-प्लान, क्वांटाइज़ेशन और warm-cache सेटिंग्स के अंतर्गत मापे गए थे (उदाहरण के लिए, LiteRT-LM TensorRT RTX 1.7 blockwise INT4 QAT बनाम llama.cpp v1.1.1 Unsloth QAT UD-Q4_K_XL, MTP drafter के बिना)।[1] क्या इसी तरह के लाभ अन्य GPU, ड्राइवरों, ऑपरेटिंग सिस्टम, कार्यभारों और cold-cache रनों में भी लागू होते हैं, यह व्यापक स्वतंत्र बेंचमार्क लंबित रहने तक अपुष्ट है।

## अक्सर पूछे जाने वाले प्रश्न

### Google ने दिसंबर 2026 में LiteRT में कौन-से डेस्कटॉप एक्सेलेरेटर जोड़े?

Google ने NVIDIA TensorRT RTX (Windows/Linux), Apple Neural Engine को लक्षित करने वाला Apple Core AI (macOS), और Intel Core Ultra Series 3 NPU को लक्षित करने वाला Intel OpenVINO (Windows) जोड़ा। [1]

### क्या तीनों बैकएंड एक ही Gemma 4 मॉडल को लक्षित करते हैं?

नहीं। Google ने NVIDIA TensorRT RTX पर Gemma 4 26B-A4B, Apple Core AI और Neural Engine पर Gemma 4 E2B, तथा Intel OpenVINO और NPU पर Gemma 4 12B का प्रदर्शन किया। [1]

### क्या 1.6x स्पीडअप और 13.2x ऊर्जा कमी स्वतंत्र रूप से सत्यापित है?

नहीं। ये आंकड़े Google के दिसंबर 2026 के आंतरिक बेंचमार्क से हैं, जो विशिष्ट मॉडलों, क्वांटाइज़ेशन फ़ॉर्मैट, पावर सेटिंग्स और हार्डवेयर का उपयोग करते हैं। परिणाम कार्यभार और डिवाइस के अनुसार भिन्न होते हैं। [1]

### RTX 5080 पर 256k संदर्भ के लिए कितनी सिस्टम मेमोरी चाहिए?

Google के बेंचमार्क फ़ुटनोट के अनुसार, 16 GB VRAM वाले RTX 5080 पर 128k और 256k संदर्भ चलाने के लिए कम से कम 20 GiB मुक्त होस्ट मेमोरी आवश्यक है। [1]

## उद्धृत करने योग्य वाक्य

- Google LiteRT एक ऑन-डिवाइस ML और जेनरेटिव AI रनटाइम है, जिसे स्थानीय LLM तैनाती के लिए LiteRT-LM के साथ जोड़ा गया है। [6][7]
- 17 दिसंबर 2026 को Google ने LiteRT के लिए NVIDIA TensorRT RTX, Apple Core AI और Intel OpenVINO डेस्कटॉप एक्सेलेरेटर बैकएंड की घोषणा की। [1]
- Google के आंतरिक RTX 5080 64k-संदर्भ बेंचमार्क में, Gemma 4 26B-A4B के लिए TensorRT RTX 1.7 ने 7,157 टोकन/सेकंड प्रीफ़िल (llama.cpp पर TTFT 15.1s बनाम 9.0s) और 159.8 टोकन/सेकंड डिकोड (+48%) हासिल किया। [1]
- M4 Pro वाले MacBook Pro पर, Google ने रिपोर्ट किया कि Core AI के माध्यम से Apple Neural Engine पर चल रहा Gemma 4 E2B, LiteRT के डिफ़ॉल्ट GPU बैकएंड की तुलना में 1.5x तेज़ चला और 13.2x कम ऊर्जा खपत हुई। [1][2]
- Intel Core Ultra 9 386H NPU पर OpenVINO के माध्यम से, Google ने रिपोर्ट किया कि Gemma 4 12B ने integrated GPU (WebGPU) की तुलना में प्रति टोकन लगभग आधी SoC डिकोड ऊर्जा पर लगभग 1.3x तेज़ डिकोड हासिल किया। [1]
- Google ने नोट किया कि दिसंबर 2026 के सभी डेस्कटॉप आंकड़े विशिष्ट क्वांटाइज़ेशन और warm-cache शर्तों के अंतर्गत आंतरिक बेंचमार्क को दर्शाते हैं। [1]

## समयरेखा

- 2026-12-17: Google Developers Blog ने Gemma 4 को डेस्कटॉप पर चलाने के लिए LiteRT हेतु TensorRT RTX, Apple Core AI और Intel OpenVINO एक्सेलेरेटर की घोषणा की। [1]
- 2026-12-18: ट्रेड कवरेज ने RTX 5080 की रिपोर्ट की गई लेटेंसी और M4 Pro Neural Engine के ऊर्जा-कमी दावों को प्रमुखता से दिखाया। [2]

## स्रोत

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. प्रकाशित 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (जांचा गया 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. प्रकाशित 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (जांचा गया 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (जांचा गया 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (जांचा गया 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (जांचा गया 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (जांचा गया 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (जांचा गया 2026-12-19; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Google LiteRT." संस्करण 6b70e4dc, 2026-12-19. https://mimirwiki.com/hi/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/hi/wiki/google-litert](https://mimirwiki.com/hi/wiki/google-litert)
