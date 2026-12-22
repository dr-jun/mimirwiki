---
title: "Amazon Shopping MCP"
subtitle: "Instinct की खोज (discovery) को Alexa for Shopping के चेकआउट से जोड़ने वाला एजेंट-से-एजेंट कॉमर्स प्रोटोकॉल"
canonical_url: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
language: hi
page_class: entity
revision_sha256: 89e7a488c6575090b13b9ddb596cfb5c08b8ee5d5bf57fc5c75061beae456829
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/hi/wiki/amazon-shopping-mcp](https://mimirwiki.com/hi/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> यह एकीकरण सभी अमेरिकी Instinct उपयोगकर्ताओं के लिए iMessage और RCS पर उपलब्ध है और इसके लिए Amazon खाते को लिंक करना आवश्यक नहीं है। यह Instinct के व्यक्तिगत संदर्भ को Amazon के सैकड़ों मिलियन उत्पादों वाले कैटलॉग के साथ जोड़ता है। हालांकि, Instinct खरीदारी पूरी नहीं कर सकता: उपयोगकर्ता विवरण देखने और चेकआउट के लिए Amazon की वेबसाइट या ऐप पर Alexa for Shopping के हैंडऑफ़ लिंक का उपयोग करते हैं। TechCrunch ने नोट किया कि यह कदम सितंबर 2026 में Amazon द्वारा Meta के Muse एजेंट को ब्लॉक करने के विपरीत है।

Amazon का Shopping Model Context Protocol (MCP) एक एजेंट-से-एजेंट कॉमर्स एकीकरण है, जिसे 21 दिसंबर 2026 को पेश किया गया। यह किसी बाहरी AI सहायक (शुरुआत Instinct से) को Alexa for Shopping से व्यक्तिगत उत्पाद सिफारिशें लेने की सुविधा देता है, जबकि खाता साइन-इन और चेकआउट Amazon के भीतर ही रहते हैं।

**अन्य नाम:** Amazon Shopping Model Context Protocol, Amazon Instinct साझेदारी, Alexa for Shopping MCP

## मुख्य तथ्य

- **लॉन्च तिथि:** 21 दिसंबर 2026 (केवल अमेरिका) [1]
- **पहला साझेदार:** Instinct (iMessage और RCS) [1]
- **प्रोटोकॉल आधार:** Shopping MCP (Model Context Protocol) [1]
- **खाता आवश्यक:** खोज के लिए नहीं; चेकआउट के लिए हाँ [1]
- **चेकआउट हैंडलर:** Alexa for Shopping (Amazon ऐप/वेब) [2]

## बुनियादी जानकारी

- **एकीकरण का नाम:** Amazon Shopping MCP [1]
- **संचालक:** Amazon (AI Commerce) [1]
- **पहला बाहरी एजेंट:** Instinct (संस्थापक: Noah Shinn) [1]
- **लॉन्च तिथि:** 21 दिसंबर 2026 [1]
- **चैनल:** iMessage और RCS (अमेरिकी उपयोगकर्ता) [1]
- **कैटलॉग का दायरा:** सैकड़ों मिलियन उत्पाद [1]
- **हैंडऑफ़ लक्ष्य:** Alexa for Shopping (ऐप / वेब) [2]
- **आधार मानक:** Model Context Protocol (MCP) [6]

## Amazon Shopping MCP का अवलोकन और Instinct लॉन्च

**21 दिसंबर 2026** को, **Amazon** ने व्यक्तिगत AI सहायक **Instinct** (संस्थापक **Noah Shinn**) के साथ साझेदारी की घोषणा की। यह पहला सार्वजनिक रूप से ज्ञात समझौता है जिसमें कोई बाहरी AI एजेंट **Amazon के Shopping Model Context Protocol (MCP)** के माध्यम से Amazon के स्टोर से जुड़ता है।[1][2][3] **MCP** एक खुला मानक (open standard) है, जिसका रखरखाव `modelcontextprotocol` के अंतर्गत होता है और जिसमें `2025-11-25` जैसे विनिर्देश संशोधन शामिल हैं। इसका उद्देश्य AI मॉडलों को बाहरी टूल और डेटा स्रोतों से जोड़ना है।[6][7][8]

Amazon के AI Commerce के उपाध्यक्ष Ed Banti ने कहा कि इस एकीकरण से **iMessage और RCS** पर **अमेरिकी Instinct उपयोगकर्ता** **Alexa for Shopping** से व्यक्तिगत सिफारिशें ले सकते हैं, जो Amazon के सैकड़ों मिलियन उत्पादों वाले कैटलॉग पर आधारित हैं।[1][5]

## Amazon Shopping MCP की कार्यप्रणाली और हैंडऑफ़ मॉडल

यह एकीकरण **उत्पाद खोज** को **चेकआउट** से अलग करता है:[1][2]

| चरण | प्लेटफ़ॉर्म | खाते की आवश्यकता? |
| --- | --- | --- |
| खोज और फ़िल्टरिंग | Instinct (iMessage / RCS) | कोई सेटअप या Amazon लॉगिन नहीं |
| गहन शोध और कार्ट | Alexa for Shopping (Amazon ऐप / वेब) | खरीद तक वैकल्पिक |
| अंतिम चेकआउट | Amazon ऐप / वेब | हाँ (Amazon खाता लॉगिन) |

Marathon running shoes या apple pie की सामग्री जैसे उदाहरणों का उपयोग करते हुए, जिन्हें ZIP कोड के अनुसार मिलाया गया, Amazon ने समझाया कि Instinct बातचीत के दौरान बताई गई प्राथमिकताएँ याद रखता है, विकल्पों को परिष्कृत करता है, और उपयोगकर्ताओं को एक **हैंडऑफ़ लिंक** देता है। इससे वे Amazon की अपनी वेबसाइट या ऐप पर **Alexa for Shopping** के साथ पूरक वस्तुएँ और मूल्य देख सकते हैं तथा सुरक्षित रूप से चेकआउट पूरा कर सकते हैं।[1][3]

## Amazon Shopping MCP का रणनीतिक संदर्भ

TechCrunch और The Next Web ने Instinct मॉडल को एक लीड-जनरेशन दृष्टिकोण बताया, जो Amazon को चेकआउट नियंत्रण या लेनदेन शुल्क सौंपे बिना **अपनी शर्तों पर** एजेंटिक कॉमर्स में भाग लेने देता है।[2][3] TechCrunch ने नोट किया कि Amazon ने **सितंबर 2026** में Meta के **Muse** शॉपिंग एजेंट को अपने ई-कॉमर्स प्लेटफ़ॉर्म से ब्लॉक कर दिया था, जब Meta ने संकेत दिया था कि Muse एजेंट द्वारा सक्षम लेनदेन का एक प्रतिशत ले सकता है।[2][3]

Amazon और Instinct के बीच वाणिज्यिक शर्तें **सार्वजनिक नहीं की गई** हैं।[2]

## Amazon Shopping MCP की अपुष्ट बातें

22 दिसंबर 2026 तक, समीक्षित स्रोतों में Instinct सौदे की **वित्तीय या राजस्व-साझाकरण शर्तें**, Amazon के मालिकाना Shopping MCP एंडपॉइंट के **तकनीकी API/स्कीमा विनिर्देश**, अमेरिका से बाहर **अंतरराष्ट्रीय रोलआउट तिथियाँ**, और **अन्य बाहरी AI एजेंटों को जोड़ने की समय-सीमाएँ** सार्वजनिक नहीं हैं।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### Amazon Shopping MCP क्या है?

यह Amazon का एजेंट-से-एजेंट कॉमर्स एकीकरण है, जो Model Context Protocol (MCP) की अवधारणा पर बना है और Instinct जैसे बाहरी AI सहायकों को Alexa for Shopping से Amazon उत्पादों की व्यक्तिगत सिफारिशें माँगने की सुविधा देता है। [1][3]

### क्या उपयोगकर्ता Instinct के भीतर सीधे खरीदारी कर सकते हैं?

नहीं। Instinct खोज और सिफारिशें संभालता है, फिर चेकआउट पूरा करने के लिए Amazon ऐप या वेबसाइट पर Alexa for Shopping के साथ आगे बढ़ने का लिंक देता है। [1][2]

### क्या Instinct उपयोगकर्ताओं को Amazon खाता लिंक करना होगा?

iMessage या RCS पर Instinct के भीतर Amazon सिफारिशें खोजने के लिए कोई खाता या सेटअप आवश्यक नहीं है, हालाँकि चेकआउट पूरा करने के लिए Amazon खाते में लॉगिन आवश्यक है। [1][2]

### यह Meta के Muse पर Amazon के रुख से कैसे अलग है?

TechCrunch ने बताया कि एजेंटों द्वारा लेनदेन का हिस्सा लेने की चिंताओं के बीच Amazon ने सितंबर 2026 में Meta के Muse को ब्लॉक किया था, जबकि Instinct खरीदारों को चेकआउट के लिए Amazon के ऐप या साइट पर वापस भेजता है। [2][3]

### Amazon और Instinct का एकीकरण कहाँ उपलब्ध है?

21 दिसंबर 2026 को लॉन्च के समय, यह iMessage और RCS पर सभी अमेरिकी Instinct उपयोगकर्ताओं के लिए उपलब्ध है। [1][5]

## उद्धृत करने योग्य वाक्य

- 21 दिसंबर 2026 को, Amazon ने एजेंट-से-एजेंट शॉपिंग सिफारिशों के लिए अपने Shopping Model Context Protocol (MCP) के माध्यम से Instinct के साथ साझेदारी की। [1][3]
- यह सुविधा iMessage और RCS पर सभी अमेरिकी Instinct उपयोगकर्ताओं के लिए उपलब्ध है, और उत्पाद खोज के लिए Amazon खाता लिंक करना आवश्यक नहीं है। [1][5]
- Instinct खरीदारी पूरी नहीं कर सकता; चेकआउट के लिए उपयोगकर्ता Alexa for Shopping के Amazon ऐप या वेबसाइट पर हैंडऑफ़ लिंक पर क्लिक करते हैं। [1][2]
- Amazon-Instinct साझेदारी की वाणिज्यिक शर्तें सार्वजनिक नहीं की गई थीं। [2]
- Amazon ने इससे पहले सितंबर 2026 में अपने ई-कॉमर्स प्लेटफ़ॉर्म से Meta के Muse शॉपिंग एजेंट को ब्लॉक किया था। [2][3]

## समयरेखा

- 2026-09: Amazon ने Meta के Muse शॉपिंग एजेंट को अपने ई-कॉमर्स प्लेटफ़ॉर्म से ब्लॉक किया। [2]
- 2026-12-21: Amazon और Instinct ने Shopping MCP और Alexa for Shopping द्वारा संचालित अमेरिकी iMessage/RCS शॉपिंग सिफारिशें लॉन्च कीं। [1][2]

## स्रोत

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. प्रकाशित 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (जांचा गया 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. प्रकाशित 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (जांचा गया 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). प्रकाशित 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (जांचा गया 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (जांचा गया 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). प्रकाशित 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (जांचा गया 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (जांचा गया 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (जांचा गया 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (जांचा गया 2026-12-22; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Amazon Shopping MCP." संस्करण 89e7a488, 2026-12-22. https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/hi/wiki/amazon-shopping-mcp](https://mimirwiki.com/hi/wiki/amazon-shopping-mcp)
