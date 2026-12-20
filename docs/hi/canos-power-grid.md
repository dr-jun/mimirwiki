---
title: "CANOS पावर ग्रिड मॉडल"
subtitle: "तेज़ AC पावर फ़्लो और ग्रिड कंजेशन ऑप्टिमाइज़ेशन के लिए Google DeepMind का ग्राफ़ न्यूरल नेटवर्क परिवार"
canonical_url: https://mimirwiki.com/hi/wiki/canos-power-grid
language: hi
page_class: concept
revision_sha256: 3d96d3c6fb31e09c655516041463c52188c0b79077e3c3dfd243a59009ed1afc
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/hi/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/hi/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/hi/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  ar: https://mimirwiki.com/ar/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/hi/wiki/canos-power-grid](https://mimirwiki.com/hi/wiki/canos-power-grid)

# CANOS पावर ग्रिड मॉडल

> CANOS, Google DeepMind का भौतिकी-बाधित ग्राफ़ न्यूरल नेटवर्क परिवार है जो पावर ग्रिड ऑप्टिमाइज़ेशन के लिए बना है। मार्च 2024 में AC ऑप्टिमल पावर फ़्लो (AC-OPF) के लिए प्रकाशित मूल मॉडल का दिसंबर 2026 में विस्तार हुआ, जिसमें CANOS-PST (फेज़-शिफ़्टिंग ट्रांसफ़ॉर्मर नियंत्रित करता है, सिंथेटिक परीक्षणों में ओवरलोड 31% कम हुआ) और CANOS-Switch (सबस्टेशन स्विच पुनर्विन्यस्त करता है, सिंथेटिक परीक्षणों में ओवरलोड 21% कम हुआ) शामिल हैं, जो मिलीसेकंड-स्तर की गति-वृद्धि देते हैं।

CANOS, Google DeepMind का ग्राफ़ न्यूरल नेटवर्क शोध मॉडल परिवार है, जो ग्रिड के भौतिक नियमों का पालन करते हुए AC पावर ग्रिड ऑप्टिमाइज़ेशन हल करता है। 2024 के AC-OPF सॉल्वर का विस्तार करते हुए, DeepMind ने 11 दिसंबर 2026 को CANOS-PST और CANOS-Switch प्रस्तुत किए, जो फेज़-शिफ़्टिंग ट्रांसफ़ॉर्मर और सबस्टेशन स्विच के उपयोग से लाइन कंजेशन कम करते हैं।

**अन्य नाम:** CANOS, CANOS-PST, CANOS-Switch

## मुख्य तथ्य

- **मूल CANOS पेपर:** 2024-03-26 (arXiv:2403.17660) [4]
- **CANOS-PST / Switch ब्लॉग:** 2026-12-11 (Google DeepMind) [1]
- **CANOS-PST नियंत्रण उपकरण:** फेज़-शिफ़्टिंग ट्रांसफ़ॉर्मर (PST) [1]
- **CANOS-Switch नियंत्रण उपकरण:** सबस्टेशन स्विच (टोपोलॉजी) [1]
- **सिंथेटिक ओवरलोड में कमी:** 31% (PST) / 21% (Switch) (स्थिति 2026-12-11) [1]

## बुनियादी जानकारी

- **डेवलपर:** Google DeepMind [1]
- **मॉडल प्रकार:** ग्राफ़ न्यूरल नेटवर्क + विभेदनीय पावर फ़्लो [1]
- **आधार मॉडल (2024):** CANOS (AC-OPF, 10,000 बस तक) [4]
- **CANOS-PST पेपर:** arXiv:2612.08029 (2026-10-15 को प्रस्तुत) [2]
- **CANOS-Switch पेपर:** arXiv:2612.11860 (2026-12-07 को प्रस्तुत) [3]
- **DeepMind घोषणा:** 11 दिसंबर 2026 [1]
- **उद्धृत अमेरिकी कंजेशन लागत:** 2025 में 17 अरब डॉलर से अधिक (Switch पेपर) [3]
- **मूल्यांकन डेटासेट:** अमेरिकी मॉडल पर आधारित सिंथेटिक ग्रिड और ARPA-E GO डेटा [1]

