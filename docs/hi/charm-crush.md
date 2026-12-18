---
title: "Crush (Charm)"
subtitle: "Charmbracelet का क्रॉस-प्लेटफ़ॉर्म टर्मिनल AI कोडिंग एजेंट जो कई LLM, LSP और MCP को सपोर्ट करता है"
canonical_url: https://mimirwiki.com/hi/wiki/charm-crush
language: hi
page_class: entity
revision_sha256: 9fa54bf147ab106ddc979750697ebbce3dd6018a271714c7e071c093abf053eb
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/charm-crush.md
  txt: https://mimirwiki.com/hi/wiki/charm-crush.txt
  json: https://mimirwiki.com/hi/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/hi/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/hi/wiki/charm-crush](https://mimirwiki.com/hi/wiki/charm-crush)

# Crush (Charm)

> macOS, Linux, Windows, Android और BSD सिस्टम के लिए स्टैटिकली लिंक्ड बाइनरी के रूप में वितरित Crush डिफ़ॉल्ट रूप से टर्मिनल यूज़र इंटरफ़ेस (TUI) में चलता है और हेडलेस ऑटोमेशन, सत्र के बीच मॉडल बदलने तथा प्रति-प्रोजेक्ट सत्रों का समर्थन करता है। 10 दिसंबर 2026 UTC को v1.0.0 के रूप में जारी Crush ने FSL-1.1-MIT लाइसेंस के तहत कीबोर्ड नियंत्रण सौंपने (ctrl+t) की सुविधा वाला इंटरैक्टिव टर्मिनल पैनल, अंतिम हिस्से को सुरक्षित रखने वाला कॉन्टेक्स्ट कॉम्पैक्शन और एक समर्पित दस्तावेज़ीकरण साइट जोड़ी है।

Crush, Charmbracelet, Inc. द्वारा विकसित एक टर्मिनल-आधारित AI कोडिंग एजेंट है जो डेवलपर द्वारा चुने गए लार्ज लैंग्वेज मॉडल (LLM), लैंग्वेज सर्वर प्रोटोकॉल (LSP) और मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) टूल को सीधे स्थानीय कोडबेस और शेल वर्कफ़्लो से जोड़ता है।

**अन्य नाम:** Crush, Charm Crush, charmbracelet/crush

## मुख्य तथ्य

- **डेवलपर:** Charmbracelet, Inc. [6]
- **v1.0.0 रिलीज़:** 10 दिसंबर 2026 (15:43 UTC) [1]
- **लाइसेंस:** FSL-1.1-MIT (2 वर्ष बाद MIT) [6]
- **एक्सटेंशन:** LSP, MCP (http/stdio/sse), Channels [2]
- **प्लेटफ़ॉर्म:** macOS, Linux, Windows, BSD, Android [2]

## बुनियादी जानकारी

- **डेवलपर:** Charmbracelet, Inc. [6]
- **श्रेणी:** टर्मिनल AI कोडिंग एजेंट (TUI / CLI) [1]
- **संस्करण 1.0.0:** 10 दिसंबर 2026 UTC [1]
- **लाइसेंस:** FSL-1.1-MIT [6]
- **मॉडल समर्थन:** मल्टी-मॉडल; OpenAI/Anthropic API [2]
- **दस्तावेज़ीकरण:** crush.charm.land [1]

## मुख्य डिज़ाइन और इकोसिस्टम

Charm टर्मिनल इकोसिस्टम पर निर्मित Crush एक स्टैटिकली लिंक्ड टर्मिनल-आधारित कोडिंग एजेंट है जो डिफ़ॉल्ट रूप से पूर्ण टर्मिनल यूज़र इंटरफ़ेस (TUI) में चलता है और हेडलेस मोड में भी चल सकता है।[1][2] डेवलपर्स को किसी एक मॉडल प्रदाता तक सीमित करने के बजाय Crush कई LLM प्रदाताओं और कस्टम OpenAI या Anthropic संगत API का समर्थन करता है, जिससे उपयोगकर्ता संवाद का संदर्भ बनाए रखते हुए सत्र के बीच में मॉडल बदल सकते हैं और प्रत्येक प्रोजेक्ट के लिए कई सत्र चला सकते हैं।[2][3]

