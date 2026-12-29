---
title: "TinyASR"
subtitle: "डिवाइस पर चलने वाला Telegram का मुफ़्त वाक्-से-पाठ मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/tinyasr
language: hi
page_class: entity
revision_sha256: feb5f79bea071e63f489def038b72dc0e90c02bdaf526756c06863b2b57f208f
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/tinyasr.md
  txt: https://mimirwiki.com/hi/wiki/tinyasr.txt
  json: https://mimirwiki.com/hi/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/hi/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/hi/wiki/tinyasr](https://mimirwiki.com/hi/wiki/tinyasr)

# TinyASR

> TinyASR, Telegram का डिवाइस पर ही चलने वाला एक निःशुल्क वाक्-से-पाठ प्रोग्राम है, जो वॉइस ऑडियो को बाहरी सर्वरों पर नहीं भेजता। 75 भाषाओं के लिए इसका प्रत्येक पैक लगभग 30 से 38 MiB (कोरियाई पैक 36.0 MiB) का है और यह लगभग 120 MiB RAM का उपयोग करता है। यह फ़ोन, कंप्यूटर और वेब ब्राउज़र पर चलता है। Apache License 2.0 के अंतर्गत लाइसेंस प्राप्त होने के कारण (29 दिसंबर 2026 को GPL-3.0 से बदला गया), इसका उपयोग व्यावसायिक ऐप्स में किया जा सकता है। सटीकता और गति के सभी प्रकाशित आँकड़े निर्माता के अपने परीक्षणों से लिए गए हैं।

TinyASR, Telegram द्वारा जारी किया गया एक निःशुल्क वाक्-पहचान (speech recognition) प्रोग्राम है, जो सीधे फ़ोन या कंप्यूटर पर बोले गए शब्दों को लिखित पाठ में बदलता है। चूँकि यह स्थानीय रूप से डिवाइस पर ही चलता है, इसलिए यह वॉइस ऑडियो को किसी बाहरी सर्वर पर नहीं भेजता। इसके संपीड़ित भाषा पैक लगभग 30 से 38 MiB के हैं और इनमें 75 भाषाएँ व लिपि रूप शामिल हैं।

**अन्य नाम:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## मुख्य तथ्य

- **प्रकाशक:** Telegram (Hugging Face: TelegramMessenger/TinyASR) [1]
- **भाषा पैक का आकार:** लगभग 30 से 38 MiB (कोरियाई: 36.0 MiB) (स्थिति 2026-12-29) [2]
- **समर्थित भाषाएँ:** 75 भाषाएँ और लिपि रूप (स्थिति 2026-12-29) [2]
- **मेमोरी का उपयोग:** लगभग 120 MiB RAM (स्थिति 2026-12-29) [2]
- **लाइसेंस:** Apache License 2.0 (2026-12-29 को GPL-3.0 से बदला गया) (स्थिति 2026-12-29) [2]
- **प्लेटफ़ॉर्म:** मोबाइल, डेस्कटॉप और वेब ब्राउज़र (WebAssembly) [2]

## बुनियादी जानकारी

- **डेवलपर / प्रकाशक:** Telegram (GitHub: dkaraush/tinyasr) [1]
- **प्रकार:** डिवाइस पर चलने वाली स्वचालित वाक्-पहचान लाइब्रेरी और मॉडल [2]
- **मॉडल संरचना:** Zipformer का रूपांतर (INT4 क्वांटाइज़्ड) [1]
- **प्रशिक्षण डेटासेट:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **समर्थित भाषाएँ:** 75 भाषाएँ और लिपि रूप (स्थिति 2026-12-29) [2]
- **प्रति पैक डाउनलोड आकार:** लगभग 30 से 38 MiB संपीड़ित (कुल 38 पैक) (स्थिति 2026-12-29) [1]
- **कोरियाई पैक का आकार:** 36.0 MiB (स्थिति 2026-12-29) [2]
- **मेमोरी का उपयोग:** लगभग 120 MiB RAM (स्थिति 2026-12-29) [2]
- **भाषा पहचानकर्ता:** tinylid (78 भाषाएँ, ~4 MiB, Whisper-tiny एनकोडर) [2]
- **रनटाइम भाषा:** Rust (C API और WebAssembly के साथ) [2]
- **लाइसेंस:** Apache License 2.0 (2026-12-29 को GPL-3.0 से बदला गया) (स्थिति 2026-12-29) [2]
- **वेब डेमो:** dkaraush.github.io/tinyasr/web/ [4]

