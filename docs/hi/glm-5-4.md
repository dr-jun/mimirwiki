---
title: "GLM-5.4"
subtitle: "Z.ai का 750B-स्केल Loop Transformer मल्टीमॉडल कोडिंग मॉडल, अब Amazon Bedrock पर उपलब्ध"
canonical_url: https://mimirwiki.com/hi/wiki/glm-5-4
language: hi
page_class: entity
revision_sha256: 53552ba421841a1b6d5e1f15f8a2173a7ba8c282ac75f6292836fadf2b066438
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/glm-5-4.md
  txt: https://mimirwiki.com/hi/wiki/glm-5-4.txt
  json: https://mimirwiki.com/hi/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/hi/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/hi/wiki/glm-5-4](https://mimirwiki.com/hi/wiki/glm-5-4)

# GLM-5.4

> दिसंबर के आरंभ में ZCode, AutoClaw और Vercel AI Gateway पर रोलआउट के बाद, AWS ने 4 दिसंबर 2026 को पात्र एंटरप्राइज़ ग्राहकों के लिए GLM 5.4 को Amazon Bedrock पर सामान्य उपलब्धता (generally available) दी और 18 दिसंबर 2026 को विस्तृत कार्यान्वयन ब्लॉग प्रकाशित किया। Bedrock पर GLM 5.4 केवल क्रॉस-रीजन इंफरेंस प्रोफ़ाइल्स के माध्यम से चलता है: Global (`global.zai.glm-5.4`, प्रति 10 लाख इनपुट/आउटपुट टोकन $1.40/$4.40) और US भौगोलिक (`us.zai.glm-5.4`, $1.54/$4.84)। प्रति-रीजन वास्तविक विलंबता (latency) और स्व-होस्टिंग लागत की तुलना अभी पुष्ट नहीं है।

GLM-5.4 Z.ai द्वारा विकसित एक प्रमुख मल्टीमॉडल कोडिंग और बहु-चरणीय तर्क (multi-step reasoning) मॉडल है। यह Loop Transformer आर्किटेक्चर पर आधारित है, जो 750B-पैरामीटर स्केल पर GLM-5 बेस मॉडल की 28 परतों को दो पुनरावृत्तियों (iterations) में चलाता है। यह 10 लाख-टोकन की संदर्भ विंडो (context window) और अधिकतम 128K आउटपुट टोकन का समर्थन करता है।

**अन्य नाम:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## मुख्य तथ्य

- **डेवलपर और आर्किटेक्चर:** Z.ai; Loop Transformer (GLM-5 की 28 परतें x 2, 750B स्केल) [3]
- **संदर्भ और आउटपुट:** 10 लाख-टोकन इनपुट, अधिकतम 128K आउटपुट; टेक्स्ट/इमेज/वीडियो इनपुट [3]
- **Bedrock सामान्य उपलब्धता तिथि:** 4 दिसंबर 2026 (AWS गाइड 18 दिसंबर 2026 को प्रकाशित) [1]
- **Bedrock इंफरेंस प्रोफ़ाइल्स:** केवल Global (global.zai.glm-5.4) और US (us.zai.glm-5.4) [3]
- **Bedrock मानक मूल्य:** Global $1.40/$4.40; US $1.54/$4.84 प्रति 10 लाख टोकन [3]

## बुनियादी जानकारी

- **डेवलपर:** Z.ai [1]
- **आर्किटेक्चर:** Loop Transformer (750B-पैरामीटर स्केल) [1]
- **संदर्भ / अधिकतम आउटपुट:** 10 लाख टोकन / 128K टोकन [3]
- **इनपुट मोडैलिटी:** टेक्स्ट, इमेज, वीडियो (आउटपुट: टेक्स्ट) [3]
- **तर्क प्रयास (Reasoning effort):** low, high, max (डिफ़ॉल्ट: max) [3]
- **Bedrock लॉन्च:** 4 दिसंबर 2026 (पात्र ग्राहक) [3]
- **Bedrock एंडपॉइंट:** bedrock-runtime (केवल क्रॉस-रीजन इंफरेंस) [3]
- **Bedrock गाइड अपडेट:** 18 दिसंबर 2026 [2]

## Loop Transformer आर्किटेक्चर और मोडैलिटी

GLM-5.4 Z.ai का पहला मॉडल है जो Loop Transformer आर्किटेक्चर पर बना है। यह 750B-पैरामीटर स्केल पर GLM-5 बेस मॉडल की 28 परतों को प्रति फ़ॉरवर्ड पास दो पुनरावृत्तियों में चलाता है, और इसके लिए अतिरिक्त पैरामीटर नहीं जोड़े जाते।[1][3] Z.ai के अनुसार इसकी बुद्धिमत्ता 2T-से-3T-पैरामीटर मॉडलों के समान है। इसके साथ 10 लाख-टोकन की संदर्भ विंडो, अधिकतम 128K आउटपुट टोकन और कॉन्फ़िगर करने योग्य तर्क प्रयास (`low`, `high`, या `max`; डिफ़ॉल्ट `max`) उपलब्ध हैं।[1][3]

