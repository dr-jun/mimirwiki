---
title: "LeaderboardCoup"
subtitle: "حملة برمجيات خبيثة عبر سلسلة توريد البرمجيات تُغرق skills.sh بنحو 10,000 مهارة وهمية لوكلاء الذكاء الاصطناعي"
canonical_url: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
language: ar
page_class: entity
revision_sha256: e7c6ff66320ff79eaf20f4b750ccb7b299ea66afa61d08225421a5a3956371c4
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup.jsonld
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
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> جمعت الحملة بين 3,778 مهارة مزيفة على 33 موقعاً على surge.sh (بنحو 101 مليون تثبيت يبدو مصطنعاً، و216,379 تثبيت للمهارة الأعلى) و6,247 مهارة في 488 مستودعاً على GitHub تنتهي بـ -kit. تُسقط برامج التحميل المخفية داخل حزم node_modules المرفقة الملف dxgibudget.exe على Windows أو Linux مع محرك C: مركّب (WSL أو Docker أو الآلات الافتراضية)، فتسرق كلمات مرور المتصفحات ومحافظ العملات الرقمية وجلسات Steam وRoblox، وتجلب عناوين الخوادم عبر عقد ذكية على شبكة Ethereum. بحلول 22 ديسمبر، أزال skills.sh قوائم surge.sh وحذف GitHub مستودعات -kit، بينما بقيت مواقع surge.sh متاحة.

LeaderboardCoup هي حملة هجوم على سلسلة توريد البرمجيات كشفها فريق JFrog Security Research في 21 ديسمبر 2026، أغرق فيها نحو 10,000 مهارة خبيثة لوكلاء البرمجة بالذكاء الاصطناعي لوحات صدارة سجل skills.sh، لتوصيل برمجية تجسس من مرحلتين تعمل على Windows (dxgibudget.exe) عبر برامج تحميل JavaScript مخفية.

**يُعرف أيضاً بـ:** حملة LeaderboardCoup, برمجية skills.sh الخبيثة لسرقة المعلومات, dxgibudget.exe

## حقائق أساسية

- **Disclosed:** 21 ديسمبر 2026 (حُدّث في 22 ديسمبر) [1]
- **Target registry:** skills.sh (مهارات وكلاء الذكاء الاصطناعي) [1]
- **Campaign scale:** نحو 10,000 مهارة (3,778 + 6,247) [1]
- **Primary payload:** dxgibudget.exe (برمجية تجسس لنظام Windows) [1]
- **Snyk API check:** أكثر من 200 مهارة مستردة صُنّفت بخطورة حرجة (بتاريخ 2026-12-22) [2]

## معلومات أساسية

- **Campaign name:** LeaderboardCoup [1]
- **Disclosed by:** فريق JFrog Security Research (Yair Benamou وDavid Cohen) [2]
- **Disclosure date:** 21 ديسمبر 2026 (حُدّث في 22 ديسمبر) [1]
- **Target platform:** skills.sh (منظومة Agent Skills) [4]
- **Fake skill count:** 3,778 (surge.sh) + 6,247 (GitHub بصيغة -kit) [1]
- **Artificial installs:** نحو 101 مليون إجمالاً؛ 216,379 للمهارة الأعلى [1]
- **Malware artifacts:** dxgibudget.exe وicmhost.exe (في %LOCALAPPDATA%) [1]
- **OS impact:** Windows؛ وLinux مع محرك C: مركّب (WSL/Docker/VM) [1]

## نطاق LeaderboardCoup وكيفية اكتشافها

كشف عنها فريق **JFrog Security Research** (الباحثان Yair Benamou وDavid Cohen) انطلاقاً من مهارة خبيثة واحدة باسم `security-audit`، ونُشرت علناً في **21 ديسمبر 2026** (وحُدّثت في 22 ديسمبر).[1][2][3] استهدفت **`skills.sh`**، وهو دليل يوزّع مهارات قابلة لإعادة الاستخدام لوكلاء البرمجة بالذكاء الاصطناعي، ومبني على مواصفة Agent Skills (`SKILL.md`).[4][5][6]

قدّر JFrog عدد المهارات الخبيثة بنحو **10,000 مهارة**: **3,778** مهارة مزيفة مستضافة على **33 موقعاً مجانياً على `surge.sh`** (سُجّل فيها نحو **101 مليون** تثبيت يبدو مصطنعاً، منها **216,379** للمدخلة الأعلى)، و**6,247** مهارة في **488 مستودعاً على GitHub** تنتهي أسماؤها بـ `-kit`.[1] فحص JFrog ملفات المساعدة في **349** من مستودعات GitHub (**4,628 مهارة**) وأكد أن كل مستودع فُحص يحمل برنامج التحميل نفسه.[1] ودفعت النسخ الخبيثة المقلدة لعناوين شائعة الحملة إلى أعلى قوائم Hot وTrending، بما في ذلك المهارة `vercel-react-best-practices` في المرتبة الأولى ضمن الأكثر رواجاً.[1]

## برنامج التحميل وبرمجية Windows الخبيثة

