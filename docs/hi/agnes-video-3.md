---
title: "Agnes Video 3.0 Preview"
subtitle: "Agnes AI का टेक्स्ट-टू-वीडियो जनरेशन प्रीव्यू मॉडल जो API के माध्यम से 1080p ऑडियो-वीडियो आउटपुट देता है"
canonical_url: https://mimirwiki.com/hi/wiki/agnes-video-3
language: hi
page_class: entity
revision_sha256: 732419e39569ae812f699c58e4cce7a1eba8dd229944257b106bb0b6188ae7bc
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/hi/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/hi/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/hi/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/hi/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  ru: https://mimirwiki.com/ru/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/hi/wiki/agnes-video-3](https://mimirwiki.com/hi/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> दिसंबर 2026 में, Agnes AI ने घोषणा की कि Agnes Video 3.0 Preview ने 6,362 ब्लाइंड पेयरवाइज वोटों में 1,178 की Elo रेटिंग के साथ Artificial Analysis AA-Video-T2V v2.1 टेक्स्ट-टू-वीडियो लीडरबोर्ड पर पहला स्थान प्राप्त किया। आधिकारिक API दस्तावेज़ 1080p टेक्स्ट-टू-वीडियो जनरेशन की सूचीबद्ध कीमत 0.08 अमेरिकी डॉलर प्रति सेकंड (4.80 डॉलर प्रति मिनट) बताते हैं, जबकि स्वतंत्र डेवलपर विश्लेषण एसिंक्रोनस पोलिंग और रेट लिमिट जैसी परिचालन सीमाओं की ओर ध्यान दिलाते हैं।

Agnes Video 3.0 Preview (मॉडल आईडी: agnes-video-3.0-preview) Agnes AI द्वारा विकसित एक टेक्स्ट-टू-वीडियो जनरेशन प्रीव्यू मॉडल है जो एसिंक्रोनस API के माध्यम से टेक्स्ट प्रॉम्प्ट से सिंक्रोनाइज़्ड ऑडियो के साथ 1080p वीडियो तैयार करता है।

**अन्य नाम:** agnes-video-3.0-preview, Agnes Video 3.0

## मुख्य तथ्य

- **डेवलपर:** Agnes AI [1]
- **API मॉडल आईडी:** agnes-video-3.0-preview [1]
- **रिज़ॉल्यूशन और सूची मूल्य:** 0.08 USD प्रति सेकंड पर 1080p [1]
- **रिपोर्ट की गई बेंचमार्क रैंक:** AA-Video-T2V v2.1 पर #1 (Elo 1,178) [2]
- **मोडैलिटी:** ऑडियो के साथ टेक्स्ट-टू-वीडियो [2]

## बुनियादी जानकारी

- **मॉडल का नाम:** Agnes Video 3.0 Preview [1]
- **मॉडल आईडी:** agnes-video-3.0-preview [1]
- **डेवलपर:** Agnes AI [1]
- **आउटपुट फ़ॉर्मेट:** ध्वनि के साथ 1080p वीडियो (15 सेकंड तक) [4]
- **सूची मूल्य:** 0.08 USD/सेकंड (4.80 USD/मिनट) [1]
- **घोषणा:** दिसंबर 2026 [2]

## मॉडल क्षमताएं और API विनिर्देश

Agnes Video 3.0 Preview (API पहचानकर्ता `agnes-video-3.0-preview`) Agnes AI का प्रीव्यू-चरण का टेक्स्ट-टू-वीडियो मॉडल है जो टेक्स्ट प्रॉम्प्ट से ध्वनि के साथ 1080p वीडियो बनाता है।[1][2] आधिकारिक दस्तावेज़ में इसका सूची मूल्य 0.08 अमेरिकी डॉलर प्रति सेकंड (5-सेकंड की क्लिप के लिए 0.40 USD या प्रति मिनट 4.80 USD के बराबर) बताया गया है, और सूची मूल्य से परिवर्तित Agent Plan क्रेडिट के माध्यम से प्राथमिकता पहुंच दी जाती है।[1][4][6]

