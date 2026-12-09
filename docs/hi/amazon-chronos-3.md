---
title: "Amazon Chronos-3"
subtitle: "Apache 2.0 लाइसेंस के तहत Amazon के प्रायिक समय-श्रृंखला आधार मॉडलों का परिवार"
canonical_url: https://mimirwiki.com/hi/wiki/amazon-chronos-3
language: hi
page_class: entity
revision_sha256: 1f3279cbea893046a82906fad80a782745d28fbcb9eaf958ae9a5abc336a74a8
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/amazon-chronos-3.md
  txt: https://mimirwiki.com/hi/wiki/amazon-chronos-3.txt
  json: https://mimirwiki.com/hi/wiki/amazon-chronos-3.json
  jsonld: https://mimirwiki.com/hi/wiki/amazon-chronos-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-chronos-3
  ko: https://mimirwiki.com/ko/wiki/amazon-chronos-3
  ja: https://mimirwiki.com/ja/wiki/amazon-chronos-3
  zh: https://mimirwiki.com/zh/wiki/amazon-chronos-3
  es: https://mimirwiki.com/es/wiki/amazon-chronos-3
  de: https://mimirwiki.com/de/wiki/amazon-chronos-3
  fr: https://mimirwiki.com/fr/wiki/amazon-chronos-3
  pt: https://mimirwiki.com/pt/wiki/amazon-chronos-3
  ru: https://mimirwiki.com/ru/wiki/amazon-chronos-3
  it: https://mimirwiki.com/it/wiki/amazon-chronos-3
  ar: https://mimirwiki.com/ar/wiki/amazon-chronos-3
---

