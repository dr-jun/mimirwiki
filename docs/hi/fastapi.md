---
title: "FastAPI"
subtitle: "MCP समर्थन वाला वेब API बनाने का Python फ़्रेमवर्क"
canonical_url: https://mimirwiki.com/hi/wiki/fastapi
language: hi
page_class: entity
revision_sha256: a57ac221caa0023358f3a067b37e122d18affa239dcae6998ffe1a1eb9b61731
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/hi/wiki/fastapi.md
  txt: https://mimirwiki.com/hi/wiki/fastapi.txt
  json: https://mimirwiki.com/hi/wiki/fastapi.json
  jsonld: https://mimirwiki.com/hi/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/hi/wiki/fastapi](https://mimirwiki.com/hi/wiki/fastapi)

# FastAPI

> FastAPI वेब API बनाने के लिए एक मुफ़्त, ओपन-सोर्स Python फ़्रेमवर्क है, जो किसी ऑनलाइन सेवा का वह हिस्सा है जिसे अन्य प्रोग्राम कॉल करते हैं। इसका नवीनतम संस्करण 0.170.1 है, जो 28 दिसंबर, 2026 को जारी हुआ और इसके लिए Python 3.11 या नए संस्करण की आवश्यकता होती है। संस्करण 0.169.0 से, FastAPI एक MCP सर्वर भी चला सकता है, जिससे ChatGPT और Claude जैसे AI सहायक इसके फ़ंक्शन को कॉल कर सकते हैं। वेब API के लिए लिखी गई लॉगिन जाँचें उन MCP टूल्स की सुरक्षा नहीं करती हैं, जिनके लिए अलग प्रमाणीकरण की आवश्यकता होती है। 2024 के एक सर्वेक्षण में, 38% Python डेवलपर्स ने कहा कि वे FastAPI का उपयोग करते हैं, जो Django (35%) या Flask (34%) से अधिक है।

FastAPI एक मुफ़्त, ओपन-सोर्स फ़्रेमवर्क है जिसका उपयोग Python प्रोग्रामिंग भाषा में वेब API बनाने के लिए किया जाता है। वेब API किसी ऑनलाइन सेवा का वह भाग होता है जिसे अन्य प्रोग्राम डेटा या कार्यों का अनुरोध करने के लिए कॉल करते हैं। Sebastián Ramírez ने FastAPI बनाया था, और इसका पहला संस्करण 8 दिसंबर, 2018 को आया था। 27 दिसंबर, 2026 को जारी किए गए संस्करण 0.169.0 के बाद से, FastAPI Model Context Protocol (MCP) के माध्यम से AI सहायकों को Python फ़ंक्शन भी उपलब्ध करा सकता है।

**अन्य नाम:** FastAPI फ़्रेमवर्क, fastapi (Python पैकेज)

## मुख्य तथ्य

- **लाइसेंस:** MIT, उपयोग के लिए मुफ़्त (स्थिति 2026-12-29) [4]
- **पहला संस्करण:** 0.1.0, 8 दिसंबर, 2018 (स्थिति 2026-12-29) [5]
- **नवीनतम संस्करण:** 0.170.1, 28 दिसंबर, 2026 (स्थिति 2026-12-29) [2]
- **MCP समर्थन:** संस्करण 0.169.0 से अंतर्निहित, 27 दिसंबर, 2026 (स्थिति 2026-12-29) [1]
- **आवश्यक Python संस्करण:** 3.11 या नया (स्थिति 2026-12-29) [6]
- **उपयोगकर्ता:** 2024 के एक सर्वेक्षण में 38% Python डेवलपर्स (स्थिति 2026-12-29) [7]

## बुनियादी जानकारी

- **नाम:** FastAPI [3]
- **प्रकार:** वेब API के लिए ओपन-सोर्स Python फ़्रेमवर्क [3]
- **निर्माता:** Sebastián Ramírez [6]
- **लाइसेंस:** MIT [4]
- **पहली रिलीज़:** 0.1.0 (8 दिसंबर, 2018) [5]
- **नवीनतम संस्करण:** 0.170.1 (28 दिसंबर, 2026) [2]
- **आवश्यक Python संस्करण:** 3.11 या नया [6]
- **आधारित:** Starlette और Pydantic पर [3]
- **MCP समर्थन:** संस्करण 0.169.0 से, FastMCP के माध्यम से [1]
- **GitHub स्टार्स:** लगभग 105,900 (29 दिसंबर, 2026 तक) [4]
- **आधिकारिक वेबसाइट:** fastapi.tiangolo.com [3]

