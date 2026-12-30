---
title: "MiniCPM-o 5.5"
subtitle: "एक साथ सुनने, देखने और बोलने वाला ओपन AI मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
language: hi
page_class: entity
revision_sha256: b224609686867248f5b53d43072db9e3bf3ec21d1dc99f27ed3602196ca2f8f5
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/hi/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/hi/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/hi/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/hi/wiki/minicpm-o-5-5](https://mimirwiki.com/hi/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 एक ओपन AI मॉडल है जो एक ही समय पर सुनता और बोलता है, जिसके निःशुल्क Apache 2.0 मॉडल वेट्स 29 दिसंबर 2026 को जारी किए गए थे। जब कोई उपयोगकर्ता बीच में टोकता है या अनुरोध बदलता है, तो MiniCPM-o 5.5 तुरंत प्रतिक्रिया देता है, और यह बोलते समय ही खोज जैसे उपकरणों का उपयोग करता है। इस मॉडल में कुल 35 अरब पैरामीटर (सीखी गई आंतरिक संख्याएं) हैं और यह एक बार में लगभग 3 अरब पैरामीटर सक्रिय करता है। डेवलपर्स का कहना है कि MiniCPM-o 5.5 स्थानीय रूप से M4 iPad पर चल सकता है। इसके आधिकारिक भाषा टैग में केवल अंग्रेज़ी और चीनी भाषाएं सूचीबद्ध हैं।

MiniCPM-o 5.5 एक ओपन AI मॉडल है जो बोलने और बाहरी उपकरणों का उपयोग करने के साथ-साथ लगातार लाइव कैमरा वीडियो और ऑडियो को प्रोसेस करता है। सिंघुआ विश्वविद्यालय (Tsinghua University) के THUNLP समूह और चीनी AI कंपनी ModelBest के शोधकर्ताओं ने MiniCPM-o श्रृंखला के एक नए संस्करण के रूप में MiniCPM-o 5.5 को विकसित किया। ModelBest ने पहले 23 दिसंबर 2026 को API एक्सेस खोला, और OpenBMB ने 29 दिसंबर 2026 को Apache License 2.0 के तहत डाउनलोड करने योग्य मॉडल वेट्स (model weights) जारी किए।

**अन्य नाम:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## मुख्य तथ्य

- **API रिलीज़:** 23 दिसंबर 2026 [1]
- **मॉडल वेट्स रिलीज़:** 29 दिसंबर 2026 (Hugging Face और ModelScope) [1]
- **लाइसेंस:** Apache License 2.0 (निःशुल्क कोड और मॉडल वेट्स) [2]
- **मॉडल का आकार:** कुल 35 अरब पैरामीटर, प्रति चरण लगभग 3 अरब सक्रिय (35B-A3B MoE) [6]
- **आधिकारिक भाषा टैग:** केवल अंग्रेज़ी और चीनी (स्थिति 2026-12-30) [2]
- **वेट प्रारूप:** BF16, GGUF, GPTQ, AWQ और INT4 [2]

## बुनियादी जानकारी

- **डेवलपर:** सिंघुआ विश्वविद्यालय (Tsinghua University) THUNLP और ModelBest (OpenBMB) [6]
- **API रिलीज़ तिथि:** 2026-12-23 [1]
- **मॉडल वेट्स रिलीज़ तिथि:** 2026-12-29 [1]
- **लाइसेंस:** Apache License 2.0 [2]
- **आर्किटेक्चर:** 35B-A3B विशेषज्ञों का मिश्रण (Mixture-of-Experts, MoE) [1]
- **कुल पैरामीटर:** 35 अरब [6]
- **सक्रिय पैरामीटर:** प्रति अनुमान चरण (inference step) लगभग 3 अरब [6]
- **संदर्भ विंडो:** 256K टोकन (Sina द्वारा रिपोर्ट किया गया) [7]
- **आधिकारिक भाषा टैग:** अंग्रेज़ी, चीनी [2]
- **प्रकाशित प्रारूप:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **ऑन-डिवाइस मेमोरी लक्ष्य:** अनुकूलन के बाद 7.58 GiB (42.4 GiB से कम होकर, डेवलपर आंकड़ा) [1]
- **सहयोगी डेस्कटॉप ऐप:** CPM-o Desktop (Apache 2.0) [5]

## MiniCPM-o 5.5 क्या है

MiniCPM-o 5.5 एक ओपन मल्टीमॉडल (बहु-माध्यम) AI मॉडल है जो एक ही समय पर लाइव वीडियो देखता है, ऑडियो सुनता है, बोलता है और बाहरी उपकरणों को कॉल करता है।[1][2] सिंघुआ विश्वविद्यालय की प्राकृतिक भाषा प्रसंस्करण प्रयोगशाला (THUNLP) और चीनी AI कंपनी ModelBest ने OpenBMB परियोजना के तहत इस मॉडल का निर्माण किया है।[1][6] डेवलपर्स MiniCPM-o 5.5 को अपने शब्दों में दुनिया का पहला मूल द्विदिश एकसाथ संचार (native full-duplex) और सर्व-माध्यम एजेंट मॉडल (omni-modal agent model) बताते हैं।[1][6]

ModelBest ने 23 दिसंबर 2026 को अपने TechDay कार्यक्रम में MiniCPM-o 5.5 को पेश किया और डेवलपर्स के लिए एक ऑनलाइन डेमो तथा API खोला।[1][6] छह दिन बाद, 29 दिसंबर 2026 को, OpenBMB ने डाउनलोड करने योग्य मॉडल वेट्स, दस्तावेज़ीकरण और परिनियोजन मार्गदर्शिकाओं को ओपन-सोर्स कर दिया।[1] इससे पहले 24 दिसंबर को Pandaily और Sina की रिपोर्टों में डाउनलोड करने योग्य फ़ाइलों के सार्वजनिक होने से पूर्व API लॉन्च को कवर किया गया था।[6][7] नीचे दी गई तालिका 30 दिसंबर 2026 तक OpenBMB के GitHub, Hugging Face और प्रेस रिपोर्टों में प्रकाशित मुख्य विशिष्टताओं का सारांश प्रस्तुत करती है।[1][2][6]

| मद | विवरण |
| --- | --- |
| API रिलीज़ | 23 दिसंबर 2026 |
| मॉडल वेट्स रिलीज़ | 29 दिसंबर 2026 |
| लाइसेंस | Apache 2.0 |
| आकार | कुल 35 अरब पैरामीटर, एक बार में लगभग 3 अरब सक्रिय |
| सूचीबद्ध भाषाएं | अंग्रेज़ी, चीनी |
| फ़ाइल प्रारूप | BF16, GGUF, GPTQ, AWQ, INT4 |

पैरामीटर वे सीखी गई आंतरिक संख्याएं होती हैं जिनका उपयोग कोई AI मॉडल इनपुट को समझने और उत्तर उत्पन्न करने के लिए करता है।[6] MiniCPM-o 5.5 विशेषज्ञों का मिश्रण (Mixture-of-Experts, MoE) डिज़ाइन का उपयोग करता है जो कुल 35 अरब पैरामीटर संग्रहीत करता है, जबकि प्रत्येक चरण में केवल लगभग 3 अरब पैरामीटर ही सक्रिय करता है।[6][7] Sina ने रिपोर्ट किया कि MiniCPM-o 5.5 256K-टोकन की संदर्भ विंडो (context window) का समर्थन करता है, जो यह निर्धारित करती है कि मॉडल बातचीत के इतिहास का कितना हिस्सा सक्रिय रख सकता है।[7]

## MiniCPM-o 5.5 कैसे सुनता, बोलता और कार्य करता है

MiniCPM-o 5.5 द्विदिश एकसाथ संवाद (full-duplex interaction) का उपयोग करता है, जो फ़ोन कॉल के समान दो-तरफ़ा संचार मोड है जिसमें दोनों पक्ष एक साथ बोल और सुन सकते हैं।[1][2] पहले की वॉयस प्रणालियां आमतौर पर उत्तर प्रोसेस करने से पहले उपयोगकर्ता के बोलना बंद करने की प्रतीक्षा करती थीं।[2][7] MiniCPM-o 5.5 बोलते समय या बाहरी उपकरण चलाते समय भी लाइव कैमरा फ़्रेम और माइक्रोफ़ोन ऑडियो को लगातार पढ़ता रहता है।[1][2]

OpenBMB बताता है कि MiniCPM-o 5.5 OmniAgent-Flow नामक फ़्रेमवर्क पर चलता है।[1][2] OmniAgent-Flow समय-विभाजन बहुसंकेतन (time-division multiplexing, TDM) का उपयोग करता है, जो एक समय-निर्धारण तकनीक है और प्रत्येक सेकंड को वीडियो, ऑडियो, वाणी, तर्क (reasoning) और टूल कॉल के लिए तेज़ स्लॉट में विभाजित करती है।[1][2] चूंकि सभी स्ट्रीम एक ही समयरेखा साझा करती हैं, इसलिए जब कोई उपयोगकर्ता बीच में टोकता है या निर्देश बदलता है तो मॉडल तुरंत समायोजन कर लेता है।[1][2] Pandaily ने उल्लेख किया कि पिछला MiniCPM-o 4.5 मॉडल एक साथ देख, सुन और बोल सकता था, जबकि MiniCPM-o 5.5 इसमें लाइव तर्क और बातचीत के बीच में उपकरणों के उपयोग को जोड़ता है।[6]

डेवलपर्स DuFlex नामक परत के माध्यम से भी MiniCPM-o 5.5 को अनुकूलित कर सकते हैं।[1][2] DuFlex डेवलपर्स को यह कॉन्फ़िगर करने देता है कि मॉडल वीडियो या स्क्रीन फ़ीड में किस चीज़ की निगरानी करे, कब शांत रहे, और उत्तर वाणी के रूप में दिखाई दें या विज़ुअल कार्ड के रूप में।[2][6] लंबे कार्यों के लिए, OpenBMB ने CPM-o Desktop नामक एक ओपन-सोर्स ऐप जारी किया।[5] CPM-o Desktop अग्रभूमि (foreground) में लाइव बातचीत संभालने के लिए MiniCPM-o 5.5 को सक्रिय रखता है, जबकि लंबे कार्यों को पृष्ठभूमि (background) में भेज देता है।[1][5] AgentBus नामक संदेश बस (message bus) के माध्यम से, यह ऐप Codex और Claude Code जैसे पृष्ठभूमि कोडिंग उपकरणों का समन्वय करता है।[1][5]

## डिवाइस या सर्वर पर MiniCPM-o 5.5 चलाना

OpenBMB ने MiniCPM-o 5.5 को स्थानीय डिवाइसों और सर्वर अनुमान इंजनों (server inference engines) दोनों पर चलने के लिए डिज़ाइन किया है।[1][2] परिमाणीकरण (quantization) एक संपीड़न विधि है जो मॉडल की संख्याओं को कम परिशुद्धता में संग्रहीत करती है ताकि वह कम मेमोरी में फ़िट हो सके और तेज़ी से चले।[2][3] OpenBMB का कहना है कि इसके Lookahead Expert Scheduling 2.0 (LES 2.0) सॉफ़्टवेयर और परिमाणीकरण अनुकूलन ऑन-डिवाइस मेमोरी उपयोग को 82 प्रतिशत कम करके 42.4 GiB से 7.58 GiB तक ले आते हैं।[1][2]

OpenBMB रिपोर्ट करता है कि ये अनुकूलन P95 निर्णय विलंबता (P95 decision latency), यानी सबसे धीमे 5 प्रतिशत फ़्रेम निर्णयों के लिए आवश्यक समय को 2.28 सेकंड से घटाकर 0.88 सेकंड कर देते हैं।[1][2] इन परिवर्तनों के आधार पर, OpenBMB का कहना है कि MiniCPM-o 5.5 एक M4 iPad पर स्थानीय रूप से रीयल-टाइम फुल-डुप्लेक्स संवाद चला सकता है।[1][2] Apple Silicon Mac कंप्यूटरों के लिए, CPM-o Desktop रिपॉज़िटरी एक-क्लिक स्थानीय Q4_K_M सेटअप का उल्लेख करती है, जिसके लिए 32 GB एकीकृत मेमोरी (unified memory) और डाउनलोड के लिए लगभग 23 GiB स्थान की सिफ़ारिश की गई है।[5] Hugging Face GGUF रिपॉज़िटरी में 4-बिट Q4_K_M के लिए 21.2 GB और 8-बिट Q8_0 के लिए 36.9 GB जैसी संपीड़ित फ़ाइलें सूचीबद्ध हैं।[3] असंपीड़ित 16-बिट F16 फ़ाइल 69.4 GB की है।[3]

स्थानीय या क्लाउड सर्वर चलाने वाले डेवलपर्स के लिए, OpenBMB vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni और Hugging Face Transformers के लिए समर्थन सूचीबद्ध करता है।[1][2] आधिकारिक vLLM समर्थित मॉडल पृष्ठ पर, openbmb/MiniCPM-o-5_5 टेक्स्ट आउटपुट नोट के साथ MiniCPMO आर्किटेक्चर के अंतर्गत दिखाई देता है।[4] OpenBMB यह भी कहता है कि यह मॉडल रिलीज़ के दिन से ही Huawei Ascend, Intel, AMD, MetaX, Houmo AI और Calculet चिप्स पर चल रहा है, तथा FlagOS के माध्यम से अन्य चिप्स को भी समर्थन प्राप्त है।[1]

## डेवलपर्स द्वारा रिपोर्ट किए गए MiniCPM-o 5.5 परीक्षण स्कोर

OpenBMB ने अपने GitHub और Hugging Face पृष्ठों पर MiniCPM-o 5.5 के बेंचमार्क स्कोर प्रकाशित किए हैं।[1][2] नीचे दी गई तालिका में प्रत्येक स्कोर सीधे डेवलपर्स द्वारा मापा और रिपोर्ट किया गया था, और OpenBMB इन परिणामों को 100 अरब से कम पैरामीटर वाले सर्व-माध्यम (omni-modal) मॉडलों में अत्याधुनिक (state-of-the-art) बताता है।[1][2]

| परीक्षण | MiniCPM-o 5.5 | तुलनात्मक मॉडल |
| --- | --- | --- |
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live 59.0 |

ModelBest के 23 दिसंबर के TechDay कार्यक्रम में पहले प्रस्तुत किए गए स्कोर दो बेंचमार्क पर थोड़े भिन्न थे।[6][7] Pandaily और Sina ने TechDay प्रस्तुति के आंकड़ों में Omni-StreamingEval पर 75.1 और FDB v1.5 पर 88.3 के साथ-साथ FDB v3 पर 60 प्रतिशत की रिपोर्ट दी थी।[6][7] Pandaily ने लाइव स्ट्रीम के दौरान उपकरण उपयोग के ModelBest के अपने परीक्षण OmniLiveAct पर 37 और वॉयस एजेंट परीक्षण tau-Voice पर 87.7 के डेवलपर स्कोर भी रिपोर्ट किए।[6]

Sina ने दृश्य-भाषा मॉडल (vision-language model) MiniCPM-V 4.7 35B-A3B के साथ MiniCPM-o 5.5 की तुलना करने वाले अतिरिक्त ModelBest मूल्यांकन आंकड़े रिपोर्ट किए।[7] उन डेवलपर परीक्षणों में, MiniCPM-o 5.5 ने दृश्य समझ (vision understanding) पर औसतन 70.8 और भाषा कार्यों पर 79.4 अंक प्राप्त किए।[7] ModelBest ने इन परिणामों को इस प्रमाण के रूप में प्रस्तुत किया कि लाइव आवाज़ जोड़ने से मुख्य टेक्स्ट और छवि क्षमताएं सुरक्षित रहीं।[7]

## MiniCPM-o 5.5 लाइसेंस, डाउनलोड और भाषा समर्थन

OpenBMB Apache License 2.0 के तहत MiniCPM-o 5.5 के कोड और मॉडल वेट्स वितरित करता है।[1][2] एक सॉफ़्टवेयर लाइसेंस कोड या मॉडल फ़ाइलों के उपयोग के लिए कानूनी शर्तें तय करता है, और Apache 2.0 श्रेय (attribution) देने के साथ निःशुल्क व्यक्तिगत, शोध और व्यावसायिक उपयोग की अनुमति देता है।[1][2] OpenBMB का सहयोगी CPM-o Desktop एप्लिकेशन भी Apache License 2.0 के तहत प्रकाशित किया गया है।[5]

उपयोगकर्ता Hugging Face और ModelScope से MiniCPM-o 5.5 फ़ाइलें डाउनलोड कर सकते हैं, जबकि दस्तावेज़ीकरण और सेटअप कोड GitHub पर उपलब्ध हैं।[1][2] OpenBMB Hugging Face और ModelScope पर पांच वेट प्रारूप प्रदान करता है: पूर्ण परिशुद्धता के लिए BF16, और साथ में GGUF, GPTQ, AWQ तथा INT4 परिमाणित (quantized) संस्करण।[2][3] OpenBMB तेज़ टेक्स्ट और विज़न डिकोडिंग के लिए BF16 प्रारूप में DSpark नामक एक वैकल्पिक ड्राफ़्ट मॉडल भी प्रकाशित करता है, साथ ही यह उल्लेख करता है कि DSpark फुल-डुप्लेक्स मोड का समर्थन नहीं करता है।[2]

openbmb/MiniCPM-o-5_5 के आधिकारिक Hugging Face मॉडल कार्ड पर सूचीबद्ध भाषा मेटाडेटा में केवल अंग्रेज़ी और चीनी शामिल हैं।[2] मॉडल के आधिकारिक भाषा टैग में कोरियाई भाषा दिखाई नहीं देती है।[2] इसके अलावा, CPM-o Desktop यूज़र इंटरफ़ेस में छह अंतर्निर्मित मेनू भाषाएं शामिल हैं: सरलीकृत चीनी, अंग्रेज़ी, फ़्रेंच, रूसी, जापानी और कोरियाई।[5]

## अक्सर पूछे जाने वाले प्रश्न

### MiniCPM-o 5.5 क्या है?

MiniCPM-o 5.5 सिंघुआ विश्वविद्यालय के THUNLP समूह और ModelBest का एक ओपन AI मॉडल है जो एक ही समय पर देखता, सुनता, बोलता और उपकरणों को कॉल करता है। यह 35 अरब पैरामीटर वाले विशेषज्ञों का मिश्रण (Mixture-of-Experts) आर्किटेक्चर का उपयोग करता है जो प्रति चरण लगभग 3 अरब पैरामीटर सक्रिय करता है। [1][6]

### क्या MiniCPM-o 5.5 का उपयोग निःशुल्क है?

Apache License 2.0 के तहत MiniCPM-o 5.5 के मॉडल वेट्स और कोड डाउनलोड करने तथा उपयोग करने के लिए निःशुल्क हैं, जिसमें व्यक्तिगत और व्यावसायिक दोनों तरह के उपयोग शामिल हैं। ModelBest के 23 दिसंबर के API लॉन्च के बाद, OpenBMB ने 29 दिसंबर 2026 को मॉडल फ़ाइलों को ओपन-सोर्स किया। [1][2]

### मैं MiniCPM-o 5.5 कहां से डाउनलोड कर सकता हूं?

आप Hugging Face से openbmb/MiniCPM-o-5_5 और openbmb/MiniCPM-o-5_5-gguf के अंतर्गत या ModelScope से MiniCPM-o 5.5 के मॉडल वेट्स डाउनलोड कर सकते हैं। सोर्स कोड, सेटअप गाइड और API लिंक OpenBMB/MiniCPM-o GitHub रिपॉज़िटरी में प्रकाशित हैं, और डेस्कटॉप ऐप OpenBMB/CPM-o-Desktop पर होस्ट किया गया है। [1][2][3][5]

### क्या MiniCPM-o 5.5 iPad या लैपटॉप पर चल सकता है?

OpenBMB का कहना है कि LES 2.0 और मेमोरी को 7.58 GiB तक कम करने वाले परिमाणीकरण (quantization) का उपयोग करके MiniCPM-o 5.5 एक M4 iPad पर स्थानीय रूप से रीयल टाइम में चलता है। Apple Silicon Mac के लिए, CPM-o Desktop रिपॉज़िटरी अपने स्थानीय Q4_K_M सेटअप हेतु 32 GB एकीकृत मेमोरी की सिफ़ारिश करती है। [1][2][5]

### GPT-Live-1 और Gemini 4 Live की तुलना में MiniCPM-o 5.5 कैसा है?

OpenBMB द्वारा प्रकाशित डेवलपर परीक्षणों में, MiniCPM-o 5.5 ने FDB v1.5 पर 86.4 स्कोर किया, जबकि GPT-Live-1 का स्कोर 80.1 था। उन्हीं OpenBMB परीक्षणों में, MiniCPM-o 5.5 ने FDB v3 पर Gemini 4 Live के 59.0 के मुकाबले 60.0 और Omni-StreamingEval पर Doubao-Seed-Realtime-1.0 के 61.5 के मुकाबले 76.6 स्कोर किया। [1][2]

### क्या MiniCPM-o 5.5 कोरियाई भाषा का समर्थन करता है?

MiniCPM-o 5.5 का आधिकारिक Hugging Face मॉडल कार्ड अपने भाषा टैग में केवल अंग्रेज़ी और चीनी को सूचीबद्ध करता है, और उसमें कोरियाई शामिल नहीं है। अलग से उपलब्ध CPM-o Desktop सहयोगी ऐप की छह अंतर्निर्मित इंटरफ़ेस भाषाओं में कोरियाई शामिल है। [2][5]

## उद्धृत करने योग्य वाक्य

- ModelBest ने 23 दिसंबर 2026 को MiniCPM-o 5.5 API जारी किया, और OpenBMB ने 29 दिसंबर 2026 को डाउनलोड करने योग्य मॉडल वेट्स को ओपन-सोर्स किया। [1][6]
- MiniCPM-o 5.5 को सिंघुआ विश्वविद्यालय के THUNLP समूह और ModelBest द्वारा विकसित किया गया था और इसे Apache License 2.0 के तहत जारी किया गया है। [1][2][6]
- MiniCPM-o 5.5 कुल 35 अरब पैरामीटर और अनुमान (inference) के दौरान सक्रिय रहने वाले लगभग 3 अरब पैरामीटर के साथ 35B-A3B विशेषज्ञों का मिश्रण (Mixture-of-Experts) आर्किटेक्चर का उपयोग करता है। [1][6]
- OpenBMB का कहना है कि LES 2.0 के साथ ऑन-डिवाइस अनुकूलन MiniCPM-o 5.5 के मेमोरी उपयोग को 42.4 GiB से घटाकर 7.58 GiB और P95 निर्णय विलंबता को 2.28 सेकंड से घटाकर 0.88 सेकंड कर देते हैं, जिससे M4 iPad पर स्थानीय निष्पादन संभव होता है। [1][2]
- GitHub और Hugging Face पर स्व-रिपोर्ट किए गए डेवलपर बेंचमार्क में, MiniCPM-o 5.5 ने Omni-StreamingEval पर 76.6, FDB v1.5 पर 86.4 और FDB v3 पर 60.0 अंक प्राप्त किए। [1][2]
- OpenBMB Hugging Face और ModelScope पर BF16, GGUF, GPTQ, AWQ और INT4 प्रारूपों में MiniCPM-o 5.5 वेट्स प्रकाशित करता है। [2][3]
- आधिकारिक vLLM समर्थित मॉडल पृष्ठ टेक्स्ट आउटपुट समर्थन के साथ MiniCPMO आर्किटेक्चर के अंतर्गत openbmb/MiniCPM-o-5_5 को सूचीबद्ध करता है। [4]
- openbmb/MiniCPM-o-5_5 का Hugging Face मॉडल कार्ड अपने आधिकारिक भाषा मेटाडेटा में केवल अंग्रेज़ी और चीनी को सूचीबद्ध करता है। [2]

## समयरेखा

- 2026-12-23: ModelBest ने अपने TechDay कार्यक्रम में MiniCPM-o 5.5 का अनावरण किया और API तथा ऑनलाइन डेमो एक्सेस खोला। [1][6][7]
- 2026-12-24: Pandaily और Sina ने MiniCPM-o 5.5 के TechDay लॉन्च और स्व-रिपोर्ट किए गए बेंचमार्क स्कोर की कवरेज प्रकाशित की। [6][7]
- 2026-12-29: OpenBMB ने Hugging Face और ModelScope पर Apache License 2.0 के तहत MiniCPM-o 5.5 के मॉडल वेट्स को ओपन-सोर्स किया। [1][2][5]
- 2026-12-30: CPM-o Desktop ने Apple Silicon Mac के लिए एक-क्लिक स्थानीय Q4_K_M सेटअप और LivePilot macOS कंप्यूटर नियंत्रण जोड़ा। [5]

## स्रोत

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (जांचा गया 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (जांचा गया 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (जांचा गया 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (जांचा गया 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (जांचा गया 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. प्रकाशित 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (जांचा गया 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. प्रकाशित 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (जांचा गया 2026-12-30; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "MiniCPM-o 5.5." संस्करण b2246096, 2026-12-30. https://mimirwiki.com/hi/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/hi/wiki/minicpm-o-5-5](https://mimirwiki.com/hi/wiki/minicpm-o-5-5)
