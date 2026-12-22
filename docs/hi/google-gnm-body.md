---
title: "Google GNM Body (गूगल जीएनएम बॉडी)"
subtitle: "Google के GNM पारिस्थितिकी तंत्र में Apache 2.0 लाइसेंस वाला पूर्वावलोकन (preview) 3D पैरामीट्रिक पूर्ण-शरीर मानव मॉडल"
canonical_url: https://mimirwiki.com/hi/wiki/google-gnm-body
language: hi
page_class: entity
revision_sha256: a50c7601557a63809f91f622787684b5cbd5ee880b08ed569c9552635d35a0d7
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/hi/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/hi/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/hi/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  ar: https://mimirwiki.com/ar/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/hi/wiki/google-gnm-body](https://mimirwiki.com/hi/wiki/google-gnm-body)

# Google GNM Body (गूगल जीएनएम बॉडी)

> GNM पारिस्थितिकी तंत्र (उच्चारण 'genome' जैसा) का हिस्सा, GNM Body 352 अलग-अलग पहचान आयामों (61 कंकाल अक्षीय स्केल मोड और 291 सतह व भाग मोड) को GNM Head के 383-आयामी चेहरे के भाव स्थान और 88-जोड़ वाले प्रक्रियात्मक स्विंग-ट्विस्ट लीनियर ब्लेंड स्किनिंग (LBS) रिग के साथ जोड़ता है। यह NumPy, JAX, PyTorch और TensorFlow पर Python 3.12+ के साथ मूल रूप से चलता है (3.13 पर परीक्षण किया गया)। इस प्रारंभिक पूर्वावलोकन में प्रशिक्षित पोज़ करेक्टिव शामिल नहीं हैं, जिन्हें Google बाद में API बदले बिना जोड़ने की योजना बना रहा है।

Google GNM Body (Generative aNthropometric Model of the Human Body) एक ओपन-सोर्स, विशुद्ध रूप से रैखिक (purely linear), अवकलनीय (differentiable) 3D पैरामीट्रिक पूर्ण-शरीर मानव मेश मॉडल है, जिसे Google ने 21 दिसंबर 2026 को Apache 2.0 लाइसेंस के तहत पूर्वावलोकन रूप में जारी किया। यह 37,105 शीर्षों (vertices) वाली एक ही टोपोलॉजी में शरीर, सिर, चेहरा, आँखें, दाँत, जीभ और जोड़दार हाथों को एकीकृत करता है।

**अन्य नाम:** GNM Body, मानव शरीर का जनरेटिव एंथ्रोपोमेट्रिक मॉडल (Generative aNthropometric Model of the Human Body), google/GNM

## मुख्य तथ्य

- **पूर्वावलोकन रिलीज़:** 21 दिसंबर 2026 (v4.0) [4]
- **लाइसेंस:** Apache 2.0 [6]
- **मेश टोपोलॉजी:** 37,105 शीर्ष / 74,000 त्रिभुज [3]
- **पहचान / भाव आयाम:** 352 पहचान आयाम / 383 भाव आयाम [3]
- **बैकएंड और Python:** NumPy, JAX, PyTorch, TF (Python 3.12+) [3]

## बुनियादी जानकारी

- **नाम:** Google GNM Body (पूर्वावलोकन) [1]
- **विकासकर्ता:** Google [8]
- **पारिस्थितिकी तंत्र:** GNM ('genome' जैसा उच्चारण) [2]
- **लाइसेंस:** Apache 2.0 (वाणिज्यिक और शोध दोनों) [6]
- **टेम्पलेट ऊँचाई:** 1.708 मीटर (ज़मीन पर टिका A-पोज़) [3]
- **शीर्ष / फलक:** 37,105 शीर्ष; 37,000 चतुर्भुज / 74,000 त्रिभुज [3]
- **रिग:** 64 नियंत्रण + 24 ट्विस्ट सहायक = 88 LBS जोड़ [3]
- **GitHub स्टार (22 दिसंबर तक):** 8,092 स्टार / 726 फ़ोर्क [8]

## Google GNM Body का अवलोकन और पारिस्थितिकी तंत्र

**Google GNM Body**, **GNM** (Generative aNthropometric Model, उच्चारण `/ˈdʒiː.noʊm/`, *genome* जैसा) का विस्तार है, जो Google का ओपन-सोर्स पैरामीट्रिक 3D मानव मॉडल और धारणा उपकरणों का पारिस्थितिकी तंत्र है। यह `google/GNM` पर **Apache 2.0** के तहत होस्ट है (वाणिज्यिक और गैर-वाणिज्यिक दोनों उपयोग के लिए निःशुल्क)।[2][4][6] रिपॉज़िटरी के पहले के मील के पत्थरों में 28 जुलाई 2026 को **GNM Head** तकनीकी रिपोर्ट (`arXiv:2607.23687`) और 17 दिसंबर 2026 को **GNM Prediction** (मोनोकुलर हेड अनुमान और फिटिंग) शामिल हैं, जिसके बाद 21 दिसंबर 2026 को **GNM Body** पूर्वावलोकन आया।[4][5]

