---
title: "Qwen4-35B-A3B"
subtitle: "अलीबाबा की Qwen टीम का खुले वज़न वाला बहुमाध्यमी MoE मॉडल, जो मिश्रित अटेंशन का उपयोग करता है"
canonical_url: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
language: hi
page_class: entity
revision_sha256: b2809b6a05d08049438f28a89434b019b63c74d8b4542235d128bceed40a2623
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  es: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

> Canonical page: [https://mimirwiki.com/hi/wiki/qwen4-35b-a3b](https://mimirwiki.com/hi/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Hugging Face, GitHub और QwenCloud पर जारी Qwen4-35B-A3B टेक्स्ट, चित्र और वीडियो इनपुट स्वीकार करता है और इसमें 10 लाख टोकन की अंतर्निहित संदर्भ विंडो है। इसकी 40-परत वाली मिश्रित संरचना में 30 Gated DeltaNet और 10 Qwen Sparse Attention परतें हैं। इसमें रूटिंग के लिए 256 विशेषज्ञ हैं, जिनमें से 8 सक्रिय होते हैं, और 1 साझा विशेषज्ञ है। ISTA-DASLab ने 16 GB GPU के लिए GGUF बिल्ड प्रकाशित किए। Atomic Chat ने फ्लैश स्टोरेज में डेटा स्थानांतरित करके 2-बिट संस्करण को iPhone 16 Pro पर स्थानीय रूप से चलाने का दावा किया और उसका प्रदर्शन साझा किया।

Qwen4-35B-A3B खुले वज़न वाला एक भाषा मॉडल है, जिसमें बहुमाध्यमी इनपुट के लिए अंतर्निहित समर्थन है और जो विशेषज्ञों के मिश्रण (Mixture-of-Experts, MoE) पर आधारित है। अलीबाबा की Qwen टीम ने इसे 4 दिसंबर 2026 को Apache 2.0 लाइसेंस के तहत जारी किया।

**अन्य नाम:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## मुख्य तथ्य

- **डेवलपर:** अलीबाबा की Qwen टीम [1]
- **रिलीज़ की तारीख:** 2026-12-04 [2]
- **लाइसेंस:** Apache 2.0 [2]
- **संदर्भ विंडो:** 10 लाख टोकन (अंतर्निहित) [2]
- **API शुल्क:** प्रति 10 लाख टोकन: इनपुट $0.06 / आउटपुट $0.36 (स्थिति 2026-12-08) [5]

## बुनियादी जानकारी

- **डेवलपर:** अलीबाबा की Qwen टीम [1]
- **पहली रिलीज़:** 2026-12-04 [2]
- **मॉडल की संरचना:** Gated DeltaNet + Qwen Sparse Attention MoE [4]
- **पैरामीटर (आधिकारिक आँकड़े):** लगभग 35 अरब मुख्य (लगभग 3 अरब सक्रिय) + 20 अरब n-ग्राम + 2 अरब MTP [2]
- **विशेषज्ञ:** रूटिंग के लिए 256 (8 सक्रिय) + 1 साझा [2]
- **इनपुट और आउटपुट के प्रकार:** इनपुट: टेक्स्ट, चित्र और वीडियो। आउटपुट: टेक्स्ट। [2]
- **लाइसेंस:** Apache 2.0 [3]
- **डिवाइस पर चलाने के प्रदर्शन:** 16 GB GPU के लिए ISTA-DASLab का GGUF बिल्ड और Atomic Chat का iPhone प्रदर्शन [7]

## Qwen4-35B-A3B का परिचय और रिलीज़

अलीबाबा की Qwen टीम ने 4 दिसंबर 2026 को Qwen4-35B-A3B पेश किया। टीम ने Hugging Face पर मानक और FP8 प्रारूपों में खुले वज़न प्रकाशित किए और साथ ही GitHub पर `QwenLM/Qwen4` रिपॉज़िटरी तथा QwenCloud पर प्रबंधित API एंडपॉइंट उपलब्ध कराए।[1][2][3][6] Apache 2.0 के तहत लाइसेंस प्राप्त Qwen4-35B-A3B एक आधार मॉडल है, जिसमें बहुमाध्यमी इनपुट के लिए अंतर्निहित समर्थन है। यह टेक्स्ट, चित्र और वीडियो को संसाधित करके टेक्स्ट आउटपुट देता है और मानक टेक्स्ट जनरेशन तथा विस्तारित तर्क-विचार मोड, दोनों का समर्थन करता है।[2][5]

## Qwen4-35B-A3B की संरचना और पैरामीटरों की गणना

Qwen4-35B-A3B में मिश्रित अटेंशन की 40 परतें 3:1 के क्रम में व्यवस्थित हैं। Gated DeltaNet के रैखिक अटेंशन की 30 परतों के बीच Qwen Sparse Attention (QSA) की 10 परतें रखी गई हैं। यह संरचना 10 लाख टोकन की अंतर्निहित संदर्भ विंडो का समर्थन करती है।[1][2][4] हर MoE ब्लॉक टोकन को 256 विशेषज्ञों में से चुने गए विशेषज्ञों के पास भेजता है। प्रत्येक टोकन के लिए इस तरह चुने गए 8 विशेषज्ञ सक्रिय होते हैं और 1 साझा विशेषज्ञ भी काम करता है।[2]

आधिकारिक स्रोत कुल पैरामीटरों की गणना में अलग-अलग घटक शामिल करते हैं। Hugging Face के मॉडल कार्ड और QwenCloud की सूची में लगभग 35 अरब मुख्य पैरामीटर (लगभग 3 अरब सक्रिय), 20 अरब n-ग्राम एम्बेडिंग पैरामीटर और 2 अरब बहु-टोकन पूर्वानुमान (Multi-Token Prediction, MTP) पैरामीटर दर्ज हैं। Hugging Face के तकनीकी ब्लॉग में लगभग 3.8 अरब सक्रिय पैरामीटर, 20.5 अरब प्रति-परत एम्बेडिंग (Per-Layer Embedding, PLE) पैरामीटर और कुल लगभग 56 अरब पैरामीटर बताए गए हैं।[2][4][5]

## Qwen4-35B-A3B की तैनाती और API शुल्क

अपने सर्वर पर Qwen4-35B-A3B से इन्फ़रेंस चलाने के लिए अलीबाबा Hugging Face पर मानक वज़न और आधिकारिक `Qwen4-35B-A3B-FP8` चेकपॉइंट उपलब्ध कराता है। vLLM और SGLang, दोनों के लिए मॉडल चलाने का समर्थन दस्तावेज़ों में दर्ज है।[2][3] 8 दिसंबर 2026 तक, QwenCloud के प्रबंधित API पर मॉडल की अधिकतम इनपुट लंबाई 9,91,000 टोकन, मानक आउटपुट की अधिकतम लंबाई 1,28,000 टोकन और तर्क-विचार आउटपुट की अधिकतम लंबाई 2,56,000 टोकन थी। प्रति 10 लाख टोकन की दर इनपुट के लिए $0.06, आउटपुट के लिए $0.36 और कैश में रखे इनपुट के लिए $0.003 थी।[5][6]

## Qwen4-35B-A3B के सामुदायिक क्वांटाइज़ेशन और डिवाइस पर चलाने के प्रदर्शन

6 दिसंबर 2026 को ISTA-DASLab ने अपनी GSQ-RCO विधि से तैयार Qwen4-35B-A3B के कम-बिट वाले GGUF क्वांटाइज़ेशन प्रकाशित किए। इनमें `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` और `IQ3_S` संस्करण शामिल थे।[7] `IQ3_XXS` कॉन्फ़िगरेशन में GPU पर रखे वज़न 14.03 GB जगह लेते हैं। 16 GB वाले उपभोक्ता GPU पर इसे चलाने के लिए टोकन और n-ग्राम एम्बेडिंग सिस्टम RAM में रखी जाती हैं। मौजूदा मॉडल कार्ड में पाँच कार्यों पर प्रदर्शन की औसत पुनर्प्राप्ति 100.2% दर्ज है। स्वतंत्र तीसरे पक्ष ने अभी पुष्टि नहीं की है कि ये नतीजे दोहराए जा सकते हैं।[7]

6 दिसंबर 2026 को 18:41 UTC पर Atomic Chat की टीम ने अलग से एक वीडियो प्रदर्शन पोस्ट किया, जिसमें उसने Qwen4-35B-A3B को iPhone 16 Pro पर स्थानीय रूप से चलाने का दावा किया।[8][9] Atomic Chat की पोस्ट के अनुसार, उसके डेवलपरों ने मॉडल को 24 GB के 2-बिट GGUF बिल्ड में क्वांटाइज़ किया, जिसके बारे में उनका दावा था कि उसमें मूल मॉडल की 80% सटीकता बनी रही। उन्होंने विशेषज्ञों के वज़न और 12 GB की Engram तालिका को फ्लैश स्टोरेज में रखकर मॉडल को 8 GB RAM की सीमा में चलाया।[8] Atomic Chat की प्रदर्शन फ़ाइल और ISTA-DASLab की GGUF रिलीज़ का चेकपॉइंट एक ही होने का कोई प्रमाण नहीं है। 8 दिसंबर 2026 तक, 80% सटीकता के दावे की मापन विधि, प्रदर्शन फ़ाइल की सार्वजनिक डाउनलोड उपलब्धता, टोकन प्रोसेसिंग दर, तापमान और बैटरी पर असर तथा अन्य डिवाइसों के साथ संगतता की स्वतंत्र पुष्टि नहीं हुई थी।[7][8]

## अक्सर पूछे जाने वाले प्रश्न

### Qwen4-35B-A3B के लिए अलग-अलग स्रोत 35 अरब या 56 अरब पैरामीटर क्यों बताते हैं?

अलीबाबा का मॉडल कार्ड और QwenCloud लगभग 35 अरब मुख्य पैरामीटर (लगभग 3 अरब सक्रिय) गिनते हैं और 20 अरब n-ग्राम एम्बेडिंग तथा 2 अरब बहु-टोकन पूर्वानुमान पैरामीटर अलग से बताते हैं। Hugging Face का ब्लॉग मुख्य पैरामीटरों में 20.5 अरब प्रति-परत एम्बेडिंग पैरामीटर जोड़कर कुल लगभग 56 अरब पैरामीटर (लगभग 3.8 अरब सक्रिय) बताता है। [2][4][5]

### क्या Qwen4-35B-A3B 16 GB वाले उपभोक्ता GPU पर चल सकता है?

हाँ। इसके लिए ISTA-DASLab के IQ3_XXS बिल्ड जैसे कम-बिट वाले GGUF क्वांटाइज़ेशन का उपयोग किया जा सकता है। यह बिल्ड 14.03 GB वज़न GPU पर रखता है और टोकन तथा n-ग्राम एम्बेडिंग को सिस्टम RAM में स्थानांतरित करता है। अलग-अलग प्रकार के कार्यों में इसकी गुणवत्ता का स्वतंत्र सत्यापन अभी सीमित है। [7]

### Atomic Chat ने Qwen4-35B-A3B को iPhone 16 Pro पर स्थानीय रूप से चलाने का दावा कैसे किया?

6 दिसंबर 2026 की एक X पोस्ट में Atomic Chat के डेवलपरों ने कहा कि उन्होंने 24 GB का 2-बिट GGUF क्वांटाइज़ेशन इस्तेमाल किया। मॉडल को 8 GB RAM की सीमा में चलाने के लिए उन्होंने विशेषज्ञों के वज़न और 12 GB की Engram तालिका को फ्लैश स्टोरेज में रखा। 80% सटीकता के दावे, मॉडल की गति और फ़ाइल की उपलब्धता की स्वतंत्र पुष्टि नहीं हुई है। [8][9]

### Qwen4-35B-A3B पर कौन-सा लाइसेंस और QwenCloud API शुल्क लागू होता है?

Qwen4-35B-A3B और Qwen4-35B-A3B-FP8, दोनों Apache 2.0 लाइसेंस के तहत उपलब्ध हैं। QwenCloud पर API की दर प्रति 10 लाख टोकन के लिए इनपुट पर $0.06, आउटपुट पर $0.36 और कैश में रखे इनपुट पर $0.003 है। [2][3][5][6]

## उद्धृत करने योग्य वाक्य

- Qwen4-35B-A3B में 40 परतें हैं। Gated DeltaNet के रैखिक अटेंशन की 30 परतें और Qwen Sparse Attention की 10 परतें 3:1 के क्रम में व्यवस्थित हैं। इसकी अंतर्निहित संदर्भ विंडो 10 लाख टोकन की है। [1][2][4]
- आधिकारिक दस्तावेज़ों में लगभग 35 अरब मुख्य पैरामीटर (लगभग 3 अरब सक्रिय), 20 अरब n-ग्राम एम्बेडिंग पैरामीटर और 2 अरब MTP पैरामीटर दर्ज हैं। Hugging Face के ब्लॉग में लगभग 3.8 अरब सक्रिय पैरामीटर और कुल लगभग 56 अरब पैरामीटर बताए गए हैं। [2][4][5]
- QwenCloud पर Qwen4-35B-A3B के API की दर प्रति 10 लाख टोकन के लिए इनपुट पर $0.06, आउटपुट पर $0.36 और कैश में रखे इनपुट पर $0.003 है। [5][6]
- ISTA-DASLab का IQ3_XXS GGUF बिल्ड 14.03 GB वज़न GPU पर और एम्बेडिंग सिस्टम RAM में रखता है। इसके मॉडल कार्ड में पाँच कार्यों पर प्रदर्शन की औसत पुनर्प्राप्ति 100.2% दर्ज है। [7]
- 6 दिसंबर 2026 को Atomic Chat ने दावा किया कि उसने विशेषज्ञों और 12 GB की Engram तालिका को फ्लैश मेमोरी में रखकर Qwen4-35B-A3B का 24 GB का 2-बिट GGUF बिल्ड iPhone 16 Pro पर 8 GB RAM की सीमा में चलाया। सटीकता और प्रदर्शन के आँकड़े अब भी डेवलपरों के दावे हैं। [8][9]

## समयरेखा

- 2026-12-04: अलीबाबा की Qwen टीम ने Qwen4-35B-A3B और Qwen4-35B-A3B-FP8 को Apache 2.0 लाइसेंस के तहत Hugging Face, GitHub और QwenCloud पर जारी किया। [1][2][3][6]
- 2026-12-04: Hugging Face ने एक तकनीकी परिचय प्रकाशित किया, जिसमें Gated DeltaNet और Qwen Sparse Attention वाली 40-परत की संरचना का विवरण दिया गया। [4]
- 2026-12-06: ISTA-DASLab ने GSQ-RCO विधि से तैयार GGUF क्वांटाइज़ेशन जारी किए, जिनमें 14.03 GB वज़न 16 GB के GPU कार्ड पर और एम्बेडिंग सिस्टम RAM में रखी जाती हैं। [7]
- 2026-12-06: Atomic Chat ने एक प्रदर्शन पोस्ट किया, जिसमें फ्लैश स्टोरेज में डेटा स्थानांतरित करके Qwen4-35B-A3B का 24 GB का 2-बिट GGUF बिल्ड iPhone 16 Pro पर स्थानीय रूप से चलाने का दावा किया गया। [8]

## स्रोत

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). प्रकाशित 2026-12-04. https://github.com/QwenLM/Qwen4 (जांचा गया 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. प्रकाशित 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (जांचा गया 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. प्रकाशित 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (जांचा गया 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. प्रकाशित 2026-12-04. https://huggingface.co/blog/qwen4 (जांचा गया 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. प्रकाशित 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (जांचा गया 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. प्रकाशित 2026-12-04. https://docs.qwencloud.com/changelog/models (जांचा गया 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). प्रकाशित 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (जांचा गया 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). प्रकाशित 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (जांचा गया 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. प्रकाशित 2026-12-08. https://atomic.chat/ (जांचा गया 2026-12-08; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Qwen4-35B-A3B." संस्करण b2809b6a, 2026-12-08. https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/hi/wiki/qwen4-35b-a3b](https://mimirwiki.com/hi/wiki/qwen4-35b-a3b)