यह API एसिंक्रोनस रूप से काम करता है: डेवलपर टेक्स्ट-टू-वीडियो निर्माण कार्य सबमिट करते हैं और तैयार वीडियो आउटपुट प्राप्त करने के लिए कार्य पूरा होने तक पोलिंग करते हैं।[1] Agnes AI की रिलीज़ सामग्री बताती है कि मॉडल ऑडियो के साथ 15 सेकंड तक का वीडियो बनाता है, जबकि स्वतंत्र तकनीकी समीक्षाओं में उल्लेख किया गया है कि प्रीव्यू API केवल टेक्स्ट-टू-वीडियो का समर्थन करता है।[4][5]

## Artificial Analysis लीडरबोर्ड परिणाम

11 दिसंबर 2026 को PR Newswire के माध्यम से जारी एक प्रेस विज्ञप्ति में, Agnes AI ने कहा कि 9 दिसंबर 2026 को Agnes Video 3.0 Preview ने 6,362 ब्लाइंड पेयरवाइज वोटों के आधार पर 1,178 की Elo रेटिंग के साथ Artificial Analysis AA-Video-T2V v2.1 टेक्स्ट-टू-वीडियो लीडरबोर्ड पर पहला स्थान प्राप्त किया।[2][3] इस बेंचमार्क में, मूल्यांकनकर्ता मॉडल के नाम देखे बिना एक ही टेक्स्ट प्रॉम्प्ट से ध्वनि के साथ बनाए गए दो वीडियो की तुलना करते हैं।[2]

Agnes AI ने बताया कि घोषणा के समय मॉडल ने Utopai X और Wan 3.0 दोनों से छह Elo अंक अधिक हासिल किए तथा लाइटिंग एंड मटीरियल्स, ऑडियो सिंक्रोनाइज़ेशन और मूल्यांकित दस उपयोग-मामला श्रेणियों में से चार में पहला स्थान प्राप्त किया।[2] चूंकि नए मॉडल और वोट जुड़ने के साथ Artificial Analysis लीडरबोर्ड लगातार अपडेट होता रहता है, इसलिए प्रकाशित रैंकिंग माप के समय का एक स्नैपशॉट दर्शाती हैं।[3]

## प्रोडक्शन सीमाएं और डेवलपर समीक्षाएं

10 दिसंबर और 12 दिसंबर 2026 को प्रकाशित स्वतंत्र डेवलपर विश्लेषणों में लीडरबोर्ड रैंकिंग और प्रोडक्शन API व्यवहार के बीच अंतर की जांच की गई।[4][6] समीक्षाओं में लीडरबोर्ड के शीर्ष पर कम Elo अंतर, श्रेणी-वार रैंकिंग में अंतर, API रेट लिमिट (टियर के आधार पर प्रति मिनट 2 से 5 अनुरोध बताए गए), एसिंक्रोनस पोलिंग टाइमआउट और Agent Plan शर्तों के तहत क्रेडिट-रूपांतरण बिलिंग को प्रमुखता से रेखांकित किया गया।[1][4][6]

## अपुष्ट सामान्य उपलब्धता और दीर्घकालिक शर्तें

13 दिसंबर 2026 तक, बाहरी वीडियो मूल्यांकन सूट में स्वतंत्र पुनरुत्पादकता, प्रीव्यू चरण की समाप्ति तिथि, और प्रीव्यू के बाद के मूल्य निर्धारण, रेट लिमिट तथा सुविधा विस्तार (जैसे इमेज-टू-वीडियो समर्थन) की Agnes AI द्वारा पुष्टि नहीं की गई है।[1][4]

## अक्सर पूछे जाने वाले प्रश्न

### Agnes Video 3.0 Preview क्या बनाता है और इसकी कीमत क्या है?

Agnes Video 3.0 Preview agnes-video-3.0-preview API के माध्यम से टेक्स्ट प्रॉम्प्ट से सिंक्रोनाइज़्ड ऑडियो के साथ 1080p वीडियो बनाता है, जिसकी सूची कीमत 0.08 अमेरिकी डॉलर प्रति सेकंड (5 सेकंड के लिए $0.40) है। [1][4]

### Artificial Analysis लीडरबोर्ड ने क्या मापा?

