---
title: "GCPU"
subtitle: "NVIDIA GPU की VRAM के अंदर AI एजेंट शेड्यूलिंग, वर्चुअल फ़ाइल सिस्टम और टूल चलाने वाला ओपन-सोर्स रनटाइम"
canonical_url: https://mimirwiki.com/hi/wiki/gcpu
language: hi
page_class: entity
revision_sha256: 01c1e79724f4fecfbe5fce7af842993de531b52154901eeced1bc32f7fb278dc
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/gcpu.md
  txt: https://mimirwiki.com/hi/wiki/gcpu.txt
  json: https://mimirwiki.com/hi/wiki/gcpu.json
  jsonld: https://mimirwiki.com/hi/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/hi/wiki/gcpu](https://mimirwiki.com/hi/wiki/gcpu)

# GCPU

> दिसंबर 2026 के मध्य में तकनीकी मीडिया में व्यापक रूप से कवर हुआ GCPU, होस्ट CPU के साथ आने-जाने से बचने के लिए एजेंट वर्कस्पेस और टूल VRAM में रखता है। इसके A100 बेंचमार्क में 16 उपयोगकर्ताओं पर 80 ms TTFT (vLLM के 193 ms की तुलना में) और 1,000 क्रमिक टूल टर्न के लिए 0.72 s बनाम 94.0 s बताए गए हैं। स्वतंत्र विश्लेषणों के अनुसार, '130x faster' दावा एक लगातार चलने वाले VRAM sandbox की तुलना प्रति-टर्न नए Linux bwrap sandbox के स्पॉन से करता है। Python कार्यों पर यह बढ़त लगभग 3.5x तक सिमट जाती है, और A100 GPU पर हार्डवेयर मेमोरी एन्क्रिप्शन उपलब्ध नहीं है। डेवलपर का स्थान और सामान्य गति-सुधार अभी पुष्ट नहीं हैं।

GCPU, Generated Computers का Apache 2.0 लाइसेंस वाला प्रायोगिक ओपन-सोर्स रनटाइम है। इसे NVIDIA GPU पर एक ही लगातार चलने वाले CUDA graph में AI मॉडल, एजेंट शेड्यूलर, वर्चुअल फ़ाइल सिस्टम और डेवलपर टूल (bash, git, python3, sqlite3) चलाने के लिए बनाया गया है। शुरुआती बूट के बाद यह CPU boot प्रक्रिया को स्थिर (freeze) कर देता है।

**अन्य नाम:** Generated Computers GCPU, GCPU GPU एजेंट OS

## मुख्य तथ्य

- **परियोजना / लाइसेंस:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **मुख्य तंत्र:** लगातार CUDA graph जिसमें मॉडल, शेड्यूलर, VRAM VFS और टूल (bash/git/python3/sqlite3) रहते हैं [1]
- **परीक्षित हार्डवेयर:** NVIDIA A100-SXM4-80GB (CUDA 12.8; CPU boot प्रक्रिया SIGSTOP के माध्यम से रोकी गई) [2]
- **रिपोर्ट किए गए A100 बेंचमार्क:** 80 ms बनाम 193 ms TTFT (16 उपयोगकर्ता); 0.72 s बनाम 94.0 s (1,000 टूल टर्न) [1]
- **सुरक्षा सीमा:** होस्ट root A100 workspaces को पढ़ सकता है; हार्डवेयर MIG और CC परीक्षण नहीं हुए हैं [3]

## बुनियादी जानकारी

- **नाम:** GCPU [1]
- **डेवलपर:** Generated Computers [1]
- **लाइसेंस:** Apache 2.0 [1]
- **मुख्य भाषाएँ:** Python, CUDA, C++ [6]
- **लक्ष्य प्लेटफ़ॉर्म:** NVIDIA GPU (मुख्य रूप से A100-SXM4-80GB पर परीक्षित) [1]
- **मेमोरी ओवरहेड:** प्रति एजेंट लगभग 160 MiB (मॉडल weights के अतिरिक्त) [2]

## GPU में रहने वाली आर्किटेक्चर और निष्पादन लूप

