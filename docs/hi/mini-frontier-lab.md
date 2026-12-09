---
title: "Mini-Frontier-Lab"
subtitle: "स्वायत्त भाषा मॉडल अनुसंधान और प्रशिक्षण में AI एजेंटों की क्षमता का आकलन करने वाला शोध बेंचमार्क"
canonical_url: https://mimirwiki.com/hi/wiki/mini-frontier-lab
language: hi
page_class: entity
revision_sha256: 0def2e90e005334a1fadc8ad092eaffdbf85dcb450f6e97ce0a7141b9bfd17cc
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/hi/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/hi/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/hi/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/hi/wiki/mini-frontier-lab](https://mimirwiki.com/hi/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Mini-Frontier-Lab (MFL) दिसंबर 2026 में Meta और उसके विश्वविद्यालय सहयोगियों द्वारा जारी एक बेंचमार्क है। यह एक 8-GPU नोड पर 29 मुक्त-प्रकृति वाले LLM शोध कार्यों और कार्य-शृंखलाओं में AI एजेंटों का मूल्यांकन करता है। इनमें पाँच कार्यों की एक पूर्ण-चक्र शृंखला है, जिसमें यादृच्छिक प्रारंभिक भारों से एक चैट मॉडल प्रशिक्षित किया जाता है। परीक्षण किए गए आठ अग्रणी मॉडलों में मानव विशेषज्ञों के Frontier मानक तक पहुँचने की सबसे ऊँची pass@1 दर 3.4% थी।

Mini-Frontier-Lab (MFL) एक ओपन-सोर्स शोध बेंचमार्क है। Meta FAIR, Meta TBD, स्टैनफोर्ड विश्वविद्यालय, यूसी बर्कले, प्रिंसटन विश्वविद्यालय और वॉशिंगटन विश्वविद्यालय के शोधकर्ताओं ने इसे दिसंबर 2026 में जारी किया। इसका उद्देश्य यह आकलन करना है कि AI एजेंट बड़े भाषा मॉडल (LLM) के अनुसंधान और प्रशिक्षण को स्वचालित कर सकते हैं या नहीं। इसमें एक 8-GPU नोड पर चलने वाले 29 दीर्घकालिक कार्य और कई कार्यों को क्रम से जोड़ने वाले मूल्यांकन शामिल हैं।

**अन्य नाम:** MFL

## मुख्य तथ्य

- **अलग-अलग कार्य:** 29 मुक्त-प्रकृति वाले LLM शोध कार्य [1]
- **पूर्ण-चक्र शृंखला:** क्रम से जुड़े 5 कार्य (54 एजेंट-घंटे, 8 H200 GPU) [1]
- **सर्वोच्च pass@1 दर:** 3.4% (Fable 5.2, 58 में से 2 परीक्षण) (स्थिति 2026-12-07) [1]
- **सॉफ़्टवेयर लाइसेंस:** MIT लाइसेंस [3]

## बुनियादी जानकारी

- **पूरा नाम:** Mini-Frontier-Lab (MFL) [1]
- **जारी होने की तारीख:** दिसंबर 2026 [1]
- **लेखकों के संस्थान:** Meta FAIR, Meta TBD, स्टैनफोर्ड विश्वविद्यालय, यूसी बर्कले, प्रिंसटन विश्वविद्यालय, वॉशिंगटन विश्वविद्यालय (UW) [1]
- **कार्यों की संख्या:** 29 अलग-अलग कार्य और क्रमबद्ध कार्य-समूह [1]
- **कंप्यूटिंग परिवेश:** एक 8-GPU नोड (H100 या H200), 3 से 14 घंटे, ऑफ़लाइन [1]
- **पैकेज संस्करण:** 0.2.0 (Python >=3.12, Harbor) (स्थिति 2026-12-07) [6]
- **लाइसेंस:** MIT लाइसेंस [3]
- **रिपॉज़िटरी:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Mini-Frontier-Lab का उद्देश्य और पुनरावर्ती आत्म-सुधार का दायरा

Mini-Frontier-Lab (MFL) को दिसंबर 2026 की एक तकनीकी रिपोर्ट में पेश किया गया। रिपोर्ट का नेतृत्व Jiacheng Zhu ने किया और इसमें Meta FAIR, Meta TBD, स्टैनफोर्ड विश्वविद्यालय, यूसी बर्कले, प्रिंसटन विश्वविद्यालय और वॉशिंगटन विश्वविद्यालय के सहयोगी शामिल थे।[1] यह बेंचमार्क छोटे, सरलीकृत प्रयोगों के बजाय यह जाँचता है कि स्वायत्त AI एजेंट अग्रणी भाषा मॉडलों पर शोध की वास्तविक कार्यप्रक्रियाएँ पूरी कर सकते हैं या नहीं। इस तरह यह पुनरावर्ती आत्म-सुधार (recursive self-improvement, RSI) की क्षमता मापता है।[1]

बेंचमार्क का कोड और मूल्यांकन ढाँचा GitHub पर MIT लाइसेंस के तहत `mini-frontier-lab` के संस्करण 0.2.0 के रूप में उपलब्ध हैं। इसके लिए Python 3.12 या बाद का संस्करण आवश्यक है। यह परीक्षण चलाने और उनके स्कोर निकालने के लिए Harbor के साथ काम करता है।[2][3][6]

## Mini-Frontier-Lab के 29 अलग-अलग कार्य और Frontier मानक

Mini-Frontier-Lab की सार्वजनिक `tasks` डायरेक्टरी में 29 दीर्घकालिक, मुक्त-प्रकृति वाले कार्य हैं। ये LLM प्रशिक्षण की पाँच विधियों (पूर्व-प्रशिक्षण, मध्यवर्ती प्रशिक्षण, पर्यवेक्षित फ़ाइन-ट्यूनिंग, सुदृढीकरण अधिगम और संरेखण) तथा काम की चार श्रेणियों (मॉडल, डेटा, सिस्टम और इन्फ़रेंस) में फैले हैं।[1][4] हर कार्य एक 8-GPU नोड (H100 या H200) पर ऑफ़लाइन चलता है और 3 से 14 घंटे लेता है। एजेंटों को कोड लिखना, डेटा तैयार करना या संसाधित करना, प्रशिक्षण शुरू करना, उसकी निगरानी करना और चेकपॉइंट का मूल्यांकन करना होता है।[1]

हर अलग कार्य के लिए मानव विशेषज्ञों के प्रदर्शन पर आधारित एक सीमा तय है, जिसे Frontier मानक कहा जाता है। इसे दोबारा चलाकर जाँची जा सकने वाली एक सत्यापित संदर्भ प्रक्रिया दिखाती है कि लक्ष्य हासिल किया जा सकता है।[1] एजेंटों का आकलन दो मापों से किया जाता है। Frontier दर (pass@1) उन एकल परीक्षणों का अनुपात है जो Frontier मानक तक पहुँचते हैं। औसत Frontier स्कोर मापता है कि एजेंट आधार-स्तर से उस मानक की ओर कितनी प्रगति करते हैं।[1]

## Mini-Frontier-Lab में क्रम से जुड़े कार्य-परिवेशों का मूल्यांकन

शुरू से अंत तक के अनुसंधान और विकास चक्र को दर्शाने के लिए Mini-Frontier-Lab क्रम से जुड़े कार्य-परिवेशों का मूल्यांकन पेश करता है। ये मूल्यांकन उसकी `chains` डायरेक्टरी में प्रकाशित हैं। इनमें एक कार्य में एजेंट से प्राप्त आउटपुट अगले कार्य का प्रारंभिक इनपुट बनता है।[1][5] पूर्ण-चक्र शृंखला में एजेंट 29 में से पाँच कार्य क्रम से करता है। ये हैं पूर्व-प्रशिक्षण, मध्यवर्ती प्रशिक्षण, SFT, RL और RLHF। एक नोड पर 8 H200 GPU का उपयोग करते हुए एजेंट 54 एजेंट-घंटों में यादृच्छिक प्रारंभिक भारों से एक भाषा मॉडल प्रशिक्षित करता है।[1]

पूर्ण-चक्र के चेकपॉइंट का मूल्यांकन mini-AA सूचकांक से किया जाता है। यह सूचकांक अलग रखे गए छह परीक्षणों पर आधारित है: GSM8K, IFEval (सख्त मानदंड), HumanEval pass@1, SmolLM2-360M-Instruct के मुकाबले चैट में जीत की दर, TB-Lite टर्मिनल कार्य और अलग रखे गए पाठ पर प्रति बाइट बिटों की संख्या।[1] एक अलग मेटा-कार्य में 8 H100 GPU पर मॉडल बनाने के एक 5 घंटे के सत्र को प्रशिक्षण के बाद समानांतर चलने वाले चार क्षेत्रों (बैंकिंग, स्वचालन, टर्मिनल और SWE) से जोड़ा जाता है।[1]

## Mini-Frontier-Lab के शुरुआती मूल्यांकन परिणाम और सीमाएँ

दिसंबर 2026 की तकनीकी रिपोर्ट में लेखकों ने Mini-Frontier-Lab पर आठ अग्रणी मॉडलों का मूल्यांकन किया: Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash और Grok 4.7।[1] मानव विशेषज्ञों के Frontier मानक तक पहुँचने वाले परीक्षण कम थे। Fable 5.2 की Frontier दर (pass@1) सबसे अधिक, 3.4% (58 में से 2 परीक्षण), रही। gpt-6-2-astra, Opus 5.5 और GPT-6.1 Sol की दर 1.7% रही, जबकि बाकी चार मॉडलों की दर 0.0% रही।[1]

सबसे सक्षम एजेंटों ने भी औसतन कार्यों के आधार-स्तर और Frontier मानक के बीच की आधी से कम दूरी तय की। वे अक्सर अपने शुरुआती तरीके के भीतर ही बार-बार बदलाव करते रहे।[1] लेखकों ने बताया कि होस्ट हार्डवेयर की श्रेणियों में अंतर से अलग-अलग मशीनों पर स्कोर बदल सकते हैं। उन्होंने निष्कर्ष निकाला कि मौजूदा AI एजेंटों की क्षमताओं और पूर्ण पुनरावर्ती आत्म-सुधार के बीच अब भी बड़ा अंतर है।[1]

## अक्सर पूछे जाने वाले प्रश्न

### Mini-Frontier-Lab के अलग-अलग कार्य उसके पूर्ण-चक्र मूल्यांकन से कैसे भिन्न हैं?

अलग-अलग कार्यों में एजेंट को एक स्वतंत्र शोध समस्या दी जाती है और उसके प्रदर्शन की तुलना मानव विशेषज्ञों के Frontier मानक से की जाती है। हर कार्य 8 GPU पर 3 से 14 घंटे चलता है। पूर्ण-चक्र मूल्यांकन में पाँच कार्य (पूर्व-प्रशिक्षण, मध्यवर्ती प्रशिक्षण, SFT, RL और RLHF) 54 एजेंट-घंटों में क्रम से किए जाते हैं। हर चरण का चेकपॉइंट अगले चरण का इनपुट बनता है। इस तरह भाषा मॉडल यादृच्छिक प्रारंभिक भारों से प्रशिक्षित होता है। [1]

### रिपोर्ट में एक प्रयास में सफलता की सबसे ऊँची दर कितनी थी?

लेखकों ने आठ अग्रणी मॉडलों का मूल्यांकन किया। इनमें Fable 5.2 की Frontier दर (pass@1) सबसे अधिक, 3.4%, रही। यह मॉडल 58 में से 2 परीक्षणों में Frontier मानक तक पहुँचा। [1]

### Mini-Frontier-Lab किस हार्डवेयर और सॉफ़्टवेयर परिवेश का उपयोग करता है?

कार्य एक 8-GPU नोड (H100 या H200) पर ऑफ़लाइन चलते हैं। ओपन-सोर्स रिपॉज़िटरी MIT लाइसेंस के तहत उपलब्ध है। इसके लिए Python 3.12 या बाद का संस्करण चाहिए। मूल्यांकन चलाने और स्कोर निकालने के लिए Harbor का उपयोग होता है। [1][3][6]

### पूर्ण-चक्र शृंखला में अंतिम मॉडल को स्कोर कैसे दिया जाता है?

अंतिम चेकपॉइंट का मूल्यांकन mini-AA सूचकांक से होता है। इसमें अलग रखे गए छह परीक्षणों के माप शामिल हैं: GSM8K, सख्त मानदंड वाला IFEval, HumanEval pass@1, SmolLM2-360M-Instruct के मुकाबले चैट में जीत की दर, TB-Lite टर्मिनल कार्य और अलग रखे गए पाठ पर प्रति बाइट बिटों की संख्या। [1]

## उद्धृत करने योग्य वाक्य

- Mini-Frontier-Lab में 29 दीर्घकालिक, मुक्त-प्रकृति वाले LLM शोध कार्य हैं। हर कार्य एक 8-GPU नोड पर 3 से 14 घंटे तक ऑफ़लाइन चलता है। [1][4]
- Mini-Frontier-Lab की पूर्ण-चक्र शृंखला में पाँच कार्य (पूर्व-प्रशिक्षण, मध्यवर्ती प्रशिक्षण, SFT, RL और RLHF) क्रम से जुड़े हैं। इसमें 8 H200 GPU पर 54 एजेंट-घंटों में यादृच्छिक प्रारंभिक भारों से एक LLM प्रशिक्षित किया जाता है। [1][5]
- दिसंबर 2026 की रिपोर्ट में परीक्षण किए गए आठ अग्रणी मॉडलों में मानव विशेषज्ञों के Frontier मानक तक पहुँचने की सबसे ऊँची pass@1 दर Fable 5.2 की थी। यह दर 3.4% (58 में से 2 परीक्षण) थी। [1]
- Mini-Frontier-Lab की आधिकारिक रिपॉज़िटरी MIT लाइसेंस के तहत जारी की गई है। पैकेज का संस्करण 0.2.0 है और यह Python 3.12 या बाद के संस्करण के साथ Harbor का उपयोग करता है। [2][3][6]

## समयरेखा

- 2026-12: Meta FAIR, Meta TBD और विश्वविद्यालयों के शोधकर्ताओं ने Mini-Frontier-Lab की तकनीकी रिपोर्ट और MIT लाइसेंस वाली GitHub रिपॉज़िटरी (संस्करण 0.2.0) जारी की। [1][2][3][6]

## स्रोत

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. प्रकाशित 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (जांचा गया 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). प्रकाशित 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (जांचा गया 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). प्रकाशित 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (जांचा गया 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). प्रकाशित 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (जांचा गया 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). प्रकाशित 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (जांचा गया 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). प्रकाशित 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (जांचा गया 2026-12-07; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Mini-Frontier-Lab." संस्करण 0def2e90, 2026-12-07. https://mimirwiki.com/hi/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/hi/wiki/mini-frontier-lab](https://mimirwiki.com/hi/wiki/mini-frontier-lab)
