---
title: "पर्प्लेक्सिटी गार्डियन 1 डिसाइडर (Perplexity Guardian 1 Decider)"
subtitle: "लॉग और AI एजेंट सत्रों का नीति उल्लंघनों के लिए मूल्यांकन करने वाला साइबर सुरक्षा निर्णय मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
language: hi
page_class: entity
revision_sha256: 3c00ff601b12a7baf01887532d8d2a7ba362f20727d9452cffbdb352e0820966
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider)

# पर्प्लेक्सिटी गार्डियन 1 डिसाइडर (Perplexity Guardian 1 Decider)

> दिसंबर 2026 के मध्य में जारी (API चेंजलॉग: 15 दिसंबर; सार्वजनिक घोषणा की रिपोर्ट: 16 दिसंबर), गार्डियन 1 डिसाइडर 262,144 टोकन की संदर्भ विंडो (context window) के साथ लॉग, एजेंट सत्र, एंडपॉइंट गतिविधि, फ़िशिंग संदेश और प्रॉम्प्ट इंजेक्शन जोखिमों की जाँच करता है। इसकी कीमत प्रति 10 लाख (1M) इनपुट टोकन $0.02 है, आउटपुट निःशुल्क है, और यह POST /v1/decisions या अतुल्यकालिक Batch API पर चलता है। स्व-रिपोर्टेड मूल्यांकन में 5,463 मामलों के आंतरिक सेट पर 0.9229 AUPRC और 48 बाहरी बेंचमार्क में 0.8136 औसत AUPRC दिखाया गया है; किसी बाहरी पूर्व-रिलीज़ परीक्षक का नाम नहीं लिया गया है।

पर्प्लेक्सिटी गार्डियन 1 डिसाइडर (मॉडल ID: guardian-1-decider) एक साइबर सुरक्षा निर्णय मॉडल है, जो पर्प्लेक्सिटी के Decisions API के माध्यम से उपलब्ध है। टेक्स्ट उत्पन्न करने के बजाय, यह लॉग, AI एजेंट सत्रों या अविश्वसनीय सामग्री का सादे अंग्रेज़ी में लिखे नीति प्रश्नों के आधार पर मूल्यांकन करता है और अंशांकित (calibrated) प्रायिकताएँ लौटाता है।

**अन्य नाम:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## मुख्य तथ्य

- **मॉडल ID और उपनाम:** guardian-1-decider / guardian-decider-latest [1]
- **API रिलीज़ तिथियाँ:** 15 दिसंबर 2026 (चेंजलॉग); 16 दिसंबर (प्रेस कवरेज) (स्थिति 2026-12-16) [2]
- **मूल्य निर्धारण:** प्रति 10 लाख इनपुट टोकन $0.02 (आउटपुट निःशुल्क) [1]
- **संदर्भ विंडो:** 262,144 टोकन (256K) [1]
- **SecDetect-आधारित मूल्यांकन:** 0.9229 AUPRC (5,463 मामले, स्व-रिपोर्टेड) [8]

## बुनियादी जानकारी

- **नाम:** गार्डियन 1 डिसाइडर [1]
- **डेवलपर:** पर्प्लेक्सिटी AI (Perplexity AI) [1]
- **मॉडल ID:** guardian-1-decider [1]
- **रोलिंग उपनाम:** guardian-decider-latest [1]
- **एंडपॉइंट:** POST /v1/decisions (लाइव और Batch API) [1]
- **संदर्भ विंडो:** 262,144 टोकन (स्टेट + 1 प्रश्न) [1]
- **प्रश्न प्रकार:** noul, choice (≤255), score (≤10); locate नहीं [1]
- **मूल्य:** प्रति 10 लाख इनपुट टोकन $0.02; आउटपुट निःशुल्क [1]

## पर्प्लेक्सिटी गार्डियन 1 डिसाइडर का अवलोकन और रिलीज़

