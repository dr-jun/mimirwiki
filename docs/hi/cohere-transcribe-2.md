---
title: "Cohere Transcribe 2"
subtitle: "शब्द-स्तरीय टाइमस्टैम्प वाला Cohere का स्वचालित वाक् पहचान मॉडल परिवार, जिसके वेट Apache 2.0 के तहत खुले हैं"
canonical_url: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
language: hi
page_class: entity
revision_sha256: e3754ae73a3f95622fc6570e0817616b308878c91183d591ac1e954bea16c9f2
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/hi/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/hi/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/hi/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/hi/wiki/cohere-transcribe-2](https://mimirwiki.com/hi/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 स्वचालित वाक् पहचान मॉडल परिवार है, जिसे 7 दिसंबर 2026 को Apache 2.0 के तहत दो आकारों में जारी किया गया: 2B (cohere-transcribe-2.0) और 450M Nano (cohere-transcribe-2.0-nano)। दोनों कोरियाई समेत 14 भाषाओं का प्रतिलेखन करते हैं, उसी एनकोडर पास में 10 मिलीसेकंड के विभेदन वाले शब्द-स्तरीय टाइमस्टैम्प बनाते हैं और ज्यों का त्यों या संपादित प्रतिलेखन देते हैं। Cohere के अनुसार, अंग्रेज़ी में शब्द त्रुटि दर (WER) 2B मॉडल के लिए 4.39% और Nano के लिए 5.22% है।

Cohere Transcribe 2 खुले वेट वाला स्वचालित वाक् पहचान (ASR) मॉडल परिवार है, जिसे Cohere ने 7 दिसंबर 2026 को Apache 2.0 लाइसेंस के तहत जारी किया। इसमें 2B पैरामीटर वाला बेस मॉडल (cohere-transcribe-2.0) और 450M पैरामीटर वाला छोटा मॉडल (cohere-transcribe-2.0-nano) शामिल हैं। दोनों कोरियाई समेत 14 भाषाओं में प्रतिलेखन, भाषा की स्वचालित पहचान और शब्द-स्तरीय टाइमस्टैम्प का समर्थन करते हैं।

**अन्य नाम:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## मुख्य तथ्य

- **रिलीज़ की तारीख:** 2026-12-07 [1]
- **मॉडल के आकार:** 2B (बेस) और 450M (Nano) [3]
- **लाइसेंस:** Apache 2.0 [3]
- **समर्थित भाषाएँ:** 14 भाषाएँ (कोरियाई समेत) [3]
- **अंग्रेज़ी में रिपोर्ट की गई शब्द त्रुटि दर (WER):** 4.39% (2B) / 5.22% (Nano) [1]

## बुनियादी जानकारी

- **डेवलपर:** Cohere / Cohere Labs [5]
- **रिलीज़ की तारीख:** 2026-12-07 [1]
- **मॉडल आईडी:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **पैरामीटर की संख्या:** 2B (बेस) और 450M (Nano, शोधपत्र के सार में लगभग 0.5B) [3]
- **लाइसेंस:** Apache 2.0 (खुले वेट और API) [3]
- **भाषाएँ:** 14 भाषाएँ (EN, KO, JA, ZH, AR और 9 यूरोपीय/VI भाषाएँ) [3]
- **टाइमस्टैम्प का विभेदन:** शब्द स्तर पर 10 मिलीसेकंड (अलग अलाइनर के बिना) [7]
- **API में फ़ाइल आकार की सीमा:** 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Cohere Transcribe 2 के मॉडल और लाइसेंस

Cohere ने 7 दिसंबर 2026 को Cohere Transcribe 2 जारी किया। मॉडल के खुले वेट Hugging Face पर Apache 2.0 लाइसेंस के तहत उपलब्ध कराए गए। Cohere के Audio Transcriptions एंडपॉइंट के ज़रिए होस्टेड API की सुविधा और Model Vault में समर्पित डिप्लॉयमेंट भी उपलब्ध कराए गए।[1][3][4][5][6] इस परिवार के दोनों मॉडल ऑडियो से टेक्स्ट बनाते हैं और एक ही API स्कीमा का उपयोग करते हैं। `cohere-transcribe-2.0` (2 अरब पैरामीटर) बैठकों, मीडिया, शोर वाले ऑडियो और दूर के माइक्रोफ़ोन से रिकॉर्ड की गई आवाज़ का उच्च सटीकता से प्रतिलेखन करने के लिए है। `cohere-transcribe-2.0-nano` (45 करोड़ पैरामीटर, जिन्हें तकनीकी शोधपत्र के सार में लगभग 0.5B लिखा गया है) लैपटॉप, फ़ोन, एज उपकरणों और कम समय में बड़ी मात्रा में ऑडियो संसाधित करने के लिए है।[2][3][7]

## Cohere Transcribe 2 की क्षमताएँ, भाषाएँ और सीमाएँ

Cohere Transcribe 2 और Transcribe 2 Nano, दोनों 14 भाषाओं का समर्थन करते हैं: अंग्रेज़ी, फ़्रेंच, जर्मन, इतालवी, स्पेनी, पुर्तगाली, यूनानी, डच, पोलिश, मंदारिन चीनी, जापानी, कोरियाई, वियतनामी और अरबी।[3] API 25 MB तक की FLAC, MP3, MPEG, MPGA, OGG और WAV ऑडियो फ़ाइलें स्वीकार करता है।[3]

पहली पीढ़ी के `cohere-transcribe-03-2026` के बाद जोड़ी गई सुविधाओं में हर शब्द के आरंभ और अंत के 10 मिलीसेकंड विभेदन वाले टाइमस्टैम्प शामिल हैं, जो अलग अलाइनर के बिना सीधे उसी एनकोडर पास में बनते हैं। नई सुविधाओं में भाषा की स्वचालित पहचान (`language=auto`) और प्रतिलेखन के दो विकल्प भी हैं। `verbatim` मोड बोलने की अटकन और रुकावटों को बनाए रखता है, जबकि `clean` मोड भराव शब्द हटा देता है।[2][7] एनकोडर के टाइमस्टैम्प हेड फ़ोर्स्ड अलाइनमेंट को अलग से चलाने की सुविधा भी देते हैं।[7] Cohere के आधिकारिक दस्तावेज़ों के अनुसार, Cohere Transcribe मॉडल वाणी को टेक्स्ट में बदलने के लिए बनाए गए हैं और इनमें वक्ता के अनुसार ऑडियो खंडों की पहचान (speaker diarization) या वाणी के अनुवाद की सुविधा नहीं है।[3]

## Cohere Transcribe 2 के रिपोर्ट किए गए बेंचमार्क और थ्रूपुट

Cohere की 7 दिसंबर 2026 की रिलीज़ ब्लॉग पोस्ट और तकनीकी रिपोर्ट के अनुसार, Hugging Face Open ASR Leaderboard पर सात सार्वजनिक अंग्रेज़ी डेटासेट में `cohere-transcribe-2.0` की औसत शब्द त्रुटि दर (WER) 4.39% रही। यह `cohere-transcribe-03-2026` की 6.26% WER से 1.87 प्रतिशत अंक कम है, यानी त्रुटियाँ 30% कम रहीं।[1][2] लगभग एक चौथाई पैरामीटर वाले `cohere-transcribe-2.0-nano` की अंग्रेज़ी WER 5.22% बताई गई।[1][2]

Open ASR Leaderboard पर छह यूरोपीय भाषाओं में Cohere ने 2B मॉडल के लिए 2.55% और Nano के लिए 3.77% औसत WER की सूचना दी। FLEURS पर 14 भाषाओं में 2B मॉडल की औसत WER 2.99% बताई गई।[1] Cohere के तकनीकी शोधपत्र के अनुसार, vLLM में ऑडियो फ़्रेमों को एक साथ पैक करके एनकोडर चलाने पर थ्रूपुट शब्द-स्तरीय टाइमस्टैम्प का समर्थन करने वाले प्रतिस्पर्धी खुले ASR मॉडलों की तुलना में 4 से 7 गुना रहा।[7] भाषाओं के बीच मूल्यांकन के मापदंड अलग होने के कारण अंग्रेज़ी WER के आँकड़े सीधे कोरियाई प्रतिलेखन की सटीकता पर लागू नहीं किए जा सकते।[1][3]

## दिसंबर 2026 तक Cohere Transcribe 2 के अपुष्ट पहलू

8 दिसंबर 2026 तक सटीकता, फ़ोर्स्ड अलाइनमेंट (FA-Bench) और vLLM थ्रूपुट के लिए प्रकाशित सभी माप Cohere की अपनी रिलीज़ सामग्री और तकनीकी रिपोर्ट से आए हैं।[1][7] स्वतंत्र पक्षों द्वारा इन नतीजों की पुनरावृत्ति, अलग-अलग माइक्रोफ़ोन और विषय क्षेत्रों में वास्तविक उपयोग के दौरान कोरियाई प्रतिलेखन की सटीकता, और विशिष्ट उपभोक्ता उपकरणों पर Transcribe 2 Nano चलाने में लगने वाला मापा गया समय अभी अपुष्ट हैं।[1][7]

## अक्सर पूछे जाने वाले प्रश्न

### Cohere Transcribe 2 और Transcribe 2 Nano में क्या अंतर है?

Cohere Transcribe 2 (cohere-transcribe-2.0) में 2 अरब पैरामीटर हैं और इसे अधिकतम सटीकता के लिए बनाया गया है। अंग्रेज़ी में इसकी रिपोर्ट की गई WER 4.39% है। Transcribe 2 Nano (cohere-transcribe-2.0-nano) में 45 करोड़ पैरामीटर हैं और इसे लैपटॉप, फ़ोन, एज उपकरणों और बड़ी मात्रा में ऑडियो संसाधित करने के लिए बनाया गया है। अंग्रेज़ी में इसकी रिपोर्ट की गई WER 5.22% है। दोनों समान 14 भाषाओं और टाइमस्टैम्प सुविधाओं का समर्थन करते हैं। [1][2][3]

### क्या Cohere Transcribe 2 कोरियाई भाषा और शब्द-स्तरीय टाइमस्टैम्प का समर्थन करता है?

हाँ। 2B और Nano, दोनों मॉडल कोरियाई समेत 14 भाषाओं और भाषा की स्वचालित पहचान का समर्थन करते हैं। दोनों उसी एनकोडर पास में हर शब्द के आरंभ और अंत के टाइमस्टैम्प 10 मिलीसेकंड के विभेदन पर बनाते हैं। [2][3][7]

### क्या Cohere Transcribe 2 में वक्ता के अनुसार ऑडियो खंडों की पहचान या ऑडियो अनुवाद की सुविधा है?

नहीं। Cohere के आधिकारिक दस्तावेज़ों के अनुसार, उसके Transcribe मॉडल विशेष रूप से स्वचालित वाक् पहचान के लिए बनाए गए हैं। वे वक्ता के अनुसार ऑडियो खंडों की पहचान या वाणी का अनुवाद नहीं करते। [3]

### क्या Cohere Transcribe 2 को खुले लाइसेंस के तहत अपने सर्वर पर होस्ट किया जा सकता है?

हाँ। cohere-transcribe-2.0 और cohere-transcribe-2.0-nano, दोनों के वेट Apache 2.0 लाइसेंस के तहत Hugging Face पर खुले तौर पर उपलब्ध हैं। दोनों को vLLM के ज़रिए सर्व किया जा सकता है और Cohere पर होस्टेड API के विकल्प भी उपलब्ध हैं। [3][5][6][7]

## उद्धृत करने योग्य वाक्य

- 7 दिसंबर 2026 को Cohere ने cohere-transcribe-2.0 (2 अरब पैरामीटर) और cohere-transcribe-2.0-nano (45 करोड़ पैरामीटर) Apache 2.0 लाइसेंस के तहत जारी किए। [1][3][5][6]
- Cohere Transcribe 2 के दोनों मॉडल कोरियाई समेत 14 भाषाओं, भाषा की स्वचालित पहचान, ज्यों का त्यों और संपादित प्रतिलेखन मोड, और 10 मिलीसेकंड के विभेदन वाले शब्द-स्तरीय टाइमस्टैम्प का समर्थन करते हैं। [2][3][7]
- Cohere ने अंग्रेज़ी के सात डेटासेट पर Transcribe 2 के लिए 4.39% और Transcribe 2 Nano के लिए 5.22% औसत WER की सूचना दी। इसकी तुलना में cohere-transcribe-03-2026 की WER 6.26% थी। [1][2]
- Cohere के तकनीकी शोधपत्र में शब्द-स्तरीय टाइमस्टैम्प वाले प्रतिस्पर्धी खुले ASR मॉडलों की तुलना में vLLM पर 4 से 7 गुना थ्रूपुट और फ़ोर्स्ड अलाइनमेंट को अलग से चलाने की क्षमता की जानकारी दी गई है। [7]
- Cohere का Audio Transcriptions API 25 MB तक की FLAC, MP3, MPEG, MPGA, OGG और WAV फ़ाइलें स्वीकार करता है। [3]

## समयरेखा

- 2026-03-01: Cohere ने पहली पीढ़ी का 2B वाक् पहचान मॉडल cohere-transcribe-03-2026 जारी किया। [3]
- 2026-07-01: Cohere ने cohere-transcribe-arabic-07-2026 जारी किया, जो पहली पीढ़ी के मॉडल को अरबी के लिए फ़ाइन-ट्यून करके बनाया गया संस्करण है। [3]
- 2026-12-07: Cohere ने Apache 2.0 के तहत Cohere Transcribe 2 (2B) और Transcribe 2 Nano (450M) जारी किए। दोनों में शब्द-स्तरीय टाइमस्टैम्प और भाषा की स्वचालित पहचान की सुविधा थी। साथ में तकनीकी रिपोर्ट भी जारी की गई। [1][2][7]

## स्रोत

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. प्रकाशित 2026-12-07. https://cohere.com/blog/transcribe-2 (जांचा गया 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. प्रकाशित 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (जांचा गया 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. प्रकाशित 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (जांचा गया 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. प्रकाशित 2026-12-07. https://docs.cohere.com/v2/docs/models (जांचा गया 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). प्रकाशित 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (जांचा गया 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). प्रकाशित 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (जांचा गया 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. प्रकाशित 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (जांचा गया 2026-12-08; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Cohere Transcribe 2." संस्करण e3754ae7, 2026-12-08. https://mimirwiki.com/hi/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/hi/wiki/cohere-transcribe-2](https://mimirwiki.com/hi/wiki/cohere-transcribe-2)
