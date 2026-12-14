---
title: "OCRia-nano"
subtitle: "LiteParse के लिए LlamaIndex द्वारा विकसित CPU-अनुकूलित ओपन-वेट दस्तावेज़ OCR और लेआउट पार्सिंग मॉडल परिवार"
canonical_url: https://mimirwiki.com/hi/wiki/ocria-nano
language: hi
page_class: entity
revision_sha256: 2fffac2e68ed37835651d802e47fdd668aa0f2105e1b09ad9336fb69203ffbc2
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/ocria-nano.md
  txt: https://mimirwiki.com/hi/wiki/ocria-nano.txt
  json: https://mimirwiki.com/hi/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/hi/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/hi/wiki/ocria-nano](https://mimirwiki.com/hi/wiki/ocria-nano)

# OCRia-nano

> 23 नवंबर 2026 को प्रकाशित 81 लाख पैरामीटर वाले OCRia-nano-1 शोधपत्र के बाद, LlamaIndex ने 10 दिसंबर 2026 को OCRia-nano-1.5 जारी किया। 1.5 पाइपलाइन में पुनर्निर्मित टेक्स्ट डिटेक्शन, रिकग्निशन और लेआउट मॉडल के साथ कुल 3.2 करोड़ पैरामीटर हैं, जो LlamaIndex के 16-कोर CPU बेंचमार्क में प्रति सेकंड 26 पृष्ठ की गति प्राप्त करती है और इसके ओपन वेट्स संशोधित OpenRAIL लाइसेंस के तहत Hugging Face पर वितरित किए गए हैं।

OCRia-nano एक CPU-आधारित दस्तावेज़ पहचान और पार्सिंग मॉडल परिवार है जिसे LlamaIndex ने अपने ओपन-सोर्स स्थानीय पार्सर LiteParse के लिए विकसित किया है, जो सर्वर GPU की आवश्यकता के बिना स्कैन किए गए और मूल दस्तावेज़ों से पाठ, तालिकाएं और पठन क्रम निकालता है।

**अन्य नाम:** OCRia-nano-1.5, OCRia-nano-1

## मुख्य तथ्य

- **डेवलपर:** LlamaIndex [1]
- **नवीनतम संस्करण:** OCRia-nano-1.5 (10 दिसंबर 2026) [1]
- **पाइपलाइन आकार (1.5):** 3.2 करोड़ पैरामीटर (v1 में 81 लाख की तुलना में) [1]
- **रिपोर्ट की गई CPU गति:** 16-कोर CPU पर 26 पृष्ठ/सेकंड (डेवलपर परीक्षण) [1]
- **लाइसेंस:** संशोधित OpenRAIL लाइसेंस [4]

## बुनियादी जानकारी

- **मॉडल परिवार:** OCRia-nano [3]
- **डेवलपर:** LlamaIndex [1]
- **लक्षित रनटाइम:** स्थानीय CPU (LiteParse) [5]
- **v1.5 रिलीज़ तिथि:** 10 दिसंबर 2026 [1]
- **v1.5 पैरामीटर:** कुल 3.2 करोड़ [1]
- **वेट्स लाइसेंस:** संशोधित OpenRAIL [4]

## उद्देश्य और LiteParse के भीतर भूमिका

OCRia-nano, LlamaIndex का हल्का, CPU-केंद्रित दस्तावेज़ पार्सिंग मॉडल परिवार है जिसे LiteParse के भीतर स्थानीय रूप से चलने के लिए डिज़ाइन किया गया है और यह OCRia-1.5 जैसे सर्वर-स्तरीय GPU मॉडल से अलग है।[1][2][5] प्रत्येक पृष्ठ को GPU पर एक बड़े विज़न-लैंग्वेज मॉडल से चलाने के बजाय, LiteParse उपलब्ध होने पर मूल PDF पाठ और ज्यामिति निकालता है और ऑप्टिकल कैरेक्टर रिकग्निशन (OCR), तालिका संरचना तथा दस्तावेज़ के पठन क्रम के लिए OCRia-nano मॉडल को कॉल करता है।[5][7]

डेवलपर LiteParse गाइड और LiteParse CLI संदर्भ में प्रलेखित कमांड-लाइन विकल्पों के माध्यम से सीधे OCRia-nano का उपयोग कर सकते हैं।[2][6]

## OCRia-nano-1 से OCRia-nano-1.5 तक का विकास

23 नवंबर 2026 को, LlamaIndex के शोधकर्ताओं लोगन मार्केविच और साइमन सुओ ने arXiv पर OCRia-nano-1 प्रीप्रिंट पोस्ट किया, जिसमें LiteParse स्थानिक निष्कर्षण और संयुक्त तालिका तथा लेआउट पुनर्निर्माण मॉडल (LayoutNet) को जोड़ने वाली 81 लाख पैरामीटर वाली CPU पार्सिंग पाइपलाइन का वर्णन किया गया, जिसने 16 vCPU पर प्रति सेकंड 27.8 पृष्ठ और ParseBench-2 पर 59.2 स्कोर की रिपोर्ट की।[7]

10 दिसंबर 2026 को, LlamaIndex ने मॉडल आर्किटेक्चर का पुनर्निर्माण करते हुए, टेक्स्ट डिटेक्शन और रिकग्निशन को मजबूत करते हुए और अधिक विविध दस्तावेज़ प्रकारों पर प्रशिक्षण का विस्तार करते हुए OCRia-nano-1.5 जारी किया।[1] 1.5 दस्तावेज़ पहचान पाइपलाइन में कुल 3.2 करोड़ पैरामीटर हैं और यह स्कैन किए गए दस्तावेज़ों में पाठ, तालिकाओं और लेआउट को संसाधित करती है।[1][2]

