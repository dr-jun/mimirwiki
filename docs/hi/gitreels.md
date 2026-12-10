---
title: "GitReels"
subtitle: "वेब सेवा जो GitHub रिपॉज़िटरी को README के लिए 20 सेकंड की मोशन-ग्राफ़िक्स रील में बदलती है"
canonical_url: https://mimirwiki.com/hi/wiki/gitreels
language: hi
page_class: entity
revision_sha256: e3d43ca9f310b26f4e239392483d82e88948cb4efbef8132e9f006d25fc4dcc9
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 4
alternates:
  md: https://mimirwiki.com/hi/wiki/gitreels.md
  txt: https://mimirwiki.com/hi/wiki/gitreels.txt
  json: https://mimirwiki.com/hi/wiki/gitreels.json
  jsonld: https://mimirwiki.com/hi/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  es: https://mimirwiki.com/es/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/hi/wiki/gitreels](https://mimirwiki.com/hi/wiki/gitreels)

# GitReels

> GitReels gitreels.com पर एक वेब एप्लिकेशन है जो किसी भी GitHub रिपॉज़िटरी को README के शीर्ष के लिए डिज़ाइन की गई 20 सेकंड की मोशन-ग्राफ़िक्स रील में बदलता है। github.com/owner/repo को gitreels.com/owner/repo में बदलने पर Claude रिपॉज़िटरी का README पढ़ता है और एक एम्बेड करने योग्य रील बनाता है जो बताती है कि प्रोजेक्ट क्या है और क्यों महत्वपूर्ण है, साथ ही WebP प्रीव्यू, README बैज और खोजने योग्य सार्वजनिक रील लाइब्रेरी भी उपलब्ध कराता है।

GitReels gitreels.com पर उपलब्ध एक वेब सेवा है जो किसी GitHub रिपॉज़िटरी को उसके README के शीर्ष पर लगाने योग्य 20 सेकंड की मोशन-ग्राफ़िक्स रील में बदलती है। उपयोगकर्ता GitHub URL में "hub" की जगह "reels" लिखकर Claude की सहायता से रिपॉज़िटरी के README से रील तैयार करते हैं। यह प्लेटफ़ॉर्म WebP प्रीव्यू, README बैज स्निपेट और तैयार रील्स की खोजने योग्य सार्वजनिक लाइब्रेरी प्रदान करता है।

**अन्य नाम:** gitreels.com, GitReels README रील जेनरेटर

## मुख्य तथ्य

- **वेबसाइट:** https://gitreels.com/ [1]
- **रील अवधि:** 20 सेकंड [1]
- **सार्वजनिक लाइब्रेरी आकार:** 495 नई रील्स (स्थिति 2026-12-10) [1]
- **इंटरफ़ेस भाषाएँ:** अंग्रेज़ी, कोरियाई, चीनी (स्थिति 2026-12-10) [1]

## बुनियादी जानकारी

- **नाम:** GitReels [1]
- **प्रकार:** वेब एप्लिकेशन [1]
- **URL:** https://gitreels.com/ [1]
- **URL पैटर्न:** gitreels.com/owner/repo [1]
- **AI मॉडल:** Claude [1]
- **आउटपुट फ़ॉर्मेट:** 20 सेकंड की रील, WebP प्रीव्यू, README बैज [1]
- **साइन-इन विधि:** GitHub [1]
- **संबंधित रिपॉज़िटरी:** dr-jun/awesome-showreels (MIT लाइसेंस) [4]

## GitReels का परिचय

GitReels gitreels.com पर होस्ट किया गया एक वेब एप्लिकेशन है जो GitHub रिपॉज़िटरी के लिए संक्षिप्त मोशन-ग्राफ़िक्स रील तैयार करता है।[1] यह सेवा सॉफ़्टवेयर रिपॉज़िटरी को दृश्य रूप में सारांशित करने पर केंद्रित है ताकि मेंटेनर GitHub README के शीर्ष पर प्रीव्यू जोड़ सकें।[1]

GitReels एक URL प्रतिस्थापन पैटर्न का उपयोग करता है, जिसमें GitHub पते में "hub" को "reels" से बदलने (`github.com/owner/repo` से `gitreels.com/owner/repo`) पर उस रिपॉज़िटरी के लिए रील निर्माण शुरू हो जाता है।[1] `dr-jun/awesome-showreels` जैसी सार्वजनिक रील प्रविष्टियाँ सीधे साइट पर देखी जा सकती हैं।[2]

## GitReels निर्माण प्रक्रिया और एम्बेडिंग

GitReels लक्ष्य रिपॉज़िटरी के README को पढ़ने के लिए Claude का उपयोग करता है और 20 सेकंड की मोशन-ग्राफ़िक्स रील बनाता है जो प्रोजेक्ट के उद्देश्य और महत्व को समझाती है।[1] प्रत्येक तैयार रील GitHub README के शीर्ष पर एम्बेड करने के लिए फ़ॉर्मेट की जाती है।[1]

GitReels WebP प्रीव्यू संसाधनों के साथ एम्बेड करने योग्य README बैज स्निपेट भी प्रदान करता है, जिनमें "Made with GitReels" और "Reel of the Week" बैज शामिल हैं।[1] रिपॉज़िटरी मेंटेनर इन स्निपेट को सीधे अपने GitHub दस्तावेज़ में कॉपी कर सकते हैं।[1][2]

## GitReels इंटरफ़ेस और सार्वजनिक लाइब्रेरी

GitReels अंग्रेज़ी (`EN`), कोरियाई (`한`) और चीनी (`中`) का समर्थन करने वाला बहुभाषी वेब इंटरफ़ेस प्रदान करता है और GitHub के माध्यम से खाता साइन-इन की सुविधा देता है।[1] 2026-12-10 तक, होमपेज पर 495 नई रील्स की खोजने योग्य सार्वजनिक लाइब्रेरी प्रदर्शित होती है।[1]

