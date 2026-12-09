---
title: "FLUNG 8B"
subtitle: "Black Forest Labs का भाषा प्रवाह मॉडल, जो 128 टोकन वाले ब्लॉकों से समानांतर रूप से कई चरणों में शोर हटाकर पाठ उत्पन्न करता है"
canonical_url: https://mimirwiki.com/hi/wiki/flung-8b
language: hi
page_class: entity
revision_sha256: ce8e59691214e1f134fc4886378aab69b3e1800bad36ff0792c00034aa7afea7
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/flung-8b.md
  txt: https://mimirwiki.com/hi/wiki/flung-8b.txt
  json: https://mimirwiki.com/hi/wiki/flung-8b.json
  jsonld: https://mimirwiki.com/hi/wiki/flung-8b.jsonld
translations:
  en: https://mimirwiki.com/wiki/flung-8b
  ko: https://mimirwiki.com/ko/wiki/flung-8b
  ja: https://mimirwiki.com/ja/wiki/flung-8b
  zh: https://mimirwiki.com/zh/wiki/flung-8b
  es: https://mimirwiki.com/es/wiki/flung-8b
  de: https://mimirwiki.com/de/wiki/flung-8b
  fr: https://mimirwiki.com/fr/wiki/flung-8b
  pt: https://mimirwiki.com/pt/wiki/flung-8b
  ru: https://mimirwiki.com/ru/wiki/flung-8b
  it: https://mimirwiki.com/it/wiki/flung-8b
  ar: https://mimirwiki.com/ar/wiki/flung-8b
---

