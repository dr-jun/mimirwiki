---
title: "MedGemma 2"
subtitle: "दिसंबर 2026 में Google द्वारा जारी स्वास्थ्य एआई के लिए खुले वज़न वाले बहुमाध्यमी आधार मॉडलों का परिवार"
canonical_url: https://mimirwiki.com/hi/wiki/medgemma-2
language: hi
page_class: entity
revision_sha256: d9f6ab9c3db89a2c7d6ff542fe29deb01f96b431488e52b80ac5c5f3fe992852
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/medgemma-2.md
  txt: https://mimirwiki.com/hi/wiki/medgemma-2.txt
  json: https://mimirwiki.com/hi/wiki/medgemma-2.json
  jsonld: https://mimirwiki.com/hi/wiki/medgemma-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/medgemma-2
  ko: https://mimirwiki.com/ko/wiki/medgemma-2
  ja: https://mimirwiki.com/ja/wiki/medgemma-2
  zh: https://mimirwiki.com/zh/wiki/medgemma-2
  es: https://mimirwiki.com/es/wiki/medgemma-2
  de: https://mimirwiki.com/de/wiki/medgemma-2
  fr: https://mimirwiki.com/fr/wiki/medgemma-2
  pt: https://mimirwiki.com/pt/wiki/medgemma-2
  ru: https://mimirwiki.com/ru/wiki/medgemma-2
  it: https://mimirwiki.com/it/wiki/medgemma-2
  ar: https://mimirwiki.com/ar/wiki/medgemma-2
---

