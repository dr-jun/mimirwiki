---
title: "Claude Opus 5.6 और Claude Sonnet 5.6"
subtitle: "Anthropic के फ़्लैगशिप और मिड-टियर भाषा मॉडल, जो अपरिवर्तित API टोकन मूल्यों पर जारी किए गए"
canonical_url: https://mimirwiki.com/hi/wiki/claude-5-6
language: hi
page_class: entity
revision_sha256: 7c923205b5dd2ce194e4b66d98c0cc622f889defeb89893a4df5f4d1f1cbea7e
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/claude-5-6.md
  txt: https://mimirwiki.com/hi/wiki/claude-5-6.txt
  json: https://mimirwiki.com/hi/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/hi/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  ru: https://mimirwiki.com/ru/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/hi/wiki/claude-5-6](https://mimirwiki.com/hi/wiki/claude-5-6)

# Claude Opus 5.6 और Claude Sonnet 5.6

> 21 दिसंबर 2026 को Anthropic के प्लेटफ़ॉर्म, Claude Duet और AWS Bedrock पर लॉन्च हुए Opus 5.6 और Sonnet 5.6 में 10 लाख (1M) टोकन की संदर्भ विंडो (context window) है, जिसकी कीमत मानक प्रति-टोकन दर पर स्थिर है ($4/$20 और $2/$10 प्रति MTok; Batch API से 50% छूट)। Sonnet 5.6 claude.ai के Free प्लान का नया डिफ़ॉल्ट मॉडल बना। दोनों में preserved thinking लागू है, Opus 5.6 30-दिन की Covered Model डेटा रिटेंशन के अंतर्गत आता है, और साइबरसुरक्षा, क्रिप्टोग्राफ़ी तथा LLM प्रीट्रेनिंग शोध पर रूढ़िवादी अनुरोध-पुनर्निर्देशन (request-redirect) सुरक्षा उपाय लागू हैं।

Claude Opus 5.6 और Claude Sonnet 5.6 Anthropic के फ़्लैगशिप और मिड-टियर बड़े भाषा मॉडल (large language models) हैं, जो 21 दिसंबर 2026 को जारी किए गए। इन्होंने पिछली 5.5 पीढ़ी की मानक API कीमतें ($4/$20 और $2/$10 प्रति मिलियन टोकन) बनाए रखीं, जबकि कोडिंग, वैज्ञानिक शोध, स्थानिक तर्क (spatial reasoning) और सुरक्षा उपायों का दायरा बढ़ाया।

**अन्य नाम:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## मुख्य तथ्य

