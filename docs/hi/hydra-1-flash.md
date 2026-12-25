---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "GLM-5.3-Flash से पोस्ट-ट्रेंड (post-trained) किया गया ओपन-वेट 321B MoE मल्टी-एजेंट शोध मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/hydra-1-flash
language: hi
page_class: entity
revision_sha256: dafc51bbbc63bf303dce5e5c3e5f8f334bcc7412bd4a10427ce3fbd14d31ba19
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/hi/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/hi/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/hi/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/hi/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  es: https://mimirwiki.com/es/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/hi/wiki/hydra-1-flash](https://mimirwiki.com/hi/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash (Perplexity Hydra 1 Flash) 16 दिसंबर 2026 को Perplexity द्वारा जारी किया गया (MIT लाइसेंस) 321B-पैरामीटर MoE ओपन-वेट शोध मॉडल है, जिसे एसिंक्रोनस मल्टी-एजेंट RL के साथ zai-org/GLM-5.3-Flash से पोस्ट-ट्रेंड किया गया है। 21 दिसंबर 2026 को Perplexity ने एक प्रीप्रिंट (arXiv:2612.35149, सहकर्मी-समीक्षित नहीं) प्रकाशित किया। स्वतंत्र Vals AI परीक्षण (25 दिसंबर 2026 तक) में, इसने Legal Research Bench v2 पर 55.77% (#13/54, $0.09/परीक्षण) और Finance Agent v2.1 पर 63.52% (#26/60, $0.06/परीक्षण) स्कोर किया; इसमें 1M कॉन्टेक्स्ट विंडो, 33k अधिकतम आउटपुट, प्रति 1M इनपुट/आउटपुट टोकन $0.15/$0.50 मूल्य और केवल-टेक्स्ट इनपुट शामिल हैं। Hugging Face पर इसके FP8 वेट्स 62 safetensors शार्ड्स में कुल 328.34 GB हैं। Perplexity के GB300 प्रशिक्षण आंकड़े और WANDR/DSQA-300/BrowseComp-300 बेंचमार्क दावे स्वतंत्र मूल्यांकनों से अलग दर्ज हैं।

Hydra 1 Flash (perplexity-ai/hydra-1-flash) एक ओपन-वेट मल्टी-एजेंट वेब शोध AI मॉडल है, जिसे Perplexity द्वारा 16 दिसंबर 2026 को MIT लाइसेंस के तहत जारी किया गया था। 321-बिलियन-पैरामीटर वाले मिक्सचर-ऑफ-एक्सपर्ट्स (Mixture-of-Experts) बेस मॉडल zai-org/GLM-5.3-Flash पर निर्मित इस मॉडल को बड़े पैमाने के एसिंक्रोनस रीइन्फोर्समेंट लर्निंग (RL) के माध्यम से पोस्ट-ट्रेंड किया गया है, ताकि सहयोगी (peer) एजेंट लाइव वेब खोज सकें, सैंडबॉक्स में कोड निष्पादित कर सकें और प्रत्यक्ष पियर मैसेजिंग के जरिए समन्वय कर सकें। Perplexity ने इस रिलीज़ के साथ एक ओपन-सोर्स हार्नेस (github.com/perplexityai/hydra) और 21 दिसंबर 2026 को एक arXiv प्रीप्रिंट (arXiv:2612.35149, सहकर्मी समीक्षा से पूर्व) भी प्रकाशित किया।

**अन्य नाम:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## मुख्य तथ्य