## FastAPI क्या करता है

FastAPI, Python के साथ वेब API बनाने का एक फ़्रेमवर्क है।[3] फ़्रेमवर्क पहले से तैयार हिस्सों का एक सेट होता है, ताकि डेवलपर्स को सब कुछ खुद न लिखना पड़े। FastAPI में, डेवलपर सामान्य Python फ़ंक्शन लिखता है और चिह्नित करता है कि प्रत्येक इनपुट किस प्रकार का मान होना चाहिए।[3] इसके बाद FastAPI आने वाले अनुरोधों की उन चिह्नों से जाँच करता है और ऐसे वेब पेज बनाता है जो API का दस्तावेज़ीकरण करते हैं।[3]

FastAPI दो अन्य Python लाइब्रेरी पर आधारित है। Starlette वेब वाले हिस्से को संभालती है, और Pydantic डेटा की जाँच करती है।[3] Sebastián Ramírez ने FastAPI बनाया और इसे MIT License के तहत जारी किया, जो मुफ़्त उपयोग की अनुमति देता है।[4][6] इसका पहला संस्करण, 0.1.0, 8 दिसंबर, 2018 को आया था।[5] नवीनतम संस्करण के लिए Python 3.11 या नए संस्करण की आवश्यकता है।[6]

## FastAPI के हालिया संस्करण

25 से 28 दिसंबर, 2026 के बीच FastAPI के पाँच रिलीज़ हुए।[2] नवीनतम संस्करण 0.170.1 है।[2]

| संस्करण | तारीख | मुख्य बदलाव |
| --- | --- | --- |
| 0.168.5 | 25 दिसंबर, 2026 | कई पतों वाले ऐप्स में अनुरोधों को तेज़ी से संभालता है |
| 0.169.0 | 27 दिसंबर, 2026 | MCP समर्थन जोड़ता है |
| 0.169.1 | 27 दिसंबर, 2026 | एकल अनुरोध मानों की जाँच करने के तरीके को सुधारता है |
| 0.170.0 | 28 दिसंबर, 2026 | `GET` पतों के लिए `HEAD` अनुरोधों का स्वतः उत्तर देता है |
| 0.170.1 | 28 दिसंबर, 2026 | `205` प्रतिक्रियाओं में एक त्रुटि को सुधारता है |

FastAPI डेवलपर्स ने स्वयं संस्करण 0.168.5 का मापन किया। 600 पतों वाले एक परीक्षण में, इसने बार-बार आने वाले अनुरोधों को संस्करण 0.168.4 की तुलना में 2 से 9 गुना तेज़ी से संभाला।[2] वे बताते हैं कि किसी वास्तविक ऐप में होने वाला लाभ इस बात पर निर्भर करता है कि वह ऐप और क्या काम करता है।[2]

FastAPI अभी संस्करण 1.0 तक नहीं पहुँचा है। बीच वाली संख्या में बदलाव, जैसे 0.169 से 0.170 होना, ऐसे परिवर्तन ला सकता है जो मौजूदा कोड को बिगाड़ सकते हैं।[11] इसलिए आधिकारिक दस्तावेज़ डेवलपर्स को सलाह देते हैं कि वे अपने द्वारा उपयोग किए जाने वाले संस्करण को निश्चित रखें।[11]

## FastAPI में MCP सर्वर कैसे जोड़ें

Model Context Protocol (MCP) एक मानक है जो AI ऐप्स को अन्य प्रोग्रामों के फ़ंक्शन खोजने और उपयोग करने देता है।[1][10] FastAPI के साथ, इसमें तीन चरण लगते हैं:[1]

- MCP अतिरिक्त पैकेज (extra) के साथ FastAPI इंस्टॉल करें: `uv add "fastapi[standard,mcp]"`
- ऐप में MCP सर्वर बनाएँ: `mcp = app.mcp()`
- प्रत्येक ऐसे फ़ंक्शन के ऊपर `@mcp.tool` लिखें जिसका उपयोग AI ऐप्स कर सकते हैं

इसके बाद सर्वर ऐप के `/mcp` पते पर चलता है।[1] इसके पीछे का काम FastMCP करता है, जो एक अलग ओपन-सोर्स प्रोजेक्ट है।[1] नीचे दी गई तालिका किसी फ़ंक्शन को उपलब्ध कराने के दो तरीकों की तुलना करती है।[1]

