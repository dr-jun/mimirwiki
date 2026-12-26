---
title: "SVT-AV2 (Scalable Video Technology for AV2)"
subtitle: "AOMedia AV2 वीडियो फ़ॉर्मेट के लिए ओपन-सोर्स BSD-3-Clause-Clear सॉफ़्टवेयर एनकोडर, जिसका पहला आधिकारिक v0.1 रिलीज़ दिसंबर 2026 में जारी हुआ"
canonical_url: https://mimirwiki.com/hi/wiki/svt-av2
language: hi
page_class: entity
revision_sha256: d54594100eee34748fc2b901f7b352eec6d144e4ac92b41fde28b641dd50bd13
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/hi/wiki/svt-av2.md
  txt: https://mimirwiki.com/hi/wiki/svt-av2.txt
  json: https://mimirwiki.com/hi/wiki/svt-av2.json
  jsonld: https://mimirwiki.com/hi/wiki/svt-av2.jsonld
translations:
  en: https://mimirwiki.com/wiki/svt-av2
  ko: https://mimirwiki.com/ko/wiki/svt-av2
  ja: https://mimirwiki.com/ja/wiki/svt-av2
  zh: https://mimirwiki.com/zh/wiki/svt-av2
  es: https://mimirwiki.com/es/wiki/svt-av2
  de: https://mimirwiki.com/de/wiki/svt-av2
  fr: https://mimirwiki.com/fr/wiki/svt-av2
  pt: https://mimirwiki.com/pt/wiki/svt-av2
  ru: https://mimirwiki.com/ru/wiki/svt-av2
  it: https://mimirwiki.com/it/wiki/svt-av2
  ar: https://mimirwiki.com/ar/wiki/svt-av2
---