Crush कोड विश्लेषण के लिए लैंग्वेज सर्वर प्रोटोकॉल (LSP) को एकीकृत करता है, `http`, `stdio` और `sse` के माध्यम से मॉडल कॉन्टेक्स्ट प्रोटोकॉल (MCP) सर्वर द्वारा क्षमताओं का विस्तार करता है, और Claude Channels के ज़रिए सत्रों में रीयल-टाइम इवेंट पुश का समर्थन करता है।[2] इसका मुख्य समर्थन macOS, Linux, Windows (PowerShell और WSL), Android, FreeBSD, OpenBSD और NetBSD तक फैला है, और इसके पैकेज Homebrew, npm, Winget, Arch AUR, FreeBSD pkg और `go install` के माध्यम से उपलब्ध हैं।[2][7]

## संस्करण 1.0.0: इंटरैक्टिव टर्मिनल और कॉम्पैक्शन

10 दिसंबर 2026 (15:43 UTC) को जारी Crush v1.0.0 ने एक समर्पित दस्तावेज़ीकरण साइट (`crush.charm.land`) और संपादक के ऊपर डॉक किया गया एक इंटरैक्टिव टर्मिनल पेश किया।[1][3] पहले के गैर-इंटरैक्टिव कमांड निष्पादन के विपरीत, जो प्रॉम्प्ट पर रुक सकता था, इंटरैक्टिव टर्मिनल एजेंट को उपयोगकर्ता की निगरानी में `git commit`, Python REPL, `gh auth login` या पूर्ण-स्क्रीन TUI जैसे प्रोग्राम चलाने की अनुमति देता है, या पासवर्ड, 2FA कोड अथवा कमिट संदेश दर्ज करने के लिए `ctrl+t` के ज़रिए कीबोर्ड नियंत्रण उपयोगकर्ता को सौंपकर फिर से एजेंट को वापस दे सकता है।[1]

संस्करण 1.0.0 ने लंबे सत्रों के लिए कॉन्टेक्स्ट कॉम्पैक्शन को भी नया रूप दिया है: Crush सबसे हालिया बातचीत को शब्दशः सुरक्षित रखता है (जिसे `compaction tail-tokens` के माध्यम से कॉन्फ़िगर किया जा सकता है, डिफ़ॉल्ट रूप से कॉन्टेक्स्ट विंडो का 15%), केवल पहले के संदेशों का सारांश बनाता है, पुराने टूल आउटपुट को छोटा करता है, पूर्ण प्रतिलिपि को स्थानीय फ़ाइल में सहेजते हुए एक सारांश कार्ड दिखाता है और वैकल्पिक क्रॉस-कॉम्पैक्शन मेमोरी (`observe-memory`) प्रदान करता है।[1][4]

## टूल अनुमतियाँ और लाइसेंसिंग

डिफ़ॉल्ट रूप से Crush टूल चलाने से पहले उपयोगकर्ता से स्वीकृति मांगता है, और कॉन्फ़िगरेशन विकल्पों के माध्यम से अनुमति व्यवहार को समायोजित किया जा सकता है ताकि टीमें और व्यक्तिगत उपयोगकर्ता स्वचालन व सुरक्षा के बीच संतुलन बना सकें।[4][5]

Crush v1.0.0 को Charmbracelet, Inc. के कॉपीराइट 2025-2026 के साथ Functional Source License, Version 1.1, MIT Future License (`FSL-1.1-MIT`) के तहत वितरित किया जाता है।[6] FSL-1.1-MIT के अंतर्गत प्रत्येक जारी संस्करण अपनी रिलीज़ तिथि के दो वर्ष बाद अतिरिक्त रूप से MIT लाइसेंस के तहत लाइसेंस प्राप्त हो जाता है।[6]

## अपुष्ट प्रदर्शन कारक

आधिकारिक रिलीज़ नोट्स और दस्तावेज़ Crush की संरचना, कॉन्फ़िगरेशन विकल्पों और क्रॉस-प्लेटफ़ॉर्म इंस्टॉलेशन विधियों का वर्णन करते हैं।[1][2][4][7] 13 दिसंबर 2026 तक, विभिन्न ऑपरेटिंग सिस्टम और जुड़े हुए LLM प्रदाताओं के बीच स्वतंत्र कार्य-पूर्णता बेंचमार्क, साथ ही बड़े मल्टी-फ़ाइल कोडबेस पर टेल-संरक्षण कॉम्पैक्शन के मात्रात्मक प्रभाव की पुष्टि नहीं हुई है।[1][4]