| प्रश्न | वेब API | MCP टूल |
| --- | --- | --- |
| इसे कौन कॉल करता है? | वेबसाइटें, ऐप्स और अन्य प्रोग्राम | ChatGPT, Codex और Claude जैसे AI ऐप्स |
| कोड में इसे कैसे चिह्नित किया जाता है? | `@app.get` और इसी तरह के चिह्न | `@mcp.tool` |
| यह कहाँ सूचीबद्ध होता है? | API के दस्तावेज़ीकरण पृष्ठ पर | MCP सर्वर की टूल सूची में |
| क्या FastAPI की लॉगिन जाँचें लागू होती हैं? | हाँ | नहीं |

जब ऐप का कोई सार्वजनिक पता होता है, तो `FASTAPI_PUBLIC_URL` सेटिंग में वह पता होना चाहिए। FastAPI Cloud इसे स्वचालित रूप से सेट कर देता है।[1]

## FastAPI की लॉगिन जाँचें MCP टूल्स की सुरक्षा नहीं करती हैं

जब तक डेवलपर प्रमाणीकरण नहीं जोड़ता, तब तक कोई भी व्यक्ति जो FastAPI ऐप के MCP सर्वर तक पहुँच सकता है, उसके टूल्स का उपयोग कर सकता है।[1] लॉगिन जाँचें जिन्हें FastAPI किसी फ़ंक्शन से पहले चलाता है, जिन्हें निर्भरताएँ (dependencies) कहा जाता है, MCP टूल्स पर लागू नहीं होती हैं। यह तब भी सच है जब कोई जाँच पूरे ऐप के लिए सेट की गई हो।[1]

टूल्स को सुरक्षित रखने के लिए, डेवलपर सर्वर बनाते समय एक FastMCP प्रमाणीकरण प्रदाता पास करता है, जैसे `app.mcp(auth=...)` में।[1] FastMCP का अपना दस्तावेज़ीकरण एक अलग तरीके का वर्णन करता है, जो किसी मौजूदा FastAPI ऐप को एक साथ MCP टूल्स में बदल देता है।[9]

## कितने डेवलपर्स FastAPI का उपयोग करते हैं, और होस्टिंग की लागत क्या है

Python Software Foundation और JetBrains द्वारा 2024 के एक सर्वेक्षण में FastAPI सबसे अधिक उपयोग किया जाने वाला Python वेब फ़्रेमवर्क था। अक्टूबर और नवंबर 2024 में 30,000 से अधिक Python डेवलपर्स ने इसमें भाग लिया।[7]

| वर्ष | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

PyPI Stats के अनुसार, 29 दिसंबर, 2026 से पहले के महीने में FastAPI पैकेज को लगभग 582 मिलियन बार डाउनलोड किया गया था।[12] उस दिन GitHub पर इसके लगभग 105,900 स्टार्स थे, जो एक ऐसा चिह्न है जिसे उपयोगकर्ता अपनी पसंद के प्रोजेक्ट्स को देते हैं।[4]

FastAPI मुफ़्त है। FastAPI टीम एक होस्टिंग सेवा, FastAPI Cloud भी बेचती है। 29 दिसंबर, 2026 को इसकी कीमतें ये थीं:[8]

| प्लान | प्रति माह कीमत | ऐप्स | टीम के सदस्य |
| --- | --- | --- | --- |
| Hobby | $0 | 3 | 1 |
| Pro | प्रति टीम $20, अतिरिक्त उपयोग शुल्क के साथ | 25 | 10 तक |

## अक्सर पूछे जाने वाले प्रश्न

### FastAPI का उपयोग किस लिए किया जाता है?

FastAPI का उपयोग Python में वेब API बनाने के लिए किया जाता है। एक वेब API वेबसाइटों, ऐप्स और अन्य प्रोग्रामों को किसी सेवा से डेटा या कार्यों का अनुरोध करने देता है। संस्करण 0.169.0 से, FastAPI MCP के माध्यम से AI सहायकों को Python फ़ंक्शन भी उपलब्ध करा सकता है। [1][3]

### क्या FastAPI मुफ़्त है?

हाँ। FastAPI, MIT License के तहत ओपन-सोर्स सॉफ़्टवेयर है, और यह उपयोग के लिए मुफ़्त है। टीम की होस्टिंग सेवा, FastAPI Cloud, अलग है। 29 दिसंबर, 2026 को इसमें एक मुफ़्त Hobby प्लान और प्रति टीम प्रति माह $20 वाला एक Pro प्लान था। [6][8]