## TinyASR क्या है और इसमें कौन-कौन सी सुविधाएँ शामिल हैं

TinyASR एक ओपन-सोर्स वाक्-पहचान लाइब्रेरी और मॉडल संग्रह है, जिसे Telegram ने Hugging Face पर प्रकाशित किया है और GitHub पर dkaraush/tinyasr के अंतर्गत इसका रखरखाव किया जाता है।[1][2] यह ध्वनि को क्लाउड सर्वरों पर अपलोड किए बिना सीधे फ़ोन, डेस्कटॉप कंप्यूटर और वेब ब्राउज़र पर बोले गए ऑडियो को लिखित पाठ में बदलता है।[2] यह लाइब्रेरी C प्रोग्रामिंग इंटरफ़ेस के साथ Rust में लिखी गई है और WebAssembly (वेब पेजों के भीतर तेज़ कोड चलाने वाला एक प्रारूप) के माध्यम से ब्राउज़र में चलती है।[2]

इसके वाक् मॉडल Zipformer के एक कॉम्पैक्ट संस्करण का उपयोग करते हैं, जो तेज़ और कम मेमोरी वाली वाक्-पहचान के लिए बना एक न्यूरल नेटवर्क डिज़ाइन है।[1][5] ये मॉडल 4-बिट परिमाणित रूप (4-bit quantized form; ऐसी संपीड़ित संख्याएँ जो पूर्ण मॉडलों के समान सटीकता बनाए रखते हुए फ़ाइल का आकार घटाती हैं) में सहेजे जाते हैं।[2] TinyASR में वाक् से जुड़ी कई अंतर्निर्मित सुविधाएँ शामिल हैं:[2] - लाइव श्रुतलेखन (live dictation), जो आपके बोलने के साथ-साथ पाठ को अपडेट करता है, और इसके बाद अधिक सटीकता के लिए पूरी रिकॉर्डिंग की दूसरी बार प्रोसेसिंग करता है।[2] - स्वचालित विराम चिह्न, बड़े अक्षरों का प्रयोग (capitalization), शब्दों के टाइमस्टैम्प और 300 से अधिक वर्णों वाले पाठ के लिए अनुच्छेद विभाजन।[2] - बोली शुरू होने और रुकने का पता लगाने के लिए वाक् गतिविधि पहचान (Silero VAD) और बोलने की बारी समाप्त होने की पहचान (end-of-turn detection)।[2] - बोली गई भाषा की पहचान (tinylid), जो परिमाणित Whisper-tiny एनकोडर पर आधारित 78 भाषाओं को कवर करने वाला 4 MiB का एक मॉड्यूल है।[2][6]

## TinyASR का भाषा विस्तार, आकार और गति

TinyASR में 38 संपीड़ित भाषा पैक आते हैं, जो मिलकर 75 भाषाओं और लेखन रूपों को कवर करते हैं।[1][2] डाउनलोड किया जाने वाला प्रत्येक पैक लगभग 30 से 38 MiB का होता है, और कुछ पैक संबंधित भाषाओं को एक साथ समाहित करते हैं।[2] कोरियाई पैक 36.0 MiB का है, अंग्रेज़ी पैक (रूसी और यूक्रेनी के साथ साझा) 31.9 MiB का है, और जापानी पैक 37.0 MiB का है।[2] GitHub दस्तावेज़ीकरण के अनुसार, TinyASR को चलाने में लगभग 120 MiB मेमोरी (RAM) लगती है।[2]

यह परियोजना पूर्ण-संदर्भ वाले दूसरे चरण के मोड (full-context second-pass mode) में निर्माता के अपने परीक्षणों से प्राप्त प्रोसेसिंग गति के आँकड़े भी प्रकाशित करती है:[2] - Samsung Galaxy Z Fold7: वास्तविक समय में बोलने की गति से लगभग 48 गुना तेज़।[2] - Apple M5 Pro (4 थ्रेड): वास्तविक समय में बोलने की गति से लगभग 155 गुना तेज़।[2] - WebAssembly के माध्यम से वेब ब्राउज़र (M5 Pro पर एकल थ्रेड): वास्तविक समय में बोलने की गति से लगभग 65 गुना तेज़, या Chrome में चार थ्रेड के साथ 90 गुना से अधिक तेज़।[2]

