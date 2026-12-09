---
title: "PaddleOCR-VL-1.8"
subtitle: "PaddlePaddle का दो-चरणीय कॉम्पैक्ट दृश्य-भाषा मॉडल, जो दस्तावेज़ों का पार्सिंग करता है"
canonical_url: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
language: hi
page_class: entity
revision_sha256: a32e8d9e360af8e2e536d4f715e10140f274365a9c0baee981cb5c2fe6a9760c
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8](https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 दस्तावेज़ पार्सिंग का एक ओपन-सोर्स मॉडल है, जिसे PaddlePaddle की टीम ने दिसंबर 2026 में Apache-2.0 लाइसेंस के तहत PaddleOCR 3.8.0 की डिफ़ॉल्ट पाइपलाइन के रूप में जारी किया। यह दो चरणों में PP-DocLayoutV4 से लेआउट का विश्लेषण और 0.9 अरब पैरामीटर वाले दृश्य-भाषा मॉडल से पहचान करता है। इसे ख़ास तौर पर फ़ोटो में कैद या विकृत पन्नों, दुर्लभ वर्णों और चीन के जातीय अल्पसंख्यकों की लिपियों के लिए बनाया गया है।

PaddleOCR-VL-1.8 दस्तावेज़ पार्सिंग की एक कॉम्पैक्ट दृश्य-भाषा प्रणाली है, जिसे PaddlePaddle की टीम ने दिसंबर 2026 में जारी किया। यह छवियों और PDF फ़ाइलों से संरचित पाठ, तालिकाएँ, सूत्र और पढ़ने का क्रम निकालती है। यह नए लेआउट विश्लेषण मॉडल PP-DocLayoutV4 को 0.9 अरब पैरामीटर वाले क्षेत्र-पहचान दृश्य-भाषा मॉडल के साथ जोड़ती है और PaddleOCR 3.8.0 में दस्तावेज़ पार्सिंग की डिफ़ॉल्ट पाइपलाइन है।

**अन्य नाम:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## मुख्य तथ्य

- **डेवलपर:** PaddlePaddle की टीम [1]
- **जारी होने की तारीख:** 2026-12-03 (v3.8.0) [6]
- **पहचान मॉडल का आकार:** 0.9 अरब पैरामीटर [1]
- **लाइसेंस:** Apache-2.0 (स्थिति 2026-12-07) [3]

## बुनियादी जानकारी

- **डेवलपर:** PaddlePaddle की टीम (Cheng Cui और सहकर्मी) [2]
- **तकनीकी रिपोर्ट:** arXiv:2612.04209 (2026-12-02) [2]
- **सॉफ़्टवेयर रिलीज़:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **लेआउट मॉडल:** PP-DocLayoutV4 [2]
- **पहचान मॉडल:** 0.9 अरब पैरामीटर वाला दृश्य-भाषा मॉडल [1]
- **प्रसंस्करण दर (A100):** 4.34 पृष्ठ प्रति सेकंड (डेवलपर की रिपोर्ट) (स्थिति 2026-12-07) [3]
- **लाइसेंस:** Apache-2.0 (स्थिति 2026-12-04) [1]
- **Python और संबंधित आवश्यकताएँ:** Python 3.9 या बाद का संस्करण और PaddleX 3.8.x (स्थिति 2026-12-03) [6]

## PaddleOCR-VL-1.8 की दो-चरणीय संरचना और PP-DocLayoutV4

PaddleOCR-VL-1.8 में PaddleOCR-VL शृंखला की दो-चरणीय संरचना बरकरार है, जिसमें लेआउट विश्लेषण और अलग-अलग क्षेत्रों की पहचान अलग चरणों में होती है।[1][2] घनी सामग्री वाला पूरा पृष्ठ किसी बड़े एंड-टू-एंड मल्टीमॉडल मॉडल को देने की जगह, पहले चरण में क्षेत्रों की स्थिति और पढ़ने का क्रम तय किया जाता है। इस तरह 0.9 अरब पैरामीटर वाला दृश्य-भाषा पहचान मॉडल एक बार में पृष्ठ से काटकर अलग किए गए एक ही घटक को पढ़ता है।[1]

पहले चरण के लिए PaddleOCR-VL-1.8 में PP-DocLayoutV4 जोड़ा गया है। यह क्षेत्रों को घेरने वाली चतुर्भुज सीमाओं का पूर्वानुमान लगाता है, ज़रूरत पड़ने पर विकृति सुधारने के लिए पृष्ठ की ज्यामिति का अनुमान लगाता है और एक ही फ़ॉरवर्ड पास में दो संबंधों का संयुक्त मॉडलन करके घटकों का क्रम तय करता है: किसी घटक के ठीक बाद कौन-सा घटक आता है और कौन-सा घटक किससे पहले आता है।[2][6] कई पृष्ठों वाले दस्तावेज़ों में यह पाइपलाइन अलग-अलग पृष्ठों पर फैली तालिकाओं को जोड़ सकती है, शीर्षकों का पदानुक्रम दोबारा बना सकती है और टूटे हुए अनुच्छेदों को फिर से जोड़ सकती है।[6]

## PaddleOCR-VL-1.8 में कम प्रचलित सामग्री की पहचान और समर्थित लिपियाँ

PaddleOCR-VL-1.8 को वास्तविक स्कैन और फ़ोटो में बनी रहने वाली पहचान संबंधी समस्याओं को दूर करने के लिए बनाया गया है। इनमें दुर्लभ चीनी वर्ण, जातीय अल्पसंख्यकों की लिपियाँ, प्राचीन पुस्तकें, जटिल तालिकाएँ और गणितीय सूत्र शामिल हैं।[1][2] तकनीकी रिपोर्ट (arXiv:2612.04209) के अनुसार, विकास टीम ने पहचान मॉडल का प्रशिक्षण डेटा नए सिरे से तैयार किया। इसके लिए डेटा जुटाते समय संदूषण हटाया गया, सहमति के आधार पर लेबल लगाए गए, ज़रूरत के मुताबिक कृत्रिम उदाहरण बनाए गए और सामने आई त्रुटियों के आधार पर बार-बार सुधार किए गए।[2]

PaddleOCR v3.8.0 के रिलीज़ नोट्स में टीम के अनुसार, दुर्लभ चीनी वर्णों की पहचान की सटीकता 47.92% से बढ़कर 98.91% हो गई।[6] चीन के जातीय अल्पसंख्यकों की आठ लिपियों को शामिल करने वाले CMLOCRBench पर PaddleOCR-VL-1.8 का स्कोर 0.868 (1-CER, यानी 86.8% औसत सटीकता) है। इसमें पारंपरिक मंगोलियाई लिपि और लियांगशान मानक यी (Liangshan Standard Yi) के लिए अंतर्निहित समर्थन भी जोड़ा गया है।[2][6]

## PaddleOCR-VL-1.8 के डेवलपर बेंचमार्क और इन्फ़रेंस की प्रसंस्करण दर

PaddlePaddle की टीम ने दस्तावेज़ पार्सिंग के चार सार्वजनिक बेंचमार्क पर PaddleOCR-VL-1.8 का मूल्यांकन किया। चारों पर इसका औसत स्कोर 93.58 रहा, जो लेखकों द्वारा परखे गए विशेषीकृत OCR मॉडलों और सामान्य प्रयोजन वाले मल्टीमॉडल मॉडलों में सबसे अधिक समग्र स्कोर था।[1][2]

| बेंचमार्क | डेवलपर द्वारा बताया गया स्कोर |
| --- | --- |
| OmniDocBench v1.6 | 97.44 |
| Real5-OmniDocBench | 94.67 |
| Wild-OmniDocBench | 91.18 |
| MDPBench (17 भाषाएँ) | 91.02 |

सेवा के रूप में चलाने पर गति के बारे में PaddlePaddle की टीम ने बताया कि एक ही NVIDIA A100 GPU पर बड़ी संख्या में अनुरोध एक साथ चलने की स्थिति में पार्सिंग की दर 4.34 पृष्ठ प्रति सेकंड रही।[1] सभी बेंचमार्क स्कोर और गति के माप डेवलपर ने बताए हैं। रिलीज़ के दस्तावेज़ों में स्वतंत्र तृतीय पक्षों द्वारा परिणामों की पुनर्पुष्टि और अलग-अलग स्कैन गुणवत्ता, भाषाओं तथा हार्डवेयर कॉन्फ़िगरेशन में प्रदर्शन के आँकड़े शामिल नहीं हैं।[1][2]

## PaddleOCR-VL-1.8 का परिनियोजन और PaddleOCR 3.8.0 में एकीकरण

PaddleOCR-VL-1.8, Apache-2.0 लाइसेंस के तहत 3 दिसंबर 2026 को जारी PaddleOCR v3.8.0 में दस्तावेज़ पार्सिंग की डिफ़ॉल्ट पाइपलाइन बनी।[3][5][6] पाइपलाइन चलाने के लिए Python 3.9 या बाद का संस्करण और PaddleX 3.8.x आवश्यक हैं।[6]

रिलीज़ नोट्स और दस्तावेज़ों के अनुसार, परिनियोजन के विकल्पों में स्थानीय इन्फ़रेंस, Transformers से क्षेत्रों की पहचान, मानक NVIDIA और SM120 GPU के लिए ऑनलाइन और ऑफ़लाइन Docker इमेज जो समान vLLM 0.19.0 सर्वर इमेज इस्तेमाल करती हैं, और संगत PaddleX 3.8 इमेज तथा SDK की मदद से उच्च-स्थिरता वाली सेवा (HPS) शामिल हैं।[4][5][6]

## अक्सर पूछे जाने वाले प्रश्न

### PaddleOCR-VL-1.8 क्या है?

PaddleOCR-VL-1.8 दस्तावेज़ पार्सिंग की दो-चरणीय दृश्य-भाषा प्रणाली है, जिसे PaddlePaddle की टीम ने दिसंबर 2026 में जारी किया। यह PP-DocLayoutV4 लेआउट विश्लेषक और 0.9 अरब पैरामीटर वाले दृश्य-भाषा पहचान मॉडल को जोड़ती है। यह PaddleOCR 3.8.0 में दस्तावेज़ पार्सिंग की डिफ़ॉल्ट पाइपलाइन है। [1][2][6]

### PaddleOCR-VL-1.8 में लेआउट विश्लेषण और पाठ की पहचान अलग-अलग क्यों की जाती है?

दोनों काम अलग होने से PP-DocLayoutV4 एक ही पास में क्षेत्रों की चतुर्भुज सीमाएँ और पढ़ने का क्रम तय कर सकता है तथा ज़रूरत पड़ने पर पृष्ठ की ज्यामितीय विकृति सुधार सकता है। वहीं, 0.9 अरब पैरामीटर वाला कॉम्पैक्ट दृश्य-भाषा पहचान मॉडल एक बार में पृष्ठ से काटकर अलग किए गए एक ही क्षेत्र पर काम करता है। [1][2][6]

### डेवलपरों ने PaddleOCR-VL-1.8 के लिए कौन-से बेंचमार्क स्कोर बताए?

PaddlePaddle की टीम ने OmniDocBench v1.6 पर 97.44, Real5-OmniDocBench पर 94.67, Wild-OmniDocBench पर 91.18 और 17 भाषाओं वाले MDPBench पर 91.02 का स्कोर बताया। इनका औसत 93.58 रहा। टीम ने एक ही A100 GPU पर 4.34 पृष्ठ प्रति सेकंड की प्रसंस्करण दर भी बताई। [1][2]

### PaddleOCR-VL-1.8 में किन नई लिपियों का समर्थन जोड़ा गया और कम प्रचलित सामग्री की पहचान में क्या सुधार हुआ?

डेवलपरों के अनुसार, दुर्लभ चीनी वर्णों की पहचान की सटीकता 47.92% से बढ़कर 98.91% हो गई। CMLOCRBench पर चीन के जातीय अल्पसंख्यकों की आठ लिपियों में औसत सटीकता 86.8% (1-CER में 0.868) रही। मॉडल में पारंपरिक मंगोलियाई लिपि और लियांगशान मानक यी (Liangshan Standard Yi) के लिए अंतर्निहित समर्थन भी जोड़ा गया। [2][6]

## उद्धृत करने योग्य वाक्य

- PaddleOCR-VL-1.8 दस्तावेज़ पार्सिंग की दो-चरणीय पाइपलाइन में PP-DocLayoutV4 लेआउट मॉडल को 0.9 अरब पैरामीटर वाले दृश्य-भाषा पहचान मॉडल के साथ जोड़ता है। [1][2]
- PaddleOCR-VL-1.8, 3 दिसंबर 2026 को जारी PaddleOCR v3.8.0 में दस्तावेज़ पार्सिंग की डिफ़ॉल्ट पाइपलाइन बनी। [5][6]
- डेवलपरों के मूल्यांकन में PaddleOCR-VL-1.8 ने OmniDocBench v1.6 पर 97.44, Real5-OmniDocBench पर 94.67, Wild-OmniDocBench पर 91.18 और MDPBench पर 91.02 का स्कोर हासिल किया। [1][2]
- PaddlePaddle की टीम के अनुसार, PaddleOCR-VL-1.8 एक ही NVIDIA A100 GPU पर 4.34 पृष्ठ प्रति सेकंड की दर से दस्तावेज़ों का पार्सिंग करता है। [1]
- PaddleOCR-VL-1.8 ने CMLOCRBench पर चीन के जातीय अल्पसंख्यकों की आठ लिपियों में 0.868 (1-CER) का स्कोर हासिल किया। इसमें पारंपरिक मंगोलियाई लिपि और लियांगशान मानक यी के लिए अंतर्निहित समर्थन है। [2][6]

## समयरेखा

- 2026-12-02: PaddlePaddle की टीम PaddleOCR-VL-1.8 की तकनीकी रिपोर्ट arXiv पर प्रकाशित करती है (arXiv:2612.04209)। [2]
- 2026-12-03: PaddleOCR v3.8.0 GitHub पर जारी होता है। इसमें PaddleOCR-VL-1.8 और PP-DocLayoutV4 दस्तावेज़ पार्सिंग की डिफ़ॉल्ट पाइपलाइन बनाते हैं। [6][5]
- 2026-12-04: PaddlePaddle की टीम Hugging Face पर PaddleOCR-VL-1.8 की रिलीज़ के बारे में लेख प्रकाशित करती है। [1]
- 2026-12-06: Hugging Face पर PaddlePaddle/PaddleOCR-VL-1.8 का मॉडल कार्ड Apache-2.0 लाइसेंस के तहत अपडेट किया जाता है। [3]

## स्रोत

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). प्रकाशित 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (जांचा गया 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). प्रकाशित 2026-12-02. https://arxiv.org/abs/2612.04209 (जांचा गया 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). प्रकाशित 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (जांचा गया 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (जांचा गया 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (जांचा गया 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). प्रकाशित 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (जांचा गया 2026-12-07; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "PaddleOCR-VL-1.8." संस्करण a32e8d9e, 2026-12-07. https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8](https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8)
