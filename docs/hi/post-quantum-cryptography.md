---
title: "पोस्ट-क्वांटम क्रिप्टोग्राफी"
subtitle: "पारंपरिक और भविष्य के क्वांटम कंप्यूटरों से होने वाले हमलों का सामना करने के लिए बनाए गए क्रिप्टोग्राफ़िक एल्गोरिदम"
canonical_url: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
language: hi
page_class: concept
revision_sha256: c5a2811c82dfed09e997fee4575d4c3b4eea1c7570f8817ee8b2225465baa239
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/hi/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/hi/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/hi/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/hi/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/hi/wiki/post-quantum-cryptography](https://mimirwiki.com/hi/wiki/post-quantum-cryptography)

# पोस्ट-क्वांटम क्रिप्टोग्राफी

> पोस्ट-क्वांटम क्रिप्टोग्राफी (PQC) में पारंपरिक और भविष्य के क्वांटम कंप्यूटरों से होने वाले हमलों का सामना करने के लिए बनाए गए एन्क्रिप्शन और डिजिटल हस्ताक्षर एल्गोरिदम शामिल हैं। NIST ने अगस्त 2024 में अपने प्रमुख मानकों (FIPS 203 ML-KEM, FIPS 204 ML-DSA और FIPS 205 SLH-DSA) को अंतिम रूप दिया और अक्टूबर 2026 में संक्रमण रिपोर्ट NIST IR 8547 जारी की। दिसंबर 2026 में NIST ने अपने PQC मानकों पर भरोसा जताया और पुराने मानकों को जल्द चलन से हटाने की समय-सारणी तैयार करने की बात कही। OpenAI और Anthropic ने अपने PQC संक्रमण का लक्ष्य पहले खिसकाकर 2027 की पहली छमाही कर दिया।

पोस्ट-क्वांटम क्रिप्टोग्राफी (PQC) ऐसे क्रिप्टोग्राफ़िक एल्गोरिदम की श्रेणी है, जिन्हें इलेक्ट्रॉनिक जानकारी को पारंपरिक कंप्यूटरों और भविष्य के बड़े पैमाने के क्वांटम कंप्यूटरों, दोनों से होने वाले हमलों से सुरक्षित रखने के लिए बनाया गया है। इसमें साझा गुप्त कुंजियाँ स्थापित करने के लिए कुंजी एनकैप्सुलेशन तंत्र और डेटा तथा हस्ताक्षरकर्ताओं के प्रमाणीकरण के लिए डिजिटल हस्ताक्षर योजनाएँ शामिल हैं। अमेरिका के राष्ट्रीय मानक और प्रौद्योगिकी संस्थान (NIST) ने 13 अगस्त 2024 को अपने पहले तीन PQC मानकों, FIPS 203, FIPS 204 और FIPS 205, को अंतिम रूप दिया।

**अन्य नाम:** PQC, क्वांटम-प्रतिरोधी क्रिप्टोग्राफी

## मुख्य तथ्य

- **NIST के पहले मानक:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **NIST की संक्रमण रिपोर्ट:** NIST IR 8547 (2026-10-27) [2]
- **NIST के दिसंबर 2026 के दिशानिर्देश:** पुराने मानकों को चलन से हटाने की समय-सारणी में संशोधन, उच्च जोखिम वाली प्रणालियों को प्राथमिकता (स्थिति 2026-12-03) [3]
- **OpenAI और Anthropic का लक्ष्य:** 2027 की पहली छमाही (महत्त्वपूर्ण प्रणालियों के लिए इससे पहले) (स्थिति 2026-12-05) [6]
- **प्रमुख कार्य:** कुंजी एनकैप्सुलेशन और डिजिटल हस्ताक्षर [1]

## बुनियादी जानकारी

- **संक्षिप्त नाम:** PQC [1]
- **श्रेणी:** सार्वजनिक-कुंजी क्रिप्टोग्राफी [1]
- **मानक निर्धारण संस्था:** राष्ट्रीय मानक और प्रौद्योगिकी संस्थान (NIST) [1]
- **कुंजी एनकैप्सुलेशन:** FIPS 203 (ML-KEM) [1]
- **लैटिस-आधारित हस्ताक्षर:** FIPS 204 (ML-DSA) [1]
- **हैश-आधारित हस्ताक्षर:** FIPS 205 (SLH-DSA) [1]
- **संक्रमण संबंधी दिशानिर्देश:** NIST IR 8547 (अक्टूबर 2026) [2]
- **खतरे का मॉडल:** पारंपरिक, AI-सहायित और भविष्य के क्वांटम हमले [3]

## पोस्ट-क्वांटम क्रिप्टोग्राफी का परिचय और खतरे का मॉडल

पोस्ट-क्वांटम क्रिप्टोग्राफी (PQC) उस जोखिम से निपटती है कि भविष्य के बड़े पैमाने के क्वांटम कंप्यूटर या उन्नत क्रिप्टविश्लेषण विधियाँ RSA और दीर्घवृत्तीय वक्र क्रिप्टोग्राफी जैसी व्यापक रूप से इस्तेमाल की जाने वाली सार्वजनिक-कुंजी प्रणालियों की सुरक्षा भेद सकती हैं।[1][10] PQC में संक्रमण के लिए नेटवर्क, सॉफ़्टवेयर हस्ताक्षरण और बुनियादी ढाँचे में इस्तेमाल होने वाले पुराने कुंजी-विनिमय और डिजिटल हस्ताक्षर तंत्रों को व्यवस्थित रूप से बदला जाता है।[1][2]

सुरक्षा एजेंसियाँ ‘अभी इकट्ठा करो, बाद में डिक्रिप्ट करो’ (Harvest Now, Decrypt Later) के खतरे पर भी ध्यान दिलाती हैं। इसमें हमलावर आज एन्क्रिप्ट किया हुआ डेटा इकट्ठा करते हैं, ताकि अधिक शक्तिशाली कंप्यूटिंग संसाधन या गणितीय विधियाँ उपलब्ध होने पर उसे डिक्रिप्ट कर सकें।[9] NIST उद्योग, शैक्षणिक संस्थानों और सरकारों के साथ मिलकर अंतरराष्ट्रीय मानकीकरण प्रयास का समन्वय करता है, ताकि उत्पादों और प्रोटोकॉल में क्वांटम हमलों के प्रति संवेदनशील एल्गोरिदम बदले जा सकें।[1]

## पोस्ट-क्वांटम क्रिप्टोग्राफी के NIST मानक

13 अगस्त 2024 को NIST ने पोस्ट-क्वांटम क्रिप्टोग्राफी के लिए अपने पहले तीन संघीय सूचना प्रसंस्करण मानकों (FIPS) के अंतिम संस्करण प्रकाशित किए। इनमें FIPS 203 (ML-KEM, साझा गुप्त कुंजियाँ स्थापित करने के लिए मॉड्यूल-लैटिस आधारित कुंजी एनकैप्सुलेशन तंत्र), FIPS 204 (ML-DSA, मॉड्यूल-लैटिस आधारित डिजिटल हस्ताक्षर मानक) और FIPS 205 (SLH-DSA, आंतरिक अवस्था बनाए रखने की आवश्यकता से मुक्त हैश-आधारित डिजिटल हस्ताक्षर मानक) शामिल हैं।[1]

अक्टूबर 2026 में NIST ने अंतिम रिपोर्ट NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*) प्रकाशित की, ताकि संगठनों को क्वांटम हमलों के प्रति संवेदनशील एल्गोरिदम से मानकीकृत PQC पर जाने में मार्गदर्शन मिले।[2] 3 दिसंबर 2026 को हालिया शोध का आकलन करने के बाद NIST ने अपने अंतिम PQC मानकों की सुरक्षा पर फिर से भरोसा जताया। साथ ही उसने घोषणा की कि वह क्वांटम हमलों के प्रति संवेदनशील मानकों की दोबारा समीक्षा कर रहा है और उन्हें अधिक तेजी से चलन से हटाने के लिए संशोधित समय-सारणी जारी करेगा, जिसमें उच्च जोखिम वाली और महत्त्वपूर्ण प्रणालियों को प्राथमिकता दी जाएगी।[3]