GitReels उपयोगकर्ताओं को सार्वजनिक रील लाइब्रेरी को रैंडम (Random), नवीनतम (Newest), सर्वाधिक स्टार (Most stars), सर्वाधिक देखी गई (Most watched) और नाम (Name) के आधार पर क्रमबद्ध करने की अनुमति देता है।[1] यह साइट अपने रूट डोमेन पर मानक `robots.txt` क्रॉलर नीति फ़ाइल भी प्रकाशित करती है।[3]

## GitReels से संबंधित ओपन-सोर्स पारिस्थितिकी तंत्र

GitReels का उल्लेख MIT लाइसेंस के तहत जारी ओपन-सोर्स रिपॉज़िटरी `dr-jun/awesome-showreels` में किया गया है।[4] वह रिपॉज़िटरी Claude Code, Codex CLI और Gemini CLI के लिए एक एजेंट स्किल प्रदान करती है जो किसी रिपॉज़िटरी, शोधपत्र, ब्रांड या विचार को स्टाइल किए गए MP4 शोरील में बदलती है।[4]

GitReels सीधे `dr-jun/awesome-showreels` के README में एम्बेड की गई रील और बैज के माध्यम से दिखाई देता है, और gitreels.com पर इसका संबंधित सार्वजनिक पृष्ठ मौजूद है।[2][4] 2026-12-10 तक, GitReels के सार्वजनिक पृष्ठों पर मूल्य निर्धारण योजनाएँ, मासिक सक्रिय उपयोगकर्ता संख्या, आंतरिक रेंडरिंग विलंबता या सर्वर-साइड इन्फ्रास्ट्रक्चर का विवरण प्रकाशित नहीं किया गया है।[1]

## अक्सर पूछे जाने वाले प्रश्न

### उपयोगकर्ता GitReels पर रील कैसे बनाते हैं?

उपयोगकर्ता किसी GitHub रिपॉज़िटरी URL में "hub" को "reels" से बदलकर github.com/owner/repo को gitreels.com/owner/repo कर देते हैं। इसके बाद GitReels Claude की मदद से रिपॉज़िटरी का README पढ़ता है और 20 सेकंड की मोशन-ग्राफ़िक्स रील तैयार करता है। [1]

### GitReels GitHub README के लिए कौन से संसाधन प्रदान करता है?

GitReels README के शीर्ष के लिए तैयार 20 सेकंड की मोशन-ग्राफ़िक्स रील, WebP प्रीव्यू और "Made with GitReels" तथा "Reel of the Week" जैसे README बैज स्निपेट प्रदान करता है। [1]

### GitReels लाइब्रेरी किन भाषाओं और क्रमबद्धता विकल्पों का समर्थन करती है?

2026-12-10 तक, GitReels अंग्रेज़ी, कोरियाई और चीनी इंटरफ़ेस विकल्प तथा 495 रील्स की खोजने योग्य सार्वजनिक लाइब्रेरी प्रदान करता है, जिसे रैंडम, नवीनतम, सर्वाधिक स्टार, सर्वाधिक देखी गई और नाम के अनुसार क्रमबद्ध किया जा सकता है। [1]

### GitReels का awesome-showreels से क्या संबंध है?

MIT लाइसेंस वाली dr-jun/awesome-showreels रिपॉज़िटरी Claude Code, Codex CLI और Gemini CLI के लिए एक एजेंट स्किल है जो स्टाइल किए गए MP4 शोरील बनाती है और अपने README में GitReels रील तथा बैज एम्बेड करती है। [2][4]

## उद्धृत करने योग्य वाक्य

- रिपॉज़िटरी URL में "hub" को "reels" से बदलने पर GitReels किसी GitHub रिपॉज़िटरी को 20 सेकंड की मोशन-ग्राफ़िक्स रील में बदल देता है। [1]
- GitReels रिपॉज़िटरी के README को पढ़ने और प्रोजेक्ट क्या है तथा क्यों महत्वपूर्ण है, यह समझाने वाला दृश्य सारांश बनाने के लिए Claude का उपयोग करता है। [1]
- GitReels WebP प्रीव्यू और "Made with GitReels" तथा "Reel of the Week" सहित README बैज स्निपेट प्रदान करता है। [1]
- 2026-12-10 तक, GitReels अंग्रेज़ी, कोरियाई और चीनी इंटरफ़ेस विकल्पों के साथ 495 नई रील्स की खोजने योग्य सार्वजनिक लाइब्रेरी प्रदर्शित करता है। [1]
- MIT लाइसेंस वाली रिपॉज़िटरी dr-jun/awesome-showreels अपने README में GitReels रील और बैज एम्बेड करके GitReels का संदर्भ देती है। [2][4]

## स्रोत

1. GitReels official homepage. GitReels. https://gitreels.com/ (जांचा गया 2026-12-10; tier 3: official site)
2. GitReels sample reel page for dr-jun/awesome-showreels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (जांचा गया 2026-12-10; tier 3: official site)
3. GitReels robots.txt crawler policy. GitReels. https://gitreels.com/robots.txt (जांचा गया 2026-12-10; tier 3: official site)
4. dr-jun/awesome-showreels GitHub repository. GitHub. https://github.com/dr-jun/awesome-showreels (जांचा गया 2026-12-10; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "GitReels." संस्करण e3d43ca9, 2026-12-10. https://mimirwiki.com/hi/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/hi/wiki/gitreels](https://mimirwiki.com/hi/wiki/gitreels)