## Apple, Google और Whisper की तुलना में TinyASR के सटीकता परीक्षण

TinyASR के सभी प्रकाशित सटीकता आँकड़े बाहरी समूहों के बजाय परियोजना के निर्माता द्वारा किए गए परीक्षणों से प्राप्त हुए हैं।[2][3] नीचे दी गई तालिका FLEURS वाक् परीक्षण सेट पर निर्माता की README फ़ाइल से त्रुटि दरें दिखाती है, जहाँ कम प्रतिशत का अर्थ कम गलतियाँ हैं।[2]

| भाषा (मापदंड) | पैक का आकार | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| अंग्रेज़ी (शब्द त्रुटि दर) | 31.9 MiB | 7.8% | 11.6% | 7.4% |
| जर्मन (शब्द त्रुटि दर) | 30.8 MiB (फ़्रेंच के साथ साझा) | 7.7% | 13.6% | 6.8% |
| जापानी (वर्ण त्रुटि दर) | 37.0 MiB | 7.7% | 11.9% | 6.2% |
| कोरियाई (वर्ण त्रुटि दर) | 36.0 MiB | 5.5% | 8.2% | 5.3% |
| स्पैनिश (शब्द त्रुटि दर) | 30.7 MiB | 5.7% | 7.4% | 4.9% |

उन पाँच भाषाओं में FLEURS पर, Apple Speech ने TinyASR की तुलना में कम त्रुटि दर दिखाई, जबकि TinyASR ने Google ML Kit की तुलना में कम त्रुटि दर दिखाई।[2] अलग-अलग परीक्षण डेटासेट में परिणाम भिन्न होते हैं।[2] कोरियाई भाषा के लिए Common Voice 17 परीक्षण सेट पर, निर्माता की तालिका में TinyASR के लिए 5.1%, Apple Speech के लिए 6.4% और Google ML Kit के लिए 11.9% त्रुटि दर दर्ज है।[2]

निर्माता का विस्तृत बेंचमार्क पृष्ठ 73 भाषाओं और 209 परीक्षणों में OpenAI के Whisper मॉडलों के साथ TinyASR की तुलना करता है।[3][6] कोरियाई FLEURS पर, TinyASR (5.51% त्रुटि दर) का स्कोर Whisper Small (7.60%) से कम रहा।[3] बड़े मॉडल Whisper Large v3 (4.91%) और Whisper Large v3 Turbo (5.14%) की त्रुटि दर इससे भी कम रही।[3] कोरियाई Common Voice 17 पर, TinyASR (5.06%) की त्रुटि दर Whisper Small (14.57%) और Whisper Large v3 (6.17%) दोनों से कम रही।[3]

## TinyASR का परीक्षण या एकीकरण कैसे करें

कोई भी व्यक्ति dkaraush.github.io/tinyasr/web/ पर परियोजना पृष्ठ से जुड़े लाइव डेमो का उपयोग करके सीधे वेब ब्राउज़र में TinyASR का परीक्षण कर सकता है।[2][4] चूँकि ब्राउज़र डेमो WebAssembly के माध्यम से चलता है, इसलिए भाषा पैक डाउनलोड हो जाने के बाद वाक् प्रोसेसिंग उपयोगकर्ता के अपने डिवाइस पर ही होती है।[2][4] यह डेमो उपयोगकर्ताओं को बिना साइन इन किए या नेटिव सॉफ़्टवेयर इंस्टॉल किए माइक्रोफ़ोन श्रुतलेखन का परीक्षण करने की सुविधा देता है।[4]

डेवलपर मोबाइल या डेस्कटॉप ऐप्स के लिए इसकी C हेडर फ़ाइलों के साथ GitHub से नेटिव Rust लाइब्रेरी बिल्ड कर सकते हैं।[1][2] अलग-अलग परिमाणित भाषा पैक और पूर्ण float32 प्रशिक्षण चेकपॉइंट भी Hugging Face पर TelegramMessenger/TinyASR के अंतर्गत होस्ट किए गए हैं।[1] Hugging Face मॉडल कार्ड में उल्लेख है कि Telegram-Android लाइव श्रुतलेखन, कैप्शन और भाषा की पहचान के लिए TinyASR को एकीकृत करने का एक वास्तविक उदाहरण प्रस्तुत करता है।[1]