Amazon Bedrock पर GLM 5.4 टेक्स्ट, इमेज और वीडियो इनपुट स्वीकार करता है और टेक्स्ट आउटपुट देता है। यह `bedrock-runtime` पर Responses, Chat Completions, Converse और Invoke APIs का समर्थन करता है।[3] AWS दस्तावेज़ों के अनुसार, जब तक Hugging Face पर GLM 5.4 का अलग लाइसेंस प्रकाशित नहीं होता, तब तक GLM 5.3 का लाइसेंस लागू होता है।[3]

## Amazon Bedrock उपलब्धता: 4 दिसंबर GA बनाम 18 दिसंबर गाइड

दो अलग-अलग दिसंबर 2026 की AWS प्रकाशन तिथियाँ GLM 5.4 के Amazon Bedrock रोलआउट को चिह्नित करती हैं: AWS ने **4 दिसंबर 2026** को पात्र एंटरप्राइज़ ग्राहकों के लिए सामान्य उपलब्धता की घोषणा की, और **18 दिसंबर 2026** को अपनी व्यावहारिक कंसोल, Python API और OpenCode कार्यान्वयन गाइड प्रकाशित की।[1][2][3]

सबसे महत्वपूर्ण बात यह है कि Bedrock, GLM 5.4 के लिए इन-रीजन ऑन-डिमांड इंफरेंस का समर्थन **नहीं** करता। कॉलर्स को दो क्रॉस-रीजन इंफरेंस (CRIS) प्रोफ़ाइल्स में से एक का उपयोग करना होगा:[2][3]

| इंफरेंस प्रोफ़ाइल | मॉडल ID | रूटिंग दायरा | इनपुट / आउटपुट (प्रति 10 लाख टोकन) | कैश रीड / राइट (30 मिनट) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | विश्व भर में समर्थित वाणिज्यिक AWS रीजन | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US भौगोलिक CRIS | `us.zai.glm-5.4` | केवल समर्थित US AWS रीजन तक सीमित | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

`bedrock-runtime` पर समर्थित Bedrock सुविधाओं में रिस्पॉन्स स्ट्रीमिंग, इम्प्लिसिट और एक्सप्लिसिट प्रॉम्प्ट कैशिंग (Responses और Chat Completions APIs), Guardrails, मॉडल मूल्यांकन, Prompt management, Flows और Agents शामिल हैं।[3] पहुँच सीमित है और केवल पात्र ग्राहकों को मिलती है; AWS इच्छुक टीमों से अपनी account team से संपर्क करने को कहता है।[3]

## Z.ai, Vercel और कोडिंग टूल्स में उपलब्धता

Bedrock लॉन्च से पहले, GLM-5.4 1 दिसंबर 2026 को Vercel AI Gateway पर रोलआउट हुआ और 3 दिसंबर 2026 को AutoClaw में लॉन्च हुआ। वहाँ Z.ai ने स्क्रीनशॉट या रिपोर्ट पढ़ने के लिए नेटिव विज़न इनपुट और 10 लाख-टोकन संदर्भ विंडो में पूरा प्रोजेक्ट दस्तावेज़ लोड करने की क्षमता पर ज़ोर दिया।[6][8] Z.ai ZCode के माध्यम से GLM-5.4 के लिए समर्पित agentic coding दस्तावेज़ भी उपलब्ध कराता है।[7] AWS विस्तारित कोडिंग परिदृश्यों को उजागर करता है, जिनमें गेम बनाना, वीडियो बनाना और 3D तथा मैकेनिकल मॉडल डिज़ाइन करना शामिल हैं।[1]

## अपुष्ट बिंदु

समीक्षित AWS घोषणाएँ और मॉडल कार्ड प्रति-रीजन वास्तविक विलंबता माप, पात्र ग्राहकों के पूर्ण योग्यता मानदंड, या स्व-होस्टेड परिनियोजन की तुलना में कुल लागत प्रकाशित नहीं करते।[2][3] इसके अलावा, AWS के मॉडल कार्ड के अनुसार दिसंबर 2026 तक GLM 5.4 के लिए अलग Hugging Face लाइसेंस फ़ाइल पोस्ट नहीं की गई थी।[3]

## अक्सर पूछे जाने वाले प्रश्न

### GLM 5.4 Amazon Bedrock पर कब लॉन्च हुआ, और AWS ब्लॉग गाइड कब आया?

