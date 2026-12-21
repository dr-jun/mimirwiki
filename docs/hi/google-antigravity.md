---
title: "Google Antigravity"
subtitle: "Google का एजेंटिक सॉफ़्टवेयर विकास प्लेटफ़ॉर्म, जिसमें डेस्कटॉप ऐप, वेब, CLI और क्लाउड Remote Agents शामिल हैं"
canonical_url: https://mimirwiki.com/hi/wiki/google-antigravity
language: hi
page_class: entity
revision_sha256: 4e84bb5681da71e7cfbab7ca697a191aea14f925b9e3b2768f31b97104c3d438
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/hi/wiki/google-antigravity.md
  txt: https://mimirwiki.com/hi/wiki/google-antigravity.txt
  json: https://mimirwiki.com/hi/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/hi/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  ru: https://mimirwiki.com/ru/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/hi/wiki/google-antigravity](https://mimirwiki.com/hi/wiki/google-antigravity)

# Google Antigravity

> 20 नवंबर 2025 को पहली बार पेश किया गया Google Antigravity, एजेंट-केंद्रित डेस्कटॉप ऐप, एडिटर, CLI और एकीकृत ब्राउज़र को जोड़ता है। दिसंबर 2026 में Google ने v2.42.0 जारी किया (17 दिसंबर), 18 दिसंबर को Gemini Helium एकीकरण प्रकाशित किया, और पात्र Gemini Team तथा Google Workspace pay-as-you-go संगठनों के साथ-साथ सभी व्यक्तिगत प्लान (Free, Google AI Plus, Pro और Ultra) पर Remote Agents की उपलब्धता की पुष्टि की।

Google Antigravity, Google का एक एजेंटिक सॉफ़्टवेयर विकास प्लेटफ़ॉर्म है, जो डेवलपर्स को डेस्कटॉप ऐप, वेब इंटरफ़ेस, CLI (agy) और अंतर्निर्मित ब्राउज़र के माध्यम से स्वायत्त AI एजेंटों को कोडिंग कार्य सौंपने की सुविधा देता है। दिसंबर 2026 तक यह v2.42.0 पर चल रहा है, Gemini Helium को एकीकृत करता है, और सभी व्यक्तिगत Google प्लान के लिए क्लाउड-होस्टेड Remote Agents खोलता है।

**अन्य नाम:** Antigravity ऐप, Antigravity Remote Agents, 구글 앤티그래비티

## मुख्य तथ्य

- **डेवलपर:** Google [7]
- **प्रारंभिक घोषणा:** 20 नवंबर 2025 (2025-11-20) [7]
- **नवीनतम चेंजलॉग:** v2.42.0 (17 दिसंबर 2026) (स्थिति 2026-12-21) [3]
- **Remote Agents की पहुँच:** सभी व्यक्तिगत प्लान (Free, Plus, Pro, Ultra) [8]
- **हालिया मॉडल एकीकरण:** Gemini Helium (18 दिसंबर 2026 ब्लॉग) [10]

## बुनियादी जानकारी

- **प्लेटफ़ॉर्म का नाम:** Google Antigravity [1]
- **डेवलपर:** Google [7]
- **प्रारंभिक लॉन्च:** 20 नवंबर 2025 [7]
- **चेंजलॉग संस्करण:** v2.42.0 (17 दिसंबर 2026) [3]
- **Remote Agents (व्यक्तिगत):** Free, Google AI Plus, Pro, Ultra [8]
- **स्थानीय क्लाइंट न्यूनतम संस्करण:** ऐप 2.40.0+ / CLI 1.5.28+ (वेब: कोई नहीं) [8]
- **निर्धारित स्वचालन:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **संबंधित टूल:** Google Antigravity CLI (agy) [2]

## Google Antigravity का दायरा और Remote Agents बनाम Remote Control