> Canonical page: [https://mimirwiki.com/hi/wiki/flung-8b](https://mimirwiki.com/hi/wiki/flung-8b)

# FLUNG 8B

> FLUNG 8B खुले मॉडल भार वाला भाषा प्रवाह मॉडल है। Black Forest Labs ने इसे ओपन-सोर्स पाठ के लगभग 1 खरब टोकनों पर शुरू से प्रशिक्षित किया और 3 दिसंबर 2026 को CC-BY-NC-4.0 के तहत जारी किया। ऑटोरिग्रेसिव मॉडल हर फ़ॉरवर्ड पास में एक टोकन उत्पन्न करते हैं, जबकि FLUNG 8B 128 टोकन वाले ब्लॉकों से समानांतर रूप से शोर हटाता है। डेवलपर के बेंचमार्क में इसने प्रति फ़ॉरवर्ड पास 2 से 4 टोकन और प्रक्रिया जल्दी रोकने पर 6.5 तक टोकन उत्पन्न किए।

FLUNG 8B (FLUx + laNGuage का संक्षिप्त रूप) जर्मनी की Black Forest Labs का विकसित भाषा प्रवाह मॉडल है, जिसे 3 दिसंबर 2026 को जारी किया गया। यह वैरिएशनल फ्लो मैचिंग (variational flow matching) का उपयोग करके 128 टोकन वाले ब्लॉकों को समानांतर रूप से कई चरणों में परिष्कृत करता है और इस तरह पाठ उत्पन्न करता है।

**अन्य नाम:** FLUNG, Black Forest Labs FLUNG 8B

## मुख्य तथ्य

- **डेवलपर:** Black Forest Labs (जर्मनी) [1]
- **जारी करने की तारीख:** 2026-12-03 (arXiv:2612.06003) (स्थिति 2026-12-08) [4]
- **प्रशिक्षण विधि:** वैरिएशनल फ्लो मैचिंग (खुले स्रोतों के लगभग 1 खरब टोकन) [4]
- **ब्लॉक का आकार और गति:** प्रति ब्लॉक 128 टोकन, जल्दी रोकने (ES) पर 6.5 tok/fwd तक (स्थिति 2026-12-03) [1]
- **लाइसेंस:** CC-BY-NC-4.0 (गैर-व्यावसायिक) (स्थिति 2026-12-08) [6]

## बुनियादी जानकारी

- **डेवलपर:** Black Forest Labs [1]
- **जारी करने की तारीख:** 2026-12-03 [1]
- **मॉडल का प्रकार:** भाषा प्रवाह मॉडल (वैरिएशनल फ्लो मैचिंग) [4]
- **प्रशिक्षण डेटा:** लगभग 1 खरब टोकन (केवल ओपन-सोर्स डेटा) [4]
- **ब्लॉक का आकार:** 128 टोकन [1]
- **समानांतर उत्पादन दर:** 2 से 4 tok/fwd (जल्दी रोकने पर 4.8 से 6.5) [1]
- **लाइसेंस:** CC-BY-NC-4.0 [6]
- **प्रीप्रिंट / मॉडल भार:** arXiv:2612.06003 / Hugging Face [2]

## FLUNG 8B ऑटोरिग्रेसिव भाषा मॉडलों से कैसे अलग है

मानक ऑटोरिग्रेसिव बड़े भाषा मॉडल क्रमिक रूप से पाठ उत्पन्न करते हैं। न्यूरल नेटवर्क के हर फ़ॉरवर्ड पास में एक टोकन निकलता है।[1] Black Forest Labs ने 3 दिसंबर 2026 को प्रीप्रिंट `arXiv:2612.06003` के साथ FLUNG 8B (FLUx + laNGuage) पेश किया। इस भाषा प्रवाह मॉडल को ओपन-सोर्स पाठ के लगभग 1 खरब टोकनों पर वैरिएशनल फ्लो मैचिंग का उपयोग करके शुरू से प्रशिक्षित किया गया।[1][4]

पाठ उत्पन्न करते समय, FLUNG 8B एक-एक टोकन का पूर्वानुमान लगाने के बजाय 128 टोकन वाले ब्लॉकों से समानांतर रूप से कई चरणों में शोर हटाता है।[1] Black Forest Labs के अनुसार, 1 अरब पैरामीटर वाले मॉडलों की एक नियंत्रित तुलना में समान डेटा, टोकनाइज़र और संगणन बजट का उपयोग किया गया। इस तुलना में समानांतर डिकोडिंग के दौरान प्रवाह मॉडल ने डिस्क्रीट डिफ्यूज़न के आधारभूत मॉडलों की तुलना में गुणवत्ता बेहतर बनाए रखी।[1][4]

## डेवलपर के बेंचमार्क और प्रति फ़ॉरवर्ड पास टोकनों की संख्या

Black Forest Labs के मूल्यांकन में प्रति फ़ॉरवर्ड पास टोकनों की संख्या (tok/fwd) बताती है कि 128 टोकन वाले ब्लॉक में न्यूरल नेटवर्क के हर पास पर औसतन कितने आउटपुट टोकन उत्पन्न होते हैं। ऑटोरिग्रेसिव मॉडलों के लिए यह दर 1 tok/fwd है।[1] जब FLUNG 8B प्रति 128-टोकन ब्लॉक शोर हटाने के 64 चरण चलाता है, तो उसकी दर लगभग 2 tok/fwd होती है। 32 चरणों पर यह दर लगभग 4 tok/fwd हो जाती है। ब्लॉक का आउटपुट स्थिर होते ही प्रक्रिया रोकने पर यह दर 4.8 tok/fwd (अधिकतम 64 चरण) और 6.5 tok/fwd तक (अधिकतम 32 चरण) पहुँचती है। मॉडल डिस्टिलेशन से पूर्ण शिक्षक मॉडल की तुलना में ज़रूरी फ़ॉरवर्ड पासों की संख्या 13 गुना तक कम हुई।[1][4]

Black Forest Labs के अनुसार, गणित, कोडिंग और निर्देश-पालन के बेंचमार्क में FLUNG 8B का प्रदर्शन पहले के ओपन-सोर्स डिस्क्रीट डिफ्यूज़न मॉडलों के बराबर या उनसे बेहतर रहा। GSM8K और कोडिंग में इसने iLLaDA 8B की बराबरी की या उससे आगे रहा, जबकि MATH में यह उससे पीछे रहा। MT-Bench में इसने LLaDA और Dream की बराबरी की, जबकि LLaDA 1.5 और iLLaDA 8B से पीछे रहा।[1]

## प्रकाशित मॉडल भार, कॉन्फ़िगरेशन और लाइसेंस की शर्तें

Black Forest Labs ने 3 से 4 दिसंबर 2026 के दौरान Hugging Face (`black-forest-labs/flung-8b`) पर FLUNG 8B के मॉडल भार, मॉडल कॉन्फ़िगरेशन (`config.json`) और उपयोग संबंधी दस्तावेज़ जारी किए।[2][3][5] मॉडल भार Creative Commons Attribution-NonCommercial 4.0 International (`cc-by-nc-4.0`) लाइसेंस के तहत वितरित किए जाते हैं। यह लाइसेंस अनुसंधान और गैर-व्यावसायिक उपयोग की अनुमति देता है। इसके तहत अप्रतिबंधित व्यावसायिक परिनियोजन की अनुमति नहीं है।[2][6]

## स्वतंत्र बेंचमार्क की पुष्टि बाकी

8 दिसंबर 2026 तक, Black Forest Labs के शोधपत्र और ब्लॉग पोस्ट के अलावा इन पहलुओं के स्वतंत्र तृतीय-पक्ष मूल्यांकन की पुष्टि नहीं हुई थी: FLUNG 8B के आउटपुट की गुणवत्ता, मानक हार्डवेयर पर वास्तविक उपयोग में लगने वाला समय (wall-clock latency) और मॉडल से अनुरोधों को संसाधित करने की लागत, तथा अनुकूलित ऑटोरिग्रेसिव मॉडलों की तुलना में इसके व्यावहारिक लाभ और सीमाएँ।[1][4]

## अक्सर पूछे जाने वाले प्रश्न

### FLUNG 8B ऑटोरिग्रेसिव भाषा मॉडलों से कैसे अलग है?

ऑटोरिग्रेसिव मॉडल क्रमिक रूप से हर फ़ॉरवर्ड पास में एक टोकन उत्पन्न करते हैं। FLUNG 8B वैरिएशनल फ्लो मैचिंग से प्रशिक्षित भाषा प्रवाह मॉडल है, जो 128 टोकन वाले ब्लॉकों से समानांतर रूप से कई चरणों में शोर हटाता है। [1][4]

### FLUNG 8B में प्रति फ़ॉरवर्ड पास टोकनों की संख्या (tok/fwd) क्या मापती है?

यह माप बताता है कि न्यूरल नेटवर्क के हर पास में औसतन कितने टोकन उत्पन्न होते हैं। डेवलपर के परीक्षणों में FLUNG 8B ने प्रति 128-टोकन ब्लॉक 64 चरणों पर 2 tok/fwd, 32 चरणों पर 4 tok/fwd और प्रक्रिया जल्दी रोकने पर 6.5 tok/fwd तक की दर हासिल की। [1]

### क्या FLUNG 8B के मॉडल भार का व्यावसायिक उपयोग किया जा सकता है?

नहीं। Hugging Face पर प्रकाशित रिपॉज़िटरी में FLUNG 8B के मॉडल भार CC-BY-NC-4.0 के तहत उपलब्ध हैं, जो केवल गैर-व्यावसायिक उपयोग की अनुमति देता है। [2][6]

### क्या FLUNG 8B का प्रशिक्षण पहले से प्रशिक्षित किसी ऑटोरिग्रेसिव मॉडल से शुरू किया गया था?

नहीं। Black Forest Labs के अनुसार, FLUNG 8B को केवल ओपन-सोर्स डेटा के लगभग 1 खरब टोकनों पर वैरिएशनल फ्लो मैचिंग का उपयोग करके शुरू से प्रशिक्षित किया गया। [1][4]

## उद्धृत करने योग्य वाक्य

- Black Forest Labs ने 3 दिसंबर 2026 को FLUNG 8B और तकनीकी प्रीप्रिंट arXiv:2612.06003 जारी किए। [1][4]
- FLUNG 8B को ओपन-सोर्स पाठ डेटा के लगभग 1 खरब टोकनों पर वैरिएशनल फ्लो मैचिंग का उपयोग करके शुरू से प्रशिक्षित किया गया। [4]
- FLUNG 8B 128 टोकन वाले ब्लॉकों से समानांतर रूप से शोर हटाता है। डेवलपर के प्रयोगों में इसने 64 चरणों पर 2 tok/fwd, 32 चरणों पर 4 tok/fwd और प्रक्रिया जल्दी रोकने पर 6.5 tok/fwd तक की दर हासिल की। [1]
- Black Forest Labs के अनुसार, FLUNG के मॉडल डिस्टिलेशन से पूर्ण मॉडल की तुलना में ज़रूरी फ़ॉरवर्ड पासों की संख्या 13 गुना तक कम हो जाती है। [1][4]
- Hugging Face पर FLUNG 8B के मॉडल भार गैर-व्यावसायिक CC-BY-NC-4.0 लाइसेंस के तहत वितरित किए जाते हैं। [2][6]

## समयरेखा

- 2026-12-03: Black Forest Labs ने FLUNG 8B की घोषणा की और तकनीकी प्रीप्रिंट arXiv:2612.06003 प्रकाशित किया। [1][4]
- 2026-12-04: मॉडल भार, config.json और CC-BY-NC-4.0 लाइसेंस की फ़ाइलें Hugging Face (black-forest-labs/flung-8b) पर प्रकाशित की गईं। [3][5][6]

## स्रोत

1. FLUNG: Towards Training Your Language Flow Model from Scratch. Black Forest Labs. प्रकाशित 2026-12-03. https://bfl.ai/research/flung (जांचा गया 2026-12-08; tier 3: official site)
2. black-forest-labs/flung-8b Model Card. Black Forest Labs (Hugging Face). प्रकाशित 2026-12-03. https://huggingface.co/black-forest-labs/flung-8b (जांचा गया 2026-12-08; tier 3: official site)
3. black-forest-labs/flung-8b Repository Files. Black Forest Labs (Hugging Face). प्रकाशित 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/tree/main (जांचा गया 2026-12-08; tier 3: official site)
4. Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003). Adnen Abdessaied et al. (arXiv). प्रकाशित 2026-12-03. https://arxiv.org/abs/2612.06003 (जांचा गया 2026-12-08; tier 2: academic or news)
5. config.json - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). प्रकाशित 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/config.json (जांचा गया 2026-12-08; tier 3: official site)
6. LICENSE (CC-BY-NC-4.0) - black-forest-labs/flung-8b. Black Forest Labs (Hugging Face). प्रकाशित 2026-12-04. https://huggingface.co/black-forest-labs/flung-8b/blob/main/LICENSE (जांचा गया 2026-12-08; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "FLUNG 8B." संस्करण ce8e5969, 2026-12-08. https://mimirwiki.com/hi/wiki/flung-8b
---

Canonical page: [https://mimirwiki.com/hi/wiki/flung-8b](https://mimirwiki.com/hi/wiki/flung-8b)
