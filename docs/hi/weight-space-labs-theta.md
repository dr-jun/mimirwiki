---
title: "Theta (Weight Space Labs)"
subtitle: "न्यूरल नेटवर्क वेट्स पर सीधे प्रशिक्षित ट्रांसफॉर्मर वेरिएशनल ऑटोएनकोडर परिवार"
canonical_url: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
language: hi
page_class: entity
revision_sha256: 61418bf9e653d25bf35496250514cddf53aa6b43f90f2d996542545bd0054c95
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/hi/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/hi/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/hi/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  ar: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/hi/wiki/weight-space-labs-theta](https://mimirwiki.com/hi/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta, Weight Space Labs द्वारा 8 दिसंबर 2026 को MIT License के तहत जारी ओपन-वेट ट्रांसफॉर्मर ऑटोएनकोडर परिवार (200M, 1B और 3B पैरामीटर) है। लगभग 170 अरब 256-वेट टोकन वाले 50,000 चयनित Hugging Face न्यूरल नेटवर्क पर प्रशिक्षित Theta, मॉडल एम्बेडिंग, पुनर्निर्माण और लेटेंट-स्पेस ऑप्टिमाइजेशन के लिए वेट्स को 2x संपीड़ित कर डिफरेंशिएबल लेटेंट स्पेस में बदलता है।

Theta, Weight Space Labs द्वारा विकसित ट्रांसफॉर्मर वेरिएशनल ऑटोएनकोडर का एक परिवार है, जो प्रशिक्षित न्यूरल नेटवर्क के वेट्स को एक संक्षिप्त और डिफरेंशिएबल लेटेंट स्पेस में एन्कोड करता है और उन्हें पुनः कार्यशील वेट्स में डीकोड करता है। 8 दिसंबर 2026 को MIT License के तहत 200M, 1B और 3B आकारों में जारी किए गए इस परिवार में Theta-3B को 50,000 चयनित Hugging Face मॉडल पर प्रशिक्षित किया गया था।

**अन्य नाम:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## मुख्य तथ्य

- **विकासकर्ता:** Weight Space Labs (Univ. of St.Gallen के साथ) [1]
- **जारी होने की तिथि:** 2026-12-08 [1]
- **मॉडल आकार:** Theta-200M, Theta-1B, Theta-3B [3]
- **प्रशिक्षण डेटासेट:** 50,000 चयनित Hugging Face मॉडल (~170B टोकन) [1]
- **लाइसेंस:** MIT License [2]

## बुनियादी जानकारी

- **विकासकर्ता:** Weight Space Labs (सह-संस्थापक Damian Borth, Boris Knyazev) [4]
- **शोध सहयोगी:** University of St.Gallen [1]
- **जारी होने की तिथि:** 2026-12-08 [1]
- **चेकपॉइंट:** Theta-200M, Theta-1B, Theta-3B [3]
- **आर्किटेक्चर:** LAPE के साथ ट्रांसफॉर्मर वेरिएशनल ऑटोएनकोडर (cVAE) [1]
- **टोकनाइजेशन:** प्रति टोकन 256 वेट्स; 128-आयामी लेटेंट (2x संपीड़न) [1]
- **प्रशिक्षण डेटा:** 3.2M+ पूल से 50,000 चयनित मॉडल (~170B वेट टोकन) [1]
- **लाइसेंस:** MIT License (कोड और चेकपॉइंट) [2]
- **वितरण:** GitHub (weightspacelabs/theta) और Hugging Face [2]

## Theta का परिचय और वेट स्पेस लर्निंग की पृष्ठभूमि

Theta न्यूरल नेटवर्क वेट्स के लिए फाउंडेशन मॉडल का एक परिवार है, जिसे 8 दिसंबर 2026 को Weight Space Labs ने University of St.Gallen के शोधकर्ताओं के सहयोग से जारी किया। Weight Space Labs की स्थापना 2026 में सीईओ Damian Borth (University of St.Gallen) और सीटीओ Boris Knyazev (University of Montreal) ने की थी।[1][4] कंपनी ने Lyceum, DCAI और Nebius से कंप्यूट सहायता तथा SPRIND के Next Frontier AI Challenge से वित्तपोषण मिलने की जानकारी दी, और कोड (`wsl-theta`) तथा चेकपॉइंट (Theta-200M, Theta-1B और Theta-3B) को MIT License के अंतर्गत GitHub और Hugging Face पर प्रकाशित किया।[2][3][4]

Theta वेट स्पेस लर्निंग (weight space learning) पर आधारित है, जो एक ऐसा शोध क्षेत्र है जिसमें प्रशिक्षित मॉडल के वेट्स को एक डेटा मोडैलिटी माना जाता है।[1][4] इसके प्रत्यक्ष शैक्षणिक पूर्ववर्तियों में SANE (Schurholt आदि, 14 जून 2024 को arXiv पर प्रस्तुत और ICML 2024 में स्वीकृत), जिसने नेटवर्क वेट्स के अनुक्रमिक टोकन-आधारित हाइपर-रिप्रेजेंटेशन प्रस्तुत किए, और Falk आदि का अनुवर्ती अध्ययन (arXiv, 2 अक्टूबर 2025) शामिल हैं, जिसने दर्शाया कि वेट एन्कोडर को प्रयोगशाला-निर्मित मॉडल समूहों के बजाय Hugging Face जैसे सार्वजनिक मॉडल हब के विविध मॉडलों पर प्रशिक्षित किया जा सकता है।[1][5][6] ये पूर्व शोधपत्र केवल शोध परंपरा को स्थापित करते हैं, न कि Theta के अपने बेंचमार्क का स्वतंत्र सत्यापन करते हैं।[1]

## Theta आर्किटेक्चर, वेट टोकनाइजेशन और LAPE

Theta एक सममित प्री-नॉर्म ट्रांसफॉर्मर वेरिएशनल ऑटोएनकोडर (cVAE) आर्किटेक्चर का उपयोग करता है, जो 2,048 वेट टोकन (प्रति विंडो 524,288 वेट्स) की विंडो पर कार्य करता है।[1] प्रत्येक वेट मैट्रिक्स को पंक्ति-दर-पंक्ति (न्यूरॉन-दर-न्यूरॉन) 256-आयामी वेट टोकन में विभाजित किया जाता है और यदि कोई पंक्ति अंतिम टोकन को पूरा नहीं भरती तो शून्य-पैडिंग की जाती है; इस योजना में 25.6M पैरामीटर वाला ResNet-50 लगभग 100,000 टोकन बन जाता है।[1] एन्कोडर प्रत्येक 256-वेट टोकन को 128-आयामी गॉसियन लेटेंट वेक्टर में संपीड़ित करता है (मूल वेट्स का 2x संपीड़न), और डीकोडर लेटेंट स्पेस से वेट्स का पुनर्निर्माण करता है।[1]

हस्त-निर्मित परम्यूटेशन-इक्विवैरिएंट परतों के बिना अपने प्रशिक्षण सेट की 2,345 विभिन्न आर्किटेक्चर श्रेणियों को संभालने के लिए, Theta साइनसॉइडल `[row, column]` सूचकांकों को लैंग्वेज-ऑगमेंटेड पोजिशनल एम्बेडिंग (LAPE) के साथ जोड़ता है, जो टेक्स्ट एन्कोडर का उपयोग करके प्रत्येक टेंसर के मॉड्यूल नाम और आकार को एम्बेड करता है।[1] मॉडल विवरण का 512-आयामी टेक्स्ट एम्बेडिंग भी एडाप्टिव LayerNorm (AdaLN) के माध्यम से प्रत्येक डीकोडर ब्लॉक को मॉड्यूलेट करता है, जिसे बिना शर्त डीकोडिंग का समर्थन करने के लिए 10% प्रशिक्षण नमूनों में हटा दिया जाता है।[1]

## Theta प्रशिक्षण डेटासेट और कंप्यूट पैमाना

Weight Space Labs ने 11 नवंबर 2026 को 32 लाख से अधिक Hugging Face रिपॉजिटरी के स्नैपशॉट से Theta का प्रशिक्षण सेट तैयार किया।[1] पैरामीटर-गणना मेटाडेटा के साथ safetensors प्रारूप में वेट्स संग्रहीत करने वाले 934,000 मॉडलों में से, टीम ने चार समान भार वाले मानदंडों (लोकप्रियता, मौलिकता, प्रभाव और प्रलेखन) पर उम्मीदवारों को अंक दिए और डुप्लिकेट री-अपलोड, क्वांटाइज्ड चेकपॉइंट तथा 200 GB से बड़े चेकपॉइंट हटा दिए।[1]

परिणामी डेटासेट में 50,000 चयनित मॉडल हैं, जिनमें चार संतुलित डोमेन (टेक्स्ट, विजन, विजन-लैंग्वेज (VLM) और अन्य, जिनमें स्पीच, ऑडियो, रीइन्फोर्समेंट लर्निंग पॉलिसी तथा टाइम सीरीज शामिल हैं) में लगभग 170 अरब वेट टोकन हैं। यह 57 आधिकारिक Hugging Face पाइपलाइन कार्यों में से 55 को कवर करता है और इसका माध्यिका मॉडल आकार 282 मिलियन पैरामीटर है (7B-70B LLM चेकपॉइंट को छोड़कर)।[1] सह-संस्थापकों द्वारा 9 दिसंबर 2026 को Nebius Science पर प्रकाशित तकनीकी लेख के अनुसार, प्रत्येक Theta बैकबोन को एकल 8xH100 GPU नोड पर 170 अरब टोकन पर 80,000 चरणों तक प्रशिक्षित किया गया, जिसमें Theta-3B को FP8 में लगभग साढ़े नौ दिन लगे।[4]

## Theta के घोषित मूल्यांकन और प्रलेखित सीमाएं

Weight Space Labs ने पूर्व-प्रशिक्षित Theta चेकपॉइंट का तीन कार्यों पर मूल्यांकन किया: मॉडल एम्बेडिंग, रिफाइनमेंट के साथ 2x संपीड़ित वेट पुनर्निर्माण और लेटेंट-स्पेस ऑप्टिमाइजेशन।[1][3] सभी 50,000 प्रशिक्षण मॉडलों में, बिना लेबल के भी Theta के लेटेंट स्पेस में किसी मॉडल का निकटतम पड़ोसी 94% मामलों में उसी डोमेन से था।[1][4] छह विजन क्लासिफायर पर, जिनकी मूल औसत top-1 सटीकता 77.7% थी, Theta-3B ने डीकोडिंग के तुरंत बाद 55.0% और 10 लेटेंट-स्पेस रिफाइनमेंट चरणों के बाद 65.3% औसत top-1 सटीकता प्राप्त की (ImageNet ResNet-50 पर मूल 76.3% की तुलना में डीकोड के बाद 60.4% और 10 चरणों के बाद 67.4%; ImageNet ViT-S पर मूल 79.4% की तुलना में डीकोड के बाद 0.8% और 10 चरणों के बाद 30.6%)।[3]

लेटेंट ऑप्टिमाइजेशन (मूल वेट्स के बजाय लेटेंट्स पर Adam चलाना) में, Theta-3B ने CIFAR-10 CNN (2.11x; शेल प्रतिबंध वाले Theta-200M के लिए 2.81x), CIFAR-10 पर छोटे ViT (1.20x) और Higgs MLP (1.24x) पर Adam की तुलना में 1.46x ज्यामितीय-माध्य चरण गति प्राप्त की।[3] लेखकों ने स्पष्ट रूप से उल्लेख किया है कि पुनर्निर्माण अभी हानिरहित नहीं है, प्रशिक्षण गति मॉडल आकार के साथ समान रूप से नहीं बढ़ रही है, और वेट-स्पेस मूल्यांकन बेंचमार्क अभी बिखरे हुए हैं।[4] बड़े भाषा मॉडल के पुनर्निर्माण की गुणवत्ता, उत्पादन संचालन लागत और स्वतंत्र तृतीय-पक्ष पुनरुत्पादन का सत्यापन नहीं हुआ है।[1][3][4]

## अक्सर पूछे जाने वाले प्रश्न

### Weight Space Labs का Theta क्या है?

Theta, 8 दिसंबर 2026 को MIT License के तहत जारी ओपन-वेट ट्रांसफॉर्मर वेरिएशनल ऑटोएनकोडर परिवार (Theta-200M, Theta-1B और Theta-3B) है। यह प्रशिक्षित न्यूरल नेटवर्क वेट्स को 2x-संपीड़ित लेटेंट स्पेस में एन्कोड करता है और उन्हें पुनः कार्यशील वेट्स में डीकोड करता है। [1][2][3]

### Theta-3B को किस डेटा पर प्रशिक्षित किया गया था?

Theta-3B को 50,000 ओपन-वेट न्यूरल नेटवर्क (लगभग 170 अरब 256-वेट टोकन) पर प्रशिक्षित किया गया था, जिन्हें 11 नवंबर 2026 को 32 लाख से अधिक Hugging Face मॉडलों के स्नैपशॉट से टेक्स्ट, विजन, विजन-लैंग्वेज और अन्य डोमेन में चुना गया था। [1]

### क्या Theta बिना सटीकता हानि के न्यूरल नेटवर्क का पुनर्निर्माण करता है?

नहीं। छह विजन मॉडलों (77.7% मूल औसत top-1 सटीकता) पर Weight Space Labs के प्रकाशित मूल्यांकन में Theta-3B ने सीधे डीकोडिंग के बाद 55.0% और 10 लेटेंट-स्पेस रिफाइनमेंट चरणों के बाद 65.3% top-1 सटीकता प्राप्त की, जो स्पष्ट संपीड़न हानि दर्शाती है। [3][4]

### Theta विभिन्न न्यूरल नेटवर्क आर्किटेक्चर को कैसे संभालता है?

Theta वेट मैट्रिक्स को पंक्ति-दर-पंक्ति 256-वेट टोकन में विभाजित करता है और साइनसॉइडल पंक्ति-स्तंभ सूचकांकों को LAPE (लैंग्वेज-ऑगमेंटेड पोजिशनल एम्बेडिंग) के साथ जोड़ता है, जो टेक्स्ट एन्कोडर से प्रत्येक टेंसर के नाम और आकार को एम्बेड कर 2,345 आर्किटेक्चर श्रेणियों में परत प्रकार पहचानता है। [1]

### Theta का SANE और HuggingSANE से क्या संबंध है?

Theta सीधे SANE (2024), जिसने अनुक्रमिक वेट-टोकन हाइपर-रिप्रेजेंटेशन प्रस्तुत किए, और Falk आदि (2025, HuggingSANE), जिसने विविध Hugging Face मॉडलों पर वेट एन्कोडर प्रशिक्षित किए, पर आधारित है और इसे 50,000 बहु-डोमेन मॉडल, 3B पैरामीटर, वेरिएशनल लेटेंट स्पेस और टेक्स्ट कंडीशनिंग तक बढ़ाता है। [1][5][6]

## उद्धृत करने योग्य वाक्य

- Weight Space Labs ने 8 दिसंबर 2026 को GitHub और Hugging Face पर MIT License के तहत Theta-200M, Theta-1B और Theta-3B जारी किए। [1][2][3]
- Theta-3B को 32 लाख से अधिक रिपॉजिटरी में से चयनित 50,000 Hugging Face मॉडलों (लगभग 170 अरब 256-वेट टोकन) पर प्रशिक्षित किया गया था। [1]
- Theta लैंग्वेज-ऑगमेंटेड पोजिशनल एम्बेडिंग (LAPE) वाले ट्रांसफॉर्मर वेरिएशनल ऑटोएनकोडर के माध्यम से 256-आयामी वेट टोकन को 128-आयामी गॉसियन लेटेंट्स में 2x संपीड़ित करता है। [1]
- छह विजन क्लासिफायर (77.7% मूल औसत top-1 सटीकता) के Weight Space Labs मूल्यांकन में Theta-3B ने डीकोडिंग पर 55.0% और 10 लेटेंट रिफाइनमेंट चरणों के बाद 65.3% top-1 सटीकता प्राप्त की। [3][4]
- Theta-3B ने एकल 8xH100 GPU नोड पर FP8 में लगभग साढ़े नौ दिनों में 170 अरब वेट टोकन पर 80,000 चरणों तक प्रशिक्षण लिया। [4]
- Weight Space Labs के लेटेंट ऑप्टिमाइजेशन परीक्षणों में Theta-3B ने CIFAR-10 CNN, छोटे ViT और Higgs MLP पर Adam की तुलना में 1.46x ज्यामितीय-माध्य चरण गति प्राप्त की। [3]

## समयरेखा

- 2024-06-14: Schurholt, Mahoney और Borth ने arXiv पर SANE शोधपत्र प्रस्तुत किया, जिसमें अनुक्रमिक टोकन-आधारित वेट-स्पेस प्रतिनिधित्व पेश किए गए। [5]
- 2025-10-02: Falk आदि ने arXiv पर अनुवर्ती शोधपत्र प्रस्तुत किया, जिसमें Hugging Face जैसे सार्वजनिक हब के विविध मॉडलों पर वेट-स्पेस प्रतिनिधित्व सीखने का प्रदर्शन किया गया। [6]
- 2026-12-08: Weight Space Labs ने GitHub और Hugging Face पर MIT License के तहत Theta-200M, Theta-1B और Theta-3B चेकपॉइंट और कोड जारी किए। [1][2][3]
- 2026-12-09: Weight Space Labs के सह-संस्थापक Damian Borth और Boris Knyazev ने Nebius Science पर तकनीकी विवरण प्रकाशित कर Theta के FP8 प्रशिक्षण और खुली सीमाओं का वर्णन किया। [4]

## स्रोत

1. Introducing Theta. Weight Space Labs. प्रकाशित 2026-12-08. https://weightspacelabs.ai/theta/ (जांचा गया 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (जांचा गया 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (जांचा गया 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). प्रकाशित 2026-12-09. https://nebius.science/stories/theta-foundation-model (जांचा गया 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). प्रकाशित 2024-06-14. https://arxiv.org/abs/2406.09997 (जांचा गया 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). प्रकाशित 2025-10-02. https://arxiv.org/abs/2510.02096 (जांचा गया 2026-12-10; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Theta (Weight Space Labs)." संस्करण 61418bf9, 2026-12-10. https://mimirwiki.com/hi/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/hi/wiki/weight-space-labs-theta](https://mimirwiki.com/hi/wiki/weight-space-labs-theta)
