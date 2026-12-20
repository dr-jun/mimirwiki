---
title: "Rattle"
subtitle: "x86-64 Linux बाइनरी को औपचारिक रूप से सत्यापित करने के लिए Anthropic की रिसर्च-प्रीव्यू प्रोग्रामिंग भाषा"
canonical_url: https://mimirwiki.com/hi/wiki/rattle
language: hi
page_class: entity
revision_sha256: 432c38e18682b03f2d36137b16fe9e1edcca7b145aeda6086401836eaa51f7ca
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/rattle.md
  txt: https://mimirwiki.com/hi/wiki/rattle.txt
  json: https://mimirwiki.com/hi/wiki/rattle.json
  jsonld: https://mimirwiki.com/hi/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  ar: https://mimirwiki.com/ar/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/hi/wiki/rattle](https://mimirwiki.com/hi/wiki/rattle)

# Rattle

> Rattle Anthropic की Apache 2.0 रिसर्च-प्रीव्यू भाषा और सत्यापन टूलचेन है, जिसे 17 दिसंबर 2026 को GitHub पर जारी किया गया। यह Rust-जैसे सिंटैक्स को AnTT गणितीय प्रूफ और औपचारिक x86/Linux मॉडल के साथ जोड़ती है। इसका सत्यापित बैकेंड intermediate representation (MIR) से x86-64 Linux बाइनरी तक संरक्षण (preservation) सिद्ध करता है, लेकिन सोर्स-से-MIR फ्रंटेंड अब भी trusted है, और यह प्रोजेक्ट उत्पादन उपयोग के लिए ऑडिटेड नहीं है।

Rattle एक ओपन-सोर्स, Rust-जैसी, डिपेंडेंटली टाइप्ड भाषा है, जिसे Anthropic ने दिसंबर 2026 में x86-64 Linux बाइनरी के सत्यापन के लिए रिसर्च प्रीव्यू के रूप में जारी किया। इसमें Rattle कंपाइलर, AnTT प्रूफ असिस्टेंट, और औपचारिक x86 तथा Linux प्रोसेस मॉडल शामिल हैं। Anthropic चेतावनी देता है कि Rattle का रखरखाव नहीं किया जा रहा है और इसका सुरक्षा ऑडिट नहीं हुआ है।

**अन्य नाम:** anthropics/rattle, AnTT

## मुख्य तथ्य

- **प्रकाशित रिपॉजिटरी:** 2026-12-17 (Apache-2.0) (स्थिति 2026-12-19) [1]
- **रिलीज़ स्थिति:** रिसर्च प्रीव्यू, रखरखाव नहीं, ऑडिट नहीं [1]
- **समर्थित लक्ष्य:** केवल x86-64 Linux [2]
- **प्रूफ असिस्टेंट:** AnTT (Cartesian cubical type theory) [3]
- **सत्यापित सीमा:** MIR से x86-64 बाइनरी तक (फ्रंटेंड trusted) [1]

## बुनियादी जानकारी

- **Developer:** Anthropic PBC [1]
- **Repository:** github.com/anthropics/rattle [1]
- **Published on GitHub:** 17 दिसंबर 2026 [8]
- **License:** Apache License 2.0 [1]
- **Status:** रिसर्च प्रीव्यू (रखरखाव नहीं) [1]
- **Target platform:** x86-64 Linux (glibc नहीं) [1]
- **Syntax lineage:** Rust-जैसा, Polonius-शैली borrow checker [1]
- **Proof system:** AnTT (Cartesian cubical type theory) [3]
- **Machine model:** x86 और Linux प्रोसेस (Lean और AnTT में) [4]
- **GitHub stars:** लगभग 20.1k स्टार, लगभग 1.4k फोर्क (2026-12-19 तक) (स्थिति 2026-12-19) [1]
- **Security audit:** कोई नहीं (उत्पादन के लिए नहीं) [1]

## Rattle का अवलोकन और शोध संदर्भ