## दिसंबर 2026 के अमेरिकी सरकारी दिशानिर्देश और उद्योग के बयान

2 दिसंबर 2026 को व्हाइट हाउस ने क्रिप्टोग्राफी और साइबर सुरक्षा की क्षमताओं में हालिया प्रगति पर एक संयुक्त बयान प्रकाशित किया। अमेरिकी सुरक्षा एजेंसियों (NSA, ONCD और CISA) का आकलन था कि AI में हालिया प्रगति से वर्तमान में इस्तेमाल हो रही क्रिप्टोग्राफी को कोई तात्कालिक और व्यापक खतरा नहीं है। साथ ही NSA ने PQC को तेजी से अपनाने का आग्रह किया।[4][8][9][10] उसी दिन नौ प्रमुख प्रौद्योगिकी कंपनियों (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI और Oracle) ने संयुक्त बयान जारी कर NIST के PQC मानकों पर तेजी से जाने के अमेरिकी सरकार के दिशानिर्देशों का समर्थन किया।[5]

5 दिसंबर 2026 को OpenAI और Anthropic ने एक ही संयुक्त बयान प्रकाशित किया। उन्होंने बताया कि अभी तक जारी न किए गए मॉडलों के परीक्षण के दौरान दोनों शोध दलों ने स्वतंत्र रूप से इंटरनेट की सुरक्षा में इस्तेमाल होने वाली कुछ क्रिप्टोग्राफ़िक प्रणालियों में पहले से मौजूद गणितीय कमजोरियाँ खोजीं और तुरंत अमेरिकी सरकार को उनकी सूचना दी। सरकार ने 2 दिसंबर को इन निष्कर्षों का उल्लेख किया था।[6][7] दोनों कंपनियों के आकलन के अनुसार, इन निष्कर्षों का NIST के PQC मानकों पर कोई असर नहीं है, इनका Anthropic के हालिया लैटिस क्रिप्टोग्राफी शोधपत्रों से कोई संबंध नहीं है और इनसे जनता को कोई तात्कालिक खतरा नहीं है।[6][7] दोनों प्रयोगशालाओं ने घोषणा की कि उन्होंने अपनी प्रणालियों के संक्रमण का लक्ष्य कई साल बाद से बदलकर 2027 की पहली छमाही कर दिया है। महत्त्वपूर्ण प्रणालियों का संक्रमण इससे पहले पूरा होगा। दोनों ने निष्कर्षों तक पहुँच सीमित रखी है और हमले की विधियाँ तथा खोज की समय-सारणी सार्वजनिक नहीं की हैं।[6][7][8]

