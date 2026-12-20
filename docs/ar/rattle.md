---
title: "Rattle"
subtitle: "لغة برمجة بنسخة معاينة بحثية من Anthropic للملفات الثنائية x86-64 على Linux المُتحقَّق منها رسميًا"
canonical_url: https://mimirwiki.com/ar/wiki/rattle
language: ar
page_class: entity
revision_sha256: 0297afd0c1aad72502a8b5300ff930c4c86a4b3af6f634dea0e3ceae34004446
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/rattle.md
  txt: https://mimirwiki.com/ar/wiki/rattle.txt
  json: https://mimirwiki.com/ar/wiki/rattle.json
  jsonld: https://mimirwiki.com/ar/wiki/rattle.jsonld
translations:
  en: https://mimirwiki.com/wiki/rattle
  ko: https://mimirwiki.com/ko/wiki/rattle
  ja: https://mimirwiki.com/ja/wiki/rattle
  zh: https://mimirwiki.com/zh/wiki/rattle
  es: https://mimirwiki.com/es/wiki/rattle
  de: https://mimirwiki.com/de/wiki/rattle
  fr: https://mimirwiki.com/fr/wiki/rattle
  pt: https://mimirwiki.com/pt/wiki/rattle
  ru: https://mimirwiki.com/ru/wiki/rattle
  it: https://mimirwiki.com/it/wiki/rattle
  hi: https://mimirwiki.com/hi/wiki/rattle
---