20 नवंबर 2025 को पेश किया गया **Google Antigravity**, Google का एजेंटिक सॉफ़्टवेयर विकास प्लेटफ़ॉर्म है, जो डेस्कटॉप ऐप, वेब UI, एडिटर वर्कफ़्लो, एकीकृत ब्राउज़र और साथी [Google Antigravity CLI](https://mimirwiki.com/hi/wiki/google-antigravity-cli) (`agy`) तक फैला है।[1][2][5][7]

Google दो रिमोट वर्कफ़्लो में अंतर करता है: **Remote Control** (21 अगस्त 2026 को ब्लॉग में घोषित) किसी भी ब्राउज़र से स्थानीय डेस्कटॉप या CLI सत्रों को नियंत्रित करता है, जबकि **Remote Agents** एजेंट सत्र और टूल Google-प्रबंधित पृथक क्लाउड वातावरण में चलाता है, ताकि लैपटॉप स्लीप मोड में जाने या ब्राउज़र बंद होने पर भी कार्य चलते रहें।[8][11]

## Remote Agents की उपलब्धता और प्लान स्तर (दिसंबर 2026)

आधिकारिक Antigravity दस्तावेज़ व्यक्तिगत और कार्य खातों में **Remote Agents** की उपलब्धता इस प्रकार सूचीबद्ध करता है:[8][9]

| प्लान / खाता प्रकार | Remote Agents | क्लाउड निर्धारित स्वचालन | उल्लेखनीय सीमाएँ / मॉडल |
| --- | --- | --- | --- |
| व्यक्तिगत Free और Google AI Plus | उपलब्ध | शामिल नहीं | साप्ताहिक रूप से ताज़ा होने वाला कोटा; [Gemini Helium](https://mimirwiki.com/hi/wiki/gemini-helium) और Hydrogen [8][9] |
| व्यक्तिगत Google AI Pro और Ultra | उपलब्ध | शामिल | उच्च 5-घंटे/साप्ताहिक कोटा; फ़्रंटियर Gemini और partner मॉडल [8][9] |
| पात्र Gemini Team / Workspace PAYG | एडमिन द्वारा सक्षम करना (`Hosted remote agents`) | शामिल | Gemini Admin Console में डिफ़ॉल्ट रूप से बंद; स्टैंडअलोन ट्रायल और Enterprise शामिल नहीं [8][12] |

स्थानीय क्लाइंट से कनेक्ट करने के लिए **Antigravity App 2.40.0+** या **Antigravity CLI 1.5.28+** आवश्यक है (वेब पर कोई न्यूनतम संस्करण नहीं है)।[8]

## v2.42.0 रिलीज़ (17 दिसंबर) और Gemini Helium एकीकरण

**17 दिसंबर 2026** को Antigravity चेंजलॉग ने **v2.42.0** प्रकाशित किया, जिसमें सेटिंग्स को Preferences, Agent और System में व्यवस्थित किया गया; अंतर्निर्मित ब्राउज़र पिकर से **Add to Chat** संदर्भ जोड़ा गया; छवियों पर ट्रैकपैड पिंच ज़ूम, चैट के भीतर इंटरैक्टिव स्वचालन कार्ड और 16 नए Marketplace partner plugins जोड़े गए, साथ ही ब्राउज़र-सुरक्षा और enterprise नीति को सुदृढ़ किया गया (17 सुधार और 21 फ़िक्स)।[3]

**18 दिसंबर 2026** को Google ने ब्लॉग पोस्ट *Gemini Helium in Google Antigravity* प्रकाशित किया, जो Free और Google AI Plus उपयोगकर्ताओं के लिए Plans पेज पर [Gemini Helium](https://mimirwiki.com/hi/wiki/gemini-helium) और Hydrogen की उपलब्धता दर्शाता है।[9][10] अलग से, Ruby on Rails के आधिकारिक AI बेंचमार्क (`rubyonrails.org/ai`) ने 14 दिसंबर 2026 को देखे गए अनुसार Gemini 4 Neon + Antigravity जोड़ी के लिए 69.6% औसत स्कोर दिखाया।[6]

## Google Antigravity की अपुष्ट बातें

21 दिसंबर 2026 तक, सत्यापन के दौरान एक तृतीय-पक्ष बग-फ़िक्सिंग बेंचमार्क (`bughuntbench.com`), जिसका उल्लेख कोरियाई समाचार सारांशों में हुआ था, DNS resolution में विफल रहा, इसलिए इसे यहाँ के उद्धरणों से बाहर रखा गया है। भुगतान वाले Google AI Pro की तुलना में ट्रायल-स्तर के मॉडल कोटा, मोबाइल ऐप रिलीज़ समय, और तृतीय-पक्ष एजेंट क्रॉस-कॉलिंग को कवर करने वाली औपचारिक शर्तें प्राथमिक दस्तावेज़ों में अभी भी अपुष्ट हैं।[9][6]

## अक्सर पूछे जाने वाले प्रश्न

### Antigravity Remote Agents का उपयोग कौन कर सकता है?

सभी व्यक्तिगत Google खाते (Free, Google AI Plus, Pro और Ultra) Remote Agents का उपयोग कर सकते हैं। पात्र Gemini Team और Google Workspace pay-as-you-go संगठन इसे Gemini Admin Console से सक्षम कर सकते हैं (डिफ़ॉल्ट रूप से बंद); स्टैंडअलोन Team मुफ़्त ट्रायल और Gemini Enterprise शामिल नहीं हैं। [8]

### Remote Agents, Remote Control से कैसे भिन्न हैं?

Remote Control ब्राउज़र से स्थानीय डेस्कटॉप या CLI सत्र को नियंत्रित करता है, जबकि Remote Agents सत्र को पृथक Google-प्रबंधित क्लाउड वातावरण में चलाता है, जो आपके कंप्यूटर के स्लीप मोड में जाने पर भी जारी रहता है। [8][11]

### Antigravity v2.42.0 (17 दिसंबर 2026) में क्या बदला?

v2.42.0 ने व्यवस्थित सेटिंग्स (Preferences, Agent, System), ब्राउज़र पिकर में Add to Chat, छवियों पर ट्रैकपैड पिंच ज़ूम, इंटरैक्टिव स्वचालन कार्ड, 16 Marketplace partner plugins, और ब्राउज़र/enterprise सुरक्षा सुदृढ़ीकरण (17 सुधार, 21 फ़िक्स) जोड़े। [3]

### Free और Google AI Plus प्लान पर कौन से मॉडल शामिल हैं?

Google के Plans दस्तावेज़ Free और Google AI Plus प्लान पर Gemini Helium और Gemini Hydrogen को साप्ताहिक रूप से ताज़ा होने वाले कोटा के साथ सूचीबद्ध करते हैं (18 दिसंबर के Gemini Helium ब्लॉग पोस्ट के साथ)। [9][10]

## उद्धृत करने योग्य वाक्य

- Google ने 20 नवंबर 2025 को Google Antigravity पेश किया, जो डेस्कटॉप ऐप, एडिटर, टर्मिनल और एकीकृत ब्राउज़र में फैला है। [1][5][7]
- Antigravity Remote Agents सभी व्यक्तिगत प्लान (Free, Plus, Pro, Ultra) और पात्र Team/Workspace PAYG खातों पर एडमिन की सहमति से उपलब्ध है। [8]
- क्लाउड निर्धारित स्वचालन के लिए Pro, Ultra, पात्र Gemini Team या Workspace PAYG आवश्यक है; स्थानीय Remote Agents क्लाइंट को App 2.40.0+ या CLI 1.5.28+ चाहिए। [8][12]
- Antigravity v2.42.0 (17 दिसंबर 2026) ने व्यवस्थित सेटिंग्स, ब्राउज़र Add to Chat, 16 partner plugins, 17 सुधार और 21 फ़िक्स पेश किए। [3]
- 18 दिसंबर 2026 को Google ने Gemini Helium in Google Antigravity प्रकाशित किया, और Plans दस्तावेज़ Free और Plus उपयोगकर्ताओं के लिए Gemini Helium और Hydrogen सूचीबद्ध करते हैं। [9][10]
- 21 दिसंबर 2026 तक, मोबाइल ऐप पर निर्धारित कार्य और तृतीय-पक्ष एजेंट क्रॉस-कॉलिंग पर आधिकारिक शर्तें अपुष्ट हैं। [9]

## समयरेखा

- 2025-11-20: Google, Google Developers Blog पर Google Antigravity पेश करता है। [7]
- 2026-08-21: Google, ब्राउज़र से स्थानीय सत्रों को नियंत्रित करने के लिए Remote Control की घोषणा करता है। [11]
- 2026-12-11: चेंजलॉग v2.40.0 तक पहुँचता है (Remote Agents के लिए न्यूनतम डेस्कटॉप ऐप संस्करण)। [3][8]
- 2026-12-14: Ruby on Rails AI बेंचमार्क Gemini 4 Neon + Antigravity के लिए 69.6% औसत स्कोर दिखाता है। [6]
- 2026-12-17: Antigravity v2.42.0 व्यवस्थित सेटिंग्स, ब्राउज़र Add to Chat और 16 partner plugins के साथ जारी होता है। [3]
- 2026-12-18: Google, Gemini Helium in Google Antigravity प्रकाशित करता है। [10]

## स्रोत

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (जांचा गया 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (जांचा गया 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. प्रकाशित 2026-12-17. https://antigravity.google/docs/changelog/ (जांचा गया 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (जांचा गया 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (जांचा गया 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (जांचा गया 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. प्रकाशित 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (जांचा गया 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (जांचा गया 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (जांचा गया 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. प्रकाशित 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (जांचा गया 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. प्रकाशित 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (जांचा गया 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (जांचा गया 2026-12-21; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Google Antigravity." संस्करण 4e84bb56, 2026-12-21. https://mimirwiki.com/hi/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/hi/wiki/google-antigravity](https://mimirwiki.com/hi/wiki/google-antigravity)
