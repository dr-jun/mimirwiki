---
title: "AMD Project MOAT"
subtitle: "कोडिंग एजेंट्स की मदद से CUDA GPU रिपॉजिटरी को HIP और ROCm पर पोर्ट करने की AMD की ओपन-सोर्स पहल"
canonical_url: https://mimirwiki.com/hi/wiki/amd-project-moat
language: hi
page_class: entity
revision_sha256: 0361184d9e8e7d3924194f8f537076a461eab095c6449079d8c57d8e19f0894b
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/hi/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/hi/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/hi/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/hi/wiki/amd-project-moat](https://mimirwiki.com/hi/wiki/amd-project-moat)

# AMD Project MOAT

> 30 नवंबर 2026 तक के परिणामों पर आधारित 11 दिसंबर 2026 के एक तकनीकी ब्लॉग पोस्ट में, AMD ने बताया कि Project MOAT ने 587 संभावित रिपॉजिटरी की जांच की, 179 को AMD-Ecosystem GitHub संगठन में अपनाया, 127 पोर्ट के लिए AMD GPU पर बिल्ड और टेस्ट सूट पास किए, 119 अपस्ट्रीम पुल रिक्वेस्ट (PR) खोले और 38 PR अपस्ट्रीम में मर्ज या स्वीकार किए गए (जिनमें Meta का FAISS और NVIDIA के barney व cuBQL शामिल हैं)।

AMD Project MOAT, AMD द्वारा बनाई गई एक ओपन-सोर्स सॉफ्टवेयर पोर्टिंग पहल और टूलिंग फ्रेमवर्क (`AMD-Ecosystem/moat`) है, जो ओपन-सोर्स CUDA GPU सॉफ्टवेयर रिपॉजिटरी को AMD के HIP और ROCm स्टैक पर पोर्ट करने के लिए कोडिंग एजेंट्स का संचालन करता है।

**अन्य नाम:** Project MOAT, AMD-Ecosystem/moat

## मुख्य तथ्य

- **डेवलपर:** AMD (ROCm / AMD-Ecosystem) [1]
- **घोषणा तिथि:** 11 दिसंबर 2026 (30 नवंबर तक का डेटा) [1]
- **अपनाई और पोर्ट की गई रिपॉजिटरी:** 179 अपनाई गईं; 127 GPU टेस्ट में पास [1]
- **अपस्ट्रीम PR:** 119 खोले गए; 38 मर्ज या स्वीकार किए गए [1]
- **लक्षित सॉफ्टवेयर स्टैक:** HIP और AMD ROCm [2]

## बुनियादी जानकारी

- **परियोजना का नाम:** AMD Project MOAT [1]
- **संगठन:** AMD (AMD-Ecosystem) [1]
- **लक्षित स्टैक:** HIP / ROCm [2]
- **उपयोग किए गए एजेंट:** मानक कोडिंग एजेंट (Claude Code, Codex) [1]
- **GPU पर जांचे गए पोर्ट:** 179 अपनाई गई रिपॉजिटरी में से 127 (30 नवंबर 2026 तक) [1]
- **अपस्ट्रीम में मर्ज हुए PR:** 119 खोले गए PR में से 38 (30 नवंबर 2026 तक) [1]

## Project MOAT किस तरह HIP, HIPIFY और कोडिंग एजेंट्स का उपयोग करता है

AMD Project MOAT (`AMD-Ecosystem/moat`) एक ओपन-सोर्स ऑर्केस्ट्रेशन टूल है जिसे Claude Code या Codex जैसे उपलब्ध कोडिंग एजेंट्स को चलाने के लिए बनाया गया है, साथ ही यह हर रिपॉजिटरी की पोर्टिंग स्थिति को रिकॉर्ड करता है ताकि काम को अलग-अलग मशीनों पर फिर से शुरू किया जा सके।[1] यह AMD के Heterogeneous-Compute Interface for Portability (HIP), HIPIFY अनुवाद टूल और ROCm प्रोग्रामिंग स्टैक पर आधारित है, जो CUDA के लिए लिखे गए C++ GPU कोड को NVIDIA हार्डवेयर के साथ-साथ AMD GPU को भी लक्षित करने में सक्षम बनाते हैं।[2][3][4][5][6]

कोड अनुवाद से आगे, AMD ने बताया कि उसने भविष्य के मानव डेवलपर्स और एजेंट पोर्टर्स का मार्गदर्शन करने के लिए एक ओपन AMD AI स्किल में 330 से अधिक प्रविष्टियों में से 93 रनटाइम त्रुटि पैटर्न दर्ज किए हैं।[1]

## पोर्ट पूरा होने, हार्डवेयर टेस्ट और अपस्ट्रीम मर्ज के बीच अंतर

11 दिसंबर 2026 की AMD की रिपोर्ट (जो 30 नवंबर 2026 तक की गणना दर्शाती है) GPU सॉफ्टवेयर पोर्टिंग के अलग-अलग चरणों को एक समान मानने के बजाय स्पष्ट रूप से अलग रखती है।[1] जांची गई 587 संभावित रिपॉजिटरी में से, AMD ने 179 को अपनाया और उन्हें AMD-Ecosystem GitHub संगठन में फोर्क किया।[1]

इन 179 परियोजनाओं में से, 127 पोर्ट ने AMD GPU पर बिल्ड होकर अपने स्वयं के टेस्ट सूट पास किए (इनमें से 105 ने दोनों AMD वेवफ्रंट चौड़ाई और Windows दोनों पर सफलता प्राप्त की)।[1] इसके बाद, AMD ने मूल रखरखावकर्ताओं के पास 119 पुल रिक्वेस्ट भेजे, जिनमें से रिपोर्ट की तिथि तक 38 मर्ज या स्वीकार किए जा चुके थे, जिनमें Meta का FAISS और NVIDIA के barney व cuBQL शामिल हैं।[1]

## टोकन लागत और अपस्ट्रीम बग की खोज

AMD ने खुलासा किया कि इस पोर्टिंग अभियान में स्वचालित पुनरावृत्तियों के दौरान लगभग 111 मिलियन एजेंट टोकन खर्च हुए और 1,992 बार बिल्ड विफल हुए।[1] परीक्षण प्रक्रिया से पोर्ट किए गए ओपन-सोर्स प्रोजेक्ट्स में कम से कम 70 छिपे हुए बग सामने आए, ROCm और AMD GPU लाइब्रेरी के खिलाफ 45 समस्याएं दर्ज की गईं, और LLVM में 8 कंपाइलर बग पाए गए।[1]

## अपुष्ट दीर्घकालिक रखरखाव और कार्यभार प्रदर्शन

14 दिसंबर 2026 तक, बाहरी रिपॉजिटरी मालिकों द्वारा मर्ज किए गए पोर्ट्स का दीर्घकालिक अपस्ट्रीम रखरखाव, शेष खुले पुल रिक्वेस्ट के स्वीकृति परिणाम, तथा सभी पोर्ट की गई रिपॉजिटरी में कार्यभार-विशिष्ट स्वतंत्र प्रदर्शन और संगतता बेंचमार्क अभी तक सत्यापित नहीं हुए हैं।[1]

## अक्सर पूछे जाने वाले प्रश्न

### Project MOAT में पोर्ट अपनाने, GPU टेस्ट पास करने और अपस्ट्रीम मर्ज होने में क्या अंतर है?

अपनाने का अर्थ रिपॉजिटरी को AMD-Ecosystem में फोर्क करना (179) है; हार्डवेयर टेस्ट का अर्थ AMD GPU पर बिल्ड कर टेस्ट सूट पास करना (127) है; और अपस्ट्रीम मर्ज का अर्थ मूल परियोजना के रखरखावकर्ताओं द्वारा पुल रिक्वेस्ट स्वीकार करना (119 खोले गए में से 38) है। [1]

### Project MOAT CUDA कोड को किस सॉफ्टवेयर स्टैक में पोर्ट करता है?

Project MOAT CUDA रिपॉजिटरी को AMD के HIP (Heterogeneous-Compute Interface for Portability) और ROCm सॉफ्टवेयर स्टैक में पोर्ट करता है, जो HIPIFY जैसे टूल्स का पूरक है। [2][3][4][5]

### AMD ने Project MOAT में किन कोडिंग एजेंट्स का उपयोग किया?

AMD ने बताया कि MOAT, AMD-Ecosystem/moat में उपलब्ध एक ओपन-सोर्स टूल है जो प्रोजेक्ट स्थिति को रिकॉर्ड करते हुए Claude Code या Codex जैसे मानक कोडिंग एजेंट्स को चलाता है। [1]

### AMD के Project MOAT पोर्टिंग प्रयास के दौरान कौन से बग सामने आए?

AMD ने पोर्ट किए गए प्रोजेक्ट्स में कम से कम 70 छिपे हुए बग मिलने, ROCm और AMD GPU लाइब्रेरी के खिलाफ 45 समस्याएं दर्ज करने तथा 8 LLVM कंपाइलर बग पहचानने की सूचना दी। [1]

## उद्धृत करने योग्य वाक्य

- 11 दिसंबर 2026 को, AMD ने बताया कि Project MOAT ने 587 CUDA रिपॉजिटरी की जांच की, 179 को AMD-Ecosystem में अपनाया और 30 नवंबर 2026 तक AMD GPU पर अपने स्वयं के टेस्ट सूट पास करने वाले 127 पोर्ट हासिल किए। [1]
- AMD ने Project MOAT के माध्यम से 119 अपस्ट्रीम पुल रिक्वेस्ट खोले, जिनमें से 30 नवंबर 2026 तक 38 मर्ज या स्वीकार किए गए, जिनमें Meta का FAISS और NVIDIA के barney व cuBQL शामिल हैं। [1]
- Project MOAT CUDA कोड को AMD HIP और ROCm में पोर्ट करते समय Claude Code या Codex जैसे कोडिंग एजेंट्स को चलाने के लिए ओपन-सोर्स ऑर्केस्ट्रेशन टूलिंग (AMD-Ecosystem/moat) का उपयोग करता है। [1][2][5]
- AMD ने बताया कि Project MOAT ने लगभग 111 मिलियन एजेंट टोकन उपयोग किए, 1,992 विफल बिल्ड का सामना किया और कम से कम 70 छिपे हुए प्रोजेक्ट बग, 45 ROCm/लाइब्रेरी समस्याएं तथा 8 LLVM कंपाइलर बग उजागर किए। [1]

## समयरेखा

- 2026-11-21: AMD ने HIP/ROCm GPU विकास के लिए अद्यतन ROCm प्रोग्रामिंग गाइड दस्तावेज प्रकाशित किया। [6]
- 2026-11-30: Project MOAT आंकड़ों की अंतिम तिथि: 179 रिपॉजिटरी अपनाई गईं, 127 ने AMD GPU टेस्ट पास किए, 119 अपस्ट्रीम PR खोले गए, 38 मर्ज हुए। [1]
- 2026-12-11: AMD ने आधिकारिक ROCm ब्लॉग पर Project MOAT के परिणामों की सार्वजनिक घोषणा की। [1]

## स्रोत

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. प्रकाशित 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (जांचा गया 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (जांचा गया 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (जांचा गया 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (जांचा गया 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (जांचा गया 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. प्रकाशित 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (जांचा गया 2026-12-14; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "AMD Project MOAT." संस्करण 0361184d, 2026-12-14. https://mimirwiki.com/hi/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/hi/wiki/amd-project-moat](https://mimirwiki.com/hi/wiki/amd-project-moat)