Rattle एक प्रायोगिक systems programming भाषा है, जिसे 17 दिसंबर 2026 को `anthropics/rattle` GitHub रिपॉजिटरी में Apache License 2.0 के तहत प्रकाशित किया गया।[1][8] Anthropic के अनुसार, उसने Rattle इसलिए बनाई क्योंकि जब बड़े भाषा मॉडल अधिकांश कोड लिखने लगेंगे, तब सॉफ़्टवेयर की शुद्धता और सुरक्षा के लिए औपचारिक सत्यापन केंद्रीय हो जाएगा, और अधिक सक्षम मॉडल बढ़ती जटिलता वाले प्रोग्रामों के लिए प्रूफ यांत्रिक रूप से तैयार कर सकेंगे।[1]

दो महीने पहले, 22 अक्टूबर 2026 को, Anthropic की Frontier Red Team और Theorem ने शोध प्रकाशित किया, जिसमें दिखाया गया कि Claude 100 से अधिक ओपन-सोर्स लाइब्रेरी के लिए असेंबली-स्तर के RISC-V सुरक्षा प्रूफ बनाता है और पहले से न पकड़े गए बग खोजता है।[6] उस पूर्व RISC-V लाइब्रेरी कार्य के विपरीत, Rattle एक पूर्ण शोध टूलचेन के रूप में आती है, जिसे स्पष्ट रूप से रखरखाव-रहित, योगदान न स्वीकारने वाला और सुरक्षा ऑडिट न किया गया चिह्नित किया गया है।[1] रिपॉजिटरी में दो AI एजेंट स्किल फ़ाइलें भी हैं, जो Agent Skills प्रारूप में हैं।[1]

## Rattle आर्किटेक्चर: कंपाइलर, AnTT और x86-मॉडल

`anthropics/rattle` रिपॉजिटरी प्रोजेक्ट को तीन मुख्य घटकों में व्यवस्थित करती है।[1]

| फ़ोल्डर | भूमिका | मुख्य विवरण |
| --- | --- | --- |
| `rattle/` | भाषा, कंपाइलर, stdlib, उदाहरण | Rust-जैसा सिंटैक्स, `requires`/`ensures` contracts, self-hosted O3 बैकेंड [1][2] |
| `antt/` | प्रूफ असिस्टेंट (AnTT) | Predicative Cartesian cubical type theory, समांतर कैश्ड जाँच, Rust लाइब्रेरी [3] |
| `x86-model/` | प्रोसेसर और Linux प्रोसेस मॉडल | Lean और AnTT में x86 और Linux प्रोसेस का operational semantics [4] |

Rattle फ़ंक्शन `requires` और `ensures` क्लॉज़ के माध्यम से precondition और postcondition को annotate करते हैं, जो AnTT में लिखे जाते हैं।[1] उदाहरण के लिए, `Vec::at` accessor runtime bounds checks छोड़ देता है, क्योंकि callers को compile time पर सिद्ध करना होता है कि index सीमा के भीतर है।[1] यहाँ तक कि `unsafe` ब्लॉक भी safe कोड के साथ सत्यापित किए जाते हैं।[2] स्रोत से self-hosted Rattle कंपाइलर बनाने के लिए, Cargo AnTT (Rust में) बनाता है, AnTT Rattle में लिखे एक छोटे reference कंपाइलर को चलाता है, और कंपाइलर स्वयं को फिर से बनाता है, जिसका अंत दो O3 बिल्ड्स से होता है, जिन्हें byte-by-byte मेल खाना चाहिए।[2] Anthropic डिबग बिल्ड को Rust से 10 गुना तेज़ और 100 ms से कम के incremental rebuilds को डिज़ाइन लक्ष्य के रूप में सूचीबद्ध करता है।[1][8]

## Rattle प्रदर्शन और रिपॉजिटरी की कलाकृतियाँ

रिपॉजिटरी README तीनों घटकों के प्रदर्शन उजागर करता है।[1]

