---
title: "GPTBot"
subtitle: "जनरेटिव एआई के आधारभूत मॉडलों के प्रशिक्षण के लिए डेटा जुटाने वाला OpenAI का स्वचालित वेब क्रॉलर"
canonical_url: https://mimirwiki.com/hi/wiki/gptbot
language: hi
page_class: entity
revision_sha256: ddcec0fdad447db29a6724ca260f6115d011b63d792cfe6cf25b1552ed920bc0
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/gptbot.md
  txt: https://mimirwiki.com/hi/wiki/gptbot.txt
  json: https://mimirwiki.com/hi/wiki/gptbot.json
  jsonld: https://mimirwiki.com/hi/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  de: https://mimirwiki.com/de/wiki/gptbot
  fr: https://mimirwiki.com/fr/wiki/gptbot
  pt: https://mimirwiki.com/pt/wiki/gptbot
  ru: https://mimirwiki.com/ru/wiki/gptbot
  it: https://mimirwiki.com/it/wiki/gptbot
  ar: https://mimirwiki.com/ar/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/hi/wiki/gptbot](https://mimirwiki.com/hi/wiki/gptbot)

# GPTBot

> 2026 के अंत तक GPTBot की पहचान `GPTBot/1.4 (+https://openai.com/gptbot)` यूज़र-एजेंट टोकन से होती है। इसके अनुरोध जिन सत्यापन योग्य IPv4 पतों से आते हैं, उनकी सूची openai.com/gptbot.json पर है (22 सितंबर 2026 को 18 CIDR ब्लॉक)। वेबसाइट संचालक robots.txt (RFC 9309) में GPTBot को रोककर मॉडल प्रशिक्षण के लिए सामग्री का संग्रह रोक सकते हैं और OAI-SearchBot (39 IPv4 ब्लॉक) को अनुमति देकर ChatGPT के खोज परिणामों में बने रह सकते हैं। इससे जुड़े उभरते IETF मानकों में AI Preferences (aipref) और क्रिप्टोग्राफ़िक हस्ताक्षरों के लिए Web Bot Auth शामिल हैं।

GPTBot OpenAI द्वारा संचालित प्राथमिक स्वचालित वेब क्रॉलर है, जिसका उपयोग सार्वजनिक वेब सामग्री को खोजने और प्राप्त करने के लिए किया जाता है, जिसे जनरेटिव आर्टिफिशियल इंटेलिजेंस फाउंडेशन मॉडलों को प्रशिक्षित करने के लिए उपयोग किया जा सकता है। यह अलग-अलग कार्यात्मक भूमिकाओं वाले तीन विशिष्ट OpenAI यूजर एजेंटों के साथ काम करता है: OAI-SearchBot (ChatGPT खोज अनुक्रमण के लिए), OAI-AdsBot (विज्ञापन लैंडिंग-पेज सत्यापन के लिए), और ChatGPT-User (वास्तविक समय में उपयोगकर्ता द्वारा शुरू की गई ब्राउज़िंग और कस्टम GPT क्रियाओं के लिए)।

**अन्य नाम:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## मुख्य तथ्य

- **संचालक:** OpenAI (OpenAI OpCo, LLC) [1]
- **वर्तमान यूज़र-एजेंट टोकन:** GPTBot/1.4 (+https://openai.com/gptbot) (स्थिति 2026-11-23) [1]
- **प्रकाशित आईपी श्रेणियाँ:** openai.com/gptbot.json में 18 IPv4 CIDR उपसर्ग (22 सितंबर 2026 को अद्यतन) (स्थिति 2026-11-23) [2]
- **OpenAI के अन्य एजेंट:** OAI-SearchBot/1.4 (खोज), OAI-AdsBot/1.0 (विज्ञापन), ChatGPT-User/1.0 (उपयोगकर्ता की कार्रवाइयाँ) (स्थिति 2026-11-23) [1]

## बुनियादी जानकारी

- **संचालक:** OpenAI [1]
- **मुख्य कार्य:** जनरेटिव एआई के आधारभूत मॉडलों के प्रशिक्षण के लिए सार्वजनिक वेब सामग्री जुटाना [1]
- **यूज़र-एजेंट स्ट्रिंग:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **आईपी सत्यापन की सूची:** https://openai.com/gptbot.json (22 सितंबर 2026 तक 18 IPv4 उपसर्ग) [2]
- **खोज के लिए अलग क्रॉलर:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json, 39 IPv4 उपसर्ग) [1]
- **बहिष्करण प्रोटोकॉल:** रोबोट्स बहिष्करण प्रोटोकॉल (Robots Exclusion Protocol, IETF RFC 9309 / robots.txt) [5]
- **उभरते मानक:** IETF AI Preferences (aipref) और IETF Web Bot Auth (webbotauth) [6]