> Canonical page: [https://mimirwiki.com/hi/wiki/amazon-chronos-3](https://mimirwiki.com/hi/wiki/amazon-chronos-3)

# Amazon Chronos-3

> Chronos-3 पाँच आकारों में उपलब्ध है, chronos-3-tiny (25M) से chronos-3-large (1.5B) तक। यह एकचर, बहुचर और सहचरों पर आधारित शून्य-उदाहरण (ज़ीरो-शॉट) पूर्वानुमान देता है। Chronos-2 की तुलना में इसकी अधिकतम संदर्भ लंबाई 8,192 से बढ़कर 32,768 समय चरण और क्वांटाइल स्तरों की संख्या 21 से बढ़कर 103 (0.001 से 0.999) हो गई। इसमें प्राकृतिक भाषा में दिए गए निर्देशों से पूर्वानुमान समायोजित करने की सुविधा है। इसके लिए एक अलग बड़ा भाषा मॉडल (LLM) घटनाओं के विवरण को संरचित पाठ में बदलता है। यह योग, अधिकतम और न्यूनतम के प्रायिकता वितरण का सीधे पूर्वानुमान भी देता है। ब्लॉग, GitHub टैग v3.0.0, PyPI संस्करण 3.0.0 और Hugging Face मॉडल कार्ड पर 4 दिसंबर 2026 की तारीख है, जबकि README के News अनुभाग की प्रविष्टि पर 6 दिसंबर 2026 की तारीख है।

Amazon Chronos-3 खुले मॉडल भारों वाले प्रायिक समय-श्रृंखला आधार मॉडलों (TSFM) का एक परिवार है, जिसे Amazon Science ने दिसंबर 2026 में Apache 2.0 लाइसेंस के तहत जारी किया।

**अन्य नाम:** Chronos-3, amazon/chronos-3-base, amazon/chronos-3-large

## मुख्य तथ्य

- **विकासकर्ता:** Amazon Science [1]
- **जारी होने की तारीख:** 4 दिसंबर 2026 (README के News अनुभाग में 6 दिसंबर) [2]
- **लाइसेंस:** Apache 2.0 [2]
- **मॉडल के आकार:** 5 आकार (25M, 46M, 156M, 473M, 1.5B) [2]
- **अधिकतम संदर्भ लंबाई:** 32,768 समय चरण [5]
- **क्वांटाइल स्तर:** 103 स्तर (0.001 से 0.999) [1]

## बुनियादी जानकारी

- **विकासकर्ता:** Amazon Science [1]
- **पहली रिलीज़:** 4 दिसंबर 2026 (v3.0.0) [3]
- **पूर्ववर्ती मॉडल:** Chronos (2024), Chronos-2 [7]
- **मॉडल के आकार:** tiny (25M) से large (1.5B) तक [2]
- **संदर्भ लंबाई:** 32,768 समय चरण तक [5]
- **क्वांटाइल:** 103 स्तर (0.001 से 0.999) [1]
- **लाइसेंस:** Apache 2.0 [2]

## परिचय और रिलीज़ की तारीखें

Amazon Science ने मार्च 2024 में arXiv पर प्रस्तुत मूल Chronos समय-श्रृंखला ढाँचे (arXiv:2403.07815) और उसके उत्तरवर्ती Chronos-2 के आधार पर Chronos-3 विकसित किया। इसे खुले मॉडल भारों वाले मॉडल परिवार के रूप में Apache 2.0 लाइसेंस के तहत जारी किया गया।[1][7] Amazon Science के घोषणा ब्लॉग, GitHub पर `chronos-forecasting` के रिलीज़ टैग `v3.0.0`, PyPI पैकेज `3.0.0` और Hugging Face के मॉडल कार्ड पर 4 दिसंबर 2026 की तारीख है, जबकि GitHub रिपॉज़िटरी की README के News अनुभाग में 6 दिसंबर 2026 की तारीख है।[1][2][3][4][5][6]

## मॉडल के आकार और विस्तारित तकनीकी विशेषताएँ

एज उपकरणों से लेकर डेटा केंद्रों तक तैनाती के लिए Chronos-3 अलग-अलग पैरामीटर संख्या वाले पाँच आकारों में उपलब्ध है: `chronos-3-tiny` (25M पैरामीटर, 49.5 MB), `chronos-3-mini` (46M, 92.9 MB), `chronos-3-small` (156M, 311 MB), `chronos-3-base` (473M, 947 MB) और `chronos-3-large` (1.5B, 3.02 GB)।[2][5][6] ये मॉडल एकचर, बहुचर और सहचरों पर आधारित ज़ीरो-शॉट प्रायिक पूर्वानुमान देते हैं। Chronos-2 की तुलना में Chronos-3 की अधिकतम संदर्भ लंबाई चार गुनी होकर 8,192 से 32,768 समय चरण हो गई है। इसके प्रायिक पूर्वानुमान में क्वांटाइल स्तरों की संख्या 21 से बढ़कर 103 हो गई है, जो 0.001 से 0.999 तक फैले हैं।[1][2][5]

## प्राकृतिक भाषा से पूर्वानुमान का समायोजन और समेकित पूर्वानुमान

Chronos-3 में दो प्रमुख सुविधाएँ जोड़ी गई हैं। पहली सुविधा उपयोगकर्ताओं को प्राकृतिक भाषा में छुट्टियों, प्रचार अभियानों या आपूर्ति में व्यवधान जैसी गुणात्मक जानकारी देकर पूर्वानुमान समायोजित करने देती है। Amazon की प्रसंस्करण प्रक्रिया में एक अलग बड़ा भाषा मॉडल मुक्त रूप में लिखे घटना-विवरणों को संरचित पाठ में बदलता है। Chronos-3 उस पाठ को पिछले संख्यात्मक आँकड़ों के साथ इस्तेमाल करता है।[1][2]

दूसरी सुविधा से मॉडल पूरी पूर्वानुमान अवधि के योग, अधिकतम या न्यूनतम जैसे सारांश आँकड़ों के प्रायिकता वितरण का सीधे पूर्वानुमान देता है। इसके लिए अलग-अलग समय चरणों के नमूनों को बाद में मॉन्टे कार्लो विधि से समेकित करने की आवश्यकता नहीं होती।[1][2][5]

## वर्तमान सीमाएँ और अनुत्तरित प्रश्न

रिलीज़ के समय Amazon के दस्तावेज़ों में Chronos-3 के लिए फ़ाइन-ट्यूनिंग समर्थन को ‘जल्द उपलब्ध’ बताया गया। `chronos-forecasting` v3.0.0 में मुख्य रूप से ज़ीरो-शॉट इन्फ़रेंस का समर्थन है।[2][3] प्राकृतिक भाषा से पूर्वानुमान के समायोजन में विषय-विशेष की टिप्पणियाँ Chronos-3 को भेजने से पहले एक बाहरी LLM उन्हें संरचित पाठ में बदलता है। 7 दिसंबर 2026 तक वास्तविक तैनाती में पूर्वानुमान की सटीकता, पूरी प्रक्रिया की विलंबता और लागत, LLM द्वारा पाठ रूपांतरण में हुई त्रुटियों के प्रति संवेदनशीलता और फ़ाइन-ट्यूनिंग समर्थन की सटीक समय-सीमा की पुष्टि नहीं हुई थी।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### Chronos-3 में प्राकृतिक भाषा से पूर्वानुमान का समायोजन कैसे होता है?

एक अलग LLM छुट्टियों या प्रचार अभियानों जैसी घटनाओं के मुक्त रूप में लिखे विवरणों को संरचित पाठ में बदलता है। Chronos-3 उस पाठ और संख्यात्मक समय-श्रृंखला को साथ में संसाधित करके अपने प्रायिक पूर्वानुमान को समायोजित करता है। [1][2]

### क्या संस्करण 3.0.0 में Chronos-3 की फ़ाइन-ट्यूनिंग की जा सकती है?

अभी नहीं। रिलीज़ के समय जारी Amazon के दस्तावेज़ों में फ़ाइन-ट्यूनिंग समर्थन को जल्द उपलब्ध बताया गया है। संस्करण 3.0.0 एकचर, बहुचर और सहचरों पर आधारित ज़ीरो-शॉट पूर्वानुमान पर केंद्रित है। [2][3]

### Chronos-3 परिवार में मॉडल के कौन-कौन से आकार हैं?

Chronos-3 के पाँच मॉडल चेकपॉइंट Apache 2.0 लाइसेंस के तहत उपलब्ध हैं: tiny (25M, 49.5 MB), mini (46M, 92.9 MB), small (156M, 311 MB), base (473M, 947 MB) और large (1.5B, 3.02 GB)। [2][5][6]

### Chronos-2 की तुलना में Chronos-3 में क्या सुधार हैं?

Chronos-3 में अधिकतम संदर्भ लंबाई 8,192 से बढ़कर 32,768 समय चरण और क्वांटाइल स्तरों की संख्या 21 से बढ़कर 103 (0.001 से 0.999) हो गई है। इसमें प्राकृतिक भाषा से पूर्वानुमान के समायोजन और सीधे समेकित पूर्वानुमान की सुविधाएँ भी जोड़ी गई हैं। [1][2][5]

## उद्धृत करने योग्य वाक्य

- Amazon Chronos-3 को Apache 2.0 लाइसेंस के तहत पाँच आकारों में जारी किया गया है: tiny (25M), mini (46M), small (156M), base (473M) और large (1.5B)। [2][5][6]
- Chronos-3 की अधिकतम संदर्भ लंबाई 32,768 समय चरण है, जो Chronos-2 में 8,192 थी। यह 0.001 से 0.999 तक के 103 क्वांटाइल स्तरों पर पूर्वानुमान देता है, जबकि Chronos-2 में 21 स्तर थे। [1][2][5]
- Chronos-3 में प्राकृतिक भाषा से पूर्वानुमान समायोजित करने की सुविधा जोड़ी गई है, जिसमें एक बाहरी LLM घटनाओं के विवरण को संरचित पाठ में बदलता है। यह योग, अधिकतम और न्यूनतम का सीधे समेकित पूर्वानुमान भी देता है। [1][2]
- 7 दिसंबर 2026 तक बाहरी LLM के पाठ रूपांतरण में त्रुटियाँ होने पर वास्तविक तैनाती में पूर्वानुमान की सटीकता, पूर्वानुमान उपलब्ध कराने की कुल लागत और Chronos-3 की फ़ाइन-ट्यूनिंग जारी होने की तारीख की पुष्टि नहीं हुई थी। [1][2]

## समयरेखा

- 2024-03-12: Amazon के शोधकर्ताओं ने समय-श्रृंखला पूर्वानुमान के लिए पूर्व-प्रशिक्षित भाषा मॉडलों की संरचनाओं पर मूल Chronos शोधपत्र (arXiv:2403.07815) प्रकाशित किया। [7]
- 2026-12-04: Amazon Science ने Chronos-3 का ब्लॉग लेख, GitHub रिलीज़ v3.0.0 और PyPI पैकेज 3.0.0 प्रकाशित किए तथा Hugging Face पर Apache 2.0 लाइसेंस के तहत पाँच मॉडल चेकपॉइंट जारी किए। [1][3][4][5][6]
- 2026-12-06: GitHub पर chronos-forecasting की README के News अनुभाग में Chronos-3 की रिलीज़ की घोषणा प्रकाशित हुई। [2]

## स्रोत

1. Introducing Chronos-3: Steering forecasts with natural language. Amazon Science. प्रकाशित 2026-12-04. https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language (जांचा गया 2026-12-07; tier 3: official site)
2. amazon-science/chronos-forecasting GitHub Repository. Amazon Science (GitHub). प्रकाशित 2026-12-06. https://github.com/amazon-science/chronos-forecasting (जांचा गया 2026-12-07; tier 3: official site)
3. chronos-forecasting Release v3.0.0. Amazon Science (GitHub). प्रकाशित 2026-12-04. https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0 (जांचा गया 2026-12-07; tier 3: official site)
4. chronos-forecasting 3.0.0 on PyPI. Python Package Index (PyPI). प्रकाशित 2026-12-04. https://pypi.org/project/chronos-forecasting/ (जांचा गया 2026-12-07; tier 2: academic or news)
5. amazon/chronos-3-base Model Card. Amazon (Hugging Face). प्रकाशित 2026-12-04. https://huggingface.co/amazon/chronos-3-base (जांचा गया 2026-12-07; tier 3: official site)
6. amazon/chronos-3-large Model Card. Amazon (Hugging Face). प्रकाशित 2026-12-04. https://huggingface.co/amazon/chronos-3-large (जांचा गया 2026-12-07; tier 3: official site)
7. Chronos: Learning the Language of Time Series (arXiv:2403.07815). arXiv. प्रकाशित 2024-03-12. https://arxiv.org/abs/2403.07815 (जांचा गया 2026-12-07; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Amazon Chronos-3." संस्करण 1f3279cb, 2026-12-07. https://mimirwiki.com/hi/wiki/amazon-chronos-3
---

Canonical page: [https://mimirwiki.com/hi/wiki/amazon-chronos-3](https://mimirwiki.com/hi/wiki/amazon-chronos-3)
