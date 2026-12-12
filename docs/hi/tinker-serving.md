---
title: "Tinker Serving"
subtitle: "Tinker पर फ़ाइन-ट्यून किए गए कस्टम मॉडलों के लिए Thinking Machines Lab की प्रबंधित सर्वरलेस इन्फ़रेंस सेवा"
canonical_url: https://mimirwiki.com/hi/wiki/tinker-serving
language: hi
page_class: entity
revision_sha256: a1908422db1cc58d614c68b042b5b664864f2bfb1c7d1ec6645ebe3684b9563e
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/tinker-serving.md
  txt: https://mimirwiki.com/hi/wiki/tinker-serving.txt
  json: https://mimirwiki.com/hi/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/hi/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  ar: https://mimirwiki.com/ar/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/hi/wiki/tinker-serving](https://mimirwiki.com/hi/wiki/tinker-serving)

# Tinker Serving

> Thinking Machines Lab ने Tinker पर अनुकूलित मॉडलों के लिए अपनी प्रबंधित प्रोडक्शन इन्फ़रेंस सेवा Tinker Serving को 9 दिसंबर 2026 को सार्वजनिक बीटा में जारी किया। अमेरिका में इसके एंडपॉइंट की क्षमता पहले से आवंटित है और इन्हें प्रशिक्षण लोड में अचानक आने वाले उछाल से अलग रखा जाता है। सेवा OpenAI और Anthropic के साथ संगत API और एक निम्न-स्तरीय स्ट्रीमिंग Inference SDK उपलब्ध कराती है। लॉन्च के समय इसमें 256K संदर्भ क्षमता वाले सात मॉडल उपलब्ध थे और बीटा के लिए कम से कम 99.9% अपटाइम का लक्ष्य रखा गया था।

Tinker Serving एक प्रबंधित सर्वरलेस इन्फ़रेंस सेवा है, जिसे Thinking Machines Lab ने 9 दिसंबर 2026 को सार्वजनिक बीटा में जारी किया। यह Tinker प्लेटफ़ॉर्म पर फ़ाइन-ट्यून किए गए कस्टम मॉडलों को चलाने के लिए बनाई गई है। डेवलपर मॉडल के वेट निर्यात किए बिना या डिप्लॉयमेंट की आधारभूत संरचना संभाले बिना, समर्पित एंडपॉइंट के ज़रिए प्रोडक्शन अनुरोधों को सहेजे गए LoRA चेकपॉइंट तक पहुँचा सकते हैं।

**अन्य नाम:** Tinker Serving सार्वजनिक बीटा

## मुख्य तथ्य

- **डेवलपर:** Thinking Machines Lab [1]
- **सार्वजनिक बीटा की शुरुआत:** 2026-12-09 (बिना प्रतीक्षा सूची के) [1]
- **बीटा में समर्थित मॉडल:** 7 मॉडल (सभी में इन्फ़रेंस के लिए 256K संदर्भ क्षमता) (स्थिति 2026-12-11) [1]
- **बीटा का अपटाइम लक्ष्य:** कम से कम 99.9% (लक्ष्य, SLA की गारंटी नहीं) (स्थिति 2026-12-11) [1]
- **डिप्लॉयमेंट क्षेत्र:** संयुक्त राज्य अमेरिका (US) (स्थिति 2026-12-11) [2]

## बुनियादी जानकारी

- **सेवा का नाम:** Tinker Serving [1]
- **सेवा प्रदाता:** Thinking Machines Lab [1]
- **रिलीज़ की स्थिति:** सार्वजनिक बीटा (2026-12-09 को शुरू) (स्थिति 2026-12-11) [1]
- **मूल प्लेटफ़ॉर्म:** Tinker (2025-10-01 को घोषित) [6]
- **इन्फ़रेंस एंडपॉइंट:** https://serving.thinkingmachines.dev [3]
- **संगत API:** OpenAI, Anthropic Messages, Inference SDK [1]
- **मूल्य निर्धारण:** प्रीफ़िल और सैंपलिंग की दरें प्रति दस लाख टोकन (स्थिति 2026-12-11) [4]
- **सेवा क्षेत्र:** संयुक्त राज्य अमेरिका (स्थिति 2026-12-11) [2]
- **SDK रिपॉज़िटरी:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## Tinker Serving की पृष्ठभूमि और सार्वजनिक बीटा की शुरुआत