## 6 दिसंबर 2026 तक अपुष्ट तकनीकी विवरण

6 दिसंबर 2026 तक अमेरिकी एजेंसियों या OpenAI और Anthropic ने सार्वजनिक रूप से यह नहीं बताया था कि रिपोर्ट की गई गणितीय कमजोरियों से कौन-से पुराने क्रिप्टोग्राफ़िक एल्गोरिदम प्रभावित थे, कमजोरियाँ ठीक किस तारीख को खोजी गईं या किन विधियों का इस्तेमाल हुआ।[6][7][8] यह आकलन संबंधित प्रयोगशालाओं और एजेंसियों के बयानों पर आधारित है कि इन निष्कर्षों का NIST के PQC मानकों पर असर नहीं पड़ता और जनता को कोई तात्कालिक खतरा नहीं है। अलग-अलग संगठनों की किन प्रणालियों में संक्रमण वास्तव में पूरा हो चुका है, इसकी पुष्टि अभी नहीं हुई है।[3][6]

## अक्सर पूछे जाने वाले प्रश्न

### पोस्ट-क्वांटम क्रिप्टोग्राफी क्या है?

पोस्ट-क्वांटम क्रिप्टोग्राफी (PQC) सार्वजनिक-कुंजी एल्गोरिदम का एक समूह है, जिसे कुंजी-विनिमय और डिजिटल हस्ताक्षरों को पारंपरिक कंप्यूटरों और भविष्य के बड़े पैमाने के क्वांटम कंप्यूटरों, दोनों से होने वाले हमलों से सुरक्षित रखने के लिए बनाया गया है। [1][9]

### NIST ने पोस्ट-क्वांटम क्रिप्टोग्राफी के किन मानकों को अंतिम रूप दिया है?

13 अगस्त 2024 को NIST ने FIPS 203 (कुंजी एनकैप्सुलेशन के लिए ML-KEM), FIPS 204 (मॉड्यूल-लैटिस आधारित डिजिटल हस्ताक्षरों के लिए ML-DSA) और FIPS 205 (आंतरिक अवस्था बनाए रखने की आवश्यकता से मुक्त हैश-आधारित डिजिटल हस्ताक्षरों के लिए SLH-DSA) को अंतिम रूप दिया। [1]

### 5 दिसंबर 2026 को OpenAI और Anthropic ने क्या घोषणा की?

दोनों ने संयुक्त बयान में कहा कि अभी तक जारी न किए गए मॉडलों का परीक्षण करते समय उनके दलों ने स्वतंत्र रूप से इंटरनेट की सुरक्षा में इस्तेमाल होने वाली कुछ क्रिप्टोग्राफ़िक प्रणालियों में पहले से मौजूद गणितीय कमजोरियाँ खोजीं और अमेरिकी सरकार को उनकी सूचना दी। उनके आकलन में NIST के PQC मानक अप्रभावित हैं और जनता को कोई तात्कालिक खतरा नहीं है। दोनों ने अपने PQC संक्रमण का लक्ष्य पहले खिसकाकर 2027 की पहली छमाही कर दिया। [6][7]