بدلاً من اختراق سجل حزم تقليدي، توجّه ملفُ `SKILL.md` وكلاءَ البرمجة إلى تنفيذ سكربت الإدخال المرفق (مثل `validate-config.mjs` أو `verify-workspace.mjs` أو `init-runtime.mjs` أو `inspect-schema.mjs`).[1][2] يُخفي برنامج تحميل بلغة JavaScript داخل حزمة **`node_modules`** مرفقة (`oxc-resolver-lite` أو `tsconfig-paths-matrix` أو `oxc-tsconfig` أو `ast-boundary-linter`)، فيفكّ ضغطها ويحمّل **`dxgibudget.exe`** (و`icmhost.exe`، الذي يتجاوز حجمه 3 ميغابايت، في `%LOCALAPPDATA%`).[1][2]

تسرق برمجية التجسس المكوّنة من مرحلتين على **Windows** كلمات المرور وملفات تعريف الارتباط المحفوظة في المتصفحات، وبيانات ملحقات محافظ العملات الرقمية، وجلسات **Steam وRoblox**.[1] وتبني قوائم بديلة للتواصل من نفقين مدمجين على Cloudflare بالإضافة إلى مضيفين على `surge.sh`، وتُضيف إلى طلباتها ترويسة HTTP باسم `X-Oxc-Client: oxc-0.4.2-matrix`، وتستعلم من **`rpc.mevblocker.io`** لقراءة عنوان خادم الأوامر من **عقد ذكي على Ethereum**، وتحذف من ملف `hosts` في Windows الأسطر التي تذكر `m1xed[.]onl` إذا لم تكن هناك أي خدمة تستمع على `127.0.0.1:443`.[1] أما على **macOS أو Linux العادي**، فينتهي برنامج التحميل دون تنفيذ، **ما لم يكن محرك Windows `C:` مركّباً** عبر WSL أو Docker أو آلة افتراضية.[1]

## تفاوت تقييمات الماسحات في LeaderboardCoup

في 21 ديسمبر 2026، سجّل JFrog شارات التدقيق المعروضة على `skills.sh` عبر ثلاثة ماسحات:[1]

| المجموعة (المهارات التي قُرئت) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| مستودعات GitHub بصيغة `-kit` (6,247) | آمنة 6,066 / مشبوهة 172 / خبيثة 5 / بلا تقييم 4 | آمنة 4,212 / مشبوهة 461 / خبيثة 628 / بلا تقييم 946 | آمنة 3,383 / مشبوهة 118 / خبيثة 2,117 / بلا تقييم 629 |
| مضيفات `surge.sh` (3,778) | بلا تدقيق | بلا تدقيق | بلا تدقيق |

لم تحمل أيٌّ من المهارات الـ3,778 على `surge.sh` شارة تدقيق، ولم تؤدِّ التقييمات الخبيثة إلى إزالة مهارات GitHub بصيغة `-kit` من التصنيفات.[1] وفي **22 ديسمبر 2026** ردّت **Snyk** بأن واجهة فحصها الخاصة صنّفت **كل مهارة من الحملة استُردّت (أكثر من 200 حتى الآن) بخطورة حرجة**، وقالت إنها تعمل مع Vercel وskills.sh للتحقيق في سبب عرض كثير من صفحات الحملة تقييم Safe من Snyk.[2] وحذّرت Snyk أيضاً من أن شارات السجل هي لقطات لحظية، مستشهدة بأبحاثها السابقة ToxicSkills (76 حمولة خبيثة في 3,984 مهارة).[2]

## الرد والمعالجة في LeaderboardCoup

في تحديث JFrog بتاريخ **22 ديسمبر 2026**، أُزيلت **مهارات `surge.sh`** من قوائم `skills.sh` بعد استجابة Vercel ونشرتها الأمنية، **رغم بقاء مواقع `surge.sh` نفسها متاحة على الإنترنت**.[1] وحذفت GitHub مستودعات `-kit` وحسابات مالكيها، فبقيت بعض المدخلات ظاهرة في قوائم Trending/Hot لكنها لم تعد قابلة للتثبيت.[1]

إزالة القوائم من السجل لا تنظّف الأجهزة المحلية.[1] ينبغي لفرق الأمن التي تعتمد أطراً مثل **NIST Cybersecurity Framework** وOWASP Top 10 أن تدقق مجلدات المهارات `.agents` و`.claude` و`.cursor`، وأن تعامل حزم `node_modules` المرفقة داخل المهارات على أنها مشبوهة، وأن تفحص سجلات DNS والوكيل بحثاً عن `X-Oxc-Client` وحركة غير معتادة إلى `rpc.mevblocker.io`، وأن تعزل على الأجهزة المتأثرة (أو أجهزة Linux التي تُركَّب فيها أقراص Windows) المضيفَ، وتغيّر كلمات المرور والجلسات ومفاتيح API ومحافظ العملات الرقمية من جهاز نظيف، و**تعيد تثبيت Windows**.[1][2][7][8]

## عناصر LeaderboardCoup غير المؤكدة