## CANOS पावर ग्रिड मॉडल की पृष्ठभूमि और 2024 AC-OPF आधार

ट्रांसमिशन ग्रिड कंजेशन तब होता है जब कुछ विशेष पावर लाइनें अपनी क्षमता तक पहुँच जाती हैं, जबकि आस-पास की लाइनों में अभी भी क्षमता बची होती है। इससे ऑपरेटरों को महँगी जनरेटर रीडिस्पैच या कर्टेलमेंट (curtailment) का सहारा लेना पड़ता है।[1][3] CANOS-Switch प्रीप्रिंट के अनुसार अकेले संयुक्त राज्य अमेरिका में ट्रांसमिशन कंजेशन की लागत 2025 में 17 अरब डॉलर से अधिक रही।[3]

मार्च 2024 में शोधकर्ताओं ने मूल **CANOS** मॉडल (`arXiv:2403.17660`) प्रकाशित किया, जो AC ऑप्टिमल पावर फ़्लो (AC-OPF) के लिए प्रशिक्षित एक ग्राफ़ न्यूरल नेटवर्क है। यह 10,000 बस तक के ग्रिड पर, N-1 टोपोलॉजिकल व्यवधानों सहित भी, 33 से 65 मिलीसेकंड में वास्तविक AC-OPF लागत के 1% के भीतर समाधान का अनुमान लगाता था।[4] यह कार्य व्यापक भौतिकी-आधारित पावर फ़्लो शोध और टोपोलॉजी-जागरूक न्यूरल सरोगेट मॉडलों के साथ जुड़ा है।[5][6][7]

## CANOS-PST की CANOS-Switch से तुलना

11 दिसंबर 2026 को Google DeepMind ने CANOS का विस्तार करने वाले दो कंजेशन-प्रबंधन मॉडल एक साथ प्रस्तुत किए। इनमें एक अंतर्निहित विभेदनीय पावर-फ़्लो सॉल्वर है, ताकि अनुमानित सेटिंग AC पावर बैलेंस के भौतिकी का पालन करें।[1][2]

| मॉडल | नियंत्रित हार्डवेयर | समस्या वर्ग | सिंथेटिक परीक्षण परिणाम (दिसंबर 2026) |
| --- | --- | --- | --- |
| CANOS (2024 आधार) | जनरेटर डिस्पैच | AC-OPF | लागत के 1% के भीतर, 33 से 65 ms, 10,000 बस तक [4] |
| CANOS-PST (`2612.08029`) | फेज़-शिफ़्टिंग ट्रांसफ़ॉर्मर (PST) | पावर फ़्लो नियंत्रण (MINLP टैप सेटिंग) | ओवरलोड में 31% कमी (29 PST), 2 से 3 परिमाण-क्रम तेज़ [1][2] |
| CANOS-Switch (`2612.11860`) | सबस्टेशन स्विच | टोपोलॉजी ऑप्टिमाइज़ेशन (MINLP) | ओवरलोड में 21% कमी (15 स्विच), तेज़ अनुमानित विधि में 10% और धीमे ऑप्टिमाइज़र में 20% [1][3] |

DeepMind ने दोनों नए मॉडलों का मूल्यांकन अमेरिकी ट्रांसमिशन प्रणालियों के आधार पर बने सिंथेटिक नेटवर्क (CANOS-Switch पेपर में 37, 617 और 2,000 बस वाले नेटवर्क, तथा ब्लॉग सारांश में 1,000 से अधिक सबस्टेशन वाले ग्रिड) और ARPA-E Grid Optimization Competition के डेटा पर किया।[1][3]

