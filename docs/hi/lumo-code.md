---
title: "Lumo Code"
subtitle: "स्विट्ज़रलैंड स्थित Proton का गोपनीयता-केंद्रित, ओपन-सोर्स टर्मिनल AI कोडिंग एजेंट"
canonical_url: https://mimirwiki.com/hi/wiki/lumo-code
language: hi
page_class: entity
revision_sha256: 1560b0fc007d0ab27001f0862a7aa95b1bb7362492e5d3ceed25283fd3eeeee3
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/hi/wiki/lumo-code.md
  txt: https://mimirwiki.com/hi/wiki/lumo-code.txt
  json: https://mimirwiki.com/hi/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/hi/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ko: https://mimirwiki.com/ko/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/hi/wiki/lumo-code](https://mimirwiki.com/hi/wiki/lumo-code)

# Lumo Code

> Proton ने 10 दिसंबर 2026 को Lumo Code पेश किया। यह ओपन-सोर्स टर्मिनल AI कोडिंग एजेंट स्विट्ज़रलैंड और यूरोपीय संघ की गोपनीयता अवसंरचना, ज़ीरो-एक्सेस एन्क्रिप्शन के साथ सत्र सिंक और सख्त अनुमति नियंत्रणों पर केंद्रित है। यह Proton के डिफ़ॉल्ट मॉडल Lumo 2.0 Max (Lumo Ultra में हर महीने $50 का API क्रेडिट), बाहरी API कुंजियों (OpenAI, OpenRouter) और स्थानीय सर्वरों (Ollama, LM Studio) का समर्थन करता है।

Lumo Code एक ओपन-सोर्स AI कोडिंग एजेंट है जो टर्मिनल में चलता है। स्विट्ज़रलैंड स्थित Proton ने इसे 10 दिसंबर 2026 को OpenAI-संगत Lumo API के साथ पेश किया। यह macOS, Windows और Linux पर प्रोजेक्ट का कोड पढ़ता, संपादित करता और जाँचता है। इसमें अनुमोदन मोड, हस्ताक्षरित सत्रों का सत्यापन और एन्क्रिप्टेड खाता सिंक उपलब्ध हैं।

**अन्य नाम:** Proton Lumo Code, 루모 코드

## मुख्य तथ्य

- **डेवलपर:** Proton AG (स्विट्ज़रलैंड) [1]
- **घोषणा की तारीख:** 2026-12-10 [1]
- **प्लेटफ़ॉर्म:** macOS, Windows, Linux (टर्मिनल और ACP-संगत एडिटर) [1]
- **डिफ़ॉल्ट मॉडल:** Lumo 2.0 Max (अपनी API कुंजी या स्थानीय सर्वर का भी समर्थन) [1]
- **अनुमति मोड:** ask (डिफ़ॉल्ट), auto-edit, plan, yolo [5]

## बुनियादी जानकारी

- **उत्पाद का नाम:** Lumo Code [2]
- **डेवलपर:** Proton AG (स्विट्ज़रलैंड) [1]
- **रिलीज़ की तारीख:** 10 दिसंबर 2026 [1]
- **वितरण:** ओपन सोर्स (CLI इंस्टॉलर) [2]
- **अवसंरचना (Lumo मॉडल):** स्विट्ज़रलैंड और यूरोपीय संघ [1]
- **अंतर्निर्मित प्रदाता:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **शामिल API क्रेडिट:** Lumo Ultra में $50 प्रति माह [1]
- **सत्र सत्यापन:** Ed25519 से हस्ताक्षरित हैश-शृंखला वाला रिकॉर्ड (lumo verify) [7]

## Lumo Code का परिचय और दिसंबर 2026 में लॉन्च