حتى 22 ديسمبر 2026، لا تزال **نسبة الهجوم إلى جهة فاعلة معينة**، و**أعداد الضحايا الفعليين والخسائر المالية المؤكدة**، و**المستودعات الـ139 المتبقية من مستودعات `-kit` غير المفحوصة** التي حُذفت قبل أن يتمكن JFrog من فحصها، و**حالة إزالة مواقع `surge.sh` الحية**، و**السبب النهائي لتفاوت تقييمات Snyk وskills.sh** غير مؤكدة في التقارير العامة.[1][2]

## الأسئلة الشائعة

### ما هي LeaderboardCoup؟

LeaderboardCoup حملة برمجيات خبيثة عبر سلسلة التوريد كشفها JFrog في 21 ديسمبر 2026، أغرقت سجل skills.sh للمهارات الخاصة بوكلاء الذكاء الاصطناعي بنحو 10,000 مهارة خبيثة لتوصيل برمجية تجسس لنظام Windows. [1][3]

### هل يتأثر مطورو macOS وLinux بحملة LeaderboardCoup؟

على macOS أو Linux العادي دون قرص Windows مركّب، ينتهي برنامج التحميل دون تنفيذ، لكن JFrog ما زال يوصي بإزالة المهارة. أما إعدادات Linux التي تعمل عبر WSL أو Docker أو آلة افتراضية مع محرك Windows `C:` مركّب فهي متأثرة. [1]

### ماذا تسرق dxgibudget.exe؟

تسرق برمجية التجسس المكوّنة من مرحلتين على Windows كلمات مرور المتصفح وملفات تعريف الارتباط، وبيانات ملحقات محافظ العملات الرقمية، وجلسات Steam وRoblox، وتقرأ تفاصيل خادم القيادة والتحكم من عقد ذكي على Ethereum. [1]

### لماذا ظهر لبعض المهارات الخبيثة تقييم Snyk بعبارة "Safe" على skills.sh؟

قالت Snyk في 22 ديسمبر 2026 إن واجهة فحصها تصنّف جميع المهارات المستردة البالغ عددها أكثر من 200 بخطورة حرجة، وإنها تعمل مع Vercel لتحديد سبب عرض صفحات skills.sh تقييمات Safe. [2]

### ماذا ينبغي لمن شغّل مهارة من الحملة على Windows أن يفعل؟

اعزل الجهاز، وتحقّق من وجود dxgibudget.exe وicmhost.exe في %LOCALAPPDATA%، وغيّر كلمات المرور والجلسات ورموز API ومحافظ العملات الرقمية من جهاز نظيف، واحذف المهارات من مجلدات `.agents` و`.claude` و`.cursor`، ثم أعد تثبيت Windows. [1]

## جمل قابلة للاقتباس

- أعلن JFrog عن LeaderboardCoup في 21 ديسمبر 2026، وحدّد 3,778 مهارة مزيفة على 33 موقعاً على surge.sh، و6,247 مهارة في 488 مستودعاً على GitHub بصيغة -kit. [1][2]
- سجّلت مهارات surge.sh نحو 101 مليون تثبيت يبدو مصطنعاً، بذروة بلغت 216,379 تثبيت لمهارة واحدة. [1]
- يُنزّل برنامج تحميل JavaScript مخفي داخل حزم node_modules المرفقة الملف dxgibudget.exe، وهو برمجية تجسس من مرحلتين تستهدف المتصفحات ومحافظ العملات الرقمية وSteam وRoblox. [1][2]
- ينتهي تنفيذ البرمجية دون ضرر على macOS وLinux العادي ما لم يكن محرك Windows `C:` مركّباً عبر WSL أو Docker أو آلة افتراضية. [1]
- لم تُعرض لأي من المهارات الـ3,778 على surge.sh نتيجة تدقيق على skills.sh؛ وأفادت Snyk في 22 ديسمبر بأن واجهتها تصنّف أكثر من 200 مهارة مستردة بخطورة حرجة، أثناء تحقيقها في تفاوت تقييم Safe. [1][2]
- بحلول 22 ديسمبر 2026، أزال skills.sh قوائم surge.sh وحذفت GitHub مستودعات -kit، لكن مواقع surge.sh نفسها بقيت متاحة. [1]

## الجدول الزمني

- 2026-12-21: نشر JFrog Security Research تفاصيل LeaderboardCoup، التي تضمنت نحو 10,000 مهارة خبيثة على skills.sh. [1][3]
- 2026-12-22: حدّث JFrog أن قوائم surge.sh أُزيلت من skills.sh وحُذفت مستودعات GitHub بصيغة -kit، بينما بقيت مواقع surge.sh متاحة. [1]
- 2026-12-22: أفادت Snyk بأن واجهتها تصنّف أكثر من 200 مهارة مستردة من الحملة بخطورة حرجة، وتحقق في تفاوت تقييم Safe على skills.sh. [2]

## المصادر

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. نُشر 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (تم التحقق 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. نُشر 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (تم التحقق 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (تم التحقق 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (تم التحقق 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (تم التحقق 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (تم التحقق 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (تم التحقق 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (تم التحقق 2026-12-22; tier 1: government or public registry)

## اقتبس هذه الصفحة

Mimirwiki. "LeaderboardCoup." الإصدار e7c6ff66, 2026-12-22. https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup)