पर्प्लेक्सिटी गार्डियन 1 डिसाइडर पर्प्लेक्सिटी गार्डियन साइबर सुरक्षा परिवार का पहला मॉडल है और पर्प्लेक्सिटी के Decisions API (`POST /v1/decisions`) पर चलता है।[1][8] पर्प्लेक्सिटी के API चेंजलॉग में `guardian-1-decider` का समर्थन 15 दिसंबर 2026 से सूचीबद्ध है, जबकि VentureBeat और TMC Insight ने पर्प्लेक्सिटी की सार्वजनिक घोषणा 16 दिसंबर 2026 को होने की रिपोर्ट दी है।[2][7][8] जनरेटिव चैट मॉडलों के विपरीत, निर्णय मॉडल गद्य के बजाय टाइप्ड संख्यात्मक स्कोर लौटाता है, जिससे सॉफ़्टवेयर पाइपलाइन प्रायिकताओं की तुलना निश्चित थ्रेशोल्ड से कर सकती हैं।[1][3]

इसके प्रमुख दस्तावेज़ीकृत उपयोग पाँच सुरक्षा जाँच कार्यों को कवर करते हैं: वेब पेजों या टूल आउटपुट पर प्रॉम्प्ट इंजेक्शन जाँच, नीति कथनों के विरुद्ध AI एजेंट सत्र ऑडिट, क्लाउड और पहचान ऑडिट लॉग, एंडपॉइंट प्रोसेस ट्री और शेल कमांड, तथा आने वाली फ़िशिंग जाँच।[1] पर्प्लेक्सिटी उन टीमों को सलाह देता है जो थ्रेशोल्ड-आधारित गेट तैनात कर रही हैं कि वे रोलिंग उपनाम `guardian-decider-latest` के बजाय `guardian-1-decider` को पिन करें, क्योंकि संस्करणों के बीच प्रायिकता वितरण बदल सकते हैं।[1] VentureBeat ने नोट किया कि 2026 के उत्तरार्ध में समीक्षित छह AI सुरक्षा रिलीज़ों में से गार्डियन ही एकमात्र ऐसा था जो सेल्फ-सर्व API के माध्यम से उपलब्ध था।[7]

## पर्प्लेक्सिटी गार्डियन 1 डिसाइडर API, मूल्य निर्धारण और तैनाती

गार्डियन 1 डिसाइडर `state` के रूप में स्ट्रिंग, JSON ऑब्जेक्ट या ऐरे स्वीकार करता है, जिनमें इमेज भी शामिल हैं, और इसकी **262,144-टोकन (256K)** संदर्भ विंडो है, जो state और एक प्रश्न दोनों को कवर करती है; इस सीमा से अधिक अनुरोध HTTP 400 के साथ विफल होते हैं।[1] समर्थित प्रश्न प्रारूप हैं `noul` (0 से 1 तक हाँ/नहीं प्रायिकता), `choice` (255 विकल्प तक) और `score` (10 क्रमित स्तर तक)।[1][3] यह `locate` स्पैन-एक्स्ट्रैक्शन प्रश्नों का समर्थन नहीं करता; अनुरोध किए जाने पर यह HTTP 400 के साथ `"Locate is not enabled for this model"` लौटाता है।[1][2] लाइव कॉल `mode: "web_grounding"` स्वीकार करते हैं, जबकि मानक Decision API क्विकस्टार्ट पैटर्न लागू होते हैं।[1][4]

