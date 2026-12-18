---
title: "EmbeddingGemma for Biomedicine"
subtitle: "स्थानीय चिकित्सा खोज, वर्गीकरण और RAG के लिए Google का ओपन-वेट मल्टीмодаल बायोमेडिकल एम्बेडिंग मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
language: hi
page_class: entity
revision_sha256: 2a06449cf8dc8deced630708bdea7089d63a4f5111f80ac95a9e292f2795072a
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/hi/wiki/embeddinggemma-biomed](https://mimirwiki.com/hi/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> EmbeddingGemma 2 (Gemma 4 पर आधारित) पर निर्मित, 740M पैरामीटर वाला एकीकृत चेकपॉइंट डेवलपर्स को केवल-पाठ के लिए 270M सक्रिय पैरामीटर (~550 MB मेमोरी) या पाठ और दृष्टि के लिए 440M (bfloat16 में ~880 MB) लोड करने की अनुमति देता है, जो 8,192-टोकन संदर्भ विंडो, 512 या 256 आयामों के लिए Matryoshka ट्रंकनेशन और LiteRT-LM के साथ ऑन-डिवाइस निष्पादन का समर्थन करता है। Google विशेषज्ञ बेसलाइन के खिलाफ 33 प्राथमिक बायोमेडिकल कार्यों में से 32 पर जीत की रिपोर्ट करता है, साथ ही यह नोट करता है कि वजन HAI-DEF उपयोग की शर्तों के अंतर्गत आते हैं और किसी भी नैदानिक उत्पाद के उपयोग से पहले कार्य-विशिष्ट सत्यापन की आवश्यकता होती है। स्वतंत्र अस्पताल पुनरुत्पादन की पुष्टि अभी बाकी है।

EmbeddingGemma for Biomedicine Google द्वारा 17 दिसंबर 2026 को हेल्थ एआई डेवलपर फाउंडेशन्स (HAI-DEF) के तहत जारी किया गया एक कॉम्पैक्ट, ओपन-वेट मल्टीमॉडल एम्बेडिंग मॉडल है जो चिकित्सा छवियों, नैदानिक पाठ और एकल-कोशिका जीन अभिव्यक्ति प्रोफाइल को एक साझा 768-आयामी वेक्टर स्पेस में मैप करता है।

**अन्य नाम:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## मुख्य तथ्य

- **डेवलपर:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **जारी करने की तिथि:** 17 दिसंबर 2026 [1]
- **आर्किटेक्चर और आकार:** EmbeddingGemma 2 / Gemma 4 बेस; 740M एकीकृत (270M पाठ, 440M पाठ+दृष्टि) [2]
- **आउटपुट और संदर्भ:** 768d वेक्टर (MRL के माध्यम से 512d/256d तक ट्रंकेबल); 8,192-टोकन संदर्भ [2]
- **उपयोग की शर्तें:** Health AI Developer Foundations (HAI-DEF) उपयोग की शर्तें [6]

## बुनियादी जानकारी

- **डेवलपर:** Google Health / Google [1]
- **जारी करने की तिथि:** 17 दिसंबर 2026 [1]
- **बेस आर्किटेक्चर:** EmbeddingGemma 2 (Gemma 4 पर निर्मित) [2]
- **मोडेलिटीज:** चिकित्सा छवियां (2D/मल्टी-व्यू), नैदानिक पाठ, एकल-कोशिका जीन अभिव्यक्ति [2]
- **वेक्टर आयाम:** 768d (512d या 256d तक MRL ट्रंकेशन) [2]
- **ऑन-डिवाइस समर्थन:** LiteRT-LM बंडल (270M, 440M, 740M) [3]

## अवलोकन और मल्टीमॉडल दायरा

17 दिसंबर 2026 को, Google ने अपने हेल्थ एआई डेवलपर फाउंडेशन्स (HAI-DEF) सूट के हिस्से के रूप में EmbeddingGemma for Biomedicine जारी किया[1][2]। सीधे गद्य उत्तर उत्पन्न करने के बजाय, मॉडल संख्यात्मक एम्बेडिंग आउटपुट करता है ताकि डेवलपर्स बाहरी सर्वर पर रोगी रिकॉर्ड प्रसारित किए बिना विषम स्वास्थ्य देखभाल डेटा में स्थानीय, निजी खोज, वर्गीकरण और पुनर्प्राप्ति-संवर्धित पीढ़ी (RAG) वर्कफ़्लो का निर्माण कर सकें[2]। यह 2D और मल्टी-व्यू चिकित्सा छवियों (रेडियोलॉजी, मैमोग्राफी, त्वचाविज्ञान, नेत्र विज्ञान, हिस्टोपैथोलॉजी), नैदानिक पाठ (इलेक्ट्रॉनिक स्वास्थ्य रिकॉर्ड, नोट्स, दिशानिर्देश, बायोमेडिकल साहित्य), और अनुक्रमित एकल-कोशिका जीन अभिव्यक्ति प्रोफाइल को एक एकल 768-आयामी वेक्टर स्पेस में प्रोजेक्ट करता है[2]

## मॉड्यूलर डिज़ाइन, संदर्भ विंडो और ऑन-डिवाइस निष्पादन

EmbeddingGemma 2 (जो Gemma 4 का उपयोग करता है) पर निर्मित, 740M पैरामीटर वाला एकीकृत चेकपॉइंट मॉड्यूलर है: डेवलपर्स केवल-पाठ वर्कलोड के लिए 270M सक्रिय पैरामीटर (bfloat16 में लगभग 550 MB सक्रिय मेमोरी) या पाठ और दृष्टि के लिए 440M सक्रिय पैरामीटर (bfloat16 में लगभग 880 MB) लोड कर सकते हैं, जिसमें सभी वेरिएंट एक ही वेक्टर स्पेस में प्रोजेक्ट होते हैं[2]। मॉडल 8,192-टोकन संदर्भ विंडो का समर्थन करता है जो एक पास में पूर्ण रेडियोलॉजी रिपोर्ट, बहु-संसाधन FHIR रोगी सारांश, या चार-दृश्य स्क्रीनिंग मैमोग्राम को एनकोड करने में सक्षम है, और छोटे वेक्टर इंडेक्स के लिए 768 से 512 या 256 आयामों तक Matryoshka Representation Learning (MRL) ट्रंकेशन का समर्थन करता है[2]। Google Google Cloud Model Garden, Hugging Face, Kaggle, Google-Health GitHub रिपॉजिटरी और Google AI Edge में प्रलेखित LiteRT-LM ऑन-डिवाइस बंडल के माध्यम से वजन वितरित करता है[3][4][5]

## डेवलपर मूल्यांकन और उपयोग की शर्तें

अपने डेवलपर दस्तावेज़ीकरण में, Google रिपोर्ट करता है कि EmbeddingGemma for Biomedicine 33 प्राथमिक बायोमेडिकल कार्यों में से 32 पर विशेषज्ञ बेसलाइन से बेहतर प्रदर्शन करता है, जिसमें MedSigLIP के खिलाफ 27 इमेजिंग और नैदानिक पाठ बेंचमार्क में से 26 और scFoundation के खिलाफ सभी 6 मानव एकल-коशिका रैखिक-जांच बेंचमार्क शामिल हैं[2]। मल्टी-व्यू मैमोग्राम संलयन ने VinDr-Mammo पर शून्य-शॉट BI-RADS AUROC को 63.91 ( एकल दृश्य) से बढ़ाकर 75.29 (चार दृश्य) कर दिया, और मॉडल को MedGemma 2 26B A4B के साथ जोड़ने से सभी 10 नैदानिक और मल्टीमॉडल RAG बेंचमार्क में प्रदर्शन में सुधार हुआ[2]। मॉडल के वजन Health AI Developer Foundations उपयोग की शर्तों द्वारा शासित होते हैं, और Google का मॉडल कार्ड यह नोट करता है कि रिपोर्ट किए गए स्कोर विशिष्ट मूल्यांकन बेंचमार्क को दर्शाते हैं और डाउनस्ट्रीम अनुप्रयोगों को समर्पित कार्य-विशिष्ट सत्यापन की आवश्यकता होती है[3][6]

## पुष्टि न किए गए नैदानिक प्रदर्शन और सीमाएं

18 दिसंबर 2026 तक, खोज और वर्गीकरण के लिए स्वतंत्र अस्पताल-पर्यावरण पुनरुत्पादन, विभिन्न नैदानिक आईटी वातावरणों में वास्तविक दुनिया की परिचालन गणना लागत, और EmbeddingGemma for Biomedicine पर निर्मित किसी भी वाणिज्यिक अंतिम-उपयोगकर्ता उत्पाद की विनियामक स्वीकृति की पुष्टि नहीं हुई है[2][3][6]

## अक्सर पूछे जाने वाले प्रश्न

### EmbeddingGemma for Biomedicine क्या आउटपुट करता है?

यह मुक्त-रूप नैदानिक पाठ उत्पन्न करने के बजाय समानता खोज, वर्गीकरण और RAG पुनर्प्राप्ति के लिए 768-आयामी संख्यात्मक वैक्टर (Matryoshka प्रतिनिधित्व शिक्षण के माध्यम से 512 या 256 आयामों तक ट्रंकेबल) आउटपुट करता है। [2]

### यह कौन से बायोमेडिकल डेटा प्रकारों को एक साथ एम्बेड कर सकता है?

यह 2D और मल्टी-व्यू चिकित्सा छवियों (रेडियोलॉजी, मैमोग्राफी, त्वचाविज्ञान, नेत्र विज्ञान, हिस्टोपैथोलॉजी), नैदानिक पाठ (EHRs, नोट्स, दिशानिर्देश, साहित्य), और अनुक्रमित एकल-कोशिका जीन अभिव्यक्ति प्रोफाइल को एक साझा वेक्टर स्पेस में एन्कोड करता है। [2]

### क्या EmbeddingGemma for Biomedicine स्थानीय रूप से या ऑन-डिवाइस चल सकता है?

हाँ। यह bfloat16 में लगभग 550 MB (270M केवल-पाठ) या 880 MB (440M पाठ और दृष्टि) का उपयोग करता है और स्थानीय अस्पताल या एज वर्कफ़्लो के लिए LiteRT-LM ऑन-डिवाइस बंडल के साथ वितरित किया जाता है। [2][3][4]

### मॉडल के वजन को कौन सा लाइसेंस या शर्तें नियंत्रित करती हैं?

EmbeddingGemma for Biomedicine वजन का उपयोग Google के Health AI Developer Foundations (HAI-DEF) उपयोग की शर्तों द्वारा नियंत्रित किया जाता है, और डाउनस्ट्रीम चिकित्सा उत्पादों के लिए स्वतंत्र कार्य-विशिष्ट सत्यापन की आवश्यकता होती है। [3][6]

## उद्धृत करने योग्य वाक्य

- Google ने चिकित्सा छवियों, नैदानिक पाठ और एकल-коशिका प्रोफाइल को साझा 768-आयामी वेक्टर स्पेस में मैप करने के लिए 17 दिसंबर 2026 को HAI-DEF के तहत EmbeddingGemma for Biomedicine जारी किया। [1][2]
- मॉड्यूलर 740M पैरामीटर चेकपॉइंट पाठ के लिए 270M सक्रिय पैरामीटर (~550 MB) या पाठ और दृष्टि के लिए 440M (bfloat16 में ~880 MB) लोड करने की अनुमति देता है, जिसमें 8,192-टोकन संदर्भ विंडो और 512 या 256 आयामों के लिए MRL ट्रंकेशन होता है। [2]
- Google विशेषज्ञ बेसलाइन पर 33 प्राथमिक बायोमेडिकल कार्यों में से 32 पर जीत की रिपोर्ट करता है (MedSigLIP के खिलाफ 27 में से 26 और scFoundation के खिलाफ 6 में से 6 सहित) और MedGemma 2 26B A4B के साथ 10 RAG बेंचमार्क में सुधार की रिपोर्ट करता है। [2]
- वजन Model Garden, Hugging Face, Kaggle, GitHub और LiteRT-LM के माध्यम से HAI-DEF उपयोग की शर्तों के तहत वितरित किए जाते हैं, जिसमें नैदानिक तैनाती से पहले कार्य-विशिष्ट सत्यापन की आवश्यकता होती है। [3][4][5][6]

## समयरेखा

- 2024-11-15: Google अपने खुले स्वास्थ्य एआई मॉडल वजन को नियंत्रित करने वाले Health AI Developer Foundations (HAI-DEF) उपयोग की शर्तों को अपडेट करता है। [6]
- 2026-12-17: Google EmbeddingGemma for Biomedicine की घोषणा करता है और डेवलपर दस्तावेज़ीकरण, मॉडल कार्ड और खुले वजन प्रकाशित करता है। [1][2][3]
- 2026-12-18: Google AI Edge EmbeddingGemma for Biomedicine के लिए LiteRT-LM ऑन-डिवाइस तैनाती दस्तावेज़ीकरण को 업데이트 करता है। [4]

## स्रोत

1. EmbeddingGemma for Biomedicine Official Announcement. Google. प्रकाशित 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (जांचा गया 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. प्रकाशित 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (जांचा गया 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. प्रकाशित 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (जांचा गया 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. प्रकाशित 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (जांचा गया 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (जांचा गया 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. प्रकाशित 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (जांचा गया 2026-12-18; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "EmbeddingGemma for Biomedicine." संस्करण 2a06449c, 2026-12-18. https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/hi/wiki/embeddinggemma-biomed](https://mimirwiki.com/hi/wiki/embeddinggemma-biomed)
