---
title: "PHEASANT आकाशगंगा सिमुलेशन"
subtitle: "Frontier, Aurora और JUPITER पर 5.4 ट्रिलियन कणों तक पहुँचने वाला एआई-त्वरित, आर्किटेक्चर-निरपेक्ष एक्सास्केल तारा-दर-तारा मिल्की वे सिमुलेशन"
canonical_url: https://mimirwiki.com/hi/wiki/pheasant-simulation
language: hi
page_class: concept
revision_sha256: 2aa2405faa56976ca0b28d87ef8e92fce3a623389599d359ade6718b3ae65305
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/pheasant-simulation.md
  txt: https://mimirwiki.com/hi/wiki/pheasant-simulation.txt
  json: https://mimirwiki.com/hi/wiki/pheasant-simulation.json
  jsonld: https://mimirwiki.com/hi/wiki/pheasant-simulation.jsonld
translations:
  en: https://mimirwiki.com/wiki/pheasant-simulation
  ko: https://mimirwiki.com/ko/wiki/pheasant-simulation
  ja: https://mimirwiki.com/ja/wiki/pheasant-simulation
  zh: https://mimirwiki.com/zh/wiki/pheasant-simulation
  es: https://mimirwiki.com/es/wiki/pheasant-simulation
  de: https://mimirwiki.com/de/wiki/pheasant-simulation
  fr: https://mimirwiki.com/fr/wiki/pheasant-simulation
  pt: https://mimirwiki.com/pt/wiki/pheasant-simulation
  ru: https://mimirwiki.com/ru/wiki/pheasant-simulation
  it: https://mimirwiki.com/it/wiki/pheasant-simulation
  ar: https://mimirwiki.com/ar/wiki/pheasant-simulation
---

