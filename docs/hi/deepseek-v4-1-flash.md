---
title: "DeepSeek-V4.1-Flash"
subtitle: "DeepSeek का ओपन-वेट मल्टीमॉडल MoE मॉडल परिवार, 14 दिसंबर 2026 को DeepSeek-V4.1-Flash-1214 पर अपडेट किया गया"
canonical_url: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
language: hi
page_class: entity
revision_sha256: 5fc3063f2cfdb73cd16f7bd271821325f522856c44271fee3ee4340cd3d0dafc
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash](https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> 10 सितंबर 2026 को पहली बार लॉन्च (552B बेस और 196B Engram पैरामीटर, 1M-टोकन कॉन्टेक्स्ट विंडो) और अक्टूबर में 1017 चेकपॉइंट पर अपडेट होने के बाद, DeepSeek-V4.1-Flash को 14 दिसंबर 2026 को वेब, ऐप और API पर DeepSeek-V4.1-Flash-1214 में अपग्रेड किया गया, जबकि deepseek-flash API नाम और कीमतें अपरिवर्तित रहीं। MIT-लाइसेंस प्राप्त 1214 रिलीज़ लंबी अवधि के कंप्यूटर उपयोग और समानांतर टूल कॉलिंग को बेहतर बनाती है, तथा OSWorld V2.1 के 82-कार्य वाले ऑफ़लाइन सबसेट पर 83.3 स्कोर दर्ज करती है।

DeepSeek-V4.1-Flash, DeepSeek द्वारा टेक्स्ट और विज़न इनपुट के लिए MIT लाइसेंस के तहत जारी किया गया एक ओपन-वेट मल्टीमॉडल मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) मॉडल परिवार है, जिसे deepseek-flash API नाम से होस्ट किया जाता है।

**अन्य नाम:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## मुख्य तथ्य

- **डेवलपर:** DeepSeek [1]
- **नवीनतम चेकपॉइंट:** DeepSeek-V4.1-Flash-1214 (14 दिसं 2026) (स्थिति 2026-12-15) [1]
- **API नाम और मूल्य:** deepseek-flash (14 दिसं अपडेट पर अपरिवर्तित) (स्थिति 2026-12-15) [2]
- **आर्किटेक्चर:** 552B बेस + 196B Engram (कुल 748B), MoE [7]
- **लाइसेंस और कॉन्टेक्स्ट:** MIT लाइसेंस / 1M कॉन्टेक्स्ट, 384K अधिकतम आउटपुट (स्थिति 2026-12-15) [4]

## बुनियादी जानकारी

- **मॉडल परिवार:** DeepSeek-V4.1-Flash [1]
- **श्रेणी:** मल्टीमॉडल MoE भाषा मॉडल [4]
- **लाइसेंस:** MIT (Hugging Face पर ओपन वेट) [5]
- **API मॉडल नाम:** deepseek-flash (1214 से जुड़ा) [4]
- **वर्तमान संस्करण:** DeepSeek-V4.1-Flash-1214 (14 दिसं 2026) [2]
- **पिछला संस्करण:** DeepSeek-V4.1-Flash-1017 (17 अक्टू 2026) [2]
- **तकनीकी रिपोर्ट:** arXiv:2609.19969 (17 सितंबर 2026) [7]
- **प्रशिक्षण हार्डवेयर:** NVIDIA और Ascend 950DT GPU पर संयुक्त प्रशिक्षण [2]

## DeepSeek-V4.1-Flash आर्किटेक्चर और पैरामीटर विवरण

DeepSeek ने 10 सितंबर 2026 को नेटिव विज़न सपोर्ट वाले मल्टीमॉडल मिक्सचर-ऑफ-एक्सपर्ट्स (MoE) मॉडल के रूप में DeepSeek-V4.1-Flash को पेश किया, जिसके बाद 17 सितंबर 2026 को इसकी तकनीकी रिपोर्ट (arXiv:2609.19969) और 17 अक्टूबर 2026 को 1017 चेकपॉइंट जारी किया गया।[1][7] तकनीकी रिपोर्ट में **552 बिलियन बेस पैरामीटर** और **196 बिलियन Engram पैरामीटर** (कुल 748 बिलियन) तथा होस्टेड API पर 1 मिलियन-टोकन कॉन्टेक्स्ट विंडो और 384K तक आउटपुट टोकन का उल्लेख है।[4][7]

दिसंबर 2026 की शुरुआत में, Axel Labs ने एक AMD EPYC 9534 CPU और 468.1 GiB रेज़िडेंट होस्ट RAM के साथ सिंगल 24GB RTX 4090 GPU पर 1017 वेट्स (मूल FP8 + MXFP4 प्रिसिज़न में कुल 748B पैरामीटर) को चलाने का भी प्रदर्शन किया।[8]

## DeepSeek-V4.1-Flash-1214 अपडेट, बेंचमार्क और कंप्यूटर उपयोग