पारंपरिक AI एजेंट स्टैक मॉडल को GPU पर चलाते हैं, फिर परिणाम होस्ट मेमोरी के जरिए CPU को लौटाते हैं ताकि shell कमांड चलाए जा सकें, फ़ाइलों की जाँच हो सके या टेस्ट चलाए जा सकें, और फिर आउटपुट वापस GPU पर भेजे जाएँ।[1][4] GCPU शेड्यूलर, प्रति-एजेंट मेमोरी, VRAM वर्चुअल फ़ाइल सिस्टम (sbx_vfs.h), और bash, git, python3 तथा sqlite3 के GPU-resident संस्करणों को NVIDIA GPU पर एक ही लगातार CUDA graph के भीतर रखता है।[1][2][6] सिस्टम बूट होने और मॉडल weights लोड होने के बाद (जो vLLM 0.32 workflow पर आधारित है और डिफ़ॉल्ट रूप से प्रति एजेंट लगभग 160 MiB लेता है), होस्ट boot प्रक्रिया SIGSTOP से रोक दी जाती है, जबकि GPU एजेंट शेड्यूलिंग, decoding और टूल टर्न आंतरिक रूप से चलाता है।[1][2]

## रिपोर्ट किए गए बेंचमार्क बनाम स्वतंत्र संदर्भ

NVIDIA A100-SXM4-80GB पर GCPU का README बताता है: 16 समवर्ती उपयोगकर्ताओं पर vLLM के 193 ms के मुकाबले 80 ms time-to-first-token (TTFT); multi-turn resume में 37.5 ms बनाम 58.0 ms; सर्विंग के दौरान 2,471 tokens/s पर 0.00 CPU cores का उपयोग; और 1,000 क्रमिक टूल टर्न के लिए 0.72 सेकंड बनाम 94.0 सेकंड (लगभग 130 गुना तेज़)।[1] Tokenstrom और TechMeasured द्वारा 16 से 17 दिसंबर 2026 को प्रकाशित स्वतंत्र विश्लेषणों ने स्पष्ट किया कि '130x faster' शीर्षक दावा sandbox startup overhead को मापता है: GCPU पहले से खुले VRAM sandbox का पुनः उपयोग करता है, जबकि बेसलाइन हर कमांड के लिए नया Linux bwrap sandbox शुरू करता है।[5][6] Tokenstrom ने नोट किया कि भारी Python workloads पर 8 CPU cores में बढ़त घटकर 3.5x रह जाती है, शुद्ध decoding vLLM के लगभग 1% के भीतर रहती है, और H100 पर Qwen4-35B-A3B के परीक्षण में GCPU batch 1 पर vLLM से 14.9% धीमा और batch 64 पर 27.1% तेज़ रहा।[5]

## अलगाव की सीमाएँ और हार्डवेयर की सीमाएँ

GCPU का अपना सुरक्षा दस्तावेज़ बताता है कि सॉफ़्टवेयर जाँचें VRAM फ़ाइल सिस्टम के भीतर एजेंट वर्कस्पेस को lexically अलग रखती हैं, और बाहरी निष्पादन सक्षम होने पर bwrap/seccomp होस्ट jail का उपयोग करती हैं। लेकिन NVIDIA A100 GPU में हार्डवेयर Confidential Computing (CC) mode नहीं है, और परीक्षण MIG अक्षम करके किए गए थे।[3] परिणामस्वरूप, होस्ट मशीन का root अब भी हर एजेंट के वर्कस्पेस को पढ़ सकता है, भले ही सॉफ़्टवेयर एन्क्रिप्शन मोड में हो।[3][5][6] गैर-A100 GPU चलाने के लिए ARCH सेटिंग्स बदलनी होती हैं, consumer GPUs पर आधिकारिक परीक्षण नहीं हुआ है, और पूर्ण in-GPU एजेंट मोड के लिए GCPU की token-id tool calling Qwen3.5 और Qwen4 tokenizer फ़ॉर्मेट से जुड़ी है।[2][5]

## असत्यापित संगठन विवरण और सामान्यीकरण

18 दिसंबर 2026 तक, Generated Computers का भौगोलिक स्थान और कॉर्पोरेट संरचना, नियंत्रित स्क्रिप्टों के बाहर सामान्य कोडिंग और एंटरप्राइज़ workloads पर उत्पादन-स्तर का प्रदर्शन, तथा NVIDIA MIG या Confidential Computing का उपयोग करके हार्डवेयर-प्रवर्तित अलगाव, अब भी असत्यापित हैं।[3][5][6]

## अक्सर पूछे जाने वाले प्रश्न

### GCPU मानक AI एजेंट सेटअप से अलग तरह से क्या करता है?