वज़न Hugging Face (`google/gnm-v4`) पर वितरित किए जाते हैं, जिन्हें `GNMVariant.BODY` चयनकर्ता के साथ `GNMVariant.HEAD` के साथ उपयोग किया जाता है।[7] हालांकि दोनों मॉडल एक ही API और 383-आयामी चेहरे के भाव स्थान को साझा करते हैं, **Head और Body के पहचान गुणांक एक-दूसरे की जगह उपयोग नहीं किए जा सकते**।[1][7] 22 दिसंबर 2026 तक, `google/GNM` रिपॉज़िटरी (23 मार्च 2026 को बनी) पर **8,092 स्टार** और **726 फ़ोर्क** थे।[8]

## Google GNM Body आकार स्थान और रिगिंग

GNM Body एक ही **37,105-शीर्ष** मेश (37,000 चतुर्भुज / 74,000 त्रिभुज) का उपयोग करता है, जो पूरी त्वचा, हाथ, नेत्र गोलक, दाँत/मसूड़े और जीभ को कवर करता है, और इसकी शून्य-पैरामीटर ज़मीन पर टिकी A-पोज़ ऊँचाई **1.708 मीटर** है।[3] इसका विशुद्ध रैखिक सूत्रीकरण शून्य न्यूरल लेयर रखता है और **352 पहचान आयामों** को **383 चेहरे के भाव आयामों** से अलग करता है:[1][3]

| उप-स्थान | आयाम | दायरा |
| --- | --- | --- |
| कंकाल स्केल (`skel_*`) | 61 | प्रति हड्डी अक्षीय स्केल (धड़/गर्दन/सिर के 5, बाँह/हाथ/उँगली के 48, पैर/पंजा/पैर की उँगली के 8) |
| अवशिष्ट शरीर पहचान (`body_000..099`) | 100 | निश्चित कंकाल पर कोमल-ऊतक और निर्माण विकृतियाँ |
| सिर पहचान डेल्टा | 183 | चेहरा/सिर (100), दाँत और मसूड़े (80), नेत्र गोलक (3) |
| हाथ पहचान डेल्टा (`hand_000..007`) | 8 | द्विपक्षीय ऑर्थोगोनल हाथ मोड |
| चेहरे के भाव (Head के साथ साझा) | 383 | बायीं/दायीं आँखें (प्रत्येक 100), निचला चेहरा (150), जीभ (32), पुतली (1) |

संचलन (**195 DoF**, यानी स्वतंत्रता की कोटियाँ) के लिए, GNM Body **64 हड्डी-संरेखित नियंत्रण जोड़ों** को **24 प्रक्रियात्मक स्विंग-ट्विस्ट सहायक जोड़ों** के साथ जोड़ता है (कुल **88 LBS जोड़**), ताकि अंगों के मरोड़ पर कैंडी-रैपर कोलैप्स (candy-wrapper collapse) कम हो।[1][3] एक 61 × 61 `skeletal_pca_mapping` मैट्रिक्स डेवलपर्स को मानक सामान्य लेटेंट्स से सहसंबद्ध मानव अनुपात का नमूना लेने, या व्यक्तिगत हड्डी की लंबाई सीधे संपादित करने देता है।[3]

## Google GNM Body पूर्वावलोकन सीमाएँ और सेटअप

GNM Body गाइड **Python 3.12+** निर्दिष्ट करता है (मुख्य पारिस्थितिकी तंत्र पृष्ठ **Python 3.13** पर परीक्षण का उल्लेख करता है), और बैच आयामों के साथ मूल **NumPy, JAX, PyTorch और TensorFlow** बैकएंड प्रदान करता है।[2][3]

Google ने परियोजना पृष्ठ पर एक स्पष्ट **मॉडल पूर्वावलोकन अस्वीकरण** शामिल किया है: इस प्रारंभिक रिलीज़ में **प्रशिक्षित पोज़ करेक्टिव नहीं हैं** और यह 88-जोड़ वाले स्विंग-ट्विस्ट रिग के साथ केवल लीनियर ब्लेंड स्किनिंग (LBS) पर निर्भर है।[1] Google का कहना है कि प्रशिक्षित पोज़ करेक्टिव भविष्य की रिलीज़ में **API बदले बिना** आएंगे, ताकि शुरुआती उपयोगकर्ता आसानी से अपग्रेड कर सकें।[1]

## Google GNM Body की अपुष्ट बातें

22 दिसंबर 2026 तक, आधिकारिक दस्तावेज़ीकरण में **प्रशिक्षित पोज़ करेक्टिव की रिलीज़ तिथि**, GNM Head Prediction जैसा **पूर्ण-शरीर धारणा/फिटिंग मॉडल**, या GNM Body की SMPL-X या MHR जैसे तृतीय-पक्ष पैरामीट्रिक शरीर मॉडलों से तुलना करने वाले **मात्रात्मक सटीकता बेंचमार्क** का उल्लेख नहीं है।[1][4][5]