- **रिलीज़ तिथि:** 21 दिसंबर 2026 (स्थिति 2026-12-21) [1]
- **Opus 5.6 API मूल्य:** $4 इनपुट / $20 आउटपुट प्रति MTok [3]
- **Sonnet 5.6 API मूल्य:** $2 इनपुट / $10 आउटपुट प्रति MTok [3]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (#1) / Sonnet 5.6: 59 (स्थिति 2026-12-22) [7]
- **संदर्भ विंडो:** मानक मूल्य पर 10 लाख (1M) टोकन [3]

## बुनियादी जानकारी

- **मॉडल:** Claude Opus 5.6 और Claude Sonnet 5.6 [1]
- **डेवलपर:** Anthropic [1]
- **रिलीज़ तिथि:** 21 दिसंबर 2026 [1]
- **AWS Bedrock ID:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Opus 5.6 फ़ास्ट मोड:** $8 / $40 प्रति MTok (2.5 गुना तक गति, GCP) [1]
- **Batch API छूट:** इनपुट और आउटपुट टोकन दोनों पर 50% छूट [3]
- **Opus 5.6 रिटेंशन:** 30-दिन की Covered Model सुरक्षा रिटेंशन [6]
- **Free प्लान डिफ़ॉल्ट:** claude.ai पर Claude Sonnet 5.6 [1]

## Claude Opus 5.6 और Claude Sonnet 5.6 का अवलोकन और रिलीज़

21 दिसंबर 2026 को Anthropic ने एक साथ **Claude Opus 5.6** (फ़्लैगशिप) और **Claude Sonnet 5.6** (मिड-टियर) जारी किए, जो claude.ai, Claude Platform API, **Claude Duet** और Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` और `global.anthropic.claude-sonnet-5-6`) पर उपलब्ध हैं।[1][2] Anthropic ने **Sonnet 5.6** को claude.ai के **Free प्लान** का नया डिफ़ॉल्ट मॉडल बनाया और **Claude 3D Builds** पेश किया, एक नया आर्टिफ़ैक्ट प्रकार जो बेहतर स्थानिक तर्क का उपयोग करके प्राकृतिक भाषा के संकेतों (prompts) से 3D मॉडल बनाने और उन्हें सुधारने देता है।[1][7]

लॉन्च के साथ Anthropic ने एक होलिडे प्रमोशन की घोषणा की, जिसमें 21 दिसंबर 2026 से 3 जनवरी 2027 तक, शाम 4 बजे PT तक (21 दिसंबर सुबह 10 बजे PT से पहले बने खातों के लिए), पात्र Pro, Max, Ultra, Team और सीट-आधारित Enterprise प्लान पर अधिकतम दोगुनी उपयोग सीमा दी जाएगी, साथ ही 24 दिसंबर तक भुनाया जा सकने वाला एक बार का मुफ़्त उपयोग रीसेट।[1]

## Claude 5.6 मूल्य निर्धारण, रिटेंशन और API बदलाव

पूरे **10 लाख टोकन की संदर्भ विंडो** सहित मानक API टोकन मूल्य 5.5 पीढ़ी से अपरिवर्तित हैं (200K टोकन से ऊपर भी वही प्रति-टोकन दर लागू होती है)।[3][7] **Claude Opus 5.6** की कीमत **प्रति मिलियन इनपुट टोकन $4** और **प्रति मिलियन आउटपुट टोकन $20** है, जबकि **Claude Sonnet 5.6** की कीमत **इनपुट $2** और **आउटपुट $10** है।[3] अतुल्यकालिक (asynchronous) **Batch API** इनपुट और आउटपुट दोनों टोकन पर **50% छूट** देता है।[3] Opus 5.6 के लिए वैकल्पिक **फ़ास्ट मोड** लगभग 2.5 गुना तेज़ चलता है और **प्रति मिलियन $8 इनपुट / $40 आउटपुट** पर उपलब्ध है (लॉन्च के समय Google Cloud पर, और मूल Claude Platform पर जल्द आने वाला; Batch API के साथ असंगत)।[1][3]

दो तकनीकी माइग्रेशन विवरण डेवलपरों को प्रभावित करते हैं। पहला, `claude-sonnet-5-6` के लिए Anthropic की **माइग्रेशन गाइड** बताती है कि thinking को बंद नहीं किया जा सकता, डिफ़ॉल्ट प्रयास (effort) `high` से `medium` हो जाता है, और पिछले वार्तालाप मोड़ों में संपादन डिफ़ॉल्ट रूप से त्रुटियाँ लौटाता है, साथ ही पहले के thinking ब्लॉकों पर **preserved thinking** जाँच भी लागू होती है।[4][5] दूसरा, Anthropic ने **Claude Opus 5.6** को 9 जून 2026 की सुरक्षा नीति के तहत **Covered Model** घोषित किया है, जिसके लिए सभी प्लेटफ़ॉर्म पर प्रॉम्प्ट और आउटपुट का **30-दिन का रिटेंशन** आवश्यक है (उपभोक्ता वेब, डेस्कटॉप और मोबाइल प्लान पर पहले से रिटेंशन होता था, इसलिए वे प्रभावित नहीं हैं)।[6]

## Claude 5.6 बेंचमार्क और क्षमताएँ

AI Times द्वारा उद्धृत बेंचमार्क रिपोर्टिंग में (Artificial Analysis Intelligence Index, **AAII v5.1** का हवाला देते हुए, अधिकतम reasoning प्रयास पर), **Claude Opus 5.6** 65 अंकों के साथ पहले स्थान पर रहा, जो Claude Fable 5.2 (62), GPT-6.3 Astra (61) और Opus 5.5 (55) से आगे है।[7] **Claude Sonnet 5.6** ने Sonnet 5.5 (52) से 7 अंक बढ़कर **59 अंक** हासिल किए, और Google Gemini 4 Neon के बराबर रहा।[7] AI Times ने यह भी बताया कि Opus 5.6 ने Artificial Analysis कोडिंग एजेंट इंडेक्स में बढ़त ली (60 अंक, जबकि Gemini 4 Neon के 59 और Opus 5.5 के 58), **FrontierPhysics** को 24% से बढ़ाकर 34% किया, और **AA-Omniscience** में hallucinations को 50% से घटाकर 31% किया, जबकि AutomationBench 1.5 में Gemini 4 Neon से पीछे रहा (63% बनाम 71%)।[7]

Anthropic की प्रकाशित तालिकाओं के अनुसार Opus 5.6 ने Terminal-Bench 4.1 पर **73.0%** और Terminal-Bench-Science 0.1 पर **79.3%** स्कोर किया (58.7% से ऊपर, और GPT-6.3 Astra के 78.9% से आगे)।[1][7] Anthropic ने नोट किया कि Claude Code में डिफ़ॉल्ट सेटिंग पर Opus 5.6 की लागत लगभग 10% अधिक हो सकती है, क्योंकि यह अधिक टूल संदर्भ में लाता है, जबकि Low प्रयास पर Sonnet 5.6 लागत घटाता है और Sonnet 5.5 से बेहतर प्रदर्शन करता है।[1] AI Times ने जोड़ा कि 540 पृष्ठ के दस्तावेज़ परीक्षण में Sonnet 5.6 ने जानबूझकर डाली गई 94% त्रुटियाँ पकड़ीं (पूर्ववर्ती मॉडल के 65% से ऊपर)।[7]

## Claude 5.6 सुरक्षा उपाय और असत्यापित बिंदु

सह-संस्थापक और Responsible Scaling Officer Sam McCandlish की 18 दिसंबर 2026 की नीति पोस्ट पर आधारित, Anthropic ने Opus 5.6 से शुरू करते हुए **large language model (LLM) pretraining शोध** को रोकने वाले विस्तारित सुरक्षा उपाय लागू किए हैं, साथ ही Fable 5.2 के बाद से प्रशिक्षण समायोजन किए गए हैं ताकि LLM R&D क्षमताएँ Opus 5.5 से काफ़ी आगे न बढ़ें।[8] सामान्य सॉफ़्टवेयर इंजीनियरिंग और गैर-LLM machine learning (जैसे recommendation systems या fraud prevention) लक्षित नहीं हैं।[8] लॉन्च के समय Anthropic ने नोट किया कि साइबरसुरक्षा, प्रतिबंधित AI शोध और क्रिप्टोग्राफ़ी को कवर करने वाले सुरक्षा उपाय आम तौर पर कुछ अनुरोधों को **पूर्ववर्ती मॉडल की ओर पुनर्निर्देशित** करते हैं, और स्वीकार किया कि ये रूढ़िवादी हैं और शुरुआत में गलत सकारात्मक (false positive) परिणाम दे सकते हैं।[1]

22 दिसंबर 2026 तक, सत्यापन के दौरान Artificial Analysis के मूल रिलीज़ लेख तक सीधी पहुँच HTTP 404 लौटा रही थी, इसलिए AAII v5.1 और कार्य-लागत तुलनाएँ उस AI Times रिपोर्ट पर निर्भर हैं जो Artificial Analysis का हवाला देती है।[7] LLM pretraining ब्लॉक के सीमारेखा वाले fine-tuning या शोध कार्यों पर वास्तविक गलत-सकारात्मक दर, और मूल Claude Platform पर फ़ास्ट मोड लॉन्च होने की सटीक तिथि, उद्धृत स्रोतों में अब भी असत्यापित हैं।[1][8]

## अक्सर पूछे जाने वाले प्रश्न

### Claude Opus 5.6 और Claude Sonnet 5.6 कब जारी हुए?

Anthropic ने दोनों मॉडल 21 दिसंबर 2026 को एक साथ claude.ai, Claude Platform API, Claude Duet और AWS Bedrock पर जारी किए। [1][2]

### Claude Opus 5.6 और Sonnet 5.6 की API कीमत कितनी है?

मानक कीमतें 5.5 से अपरिवर्तित हैं: Opus 5.6 की कीमत प्रति मिलियन इनपुट टोकन $4 और आउटपुट टोकन $20 है, और Sonnet 5.6 की कीमत पूरी 10 लाख (1M) टोकन की संदर्भ विंडो पर इनपुट $2 और आउटपुट $10 है। Batch API इनपुट और आउटपुट दोनों टोकन पर 50% छूट देता है। [3]

### claude.ai के Free प्लान का अब डिफ़ॉल्ट मॉडल कौन-सा है?

claude.ai के Free प्लान का नया डिफ़ॉल्ट मॉडल Claude Sonnet 5.6 है। [1]

### क्या Claude Opus 5.6 के लिए API पर 30-दिन की डेटा रिटेंशन आवश्यक है?

हाँ। Anthropic ने Claude Opus 5.6 को 9 जून 2026 की सुरक्षा नीति के तहत Covered Model घोषित किया है, जिसके लिए जहाँ यह उपलब्ध है वहाँ हर प्लेटफ़ॉर्म पर 30-दिन का प्रॉम्प्ट और आउटपुट रिटेंशन आवश्यक है। [6]

### Opus 5.6 पर कौन-से AI शोध सुरक्षा उपाय लागू होते हैं?

Opus 5.6 से शुरू करते हुए Anthropic LLM pretraining शोध को रोकता है और साइबरसुरक्षा, प्रतिबंधित AI शोध तथा क्रिप्टोग्राफ़ी के कुछ अनुरोधों को पूर्ववर्ती मॉडल की ओर पुनर्निर्देशित करता है। सामान्य कोडिंग और गैर-LLM machine learning लक्षित नहीं हैं। [1][8]

## उद्धृत करने योग्य वाक्य

- Anthropic ने Claude Opus 5.6 और Claude Sonnet 5.6 को 21 दिसंबर 2026 को Anthropic के प्लेटफ़ॉर्म, Claude Duet और AWS Bedrock पर जारी किया। [1][2]
- मानक API मूल्य निर्धारण में Opus 5.6 के लिए प्रति मिलियन $4/$20 और Sonnet 5.6 के लिए $2/$10 है, पूरी 1M-टोकन संदर्भ विंडो पर, और Batch API से 50% छूट मिलती है। [3]
- Opus 5.6 फ़ास्ट मोड Google Cloud पर प्रति मिलियन $8 इनपुट और $40 आउटपुट पर अधिकतम 2.5 गुना तेज़ चलता है। [1]
- AAII v5.1 का हवाला देने वाली AI Times रिपोर्ट के अनुसार Opus 5.6 ने 65 (#1) और Sonnet 5.6 ने 59 अंक हासिल किए, जो Gemini 4 Neon के बराबर है। [7]
- Claude Opus 5.6 को Covered Model घोषित किया गया है, जिस पर सभी प्लेटफ़ॉर्म पर प्रॉम्प्ट और आउटपुट के लिए 30-दिन की सुरक्षा रिटेंशन लागू होती है। [6]
- Opus 5.6 से शुरू करते हुए Anthropic LLM pretraining शोध को रोकने वाले सुरक्षा उपाय लागू करता है और चिह्नित साइबरसुरक्षा, क्रिप्टोग्राफ़ी तथा AI शोध अनुरोधों को पूर्ववर्ती मॉडल की ओर पुनर्निर्देशित करता है। [1][8]

## समयरेखा

- 2026-06-09: Covered Models के लिए Anthropic की 30-दिन की डेटा रिटेंशन नीति लागू होती है। [6]
- 2026-12-18: Anthropic अगले Opus मॉडल से शुरू करते हुए LLM pretraining शोध को रोकने वाले विस्तारित सुरक्षा उपायों की घोषणा करता है। [8]
- 2026-12-21: Claude Opus 5.6 और Claude Sonnet 5.6 Anthropic, Claude Duet और AWS Bedrock पर लॉन्च होते हैं। [1][2]
- 2027-01-03: Anthropic के होलिडे दोगुनी-उपयोग-सीमा प्रमोशन का निर्धारित अंत (शाम 4 बजे PT)। [1]

## स्रोत

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. प्रकाशित 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (जांचा गया 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. प्रकाशित 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (जांचा गया 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (जांचा गया 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (जांचा गया 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (जांचा गया 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (जांचा गया 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). प्रकाशित 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (जांचा गया 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. प्रकाशित 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (जांचा गया 2026-12-22; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Claude Opus 5.6 और Claude Sonnet 5.6." संस्करण 7c923205, 2026-12-22. https://mimirwiki.com/hi/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/hi/wiki/claude-5-6](https://mimirwiki.com/hi/wiki/claude-5-6)