Thinking Machines Lab ने 1 अक्टूबर 2025 को Tinker की घोषणा की। यह एक प्रबंधित API था, जिससे साझा कंप्यूट क्लस्टरों पर LoRA (लो-रैंक अडैप्टेशन) के ज़रिए खुले वेट वाले भाषा मॉडलों को फ़ाइन-ट्यून किया जा सकता था। इसके साथ Apache-2.0 लाइसेंस के तहत एक ओपन-सोर्स Python SDK भी जारी किया गया।[5][6] 9 दिसंबर 2026 को Thinking Machines Lab ने Tinker Serving का सार्वजनिक बीटा शुरू किया। जिन उपयोगकर्ताओं के पास पहले से Tinker API कुंजी थी, उनके लिए कोई प्रतीक्षा सूची नहीं थी।[1]

Tinker Serving को प्रशिक्षण के बाद के काम को सीधे एप्लिकेशन के इन्फ़रेंस से जोड़ने के लिए बनाया गया है, ताकि टीमें वेट निर्यात किए बिना या अलग इन्फ़रेंस क्लस्टर चलाए बिना कस्टम चेकपॉइंट से अनुरोधों का जवाब दे सकें।[1] BottleCap AI जैसे बाहरी डेवलपरों ने भी पोस्ट-ट्रेनिंग से गुज़रे खुले वेट वाले मॉडल प्रकाशित किए हैं। इनमें Qwen4-35B-A3B शामिल है, जो Tinker Serving के बीटा में उपलब्ध सात बेस मॉडलों में से एक है।[1][7]

## Tinker Serving की संरचना, API और चेकपॉइंट का उपयोग

Tinker Serving प्रोडक्शन इन्फ़रेंस को प्रशिक्षण कार्यों से अलग रखता है। इसके लिए यह ऐसे समर्पित इन्फ़रेंस एंडपॉइंट इस्तेमाल करता है जिनके लिए प्राथमिकता के साथ क्षमता पहले से आवंटित होती है और जिनकी संचालन स्थिति की रियल टाइम में निगरानी की जाती है।[1] Thinking Machines Lab के अनुसार, प्रोडक्शन इन्फ़रेंस में पहला टोकन मिलने का समय (time to first token, TTFT) घटाने पर ध्यान दिया गया है और उसे प्रशिक्षण लोड में अचानक आने वाले उछाल से अलग रखा गया है। बीटा के दौरान विश्वसनीयता का लक्ष्य कम से कम 99.9% अपटाइम है।[1]

डेवलपर इन्फ़रेंस सेवा के साथ संगत बेस मॉडल पर LoRA चेकपॉइंट तैयार करते हैं, `save_weights_for_sampler` से वेट सहेजते हैं और प्रशिक्षण सत्र पूरा होने के बाद `https://serving.thinkingmachines.dev` पर अनुरोध भेजते हैं।[3] अनुरोध में एक मॉडल स्ट्रिंग भेजी जाती है, जिसमें सेवा के मॉडल ID और `tinker://` चेकपॉइंट पथ को अर्धविराम से अलग किया जाता है।[3] Tinker Serving में OpenAI के साथ संगत एंडपॉइंट (`/chat/completions` और `/completions` के लिए `/prod/oai/api/v1`), Anthropic के साथ संगत एंडपॉइंट (`/v1/messages` और `/v1/messages/count_tokens` के लिए `/prod/anthropic/api`) और एक निम्न-स्तरीय स्ट्रीमिंग Inference SDK उपलब्ध हैं। SDK मूल टोकन और उनके पूरे लॉग-प्रायिकता मान (logprobs) उपलब्ध कराता है।[1][3]

## Tinker Serving में समर्थित मॉडल और बीटा की दरें

सार्वजनिक बीटा के दौरान Tinker Serving इन्फ़रेंस की प्रति दस लाख टोकन की दरें सामान्य Tinker सैंपलिंग के समान हैं। कैश में पहले से मौजूद प्रीफ़िल इनपुट टोकन पर कम दर लागू होती है।[1][4] 11 दिसंबर 2026 तक Tinker Serving पर सात मॉडल उपलब्ध थे। हर मॉडल इन्फ़रेंस के लिए 256K की संदर्भ विंडो का समर्थन करता है और एक ही बेस मॉडल के LoRA अलग-अलग संदर्भ लंबाइयों के साथ संगत रहते हैं।[4]