AA-Video-T2V v2.1 लीडरबोर्ड ऑडियो के साथ टेक्स्ट-टू-वीडियो आउटपुट की ब्लाइंड मानवीय पेयरवाइज तुलना का उपयोग करता है। Agnes AI ने दिसंबर 2026 में 6,362 वोटों से 1,178 का Elo स्कोर दर्ज किया। [2][3]

### प्रोडक्शन API की स्थितियां लीडरबोर्ड रैंकिंग से किस प्रकार भिन्न हैं?

लीडरबोर्ड ब्लाइंड पेयरवाइज दृश्य और ऑडियो वरीयता को मापता है, जबकि प्रोडक्शन API उपयोग एसिंक्रोनस टास्क पोलिंग, रेट लिमिट, Agent Plan क्रेडिट नियमों और केवल टेक्स्ट-टू-वीडियो इनपुट सीमाओं के अधीन है। [1][4][6]

### Agnes Video 3.0 प्रीव्यू चरण से बाहर कब आएगा?

13 दिसंबर 2026 तक, Agnes AI ने प्रीव्यू समाप्ति तिथि की घोषणा नहीं की है और न ही प्रीव्यू के बाद के मूल्य निर्धारण व उपलब्धता को अंतिम रूप दिया है। [1][4]

## उद्धृत करने योग्य वाक्य

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) Agnes AI का 1080p टेक्स्ट-टू-वीडियो प्रीव्यू मॉडल है, जिसकी कीमत आधिकारिक API दस्तावेज़ में 0.08 अमेरिकी डॉलर प्रति सेकंड सूचीबद्ध है। [1][4]
- Agnes AI ने घोषणा की कि Agnes Video 3.0 Preview ने 6,362 ब्लाइंड वोटों में 1,178 की Elo रेटिंग के साथ Artificial Analysis AA-Video-T2V v2.1 लीडरबोर्ड पर पहला स्थान हासिल किया। [2][3]
- रिपोर्ट किए गए AA-Video-T2V v2.1 स्नैपशॉट में, Agnes Video 3.0 Preview ने Utopai X और Wan 3.0 से छह Elo अंकों की बढ़त बनाई और लाइटिंग एंड मटीरियल्स तथा ऑडियो सिंक्रोनाइज़ेशन में पहला स्थान प्राप्त किया। [2]
- स्वतंत्र डेवलपर समीक्षाओं में कहा गया कि प्रोडक्शन उपयोग में एसिंक्रोनस पोलिंग, API रेट लिमिट, Agent Plan क्रेडिट रूपांतरण और केवल टेक्स्ट-टू-वीडियो समर्थन शामिल हैं। [1][4][6]

## समयरेखा

- 2026-12-09: Agnes AI ने Artificial Analysis टेक्स्ट-टू-वीडियो लीडरबोर्ड पर Agnes Video 3.0 Preview के #1 स्थान (Elo 1,178) पर पहुंचने की घोषणा की। [2]
- 2026-12-10: तकनीकी मीडिया और डेवलपर प्रकाशनों ने Agnes Video 3.0 Preview के API पैरामीटर, कीमत ($0.08/सेकंड) और रेट लिमिट की समीक्षा की। [5][6]
- 2026-12-11: Agnes AI ने 6,362-वोट वाले AA-Video-T2V v2.1 बेंचमार्क विवरण के साथ PR Newswire विज्ञप्ति जारी की। [2]
- 2026-12-12: Nureta ने Agnes Video 3.0 Preview API मूल्य निर्धारण, सीमाओं और सामग्री नीति शर्तों का स्वतंत्र विश्लेषण प्रकाशित किया। [4]

## स्रोत

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (जांचा गया 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). प्रकाशित 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (जांचा गया 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (जांचा गया 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. प्रकाशित 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (जांचा गया 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. प्रकाशित 2026-12-10. https://www.ithome.com/1/039/640.htm (जांचा गया 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. प्रकाशित 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (जांचा गया 2026-12-13; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Agnes Video 3.0 Preview." संस्करण 732419e3, 2026-12-13. https://mimirwiki.com/hi/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/hi/wiki/agnes-video-3](https://mimirwiki.com/hi/wiki/agnes-video-3)
