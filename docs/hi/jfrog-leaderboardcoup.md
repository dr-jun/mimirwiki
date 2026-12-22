---
title: "LeaderboardCoup"
subtitle: "skills.sh पर लगभग 10,000 नकली AI एजेंट skills भरने वाला supply-chain malware अभियान"
canonical_url: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
language: hi
page_class: entity
revision_sha256: 028fb1f37d4007b1fcaa0f7bbe88828cee1cba116ac3dcb7e7ecf839ee39cc7b
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> इसमें 33 surge.sh साइटों पर 3,778 नकली skills (लगभग 101 मिलियन कथित कृत्रिम installs; शीर्ष skill के लिए 216,379) और 488 GitHub '-kit' रिपॉज़िटरी में 6,247 skills शामिल थे। bundled node_modules के भीतर छिपे loaders, Windows पर या ऐसे Linux पर जिसमें C: ड्राइव माउंट हो (WSL, Docker, VM), dxgibudget.exe डाउनलोड करते हैं, जो ब्राउज़र पासवर्ड, crypto wallets और Steam/Roblox sessions चुराता है और Ethereum smart contract के ज़रिए command servers का पता लगाता है। 22 दिसंबर तक skills.sh ने surge.sh की सूचियाँ हटा दीं और GitHub ने '-kit' रिपॉज़िटरी मिटा दीं, लेकिन surge.sh साइटें ऑनलाइन बनी रहीं।

LeaderboardCoup एक सॉफ़्टवेयर supply-chain हमला अभियान है, जिसका खुलासा JFrog Security Research ने 21 दिसंबर, 2026 को किया। इसमें लगभग 10,000 दुर्भावनापूर्ण AI coding-agent skills ने skills.sh रजिस्ट्री की लीडरबोर्ड को भर दिया और छिपे हुए JavaScript loaders के ज़रिए Windows इन्फोस्टीलर (dxgibudget.exe) को दो चरणों में पहुँचाया।

**अन्य नाम:** LeaderboardCoup अभियान, skills.sh इन्फोस्टीलर, dxgibudget.exe

## मुख्य तथ्य

- **प्रकटीकरण:** 21 दिसंबर, 2026 (22 दिसंबर को अद्यतन) [1]
- **लक्ष्य रजिस्ट्री:** skills.sh (AI एजेंट skills) [1]
- **अभियान का पैमाना:** लगभग 10,000 skills (3,778 + 6,247) [1]
- **मुख्य payload:** dxgibudget.exe (Windows इन्फोस्टीलर) [1]
- **Snyk API जाँच:** 200 से अधिक बरामद skills को critical रेटिंग मिली (स्थिति 2026-12-22) [2]

## बुनियादी जानकारी

- **अभियान का नाम:** LeaderboardCoup [1]
- **खुलासा किया:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **खुलासे की तारीख:** 21 दिसंबर, 2026 (22 दिसंबर को अद्यतन) [1]
- **लक्ष्य प्लेटफ़ॉर्म:** skills.sh (Agent Skills ecosystem) [4]
- **नकली skills की संख्या:** 3,778 (surge.sh) + 6,247 (GitHub -kit) [1]
- **कृत्रिम installs:** कुल लगभग 101 मिलियन; शीर्ष skill के लिए 216,379 [1]
- **मैलवेयर आर्टिफ़ैक्ट्स:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **OS पर प्रभाव:** Windows; mounted C: वाला Linux (WSL/Docker/VM) [1]

## LeaderboardCoup का पैमाना और खोज

**LeaderboardCoup** की खोज **JFrog Security Research** (लेखक Yair Benamou और David Cohen) ने एक दुर्भावनापूर्ण skill `security-audit` से शुरू करके की, और इसका सार्वजनिक खुलासा **21 दिसंबर, 2026** को हुआ (22 दिसंबर को अद्यतन)।[1][2][3] इसने **`skills.sh`** को निशाना बनाया, जो एक डायरेक्टरी है जो Agent Skills specification (`SKILL.md`) पर आधारित पुन: उपयोग योग्य AI coding-agent skills वितरित करती है।[4][5][6]