- **डेवलपर / रिलीज़:** Perplexity (US); 16 दिसंबर 2026 को जारी [2]
- **बेस मॉडल / आर्किटेक्चर:** zai-org/GLM-5.3-Flash (321B MoE, 45 लेयर्स, 288 रूटेड एक्सपर्ट्स, 8 सक्रिय/टोकन) [7]
- **लाइसेंस / प्रीप्रिंट:** MIT लाइसेंस (वेट्स); arXiv:2612.35149 प्रीप्रिंट (2026-12-21, सहकर्मी-समीक्षित नहीं) [1]
- **स्वतंत्र स्कोर (Vals AI):** Legal Research Bench v2: 55.77% (#13/54); Finance Agent v2.1: 63.52% (#26/60) (स्थिति 2026-12-25) [2]
- **कॉन्टेक्स्ट / मूल्य निर्धारण / वेट्स:** 1M कॉन्टेक्स्ट, 33k अधिकतम आउटपुट, प्रति 1M टोकन $0.15/$0.50; 328.34 GB FP8 safetensors [2]

## बुनियादी जानकारी

- **मॉडल का नाम:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **डेवलपर:** Perplexity [2]
- **रिलीज़ की तारीख:** 16 दिसंबर 2026 [2]
- **बेस मॉडल:** zai-org/GLM-5.3-Flash (321B MoE) [5]
- **आर्किटेक्चर (config.json):** Glm5NextForConditionalGeneration (45 लेयर्स, हिडन 4096, 288 रूटेड / 1 साझा एक्सपर्ट, 8 सक्रिय) [7]
- **वेट प्रारूप / आकार:** FP8 safetensors (62 शार्ड्स, 328.34 GB / 305.79 GiB; रिपॉज़िटरी का कुल आकार 328.37 GB) [7]
- **लाइसेंस:** MIT लाइसेंस (Hugging Face वेट्स) [6]
- **कॉन्टेक्स्ट / अधिकतम आउटपुट:** 1M कॉन्टेक्स्ट (1,048,576 पोज़िशन एम्बेडिंग्स) / 33k आउटपुट (32,768 मूल्यांकन सेटिंग) [2]
- **टोकन लागत (Vals AI):** प्रति 1M टोकन $0.15 इनपुट / $0.50 आउटपुट [2]
- **इनपुट मोडैलिटी (Vals AI):** केवल टेक्स्ट (छवि, वीडियो, फ़ाइल असमर्थित चिह्नित) [2]
- **शोध पत्र:** arXiv:2612.35149 (प्रीप्रिंट, 2026-12-21 को प्रस्तुत) [1]

## रिलीज़, लाइसेंसिंग और प्रीप्रिंट की स्थिति

Perplexity ने **16 दिसंबर 2026** को **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) को **MIT लाइसेंस** के अंतर्गत एक ओपन-वेट शोध मॉडल के रूप में जारी किया, जिसकी पुष्टि Hugging Face मॉडल कार्ड और `LICENSE` फ़ाइल से होती है।[2][5][6] इसके साथ उपलब्ध एजेंट हार्नेस और इंटरैक्टिव CLI `github.com/perplexityai/hydra` पर प्रकाशित हैं।[4][9] स्वतंत्र व्यापार प्रकाशन TMC Insight ने 17 दिसंबर 2026 को इस रिलीज़ को कवर किया और एक ओपन-वेट MIT मॉडल के माध्यम से मल्टी-एजेंट शोध लागत को कम करने के Perplexity के प्रयास का उल्लेख किया।[3]

इससे संबंधित तकनीकी शोध पत्र, *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, जिसे अर्नव गुडिबंदे और नौ सह-लेखकों ने लिखा है), **21 दिसंबर 2026** को प्रस्तुत किया गया था।[1] यह शोध पत्र **सहकर्मी समीक्षा से पूर्व का एक प्रीप्रिंट** (preprint prior to peer review) है, इसलिए इसकी आंतरिक कार्यप्रणाली के दावे और शोध निष्कर्ष सहकर्मी-समीक्षित सर्वसम्मति के बजाय Perplexity के लेखकों से संबद्ध माने जाते हैं।[1]

## बेस मॉडल, आर्किटेक्चर और Hugging Face वेट फ़ाइलें

