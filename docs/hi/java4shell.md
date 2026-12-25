---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "OpenJDK HotSpot के C2 JIT कंपाइलर में x86-64 AVX-512 VBMI Base64 डिकोडर के इंट्रिन्सिक में अत्यंत गंभीर हीप बफ़र ओवरफ़्लो"
canonical_url: https://mimirwiki.com/hi/wiki/java4shell
language: hi
page_class: concept
revision_sha256: 46894606e035e84ee1a0e918df10edefe05e24527791018390945242f54990e9
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/java4shell.md
  txt: https://mimirwiki.com/hi/wiki/java4shell.txt
  json: https://mimirwiki.com/hi/wiki/java4shell.json
  jsonld: https://mimirwiki.com/hi/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  de: https://mimirwiki.com/de/wiki/java4shell
  fr: https://mimirwiki.com/fr/wiki/java4shell
  pt: https://mimirwiki.com/pt/wiki/java4shell
  ru: https://mimirwiki.com/ru/wiki/java4shell
  it: https://mimirwiki.com/it/wiki/java4shell
  ar: https://mimirwiki.com/ar/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/hi/wiki/java4shell](https://mimirwiki.com/hi/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> CVE-2026-114938 में Base64 डिकोडिंग के दौरान लंबाई की गणना में अंडरफ़्लो होता है, जिससे डिकोडर हीप पर आवंटित बफ़र की सीमा से बाहर लिख सकता है। Oracle को इसकी सूचना Calif.io के Quang Luong और Albert Yang ने दी। इसके CVSS स्कोर v4.0 में 9.2 (अत्यंत गंभीर) और v3.1 में 8.1 (उच्च) हैं। यह AVX-512 VBMI वाले x86-64 प्रोसेसर पर OpenJDK और Oracle Java SE के 17.0.6 से शुरू होने वाले 17 संस्करणों तथा 21, 25 और 27 शृंखलाओं को प्रभावित करती है। Oracle GraalVM 8u511b33-perf भी प्रभावित है। OpenJDK ने 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 और 27.0.1.0.3 में इसे ठीक किया।

Java4Shell (जिसे CVE-2026-114938 के रूप में ट्रैक किया गया है) AVX-512 VBMI इंस्ट्रक्शन सेट का समर्थन करने वाले x86-64 प्रोसेसर पर java.util.Base64.Decoder के लिए OpenJDK HotSpot Virtual Machine के C2 Just-In-Time (JIT) कंपाइलर इंट्रिंसिक में एक गंभीर हीप-आधारित बफर ओवरफ्लो सुभेद्यता है। 17 नवंबर, 2026 को एक आउट-ऑफ-बैंड OpenJDK Vulnerability Advisory और एक Oracle Critical Security Patch Update के माध्यम से प्रकट की गई यह खामी अप्रमाणित रिमोट हमलावरों को गलत स्थान पर रखे गए पैडिंग कैरेक्टर ('=') युक्त विशेष रूप से तैयार किए गए Base64 पेलोड को भेजकर आसन्न Java हीप ऑब्जेक्ट्स को दूषित करने की अनुमति देती है - जिससे डिनायल ऑफ सर्विस (DoS), प्रमाणीकरण बाईपास, या प्री-ऑथेंटिकेशन रिमोट कोड एक्जीक्यूशन (RCE) हो सकता है।

**अन्य नाम:** CVE-2026-114938, Java4Shell, OpenJDK AVX-512 Base64 हीप ओवरफ़्लो, RHSB-2026-018

## मुख्य तथ्य

- **CVE पहचान और स्कोर:** CVE-2026-114938 (CVSS v4.0: 9.2, अत्यंत गंभीर / CVSS v3.1: 8.1, उच्च) (स्थिति 2026-11-17) [3]
- **प्रभावित घटक:** OpenJDK HotSpot VM के C2 JIT में x86-64 AVX-512 VBMI के लिए Base64.Decoder इंट्रिन्सिक [1]
- **हार्डवेयर की शर्त:** AVX-512 VBMI वाले x86-64 CPU (Intel Ice Lake या बाद के मॉडल / AMD Zen 4 या बाद के मॉडल)। ARM64 अप्रभावित है। [4]
- **सुधार वाले OpenJDK संस्करण:** 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 और 27.0.1.0.3 (17 नवंबर 2026 को जारी) (स्थिति 2026-11-17) [1]