14 दिसंबर 2026 को, DeepSeek ने वेब, ऐप और API में 1017 संस्करण को `DeepSeek-V4.1-Flash-1214` से बदल दिया और बताया कि मॉडल को NVIDIA और Ascend 950DT GPU पर संयुक्त रूप से प्रशिक्षित किया गया तथा Hugging Face पर MIT लाइसेंस के तहत प्रकाशित किया गया।[1][2][5] API उपयोगकर्ता पहले की तरह अपरिवर्तित मूल्य पर थिंकिंग (डिफ़ॉल्ट) और नॉन-थिंकिंग दोनों मोड, विज़न और टूल कॉल के समर्थन के साथ `deepseek-flash` का उपयोग जारी रख सकते हैं।[2][4][6]

| बेंचमार्क (कंपनी द्वारा रिपोर्ट किया गया) | DeepSeek-V4.1-Flash-1214 | रिपोर्ट की गई परीक्षण स्थिति | स्रोत |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Claude Code हार्नेस के साथ प्राप्त कोडिंग एजेंट स्कोर | [2] |
| Terminal Bench Science 0.1 | 46.5 | DeepSeek 14 दिसंबर चेंजलॉग | [2] |
| SWE-sweep | 13.1 | Claude Code हार्नेस के साथ प्राप्त कोडिंग एजेंट स्कोर | [2] |
| OSWorld V2.1 | 83.3 | आधिकारिक ऑफ़लाइन सबसेट (82 कार्य, बिना इंटरनेट पहुंच) | [2] |
| THU-ResearchMath | 65.7 | सिंघुआ विश्वविद्यालय का निजी 65-प्रश्न सेट | [2] |

DeepSeek ने कहा कि `1214` समान आउटपुट लंबाई पर समानांतर टूल कॉलिंग के माध्यम से एंड-टू-एंड वॉल-क्लॉक समय कम करता है और लंबी अवधि के कंप्यूटर उपयोग को मजबूत करता है।[1][2] DeepSeek की कंप्यूटर-यूज़ गाइड मॉडल की स्क्रीन रीज़निंग और एक्शन प्लानिंग को उस बाहरी एजेंट फ्रेमवर्क और लोकल एक्ज़ीक्यूटर से स्पष्ट रूप से अलग रखती है जिसके पास अनुमतियां होती हैं और जो वास्तविक डेस्कटॉप क्रियाएं करता है।[1][3]

## DeepSeek-V4.1-Flash ओपन वेट्स और API एक्सेस

डेवलपर्स या तो Hugging Face से MIT-लाइसेंस वाले `deepseek-ai/DeepSeek-V4.1-Flash-1214` वेट्स को सेल्फ़-होस्ट कर सकते हैं या OpenAI-संगत (`https://api.deepseek.com`) अथवा Anthropic-संगत (`https://api.deepseek.com/anthropic`) प्रारूपों के माध्यम से होस्टेड `deepseek-flash` एंडपॉइंट को कॉल कर सकते हैं।[4][5][6] DeepSeek का मूल्य निर्धारण पृष्ठ `deepseek-flash` के लिए 1M कॉन्टेक्स्ट, 384K अधिकतम आउटपुट, JSON आउटपुट, टूल कॉल, Responses API और विज़न सपोर्ट को अपरिवर्तित दरों पर सूचीबद्ध करता है (प्रति 1M कैश-हिट इनपुट टोकन ऑफ-पीक $0.003 / पीक $0.006 से शुरू)।[4]

## DeepSeek-V4.1-Flash मूल्यांकन सावधानियां और असत्यापित बिंदु

14 दिसंबर 2026 के सभी बेंचमार्क आंकड़े DeepSeek के अपने रिलीज़ नोट्स से हैं और विशिष्ट हार्नेस या सबसेट को दर्शाते हैं, जिनमें 82-कार्य वाला ऑफ़लाइन OSWorld V2.1 सबसेट (बिना इंटरनेट पहुंच) और सिंघुआ विश्वविद्यालय का एक निजी गणित सेट शामिल है।[2] DeepSeek ने स्वयं यह भी कहा कि यद्यपि 1214 बड़े ओपन-सोर्स मॉडलों से मुकाबला करता है, फिर भी अग्रणी मालिकाना मॉडलों के साथ अंतर बना हुआ है।[1]

15 दिसंबर 2026 तक, 1214 बेंचमार्क के स्वतंत्र तृतीय-पक्ष पुनरुत्पादन, प्रतिस्पर्धी मॉडलों के साथ पूर्ण-सुइट तुलना, वास्तविक डेस्कटॉप स्वचालन सफलता दर और तृतीय-पक्ष एजेंट फ्रेमवर्क में संगतता का सत्यापन नहीं हुआ है।[2][3]

## अक्सर पूछे जाने वाले प्रश्न

### 14 दिसंबर 2026 के DeepSeek-V4.1-Flash-1214 अपडेट में क्या बदलाव हुए?