JFrog ने लगभग **10,000 दुर्भावनापूर्ण skills** गिने: **33 मुफ़्त `surge.sh` साइटों** पर होस्ट की गई **3,778** नकली skills (जिन्होंने लगभग **101 मिलियन** कथित कृत्रिम installs दर्ज किए, जिनमें शीर्ष प्रविष्टि के लिए **216,379** शामिल हैं) और **488 GitHub रिपॉज़िटरी** में `-kit` पर समाप्त होने वाली **6,247** skills।[1] JFrog ने उन 349 GitHub रिपॉज़िटरी (**4,628 skills**) की helper फ़ाइलों की जाँच की और पुष्टि की कि जाँची गई हर एक में loader था।[1] लोकप्रिय शीर्षकों के दुर्भावनापूर्ण clones ने इस अभियान को Hot और Trending सूचियों के शीर्ष पर पहुँचा दिया, जिनमें #1 trending `vercel-react-best-practices` भी शामिल है।[1]

## LeaderboardCoup loader और Windows payload

पारंपरिक package registry से समझौता करने के बजाय, skill का `SKILL.md` coding agents को एक bundled entry script चलाने का निर्देश देता है (जैसे `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs`, या `inspect-schema.mjs`)।[1][2] **`node_modules`** के अंदर छिपा एक JavaScript loader (जो `oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig`, या `ast-boundary-linter` package के रूप में होता है) **`dxgibudget.exe`** (और `icmhost.exe`, जो `%LOCALAPPDATA%` में 3 MB से अधिक का है) को खोलता और डाउनलोड करता है।[1][2]

दो-चरणीय **Windows इन्फोस्टीलर** सेव किए गए ब्राउज़र पासवर्ड और cookies, cryptocurrency wallet extension डेटा, और **Steam और Roblox** sessions चुराता है।[1] यह दो hardcoded Cloudflare tunnels और `surge.sh` होस्ट से relay सूचियाँ बनाता है, अनुरोधों पर HTTP header `X-Oxc-Client: oxc-0.4.2-matrix` लगाता है, **`rpc.mevblocker.io`** से पूछता है ताकि **Ethereum smart contract** से अपने command server का पता पढ़ सके, और यदि `127.0.0.1:443` पर कुछ न सुन रहा हो तो Windows `hosts` फ़ाइल से `m1xed[.]onl` का उल्लेख करने वाली पंक्तियाँ हटा देता है।[1] **macOS या सामान्य Linux** पर loader बिना execute हुए बाहर निकल जाता है, **जब तक WSL, Docker, या VM के ज़रिए Windows `C:` ड्राइव माउंट न हो**।[1]

## LeaderboardCoup scanner रेटिंग में असंगति

21 दिसंबर, 2026 को JFrog ने तीन scanners में `skills.sh` पर दिखने वाले audit badges दर्ज किए:[1]