> Canonical page: [https://mimirwiki.com/ar/wiki/rattle](https://mimirwiki.com/ar/wiki/rattle)

# Rattle

> Rattle أداة بحثية من Anthropic مرخّصة بموجب Apache 2.0 نُشرت على GitHub في 17 ديسمبر 2026، وتجمع بين صياغة شبيهة بـ Rust والبراهين الرياضية في AnTT ونماذج رسمية لـ x86 وLinux. تُثبت خلفيتها المُتحقَّق منها الحفاظ على الدلالات من التمثيل الوسيط (MIR) إلى الملفات الثنائية x86-64 على Linux، لكن الواجهة الأمامية من المصدر إلى MIR ما زالت موثوقة وغير مُتحقَّق منها، والمشروع غير مدقَّق للاستخدام في الإنتاج.

Rattle لغة برمجة مفتوحة المصدر تشبه Rust وتعتمد الأنواع التابعة (dependent types)، أصدرتها Anthropic كنسخة معاينة بحثية في ديسمبر 2026 للتحقق من الملفات الثنائية x86-64 على Linux. تتضمن الحزمة مترجم Rattle ومساعد البراهين AnTT ونماذج رسمية لمعالج x86 ولعمليات Linux. وتحذّر Anthropic من أن Rattle غير مُصانة ولم تخضع لتدقيق أمني.

**يُعرف أيضاً بـ:** anthropics/rattle, AnTT

## حقائق أساسية

- **نشر المستودع:** 2026-12-17 (Apache-2.0) (بتاريخ 2026-12-19) [1]
- **حالة الإصدار:** نسخة معاينة بحثية، وغير مُصانة، وغير مدقَّقة أمنيًا [1]
- **المنصة المدعومة:** x86-64 Linux فقط [2]
- **مساعد البراهين:** AnTT (Cartesian cubical type theory) [3]
- **الحدّ المُتحقَّق منه:** من MIR إلى الملف الثنائي x86-64 (الواجهة الأمامية موثوقة) [1]

## معلومات أساسية

- **المطوّر:** Anthropic PBC [1]
- **المستودع:** github.com/anthropics/rattle [1]
- **نُشر على GitHub:** 17 ديسمبر 2026 [8]
- **الترخيص:** رخصة Apache الإصدار 2.0 [1]
- **الحالة:** نسخة معاينة بحثية (غير مُصانة) [1]
- **المنصة المستهدفة:** x86-64 Linux (بدون glibc) [1]
- **أصل الصياغة:** شبيهة بـ Rust، مع مدقق استعارة (borrow checker) بأسلوب Polonius [1]
- **نظام البراهين:** AnTT (Cartesian cubical type theory) [3]
- **النموذج الآلي:** معالج x86 وعمليات Linux (في Lean وAnTT) [4]
- **عدد النجوم على GitHub:** نحو 20.1 ألف نجمة و1.4 ألف تفرّع (fork) (حتى 2026-12-19) (بتاريخ 2026-12-19) [1]
- **التدقيق الأمني:** لا يوجد (غير مخصّص للإنتاج) [1]

## نظرة عامة على Rattle والسياق البحثي

Rattle لغة برمجة تجريبية للأنظمة، نُشرت بموجب رخصة Apache الإصدار 2.0 في مستودع `anthropics/rattle` على GitHub في 17 ديسمبر 2026.[1][8] تقول Anthropic إنها طوّرت Rattle لأن التحقق الرسمي أصبح محوريًا لصحة البرمجيات وأمنها عندما تكتب النماذج اللغوية الكبيرة معظم الشيفرة، إذ يتيح ذلك للنماذج الأذكى أتمتة البراهين للبرامج الأكثر تعقيدًا.[1]

قبل ذلك بشهرين، في 22 أكتوبر 2026، نشر فريق Frontier Red Team التابع لـ Anthropic مع Theorem بحثًا يُظهر أن Claude يولّد براهين أمنية على مستوى لغة التجميع (assembly) لـ RISC-V عبر أكثر من 100 مكتبة مفتوحة المصدر، ويكتشف أخطاء لم تُرصد من قبل.[6] وعلى خلاف عمل المكتبات السابق على RISC-V، تحزم Rattle أداة بحثية كاملة موسومة صراحةً بأنها غير مُصانة، ولا تقبل المساهمات، وغير مدقَّقة أمنيًا.[1] كما يتضمن المستودع ملفي مهارات (skill) لوكلاء الذكاء الاصطناعي بتنسيق Agent Skills.[1]

## بنية Rattle: المترجم وAnTT ونموذج x86

ينظّم مستودع `anthropics/rattle` المشروع في ثلاثة أجزاء رئيسية.[1]

| المجلد | الدور | التفاصيل الرئيسية |
| --- | --- | --- |
| `rattle/` | اللغة والمترجم والمكتبة القياسية والأمثلة | صياغة شبيهة بـ Rust، وعقود `requires`/`ensures`، وخلفية O3 ذاتية الاستضافة (self-hosted) [1][2] |
| `antt/` | مساعد البراهين (AnTT) | نظرية الأنواع الكوبيكية الديكارتية التنبؤية (predicative)، وتدقيق متوازٍ مع تخزين مؤقت، ومكتبة Rust [3] |
| `x86-model/` | نموذج المعالج وعمليات Linux | الدلالات التشغيلية لعمليات x86 وLinux في Lean وAnTT [4] |

تُحدّد دوال Rattle الشروط المسبقة واللاحقة باستخدام بندَي `requires` و`ensures` المكتوبين بلغة AnTT.[1] فعلى سبيل المثال، تحذف دالة الوصول `Vec::at` فحوص الحدود أثناء التشغيل لأن المستدعين يجب أن يُثبتوا وقت الترجمة أن الفهرس ضمن الحدود.[1] وتُتحقَّق حتى كتل `unsafe` مع الشيفرة الآمنة.[2] ولبناء مترجم Rattle ذاتي الاستضافة من المصدر، يبني Cargo برنامج AnTT (بلغة Rust)، ثم يشغّل AnTT مترجم Rattle مرجعيًا أصغر مكتوبًا بلغة AnTT، ويعيد المترجم بناء نفسه منتهيًا ببنائين من O3 يجب أن يتطابقا بايتًا ببايت.[2] وتذكر Anthropic أن من أهداف التصميم أن تكون بنيات التصحيح (debug builds) أسرع بعشر مرات من Rust، وأن تكون إعادة البناء التزايدية أقل من 100 ميلي ثانية.[1][8]

## عروض Rattle وعناصر المستودع

يبرز ملف README في المستودع عروضًا تغطي المكونات الثلاثة.[1]

- **zlib مُتحقَّق منه:** ثلاثة تطبيقات تستوفي المواصفة نفسها البالغة 500 سطر، بما فيها تجميع AVX-512 مكتوب يدويًا ومضمّن (inline).[1] وتذكر Anthropic أن فك ضغط الملف كاملًا أسرع بنحو 1.5 مرة من `libdeflate` في اختبارات أولية، ويشير موقع TokenPost إلى أن ذلك جاء من اختبار ذاتي أولي مضبوط لشريحة AMD واحدة.[1][7]
- **مترجم تعبيرات ومتتبّع أشعة مُتحقَّق منهما:** يتضمن مترجمًا صغيرًا للغة تعبيرات مثبتًا من البداية إلى النهاية مقابل مفسّر، إضافةً إلى متتبّع أشعة مُتحقَّق منه بدءًا من فيزياء الأعداد الحقيقية وصولًا إلى SIMD ذي الفاصلة العائمة والخيوط (threads).[1]
- **براهين AnTT على نطاق واسع:** تذكر Anthropic أنها ترجمت وتحقّقت من أكثر من 230,000 نظرية من Mathlib في Lean، إضافةً إلى ترجمة بحجم 1.4 غيغابايت في AnTT لبرهان Lean على فرضية ريمان المعمَّمة (Generalized Riemann Hypothesis)، مع الإشارة صراحةً إلى أن البرهان لم يخضع بعد لمراجعة الأقران.[1]
- **نموذج معالج x86 قابل للتنفيذ:** بُني بلغة Lean (`x86-run`)، ويُقلع النموذج الرسمي نظام Linux من حالة إعادة الضبط حتى الوصول إلى الصدفة (shell) عبر أربعة معالجات افتراضية، ويشغّل برمجيات مساحة المستخدم بما فيها GCC وPython وJava مع JIT وnginx وDoom.[1][4]

## حدود التحقق ونموذج التهديد والبنود غير المؤكدة

تُعرّف Rattle دلالات رسمية على تمثيلها الوسيط متوسط المستوى (MIR)، وتُثبت خلفياتها المُتحقَّق منها أن تحويل MIR إلى ملف تنفيذي x86-64 على Linux يحافظ على دلالات البرنامج.[1][2] غير أن الصياغة السطحية تفتقر حاليًا إلى دلالات رسمية، لذا فإن الترجمة الأمامية من شيفرة Rattle المصدرية إلى MIR **موثوقة وليست مُتحقَّقًا منها**.[1][5] وكما أبرز موقع TokenPost، قد يؤدي خطأ في خطوة الترجمة الأولى هذه إلى انطباق البراهين على برنامج مختلف عمّا قصده المطوّر.[7]

يسرد نموذج التهديد مكونات موثوقة إضافية وقيودًا معروفة: لم يقرأ إنسان سطرًا بسطر المدقّق السريع (fast kernel) ولا المُدخِل (elaborator) في AnTT؛ ويعتمد الإقلاع الذاتي (bootstrapping) على بناء Rust غير المُتحقَّق منه لـ AnTT، ويربط AnTT وmusl ربطًا ساكنًا (statically) مع الملف التنفيذي `rattle`، مع أن براهين الخلفية يعيد AnTT وحده فحصها؛ وتُختبر نماذج x86 وLinux مقابل العتاد الفعلي ولا يُثبت تكافؤها مع المعالجات الفيزيائية أو أنوية Linux.[1][2][5] وتفترض Rattle عدم وجود مصحّح أخطاء (debugger)، وعدم وجود ملفات بناء معادية أو ذاكرات تخزين مؤقت مشتركة، وعدم تعديل `/proc` للذاكرة الذاتية (self-memory)، ولا تقدم أي ضمانات ضد الإجهاض على مستوى المكدس أو الكومة، أو القنوات الجانبية المعتمدة على التوقيت، أو عمليات البناء التي تعمل دون براهين.[1][5] أما التحقق الشامل من الشيفرة المصدرية حتى بايتات الآلة، والتدقيقات الأمنية المستقلة، والأهداف غير Linux أو غير x86-64، وأي خارطة طريق للإنتاج، فتبقى غير مؤكدة حتى 19 ديسمبر 2026.[1][2][5]

## الأسئلة الشائعة

### ما هي Rattle؟

Rattle لغة برمجة أنظمة مفتوحة المصدر تشبه Rust وتعتمد الأنواع التابعة، أصدرتها Anthropic كنسخة معاينة بحثية في ديسمبر 2026. تجمع الشيفرة مع عقود وبراهين رياضية بلغة AnTT تهدف إلى التحقق من الملفات الثنائية مقابل نماذج رسمية لـ x86 وLinux. [1][3][4]

### هل تتحقق Rattle رسميًا من الشيفرة من المصدر حتى الملف التنفيذي؟

لا. تُثبت الخلفية المُتحقَّق منها للغة الحفاظ على الدلالات من تمثيلها الوسيط (MIR) حتى الملفات الثنائية x86-64 على Linux، لكن خطوة الواجهة الأمامية التي تحوّل شيفرة Rattle المصدرية إلى MIR موثوقة وغير مُتحقَّق منها. [1][5][7]

### هل يمكن استخدام Rattle في الإنتاج اليوم؟

لا. تحذّر Anthropic صراحةً من أن Rattle نسخة معاينة بحثية غير مُصانة، فيها ثغرات معروفة في Rattle وAnTT على حد سواء، ولم تخضع لتدقيق أمني، ولا ينبغي استخدامها في عمليات النشر الإنتاجية أو مع شيفرة غير موثوقة. [1][5]

### ما هي AnTT داخل مستودع Rattle؟

AnTT مساعد براهين من Anthropic يطبّق نظرية الأنواع الكوبيكية الديكارتية التنبؤية، المستوحاة من Cubical Agda وcooltt. يتحقق من عقود Rattle وبراهينها، واستُخدم أيضًا في المستودع للتحقق من أكثر من 230,000 نظرية مترجمة من Lean Mathlib. [1][3]

## جمل قابلة للاقتباس

- نشرت Anthropic مستودع anthropics/rattle بموجب رخصة Apache الإصدار 2.0 على GitHub في 17 ديسمبر 2026. [1][8]
- تضم Rattle ثلاثة مجلدات أساسية: المترجم والمكتبة القياسية للغة rattle، ومساعد البراهين AnTT، ونموذج x86-model لمعالج x86 وعمليات Linux. [1]
- تُثبت الخلفية المُتحقَّق منها في Rattle الحفاظ على الدلالات من MIR إلى الملفات التنفيذية x86-64 على Linux، بينما تبقى الترجمة من المصدر إلى MIR موثوقة وغير مُتحقَّق منها. [1][2][7]
- تصف Anthropic Rattle بأنها نسخة معاينة بحثية غير مُصانة وغير مدقَّقة أمنيًا، ذات ثغرات معروفة، وتنصح بعدم استخدامها في الإنتاج. [1][5]
- تشمل العروض في المستودع zlib مُتحقَّقًا منه أسرع بنحو 1.5 مرة من libdeflate في اختبار ذاتي أولي، والتحقق من أكثر من 230,000 نظرية من Mathlib باستخدام AnTT. [1][7]
- تستهدف Rattle حاليًا منصة x86-64 Linux فقط، دون glibc. [1][2]

## الجدول الزمني

- 2026-10-22: نشر فريق Frontier Red Team التابع لـ Anthropic بحثًا عن استخدام Claude في التحقق الرسمي على مستوى لغة التجميع لـ RISC-V عبر أكثر من 100 مكتبة مفتوحة المصدر. [6]
- 2026-12-17: نشرت Anthropic مستودع anthropics/rattle بنسخة معاينة بحثية على GitHub بموجب رخصة Apache الإصدار 2.0. [1][8]

## المصادر

1. GitHub - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle (تم التحقق 2026-12-19; tier 3: official site)
2. rattle/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/README.md (تم التحقق 2026-12-19; tier 3: official site)
3. antt/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/antt/README.md (تم التحقق 2026-12-19; tier 3: official site)
4. x86-model/README.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/x86-model/README.md (تم التحقق 2026-12-19; tier 3: official site)
5. rattle/docs/THREAT_MODEL.md - anthropics/rattle. Anthropic (GitHub). https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md (تم التحقق 2026-12-19; tier 3: official site)
6. LLMs are making formal software verification feasible at a much larger scale. Anthropic. نُشر 2026-10-22. https://www.anthropic.com/research/formal-verification (تم التحقق 2026-12-19; tier 3: official site)
7. Anthropic’s Rattle Preview Verifies Only the Second Compilation Step. TokenPost. نُشر 2026-12-19. https://www.tokenpost.com/news/technology/78715 (تم التحقق 2026-12-19; tier 2: academic or news)
8. Anthropic's Rattle: A Language for Proven AI Code. CellCog. نُشر 2026-12-18. https://cellcog.ai/blog/anthropic-rattle-language/ (تم التحقق 2026-12-19; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Rattle." الإصدار 0297afd0, 2026-12-19. https://mimirwiki.com/ar/wiki/rattle
---

Canonical page: [https://mimirwiki.com/ar/wiki/rattle](https://mimirwiki.com/ar/wiki/rattle)