## CANOS पावर ग्रिड मॉडल की संभावित योजना और परिचालन भूमिकाएँ

चूँकि पारंपरिक मिश्र-पूर्णांक अरेखीय प्रोग्रामिंग (MINLP) ऑप्टिमाइज़र वास्तविक ग्रिड पैमाने पर धीमे हैं, DeepMind का कहना है कि मिलीसेकंड-स्तर का अनुमान (inference) ऑपरेटरों को दैनिक कंजेशन प्रबंधन और दीर्घकालिक योजना, दोनों के दौरान हज़ारों संभावित परिदृश्यों का मूल्यांकन करने दे सकता है।[1][2] उदाहरण के लिए, प्रस्तावित सौर या पवन फ़ार्म की जाँच करने वाले योजनाकार यह देख सकते हैं कि PST टैप बदलाव या स्विच पुनर्विन्यास मौजूदा ट्रांसमिशन क्षमता खोल सकते हैं या नहीं, बजाय इसके कि परियोजनाएँ सीधे अस्वीकार कर दी जाएँ।[1]

## CANOS पावर ग्रिड मॉडल की सीमाएँ और अपुष्ट बिंदु

Google DeepMind स्पष्ट रूप से CANOS-PST और CANOS-Switch को शोध मॉडल बताता है, जिनका मूल्यांकन लाइव पावर ग्रिड के बजाय सिंथेटिक डेटासेट पर हुआ है।[1] वर्तमान में ये दोनों मॉडल PST और सबस्टेशन स्विच को अलग-अलग ऑप्टिमाइज़ करते हैं, जबकि वास्तविक कंट्रोल रूम कई प्रकार के उपकरणों का समन्वय एक साथ करते हैं।[1] किसी भी परिचालन उपयोग से पहले DeepMind का कहना है कि डोमेन विशेषज्ञों को लाइव संचालन के साथ कठोर ऑफ़लाइन परीक्षण और तुलना करनी होगी; वास्तविक-विश्व सुरक्षा सत्यापन, आर्थिक बचत और उपयोगिता कंपनियों द्वारा अपनाने की समयसीमा 20 दिसंबर 2026 तक अपुष्ट हैं।[1]

## अक्सर पूछे जाने वाले प्रश्न

### CANOS-PST और CANOS-Switch में क्या अंतर है?

CANOS-PST फेज़-शिफ़्टिंग ट्रांसफ़ॉर्मर (PST) की असतत टैप सेटिंग ऑप्टिमाइज़ करता है ताकि लाइनों के बीच पावर फ़्लो को दिशा दी जा सके, जबकि CANOS-Switch सबस्टेशन स्विच की खुली/बंद कॉन्फ़िगरेशन ऑप्टिमाइज़ करता है ताकि ग्रिड टोपोलॉजी पुनर्विन्यस्त हो सके। [1][2][3]

### DeepMind के परीक्षणों में CANOS-PST और CANOS-Switch का प्रदर्शन कैसा रहा?

1,000 से अधिक सबस्टेशन वाले अमेरिकी मॉडल पर आधारित सिंथेटिक नेटवर्क पर, CANOS-PST ने कुल लाइन ओवरलोड 31% कम किया (पारंपरिक ऑप्टिमाइज़र के समकक्ष परिणाम, लेकिन 2 से 3 परिमाण-क्रम तेज़ गति से), और CANOS-Switch ने ओवरलोड 21% कम किया, जबकि तेज़ अनुमानित विधि के लिए यह 10% और धीमे ऑप्टिमाइज़र के लिए 20% था। [1]

### मूल CANOS मॉडल कब प्रकाशित हुआ था?

मूल CANOS AC-OPF पेपर (arXiv:2403.17660) 26 मार्च 2024 को प्रस्तुत किया गया था। CANOS-PST प्रीप्रिंट (arXiv:2612.08029) की प्रस्तुति 15 अक्टूबर 2026 दर्ज है, और CANOS-Switch (arXiv:2612.11860) की 7 दिसंबर 2026। [2][3][4]