> Canonical page: [https://mimirwiki.com/hi/wiki/pheasant-simulation](https://mimirwiki.com/hi/wiki/pheasant-simulation)

# PHEASANT आकाशगंगा सिमुलेशन

> लेखकों के 2 दिसंबर 2026 के प्रीप्रिंट (arXiv:2612.04351v1, जिसे अभी स्वतंत्र रूप से पुनरुत्पादित नहीं किया गया है) के अनुसार, PHEASANT ने 5.4 ट्रिलियन कणों (0.22 सौर-द्रव्यमान विभेदन) तक की क्षमता हासिल की, जो पिछले अत्याधुनिक मिल्की वे मॉडलों से लगभग 10,000 गुना अधिक है। तीन GPU एक्सास्केल प्रणालियों पर सबसे बड़े परीक्षणों ने OLCF Frontier (37,908 AMD GPUs) पर 101 बिलियन कण प्रति सेकंड (BP/s) की दर से 5.4 ट्रिलियन कण, Aurora (60,236 Intel GPUs) पर 976 PFLOP/s FP32 गुरुत्वाकर्षण कर्नेल के साथ 144 BP/s पर 4.8 ट्रिलियन कण, और JSC JUPITER (20,736 NVIDIA GPUs) पर 135 BP/s पर 2.3 ट्रिलियन कण सिमुलेट किए। टीम के पिछले पूर्ण-प्रणाली Fugaku बेंचमार्क (148,900 नोड्स, 15 BP/s) की तुलना में थ्रूपुट लगभग दस गुना बढ़ा। ASURA-FDPS-ML पर निर्मित यह प्रणाली सुपरनोवा फीडबैक हेतु एआई सरोगेट मॉडल को SYCL/CUDA कर्नेल के साथ जोड़ती है।

PHEASANT एक एआई-त्वरित खगोल-भौतिकीय सिमुलेशन फ्रेमवर्क और केइया हिराशिमा (Keiya Hirashima, RIKEN, जापान) के नेतृत्व वाला एक अंतरराष्ट्रीय सहयोग है, जो कई भौतिक तथा दिक्-काल (spatiotemporal) पैमानों पर मिल्की वे (Milky Way) के द्रव्यमान वाली आकाशगंगा का अलग-अलग तारों के स्तर तक मॉडल तैयार करता है। 2 दिसंबर 2026 के arXiv प्रीप्रिंट arXiv:2612.04351 (SC26 / 2026 ACM गॉर्डन बेल पुरस्कार फाइनलिस्ट) में वर्णित यह फ्रेमवर्क Intel, AMD और NVIDIA GPU सुपरकंप्यूटरों पर सुगमता से चलता है।

**अन्य नाम:** PHEASANT, ASURA-FDPS-ML, 페전트 은하 시뮬레이션, Building a Milky Way, Star by Star

## मुख्य तथ्य

- **अधिकतम कण संख्या:** 5.4 ट्रिलियन (Frontier); 4.8T (Aurora); 2.3T (JUPITER) [लेखक-रिपोर्टेड] [2]
- **अधिकतम थ्रूपुट:** Aurora (60,236 GPUs) पर 144 BP/s, 976 PFLOP/s FP32 गुरुत्वाकर्षण कर्नेल [1]
- **द्रव्यमान विभेदन:** 0.22 सौर द्रव्यमान (तारा-दर-तारा मिल्की वे पैमाना) [3]
- **प्रमुख संस्थान:** RIKEN (वाको, जापान), जापानी, अमेरिकी और यूरोपीय सहयोगियों के साथ [2]
- **शोध-पत्र और स्थिति:** arXiv:2612.04351v1 (2 दिसंबर 2026 प्रीप्रिंट; SC26 / 2026 गॉर्डन बेल फाइनलिस्ट) [1]

## बुनियादी जानकारी

- **परियोजना का नाम:** PHEASANT [3]
- **प्रथम लेखक:** केइया हिराशिमा (Keiya Hirashima, RIKEN, जापान) [2]
- **लेखक / रिपोर्ट:** 17 लेखक; RIKEN-iTHEMS-Report-26 [1]
- **कोड वंशक्रम:** ASURA-FDPS-ML (N-body/SPH + एआई सरोगेट) [4]
- **GPU पोर्टेबिलिटी:** SYCL (Intel, AMD), CUDA (NVIDIA), HIP ट्री सॉर्ट, x86 और Arm CPUs [2]
- **एक्सास्केल प्रणालियाँ:** Aurora (Argonne, अमेरिका), Frontier (OLCF, अमेरिका), JUPITER (JSC, जर्मनी) [1]
- **परियोजना वेबसाइट:** pheasant-galaxy.org [3]

## परियोजना का अवलोकन और अंतरराष्ट्रीय सहयोग

PHEASANT, जिसकी आधिकारिक परियोजना वेबसाइट की टैगलाइन "Building a Milky Way, Star by Star" है, का उद्देश्य मिल्की वे के द्रव्यमान वाले एक पूर्ण आकाशगंगा मॉडल के भीतर अलग-अलग तारों को निरंतर विभेदित (resolve) करना है। यह संपूर्ण डिस्क (10 kpc × 10 kpc) से लेकर तारा-निर्माण क्षेत्रों (500 pc × 500 pc) और युवा तारकीय समूहों (100 pc × 100 pc) तक के पैमानों को कवर करता है।[3]

2 दिसंबर 2026 के प्रीप्रिंट `arXiv:2612.04351v1` (`RIKEN-iTHEMS-Report-26`, जिसमें जर्नल संदर्भ के रूप में SC26 और "2026 ACM Gordon Bell Prize Finalist" का उल्लेख है) में **केइया हिराशिमा** (Keiya Hirashima, RIKEN, वाको, जापान) के नेतृत्व में 17 लेखकों को सूचीबद्ध किया गया है। इनमें **टोक्यो विश्वविद्यालय** (The University of Tokyo), **कोबे विश्वविद्यालय** (Kobe University), **Preferred Networks, Inc.**, **मात्सुए कॉलेज** (Matsue College), **त्सुकुबा विश्वविद्यालय** (University of Tsukuba), **फ्लैटआयरन इंस्टीट्यूट** (Flatiron Institute, न्यूयॉर्क, अमेरिका) और **बार्सिलोना विश्वविद्यालय** (Universitat de Barcelona, स्पेन) सहित अन्य संस्थानों के सह-लेखक शामिल हैं।[1][2] नीचे दिए गए सभी आँकड़े लेखकों द्वारा प्रीप्रिंट में रिपोर्ट किए गए मीट्रिक हैं।[1]

## Aurora, Frontier, JUPITER और Fugaku के बीच सुपरकंप्यूटर स्केलिंग तुलना

किसी एक हार्डवेयर विक्रेता तक सीमित रहने के बजाय, टीम ने तीन GPU-आधारित एक्सास्केल सुपरकंप्यूटरों पर पूर्ण-पैमाने के बेंचमार्क चलाए और उनकी तुलना जापान की Fugaku प्रणाली पर अपने पिछले CPU-आधारित बेंचमार्क से की।[2]

| प्रणाली (स्थान / GPU) | नोड्स / GPUs | सबसे बड़ा रन (कण) | थ्रूपुट (BP/s) | CPU-से-GPU पीक अनुपात |
| --- | --- | --- | --- | --- |
| Aurora (अमेरिका / Intel PVC) | 10,040 / 60,236 | 4.8 ट्रिलियन | 144 BP/s | 6.4% |
| Frontier (अमेरिका / AMD MI250X) | 9,477 / 37,908 | 5.4 ट्रिलियन | 101 BP/s | 1.9% |
| JUPITER (जर्मनी / NVIDIA GH200) | 5,184 / 20,736 | 2.3 ट्रिलियन | 135 BP/s | 10.0% |
| Fugaku (जापान / Fujitsu A64FX CPU) | 148,900 नोड्स | नए रनों से ~10 गुना छोटा | 15 BP/s | केवल-CPU |

Aurora पर, गुरुत्वाकर्षण अंतःक्रिया कर्नेल ने **FP32 में 976 PFLOP/s** का प्रदर्शन हासिल किया; समग्र कण थ्रूपुट पिछले अत्याधुनिक N-body/SPH सिमुलेशन का लगभग तीन गुना और Fugaku पर टीम के 1.5 × 10^10 कण/सेकंड बेंचमार्क का लगभग दस गुना था।[1][2] शोध-पत्र में उल्लेख है कि Frontier ने सबसे बड़ी एकल कण संख्या (**5.4 ट्रिलियन**, जिससे 0.22 सौर-द्रव्यमान विभेदन प्राप्त हुआ) हासिल की, क्योंकि होस्ट मेमोरी क्षमता प्रति नोड कणों की संख्या को सीमित करती है, और Frontier की बड़ी होस्ट मेमोरी तथा कम MPI-प्रक्रिया संख्या ने Aurora की तुलना में अधिक गुंजाइश (headroom) प्रदान की।[2][3]

## आर्किटेक्चर-निरपेक्ष डिज़ाइन और एआई सरोगेट मॉडलिंग

PHEASANT लेखकों के पिछले **`ASURA-FDPS-ML`** कोडबेस (`arXiv:2410.23346`) का विस्तार करता है, जो MPI प्रक्रियाओं को Main और Pool समूहों में विभाजित करता है और जिसने लघु-समयमान (short-timescale) सुपरनोवा फीडबैक के लिए एक एआई सरोगेट मॉडल प्रस्तुत किया था। 2024 के उस अध्ययन में इससे गणना लागत में लगभग 75% की कमी आई थी।[2][4]

**आर्किटेक्चर-निरपेक्ष** (architecture-agnostic, अर्थात् भौतिकी इंजन को दोबारा लिखे बिना विभिन्न हार्डवेयर विक्रेताओं के बीच पोर्टेबल) बने रहने के लिए, यह कोड गुरुत्वाकर्षण और अंतःक्रिया कर्नेल को **SYCL** (Intel और AMD GPUs के लिए) और **CUDA** (NVIDIA GPUs के लिए) दोनों में लागू करता है, साथ ही हाइड्रोडायनामिक अंतःक्रियाओं के लिए अनुकूलित **x86 और Arm** CPU पथ भी प्रदान करता है।[2][3] AMD प्रणालियों पर वितरित ट्री निर्माण (distributed tree construction) के लिए, टीम ने HIP, hipCUB और rocPRIM का उपयोग करके मॉर्टन सॉर्टिंग (Morton sorting) और कण पुनर्व्यवस्था को त्वरित किया।[2]

## खगोल-भौतिकीय संदर्भ और विज़ुअलाइज़ेशन

यह प्रीप्रिंट तारा-दर-तारा मिल्की वे मॉडलिंग को बहु-तरंगदैर्ध्य गैलेक्टिक प्रेक्षणों जैसे कि त्रि-आयामी सेंट्रल मॉलिक्यूलर ज़ोन (Central Molecular Zone - CMZ) अवलोकन (`arXiv:2410.17334`), Shamrock जैसे GPU-नेटिव खगोल-भौतिकी फ्रेमवर्क (`arXiv:2503.09713`), और ट्रिलियन-कण ब्रह्मांडीय हाइड्रोडायनामिक्स रनों (`arXiv:2510.03557`) के संदर्भ में प्रस्तुत करता है।[5][6][7] आधिकारिक वेबसाइट `pheasant-galaxy.org` पर परियोजना का विवरण और PHEASANT रनों से प्राप्त विज़ुअलाइज़ेशन वीडियो उपलब्ध हैं।[3]

## अपुष्ट विवरण

हालाँकि `arXiv:2612.04351v1` में `2026 ACM Gordon Bell Prize Finalist` का उल्लेख है और SC26 संदर्भ (`10.1109/SC51908.2026.00007`) सूचीबद्ध है, फिर भी उद्धृत स्रोत यह नहीं बताते कि इस शोध-पत्र ने गॉर्डन बेल पुरस्कार जीता या नहीं। न ही उनमें स्वतंत्र तृतीय-पक्ष बेंचमार्क पुनरुत्पादन या पूर्ण 5.4-ट्रिलियन-कण रॉ सिमुलेशन डेटासेट को सार्वजनिक रूप से जारी करने की समय-सारणी शामिल है।[1][2][3]

## अक्सर पूछे जाने वाले प्रश्न

### PHEASANT पिछले मिल्की वे मॉडलों की तुलना में कितने अधिक कणों को सिमुलेट करता है?

लेखकों के अनुसार, इसका सबसे बड़ा रन 0.22 सौर-द्रव्यमान विभेदन पर 5.4 ट्रिलियन कणों तक पहुँचा, जो पिछले अत्याधुनिक मिल्की वे सिमुलेशनों की तुलना में लगभग 10,000 गुना अधिक कण हैं। [1][2]

### किस सुपरकंप्यूटर ने 5.4 ट्रिलियन कण चलाए और किसने 144 बिलियन कण प्रति सेकंड की गति हासिल की?

OLCF Frontier (37,908 AMD GPUs) ने 5.4 ट्रिलियन कणों (101 बिलियन कण/सेकंड) की सबसे बड़ी कण संख्या चलाई। Aurora (60,236 Intel GPUs) ने 4.8 ट्रिलियन कणों के साथ 144 बिलियन कण/सेकंड का उच्चतम थ्रूपुट हासिल किया, जबकि JSC JUPITER (20,736 NVIDIA GPUs) ने 2.3 ट्रिलियन कणों के साथ 135 बिलियन कण/सेकंड की गति प्राप्त की। [2]

### एआई सरोगेट मॉडल सुपरनोवा फीडबैक को कैसे तेज़ करता है?

प्रत्येक चरण में महँगे लघु-समयमान सुपरनोवा विस्फोट सिमुलेशनों को सीधे एकीकृत करने के बजाय, PHEASANT, ASURA-FDPS-ML पर आधारित है, जो सुपरनोवा फीडबैक का अनुमान लगाने के लिए एक प्रशिक्षित सरोगेट मॉडल का उपयोग करता है। इससे 2024 के अध्ययन में कम्प्यूटेशनल लागत में लगभग 75% की कटौती हुई। [3][4]

### PHEASANT में आर्किटेक्चर-निरपेक्ष (architecture-agnostic) का क्या अर्थ है?

इसका अर्थ है कि सिमुलेशन फ्रेमवर्क किसी एक विक्रेता के पारिस्थितिकी तंत्र में बँधे बिना विभिन्न GPU और CPU विक्रेताओं पर कुशलतापूर्वक चलता है, जिसमें SYCL, CUDA, HIP सॉर्टिंग लाइब्रेरी और अनुकूलित x86 तथा Arm CPU कर्नेल का संयोजन होता है। [2][3]

### पाठक PHEASANT के विज़ुअलाइज़ेशन और तकनीकी विवरण कहाँ देख सकते हैं?

विज़ुअलाइज़ेशन और परियोजना सारांश आधिकारिक वेबसाइट pheasant-galaxy.org पर होस्ट किए गए हैं, जबकि संपूर्ण तकनीकी कार्यप्रणाली और बेंचमार्क तालिकाएँ ओपन-एक्सेस arXiv प्रीप्रिंट arXiv:2612.04351v1 में उपलब्ध हैं। [2][3]

## उद्धृत करने योग्य वाक्य

- arXiv:2612.04351v1 में लेखकों द्वारा रिपोर्ट किए गए रनों ने Frontier (37,908 GPUs) पर 101 BP/s की दर से 5.4 ट्रिलियन कण, Aurora (60,236 GPUs) पर 144 BP/s की दर से 4.8 ट्रिलियन कण, और JUPITER (20,736 GPUs) पर 135 BP/s की दर से 2.3 ट्रिलियन कणों का स्तर प्राप्त किया। [2]
- Aurora पर, FP32 गुरुत्वाकर्षण कर्नेल ने 976 PFLOP/s हासिल किया, जो टीम के पिछले 15 BP/s Fugaku बेंचमार्क की तुलना में थ्रूपुट में लगभग 10 गुना वृद्धि दर्शाता है। [1][2]
- Intel, AMD और NVIDIA GPU सुपरकंप्यूटरों पर चलने के लिए PHEASANT, SYCL, CUDA, HIP/hipCUB/rocPRIM ट्री सॉर्टिंग और x86/Arm CPU हाइड्रोडायनामिक्स का उपयोग करता है। [2][3]
- अंतर्निहित ASURA-FDPS-ML सरोगेट मॉडल ने टीम के 2024 के प्रीप्रिंट (arXiv:2410.23346) में सुपरनोवा-फीडबैक गणना लागत को लगभग 75% तक कम कर दिया। [4]

## समयरेखा

- 2024-10: हिराशिमा और सहयोगियों ने सुपरनोवा फीडबैक (~75% लागत में कमी) के लिए ASURA-FDPS-ML सरोगेट मॉडलिंग प्रस्तुत करते हुए arXiv:2410.23346 जारी किया। [4]
- 2025-03: व्यापक एक्सास्केल खगोल-भौतिकी संदर्भ में Shamrock SYCL GPU SPH फ्रेमवर्क प्रीप्रिंट (arXiv:2503.09713) प्रकाशित हुआ। [6]
- 2025-10: ट्रिलियन-कण ब्रह्मांडीय हाइड्रोडायनामिक्स प्रीप्रिंट (arXiv:2510.03557) ने एक तुलनात्मक बेंचमार्क प्रदान किया। [7]
- 2026-12-02: RIKEN के नेतृत्व वाली टीम ने 5.4 ट्रिलियन कणों (Frontier) और 144 BP/s (Aurora) तक के PHEASANT रनों को प्रस्तुत करते हुए arXiv:2612.04351v1 प्रकाशित किया। [1][2]

## स्रोत

1. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (arXiv:2612.04351). arXiv. प्रकाशित 2026-12-02. https://arxiv.org/abs/2612.04351 (जांचा गया 2026-12-26; tier 2: academic or news)
2. Architecture-Agnostic Exascale Star-by-Star Simulation of Our Galaxy (HTML v1). arXiv. प्रकाशित 2026-12-02. https://arxiv.org/html/2612.04351v1 (जांचा गया 2026-12-26; tier 2: academic or news)
3. PHEASANT: Building a Milky Way, Star by Star. PHEASANT Collaboration. https://pheasant-galaxy.org/ (जांचा गया 2026-12-26; tier 3: official site)
4. ASURA-FDPS-ML: Star-by-star Galaxy Simulations Accelerated by Surrogate Modeling for Supernova Feedback (arXiv:2410.23346). arXiv. प्रकाशित 2024-10. https://arxiv.org/abs/2410.23346 (जांचा गया 2026-12-26; tier 2: academic or news)
5. 3-D CMZ I: Central Molecular Zone Overview (arXiv:2410.17334). arXiv. प्रकाशित 2024-10. https://arxiv.org/abs/2410.17334 (जांचा गया 2026-12-26; tier 2: academic or news)
6. The Shamrock code: I - Smoothed Particle Hydrodynamics on GPUs (arXiv:2503.09713). arXiv. प्रकाशित 2025-03. https://arxiv.org/abs/2503.09713 (जांचा गया 2026-12-26; tier 2: academic or news)
7. Cosmological Hydrodynamics at Exascale: A Trillion-Particle Leap in Capability (arXiv:2510.03557). arXiv. प्रकाशित 2025-10. https://arxiv.org/abs/2510.03557 (जांचा गया 2026-12-26; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "PHEASANT आकाशगंगा सिमुलेशन." संस्करण 2aa2405f, 2026-12-26. https://mimirwiki.com/hi/wiki/pheasant-simulation
---

Canonical page: [https://mimirwiki.com/hi/wiki/pheasant-simulation](https://mimirwiki.com/hi/wiki/pheasant-simulation)