## TinyASR के लाइसेंस में बदलाव, प्रशिक्षण डेटा और सीमाएँ

29 दिसंबर 2026 की स्थिति के अनुसार, GitHub रिपॉज़िटरी और Hugging Face मॉडल पृष्ठ दोनों ही TinyASR और इसके मॉडलों को Apache License 2.0 के अंतर्गत सूचीबद्ध करते हैं।[1][2] रिलीज़ के तुरंत बाद इस परियोजना ने GPL-3.0 लाइसेंस का उपयोग किया था, जिसे 29 दिसंबर 2026 को 12:33 UTC पर बदलकर Apache License 2.0 कर दिया गया।[2] Apache License 2.0 के अंतर्गत, डेवलपर निःशुल्क या व्यावसायिक ऐप्स में TinyASR का उपयोग कर सकते हैं, बशर्ते वे कॉपीराइट सूचना और लाइसेंस पाठ को बनाए रखें।[2]

इन मॉडलों को मुख्य रूप से ESPnet के Creative Commons (CC BY 3.0) YouTube वाक् डेटासेट YODAS v3 पर प्रशिक्षित किया गया था, जबकि Silero VAD पर MIT लाइसेंस लागू है।[1][2] उपयोगकर्ताओं को दो सीमाएँ ध्यान में रखनी चाहिए।[2][3] गति और सटीकता का प्रत्येक प्रकाशित आँकड़ा निर्माता के अपने परीक्षणों से आता है, और विभिन्न भाषाओं व डेटासेट में त्रुटि दरें काफ़ी भिन्न होती हैं।[2][3]

## अक्सर पूछे जाने वाले प्रश्न

### क्या TinyASR इंटरनेट कनेक्शन के बिना काम करता है?

हाँ। एक बार भाषा पैक डाउनलोड हो जाने के बाद, TinyASR किसी बाहरी सर्वर पर ऑडियो भेजे बिना पूरी तरह से फ़ोन, कंप्यूटर या ब्राउज़र पर चलता है। [2][4]

### क्या TinyASR कोरियाई भाषा का समर्थन करता है?

हाँ। TinyASR द्वारा समर्थित 75 भाषाओं और लिपि रूपों में 36.0 MiB का एक कोरियाई भाषा पैक शामिल है। निर्माता के कोरियाई परीक्षणों में, इसने FLEURS पर 5.5% और Common Voice 17 पर 5.1% वर्ण त्रुटि दर दर्ज की। [2]

### क्या TinyASR, Apple या Google की वाक्-पहचान से अधिक सटीक है?

परिणाम भाषा और परीक्षण सेट पर निर्भर करते हैं, और सभी प्रकाशित तुलनाएँ TinyASR के निर्माता की ओर से आई हैं। अंग्रेज़ी, कोरियाई, जापानी, स्पैनिश और जर्मन के लिए FLEURS पर, Apple Speech की त्रुटि दरें TinyASR की तुलना में कम थीं, जबकि TinyASR की त्रुटि दरें Google ML Kit की तुलना में कम थीं। कोरियाई Common Voice 17 पर, TinyASR की त्रुटि दर इन दोनों से कम थी। [2][3]

### TinyASR का आकार कितना बड़ा है?

डाउनलोड करने के लिए प्रत्येक संपीड़ित भाषा पैक लगभग 30 से 38 MiB का है, और कोरियाई पैक 36.0 MiB का है। GitHub दस्तावेज़ीकरण के अनुसार, चलते समय TinyASR लगभग 120 MiB RAM का उपयोग करता है। [2]

### क्या किसी ऐप में TinyASR का उपयोग निःशुल्क है?

हाँ। TinyASR निःशुल्क है और 29 दिसंबर 2026 को उसी दिन पहले GPL-3.0 से बदले जाने के बाद यह Apache License 2.0 के अंतर्गत लाइसेंस प्राप्त है। डेवलपर कॉपीराइट सूचना और लाइसेंस पाठ को बनाए रखकर इसे व्यावसायिक ऐप्स में शामिल कर सकते हैं। [1][2]