Hugging Face के मेटाडेटा टैग पुष्टि करते हैं कि Hydra 1 Flash को **`zai-org/GLM-5.3-Flash`** (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`) से व्युत्पन्न किया गया है।[5][8] इसकी `config.json` फ़ाइल FP8 क्वांटाइज़ेशन (`weight_block_size: [128, 128]`, डायनामिक एक्टिवेशन) के साथ `Glm5NextForConditionalGeneration` निर्दिष्ट करती है, तथा इसमें एक टेक्स्ट बैकबोन है जिसमें **45 लेयर्स**, **4,096** हिडन साइज़, **288 रूटेड एक्सपर्ट्स** (**प्रति टोकन 8 सक्रिय एक्सपर्ट्स** और **1 साझा एक्सपर्ट**), `max_position_embeddings: 1,048,576`, और `154,880` वोकैबुलरी साइज़ शामिल हैं।[7]

Hugging Face रिपॉज़िटरी (कुल `74` फ़ाइलें) डिस्क पर **62 `.safetensors` शार्ड फ़ाइलें वितरित करती है जिनका कुल आकार 328,337,455,904 बाइट्स (328.34 GB / 305.79 GiB)** है; सभी फ़ाइलों को मिलाकर कुल रिपॉज़िटरी आकार **328,366,460,197 बाइट्स (328.37 GB / 305.82 GiB)** है।[7] रनटाइम VRAM की आवश्यकताएं सर्विंग फ्रेमवर्क, KV-कैश की लंबाई और बैच आकार पर निर्भर करती हैं तथा Hugging Face फ़ाइल मेटाडेटा में सूचीबद्ध नहीं हैं।

## प्रशिक्षण का पैमाना और Perplexity के स्व-रिपोर्ट किए गए दावे

Perplexity के ब्लॉग पोस्ट और `arXiv:2612.35149` के अनुसार, Hydra कोड-निष्पादन सैंडबॉक्स के भीतर समान पॉलिसी वेट्स साझा करने वाले एजेंटों की टीमों को प्रशिक्षित करता है, जहां प्रत्येक एजेंट वेब खोज चलाता है, प्राप्त पृष्ठों को पार्स करता है, और प्रत्यक्ष मैसेजिंग व साझा कार्यक्षेत्र (shared workspace) के माध्यम से अन्य सहयोगी एजेंटों के साथ समन्वय करता है।[1][4] तालिका-आधारित (table-based) कार्यों के लिए, Perplexity का कहना है कि सॉल्वर (solvers) और ग्रेडर (graders) एक ही तालिका साझा करते हैं और अनुमान लगाने की प्रवृत्ति को हतोत्साहित करने के लिए सॉल्वर स्पष्ट रूप से `unverified` (असत्यापित) निर्णय प्रस्तुत कर सकते हैं।[4]

नीचे दिए गए सभी प्रशिक्षण-कम्प्यूट और आंतरिक-बेंचमार्क आंकड़े **Perplexity के अपने ब्लॉग और प्रीप्रिंट** से लिए गए हैं:[1][4]

- **कम्प्यूट और टोकन:** Perplexity की रिपोर्ट के अनुसार, 321B MoE मॉडल को इसके अंतिम एसिंक्रोनस RL रन में **लगभग पांच दिनों तक 1,000 NVIDIA GB300 GPUs** पर प्रशिक्षित किया गया, जिसमें **12,000 तक समवर्ती लाइव-वेब सैंडबॉक्स**, **70,000+ कार्यों** और **300,000+ लॉन्ग-होराइज़न रोलआउट्स** में **200 बिलियन से अधिक टोकन** का उपयोग किया गया; एक महीने तक चले कुल प्रयोगों में लगभग **43 ट्रिलियन टोकन** की खपत हुई।[1][4]
- **आंतरिक बेंचमार्क:** प्रीप्रिंट का दावा है कि Hydra **`WANDR`**, **`DSQA-300`** और **`BrowseComp-300`** पर गुणवत्ता-लागत पैरेटो फ्रंटियर (quality-cost Pareto frontier) को आगे बढ़ाता है (यह बताते हुए कि BrowseComp-300 और DSQA-300 प्रशिक्षण मिश्रण से बाहर थे)।[1][4]
- **लागत-तुलना का दावा:** Perplexity के ब्लॉग (जिसे TMC Insight द्वारा भी उद्धृत किया गया है) का दावा है कि उच्च रीज़निंग प्रयास (high reasoning effort) पर `WANDR` में, Hydra 1 Flash प्रति-कार्य कुल लागत (टोकन, खोज और पुनर्प्राप्ति की गणना सहित) के पांचवें हिस्से से भी कम में Claude Opus 5.5 की बराबरी करता है।[3][4]

## स्वतंत्र Vals AI मूल्यांकन और API विनिर्देश

Perplexity के आंतरिक परीक्षण सुइट्स के विपरीत, **Vals AI** Perplexity Hydra 1 Flash के लिए स्वतंत्र मूल्यांकन और मानकीकृत मूल्य निर्धारण विनिर्देशों को सूचीबद्ध करता है (प्रदाता: Perplexity; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`)।[2]

| मीट्रिक / बेंचमार्क (Vals AI) | स्कोर / मान | रैंक | प्रति परीक्षण लागत | लेटेंसी (Latency) |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55.77% (±3.45) | **#13 / 54** | $0.09 | 4m 41s |
| **Finance Agent v2.1** | 63.52% (±2.05) | **#26 / 60** | $0.06 | 94.47s |
| **कुल प्रदर्शित सटीकता** | 59.64% | लागू नहीं (N/A) | लागू नहीं (N/A) | 3m 8s औसत |
| **कॉन्टेक्स्ट / अधिकतम आउटपुट** | 1M / 33k टोकन | लागू नहीं (N/A) | $0.15 इनपुट / $0.50 आउटपुट (प्रति 1M) | लागू नहीं (N/A) |
| **इनपुट मोडैलिटी** | केवल टेक्स्ट | लागू नहीं (N/A) | छवि, वीडियो, फ़ाइल असमर्थित | लागू नहीं (N/A) |