> Canonical page: [https://mimirwiki.com/hi/wiki/svt-av2](https://mimirwiki.com/hi/wiki/svt-av2)

# SVT-AV2 (Scalable Video Technology for AV2)

> 28 मई 2026 को AOMedia द्वारा AV2 v1.0.0 विनिर्देश और libavm संदर्भ कोड जारी किए जाने के बाद, SVT-AV2 रिपॉज़िटरी (26 मार्च 2026 को निर्मित) दिसंबर 2026 में सार्वजनिक परीक्षण हेतु उपलब्ध हुई और इसका पहला आधिकारिक संस्करण v0.1 (कमिट 3864e44) 22 दिसंबर 2026 को टैग तथा 25 दिसंबर 2026 (01:19 UTC) को GitHub पर प्रकाशित हुआ। SVT-AV2 v0.1 8-बिट और 10-बिट YUV/Y4M इनपुट, MRS (-2) से M5 (डिफ़ॉल्ट M5) तक के प्रीसेट और मल्टी-व्यू कोडिंग (2 से 4 व्यू) के साथ रैंडम-एक्सेस (VOD) एनकोडिंग का समर्थन करता है, जो libavm v1.0.0 के विरुद्ध बिट-सटीक रूप से सत्यापित IVF या रॉ OBU आउटपुट उत्पन्न करता है। 26 दिसंबर 2026 तक इस पर 250 GitHub स्टार्स, 18 फ़ोर्क्स और 27 ओपन इश्यू थे; फ़िल्म ग्रेन सिंथेसिस, HDR मेटाडेटा, रियल-टाइम मोड और लॉसलेस कोडिंग अभी समर्थित नहीं हैं। स्वतंत्र BD-rate और गति बेंचमार्क अभी अपुष्ट हैं।

SVT-AV2 (Scalable Video Technology for AV2) एलायंस फ़ॉर ओपन मीडिया (Alliance for Open Media, AOMedia) के AV2 वीडियो कोडिंग विनिर्देश (specification) के लिए एक ओपन-सोर्स सॉफ़्टवेयर वीडियो एनकोडर है, जिसे AOMedia सॉफ़्टवेयर इम्प्लीमेंटेशन वर्किंग ग्रुप (SIWG) के तहत विकसित किया गया है। BSD 3-Clause Clear लाइसेंस के तहत वितरित यह सॉफ़्टवेयर SVT-AV1 आर्किटेक्चर पर आधारित है और svtav2 नाम से एक एनकोडर लाइब्रेरी तथा कमांड-लाइन टूल दोनों प्रदान करता है।

**अन्य नाम:** Scalable Video Technology for AV2, svtav2, AOMediaCodec/SVT-AV2, AV2 एनकोडर (AV2 encoder)

## मुख्य तथ्य

- **कार्य समूह (Working Group):** AOMedia सॉफ़्टवेयर इम्प्लीमेंटेशन वर्किंग ग्रुप (SIWG) [5]
- **लाइसेंस:** BSD 3-Clause Clear License + AOMedia Patent License 1.0 [6]
- **पहला आधिकारिक रिलीज़:** v0.1 (22 दिसंबर 2026 को टैग; 25 दिसंबर 2026 01:19 UTC को प्रकाशित; कमिट 3864e44) [3]
- **बाइनरी / लाइब्रेरी का नाम:** svtav2 (CLI और एनकोडर लाइब्रेरी) [1]
- **GitHub मेट्रिक्स:** 250 स्टार्स, 18 फ़ोर्क्स, 27 ओपन इश्यू (26 दिसंबर 2026 तक) (स्थिति 2026-12-26) [2]
- **अंतर्निहित कोडेक विनिर्देश:** AV2 v1.0.0 (AOMedia द्वारा 28 मई 2026 को जारी) [8]

## बुनियादी जानकारी

- **नाम:** SVT-AV2 (svtav2) [5]
- **संगठन:** Alliance for Open Media (SIWG) [5]
- **प्राथमिक भाषा:** C (x86-64 और AArch64 SIMD के साथ) [2]
- **लाइसेंस:** BSD 3-Clause Clear License [6]
- **रिपॉज़िटरी निर्माण:** 26 मार्च 2026 [2]
- **नवीनतम रिलीज़:** v0.1 (टैग 2026-12-22; प्रकाशित 2026-12-25) [4]
- **बिटस्ट्रीम संदर्भ:** libavm v1.0.0 (AV2 विनिर्देश) [5]
- **प्लेटफ़ॉर्म (CI):** Linux, macOS, Windows (64-बिट x86-64 और AArch64) [7]

## SVT-AV1 और AV2 विनिर्देश के साथ संबंध

SVT-AV2 मल्टी-थ्रेडेड, प्रोसेस-आधारित स्केलेबल वीडियो टेक्नोलॉजी (Scalable Video Technology, SVT) आर्किटेक्चर पर AOMedia के अगली पीढ़ी के **AV2** वीडियो कोडिंग फ़ॉर्मेट को लागू करता है, जो SVT-AV1 (Intel द्वारा Netflix के साथ स्थापित और अगस्त 2020 में AOMedia SIWG द्वारा अपनाया गया) से विरासत में मिला है।[5] AOMedia ने **28 मई 2026** को **AV2 Bitstream & Decoding Process Specification v1.0.0** और इसका `avm` संदर्भ सॉफ़्टवेयर जारी किया, जिसमें उच्च संपीड़न दक्षता (compression efficiency), स्ट्रीमिंग, ब्रॉडकास्टिंग, वीडियो कॉन्फ़्रेंसिंग, AR/VR, स्प्लिट-स्क्रीन डिलीवरी और बेहतर स्क्रीन कंटेंट हैंडलिंग से जुड़े लक्ष्यों को रेखांकित किया गया।[8][9]

प्रोडक्शन VOD, रियल-टाइम कम्युनिकेशन (RTC), लाइव स्ट्रीमिंग और स्थिर छवियों (still images) को लक्षित करते हुए, SVT-AV2 अपनी एनकोडर लाइब्रेरी और कमांड-लाइन एप्लिकेशन दोनों को `svtav2` नाम से जारी करता है।[5] Phoronix की स्वतंत्र तकनीकी कवरेज में उल्लेख किया गया कि Intel और सहयोगी संगठन एक औपचारिक AOMedia परियोजना के रूप में इसके विकास का नेतृत्व कर रहे हैं, और इसे SVT-AV1 के उत्तराधिकारी मार्ग के रूप में प्रस्तुत किया गया है।[10][11]

## दिसंबर 2026 v0.1 रिलीज़ और वर्तमान फ़ीचर दायरा

19 दिसंबर 2026 को रिपोर्ट किए गए `v0.1-rc2` जैसे प्रारंभिक रिलीज़ कैंडिडेट्स के बाद, `AOMediaCodec/SVT-AV2` ने अपना पहला आधिकारिक रिलीज़ **`v0.1`** प्रकाशित किया, जिसे 22 दिसंबर 2026 को टैग किया गया था (कमिट `3864e44`, Christopher Degawa द्वारा GPG-सत्यापित) और 25 दिसंबर 2026 को 01:19 UTC पर GitHub पर रिलीज़ किया गया।[3][4][11] `v0.1` के संपूर्ण चेंजलॉग में निम्नलिखित शामिल हैं:

- **एनकोडर (Encoder)**: वन-पास VBR बड़े फ़्रेम ओवरशूट के आकार के अनुसार अधिकतम q रेंज को विस्तृत करता है (#609); U/V गुणांक सहसंबंध (coefficient correlation) का उपयोग करते हुए क्रॉस-कम्पोनेंट ट्रांसफ़ॉर्म (Cross-component transform, CCTX) और इंटर सेकेंडरी ट्रांसफ़ॉर्म (Inter Secondary Transform, IST) के लिए अनुकूलन (#612)।[4]
- **Arm**: ऑप्टिकल-फ़्लो परिशोधन (optical-flow refinement) के लिए हाई-बिट-डेप्थ बाइक्यूबिक ग्रेडिएंट इंटरपोलेशन का Neon कार्यान्वयन जोड़ा गया (#611)।[4]
- **बिल्ड और CI (Build and CI)**: `avm` से `PATENTS` को पुनः आयात किया गया और `PATENTS.md` का नाम बदलकर `PATENTS` किया गया (#610); फ़ोर्क पुल रिक्वेस्ट बिल्ड्स सटीक PR हेड कमिट को चेक आउट करते हैं और कोन मोड (cone mode) में कम्पाइल एक्शन का पता लगाते हैं (#613)।[4]

रिपॉज़िटरी के README के अनुसार, `v0.1` `libavm v1.0.0` के विरुद्ध बिट-सटीक पुनर्निर्माण (bit-exact reconstruction) को सत्यापित करता है, प्रीसेट **MRS (-2), MR (-1), M0 से M5** (डिफ़ॉल्ट M5) के साथ **रैंडम-एक्सेस (VOD)** एनकोडिंग, CRF (डिफ़ॉल्ट), CQP, कैप्ड CRF और 1/2-पास VBR (केवल प्रायोगिक लो डिले में CBR) के माध्यम से रेट कंट्रोल, **8-बिट/10-बिट** रॉ YUV या Y4M इनपुट (4:2:0, 4:2:2, 4:4:4), **2 से 4 मल्टी-व्यू स्ट्रीम**, और IVF या रॉ OBU आउटपुट का समर्थन करता है।[5] जो सुविधाएँ **अभी समर्थित नहीं हैं**, उनमें फ़िल्म ग्रेन सिंथेसिस, HDR मेटाडेटा, कलर डिस्क्रिप्शन सिग्नलिंग, रीसाइज़/रेफ़रेंस स्केलिंग, स्विच फ़्रेम, लॉसलेस कोडिंग, सेगमेंटेशन (`--aq-mode 1`, ROI मैप्स), और रियल-टाइम (`--rtc`) मोड शामिल हैं; अपस्ट्रीम FFmpeg, GStreamer, HandBrake और libavif में अभी SVT-AV2 एकीकृत नहीं है (FFmpeg n9.0 के लिए `ffmpeg_plugin/` में एक पैच शृंखला मौजूद है)।[5][11]

## बिल्ड आवश्यकताएँ, SIMD समर्थन और लाइसेंसिंग

SVT-AV2 केवल 64-बिट प्लेटफ़ॉर्म पर CMake के साथ बिल्ड होता है (32-बिट टारगेट असमर्थित हैं); x86-64 बिल्ड के लिए NASM की भी आवश्यकता होती है।[5][7] कंटीन्यूअस इंटीग्रेशन (CI) में **Linux x86-64** (GCC, Clang), Apple Silicon और x86-64 पर **macOS** (Apple Clang), तथा **Windows x86-64** (Visual Studio 2019, MinGW-w64 GCC) शामिल हैं।[7]

रनटाइम CPU डिस्पैच समर्थित सबसे तेज़ SIMD कार्यान्वयन का चयन करता है: x86-64 पर **SSE2, SSSE3, SSE4.1, AVX2 और AVX-512**, तथा AArch64 पर **Neon** (RDM, DotProd, I8MM सहित), **SVE** और **SVE2**।[7] दस्तावेज़ीकरण में अधिक कोर के साथ AVX2 या Neon की अनुशंसा की गई है, और यह उल्लेख किया गया है कि रेज़ोल्यूशन, लुकअहेड और पैरेललिज़्म स्तर (`--lp`, 0 से 6) के आधार पर MRS से M0 तक के प्रीसेट छोटी क्लिप पर भी 1 GB से अधिक मेमोरी का उपभोग कर सकते हैं।[7]

यह एनकोडर **BSD 3-Clause Clear License** (कॉपीराइट 2021, Alliance for Open Media) के तहत लाइसेंस प्राप्त है, जो नोटिस आवश्यकताओं के साथ व्यावसायिक पुनर्वितरण की अनुमति देता है, जबकि BSD फ़ाइल के भीतर स्पष्ट रूप से **कोई प्रत्यक्ष या निहित पेटेंट लाइसेंस प्रदान नहीं करता है**; रिपॉज़िटरी के README में **Alliance for Open Media Patent License 1.0** के साथ इसके युग्मन का उल्लेख है।[5][6]

## रिपॉज़िटरी गतिविधि और अपुष्ट बिंदु

26 दिसंबर 2026 तक, `AOMediaCodec/SVT-AV2` के GitHub API स्नैपशॉट में **250 स्टार्स**, **18 फ़ोर्क्स**, **14 वॉचर्स** और **27 ओपन इश्यू** दर्ज किए गए (26 मार्च 2026 को निर्मित; प्राथमिक भाषा C)।[2] ध्यान देने योग्य है कि `README.md` में कहा गया है कि परियोजना वर्तमान में अधिकतम 10 पुल रिक्वेस्ट खुले रखती है और AOMedia की नीति के तहत सावधानीपूर्वक समीक्षित AI-सहायता प्राप्त योगदानों का स्वागत करती है।[5]

26 दिसंबर 2026 तक, SVT-AV2 `v0.1` की तुलना SVT-AV1 या `libavm` से करने वाले **कोई स्वतंत्र BD-rate संपीड़न दक्षता या एनकोडिंग-गति बेंचमार्क** प्रकाशित नहीं हुए थे (Phoronix ने उल्लेख किया कि प्रारंभिक CPU परीक्षण 25 दिसंबर को ही शुरू हो रहा था), और उद्धृत स्रोतों में **व्यावसायिक हार्डवेयर AV2 डिकोडर रोलआउट की समय-सीमाएँ** अभी अपुष्ट हैं।[5][10]

## अक्सर पूछे जाने वाले प्रश्न

### SVT-AV2, SVT-AV1 से किस प्रकार भिन्न है, और AV2 विनिर्देश कब जारी किया गया था?

SVT-AV2, SVT-AV1 द्वारा प्रस्तुत मल्टी-थ्रेडेड SVT आर्किटेक्चर का पुनरुपयोग करते हुए AOMedia के नए AV2 वीडियो कोडेक को लक्षित करता है। AOMedia ने 28 मई 2026 को AV2 v1.0.0 विनिर्देश और संदर्भ सॉफ़्टवेयर जारी किया था। [5][8]

### पहले आधिकारिक SVT-AV2 v0.1 रिलीज़ में क्या बदलाव हुए?

SVT-AV2 v0.1 (22 दिसंबर 2026 को टैग किया गया) ने बड़े ओवरशूट के लिए वन-पास VBR की अधिकतम q रेंज को विस्तृत किया (#609), CCTX और IST ट्रांसफ़ॉर्म को अनुकूलित किया (#612), Arm Neon हाई-बिट-डेप्थ बाइक्यूबिक ग्रेडिएंट इंटरपोलेशन जोड़ा (#611), avm से PATENTS.md का नाम बदलकर PATENTS किया (#610), और फ़ोर्क PR CI चेकआउट को ठीक किया (#613)। [4]

### क्या SVT-AV2 को व्यावसायिक स्ट्रीमिंग सॉफ़्टवेयर में शामिल किया जा सकता है?

हाँ, BSD 3-Clause Clear License की शर्तों (तथा README में उल्लिखित AOMedia Patent License 1.0) के तहत, बशर्ते कॉपीराइट और अस्वीकरण (disclaimer) नोटिस सुरक्षित रखे जाएँ। ध्यान दें कि v0.1 एक प्रारंभिक रिलीज़ है जिसके CLI विकल्प, आउटपुट और API कमिट्स के बीच बदल सकते हैं। [5][6]

### SVT-AV2 के लिए लाइब्रेरी और कमांड-लाइन टूल के नाम क्या हैं?

एनकोडर लाइब्रेरी और कमांड-लाइन एक्ज़ीक्यूटेबल दोनों का नाम svtav2 है। [1][5]

### v0.1 में कौन-से प्लेटफ़ॉर्म, CPU और फ़ीचर समर्थित हैं या अनुपस्थित हैं?

SVT-AV2 x86-64 (AVX-512 तक, NASM आवश्यक) और AArch64 (Neon, SVE, SVE2) SIMD के साथ 64-बिट Linux, macOS और Windows पर बिल्ड होता है। रैंडम-एक्सेस (VOD) 8/10-बिट एनकोडिंग और 2-से-4 मल्टी-व्यू स्ट्रीम काम करते हैं, जबकि फ़िल्म ग्रेन सिंथेसिस, HDR मेटाडेटा, लॉसलेस कोडिंग, सेगमेंटेशन, रियल-टाइम मोड और अपस्ट्रीम FFmpeg/HandBrake समर्थन अभी शामिल नहीं हैं। [5][7]

## उद्धृत करने योग्य वाक्य

- SVT-AV2 v0.1 (कमिट 3864e44, 22 दिसंबर 2026 को टैग और 25 दिसंबर 2026 को प्रकाशित) AOMedia SIWG सॉफ़्टवेयर AV2 एनकोडर का पहला आधिकारिक रिलीज़ है। [3][4]
- AOMedia ने 28 मई 2026 को AV2 v1.0.0 विनिर्देश और libavm संदर्भ कोड जारी किया। [8]
- SVT-AV2 को README में संदर्भित AOMedia Patent License 1.0 के साथ-साथ BSD 3-Clause Clear License (जो पेटेंट अनुदान को अस्वीकार करता है) के तहत वितरित किया जाता है। [5][6]
- 26 दिसंबर 2026 तक GitHub पर AOMediaCodec/SVT-AV2 के 250 स्टार्स, 18 फ़ोर्क्स और 27 ओपन इश्यू थे; स्वतंत्र BD-rate और गति बेंचमार्क अभी अपुष्ट हैं। [2][10]

## समयरेखा

- 2020-08: पूर्ववर्ती SVT-AV1 को AOMedia सॉफ़्टवेयर इम्प्लीमेंटेशन वर्किंग ग्रुप द्वारा अपनाया गया। [5]
- 2026-03-26: AOMediaCodec/SVT-AV2 GitHub रिपॉज़िटरी बनाई गई। [2]
- 2026-05-28: AOMedia ने AV2 Bitstream & Decoding Process Specification v1.0.0 और AVM संदर्भ कोड जारी किया। [8]
- 2026-12-19: Phoronix ने रिलीज़ कैंडिडेट v0.1-rc2 पर SVT-AV2 की प्रारंभिक सार्वजनिक उपलब्धता की रिपोर्ट दी। [11]
- 2026-12-22: SVT-AV2 v0.1 (कमिट 3864e44) को पहले आधिकारिक रिलीज़ के रूप में टैग किया गया। [3]
- 2026-12-25: SVT-AV2 v0.1 को GitHub Releases (01:19 UTC) पर प्रकाशित किया गया और Phoronix द्वारा कवर किया गया। [4][10]

## स्रोत

1. AOMediaCodec/SVT-AV2 GitHub Repository. GitHub / Alliance for Open Media. https://github.com/AOMediaCodec/SVT-AV2 (जांचा गया 2026-12-26; tier 3: official site)
2. AOMediaCodec/SVT-AV2 GitHub REST API Metadata. GitHub. https://api.github.com/repos/AOMediaCodec/SVT-AV2 (जांचा गया 2026-12-26; tier 3: official site)
3. SVT-AV2 Release [v0.1] - 2026-12-22. GitHub / Alliance for Open Media. प्रकाशित 2026-12-22. https://github.com/AOMediaCodec/SVT-AV2/releases/tag/v0.1 (जांचा गया 2026-12-26; tier 3: official site)
4. SVT-AV2 v0.1 Release JSON (GitHub API). GitHub. प्रकाशित 2026-12-25. https://api.github.com/repos/AOMediaCodec/SVT-AV2/releases/tags/v0.1 (जांचा गया 2026-12-26; tier 3: official site)
5. SVT-AV2 README.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/README.md (जांचा गया 2026-12-26; tier 3: official site)
6. SVT-AV2 LICENSE.md (BSD 3-Clause Clear License). GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/LICENSE.md (जांचा गया 2026-12-26; tier 3: official site)
7. SVT-AV2 System-Requirements.md. GitHub / Alliance for Open Media. https://raw.githubusercontent.com/AOMediaCodec/SVT-AV2/master/Docs/System-Requirements.md (जांचा गया 2026-12-26; tier 3: official site)
8. AV2 Specification v1.0.0. Alliance for Open Media. प्रकाशित 2026-05-28. https://av2.aomedia.org/ (जांचा गया 2026-12-26; tier 3: official site)
9. Alliance for Open Media Official Website. Alliance for Open Media. https://aomedia.org/ (जांचा गया 2026-12-26; tier 3: official site)
10. SVT-AV2 v0.1 Tagged As First Official Release. Phoronix. प्रकाशित 2026-12-25. https://www.phoronix.com/news/SVT-AV2-0.1 (जांचा गया 2026-12-26; tier 2: academic or news)
11. SVT-AV2 Available For Testing As First Open-Source AV2 Encoder. Phoronix. प्रकाशित 2026-12-19. https://www.phoronix.com/news/SVT-AV2-Available (जांचा गया 2026-12-26; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "SVT-AV2 (Scalable Video Technology for AV2)." संस्करण d5459410, 2026-12-26. https://mimirwiki.com/hi/wiki/svt-av2
---

Canonical page: [https://mimirwiki.com/hi/wiki/svt-av2](https://mimirwiki.com/hi/wiki/svt-av2)