होस्टेड मूल्य निर्धारण **प्रति 10 लाख इनपुट टोकन $0.02** है, आउटपुट निःशुल्क है और प्रति अनुरोध कोई शुल्क नहीं है; यह `pplx-decider-v1.3` के समान है।[1][8] लॉग बैकफ़िल या रात्रिकालीन सत्र ऑडिट जैसे अतुल्यकालिक कार्यों के लिए, Batch API 50,000 `/v1/decisions` अनुरोधों तक की JSONL फ़ाइलें स्वीकार करता है (प्रति पंक्ति 768,000 बाइट, इनलाइन इमेज को छोड़कर), जिनका लक्ष्य 24 घंटे में पूरा होना है; batch मोड में `mode` समर्थित नहीं है और दस्तावेज़ीकृत दर सीमा 10 अनुरोध प्रति सेकंड है।[1][2][5] इसके विपरीत, पर्प्लेक्सिटी का स्थानीय मेन्यू-बार टूल **Decider for Mac** गार्डियन 1 डिसाइडर के बजाय सामान्य-उद्देश्य 4B मॉडल `pplx-decider-flash-v1.2` को `http://127.0.0.1:8080/v1/decisions` पर चलाता है (और होस्टेड API पर `pplx-decider-flash-v1.2` को 28 दिसंबर 2026 को बंद करने की योजना है)।[2][6]

## पर्प्लेक्सिटी गार्डियन 1 डिसाइडर बेंचमार्क और स्क्रीनिंग लागत

पर्प्लेक्सिटी के 5,463 मामलों (जिनमें 2,342 नीति उल्लंघन हैं) के स्व-रिपोर्टेड मूल्यांकन में, गार्डियन 1 डिसाइडर ने **0.9229 AUPRC** (precision-recall वक्र के नीचे का क्षेत्र) प्राप्त किया, जो `pplx-decider-v1.3` (0.8736) और Jev 1.14 (0.8164) से आगे है।[8] पर्प्लेक्सिटी के ब्लॉग पोस्ट ने पूरे 5,463-मामलों के सेट को SecDetect कहा था, लेकिन एक कंपनी प्रवक्ता ने VentureBeat को बताया कि इसमें 4,463 आंतरिक SecDetect मामले और 1,000 BrowseSafe++ मामले शामिल हैं।[7] 1% झूठे सकारात्मक (false positive) दर की सीमा पर, गार्डियन ने 2,342 में से 806 उल्लंघन पकड़े (34.4%); 5% झूठे सकारात्मक दर पर, उसने 1,759 (75.1%) पकड़े।[7][8] पर्प्लेक्सिटी द्वारा चलाए गए 48 बाहरी सुरक्षा बेंचमार्क में परिणाम कहीं अधिक निकट थे: गार्डियन का औसत **0.8136 AUPRC** रहा, जबकि Claude Haiku 5.5 का 0.8120 और Decider v1.3 का 0.8063 था।[7][8]

पर्प्लेक्सिटी ने लगभग 11 अरब इनपुट टोकन और 10 नवंबर से 3 दिसंबर 2026 के बीच चले लगभग 460,000 ऑफ़लाइन अनुरोधों के आधार पर आंतरिक 30-दिन की स्क्रीनिंग लागत अनुमान भी प्रकाशित किए: Decider Flash v1.3 के लिए **$136**, गार्डियन 1 डिसाइडर और Decider v1.3 के लिए **$272**, Jev 1.14 के लिए **$572**, Claude Haiku 5.5 के लिए **$1,362**, और Claude Sonnet 5.5 के लिए **$27,235** (मानवीय समीक्षा और आगे की जाँच लागत को छोड़कर)।[8] पर्प्लेक्सिटी ने कहा कि 250,000 से अधिक एजेंट सत्रों की स्क्रीनिंग में लगभग $217 लगेंगे, और उसकी आंतरिक ट्रायेज़ ने 14,513 कॉल चिह्नित किए जिनसे 225 विलय किए गए detection-rule (पहचान नियम) अपडेट हुए, और उसके सबसे शोरगुल वाले नियम पर अलर्ट की मात्रा 90% घटी।[8]

## पर्प्लेक्सिटी गार्डियन 1 डिसाइडर की सीमाएँ और अपुष्ट बिंदु