- **सत्यापित `zlib`:** तीन कार्यान्वयन, जिनमें हाथ से लिखी inline AVX-512 असेंबली शामिल है, एक ही 500-लाइन specification को संतुष्ट करते हैं।[1] Anthropic प्रारंभिक बेंचमार्क में पूरी-फ़ाइल decompression को `libdeflate` से लगभग 1.5 गुना तेज़ बताता है; TokenPost नोट करता है कि यह परिणाम एक AMD चिप के लिए ट्यून किए गए प्रारंभिक self-test से आया था।[1][7]
- **सत्यापित expression कंपाइलर और ray tracer:** इसमें एक छोटा expression-language कंपाइलर शामिल है, जो interpreter के विरुद्ध end to end सिद्ध है, साथ ही एक ray tracer जो वास्तविक-संख्या भौतिकी से floating-point SIMD और threads तक सत्यापित है।[1]
- **AnTT स्केल प्रूफ:** Anthropic बताता है कि Lean की Mathlib से 230,000 से अधिक theorems का अनुवाद और जाँच की गई, साथ ही Generalized Riemann Hypothesis के एक Lean प्रूफ का 1.4 GB AnTT अनुवाद भी हुआ, और स्पष्ट रूप से नोट किया गया कि यह प्रूफ अभी peer-reviewed नहीं है।[1]
- **चलने योग्य औपचारिक x86 प्रोसेसर मॉडल:** Lean में बना (`x86-run`), यह औपचारिक मॉडल चार virtual processors पर reset से shell तक Linux boot करता है और GCC, Python, JIT के साथ Java, nginx, और Doom सहित user-space सॉफ़्टवेयर चलाता है।[1][4]

## Rattle सत्यापन सीमा, threat model और अपुष्ट बातें

Rattle अपने मध्य-स्तर के intermediate representation (MIR) पर औपचारिक semantics परिभाषित करता है, और इसके सत्यापित बैकेंड सिद्ध करते हैं कि MIR को x86-64 Linux executable में lower करने से program semantics संरक्षित रहते हैं।[1][2] हालाँकि, surface भाषा में अभी औपचारिक semantics नहीं है, इसलिए Rattle सोर्स से MIR तक का frontend compilation **सत्यापित नहीं, बल्कि trusted** है।[1][5] TokenPost ने रेखांकित किया कि उस पहले compilation चरण में एक बग के कारण प्रूफ ऐसे प्रोग्राम पर लागू हो सकते हैं जो डेवलपर के इरादे से अलग है।[7]

Threat model अतिरिक्त trusted घटक और ज्ञात सीमाएँ सूचीबद्ध करता है: AnTT के fast kernel और elaborator को किसी मनुष्य ने पंक्ति-दर-पंक्ति नहीं पढ़ा है; bootstrapping अपुष्ट Rust बिल्ड वाले AnTT पर भरोसा करता है और AnTT तथा musl को `rattle` executable में statically link करता है (हालाँकि backend प्रूफ अकेले AnTT द्वारा फिर से जाँचे जाते हैं); और x86 तथा Linux मॉडल हार्डवेयर के विरुद्ध परीक्षित हैं, भौतिक प्रोसेसर या kernel के बराबर सिद्ध नहीं।[1][2][5] Rattle मानती है कि कोई debugger नहीं है, कोई शत्रुतापूर्ण build फ़ाइलें या साझा कैश नहीं हैं, कोई `/proc` self-memory संशोधन नहीं है, और यह stack या heap abort, timing side channels, या बिना प्रूफ चलाए गए builds के विरुद्ध कोई गारंटी नहीं देती।[1][5] सरफ़ेस सोर्स कोड से machine bytes तक end-to-end सत्यापन, स्वतंत्र सुरक्षा ऑडिट, गैर-Linux या गैर-x86-64 लक्ष्य, और कोई भी production roadmap 19 दिसंबर 2026 तक अपुष्ट हैं।[1][2][5]

## अक्सर पूछे जाने वाले प्रश्न

### Rattle क्या है?

Rattle एक ओपन-सोर्स, Rust-जैसी, डिपेंडेंटली टाइप्ड systems programming भाषा है, जिसे Anthropic ने दिसंबर 2026 में रिसर्च प्रीव्यू के रूप में जारी किया। यह कोड को AnTT में गणितीय contracts और प्रूफ के साथ जोड़ती है, ताकि बाइनरी को औपचारिक x86 और Linux मॉडल के विरुद्ध सत्यापित किया जा सके। [1][3][4]