### क्या CANOS-PST और CANOS-Switch वास्तविक वाणिज्यिक पावर ग्रिड पर तैनात हैं?

कोई पुष्ट लाइव तैनाती रिपोर्ट नहीं हुई है। Google DeepMind के अनुसार दोनों मॉडलों का परीक्षण सिंथेटिक डेटासेट पर हुआ है, और कंट्रोल रूम में तैनाती से पहले कठोर ऑफ़लाइन परीक्षण और डोमेन विशेषज्ञों द्वारा मूल्यांकन आवश्यक है। [1]

## उद्धृत करने योग्य वाक्य

- Google DeepMind ने 11 दिसंबर 2026 को CANOS-PST और CANOS-Switch प्रस्तुत किए, जो मार्च 2024 के CANOS AC-OPF सॉल्वर का विस्तार हैं। [1][4]
- CANOS-PST असतत फेज़-शिफ़्टिंग ट्रांसफ़ॉर्मर टैप सेटिंग का अनुमान लगाता है, जबकि CANOS-Switch सबस्टेशन स्विच कॉन्फ़िगरेशन का अनुमान लगाता है। [1][2][3]
- दोनों मॉडल ग्राफ़ न्यूरल नेटवर्क को एक अंतर्निहित विभेदनीय पावर-फ़्लो सॉल्वर के साथ जोड़ते हैं, जो AC पावर बैलेंस के भौतिकी को लागू करता है। [1][2]
- 1,000 से अधिक सबस्टेशन वाले सिंथेटिक ग्रिड में DeepMind ने CANOS-PST (29 PST) के लिए ओवरलोड में 31% और CANOS-Switch (15 स्विच) के लिए 21% कमी की रिपोर्ट दी। [1]
- CANOS-Switch प्रीप्रिंट 2025 में अमेरिकी ट्रांसमिशन कंजेशन की लागत 17 अरब डॉलर से अधिक बताता है। [3]
- 20 दिसंबर 2026 तक CANOS-PST और CANOS-Switch शोध मॉडल बने हुए हैं, जिनका मूल्यांकन सिंथेटिक डेटा पर हुआ है, और लाइव ग्रिड तैनाती की कोई पुष्ट समयसीमा नहीं है। [1]

## समयरेखा

- 2024-03-26: मूल CANOS न्यूरल AC-OPF सॉल्वर पेपर (arXiv:2403.17660) प्रस्तुत किया गया। [4]
- 2026-10-15: CANOS-PST पेपर (arXiv:2612.08029) arXiv पर प्रस्तुत किया गया। [2]
- 2026-12-07: CANOS-Switch पेपर (arXiv:2612.11860) arXiv पर प्रस्तुत किया गया। [3]
- 2026-12-11: Google DeepMind ने CANOS-PST और CANOS-Switch को एक साथ प्रस्तुत करने वाला ब्लॉग पोस्ट प्रकाशित किया। [1]

## स्रोत

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. प्रकाशित 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (जांचा गया 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. प्रकाशित 2026-10-15. https://arxiv.org/abs/2612.08029 (जांचा गया 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. प्रकाशित 2026-12-07. https://arxiv.org/abs/2612.11860 (जांचा गया 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. प्रकाशित 2024-03-26. https://arxiv.org/abs/2403.17660 (जांचा गया 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (जांचा गया 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. प्रकाशित 2026-10-09. https://arxiv.org/abs/2610.13495 (जांचा गया 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. प्रकाशित 2021-10-06. https://arxiv.org/abs/2110.02672 (जांचा गया 2026-12-20; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "CANOS पावर ग्रिड मॉडल." संस्करण 3d96d3c6, 2026-12-20. https://mimirwiki.com/hi/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/hi/wiki/canos-power-grid](https://mimirwiki.com/hi/wiki/canos-power-grid)