स्वतंत्र समीक्षकों ने परीक्षण और तैनाती शासन में पारदर्शिता की कमियों को रेखांकित किया। VentureBeat ने रिपोर्ट किया कि यद्यपि एक पर्प्लेक्सिटी प्रवक्ता ने कहा कि लॉन्च से पहले बाहरी सलाहकारों, साझेदारों और सहयोगियों ने गार्डियन का परीक्षण किया, पर्प्लेक्सिटी ने किसी बाहरी पूर्व-रिलीज़ परीक्षक का नाम नहीं लिया, और उसके आंतरिक SecDetect बेंचमार्क की प्रकाशन तिथि की घोषणा नहीं हुई है।[7] TMC Insight ने यह भी चेताया कि कम अनुमान (inference) मूल्य में विश्लेषक ट्रायेज़ लागत शामिल नहीं है, और सुरक्षा नेताओं को सलाह दी कि उत्पादन लॉग को होस्टेड API पर भेजने से पहले संवेदनशील लॉग हैंडलिंग (जैसे टोकन, पासवर्ड और व्यक्तिगत डेटा) की समीक्षा करें।[8]

यहाँ समीक्षित दस्तावेज़ों और समाचार स्रोतों में 21 दिसंबर 2026 तक, अंतर्निहित बेस-मॉडल आर्किटेक्चर, पैरामीटर संख्या, प्रशिक्षण-डेटा की संरचना, और पर्प्लेक्सिटी के बेंचमार्क स्कोर के स्वतंत्र तृतीय-पक्ष पुनरुत्पादन का खुलासा नहीं किया गया है।[1][7][8]

## अक्सर पूछे जाने वाले प्रश्न

### पर्प्लेक्सिटी गार्डियन 1 डिसाइडर क्या है?

यह पर्प्लेक्सिटी के Decisions API (POST /v1/decisions) के माध्यम से दिया जाने वाला एक साइबर सुरक्षा निर्णय मॉडल है, जो लॉग, AI एजेंट सत्रों या अविश्वसनीय सामग्री का सादे अंग्रेज़ी में लिखे हाँ/नहीं, choice, या स्कोरिंग प्रश्नों के आधार पर मूल्यांकन करता है और जनरेट किया गया टेक्स्ट नहीं, बल्कि प्रायिकताएँ लौटाता है। [1][3]

### गार्डियन 1 डिसाइडर की लागत कितनी है और इसकी संदर्भ सीमा क्या है?

इसकी कीमत प्रति 10 लाख इनपुट टोकन $0.02 है, आउटपुट निःशुल्क है और प्रति अनुरोध कोई शुल्क नहीं है। इसकी संदर्भ विंडो 262,144 टोकन (256K) है, जिसमें state इनपुट और एक प्रश्न दोनों शामिल हैं। [1]

### क्या गार्डियन 1 डिसाइडर locate प्रश्नों का समर्थन करता है या Decider for Mac में चलता है?

दोनों का उत्तर नहीं है। गार्डियन 1 डिसाइडर locate स्पैन-एक्स्ट्रैक्शन प्रश्नों के लिए HTTP 400 लौटाता है, और Decider for Mac गार्डियन 1 डिसाइडर के बजाय अलग 4B मॉडल pplx-decider-flash-v1.2 स्थानीय रूप से चलाता है। [1][6]

### गार्डियन 1 डिसाइडर ने बेंचमार्क पर कैसा प्रदर्शन किया?

पर्प्लेक्सिटी के स्वयं-किए गए मूल्यांकनों में इसने 5,463 मामलों के सेट पर 0.9229 AUPRC (VentureBeat द्वारा उद्धृत एक प्रवक्ता के अनुसार 4,463 SecDetect और 1,000 BrowseSafe++ मामले) और 48 बाहरी बेंचमार्क में 0.8136 औसत AUPRC प्राप्त किया, जो Claude Haiku 5.5 के 0.8120 के लगभग बराबर है। [7][8]