> Canonical page: [https://mimirwiki.com/hi/wiki/medgemma-2](https://mimirwiki.com/hi/wiki/medgemma-2)

# MedGemma 2

> MedGemma 2 स्वास्थ्य सेवा के एआई डेवलपरों के लिए Google का खुले वज़न वाला बहुमाध्यमी आधार मॉडल परिवार है। इसे 3 दिसंबर 2026 को Gemma 4 आर्किटेक्चर पर जारी किया गया। इसमें चिकित्सा टूल को सीधे कॉल करने और उत्तरों को संदर्भ से जोड़ने (ग्राउंडिंग) की अंतर्निहित क्षमताएँ हैं। इसके दो संस्करण हैं। सर्वर के लिए 26B Mixture-of-Experts मॉडल प्रति टोकन 4 अरब पैरामीटर सक्रिय करता है। हल्का E4B मॉडल LiteRT-LM के ज़रिए लगभग 4 से 5 GB RAM में डिवाइस पर ऑफ़लाइन चल सकता है। Google के अनुसार, यह डेवलपरों के लिए शुरुआती आधार है। इसे स्वतंत्र नैदानिक टूल के रूप में उपयोग के लिए जारी नहीं किया गया है और हर लक्षित कार्य के लिए फ़ाइन-ट्यूनिंग और सत्यापन आवश्यक हैं।

MedGemma 2, Gemma 4 आर्किटेक्चर पर बने खुले वज़न वाले बहुमाध्यमी आधार मॉडलों का परिवार है, जो बाहरी टूल का इस्तेमाल कर सकते हैं। Google ने इसे 3 दिसंबर 2026 को Health AI Developer Foundations (HAI-DEF) कार्यक्रम के तहत स्वास्थ्य सेवा के लिए एआई अनुप्रयोग बनाने वाले डेवलपरों की सहायता के लिए जारी किया।

**अन्य नाम:** MedGemma 2 E4B, MedGemma 2 26B MoE

## मुख्य तथ्य

- **डेवलपर:** Google (HAI-DEF कार्यक्रम) [5]
- **जारी करने की तारीख:** 2026-12-03 [6]
- **आधार आर्किटेक्चर:** Gemma 4 [5]
- **मॉडल के संस्करण:** E4B (4B) और 26B MoE (प्रति टोकन 4B सक्रिय पैरामीटर) [3]
- **डिवाइस पर चलाने का रनटाइम:** LiteRT-LM (4-बिट E4B के लिए लगभग 4 से 5 GB RAM) [4]

## बुनियादी जानकारी

- **डेवलपर:** Google / Google Research [2]
- **कार्यक्रम:** Health AI Developer Foundations (HAI-DEF) [5]
- **जारी करने की तारीख:** 2026-12-03 [6]
- **आर्किटेक्चर:** Gemma 4 (बहुमाध्यमी और टूल कॉल करने में सक्षम) [6]
- **सर्वर संस्करण:** 26B MoE (4B सक्रिय पैरामीटर, bfloat16 में लगभग 58 GB) [4]
- **एज संस्करण:** E4B (bf16 में लगभग 18 GB, 4/8-बिट LiteRT में लगभग 4 से 5 GB) [4]
- **क्लाउड पर तैनाती:** Vertex AI Model Garden (HTTPS / बैच) [4]
- **लागू शर्तें:** HAI-DEF की उपयोग की शर्तें [3]

## MedGemma 2 के संस्करण और आर्किटेक्चर

Google ने MedGemma 2 को 3 दिसंबर 2026 को Health AI Developer Foundations (HAI-DEF) कार्यक्रम के तहत पेश किया। यह Gemma 4 आर्किटेक्चर पर बना है और इसमें चिकित्सा टूल को सीधे कॉल करने और उत्तरों को संदर्भ से जोड़ने (ग्राउंडिंग) की अंतर्निहित क्षमताएँ हैं।[1][5][6] इसे अलग-अलग कंप्यूटिंग परिवेशों के लिए दो संस्करणों में जारी किया गया है, जिन्हें निर्देशों का पालन करने के लिए ट्यून किया गया है।[3][4]

- **MedGemma 2 26B MoE (A4B)**: सर्वर पर तैनाती के लिए 26 अरब पैरामीटर वाला Mixture-of-Experts मॉडल, जो प्रति टोकन 4 अरब पैरामीटर सक्रिय करता है। 16-बिट bfloat16 में अनुमान निकालने (इन्फ़रेंस) के लिए इसे लगभग 58 GB मेमोरी चाहिए।[3][4]
- **MedGemma 2 E4B**: 4 अरब पैरामीटर वाला हल्का बहुमाध्यमी मॉडल, जिसे सीमित संसाधनों वाले परिवेशों और स्थानीय तैनाती के लिए बनाया गया है। 16-बिट bfloat16 में इसे लगभग 18 GB मेमोरी चाहिए।[3][4]

## क्लाउड पर और डिवाइस पर ऑफ़लाइन तैनाती

Google बुनियादी ढाँचे और गोपनीयता की ज़रूरतों के अनुसार MedGemma 2 की तैनाती के कई विकल्प देता है।[4][5] क्लाउड के कार्यभार के लिए डेवलपर आधिकारिक नोटबुक का इस्तेमाल करके स्थानीय रूप से प्रयोग कर सकते हैं या Vertex AI Model Garden के ज़रिए ऐसे HTTPS एंडपॉइंट तैनात कर सकते हैं जिनकी क्षमता माँग के अनुसार बढ़ाई जा सके, और बैच में पूर्वानुमान चलाने के जॉब तैनात कर सकते हैं।[4]

एज डिवाइस और ऑफ़लाइन स्वास्थ्य सेवा परिवेशों के लिए MedGemma 2 E4B को Google AI Edge LiteRT-LM के ज़रिए 4/8-बिट मिश्रित परिशुद्धता (mixed precision) वाले `.litertlm` बिल्ड के रूप में वितरित किया जाता है। इसे मोबाइल, डेस्कटॉप और वेब प्लेटफ़ॉर्म पर चलाने के लिए लगभग 4 से 5 GB सक्रिय RAM की आवश्यकता होती है।[4][5] आधिकारिक दस्तावेज़ E4B को स्थानीय रूप से चलाने के लिए कम से कम 8 GB समर्पित GPU मेमोरी या 12 GB साझा मेमोरी वाले सिस्टम की सिफ़ारिश करते हैं। वर्कस्टेशन पर LiteRT-LM के ज़रिए 26B MoE संस्करण चलाने के समर्थन का अभी मूल्यांकन हो रहा है।[5]

## बहुमाध्यमी चिकित्सा क्षमताएँ और प्रारंभिक बेंचमार्क

MedGemma 2 रेडियोलॉजी, हिस्टोपैथोलॉजी और त्वचा विज्ञान में चिकित्सा पाठ और छवियों, दोनों को संसाधित करता है। यह द्विआयामी (2D) छवियों का वर्गीकरण कर सकता है, समय के साथ रोग की प्रगति पर नज़र रख सकता है और छवियों में शरीररचना से जुड़े लक्षित क्षेत्रों की पहचान कर सकता है।[3][5] Google के 3 दिसंबर 2026 के मॉडल कार्ड के अनुसार, MedGemma 2 26B MoE ने MIMIC-CXR पर 89.8 और CheXpert CXR पर 51.2 का Macro F1 स्कोर हासिल किया। इसकी सटीकता PathMCQA पर 68.0%, US-DermMCQA पर 77.2% और समय के साथ ली गई छवियों वाले MS-CXR-T पर 65.7% रही। Chest ImaGenome में शारीरिक संरचनाओं को घेरने वाले बॉक्स (bounding boxes) की पहचान में इसका IoU स्कोर 54.2 रहा। MedGemma 2 E4B के संबंधित स्कोर इसी क्रम में 86.3, 48.8, 63.3%, 68.5%, 65.1% और 53.7 थे।[3]

## सत्यापन की आवश्यकताएँ और नैदानिक उपयोग की सीमाएँ

Google के MedGemma 2 मॉडल कार्ड और डेवलपर दस्तावेज़ों के अनुसार, बेंचमार्क के आँकड़े अनुसंधान के लिए किए गए प्रारंभिक मूल्यांकन के परिणाम हैं। इनसे नैदानिक प्रदर्शन का सत्यापन नहीं होता।[3][4] वास्तविक उपयोग में किसी भी तैनाती से पहले डेवलपरों से अपेक्षा है कि वे HAI-DEF की उपयोग की शर्तों के तहत अपने लक्षित नैदानिक कार्यप्रवाहों और डेटा सेटों के लिए MedGemma 2 की फ़ाइन-ट्यूनिंग और सत्यापन करें।[3][4]

MedGemma 2 डेवलपरों के लिए खुले वज़न वाला आधार मॉडल है। यह चिकित्सा सलाह नहीं देता और विनियमित चिकित्सा उपकरण की श्रेणी में नहीं आता। 6 दिसंबर 2026 तक संस्थान स्तर पर स्वतंत्र नैदानिक सत्यापन, विशिष्ट उत्पादों के लिए नियामक मंज़ूरी और विविध रोगी समूहों में प्रदर्शन की पुष्टि नहीं हुई थी।[3]

## अक्सर पूछे जाने वाले प्रश्न

### MedGemma 2 E4B और MedGemma 2 26B MoE में क्या अंतर है?

MedGemma 2 26B MoE सर्वर के लिए बना 26 अरब पैरामीटर वाला Mixture-of-Experts मॉडल है, जो प्रति टोकन 4 अरब पैरामीटर सक्रिय करता है और bf16 में लगभग 58 GB मेमोरी लेता है। E4B 4 अरब पैरामीटर वाला हल्का मॉडल है। यह ऑफ़लाइन एज डिवाइसों के लिए लगभग 4 से 5 GB के LiteRT-LM बिल्ड के रूप में भी उपलब्ध है। [4][5]

### क्या MedGemma 2 के बेंचमार्क स्कोर को नैदानिक प्रदर्शन का माप माना जा सकता है?

नहीं। Google के मॉडल कार्ड के अनुसार, प्रकाशित स्कोर अनुसंधान डेटा सेटों पर किए गए प्रारंभिक मूल्यांकन के हैं। डेवलपरों को विशिष्ट नैदानिक उपयोगों के लिए मॉडलों की फ़ाइन-ट्यूनिंग और सत्यापन करना आवश्यक है। [3][4]

### क्या MedGemma 2 क्लाउड से जुड़े बिना ऑफ़लाइन चल सकता है?

हाँ। MedGemma 2 का E4B संस्करण LiteRT-LM के ज़रिए मोबाइल, डेस्कटॉप और वेब प्लेटफ़ॉर्म पर लगभग 4 से 5 GB सक्रिय RAM में डिवाइस पर ही ऑफ़लाइन चल सकता है। वर्कस्टेशन पर LiteRT-LM के ज़रिए 26B MoE चलाने के समर्थन का अभी मूल्यांकन हो रहा है। [5]

### क्या MedGemma 2 नियामक मंज़ूरी प्राप्त चिकित्सा उपकरण या चिकित्सा सलाह का स्रोत है?

नहीं। MedGemma 2 डेवलपरों के लिए एक आधार मॉडल है, जिस पर Google के Health AI Developer Foundations कार्यक्रम की उपयोग की शर्तें लागू होती हैं। इस पर बने किसी भी नैदानिक उत्पाद के लिए स्वतंत्र सत्यापन और लागू नियामक मंज़ूरी आवश्यक हैं। [3]

## उद्धृत करने योग्य वाक्य

- Google ने 3 दिसंबर 2026 को Health AI Developer Foundations (HAI-DEF) कार्यक्रम के तहत Gemma 4 आर्किटेक्चर पर बना MedGemma 2 जारी किया। [5][6]
- MedGemma 2 दो आकारों में उपलब्ध है। 26B Mixture-of-Experts संस्करण प्रति टोकन 4 अरब पैरामीटर सक्रिय करता है और E4B इसका हल्का संस्करण है। [3][4]
- Google AI Edge LiteRT-LM के ज़रिए MedGemma 2 E4B का 4/8-बिट बिल्ड मोबाइल, डेस्कटॉप और वेब प्लेटफ़ॉर्म पर लगभग 4 से 5 GB सक्रिय RAM का इस्तेमाल करके ऑफ़लाइन चलता है। [4][5]
- Google के मॉडल कार्ड के अनुसार, MedGemma 2 26B MoE ने MIMIC-CXR पर 89.8 का Macro F1 स्कोर और Chest ImaGenome में शारीरिक संरचनाओं को घेरने वाले बॉक्स की पहचान में 54.2 का IoU स्कोर हासिल किया। [3]
- Google के MedGemma 2 दस्तावेज़ों के अनुसार, डेवलपरों से अपेक्षा है कि वे HAI-DEF की उपयोग की शर्तों के तहत स्वास्थ्य सेवा के विशिष्ट उपयोगों के लिए मॉडल की फ़ाइन-ट्यूनिंग और सत्यापन करें। [3][4]

## समयरेखा

- 2026-01-13: Google ने MedGemma 1.5 4B जारी किया, जिससे CT, MRI, हिस्टोपैथोलॉजी और अलग-अलग समय पर लिए गए छाती के एक्स-रे के लिए समर्थन बढ़ा। [6]
- 2026-03-26: Google ने Kaggle पर आयोजित MedGemma Impact Challenge के विजेताओं की घोषणा की। इसमें 850 से अधिक टीमों ने भाग लिया। [6]
- 2026-12-03: Google ने Gemma 4 पर बना MedGemma 2 (E4B और 26B MoE) जारी किया। इसमें चिकित्सा टूल को सीधे कॉल करने की अंतर्निहित क्षमता और LiteRT-LM के ज़रिए एज डिवाइसों के लिए समर्थन है। [1][4][6]

## स्रोत

1. Introducing MedGemma 2: our most advanced open model for healthcare. Google. प्रकाशित 2026-12-03. https://blog.google/innovation-and-ai/technology/health/medgemma-2/ (जांचा गया 2026-12-06; tier 3: official site)
2. Introducing MedGemma 2: Our most capable open model for health AI developers. Google Research. प्रकाशित 2026-12-03. https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/ (जांचा गया 2026-12-06; tier 3: official site)
3. MedGemma 2 Model Card - Health AI Developer Foundations. Google for Developers. प्रकाशित 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/model-card (जांचा गया 2026-12-06; tier 3: official site)
4. Get started with MedGemma 2 - Health AI Developer Foundations. Google for Developers. प्रकाशित 2026-12-03. https://developers.google.com/health-ai-developer-foundations/medgemma/get-started (जांचा गया 2026-12-06; tier 3: official site)
5. MedGemma 2 - Google AI Edge LiteRT-LM. Google for Developers. प्रकाशित 2026-12-03. https://developers.google.com/edge/litert-lm/models/medgemma-2 (जांचा गया 2026-12-06; tier 3: official site)
6. Health AI Developer Foundations Blog. Google for Developers. प्रकाशित 2026-12-03. https://developers.google.com/health-ai-developer-foundations/blog (जांचा गया 2026-12-06; tier 3: official site)

*यह पृष्ठ सामान्य जानकारी देता है। निदान या उपचार के लिए लाइसेंस प्राप्त चिकित्सक से परामर्श लें।*

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "MedGemma 2." संस्करण d9f6ab9c, 2026-12-06. https://mimirwiki.com/hi/wiki/medgemma-2
---

Canonical page: [https://mimirwiki.com/hi/wiki/medgemma-2](https://mimirwiki.com/hi/wiki/medgemma-2)