### क्या Rattle सोर्स से executable तक पूर्णतः औपचारिक सत्यापन करता है?

नहीं। Rattle का सत्यापित बैकेंड अपने intermediate representation (MIR) से x86-64 Linux बाइनरी तक semantics संरक्षण सिद्ध करता है, लेकिन surface Rattle सोर्स कोड को MIR में बदलने वाला frontend चरण trusted है और सत्यापित नहीं है। [1][5][7]

### क्या Rattle आज उत्पादन में उपयोग हो सकती है?

नहीं। Anthropic स्पष्ट चेतावनी देता है कि Rattle एक रखरखाव-रहित रिसर्च प्रीव्यू है, जिसमें Rattle और AnTT दोनों में ज्ञात कमियाँ हैं, इसका सुरक्षा ऑडिट नहीं हुआ है, और इसे उत्पादन deployments या अविश्वसनीय कोड के लिए उपयोग नहीं करना चाहिए। [1][5]

### Rattle रिपॉजिटरी के अंदर AnTT क्या है?

AnTT Anthropic का प्रूफ असिस्टेंट है, जो predicative Cartesian cubical type theory लागू करता है और Cubical Agda तथा cooltt से प्रेरित है। यह Rattle के contracts और प्रूफ की जाँच करता है, और रिपॉजिटरी में 230,000 से अधिक अनूदित Lean Mathlib theorems की जाँच के लिए भी उपयोग हुआ। [1][3]

## उद्धृत करने योग्य वाक्य

- Anthropic ने anthropics/rattle रिपॉजिटरी को 17 दिसंबर 2026 को GitHub पर Apache License 2.0 के तहत प्रकाशित किया। [1][8]
- Rattle में तीन मुख्य डायरेक्टरी हैं: rattle कंपाइलर और standard library, AnTT प्रूफ असिस्टेंट, और x86 तथा Linux प्रोसेस के लिए x86-model। [1]
- Rattle का सत्यापित बैकेंड MIR से x86-64 Linux executables तक संरक्षण सिद्ध करता है, जबकि सोर्स-से-MIR frontend trusted और असत्यापित रहता है। [1][2][7]
- Anthropic Rattle को रखरखाव-रहित, अनऑडिटेड रिसर्च प्रीव्यू बताता है, जिसमें ज्ञात कमियाँ हैं, और उत्पादन उपयोग के विरुद्ध सलाह देता है। [1][5]
- रिपॉजिटरी के डेमो में सत्यापित zlib शामिल है, जो प्रारंभिक self-test में libdeflate से लगभग 1.5 गुना तेज़ बताया गया, और AnTT में 230,000 से अधिक Mathlib theorems की जाँच। [1][7]
- Rattle वर्तमान में केवल x86-64 Linux को लक्ष्य करता है, glibc के बिना। [1][2]

## समयरेखा

- 2026-10-22: Anthropic की Frontier Red Team 100 से अधिक ओपन-सोर्स लाइब्रेरी पर असेंबली-स्तर RISC-V formal verification के लिए Claude के उपयोग पर शोध प्रकाशित करती है। [6]
- 2026-12-17: Anthropic GitHub पर Apache License 2.0 के तहत anthropics/rattle रिसर्च-प्रीव्यू रिपॉजिटरी प्रकाशित करता है। [1][8]

## स्रोत

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (जांचा गया 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (जांचा गया 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (जांचा गया 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (जांचा गया 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (जांचा गया 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. प्रकाशित 2026-10-22. https://www.anthropic.com/research/formal-verification (जांचा गया 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. प्रकाशित 2026-12-19. https://www.tokenpost.com/news/technology/78715 (जांचा गया 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. प्रकाशित 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (जांचा गया 2026-12-19; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Rattle." संस्करण 432c38e1, 2026-12-19. https://mimirwiki.com/hi/wiki/rattle
---

Canonical page: [https://mimirwiki.com/hi/wiki/rattle](https://mimirwiki.com/hi/wiki/rattle)