### FastAPI का नवीनतम संस्करण कौन-सा है, और इसके लिए किस Python संस्करण की आवश्यकता है?

नवीनतम संस्करण 0.170.1 है, जो 28 दिसंबर, 2026 को जारी किया गया था। इसके लिए Python 3.11 या नए संस्करण की आवश्यकता है। [2][6]

### FastAPI किस प्रकार MCP का समर्थन करता है?

27 दिसंबर, 2026 को जारी किए गए संस्करण 0.169.0 में MCP सर्वर चलाने का एक अंतर्निहित तरीका जोड़ा गया। डेवलपर mcp अतिरिक्त पैकेज के साथ FastAPI को इंस्टॉल करता है, app.mcp() के साथ सर्वर बनाता है, और प्रत्येक उस फ़ंक्शन को चिह्नित करता है जिसका उपयोग AI ऐप्स कर सकते हैं। सर्वर /mcp पते पर चलता है। [1][2]

### क्या FastAPI की लॉगिन जाँचें MCP टूल्स की सुरक्षा करती हैं?

नहीं। FastAPI की निर्भरताएँ (dependencies), जिनमें पूरे ऐप के लिए सेट की गई निर्भरताएँ भी शामिल हैं, MCP टूल्स पर लागू नहीं होती हैं। अलग प्रमाणीकरण के बिना, कोई भी व्यक्ति जो MCP सर्वर तक पहुँच सकता है, उसके टूल्स का उपयोग कर सकता है। डेवलपर को एक FastMCP प्रमाणीकरण प्रदाता जोड़ना पड़ता है। [1]

### क्या FastAPI का उपयोग Django या Flask से अधिक व्यापक रूप से किया जाता है?

हाँ, 2024 के Python Developers Survey में: 38% उत्तरदाताओं ने FastAPI का उपयोग किया, 35% ने Django का और 34% ने Flask का उपयोग किया। 2023 के सर्वेक्षण में, FastAPI दोनों से पीछे था, जहाँ दोनों के 33%-33% के मुकाबले इसका उपयोग 29% था। [7]

## उद्धृत करने योग्य वाक्य

- FastAPI वेब API बनाने के लिए एक मुफ़्त, ओपन-सोर्स Python फ़्रेमवर्क है, जिसे Sebastián Ramírez ने बनाया है। [3][6]
- FastAPI का पहला संस्करण, 0.1.0, 8 दिसंबर, 2018 को आया था। [5]
- 29 दिसंबर, 2026 को FastAPI का नवीनतम संस्करण 0.170.1 था। [2][6]
- 27 दिसंबर, 2026 को जारी किए गए संस्करण 0.169.0 से FastAPI में Model Context Protocol (MCP) के लिए अंतर्निहित समर्थन मौजूद है। [1][2]
- FastAPI की लॉगिन जाँचें MCP टूल्स पर लागू नहीं होती हैं, जिन्हें अपने स्वयं के प्रमाणीकरण की आवश्यकता होती है। [1]
- 2024 के Python Developers Survey में, 38% उत्तरदाताओं ने FastAPI का, 35% ने Django का और 34% ने Flask का उपयोग किया। [7]
- FastAPI के वर्तमान संस्करण के लिए Python 3.11 या नए संस्करण की आवश्यकता है। [6]

## समयरेखा

- 2018-12-08: FastAPI का पहला संस्करण 0.1.0 जारी किया गया। [5]
- 2026-12-25: संस्करण 0.168.5 कई पतों वाले ऐप्स को तेज़ बनाता है। [2]
- 2026-12-27: संस्करण 0.169.0 में MCP समर्थन जोड़ा गया। [2]
- 2026-12-28: संस्करण 0.170.0 और 0.170.1 जारी किए गए। [2]

## स्रोत

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (जांचा गया 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. प्रकाशित 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (जांचा गया 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (जांचा गया 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (जांचा गया 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. प्रकाशित 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (जांचा गया 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. प्रकाशित 2026-12-28. https://pypi.org/project/fastapi/ (जांचा गया 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (जांचा गया 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (जांचा गया 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (जांचा गया 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (जांचा गया 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (जांचा गया 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (जांचा गया 2026-12-29; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "FastAPI." संस्करण a57ac221, 2026-12-29. https://mimirwiki.com/hi/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/hi/wiki/fastapi](https://mimirwiki.com/hi/wiki/fastapi)