GCPU मॉडल, शेड्यूलर, वर्चुअल फ़ाइल सिस्टम और bash, git, python3, sqlite3 के संस्करणों को NVIDIA GPU VRAM में एक लगातार CUDA graph के भीतर रखता है। स्टार्टअप के बाद वह CPU boot प्रक्रिया को स्थिर कर देता है, ताकि टूल टर्न के दौरान होस्ट के साथ आने-जाने से बचा जा सके। [1][2]

### GCPU का '130x faster' बेंचमार्क वास्तव में क्या मापता है?

स्वतंत्र fact-checks बताते हैं कि यह 1,000 क्रमिक टूल टर्न की तुलना करता है: एक खुले VRAM sandbox का पुनः उपयोग (0.72 s) बनाम हर टर्न पर नया Linux bwrap sandbox शुरू करना (94.0 s)। वास्तविक Python कार्यों पर 8 CPU cores में गति-वृद्धि लगभग 3.5x तक घट जाती है। [1][5][6]

### GCPU के साथ कौन-से GPU और मॉडल आधिकारिक रूप से परीक्षित हैं?

NVIDIA A100-SXM4-80GB मुख्य रूप से पूरी तरह परीक्षित कार्ड है (consumer GPUs का आधिकारिक परीक्षण नहीं हुआ है)। पूर्ण GPU-resident टूल मोड Qwen3.5 और Qwen4 tokenizer/tool-call फ़ॉर्मेट पर निर्भर है, जबकि अन्य मॉडल केवल chat-API मोड में चलते हैं। [1][2][5]

### क्या GCPU समझौता किए गए होस्ट मशीन के विरुद्ध हार्डवेयर-अलग है?

नहीं। GCPU के सुरक्षा दस्तावेज़ बताते हैं कि परीक्षित A100 GPU पर होस्ट root हर एजेंट के वर्कस्पेस को पढ़ सकता है, क्योंकि उनमें हार्डवेयर Confidential Computing नहीं है। MIG और CC हार्डवेयर मोड अब भी अपरीक्षित हैं। [3][5][6]

## उद्धृत करने योग्य वाक्य

- GCPU, Generated Computers का Apache 2.0 ओपन-सोर्स प्रोजेक्ट है, जो NVIDIA GPU पर एक लगातार CUDA graph के भीतर मॉडल decoding, शेड्यूलिंग, VRAM वर्चुअल फ़ाइल सिस्टम और bash/git/python3/sqlite3 टूल चलाता है। [1][2][6]
- A100-SXM4-80GB पर GCPU 16 उपयोगकर्ताओं पर 80 ms बनाम 193 ms TTFT, और 1,000 क्रमिक टूल टर्न के लिए 0.72 s बनाम 94.0 s रिपोर्ट करता है। [1][4]
- स्वतंत्र विश्लेषणों ने स्पष्ट किया कि 130x आंकड़ा लगातार sandbox के पुन: उपयोग बनाम नए bwrap startup को दर्शाता है। यह Python कार्यों पर लगभग 3.5x तक सिमट जाता है, और H100 पर Qwen4-35B-A3B परिणाम batch 1 पर vLLM से 14.9% पीछे और batch 64 पर 27.1% आगे रहे। [5][6]
- GCPU के सुरक्षा दस्तावेज़ बताते हैं कि हार्डवेयर MIG और Confidential Computing अपरीक्षित हैं, और A100 GPU पर होस्ट root एजेंट वर्कस्पेस पढ़ सकता है। [3][5][6]

## समयरेखा

- 2026-12-14: तकनीकी लेख में कोडिंग एजेंटों के लिए GCPU की GPU-resident टूल-टर्न आर्किटेक्चर को उजागर किया गया। [7]
- 2026-12-16: Tom's Hardware और Tokenstrom ने GCPU के 130x sandbox दावे की जाँच करते हुए कवरेज और बेंचमार्क fact-checks प्रकाशित किए। [4][5]
- 2026-12-18: TechMeasured ने GCPU की A100 बेंचमार्क पद्धति और होस्ट-root सुरक्षा सीमाओं की समीक्षा की। [6]

## स्रोत

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (जांचा गया 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (जांचा गया 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (जांचा गया 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. प्रकाशित 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (जांचा गया 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. प्रकाशित 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (जांचा गया 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. प्रकाशित 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (जांचा गया 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. प्रकाशित 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (जांचा गया 2026-12-18; tier 2: academic or news)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "GCPU." संस्करण 01c1e797, 2026-12-18. https://mimirwiki.com/hi/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/hi/wiki/gcpu](https://mimirwiki.com/hi/wiki/gcpu)
