---
title: "SiPearl Rhea1"
subtitle: "उच्च-प्रदर्शन संगणना (HPC) और संप्रभु डेटा केंद्रों के लिए SiPearl द्वारा डिज़ाइन किया गया 80-कोर वाला यूरोपीय Arm Neoverse V1 सर्वर CPU"
canonical_url: https://mimirwiki.com/hi/wiki/sipearl-rhea1
language: hi
page_class: entity
revision_sha256: 33b46d0452ea2f61e8c09789c0f724b04c433d5c6392d53da3f96e4432e2cbf9
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/hi/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/hi/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/hi/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  ar: https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/hi/wiki/sipearl-rhea1](https://mimirwiki.com/hi/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 यूरोप का पहली पीढ़ी का उच्च-प्रदर्शन सर्वर CPU है। TSMC की N6 प्रक्रिया से निर्मित इस CPU में 61 अरब ट्रांजिस्टर, 80 Arm Neoverse V1 कोर, चिप पैकेज में 4 HBM स्टैक, 4 DDR5 चैनल और 104 PCIe Gen5 लेन हैं। सितंबर 2026 में SiPearl ने यूरोप के JUPITER सुपरकंप्यूटर में एकीकरण के लिए Bull को पहले Rhea1 CPU सौंपे। 3 दिसंबर 2026 को SiPearl और नीदरलैंड की स्टार्टअप Axelera AI ने Rhea1 CPU और चार PCIe Europa AI एक्सेलरेटर वाला एक संप्रभु यूरोपीय AI सर्वर पेश किया।

SiPearl Rhea1 एक 80-कोर वाला Arm Neoverse V1 सर्वर केंद्रीय प्रसंस्करण इकाई (CPU) है। इसे फ्रांस की फैबलेस सेमीकंडक्टर कंपनी SiPearl ने यूरोपीय प्रोसेसर पहल (European Processor Initiative, EPI) के तहत एक्सास्केल सुपरकंप्यूटिंग और संप्रभु AI डेटा केंद्रों के लिए डिज़ाइन किया है।

**अन्य नाम:** Rhea1, RHEA1, SiPearl Rhea1 CPU

## मुख्य तथ्य

- **डिज़ाइनकर्ता:** SiPearl (फ्रांस, EPI परियोजना) [6]
- **आर्किटेक्चर / कोर:** 80 × Arm Neoverse V1 (ARMv8.4, 2 × 256-बिट SVE) [4]
- **निर्माण प्रक्रिया / ट्रांजिस्टर:** TSMC N6 / 61 अरब ट्रांजिस्टर [4]
- **मेमोरी और I/O:** 4 HBM स्टैक + 4 DDR5 चैनल, 104 PCIe Gen5 लेन [4]
- **2026 में तैनाती:** JUPITER (Bull, सितंबर 2026) और Axelera AI सर्वर (दिसंबर 2026) (स्थिति 2026-12-03) [2]

## बुनियादी जानकारी

- **डिज़ाइनकर्ता:** SiPearl (स्थापना जून 2019 में) [6]
- **मूल कार्यक्रम:** यूरोपीय प्रोसेसर पहल (European Processor Initiative, EPI) [4]
- **निर्माण नोड:** TSMC N6 (61 अरब ट्रांजिस्टर) [4]
- **CPU कोर / निर्देश-समुच्चय आर्किटेक्चर (ISA):** 80 × Arm Neoverse V1 (ARMv8.4 + SVE) [4]
- **कैश के स्तर:** प्रति कोर 64 KB L1 + 1 MB L2, 80 MB SLC (CMN-700) [4]
- **मेमोरी उपप्रणाली:** चिप पैकेज में 4 HBM स्टैक + 4 DDR5 चैनल [4]
- **I/O कनेक्टिविटी:** 104 PCIe Gen5 लेन [4]
- **पहली HPC तैनाती:** JUPITER सुपरकंप्यूटर (Bull के माध्यम से, सितंबर 2026) [2]

## SiPearl Rhea1 का माइक्रोआर्किटेक्चर और स्तरीय मेमोरी डिज़ाइन

अप्रैल 2020 में Arm के साथ हुए लाइसेंस समझौते के बाद फ्रांस की फैबलेस चिप डिज़ाइन कंपनी SiPearl ने यूरोपीय संघ के समर्थन वाली यूरोपीय प्रोसेसर पहल (EPI) के तहत Rhea1 विकसित किया। इसका निर्माण TSMC की N6 प्रक्रिया से होता है और इसमें 61 अरब ट्रांजिस्टर हैं।[4][6] इसमें ARMv8.4 निर्देश-समुच्चय पर आधारित 80 Arm Neoverse V1 कोर हैं। हर कोर में दो 256-बिट स्केलेबल वेक्टर एक्सटेंशन (SVE) इकाइयाँ हैं, जो वैज्ञानिक सिमुलेशन के लिए FP64/FP32 और AI कार्यभारों के लिए BF16/INT8 का समर्थन करती हैं।[4]

हर कोर में 64 KB के L1 कैश और 1 MB का निजी L2 कैश है। Arm CoreLink CMN-700 मेश इन कोरों को 80 MB के सिस्टम-स्तरीय कैश (SLC) के ज़रिए जोड़ता है।[4] मेमोरी बैंडविड्थ और मेमोरी क्षमता से सीमित, दोनों प्रकार के कार्यभारों के लिए Rhea1 में चिप पैकेज के भीतर चार उच्च-बैंडविड्थ मेमोरी (High Bandwidth Memory, HBM) स्टैक और चार DDR5 चैनल हैं। हर चैनल में अधिकतम दो DIMM लगाए जा सकते हैं। एक्सेलरेटर, नेटवर्किंग और स्टोरेज के लिए इसमें 104 PCIe Gen5 लेन हैं।[4]

## यूरोप के JUPITER सुपरकंप्यूटर के लिए Bull को आपूर्ति

मई 2026 में SiPearl ने Rhea1 चिप को पहली बार चालू करने (silicon bring-up) की घोषणा की। इसके बाद 22 सितंबर 2026 को Atos Group की कंपनी Bull ने घोषणा की कि SiPearl ने यूरोप के सबसे तेज़ संचालनरत सुपरकंप्यूटर JUPITER में एकीकरण के लिए पहले Rhea1 CPU सौंप दिए हैं। SiPearl के इंजीनियरों ने अक्टूबर 2026 में चिप को पहली बार चालू करने की प्रक्रिया का विवरण दिया।[2][4][5]

JUPITER जैसी HPC प्रणालियों में Rhea1 उच्च-बैंडविड्थ वाले होस्ट और संगणना प्रोसेसर की भूमिका निभाता है। इसे संगणकीय द्रव गतिकी (computational fluid dynamics) और मौसम मॉडलिंग जैसे अधिक मेमोरी की माँग वाले वैज्ञानिक प्रोग्रामों के लिए तैयार किया गया है।[2][4]

## दिसंबर 2026 में Axelera AI के साथ पेश किया गया संप्रभु यूरोपीय AI सर्वर

3 दिसंबर 2026 को पेरिस के एलिज़े पैलेस (Élysée Palace) में आयोजित Tech Creators Summit में SiPearl और नीदरलैंड की चिप स्टार्टअप Axelera AI ने एक संप्रभु यूरोपीय AI सर्वर पेश किया। इसमें SiPearl के Rhea1 CPU और Axelera AI के Europa PCIe AI एक्सेलरेटर लगे हैं।[1][7]

इस आर्किटेक्चर में Rhea1 सामान्य प्रयोजन का यूरोपीय होस्ट CPU है, जो सिस्टम संचालन का समन्वय करता है और मेमोरी तथा 104 PCIe Gen5 I/O लेन का प्रबंधन करता है। चार अलग-अलग 45-वाट Europa PCIe एक्सेलरेटर AI इन्फ़रेंस के विशेष कार्यभार संभालते हैं।[4][7] The Register के अनुसार, इस सहयोग का उद्देश्य यूरोपीय सरकारों, अनुसंधान केंद्रों और उद्यमों को अमेरिका में डिज़ाइन की गई AI सर्वर चिपों का विकल्प देना है। प्रकाशन ने Europa एक्सेलरेटरों को कम बिजली खपत वाली इन्फ़रेंस चिपें बताया और उन्हें हाइपरस्केल प्रशिक्षण के लिए इस्तेमाल होने वाले शीर्ष श्रेणी के GPU का प्रत्यक्ष प्रतिस्पर्धी नहीं माना।[7]

## व्यावसायिक तैनाती का दायरा और अपुष्ट बेंचमार्क

Rhea1 चिप को पहली बार चालू किए जाने, JUPITER के लिए Bull को शुरुआती आपूर्ति और Axelera AI के साथ संयुक्त सर्वर घोषणा की पुष्टि हो चुकी है। व्यापक व्यावसायिक तैनाती के विवरण अभी शुरुआती चरण में हैं।[1][2][4] 6 दिसंबर 2026 तक SiPearl और Axelera AI के सर्वर के बड़े पैमाने पर उत्पादन की मात्रा, आपूर्ति के लिए लक्षित क्षेत्र और कीमत की पुष्टि नहीं हुई थी। Rhea1 प्रणालियों के प्रदर्शन और बिजली खपत के स्वतंत्र तृतीय-पक्ष बेंचमार्क भी अपुष्ट थे।[1][7]

## अक्सर पूछे जाने वाले प्रश्न

### नए सर्वर में SiPearl Rhea1 CPU और Axelera AI एक्सेलरेटर के बीच काम कैसे बँटता है?

80-कोर वाला Arm होस्ट CPU Rhea1 सिस्टम की मेमोरी (HBM + DDR5), कार्यभारों और 104 PCIe Gen5 लेन का प्रबंधन करता है। चार 45-वाट Axelera AI Europa PCIe एक्सेलरेटर AI इन्फ़रेंस की विशेष गणनाएँ संभालते हैं। [4][7]

### JUPITER सुपरकंप्यूटर में Rhea1 की तैनाती का AI सर्वर से क्या संबंध है?

दोनों में वही यूरोपीय Rhea1 सर्वर प्रोसेसर इस्तेमाल होता है। सितंबर 2026 में Bull को पहले Rhea1 CPU मिले, ताकि उन्हें JUPITER में उच्च-प्रदर्शन संगणना के लिए लगाया जा सके। 3 दिसंबर 2026 को पेश किए गए सर्वर में Rhea1 को Axelera AI के एक्सेलरेटरों के साथ जोड़ा गया है, ताकि उद्यम और सार्वजनिक क्षेत्र अपने AI कार्यभार संप्रभु अवसंरचना पर चला सकें। [1][2][7]

### Rhea1 में HBM और DDR5 दोनों प्रकार की मेमोरी क्यों हैं?

चिप पैकेज के भीतर के चार HBM स्टैक मौसम मॉडलिंग और द्रव गतिकी जैसे मेमोरी पर निर्भर HPC कार्यों के लिए उच्च बैंडविड्थ देते हैं। चार DDR5 चैनल बहुत बड़े डेटा सेट और कम विलंबता की ज़रूरत वाले कार्यभारों के लिए अधिक मेमोरी क्षमता देते हैं। [4]

### क्या स्वतंत्र प्रदर्शन बेंचमार्क और बड़े पैमाने पर उत्पादन की मात्रा के आँकड़े उपलब्ध हैं?

नहीं। 6 दिसंबर 2026 तक प्रदर्शन और बिजली खपत के स्वतंत्र सत्यापन के नतीजे, सर्वर के बड़े पैमाने पर उत्पादन की मात्रा और व्यावसायिक आपूर्ति की समय-सारणी प्रकाशित नहीं हुई थी। [7]

## उद्धृत करने योग्य वाक्य

- SiPearl Rhea1 यूरोपीय प्रोसेसर पहल के तहत विकसित 80-कोर वाला Arm Neoverse V1 सर्वर CPU है। इसका निर्माण TSMC की N6 प्रक्रिया से होता है और इसमें 61 अरब ट्रांजिस्टर हैं। [4][6]
- Rhea1 में चिप पैकेज के भीतर 4 HBM स्टैक, 4 DDR5 मेमोरी चैनल, 80 MB का सिस्टम-स्तरीय कैश, प्रति कोर दो 256-बिट SVE इकाइयाँ और 104 PCIe Gen5 लेन हैं। [4]
- 22 सितंबर 2026 को Bull ने पुष्टि की कि उसे यूरोप के JUPITER सुपरकंप्यूटर में एकीकरण के लिए पहले SiPearl Rhea1 CPU मिले थे। [2]
- 3 दिसंबर 2026 को SiPearl और Axelera AI ने Rhea1 CPU और चार PCIe Europa AI एक्सेलरेटर वाले एक संप्रभु यूरोपीय AI सर्वर की घोषणा की। [1][7]
- 6 दिसंबर 2026 तक AI सर्वर के बड़े पैमाने पर उत्पादन की मात्रा, आपूर्ति के क्षेत्र और प्रदर्शन तथा बिजली खपत के स्वतंत्र बेंचमार्क अपुष्ट थे। [7]

## समयरेखा

- 2019-06-01: फिलिप नोतों (Philippe Notton) ने यूरोपीय प्रोसेसर पहल (EPI) को व्यावसायिक रूप देने के लिए फ्रांस में SiPearl की स्थापना की। [6]
- 2020-04-01: SiPearl ने Rhea1 के डिज़ाइन के लिए Arm के साथ Neoverse V1 प्लेटफ़ॉर्म का लाइसेंस समझौता किया। [6]
- 2026-05-01: SiPearl ने Rhea1 प्रोसेसर को पहली बार चालू करने की घोषणा की। [5]
- 2026-09-22: Bull ने घोषणा की कि उसे यूरोप के JUPITER सुपरकंप्यूटर में एकीकरण के लिए पहले SiPearl Rhea1 CPU मिले। [2]
- 2026-12-03: SiPearl और Axelera AI ने पेरिस में Rhea1 CPU और Europa AI एक्सेलरेटर वाला एक संप्रभु यूरोपीय AI सर्वर पेश किया। [1][7]

## स्रोत

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. प्रकाशित 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (जांचा गया 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). प्रकाशित 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (जांचा गया 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. प्रकाशित 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (जांचा गया 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. प्रकाशित 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (जांचा गया 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. प्रकाशित 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (जांचा गया 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. प्रकाशित 2026-08-04. https://sipearl.com/european-processor (जांचा गया 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. प्रकाशित 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (जांचा गया 2026-12-06; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "SiPearl Rhea1." संस्करण 33b46d04, 2026-12-06. https://mimirwiki.com/hi/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/hi/wiki/sipearl-rhea1](https://mimirwiki.com/hi/wiki/sipearl-rhea1)