गोपनीयता पर केंद्रित स्विस कंपनी Proton ने 10 दिसंबर 2026 को **Lumo Code** और **Lumo API** लॉन्च किए। कंपनी ने अपने आंतरिक डेवलपर टूल macOS, Windows और Linux के लिए ओपन-सोर्स सॉफ़्टवेयर के रूप में जारी किए।[1] Lumo Code किसी प्रोजेक्ट की डायरेक्टरी में और Zed जैसे Agent Client Protocol (ACP) का समर्थन करने वाले एडिटर में काम करता है। यह फ़ाइलें पढ़ता है, कोड संपादित करता है, कमांड और परीक्षण चलाता है, `AGENTS.md` या `CLAUDE.md` से प्रोजेक्ट के निर्देश पढ़ता है और Model Context Protocol (MCP) सर्वरों के ज़रिए GitHub, Slack, Jira, Sentry और Proton Mail जैसे बाहरी टूल से जुड़ता है।[1] यह उसी श्रेणी का एजेंट है जिसमें [OpenAI Codex](https://mimirwiki.com/hi/wiki/openai-codex), [Cursor](https://mimirwiki.com/hi/wiki/cursor) और [Sakana Code](https://mimirwiki.com/hi/wiki/sakana-code) आते हैं।

Proton, Lumo Code के साथ OpenAI-संगत Lumo API उपलब्ध कराता है। कंपनी के अनुसार, **Lumo Ultra** में **हर महीने $50 का API क्रेडिट** मिलता है, जिसका उपयोग Lumo Code और अपने बनाए ऐप्लिकेशन, दोनों के लिए किया जा सकता है।[1][2]

## Lumo Code के मॉडल प्रदाता, प्लान और एन्क्रिप्शन

Proton के अनुसार, Lumo मॉडल (डिफ़ॉल्ट `Lumo 2.0 Max`) अनुरोधों को स्विट्ज़रलैंड और यूरोपीय संघ की अवसंरचना पर प्रोसेस करते हैं। इन अनुरोधों का उपयोग कभी भी मॉडल के प्रशिक्षण के लिए नहीं किया जाता और क्लाइंट तथा Lumo के बीच Proton का U2L एंड-टू-एंड एन्क्रिप्शन इस्तेमाल होता है।[1][3] Lumo Ultra, Lumo बिज़नेस प्लान और Proton Visionary में सीधे Proton खाते से साइन इन किया जा सकता है। सभी Lumo प्लान में अपनी प्रदाता कुंजियाँ या स्थानीय सर्वर कॉन्फ़िगर किए जा सकते हैं। उपलब्ध विकल्पों में `openai`, `openrouter`, `ollama`, `lmstudio` और ऑफ़लाइन `mock` मोड शामिल हैं।[3]

बाहरी तृतीय-पक्ष प्रदाताओं को भेजे गए अनुरोधों पर **U2L एन्क्रिप्शन लागू नहीं होता**। उन पर संबंधित प्रदाता की गोपनीयता शर्तें लागू होती हैं।[3] वैकल्पिक **गोपनीयता मोड** अनुरोध भेजने से पहले ईमेल पतों, कार्ड विवरणों और कुंजियों जैसी संवेदनशील जानकारी को स्थानीय रूप से अस्थायी संकेतकों से बदल देता है। जवाब आने पर यह मूल जानकारी वापस रख देता है।[2][3]

## Lumo Code के अनुमति मोड और अनुमोदन की शर्तें

Lumo Code फ़ाइलों को पढ़ने और उनमें लिखने की अनुमति उसी प्रोजेक्ट फ़ोल्डर तक सीमित रखता है जहाँ से इसे शुरू किया गया था। `Shift+Tab` से इसके चार अनुमति मोड क्रम से बदले जा सकते हैं।[1][5]

| मोड | फ़ाइलें पढ़ता है | फ़ाइलें संपादित करता है | कमांड चलाता है |
| --- | --- | --- | --- |
| `ask` (डिफ़ॉल्ट) | हाँ | पहले अनुमति माँगता है | पहले अनुमति माँगता है |
| `auto-edit` | हाँ | हाँ | पहले अनुमति माँगता है |
| `plan` | हाँ | नहीं | नहीं |
| `yolo` | हाँ | हाँ | हाँ |

Proton के दस्तावेज़ों के अनुसार, `yolo` मोड में या `a` दबाकर पूरे सत्र के लिए अनुमति देने के बाद भी `rm -rf`, `sudo`, `doas`, `curl ... | sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs` और `chmod 777` जैसे उच्च जोखिम वाले कमांड चलाने से पहले हमेशा अनुमोदन माँगा जाता है।[5] किसी सत्र में बाहरी सामग्री (वेब पेज, MCP परिणाम, वेब खोज के नतीजे या नेटवर्क कमांड का आउटपुट) पढ़े जाने के बाद, Lumo Code बाकी सत्र में शेल कमांड चलाने, URL से सामग्री प्राप्त करने, केवल पढ़ने तक सीमित न रहने वाली MCP कॉल करने और फ़ाइलें संपादित करने से पहले अनुमति माँगता है। इसका उद्देश्य प्रॉम्प्ट इंजेक्शन का जोखिम कम करना है। प्राप्त किए गए पेज में मिले लिंक को ज्यों का त्यों अधिकतम 20 बार दोहराने पर यह शर्त लागू नहीं होती।[5] Proton, Lumo Code को कंटेनर, वर्चुअल मशीन (VM) या डेवलपमेंट कंटेनर के सैंडबॉक्स में चलाने की सलाह देता है।[5]

## Lumo Code के सत्र, कोड समीक्षा और हस्ताक्षरित रिकॉर्ड का सत्यापन

स्थानीय सत्र लॉग `~/.lumo/sessions/<project>/` में **सादे पाठ** के रूप में रखे जाते हैं। उपयोगकर्ता के होम फ़ोल्डर को पढ़ने की अनुमति रखने वाला कोई भी व्यक्ति इन्हें पढ़ सकता है।[6] Lumo खाते में साइन इन होने पर पूरे हो चुके संदेश खाते से सिंक किए जाने से पहले कंप्यूटर पर प्रोजेक्ट कुंजी से एन्क्रिप्ट किए जाते हैं, ताकि उन्हें Lumo ऐप में खोला जा सके। `--no-sync`, `LUMO_NO_SYNC=1` या `LUMO_API_KEY` इस्तेमाल करने पर खाते से सिंक बंद रहता है। 8 KB से बड़े टूल आउटपुट सिंक की गई प्रतियों में छोटे कर दिए जाते हैं और स्थानीय रूप से पूरे रखे जाते हैं।[6] उपयोगकर्ता सत्र फिर से शुरू कर सकते हैं (`lumo -c`, `lumo -r`), उनकी अलग शाखाएँ बना सकते हैं (`/fork`, `/rewind`) और सक्रिय स्थानीय सत्रों के बीच संदेशों का आदान-प्रदान कर सकते हैं (`/peers`)।[6]

`Ctrl+R` दबाने या `/review` चलाने पर एजेंट के संपादनों के अंतर (diffs) एकीकृत दृश्य में या साथ-साथ दिखते हैं। वहीं बदलावों पर सीधे टिप्पणी की जा सकती है और उन्हें वापस लिया जा सकता है।[7] हर सत्र हैश-शृंखला में जुड़ा एक रिकॉर्ड रखता है, जिस पर स्थानीय Ed25519 कुंजी (`~/.lumo/keys/device.ed25519`) से हस्ताक्षर होते हैं। `lumo verify` या `/verify` से इस रिकॉर्ड और जुड़े हुए उप-एजेंट रिकॉर्डों का सत्यापन किया जा सकता है। यह भी जाँचा जाता है कि लिखी गई फ़ाइलें अब भी एजेंट के आउटपुट से मेल खाती हैं या नहीं।[7]

## Lumo Code से जुड़े अपुष्ट बिंदु

20 दिसंबर 2026 तक यहाँ उद्धृत तकनीकी विवरण, एन्क्रिप्शन संबंधी जानकारी और प्लान का विवरण केवल Proton के आधिकारिक ब्लॉग, सहायता पृष्ठों और डेवलपर गाइड से लिए गए हैं।[1][2][3] Proton के एन्क्रिप्शन संबंधी दावों की पुष्टि करने वाले स्वतंत्र तृतीय-पक्ष सुरक्षा या गोपनीयता ऑडिट, वास्तविक उपयोग में प्रतिस्पर्धी एजेंटों से कोडिंग की गुणवत्ता की तुलना करने वाले मानक परीक्षण, और सदस्यता की पात्रता या API क्रेडिट के स्तरों में संभावित बदलाव अभी अपुष्ट हैं।[1][3]

## अक्सर पूछे जाने वाले प्रश्न

### Lumo Code क्या है?

Lumo Code टर्मिनल में चलने वाला एक ओपन-सोर्स AI कोडिंग एजेंट है। स्विट्ज़रलैंड स्थित Proton ने इसे 10 दिसंबर 2026 को OpenAI-संगत Lumo API के साथ जारी किया। यह macOS, Windows और Linux पर चलता है। [1]

### Lumo Code के सत्र स्थानीय रूप से कैसे सहेजे जाते हैं और खाते से कैसे सिंक होते हैं?

स्थानीय सत्र लॉग ~/.lumo/sessions/<project>/ में सादे पाठ के रूप में सहेजे जाते हैं। खाते से सिंक होने वाली प्रतियाँ अपलोड से पहले स्थानीय रूप से प्रोजेक्ट कुंजी से एन्क्रिप्ट की जाती हैं। इन प्रतियों में 8 KB से बड़े टूल आउटपुट छोटे कर दिए जाते हैं। --no-sync, LUMO_NO_SYNC=1 या LUMO_API_KEY का उपयोग करने पर खाते से सिंक बंद हो जाता है। [6]

### Lumo Code के कोई वेब पेज या बाहरी MCP आउटपुट पढ़ने के बाद क्या होता है?

प्रॉम्प्ट इंजेक्शन का जोखिम कम करने के लिए Lumo Code बाकी सत्र में कमांड चलाने, URL से सामग्री प्राप्त करने, केवल पढ़ने तक सीमित न रहने वाले MCP टूल का इस्तेमाल करने या फ़ाइलें संपादित करने से पहले उपयोगकर्ता की अनुमति माँगता है। यह नियम auto-edit और yolo मोड में भी लागू होता है। प्राप्त सामग्री में मिले लिंक को ज्यों का त्यों अधिकतम 20 बार दोहराने की छूट है। [5]

### lumo verify कैसे काम करता है?

हर सत्र में प्रविष्टियाँ हैश के ज़रिए एक-दूसरे से जुड़ी होती हैं और उन पर स्थानीय Ed25519 कुंजी (~/.lumo/keys/device.ed25519) से हस्ताक्षर होते हैं। lumo verify जाँचता है कि प्रविष्टियों या उनके क्रम में बदलाव तो नहीं हुआ, जुड़े हुए उप-एजेंट रिकॉर्डों की जाँच करता है और देखता है कि संपादित फ़ाइलें अब भी एजेंट द्वारा लिखी गई सामग्री से मेल खाती हैं या नहीं। [7]

## उद्धृत करने योग्य वाक्य

- Proton ने 10 दिसंबर 2026 को Lumo Code और OpenAI-संगत Lumo API को macOS, Windows और Linux के लिए ओपन-सोर्स टूल के रूप में पेश किया। [1]
- Lumo Ultra में हर महीने $50 का API क्रेडिट मिलता है, जिसका इस्तेमाल Lumo Code और अपने बनाए ऐप, दोनों में किया जा सकता है। समर्थित प्लान में सीधे Proton खाते से साइन इन किया जा सकता है। [1][3]
- Proton के अनुसार, Lumo मॉडल के अनुरोध स्विट्ज़रलैंड और यूरोपीय संघ में प्रोसेस होते हैं, मॉडल के प्रशिक्षण में इस्तेमाल नहीं किए जाते और U2L एन्क्रिप्शन का उपयोग करते हैं। तृतीय-पक्ष प्रदाताओं को भेजे गए अनुरोधों पर उनकी अपनी नीतियाँ लागू होती हैं। [1][3]
- Lumo Code में चार अनुमति मोड (ask, auto-edit, plan, yolo) हैं। यह rm -rf, sudo और git push --force जैसे नुकसान पहुँचा सकने वाले कमांड चलाने से पहले हमेशा अनुमोदन माँगता है। [5]
- ~/.lumo/sessions/<project>/ में स्थानीय सत्र लॉग सादे पाठ के रूप में रखे जाते हैं। खाते से सिंक होने वाली प्रतियाँ स्थानीय रूप से एन्क्रिप्ट की जाती हैं और उनमें टूल आउटपुट 8 KB तक सीमित रहते हैं। [6]
- हर सत्र में हैश-शृंखला वाला एक रिकॉर्ड रखा जाता है, जिस पर स्थानीय Ed25519 डिवाइस कुंजी से हस्ताक्षर होते हैं और जिसका सत्यापन lumo verify से किया जा सकता है। [7]
- 20 दिसंबर 2026 तक स्वतंत्र गोपनीयता ऑडिट, प्रतिस्पर्धी एजेंटों के साथ कोडिंग के तुलनात्मक परीक्षण और प्लान में भविष्य के बदलाव अपुष्ट हैं। [1][3]

## समयरेखा

- 2026-12-10: Proton ने Lumo Ultra ($50 प्रति माह का API क्रेडिट) के साथ Lumo Code और Lumo API को ओपन-सोर्स उत्पादों के रूप में पेश करने की घोषणा की। [1]

## स्रोत

1. Lumo Code and API: Private AI for coding and building. Proton. प्रकाशित 2026-12-10. https://proton.me/blog/lumo-code-api (जांचा गया 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (जांचा गया 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (जांचा गया 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (जांचा गया 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (जांचा गया 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (जांचा गया 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (जांचा गया 2026-12-20; tier 3: official site)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "Lumo Code." संस्करण 1560b0fc, 2026-12-20. https://mimirwiki.com/hi/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/hi/wiki/lumo-code](https://mimirwiki.com/hi/wiki/lumo-code)