## बुनियादी जानकारी

- **CVE पहचान संख्या:** CVE-2026-114938 [3]
- **प्रचलित नाम:** Java4Shell [4]
- **सार्वजनिक खुलासे की तारीख:** 17 नवंबर 2026 [1]
- **खोजकर्ता:** Quang Luong (Calif.io) और Albert Yang (Oracle ने दोनों को श्रेय दिया) [2]
- **CVSS गंभीरता:** CVSS v4.0: 9.2 (अत्यंत गंभीर) / CVSS v3.1: 8.1 (उच्च) [3]
- **कमज़ोरी का प्रकार:** CWE-122 (हीप-आधारित बफ़र ओवरफ़्लो) / SIMD राइट मास्क की गणना में पूर्णांक अंडरफ़्लो [3]
- **प्रभावित Java संस्करण:** OpenJDK / Oracle JDK 17 (17.0.6 से), 21, 25 और 27। Oracle JDK 8u511b33-perf भी प्रभावित है। [2]
- **JVM फ़्लैग से अस्थायी बचाव:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (या -XX:UseAVX=2) [5]

## परिचय और ‘सेंटॉर हैकिंग’ से खोज

**Java4Shell** (`CVE-2026-114938`) Java वर्चुअल मशीन की हार्डवेयर-त्वरित Base64 डिकोडिंग रूटीन में मेमोरी सुरक्षा से जुड़ी एक अत्यंत गंभीर भेद्यता है [1][3][4]। Java मेमोरी सुरक्षा और स्वतः मेमोरी प्रबंधन (गार्बेज कलेक्शन) वाली भाषा है। इसलिए अनुप्रयोग डेवलपर अक्सर अविश्वसनीय HTTP हेडर (जैसे `Authorization: Basic` या `Bearer` JWT टोकन), कुकी, SAML अभिकथन और JSON फ़ील्ड को प्रमाणीकरण या स्कीमा सत्यापन से पहले सीधे `java.util.Base64.getDecoder().decode()` को देते हैं [4][5]। जब HotSpot का C2 जस्ट-इन-टाइम (JIT) कंपाइलर बार-बार चलने वाली किसी Java मेथड को कंपाइल करता है, तो JVM `Base64.Decoder.decodeBlock` के बाइटकोड कार्यान्वयन की जगह होस्ट CPU के आर्किटेक्चर के लिए हाथ से लिखे गए असेंबली इंट्रिन्सिक इस्तेमाल करती है [1][4]।

Oracle ने नवंबर 2026 के Critical Security Patch Update (CSPU) परामर्श में `CVE-2026-114938` की सूचना देने के लिए **Calif.io के Quang Luong** और **Albert Yang** को श्रेय दिया। Oracle और OpenJDK Vulnerability Group के साथ समन्वय करके **17 नवंबर 2026** को इसका सार्वजनिक खुलासा किया गया [1][2][4][7]। Calif.io के तकनीकी खुलासे में Luong ने अपनी खोज प्रक्रिया को **‘सेंटॉर हैकिंग’ (centaur hacking)** कहा। इसमें OpenJDK की `stubGenerator_x86_64.cpp` फ़ाइल में हाथ से लिखे जटिल x86-64 SIMD असेंबली स्टब जनरेटर की जाँच के लिए रिवर्स इंजीनियरिंग से बनी मानवीय परिकल्पनाओं और बड़े भाषा मॉडल (LLM) पर आधारित एजेंटों का उपयोग किया गया [4]।

## तकनीकी कारण और AVX-512 VBMI राइट मास्क में अंडरफ़्लो

`CVE-2026-114938` का मूल कारण OpenJDK के C2 JIT Base64 डिकोडर इंट्रिन्सिक (`decodeBlock`) के उस तेज़ निष्पादन पथ में है जो x86-64 के **AVX-512 VBMI** (Vector Byte Manipulation Instructions) का इस्तेमाल करता है [1][4]। मानक Base64 डिकोडिंग में हर 4 एन्कोड किए गए ASCII बाइट से 3 आउटपुट बाइट बनते हैं। इस तरह Base64 इनपुट से भरा 64-बाइट AVX-512 रजिस्टर (`ZMM`) अधिकतम 48 डिकोड किए हुए बाइट देता है [4]। किसी SIMD खंड में अमान्य वर्ण या पैडिंग मिलने पर इंट्रिन्सिक को वेक्टर लूप से बाहर निकलकर बाकी बाइट Java के स्केलर लूप को सौंपने चाहिए [4]।