Perplexity के प्रीप्रिंट और TMC Insight में उल्लेख किया गया है कि Legal Research Bench v2 के स्कोर ने विशेष कानूनी प्रशिक्षण के बिना भी उस बेंचमार्क पर इसे **ओपन-वेट मॉडलों में प्रथम स्थान** दिलाया।[1][3] Finance Agent v2.1 पर इसकी निचली समग्र रैंकिंग (#26 / 60) दर्शाती है कि विभिन्न डोमेन में इसका प्रदर्शन काफी भिन्न होता है।[2]

## अपुष्ट बिंदु और सीमाएं

25 दिसंबर 2026 तक, उद्धृत स्रोतों में कई पहलू अपुष्ट बने हुए हैं:

- **सहकर्मी समीक्षा (Peer review):** `arXiv:2612.35149` एक प्रीप्रिंट है और इसकी किसी औपचारिक जर्नल या कॉन्फ़्रेंस द्वारा सहकर्मी समीक्षा नहीं हुई है।[1]
- **आंतरिक सुइट्स का स्वतंत्र पुनरुत्पादन:** `WANDR`, `DSQA-300`, `BrowseComp-300` और GB300 प्रशिक्षण-लागत के आंकड़ों को तृतीय-पक्ष मूल्यांकनकर्ताओं द्वारा स्वतंत्र रूप से पुनरुत्पादित नहीं किया गया है।[1][4]
- **सटीक स्थानीय VRAM आवश्यकताएं:** केवल Hugging Face डिस्क आकार (62 FP8 safetensors शार्ड्स में `328.34 GB`) सीधे सूचीबद्ध है; विशिष्ट KV-कैश लंबाइयों और मल्टी-एजेंट समवर्तिता (concurrency) के तहत आवश्यक सटीक GPU VRAM की पुष्टि नहीं हुई है।[7]
- **गैर-टेक्स्ट इनपुट:** Vals AI मूल्यांकित Perplexity एंडपॉइंट में छवि, वीडियो और फ़ाइल अपलोड को असमर्थित के रूप में सूचीबद्ध करता है।[2]

## अक्सर पूछे जाने वाले प्रश्न

### Perplexity Hydra 1 Flash किस बेस मॉडल और लाइसेंस का उपयोग करता है?

Hydra 1 Flash को zai-org/GLM-5.3-Flash (एक 321B-पैरामीटर MoE मॉडल) से पोस्ट-ट्रेंड किया गया है और इसके मॉडल वेट्स को GitHub पर एक ओपन-सोर्स शोध हार्नेस के साथ MIT लाइसेंस के तहत Hugging Face पर जारी किया गया है। [5][6][8][9]

### स्वतंत्र बेंचमार्क पर Hydra 1 Flash कैसा प्रदर्शन करता है?

Vals AI के स्वतंत्र मूल्यांकनों में, Hydra 1 Flash ने Legal Research Bench v2 पर 55.77% ± 3.45 (54 में से #13, $0.09 प्रति परीक्षण) और Finance Agent v2.1 पर 63.52% ± 2.05 (60 में से #26, $0.06 प्रति परीक्षण) स्कोर किया। Perplexity और TMC Insight का उल्लेख है कि यह Legal Research Bench v2 पर ओपन-वेट मॉडलों में प्रथम स्थान पर रहा, जबकि Finance Agent v2.1 पर इसकी व्यापक रैंक कम रही। [1][2][3]

### Hydra 1 Flash के वेट्स डिस्क पर कितनी जगह लेते हैं?

FP8 Hugging Face चेकपॉइंट में 62 safetensors शार्ड्स हैं जो डिस्क पर कुल 328.34 GB (305.79 GiB) जगह लेते हैं, या रिपॉज़िटरी की सभी 74 फ़ाइलों को मिलाकर कुल 328.37 GB (305.82 GiB) होते हैं। सटीक रनटाइम GPU VRAM आवश्यकताएं सर्विंग सेटअप और कॉन्टेक्स्ट लंबाई पर निर्भर करती हैं और फ़ाइल मेटाडेटा में उल्लिखित नहीं हैं। [7]

### Hydra 1 Flash की कॉन्टेक्स्ट लंबाई, मूल्य निर्धारण और समर्थित इनपुट क्या हैं?

Vals AI इसमें 1M टोकन कॉन्टेक्स्ट विंडो, 33k अधिकतम आउटपुट टोकन (बेंचमार्क सेटिंग्स में 32,768), प्रति 1M इनपुट टोकन $0.15 और प्रति 1M आउटपुट टोकन $0.50 का API मूल्य निर्धारण, तथा केवल-टेक्स्ट इनपुट (छवि, वीडियो और फ़ाइल इनपुट को असमर्थित चिह्नित किया गया है) सूचीबद्ध करता है। [2]

### क्या Hydra 1 Flash का शोध पत्र सहकर्मी-समीक्षित (peer-reviewed) है?

नहीं। arXiv:2612.35149 (21 दिसंबर 2026 को प्रस्तुत) सहकर्मी समीक्षा से पूर्व का एक प्रीप्रिंट है, और Perplexity के GB300 प्रशिक्षण-लागत के आंकड़े तथा WANDR, DSQA-300 और BrowseComp-300 के परिणाम स्वतंत्र रूप से पुनरुत्पादित मूल्यांकनों के बजाय कंपनी द्वारा रिपोर्ट किए गए दावे हैं। [1][4]

## उद्धृत करने योग्य वाक्य

- Perplexity ने 16 दिसंबर 2026 को MIT लाइसेंस के तहत Hydra 1 Flash (perplexity-ai/hydra-1-flash) जारी किया, जिसे 321B MoE बेस मॉडल zai-org/GLM-5.3-Flash से पोस्ट-ट्रेंड किया गया है। [2][5][6][8]
- arXiv:2612.35149 (21 दिसंबर 2026 को प्रस्तुत) सहकर्मी समीक्षा से पूर्व का एक प्रीप्रिंट है। [1]
- Hugging Face मेटाडेटा डिस्क पर कुल 328.34 GB (305.79 GiB) के 62 FP8 safetensors शार्ड्स दर्ज करता है, जिसमें 45 लेयर्स, 288 रूटेड एक्सपर्ट्स (8 सक्रिय/टोकन), और 1,048,576 का max_position_embeddings शामिल हैं। [7]
- Perplexity ने स्वयं रिपोर्ट किया है कि उसने लगभग पांच दिनों तक 1,000 NVIDIA GB300 GPUs पर मॉडल को प्रशिक्षित किया (>200B RL टोकन; एक महीने के प्रयोगों में ~43T टोकन) और WANDR, DSQA-300 तथा BrowseComp-300 पर पैरेटो फ्रंटियर को आगे बढ़ाया। [1][4]
- स्वतंत्र Vals AI बेंचमार्क (25 दिसंबर 2026 तक) पर, Hydra 1 Flash ने Legal Research Bench v2 पर 55.77% ± 3.45 (#13/54, $0.09/परीक्षण) और Finance Agent v2.1 पर 63.52% ± 2.05 (#26/60, $0.06/परीक्षण) स्कोर किया, जिसमें 1M कॉन्टेक्स्ट, 33k अधिकतम आउटपुट, प्रति 1M टोकन $0.15/$0.50 और केवल-टेक्स्ट इनपुट शामिल हैं। [2]

## समयरेखा

- 2026-12-16: Perplexity ने GitHub पर ओपन-सोर्स Hydra हार्नेस के साथ Hugging Face पर Hydra 1 Flash (MIT लाइसेंस) जारी किया। [2][5][9]
- 2026-12-17: TMC Insight ने Hydra 1 Flash की लागत-दक्षता के दावों और Legal Research Bench v2 के परिणाम पर स्वतंत्र उद्योग कवरेज प्रकाशित किया। [3]
- 2026-12-21: Perplexity के शोधकर्ताओं ने प्रीप्रिंट arXiv:2612.35149 ('Hydra: Scaling Multi-Agent Reinforcement Learning for Research') प्रस्तुत किया। [1]

## स्रोत

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. प्रकाशित 2026-12-21. https://arxiv.org/abs/2612.35149 (जांचा गया 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. प्रकाशित 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (जांचा गया 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). प्रकाशित 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (जांचा गया 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. प्रकाशित 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (जांचा गया 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. प्रकाशित 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (जांचा गया 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (जांचा गया 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (जांचा गया 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (जांचा गया 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (जांचा गया 2026-12-25; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Hydra 1 Flash (Perplexity)." संस्करण dafc51bb, 2026-12-25. https://mimirwiki.com/hi/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/hi/wiki/hydra-1-flash](https://mimirwiki.com/hi/wiki/hydra-1-flash)