## अक्सर पूछे जाने वाले प्रश्न

### Charm का Crush क्या है?

Crush, Charmbracelet द्वारा विकसित एक टर्मिनल-आधारित AI कोडिंग एजेंट है जो macOS, Linux, Windows, Android और BSD पर डेवलपर द्वारा चुने गए LLM, LSP और MCP सर्वर को स्थानीय कोडबेस से जोड़ता है। [1][2]

### Crush v1.0.0 में इंटरैक्टिव टर्मिनल कैसे काम करता है?

Crush v1.0.0 संपादक के ऊपर डॉक किया गया एक वास्तविक इंटरैक्टिव टर्मिनल जोड़ता है जहाँ एजेंट git commit या gh auth login जैसे इंटरैक्टिव प्रोग्राम चला सकता है और उपयोगकर्ता कीबोर्ड नियंत्रण लेने या वापस करने के लिए कभी भी ctrl+t दबा सकते हैं। [1]

### Crush लंबे कोडिंग सत्रों को कैसे संभालता है?

v1.0.0 में इसका कॉम्पैक्शन बातचीत के सबसे हालिया हिस्से को शब्दशः रखता है (डिफ़ॉल्ट रूप से कॉन्टेक्स्ट विंडो का 15%), पहले के दौरों का सारांश बनाता है, पुराने टूल आउटपुट को छोटा करता है और पूरी प्रतिलिपि को एक फ़ाइल में सहेजता है। [1][4]

### Crush v1.0.0 किस लाइसेंस का उपयोग करता है?

Crush v1.0.0, Functional Source License 1.1 with MIT Future License (FSL-1.1-MIT) का उपयोग करता है, जिसके तहत प्रत्येक जारी संस्करण रिलीज़ के दो साल बाद अतिरिक्त रूप से MIT शर्तों की अनुमति देता है। [6]

## उद्धृत करने योग्य वाक्य

- Charmbracelet ने 10 दिसंबर 2026 (15:43 UTC) को एक स्टैटिकली लिंक्ड क्रॉस-प्लेटफ़ॉर्म टर्मिनल AI कोडिंग एजेंट के रूप में Crush v1.0.0 जारी किया। [1][2]
- Crush v1.0.0 ने संपादक के ऊपर डॉक किया गया एक इंटरैक्टिव टर्मिनल पेश किया जिसमें कोडिंग एजेंट और उपयोगकर्ता के बीच ctrl+t के माध्यम से कीबोर्ड नियंत्रण हस्तांतरण की सुविधा है। [1]
- Crush कई प्रदाताओं के बीच सत्र के मध्य मॉडल बदलने, LSP संदर्भ, MCP सर्वर (http, stdio, sse) और अंतिम हिस्सा सुरक्षित रखने वाले सत्र कॉम्पैक्शन का समर्थन करता है। [1][2][4]
- Crush v1.0.0, FSL-1.1-MIT के तहत लाइसेंस प्राप्त है, जो किसी संस्करण के प्रकाशन के दो वर्ष बाद उसे MIT लाइसेंस की शर्तें प्रदान करता है। [6]

## समयरेखा

- 2026-12-10: Charmbracelet ने GitHub पर Crush v1.0.0 (15:43 UTC) जारी किया, जिसमें इंटरैक्टिव टर्मिनल, टेल-संरक्षण कॉम्पैक्शन और crush.charm.land दस्तावेज़ीकरण साइट की शुरुआत की गई। [1][3]

## स्रोत

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). प्रकाशित 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (जांचा गया 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). प्रकाशित 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (जांचा गया 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (जांचा गया 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (जांचा गया 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (जांचा गया 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). प्रकाशित 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (जांचा गया 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (जांचा गया 2026-12-13; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Crush (Charm)." संस्करण 9fa54bf1, 2026-12-13. https://mimirwiki.com/hi/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/hi/wiki/charm-crush](https://mimirwiki.com/hi/wiki/charm-crush)