## डेवलपर बेंचमार्क शर्तें और लाइसेंसिंग

10 दिसंबर 2026 के अपने लॉन्च पोस्ट में, LlamaIndex ने अपने 16-कोर CPU बेंचमार्क वातावरण में OCRia-nano-1.5 के लिए प्रति सेकंड 26 पृष्ठों के थ्रूपुट की सूचना दी।[1] यह आंकड़ा सभी उपभोक्ता या सर्वर प्रोसेसर में गारंटीकृत गति के बजाय 16-कोर CPU सेटअप पर डेवलपर के परीक्षण कॉन्फ़िगरेशन को दर्शाता है।[1]

मॉडल वेट्स रिपॉजिटरी की `LICENSE` फ़ाइल में प्रदान किए गए संशोधित OpenRAIL लाइसेंस के तहत Hugging Face (`llamaindex/OCRia-nano`, 10 दिसंबर 2026 को अपडेट किया गया) पर होस्ट किए गए हैं।[3][4]

## अपुष्ट क्रॉस-हार्डवेयर और बहुभाषी पुनरुत्पादकता

14 दिसंबर 2026 तक, यह स्वतंत्र तृतीय-पक्ष बेंचमार्क द्वारा असत्यापित है कि क्या OCRia-nano-1.5 विभिन्न दस्तावेज़ प्रकारों, गैर-अंग्रेज़ी भाषाओं, शोर वाले स्कैन और विभिन्न CPU आर्किटेक्चर में डेवलपर द्वारा रिपोर्ट किए गए प्रति सेकंड 26 पृष्ठ के थ्रूपुट और सटीकता को दोहराता है।[1][3]

## अक्सर पूछे जाने वाले प्रश्न

### OCRia-nano-1.5 किन दस्तावेज़ तत्वों को संसाधित करता है?

OCRia-nano-1.5, LiteParse के लिए 3.2 करोड़ पैरामीटर वाली CPU पाइपलाइन है जो स्कैन किए गए और मूल दस्तावेज़ों से पाठ, तालिकाएं और लेआउट या पठन क्रम निकालती है। [1][2][5]

### प्रति सेकंड 26 पृष्ठ की गति किन परिस्थितियों में मापी गई थी?

LlamaIndex ने 10 दिसंबर 2026 को घोषित अपने स्वयं के 16-कोर CPU बेंचमार्क परीक्षण में OCRia-nano-1.5 के लिए प्रति सेकंड 26 पृष्ठ की गति की सूचना दी। [1]

### OCRia-nano-1.5, OCRia-nano-1 से किस प्रकार भिन्न है?

OCRia-nano-1 (23 नवंबर 2026 arXiv पेपर) में 81 लाख पैरामीटर वाली पाइपलाइन का उपयोग किया गया था, जबकि OCRia-nano-1.5 (10 दिसंबर 2026) ने मजबूत टेक्स्ट डिटेक्शन और रिकग्निशन के साथ आर्किटेक्चर को 3.2 करोड़ पैरामीटर तक पुनर्निर्मित किया। [1][7]

### OCRia-nano मॉडल वेट्स पर कौन सा लाइसेंस लागू होता है?

Hugging Face (llamaindex/OCRia-nano) पर सार्वजनिक मॉडल वेट्स संशोधित OpenRAIL लाइसेंस के तहत वितरित किए जाते हैं। [3][4]

## उद्धृत करने योग्य वाक्य

- LlamaIndex ने 10 दिसंबर 2026 को LiteParse के लिए 3.2 करोड़ पैरामीटर वाली CPU-आधारित OCR और लेआउट पार्सिंग पाइपलाइन के रूप में OCRia-nano-1.5 जारी किया। [1][2][5]
- LlamaIndex ने बताया कि OCRia-nano-1.5 उनके 16-कोर CPU बेंचमार्क परीक्षण में प्रति सेकंड 26 पृष्ठ संसाधित करता है। [1]
- पिछले OCRia-nano-1 arXiv शोधपत्र (23 नवंबर 2026) ने LiteParse को LayoutNet के साथ संयोजित करने वाली 81 लाख पैरामीटर की CPU पार्सिंग पाइपलाइन प्रस्तुत की थी। [7]
- Hugging Face (llamaindex/OCRia-nano) पर होस्ट किए गए सार्वजनिक OCRia-nano वेट्स संशोधित OpenRAIL लाइसेंस द्वारा शासित हैं। [3][4]

## समयरेखा

- 2026-11-23: LlamaIndex के शोधकर्ताओं ने LiteParse के लिए 81 लाख पैरामीटर CPU पार्सिंग पाइपलाइन का विवरण देते हुए OCRia-nano-1 arXiv शोधपत्र पोस्ट किया। [7]
- 2026-12-10: LlamaIndex ने OCRia-nano-1.5 (3.2 करोड़ पैरामीटर, 16-कोर CPU पर 26 पृष्ठ/सेकंड) जारी किया और Hugging Face मॉडल रिपॉजिटरी अपडेट की। [1][3]

## स्रोत

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. प्रकाशित 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (जांचा गया 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (जांचा गया 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). प्रकाशित 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (जांचा गया 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (जांचा गया 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (जांचा गया 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (जांचा गया 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. प्रकाशित 2026-11-23. https://arxiv.org/abs/2611.38018 (जांचा गया 2026-12-14; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "OCRia-nano." संस्करण 2fffac2e, 2026-12-14. https://mimirwiki.com/hi/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/hi/wiki/ocria-nano](https://mimirwiki.com/hi/wiki/ocria-nano)