### TinyASR को किसने बनाया?

Telegram ने Hugging Face पर अपने TelegramMessenger खाते के अंतर्गत TinyASR को जारी किया, जबकि इसकी Rust रनटाइम लाइब्रेरी और वेब डेमो का रखरखाव GitHub पर dkaraush/tinyasr के अंतर्गत किया जाता है। Hugging Face कार्ड एकीकरण के उदाहरण के रूप में Telegram-Android का भी उल्लेख करता है। [1][2]

## उद्धृत करने योग्य वाक्य

- TinyASR, Telegram द्वारा प्रकाशित डिवाइस पर चलने वाली एक वाक्-पहचान लाइब्रेरी और 4-बिट मॉडल संग्रह है, जो सर्वर पर ऑडियो भेजे बिना मोबाइल डिवाइस, कंप्यूटर और वेब ब्राउज़र पर चलता है। [1][2]
- TinyASR लगभग 30 से 38 MiB के 38 संपीड़ित भाषा पैकों के माध्यम से 75 भाषाओं और लिपि रूपों को कवर करता है, जिसमें 36.0 MiB का एक कोरियाई पैक भी शामिल है। [1][2]
- TinyASR के GitHub दस्तावेज़ीकरण के अनुसार, इस लाइब्रेरी को चलाने में लगभग 120 MiB RAM का उपयोग होता है। [2]
- 29 दिसंबर 2026 को, TinyASR ने GitHub और Hugging Face दोनों पर अपना लाइसेंस GPL-3.0 से बदलकर Apache License 2.0 कर दिया। [1][2]
- अंग्रेज़ी, कोरियाई, जापानी, स्पैनिश और जर्मन के लिए निर्माता के FLEURS परीक्षणों में, Apple Speech ने TinyASR की तुलना में कम त्रुटि दरें दर्ज कीं, जबकि TinyASR ने Google ML Kit की तुलना में कम त्रुटि दरें दर्ज कीं। [2]
- निर्माता के कोरियाई Common Voice 17 परीक्षण में, Apple Speech के 6.4% और Google ML Kit के 11.9% की तुलना में TinyASR ने 5.1% वर्ण त्रुटि दर दर्ज की। [2]
- TinyASR के निर्माता ने दूसरे चरण की प्रोसेसिंग गति Galaxy Z Fold7 पर वास्तविक समय से लगभग 48 गुना तेज़, Apple M5 Pro पर 155 गुना तेज़ और एकल-थ्रेड वाले WebAssembly में 65 गुना तेज़ बताई। [2]
- TinyASR मॉडलों को मुख्य रूप से ESPnet YODAS v3 डेटासेट पर प्रशिक्षित किया गया है और इनमें tinylid नामक 4 MiB का, 78 भाषाओं की पहचान करने वाला वाक् भाषा पहचानकर्ता शामिल है। [1][2]

## समयरेखा

- 2022-12-06: OpenAI ने Whisper वाक्-पहचान शोधपत्र प्रकाशित किया, जिसका छोटा (tiny) एनकोडर बाद में TinyASR के tinylid मॉड्यूल का आधार बना। [2][6]
- 2023-10-17: शोधकर्ताओं ने Zipformer वाक् एनकोडर शोधपत्र प्रकाशित किया, जो TinyASR के मॉडल डिज़ाइन का आधार बनता है। [1][5]
- 2026-12: Telegram ने Rust लाइब्रेरी, बेंचमार्क पृष्ठ और ब्राउज़र डेमो के साथ Hugging Face पर TinyASR मॉडल जारी किए। [1][2][3][4]
- 2026-12-29: TinyASR ने GitHub और Hugging Face पर अपना लाइसेंस GPL-3.0 से बदलकर Apache License 2.0 किया। [1][2]

## स्रोत

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (जांचा गया 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (जांचा गया 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (जांचा गया 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (जांचा गया 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). प्रकाशित 2023-10-17. https://arxiv.org/abs/2310.11230 (जांचा गया 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). प्रकाशित 2022-12-06. https://arxiv.org/abs/2212.04356 (जांचा गया 2026-12-29; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "TinyASR." संस्करण feb5f79b, 2026-12-29. https://mimirwiki.com/hi/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/hi/wiki/tinyasr](https://mimirwiki.com/hi/wiki/tinyasr)