| मॉडल | संदर्भ क्षमता | प्रीफ़िल ($/10 लाख) | कैश किया गया प्रीफ़िल ($/10 लाख) | सैंपलिंग ($/10 लाख) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256K | $0.30 | $0.03 | $1.00 |
| Inkling 2 Mini | 256K | $0.15 | $0.015 | $0.50 |
| GLM-5.3 | 256K | $3.78 | $0.756 | $12.15 |
| GLM-5.3-Flash | 256K | $0.60 | $0.12 | $1.40 |
| DeepSeek-V4.1-Flash-1017 | 256K | $0.35 | $0.035 | $1.40 |
| Qwen4-35B-A3B | 256K | $0.12 | $0.012 | $0.96 |
| Qwen3.8-27B | 256K | $0.50 | $0.10 | $3.50 |

इन्फ़रेंस अनुरोध भेजने से पहले उपयोगकर्ताओं को Tinker Serving की पूरक शर्तें (Tinker Serving Addendum) स्वीकार करनी होती हैं और बिलिंग सेट करनी होती है। चेकपॉइंट किसी भी समय डाउनलोड किए जा सकते हैं।[3][4]

## Tinker Serving में डेटा का प्रबंधन और सार्वजनिक बीटा की सीमाएँ

Tinker Serving के दस्तावेज़ों के अनुसार, Thinking Machines Lab अपने मॉडलों को प्रशिक्षित या फ़ाइन-ट्यून करने के लिए ग्राहकों के प्रॉम्प्ट, आउटपुट या चेकपॉइंट का उपयोग नहीं करती। OpenAI के साथ संगत API, Anthropic के साथ संगत API और Inference SDK, तीनों में अनुरोध पूरा होने के बाद प्रॉम्प्ट या आउटपुट सहेजकर नहीं रखे जाते।[2] विश्वास और सुरक्षा (Trust and Safety) संबंधी जाँच इसका अपवाद है। स्वचालित सुरक्षा वर्गीकारक अनुरोधों के एक नमूने की जाँच करते हैं कि कहीं स्वीकार्य उपयोग की शर्तों का उल्लंघन तो नहीं हुआ है। चिह्नित सामग्री 30 दिनों तक, या कानूनी रूप से आवश्यक होने पर उससे अधिक समय तक, रखी जाती है। एंटरप्राइज़ ग्राहकों के लिए इस जाँच से बाहर रहने से जुड़ी पूछताछ ईमेल से संभाली जाती है।[2]

11 दिसंबर 2026 तक Tinker Serving संयुक्त राज्य अमेरिका क्षेत्र में संचालित थी। बीटा में सीमित सुविधाएँ थीं और विश्वसनीयता बनाए रखने के लिए एक साथ चल सकने वाले अनुरोधों की डिफ़ॉल्ट सीमाएँ तय थीं।[1][2] अपटाइम के स्वतंत्र माप, सेवा स्तर की औपचारिक अनुबंधीय गारंटी, बीटा समाप्त होने की तारीखें और अतिरिक्त मॉडलों या भौगोलिक क्षेत्रों में विस्तार की जानकारी सार्वजनिक नहीं की गई थी।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### Tinker Serving और Tinker की प्रशिक्षण सेवा में क्या अंतर है?

Tinker की प्रशिक्षण सेवा LoRA अपडेट जैसे फ़ाइन-ट्यूनिंग कार्य चलाती है। Tinker Serving अलग, समर्पित इन्फ़रेंस एंडपॉइंट पर चलती है, जिनकी क्षमता पहले से आवंटित होती है। इन्हें पहला टोकन जल्दी देने के लिए तैयार किया गया है और प्रशिक्षण ट्रैफ़िक में अचानक आने वाले उछाल से अलग रखा जाता है। [1][6]

### एप्लिकेशन किन API से Tinker Serving को अनुरोध भेज सकते हैं?

एप्लिकेशन OpenAI के साथ संगत रूट (/chat/completions और /completions), Anthropic के साथ संगत Messages रूट (/v1/messages और /v1/messages/count_tokens) या निम्न-स्तरीय स्ट्रीमिंग Inference SDK का उपयोग कर सकते हैं। SDK मूल टोकन और उनके पूरे लॉग-प्रायिकता मान उपलब्ध कराता है। [1][3]

### Tinker Serving के सार्वजनिक बीटा में कौन से मॉडल समर्थित हैं?

9 दिसंबर 2026 को लॉन्च के समय Tinker Serving में 256K संदर्भ क्षमता वाले सात मॉडल समर्थित थे: Inkling 2 Small, Inkling 2 Mini, GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash-1017, Qwen3.8-27B और Qwen4-35B-A3B। [1][4]