### क्या गार्डियन 1 डिसाइडर के मूल्यांकनों की स्वतंत्र पुष्टि हुई है?

नहीं। VentureBeat ने 18 दिसंबर 2026 तक किसी बाहरी पूर्व-रिलीज़ परीक्षक या तृतीय-पक्ष पुनरुत्पादन का नाम नहीं बताया, और SecDetect की सार्वजनिक रिलीज़ की कोई घोषित तिथि नहीं है। [7]

## उद्धृत करने योग्य वाक्य

- पर्प्लेक्सिटी के API चेंजलॉग में 15 दिसंबर 2026 से guardian-1-decider का समर्थन जोड़ा गया, जबकि VentureBeat और TMC Insight ने इसकी सार्वजनिक घोषणा 16 दिसंबर 2026 को होने की रिपोर्ट दी। [2][7][8]
- गार्डियन 1 डिसाइडर की कीमत प्रति 10 लाख इनपुट टोकन $0.02 है, आउटपुट निःशुल्क है, और इसकी संदर्भ विंडो 262,144 टोकन है। [1]
- गार्डियन 1 डिसाइडर noul, choice (255 विकल्प तक) और score (10 स्तर तक) प्रश्नों का उत्तर देता है, और locate प्रश्नों को HTTP 400 के साथ अस्वीकार करता है। [1][2]
- पर्प्लेक्सिटी के 5,463-मामलों के मूल्यांकन (2,342 उल्लंघन) में, गार्डियन 1 डिसाइडर ने 0.9229 AUPRC प्राप्त किया, 1% FPR पर 34.4% और 5% FPR पर 75.1% उल्लंघन पकड़े। [7][8]
- पर्प्लेक्सिटी द्वारा चलाए गए 48 बाहरी सुरक्षा बेंचमार्क में, गार्डियन 1 डिसाइडर का औसत 0.8136 AUPRC रहा, जबकि Claude Haiku 5.5 का 0.8120 था। [7][8]
- पर्प्लेक्सिटी ने गार्डियन 1 डिसाइडर के लिए किसी बाहरी पूर्व-रिलीज़ परीक्षक का नाम नहीं लिया, और SecDetect की प्रकाशन तिथि की कोई घोषणा नहीं हुई है। [7]

## समयरेखा

- 2026-11-10: पर्प्लेक्सिटी की लागत अनुमानों के लिए उपयोग की गई आंतरिक ऑफ़लाइन स्क्रीनिंग कार्यभार विंडो की शुरुआत (3 दिसंबर तक)। [8]
- 2026-12-15: पर्प्लेक्सिटी API चेंजलॉग Decisions API पर guardian-1-decider की उपलब्धता सूचीबद्ध करता है। [2]
- 2026-12-16: VentureBeat और TMC Insight पर्प्लेक्सिटी की गार्डियन 1 डिसाइडर की सार्वजनिक घोषणा की रिपोर्ट करते हैं। [7][8]
- 2026-12-18: VentureBeat छह AI सुरक्षा मॉडलों का तुलनात्मक ऑडिट प्रकाशित करता है, जिसमें गार्डियन के सेल्फ-सर्व API और अनाम परीक्षकों का उल्लेख है। [7]
- 2026-12-28: होस्टेड pplx-decider-flash-v1.2 के लिए निर्धारित बंद होने की तिथि (गार्डियन 1 डिसाइडर से असंबद्ध)। [2]

## स्रोत

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (जांचा गया 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. प्रकाशित 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (जांचा गया 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (जांचा गया 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (जांचा गया 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (जांचा गया 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (जांचा गया 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. प्रकाशित 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (जांचा गया 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. प्रकाशित 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (जांचा गया 2026-12-21; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "पर्प्लेक्सिटी गार्डियन 1 डिसाइडर (Perplexity Guardian 1 Decider)." संस्करण 3c00ff60, 2026-12-21. https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider)