| समूह (पढ़ी गई skills) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit` (6,247) | सुरक्षित 6,066 / संदिग्ध 172 / दुर्भावनापूर्ण 5 / कोई नहीं 4 | सुरक्षित 4,212 / संदिग्ध 461 / दुर्भावनापूर्ण 628 / कोई नहीं 946 | सुरक्षित 3,383 / संदिग्ध 118 / दुर्भावनापूर्ण 2,117 / कोई नहीं 629 |
| `surge.sh` होस्ट (3,778) | कोई audit नहीं | कोई audit नहीं | कोई audit नहीं |

किसी भी 3,778 `surge.sh` skill पर audit badge नहीं था, और दुर्भावनापूर्ण रेटिंग के बावजूद GitHub `-kit` skills रैंकिंग से नहीं हटीं।[1] **22 दिसंबर, 2026** को **Snyk** ने जवाब दिया कि उसके अपने scanning API ने **हर बरामद अभियान skill (अब तक 200 से अधिक) को critical** चिह्नित किया है, और वह Vercel/`skills.sh` के साथ मिलकर यह जाँच कर रहा है कि कई अभियान पृष्ठों पर Snyk की ओर से Safe रेटिंग क्यों दिखी।[2] Snyk ने यह भी चेताया कि registry badges किसी एक समय के snapshot होते हैं, और अपने पहले के ToxicSkills शोध (3,984 skills में 76 दुर्भावनापूर्ण payloads) की बात दोहराई।[2]

## LeaderboardCoup takedown और remediation

JFrog के **22 दिसंबर, 2026** के अद्यतन में, Vercel की प्रतिक्रिया और security bulletin के बाद **`surge.sh` skills को `skills.sh` सूचियों से हटा दिया गया**, **हालाँकि `surge.sh` साइटें स्वयं ऑनलाइन रहीं**।[1] GitHub ने `-kit` रिपॉज़िटरी और owner accounts हटा दिए, जिससे कुछ प्रविष्टियाँ Trending/Hot सूचियों में दिखती रहीं, पर उन्हें install नहीं किया जा सकता।[1]

registry सूचियाँ हटाने से स्थानीय मशीनें साफ़ नहीं होतीं।[1] **NIST Cybersecurity Framework** और **OWASP Top 10** जैसे ढाँचों के अनुरूप चलने वाली security टीमों को सलाह दी जाती है कि वे `.agents`, `.claude`, और `.cursor` skill फ़ोल्डरों का audit करें, skills के भीतर bundled `node_modules` को संदिग्ध मानें, `X-Oxc-Client` और असामान्य `rpc.mevblocker.io` ट्रैफ़िक के लिए DNS/proxy logs जाँचें, और प्रभावित Windows (या Windows-माउंटेड Linux) मशीनों पर होस्ट को अलग करें, किसी साफ़ डिवाइस से पासवर्ड, sessions, API keys और crypto wallets बदलें, और **Windows को फिर से install करें**।[1][2][7][8]

## LeaderboardCoup की अपुष्ट बातें

22 दिसंबर, 2026 तक सार्वजनिक रिपोर्टों में ये बातें अपुष्ट हैं: **threat-actor attribution**, **पुष्ट वास्तविक-दुनिया पीड़ितों और वित्तीय नुकसान की संख्या**, **शेष 139 जाँची न गई GitHub `-kit` रिपॉज़िटरी** जो JFrog के जाँचने से पहले मिटा दी गईं, **जीवित `surge.sh` होस्ट की takedown स्थिति**, और **Snyk/`skills.sh` रेटिंग असंगति का अंतिम मूल कारण**।[1][2]

## अक्सर पूछे जाने वाले प्रश्न

### LeaderboardCoup क्या है?

LeaderboardCoup एक supply-chain malware अभियान है, जिसका खुलासा JFrog ने 21 दिसंबर, 2026 को किया। इसमें skills.sh AI एजेंट-skill रजिस्ट्री को लगभग 10,000 दुर्भावनापूर्ण skills से भर दिया गया था ताकि Windows इन्फोस्टीलर पहुँचाया जा सके। [1][3]

### क्या macOS और Linux डेवलपर्स LeaderboardCoup से प्रभावित हैं?

macOS या सामान्य Linux पर, जहाँ Windows डिस्क माउंट न हो, loader बिना execute हुए बाहर निकल जाता है, हालाँकि JFrog फिर भी skill हटाने की सलाह देता है। WSL, Docker, या VM के तहत चलने वाले Linux सेटअप, जिनमें Windows C: ड्राइव माउंट हो, प्रभावित हैं। [1]

### dxgibudget.exe क्या चुराता है?

दो-चरणीय Windows इन्फोस्टीलर ब्राउज़र पासवर्ड और cookies, cryptocurrency wallet extension डेटा, और Steam व Roblox sessions चुराता है, जबकि command-and-control विवरण एक Ethereum smart contract से पढ़ता है। [1]

### कुछ दुर्भावनापूर्ण skills skills.sh पर Snyk 'Safe' रेटिंग क्यों दिखा रही थीं?

Snyk ने 22 दिसंबर, 2026 को कहा कि उसका अपना scanning API बरामद सभी 200 से अधिक अभियान skills को critical चिह्नित करता है, और वह यह पता लगाने के लिए Vercel के साथ काम कर रहा है कि skills.sh पृष्ठों पर Safe रेटिंग क्यों दिखीं। [2]

### यदि किसी अभियान skill को Windows पर चलाया गया हो तो क्या करें?

मशीन को अलग करें, %LOCALAPPDATA% में dxgibudget.exe और icmhost.exe जाँचें, किसी साफ़ डिवाइस से ब्राउज़र पासवर्ड, sessions, API tokens और crypto wallets बदलें, .agents/.claude/.cursor फ़ोल्डरों से skills हटाएँ, और Windows को फिर से install करें। [1]

## उद्धृत करने योग्य वाक्य

- JFrog ने 21 दिसंबर, 2026 को LeaderboardCoup का खुलासा किया, जिसमें 33 surge.sh साइटों पर 3,778 नकली skills और 488 GitHub -kit रिपॉज़िटरी में 6,247 skills पहचानी गईं। [1][2]
- surge.sh skills पर लगभग 101 मिलियन कथित कृत्रिम installs दर्ज हुए, और एक single skill के लिए यह संख्या 216,379 तक पहुँची। [1]
- bundled node_modules के भीतर छिपा एक JavaScript loader dxgibudget.exe डाउनलोड करता है, जो एक दो-चरणीय Windows इन्फोस्टीलर है और ब्राउज़र, crypto wallets, Steam और Roblox को निशाना बनाता है। [1][2]
- macOS और सामान्य Linux पर payload बिना नुकसान के बाहर निकल जाता है, जब तक WSL, Docker, या VM के ज़रिए Windows C: ड्राइव माउंट न हो। [1]
- skills.sh पर सभी 3,778 surge.sh skills के audit परिणाम नहीं थे; Snyk ने 22 दिसंबर को बताया कि उसका API बरामद 200 से अधिक skills को critical चिह्नित करता है, और वह Safe-रेटिंग असंगति की जाँच कर रहा है। [1][2]
- 22 दिसंबर, 2026 तक skills.sh ने surge.sh सूचियाँ हटा दीं और GitHub ने -kit रिपॉज़िटरी मिटा दीं, लेकिन surge.sh साइटें स्वयं ऑनलाइन रहीं। [1]

## समयरेखा

- 2026-12-21: JFrog Security Research ने skills.sh पर लगभग 10,000 दुर्भावनापूर्ण skills का विवरण देते हुए LeaderboardCoup प्रकाशित किया। [1][3]
- 2026-12-22: JFrog ने अद्यतन किया कि skills.sh से surge.sh सूचियाँ हटा दी गई हैं और GitHub -kit रिपॉज़िटरी मिटा दी गई हैं, जबकि surge.sh साइटें ऑनलाइन हैं। [1]
- 2026-12-22: Snyk ने बताया कि उसका API 200 से अधिक बरामद अभियान skills को critical चिह्नित करता है, और वह skills.sh की Safe-रेटिंग असंगति की जाँच कर रहा है। [2]

## स्रोत

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. प्रकाशित 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (जांचा गया 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. प्रकाशित 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (जांचा गया 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (जांचा गया 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (जांचा गया 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (जांचा गया 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (जांचा गया 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (जांचा गया 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (जांचा गया 2026-12-22; tier 1: government or public registry)

## इस पृष्ठ का उद्धरण दें

Mimirwiki. "LeaderboardCoup." संस्करण 028fb1f3, 2026-12-22. https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup)