## परिचय और OpenAI के क्रॉलर के प्रकार

OpenAI ने **GPTBot** को अगस्त 2023 में पेश किया था। 2026 में यह संस्करण 1.4 तक पहुँचा। यह एक समर्पित वेब क्रॉलर है जो जनरेटिव एआई के आधारभूत मॉडलों को प्रशिक्षित और बेहतर बनाने के लिए इंटरनेट पर सार्वजनिक रूप से उपलब्ध टेक्स्ट और मीडिया जुटाता है [1]। वेबसाइट प्रकाशक अक्सर प्रशिक्षण डेटा के संग्रह, खोज इंजन के लिए सूचीकरण, विज्ञापन नीति के अनुपालन की जाँच और उपयोगकर्ता के अनुरोध पर तुरंत पृष्ठ प्राप्त करने के बीच फ़र्क करना चाहते हैं। इसलिए OpenAI अपने स्वचालित HTTP ट्रैफ़िक को चार अलग-अलग यूज़र एजेंटों में बाँटता है। प्रत्येक के लिए `robots.txt` में अलग नियम तय किए जा सकते हैं और उसकी आईपी सूची अलग होती है [1]।

| यूज़र-एजेंट टोकन | वर्तमान संस्करण | उद्देश्य और मॉडल प्रशिक्षण की नीति | आईपी सूची का यूआरएल |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | ऐसी सामग्री प्राप्त करता है जिसका उपयोग OpenAI के जनरेटिव एआई के आधारभूत मॉडलों के प्रशिक्षण में हो सकता है। यह सशुल्क पहुँच वाली सामग्री, व्यक्तिगत पहचान योग्य जानकारी (PII) की अधिकता वाले स्रोतों और नीति का उल्लंघन करने वाली सामग्री से बचता है [1]। | `https://openai.com/gptbot.json` (22 सितंबर 2026 तक 18 IPv4 उपसर्ग) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | वेबसाइटों को सूचीबद्ध करता है ताकि ChatGPT की खोज सुविधाओं में उनके लिंक और सारांश दिखाए जा सकें। इसका उपयोग OpenAI के आधारभूत मॉडलों को प्रशिक्षित करने के लिए **नहीं** होता [1]। | `https://openai.com/searchbot.json` (2 जनवरी 2026 तक 39 IPv4 उपसर्ग) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | विज्ञापनदाताओं के लैंडिंग पृष्ठों की गुणवत्ता, सुरक्षा और नीति के अनुपालन की जाँच करता है। इसका उपयोग आधारभूत मॉडलों के प्रशिक्षण के लिए **नहीं** होता [1]। | OpenAI के क्रॉलर दस्तावेज़ों में प्रकाशित [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | जब कोई व्यक्ति ChatGPT या किसी कस्टम GPT से कोई खास वेब पृष्ठ खोलने को कहता है, तब यह उसकी ओर से अनुरोध भेजता है। इसका उपयोग आधारभूत मॉडलों के निष्क्रिय प्रशिक्षण के लिए **नहीं** होता [1]। | `https://openai.com/chatgpt-user.json` (6 नवंबर 2026 को अद्यतन) [4] |

2026 के अंत में GPTBot जो पूरा HTTP `User-Agent` हेडर भेजता है, वह `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` है [1]।

## robots.txt से क्रॉलिंग रोकना और पथ के अनुसार पहुँच नियंत्रित करना

GPTBot, **IETF RFC 9309** में मानकीकृत रोबोट्स बहिष्करण प्रोटोकॉल (Robots Exclusion Protocol) का पालन करता है [1][5]। साइट प्रशासक अपनी साइट की `/robots.txt` फ़ाइल में `User-agent: GPTBot` के नियम जोड़कर पूरे डोमेन से सामग्री जुटाने पर रोक लगा सकते हैं या उसकी पहुँच को कुछ चुनिंदा डायरेक्टरी पथों तक सीमित कर सकते हैं [1][5]।

OpenAI प्रशिक्षण के लिए क्रॉलिंग और खोज के लिए सूचीकरण अलग-अलग करता है। इसलिए यदि कोई प्रकाशक एआई मॉडल के प्रशिक्षण के लिए अपनी सामग्री का संग्रह रोकना चाहता है और साथ ही चाहता है कि ChatGPT Search में उसकी साइट का लिंक स्रोत के रूप में दिखे, तो वह `GPTBot` को रोककर `OAI-SearchBot` को स्पष्ट रूप से अनुमति दे सकता है [1]।

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

OpenAI के अनुसार, किसी साइट के `robots.txt` नियम बदलने के बाद उसके वितरित क्रॉलर तंत्र को कैश में रखे पुराने नियमों की जगह नए नियम लागू करने और अनुरोध भेजना बंद करने में लगभग 24 घंटे लग सकते हैं [1]।

## आईपी सत्यापन और वेब बॉट का क्रिप्टोग्राफ़िक प्रमाणीकरण

तीसरे पक्ष के स्क्रेपर अक्सर HTTP हेडर में `GPTBot` की यूज़र-एजेंट स्ट्रिंग का इस्तेमाल करके उसकी पहचान की नकल करते हैं। इसलिए फ़ायरवॉल नियम लागू करने या ट्रैफ़िक का विश्लेषण करने के लिए केवल `User-Agent` हेडर पर भरोसा करना पर्याप्त नहीं है [1][8]। OpenAI आईपी उपसर्गों की मशीन-पठनीय JSON सूचियाँ प्रकाशित करता है, ताकि नेटवर्क संचालक और सामग्री वितरण नेटवर्क (CDN) आईपी स्तर पर ट्रैफ़िक की प्रामाणिकता जाँच सकें [1][2][3][4]। - **`gptbot.json`** में इसके निर्माण टाइमस्टैम्प `2026-09-22T00:00:00Z` के अनुसार 18 IPv4 CIDR ब्लॉक हैं। इनमें `20.171.206.0/24`, `52.230.152.0/24`, `20.168.17.192/28`, `172.182.202.0/25`, `172.182.204.0/24` और `172.182.214.0/24` शामिल हैं [2]। - **`searchbot.json`** में `2026-01-02T07:01:00.000000Z` तक 39 IPv4 CIDR ब्लॉक हैं [3]। - **`chatgpt-user.json`** में अलग-अलग क्षेत्रों के दर्जनों IPv4 CIDR ब्लॉक हैं जिनसे अनुरोध भेजे जाते हैं। यह सूची `2026-11-06T00:00:00Z` को अद्यतन की गई थी [4]।

आईपी पतों की अनुमति-सूची के अलावा, Cloudflare जैसे एज नेटवर्क सुरक्षा प्रदाताओं और **IETF Web Bot Auth (`webbotauth`) कार्य समूह** ने स्वचालित एजेंटों के लिए क्रिप्टोग्राफ़िक HTTP संदेश हस्ताक्षर (HTTP Message Signatures, RFC 9421 पर आधारित) पेश किए हैं [7][8]। इस तरीके में सत्यापित क्रॉलर और एआई एजेंट अनुरोध के साथ `Signature` और `Signature-Input` हेडर भेजते हैं। हस्ताक्षर बनाने के लिए ऐसी Ed25519 या RSA कुंजी का उपयोग होता है जिसकी सार्वजनिक कुंजी प्रकाशित निर्देशिका में उपलब्ध होती है। इससे मूल सर्वर और वेब ऐप्लिकेशन फ़ायरवॉल (WAF) आईपी श्रेणियों की संभावित रूप से अविश्वसनीय जाँच पर निर्भर हुए बिना बॉट की पहचान का गणितीय सत्यापन कर सकते हैं [7][8]।

## IETF AI Preferences (aipref) और वेब पारिस्थितिकी तंत्र पर प्रभाव

एआई प्रशिक्षण के लिए क्रॉल करने वाले बॉटों की तेज़ वृद्धि ने इस पर व्यापक बहस छेड़ दी कि क्या `robots.txt` कॉपीराइट और मशीन लर्निंग में सामग्री के उपयोग की नीतियाँ व्यक्त करने के लिए पर्याप्त है। इसे मूल रूप से 1994 में इसलिए बनाया गया था कि खोज क्रॉलर सर्वरों पर ज़रूरत से ज़्यादा भार न डालें और बदले में साइटों को खोज से आने वाले विज़िटर मिलते रहें [5][6]।

इस कमी को दूर करने के लिए **IETF AI Preferences (`aipref`) कार्य समूह** का गठन किया गया। इसका काम यह व्यक्त करने के लिए मशीन-पठनीय शब्दावली और उसे सामग्री के साथ जोड़ने के तरीकों का मानकीकरण करना है कि एआई प्रणालियाँ डिजिटल सामग्री का किस तरह उपयोग कर सकती हैं और किस तरह नहीं [6]। समूह के सक्रिय विनिर्देशों में `draft-ietf-aipref-vocab` (एआई उपयोग से जुड़ी प्राथमिकताएँ व्यक्त करने की शब्दावली) और `draft-ietf-aipref-attach` (`robots.txt` के विस्तारों और HTTP `Content-Usage` हेडर के ज़रिए प्राथमिकताएँ जोड़ने के तरीके) शामिल हैं। इनमें सामान्य स्वचालित प्रसंस्करण, आधारभूत मॉडलों के प्रशिक्षण (`train-ai` / `ai`) और खोज या मॉडल के अनुमान के लिए सामग्री को संदर्भ के रूप में इस्तेमाल करने के बीच अंतर किया गया है [6]। इस बीच, Cloudflare की एआई ट्रैफ़िक रिपोर्टों के नेटवर्क आँकड़े दिखाते हैं कि `GPTBot`, Bytespider, ClaudeBot और Google-Extended के साथ लगातार दुनिया में सबसे अधिक ट्रैफ़िक वाले एआई क्रॉलरों में शामिल रहा है। इससे एआई क्रॉलिंग के लिए प्रबंधित पहुँच नियंत्रण और प्रति क्रॉल शुल्क वाली व्यवस्थाओं को बड़े पैमाने पर अपनाने को बढ़ावा मिला है [8]।

## अक्सर पूछे जाने वाले प्रश्न

### GPTBot और OAI-SearchBot में क्या अंतर है?

GPTBot (GPTBot/1.4) OpenAI के जनरेटिव एआई के आधारभूत मॉडलों के प्रशिक्षण के लिए सार्वजनिक वेब पृष्ठों से डेटा जुटाता है। OAI-SearchBot (OAI-SearchBot/1.4) वेबसाइटों को केवल इसलिए क्रॉल करता है कि ChatGPT की खोज सुविधाओं में उनके पृष्ठ सूचीबद्ध किए जा सकें और उनके लिंक दिखाए जा सकें। इसका उपयोग OpenAI के आधारभूत मॉडलों के प्रशिक्षण के लिए नहीं होता। [1]

### कोई वेबसाइट ChatGPT Search में अपनी मौजूदगी बनाए रखते हुए GPTBot को कैसे रोक सकती है?

साइट प्रशासक रूट `/robots.txt` फ़ाइल में `User-agent: GPTBot` के बाद `Disallow: /` और `User-agent: OAI-SearchBot` के बाद `Allow: /` जोड़ सकता है। इससे OpenAI मॉडल प्रशिक्षण के लिए साइट की सामग्री एकत्र नहीं कर पाएगा, जबकि उसके पृष्ठ ChatGPT के खोज परिणामों में सूचीबद्ध हो सकेंगे और खोज के जवाबों में स्रोत के रूप में दिए जा सकेंगे। [1][5]

### सर्वर प्रशासक कैसे सत्यापित कर सकते हैं कि GPTBot का अनुरोध वास्तव में OpenAI से आया है?

प्रशासक अनुरोध के स्रोत आईपी पते का मिलान https://openai.com/gptbot.json पर OpenAI के प्रकाशित आधिकारिक CIDR ब्लॉकों से कर सकते हैं। सितंबर 2026 तक इस सूची में 18 IPv4 उपसर्ग थे। वे CDN की Verified Bot जाँच और IETF Web Bot Auth ढाँचे के तहत मानकीकृत HTTP संदेश हस्ताक्षरों का भी इस्तेमाल कर सकते हैं। [1][2][7][8]

### ChatGPT-User क्या है और इसका व्यवहार GPTBot से अलग क्यों है?

ChatGPT-User (ChatGPT-User/1.0) तब सक्रिय होता है जब कोई उपयोगकर्ता ChatGPT या किसी कस्टम GPT की कार्रवाई के ज़रिए कोई खास यूआरएल उसी समय खोलने को कहता है। यह जिन आईपी पतों से अनुरोध भेजता है, उनकी अलग सूची https://openai.com/chatgpt-user.json पर प्रकाशित है। इसके अनुरोधों का इस्तेमाल आधारभूत मॉडलों के निष्क्रिय प्रशिक्षण के लिए नहीं होता। [1][4]

### GPTBot जैसे एआई वेब क्रॉलरों पर कौन-से IETF मानक लागू होते हैं?

GPTBot के `robots.txt` का पालन करने के नियम IETF RFC 9309 (रोबोट्स बहिष्करण प्रोटोकॉल) में तय हैं। इसके अतिरिक्त, IETF AI Preferences (aipref) कार्य समूह एआई प्रशिक्षण के लिए सामग्री के उपयोग से बाहर रहने की प्राथमिकता व्यक्त करने हेतु मानकीकृत शब्दावली (`draft-ietf-aipref-vocab`) और उसे HTTP तथा `robots.txt` के ज़रिए जोड़ने के नियम विकसित करता है। IETF Web Bot Auth (webbotauth) कार्य समूह बॉट के क्रिप्टोग्राफ़िक प्रमाणीकरण का मानकीकरण करता है। [5][6][7]

## उद्धृत करने योग्य वाक्य

- OpenAI अपने वेब ट्रैफ़िक को चार अलग-अलग यूज़र एजेंटों में बाँटता है। GPTBot/1.4 मॉडल प्रशिक्षण के लिए, OAI-SearchBot/1.4 खोज के लिए सूचीकरण हेतु, OAI-AdsBot/1.0 विज्ञापनों के लैंडिंग पृष्ठों के सत्यापन के लिए और ChatGPT-User/1.0 उपयोगकर्ता द्वारा शुरू किए गए अनुरोधों के लिए है। [1]
- 22 सितंबर 2026 के अद्यतन के अनुसार GPTBot की आधिकारिक आईपी सूची (https://openai.com/gptbot.json) में 18 IPv4 CIDR उपसर्ग हैं। [2]
- 2 जनवरी 2026 के अद्यतन के अनुसार OAI-SearchBot की आधिकारिक आईपी सूची (https://openai.com/searchbot.json) में 39 IPv4 CIDR उपसर्ग हैं। [3]
- `robots.txt` में GPTBot पर रोक लगाने से OpenAI आधारभूत मॉडलों के प्रशिक्षण के लिए उस साइट को क्रॉल नहीं कर पाता। OAI-SearchBot को अनुमति देने से साइट के पृष्ठ ChatGPT के खोज परिणामों के लिए सूचीबद्ध होते रहते हैं। [1][5]
- IETF AI Preferences (aipref) कार्य समूह एआई प्रशिक्षण और उपयोग से जुड़ी प्राथमिकताओं को मशीन-पठनीय रूप में मानकीकृत करने के लिए `draft-ietf-aipref-vocab` और `draft-ietf-aipref-attach` विकसित कर रहा है। [6]

## समयरेखा

- 2022-09: IETF ने RFC 9309 प्रकाशित कर रोबोट्स बहिष्करण प्रोटोकॉल (`robots.txt`) को औपचारिक रूप से मानकीकृत किया। [5]
- 2023-08: OpenAI ने GPTBot पेश किया। साथ ही, `robots.txt` के ज़रिए इसकी पहुँच रोकने की सुविधा दी और इसके अनुरोधों के स्रोत आईपी पतों की श्रेणियाँ प्रकाशित कीं। [1]
- 2024-07: OpenAI ने खोज के लिए सूचीकरण को GPTBot की आधारभूत मॉडल प्रशिक्षण वाली क्रॉलिंग से अलग करने के लिए OAI-SearchBot पेश किया। [1]
- 2026-01-02: OpenAI ने OAI-SearchBot की `searchbot.json` सूची को अद्यतन किया, जिसमें अब 39 IPv4 CIDR ब्लॉक थे। [3]
- 2026-09-22: GPTBot का यूज़र-एजेंट संस्करण GPTBot/1.4 होने के साथ OpenAI ने `gptbot.json` सूची को अद्यतन किया, जिसमें अब 18 IPv4 CIDR उपसर्ग थे। [1][2]
- 2026-11-06: OpenAI ने उपयोगकर्ता के अनुरोध पर ChatGPT में तत्काल वेब ब्राउज़िंग के लिए इस्तेमाल होने वाली स्रोत IPv4 श्रेणियाँ `chatgpt-user.json` में अद्यतन कीं। [4]

## स्रोत

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (जांचा गया 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. प्रकाशित 2026-09-22. https://openai.com/gptbot.json (जांचा गया 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. प्रकाशित 2026-01-02. https://openai.com/searchbot.json (जांचा गया 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. प्रकाशित 2026-11-06. https://openai.com/chatgpt-user.json (जांचा गया 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). प्रकाशित 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (जांचा गया 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (जांचा गया 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (जांचा गया 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. प्रकाशित 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (जांचा गया 2026-11-23; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "GPTBot." संस्करण ddcec0fd, 2026-11-24. https://mimirwiki.com/hi/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/hi/wiki/gptbot](https://mimirwiki.com/hi/wiki/gptbot)