DeepSeek ने वेब, ऐप और API में अक्टूबर के 1017 चेकपॉइंट को DeepSeek-V4.1-Flash-1214 से बदल दिया, जिससे deepseek-flash API नाम और मूल्य अपरिवर्तित रखते हुए लंबी अवधि का कंप्यूटर उपयोग और समानांतर टूल कॉलिंग मजबूत हुई। [1][2][4]

### DeepSeek-V4.1-Flash-1214 के वेट्स किस लाइसेंस के तहत जारी किए गए हैं?

deepseek-ai/DeepSeek-V4.1-Flash-1214 के आधिकारिक Hugging Face मॉडल कार्ड में MIT लाइसेंस सूचीबद्ध है। [5]

### रिपोर्ट किए गए 83.3 OSWorld V2.1 स्कोर का मूल्यांकन कैसे किया गया था?

DeepSeek के चेंजलॉग में उल्लेख है कि 83.3 स्कोर का मूल्यांकन बिना इंटरनेट पहुंच के 82 कार्यों वाले आधिकारिक ऑफ़लाइन सबसेट पर किया गया था, और स्वतंत्र तृतीय-पक्ष पुनरुत्पादन की पुष्टि नहीं हुई है। [2]

### क्या DeepSeek-V4.1-Flash-1214 स्वयं डेस्कटॉप कंप्यूटर को नियंत्रित कर सकता है?

नहीं। DeepSeek की कंप्यूटर-यूज़ गाइड मॉडल के स्क्रीन विश्लेषण और एक्शन निर्णयों को एक बाहरी एजेंट फ्रेमवर्क और स्थानीय निष्पादन प्रोग्राम से अलग करती है जो अनुमतियां रखता है और डेस्कटॉप क्रियाएं करता है। [1][3]

## उद्धृत करने योग्य वाक्य

- 14 दिसंबर 2026 को DeepSeek ने वेब, ऐप और API में DeepSeek-V4.1-Flash-1017 को DeepSeek-V4.1-Flash-1214 से बदल दिया, जबकि deepseek-flash API नाम और मूल्य निर्धारण अपरिवर्तित रखा। [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 को NVIDIA और Ascend 950DT GPU पर संयुक्त रूप से प्रशिक्षित किया गया और MIT लाइसेंस के तहत Hugging Face पर प्रकाशित किया गया। [2][5]
- DeepSeek ने रिपोर्ट किया कि 1214 कार्य का वास्तविक समय घटाने के लिए समानांतर टूल कॉल का उपयोग करता है और इसने 82-कार्य ऑफ़लाइन OSWorld V2.1 सबसेट पर 83.3 तथा Terminal Bench 4.1 पर 61.1 स्कोर प्राप्त किया। [1][2]
- DeepSeek के कंप्यूटर-यूज़ दस्तावेज़ मॉडल की रीज़निंग को बाहरी एजेंट फ्रेमवर्क और डेस्कटॉप एप्लिकेशन संचालित करने वाले स्थानीय निष्पादन प्रोग्राम से अलग करते हैं। [1][3]
- तकनीकी रिपोर्ट arXiv:2609.19969 में 552B बेस पैरामीटर और 196B Engram पैरामीटर (कुल 748B) निर्दिष्ट हैं, तथा होस्टेड API 1M कॉन्टेक्स्ट विंडो और 384K अधिकतम आउटपुट का समर्थन करता है। [4][7]

## समयरेखा

- 2026-09-10: DeepSeek ने MIT-लाइसेंस प्राप्त मल्टीमॉडल MoE मॉडल के रूप में DeepSeek-V4.1-Flash लॉन्च किया। [1]
- 2026-09-17: DeepSeek ने 552B बेस प्लस 196B Engram पैरामीटर और 1M कॉन्टेक्स्ट का विवरण देते हुए तकनीकी रिपोर्ट arXiv:2609.19969 प्रस्तुत की। [7]
- 2026-10-17: DeepSeek ने Hugging Face और API पर DeepSeek-V4.1-Flash-1017 चेकपॉइंट जारी किया। [1][2]
- 2026-12-03: Axel Labs ने एक 24GB RTX 4090 और 468.1 GiB सर्वर RAM पर DeepSeek-V4.1-Flash-1017 चलाने का प्रदर्शन किया। [8]
- 2026-12-14: DeepSeek ने वेब, ऐप और deepseek-flash API को अपरिवर्तित मूल्य और बेहतर कंप्यूटर उपयोग के साथ MIT-लाइसेंस प्राप्त DeepSeek-V4.1-Flash-1214 में अपग्रेड किया। [1][2][5]

## स्रोत

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. प्रकाशित 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (जांचा गया 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. प्रकाशित 2026-12-14. https://api-docs.deepseek.com/updates/ (जांचा गया 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (जांचा गया 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (जांचा गया 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. प्रकाशित 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (जांचा गया 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (जांचा गया 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. प्रकाशित 2026-09-17. https://arxiv.org/html/2609.19969 (जांचा गया 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. प्रकाशित 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (जांचा गया 2026-12-15; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "DeepSeek-V4.1-Flash." संस्करण 5fc3063f, 2026-12-15. https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash](https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash)