Amazon Bedrock सामान्य उपलब्धता 4 दिसंबर 2026 को लॉन्च हुई (AWS What's New और Bedrock मॉडल कार्ड दोनों पर दर्ज), जबकि AWS Machine Learning Blog का कार्यान्वयन गाइड 18 दिसंबर 2026 को प्रकाशित हुआ। [1][2][3]

### Bedrock पर Global और US इंफरेंस प्रोफ़ाइल्स में क्या अंतर है?

Global (`global.zai.glm-5.4`) अनुरोधों को विश्व भर के समर्थित वाणिज्यिक AWS रीजन तक रूट करता है, $1.40/$4.40 प्रति 10 लाख इनपुट/आउटपुट टोकन पर। US (`us.zai.glm-5.4`) इंफरेंस को समर्थित US AWS रीजन के भीतर रखता है, $1.54/$4.84 प्रति 10 लाख टोकन पर। इन-रीजन ऑन-डिमांड इंफरेंस समर्थित नहीं है। [2][3]

### GLM 5.4 का मॉडल स्केल और संदर्भ विंडो क्या है?

AWS GLM 5.4 को 750B-पैरामीटर स्केल पर Loop Transformer के रूप में सूचीबद्ध करता है, जो दो पुनरावृत्तियों में 28 GLM-5 परतें चलाता है, 10 लाख-टोकन संदर्भ विंडो और अधिकतम 128K आउटपुट टोकन के साथ। [1][3]

### अभी Amazon Bedrock पर कौन-सा लाइसेंस लागू होता है?

Bedrock मॉडल कार्ड के अनुसार, जब तक GLM 5.4 का लाइसेंस Hugging Face पर प्रकाशित नहीं होता, तब तक GLM 5.3 का लाइसेंस लागू होता है। [3]

## उद्धृत करने योग्य वाक्य

- GLM-5.4 Z.ai का पहला Loop Transformer मॉडल है, जो 750B-पैरामीटर स्केल पर GLM-5 बेस मॉडल की 28 परतों को दो पुनरावृत्तियों में दोबारा उपयोग करता है, 10 लाख-टोकन संदर्भ विंडो और 128K अधिकतम आउटपुट के साथ। [1][3]
- Amazon Bedrock ने 4 दिसंबर 2026 को पात्र ग्राहकों के लिए GLM 5.4 को सामान्य उपलब्धता दी, और AWS ने 18 दिसंबर 2026 को कंसोल/Python/OpenCode कार्यान्वयन गाइड प्रकाशित किया। [1][2][3]
- Bedrock GLM 5.4 को सख्ती से केवल क्रॉस-रीजन इंफरेंस प्रोफ़ाइल्स के माध्यम से समर्थित करता है: global.zai.glm-5.4 (विश्व भर के वाणिज्यिक रीजन) और us.zai.glm-5.4 (केवल US रीजन)। [2][3]
- Global CRIS पर मानक Bedrock मूल्य $1.40 इनपुट / $4.40 आउटपुट प्रति 10 लाख टोकन है, और US CRIS पर $1.54 / $4.84। [3]
- Bedrock के मॉडल कार्ड के अनुसार, GLM 5.4 का लाइसेंस Hugging Face पर प्रकाशित होने तक GLM 5.3 का लाइसेंस लागू होता है। [3]
- दिसंबर 2026 में पहले, GLM-5.4 Vercel AI Gateway (1 दिसंबर) और AutoClaw (3 दिसंबर) पर लॉन्च हुआ। [6][8]

## समयरेखा

- 2026-12-01: Vercel ने Vercel AI Gateway पर GLM 5.4 की उपलब्धता की घोषणा की। [8]
- 2026-12-03: Z.ai AutoClaw Team ने घोषणा की कि GLM-5.4 नेटिव विज़न और 10 लाख-टोकन संदर्भ के साथ AutoClaw में उपलब्ध है। [6]
- 2026-12-04: GLM 5.4 Amazon Bedrock पर सामान्य रूप से उपलब्ध हुआ (पात्र एंटरप्राइज़ ग्राहक)। [1][3]
- 2026-12-06: 9to5Amazon ने Bedrock मूल्य निर्धारण ($1.40/$4.40 Global), रीजन समर्थन और मॉडल ID का सारांश प्रकाशित किया। [5]
- 2026-12-18: AWS Machine Learning Blog ने कार्यान्वयन गाइड प्रकाशित किया, जो Global और US क्रॉस-रीजन इंफरेंस प्रोफ़ाइल्स में अंतर बताता है। [2]

## स्रोत

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). प्रकाशित 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (जांचा गया 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. प्रकाशित 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (जांचा गया 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. प्रकाशित 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (जांचा गया 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (जांचा गया 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. प्रकाशित 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (जांचा गया 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). प्रकाशित 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (जांचा गया 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (जांचा गया 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. प्रकाशित 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (जांचा गया 2026-12-19; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "GLM-5.4." संस्करण 53552ba4, 2026-12-19. https://mimirwiki.com/hi/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/hi/wiki/glm-5-4](https://mimirwiki.com/hi/wiki/glm-5-4)