कुछ विकृत इनपुट पर चिह्नयुक्त और चिह्नरहित लंबाई की गणना में त्रुटि के कारण शेष आउटपुट की लंबाई में अंडरफ़्लो होता है [4]। यह त्रुटि अंतिम SIMD स्टोर का राइट मास्क बिगाड़ देती है। इससे CPU गंतव्य Java `byte[]` ऐरे की सीमा के बाहर लिख सकता है [4]।

Calif.io ने पाया कि भेद्यता उत्पन्न होने की न्यूनतम इनपुट सीमा JDK संस्करण की इंट्रिन्सिक सीमा पर निर्भर करती है [4]। - **OpenJDK 21, 25 और 27** में सीमा से बाहर की लिखाई ठीक बाद वाले Java हीप ऑब्जेक्ट के हेडर और फ़ील्ड तक पहुँच सकती है [4]। - **OpenJDK 17 (17.0.6 से 17.0.21 तक)** में AVX-512 लूप में प्रवेश करने से पहले बफ़र के न्यूनतम आकार की शर्त अधिक बड़ी है [4]।

## प्रभावित Java संस्करण, CPU आर्किटेक्चर और एंटरप्राइज़ प्रणालियों पर असर

`CVE-2026-114938` का असर होने के लिए दो शर्तें एक साथ पूरी होनी चाहिए। JVM का बिल्ड प्रभावित हो और x86-64 प्रोसेसर **AVX-512 VBMI** का समर्थन करता हो [1][2][4]।

| श्रेणी | प्रभावित कॉन्फ़िगरेशन | अप्रभावित कॉन्फ़िगरेशन |
| --- | --- | --- |
| **Java / OpenJDK संस्करण** | OpenJDK और Oracle Java SE **17.0.6 से 17.0.21**, **21.0.0 से 21.0.13**, **25.0.0 से 25.0.5**, **27.0.0 से 27.0.1**। Oracle GraalVM / JDK **8u511b33-perf** भी प्रभावित है [1][2]। | मानक OpenJDK 8 और OpenJDK 11, जिनमें AVX-512 VBMI Base64 इंट्रिन्सिक मौजूद नहीं है। OpenJDK 17.0.1 से 17.0.5 भी अप्रभावित हैं [1][4][5]। |
| **CPU आर्किटेक्चर** | **AVX-512 VBMI वाले x86-64 CPU**। इनमें Intel Ice Lake, Tiger Lake, Sapphire Rapids, Emerald Rapids और Granite Rapids के साथ AMD Zen 4 (EPYC Genoa/Bergamo) और Zen 5 (EPYC Turin) शामिल हैं [4][5]। | **ARM64 / AArch64** (AWS Graviton, Apple Silicon, Ampere) और AVX-512 VBMI के बिना पुराने x86-64 CPU, जैसे Intel Skylake-SP और AMD Zen 2/Zen 3 [4][5]। |

हीप ओवरफ़्लो थ्रेड-लोकल एलोकेशन बफ़र (TLAB) में अगले ऑब्जेक्ट के मेटाडेटा या फ़ील्ड को दूषित कर सकता है। इससे पास के सुरक्षा टोकन प्रभावित हो सकते हैं और JVM प्रक्रिया की मेमोरी में मनचाहे स्थानों पर पढ़ना या लिखना संभव हो सकता है [4]। Calif.io और एंटरप्राइज़ सॉफ़्टवेयर विक्रेताओं ने प्रमुख Java मिडलवेयर और अनुप्रयोगों में प्रमाणीकरण से पहले होने वाले प्रभाव को प्रदर्शित किया या उसकी पुष्टि की। इनमें **Keycloak**, **Atlassian Jira और Confluence**, **JFrog Artifactory**, **Jenkins** और **PingFederate** शामिल हैं [4][7]।

## सुधार वाले संस्करण, JVM फ़्लैग से अस्थायी बचाव और CISA की सलाह