## अक्सर पूछे जाने वाले प्रश्न

### Google GNM Body क्या है?

Google GNM Body एक ओपन-सोर्स, अवकलनीय 3D पैरामीट्रिक पूर्ण-शरीर मानव मॉडल है, जिसे 21 दिसंबर 2026 को पूर्वावलोकन रूप में जारी किया गया। यह Apache 2.0 लाइसेंस के तहत शरीर, चेहरा, हाथ, दाँत, आँखें और जीभ को एक ही 37,105-शीर्ष मेश में जोड़ता है। [3][4]

### क्या GNM Head के पहचान गुणांक सीधे GNM Body में उपयोग किए जा सकते हैं?

नहीं। हालांकि GNM Body, GNM Head के समान API और 383-आयामी चेहरे के भाव स्थान को साझा करता है, इसका पहचान स्थान स्वतंत्र है और पहचान गुणांक एक-दूसरे की जगह उपयोग नहीं किए जा सकते। [1][7]

### GNM Body पूर्वावलोकन अस्वीकरण किस बारे में चेतावनी देता है?

पूर्वावलोकन में प्रशिक्षित पोज़ करेक्टिव शामिल नहीं हैं (शून्य न्यूरल लेयर) और यह 88-जोड़ वाले स्विंग-ट्विस्ट रिग के साथ लीनियर ब्लेंड स्किनिंग का उपयोग करता है। Google बाद में API तोड़े बिना प्रशिक्षित पोज़ करेक्टिव जोड़ने की योजना बना रहा है। [1][3]

### कौन-से मशीन लर्निंग फ्रेमवर्क और Python संस्करण समर्थित हैं?

GNM Body मूल NumPy, JAX, PyTorch और TensorFlow बैकएंड प्रदान करता है और Python 3.12+ की आवश्यकता है (Python 3.13 पर परीक्षण किया गया)। [2][3]

### क्या GNM Body वाणिज्यिक परियोजनाओं के लिए अनुमत है?

हाँ। `google/GNM` रिपॉज़िटरी और Hugging Face v4.0 रिलीज़ अनुमति देने वाले Apache 2.0 लाइसेंस के तहत हैं, जो शोध और वाणिज्यिक दोनों अनुप्रयोगों को कवर करता है। [2][6][7]

## उद्धृत करने योग्य वाक्य

- Google ने 21 दिसंबर 2026 को Apache 2.0 लाइसेंस वाले google/GNM रिपॉज़िटरी में GNM Body पूर्वावलोकन जारी किया। [4][6]
- GNM Body पूर्ण शरीर, हाथ, आँखें, दाँत/मसूड़े और जीभ को एक ही 37,105-शीर्ष (74,000-त्रिभुज) मेश में दर्शाता है, जिसका 1.708 मीटर A-पोज़ टेम्पलेट है। [3]
- यह मॉडल 352 पहचान आयामों (61 कंकाल, 100 शरीर, 183 सिर, 8 हाथ) को GNM Head के साझा 383 चेहरे-भाव आयामों से अलग करता है। [1][3]
- पोज़ संचलन 64 हड्डी-संरेखित नियंत्रण जोड़ों और 24 प्रक्रियात्मक स्विंग-ट्विस्ट सहायक जोड़ों (88 LBS जोड़, 195 DoF) का उपयोग करता है। [3]
- पूर्वावलोकन प्रशिक्षित पोज़ करेक्टिव के बिना आता है और लीनियर ब्लेंड स्किनिंग पर निर्भर है; Google बाद में API बदले बिना पोज़ करेक्टिव जोड़ने की योजना बना रहा है। [1]
- GNM Body Python 3.12+ (3.13 पर परीक्षित) पर NumPy, JAX, PyTorch और TensorFlow का समर्थन करता है। [2][3]

## समयरेखा

- 2026-03-23: google/GNM GitHub रिपॉज़िटरी बनाई गई। [8]
- 2026-07-28: GNM Head के लिए आधिकारिक तकनीकी रिपोर्ट जारी हुई (arXiv:2607.23687)। [4]
- 2026-12-17: GNM Head के लिए GNM Prediction धारणा स्टैक जारी हुआ। [4][5]
- 2026-12-21: v4.0 वज़न के साथ GNM Body पूर्वावलोकन Apache 2.0 के तहत जारी हुआ और Hugging Face पर उपलब्ध हुआ। [4][7]

## स्रोत

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (जांचा गया 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (जांचा गया 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (जांचा गया 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (जांचा गया 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (जांचा गया 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (जांचा गया 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (जांचा गया 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (जांचा गया 2026-12-22; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Google GNM Body (गूगल जीएनएम बॉडी)." संस्करण a50c7601, 2026-12-22. https://mimirwiki.com/hi/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/hi/wiki/google-gnm-body](https://mimirwiki.com/hi/wiki/google-gnm-body)