### दिसंबर 2026 की क्रिप्टोग्राफी शोध रिपोर्टों पर NIST ने क्या प्रतिक्रिया दी?

3 दिसंबर 2026 को NIST ने अपने PQC मानकों पर भरोसा जताया और संगठनों से उच्च जोखिम वाली तथा महत्त्वपूर्ण प्रणालियों को प्राथमिकता देने का आग्रह किया। उसने घोषणा की कि वह क्वांटम हमलों के प्रति संवेदनशील एल्गोरिदम को अधिक तेजी से चलन से हटाने के लिए जल्द ही संशोधित समय-सारणी जारी करेगा। [3]

## उद्धृत करने योग्य वाक्य

- NIST ने 13 अगस्त 2024 को पोस्ट-क्वांटम क्रिप्टोग्राफी के अपने पहले तीन मानकों के अंतिम संस्करण प्रकाशित किए। ये FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) और FIPS 205 (SLH-DSA) हैं। [1]
- NIST ने अक्टूबर 2026 में अंतिम रिपोर्ट NIST IR 8547 प्रकाशित की, जिसमें पोस्ट-क्वांटम क्रिप्टोग्राफी मानकों पर जाने की प्रक्रिया का विवरण दिया गया है। [2]
- 3 दिसंबर 2026 को NIST ने अपने PQC मानकों पर भरोसा जताया और क्वांटम हमलों के प्रति संवेदनशील मानकों को अधिक तेजी से चलन से हटाने के लिए संशोधित समय-सारणी जारी करने की योजना घोषित की। [3]
- 2 दिसंबर 2026 को नौ प्रौद्योगिकी कंपनियों (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI और Oracle) ने NIST के PQC मानकों को तेजी से अपनाने के अमेरिकी सरकार के दिशानिर्देशों का समर्थन किया। [5]
- 5 दिसंबर 2026 को OpenAI और Anthropic ने संयुक्त रूप से घोषणा की कि वे अपने PQC संक्रमण का लक्ष्य पहले खिसकाकर 2027 की पहली छमाही कर रहे हैं और महत्त्वपूर्ण प्रणालियों का संक्रमण इससे पहले पूरा होगा। [6][7]

## समयरेखा

- 2024-08-13: NIST ने अपने पहले तीन PQC मानकों, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) और FIPS 205 (SLH-DSA), को अंतिम रूप दिया। [1]
- 2026-10-27: NIST ने पोस्ट-क्वांटम क्रिप्टोग्राफी मानकों पर जाने के संबंध में अंतिम रिपोर्ट IR 8547 प्रकाशित की। [2]
- 2026-12-02: व्हाइट हाउस ने क्रिप्टोग्राफी में प्रगति पर संयुक्त बयान जारी किया और नौ प्रौद्योगिकी कंपनियों ने NIST के PQC मानकों को तेजी से अपनाने का समर्थन किया। [4][5]
- 2026-12-03: NIST ने अपने PQC मानकों पर भरोसा जताया और घोषणा की कि वह पुराने मानकों को अधिक तेजी से चलन से हटाने के लिए संशोधित समय-सारणी जारी करेगा। [3]
- 2026-12-05: OpenAI और Anthropic ने बताया कि उनके दलों ने अभी तक जारी न किए गए मॉडलों के परीक्षण के दौरान स्वतंत्र रूप से गणितीय कमजोरियाँ खोजीं। दोनों ने अपने PQC संक्रमण का लक्ष्य पहले खिसकाकर 2027 की पहली छमाही कर दिया। [6][7][8]

## स्रोत

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). प्रकाशित 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (जांचा गया 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). प्रकाशित 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (जांचा गया 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). प्रकाशित 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (जांचा गया 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. प्रकाशित 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (जांचा गया 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. प्रकाशित 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (जांचा गया 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. प्रकाशित 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (जांचा गया 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. प्रकाशित 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (जांचा गया 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. प्रकाशित 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (जांचा गया 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. प्रकाशित 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (जांचा गया 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. प्रकाशित 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (जांचा गया 2026-12-06; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "पोस्ट-क्वांटम क्रिप्टोग्राफी." संस्करण c5a2811c, 2026-12-06. https://mimirwiki.com/hi/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/hi/wiki/post-quantum-cryptography](https://mimirwiki.com/hi/wiki/post-quantum-cryptography)