17 नवंबर 2026 को OpenJDK Project, Oracle, Red Hat (`RHSB-2026-018`), Amazon Corretto, Eclipse Temurin और Azul ने नियमित चक्र से अलग आपातकालीन बिल्ड जारी किए। इन बिल्ड में AVX-512 VBMI के दोषपूर्ण मास्क निर्माण को निष्क्रिय किया गया या उसकी सीमा-जाँच ठीक की गई [1][2][5]। - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**JVM कमांड लाइन से अस्थायी बचाव।** जिन उत्पादन प्रणालियों में तुरंत JDK बाइनरी अपग्रेड नहीं की जा सकती, उनके प्रशासक `JAVA_OPTS` में इनमें से कोई एक विकल्प जोड़कर JVM पुनः शुरू कर सकते हैं। पहला विकल्प Base64 के C2 इंट्रिन्सिक को निष्क्रिय करता है [4][5]। ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` दूसरा विकल्प AVX का अधिकतम स्तर AVX-512 से नीचे रखता है। ```text -XX:UseAVX=2 ```

**CISA की चेतावनी और अनुप्रयोग की सीमा पर बचाव के उपाय।** 17 नवंबर 2026 को अमेरिकी साइबर सुरक्षा और अवसंरचना सुरक्षा एजेंसी (CISA) ने Canadian Centre for Cyber Security के सहयोग से एक चेतावनी जारी की। इसमें संगठनों से JDK और Java रनटाइम की सूची बनाने और इंटरनेट से सीधे पहुँच योग्य प्रणालियों पर पैच लगाने को प्राथमिकता देने को कहा गया। सूची में तृतीय-पक्ष अनुप्रयोगों, कंटेनर इमेज और उपकरणों के साथ आने वाले रनटाइम भी शामिल हैं [6]। जहाँ तत्काल पैच लगाना संभव न हो, वहाँ CISA ने अस्थायी उपाय सुझाए हैं। इनमें अनुप्रयोग की सीमा पर Base64 इनपुट को सीमित करना और उसकी वैधता जाँचना, इनपुट के आकार पर सीमा लगाना और बिना प्रमाणीकरण वाली पहुँच सीमित करना शामिल है। साथ ही, अनधिकृत रनटाइम, अप्रत्याशित JVM क्रैश और संदिग्ध Java प्रक्रियाओं की निगरानी करने को कहा गया है [6]।

## अक्सर पूछे जाने वाले प्रश्न

### Java4Shell (CVE-2026-114938) क्या है?

Java4Shell (CVE-2026-114938) हीप बफ़र ओवरफ़्लो की एक अत्यंत गंभीर भेद्यता है, जिसके CVSS स्कोर v4.0 में 9.2 और v3.1 में 8.1 हैं। यह OpenJDK HotSpot के C2 JIT कंपाइलर में x86-64 AVX-512 VBMI के लिए बने `java.util.Base64.Decoder` इंट्रिन्सिक को प्रभावित करती है। 17 नवंबर 2026 को सार्वजनिक हुई इस भेद्यता के कारण विकृत Base64 इनपुट से दूरस्थ हमलावर Java हीप में पास के ऑब्जेक्ट दूषित कर सकते हैं। [1][3][4]

### CVE-2026-114938 से कौन-से Java संस्करण और CPU प्रभावित हैं?

इस भेद्यता से OpenJDK और Oracle Java SE 17 (17.0.6 से 17.0.21 तक), 21 (21.0.13 तक), 25 (25.0.5 तक), 27 (27.0.1 तक) और Oracle JDK 8u511b33-perf प्रभावित हैं। इसका असर केवल AVX-512 VBMI का समर्थन करने वाले x86-64 CPU पर होता है, जैसे Intel Ice Lake और उसके बाद के मॉडल या AMD Zen 4 और उसके बाद के मॉडल। ARM64 सर्वर और OpenJDK 8 तथा 11 के मानक बिल्ड अप्रभावित हैं। [1][2][4][5]

### Base64 डिकोडिंग के दौरान Java में हीप बफ़र ओवरफ़्लो कैसे होता है?

AVX-512 VBMI वाले Base64 डिकोडर में विकृत इनपुट मिलने पर शेष आउटपुट की लंबाई की गणना में अंडरफ़्लो हो सकता है। इससे SIMD राइट मास्क गलत बनता है और CPU गंतव्य ऐरे की सीमा के बाहर लिखकर पास के Java हीप ऑब्जेक्ट को दूषित कर सकता है। [4]

### OpenJDK के किन संस्करणों में Java4Shell ठीक किया गया है?

यह भेद्यता 17 नवंबर 2026 को नियमित चक्र से अलग जारी OpenJDK संस्करणों 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 और 27.0.1.0.3 में ठीक की गई है। नवंबर 2026 के Oracle Critical Security Patch Update और Red Hat के संबंधित OpenJDK बिल्ड में भी यह सुधार शामिल है। [1][2][5]

### Java अपग्रेड किए बिना JVM फ़्लैग से CVE-2026-114938 का जोखिम कैसे कम करें?

प्रशासक JVM के स्टार्टअप आर्ग्युमेंट में `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics` या `-XX:UseAVX=2` जोड़कर Java प्रक्रिया पुनः शुरू कर सकते हैं। इससे प्रभावित असेंबली इंट्रिन्सिक का इस्तेमाल बंद हो जाता है। [4][5]

## उद्धृत करने योग्य वाक्य

- CVE-2026-114938 (Java4Shell) का सार्वजनिक खुलासा 17 नवंबर 2026 को हुआ। इसके CVSS स्कोर v4.0 में 9.2 (अत्यंत गंभीर) और v3.1 में 8.1 (उच्च) हैं। [1][2][3]
- CVE-2026-114938 का कारण OpenJDK के C2 JIT Base64.Decoder इंट्रिन्सिक में AVX-512 VBMI राइट मास्क की गणना में पूर्णांक अंडरफ़्लो है। इससे हीप बफ़र की सीमा के बाहर लिखाई हो सकती है। [4]
- Oracle ने नवंबर 2026 के Critical Security Patch Update परामर्श में CVE-2026-114938 की सूचना देने के लिए Calif.io के Quang Luong और Albert Yang को श्रेय दिया। यह भेद्यता AVX-512 VBMI वाले x86-64 CPU पर OpenJDK 17.0.6 से शुरू होने वाले 17 संस्करणों तथा 21, 25 और 27 शृंखलाओं को प्रभावित करती है। ARM64 और OpenJDK 8 तथा 11 के मानक बिल्ड अप्रभावित हैं। [1][2][4][5][7]
- OpenJDK ने CVE-2026-114938 को आपातकालीन संस्करणों 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 और 27.0.1.0.3 में ठीक किया। `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics` से भी इसका जोखिम कम किया जा सकता है। [1][5]

## समयरेखा

- 2023-01: OpenJDK 17.0.6 में AVX-512 VBMI Base64 डिकोडर का C2 JIT इंट्रिन्सिक नए संस्करण से लाया गया। मास्क में अंडरफ़्लो का दोष उस समय मौजूद था। [1][4]
- 2026-11-17: OpenJDK ने भेद्यता परामर्श 2026/11/17 प्रकाशित किया, Oracle ने नियमित चक्र से अलग Critical Security Patch Update जारी किया और CISA ने CVE-2026-114938 के लिए तत्काल पैच लगाने की चेतावनी दी। OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 और 27.0.1.0.3 जारी हुए। [1][2][6]
- 2026-11-18: Calif.io के Quang Luong ने मूल कारण का तकनीकी विश्लेषण ‘Java4Shell’ प्रकाशित किया और Red Hat ने सुरक्षा बुलेटिन RHSB-2026-018 जारी किया। [4][5]

## स्रोत

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. प्रकाशित 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (जांचा गया 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. प्रकाशित 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (जांचा गया 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). प्रकाशित 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (जांचा गया 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). प्रकाशित 2026-11-18. https://calif.io/java4shell (जांचा गया 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. प्रकाशित 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (जांचा गया 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). प्रकाशित 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (जांचा गया 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. प्रकाशित 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (जांचा गया 2026-11-23; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Java4Shell (CVE-2026-114938)." संस्करण 46894606, 2026-11-24. https://mimirwiki.com/hi/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/hi/wiki/java4shell](https://mimirwiki.com/hi/wiki/java4shell)