### क्या 99.9% अपटाइम मापा गया परिणाम है या बीटा का लक्ष्य?

Thinking Machines Lab ने सार्वजनिक बीटा अवधि के लिए कम से कम 99.9% अपटाइम का लक्ष्य रखा है। यह आँकड़ा पिछले प्रदर्शन के माप या औपचारिक अनुबंधीय गारंटी पर आधारित नहीं है। [1][2]

### क्या Thinking Machines Lab मॉडल प्रशिक्षण के लिए Tinker Serving के प्रॉम्प्ट या आउटपुट का उपयोग करती है?

नहीं। Tinker Serving के दस्तावेज़ों के अनुसार, प्रॉम्प्ट, आउटपुट और चेकपॉइंट का उपयोग मॉडलों को प्रशिक्षित या फ़ाइन-ट्यून करने के लिए नहीं किया जाता और उन्हें अनुरोध पूरा होने के बाद सहेजकर नहीं रखा जाता। यदि कोई स्वचालित सुरक्षा वर्गीकारक नमूने में शामिल किसी अनुरोध को चिह्नित करता है, तो उससे जुड़ी सामग्री 30 दिनों तक रखी जाती है। [2]

## उद्धृत करने योग्य वाक्य

- Thinking Machines Lab ने 9 दिसंबर 2026 को Tinker Serving का सार्वजनिक बीटा शुरू किया। जिन उपयोगकर्ताओं के पास पहले से Tinker API कुंजी थी, उनके लिए कोई प्रतीक्षा सूची नहीं थी। [1]
- Tinker Serving पहले से आवंटित क्षमता वाले समर्पित इन्फ़रेंस एंडपॉइंट पर चलती है। इन्हें प्रशिक्षण लोड में अचानक आने वाले उछाल से अलग रखा जाता है और बीटा अवधि में कम से कम 99.9% अपटाइम का लक्ष्य है। [1]
- Tinker Serving में OpenAI के साथ संगत API, Anthropic के साथ संगत Messages API और मूल टोकन व उनके पूरे लॉग-प्रायिकता मान उपलब्ध कराने वाला निम्न-स्तरीय स्ट्रीमिंग Inference SDK समर्थित हैं। [1][3]
- सार्वजनिक बीटा की शुरुआत में Tinker Serving पर 256K संदर्भ क्षमता वाले सात मॉडल समर्थित थे। उनकी प्रति दस लाख टोकन की दरें सामान्य Tinker सैंपलिंग के समान थीं। [1][4]
- Tinker Serving संयुक्त राज्य अमेरिका क्षेत्र में संचालित होती है। Thinking Machines Lab के मॉडलों को प्रशिक्षित करने के लिए ग्राहकों के प्रॉम्प्ट, आउटपुट या चेकपॉइंट का इस्तेमाल नहीं किया जाता। [2]
- Tinker Serving पर फ़ाइन-ट्यून किए गए मॉडल से इन्फ़रेंस कराने के लिए डेवलपर `save_weights_for_sampler` से LoRA वेट सहेजते हैं। प्रशिक्षण सत्र समाप्त होने पर वे अनुरोध में सेवा के मॉडल ID और चेकपॉइंट पथ को अर्धविराम से अलग करके भेजते हैं। [3]

## समयरेखा

- 2025-10-01: Thinking Machines Lab ने खुले वेट वाले मॉडलों की LoRA फ़ाइन-ट्यूनिंग के लिए प्रबंधित API के रूप में Tinker के निजी बीटा की घोषणा की। [6]
- 2026-12-08: Thinking Machines Lab ने Qwen4-35B-A3B को Tinker के उपलब्ध मॉडलों में शामिल किया। [1]
- 2026-12-09: Thinking Machines Lab ने सात मॉडलों के लिए Tinker Serving का सार्वजनिक बीटा शुरू किया। इसमें OpenAI और Anthropic के साथ संगत API और स्ट्रीमिंग Inference SDK का समर्थन था। [1]

## स्रोत

1. Tinker Serving: Public Beta. Thinking Machines Lab. प्रकाशित 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (जांचा गया 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (जांचा गया 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (जांचा गया 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (जांचा गया 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (जांचा गया 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. प्रकाशित 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (जांचा गया 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. प्रकाशित 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (जांचा गया 2026-12-11; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Tinker Serving." संस्करण a1908422, 2026-12-11. https://mimirwiki.com/hi/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/hi/wiki/tinker-serving](https://mimirwiki.com/hi/wiki/tinker-serving)
