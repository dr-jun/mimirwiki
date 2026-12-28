---
title: "Asahi Linux"
subtitle: "نظام Linux لأجهزة Mac المزودة بشرائح M1 وM2 وM3 من Apple"
canonical_url: https://mimirwiki.com/ar/wiki/asahi-linux
language: ar
page_class: entity
revision_sha256: 90a030dd2f5d6cdae2f876b47c18681a29211949bed28e2d8b88b96399f8eea0
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/ar/wiki/asahi-linux.md
  txt: https://mimirwiki.com/ar/wiki/asahi-linux.txt
  json: https://mimirwiki.com/ar/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/ar/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/ar/wiki/asahi-linux](https://mimirwiki.com/ar/wiki/asahi-linux)

# Asahi Linux

> يمكن تثبيت Asahi Linux على أجهزة Mac المزودة بشرائح M1 وM2 وM3، ولا يمكن تثبيته على أجهزة M4 أو M5 أو M6. ولهذه الأجهزة يوجد مشروعان آخران: Gravity Linux (لشريحة M4) ونسخة البيتا من Aurora Silicon (من M1 إلى M6). الإصدار الموصى به هو Fedora Asahi Remix المبني على Fedora Linux 45. يبدأ التثبيت بأمر واحد في تطبيق Terminal داخل macOS، ويبقى نظام macOS على جهاز Mac إلى جانب Linux. تسمح Apple بتشغيل أنظمة تشغيل أخرى على هذه الأجهزة، لذا لا حاجة لكسر الحماية (jailbreak). وحتى 28 ديسمبر 2026، لا تعمل الشاشات عبر منفذ USB-C ولا أجهزة Thunderbolt ولا ميزة Touch ID، كما أن الرسوميات ثلاثية الأبعاد على أجهزة M3 لم تكتمل بعد.

Asahi Linux هو مشروع تطوعي يتيح تشغيل نظام التشغيل Linux على أجهزة Mac المبنية بشرائح Apple الخاصة. تُسمى نسخته الجاهزة للتثبيت Fedora Asahi Remix، وهي مطورة بالتعاون مع Fedora Project.

**يُعرف أيضاً بـ:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux على معالجات Apple Silicon

## حقائق أساسية

- **يعمل على:** أجهزة Mac المزودة بشرائح M1 وM2 وM3 (باستثناء Mac Studio بشريحة M3 Ultra) (بتاريخ 2026-12-28) [5]
- **لا يثبت على:** أجهزة Mac المزودة بشرائح A18 Pro (جهاز MacBook Neo) وM4 وM5 وM6 (بتاريخ 2026-12-28) [6]
- **الإصدار الموصى به:** Fedora Asahi Remix، المبني على Fedora Linux 45 (بتاريخ 2026-12-28) [2]
- **نظام macOS بعد التثبيت:** يبقى على جهاز Mac؛ ويختار المالك النظام الذي يريد بدء تشغيله (بتاريخ 2026-12-28) [16]
- **مساحة القرص الفارغة:** يترك برنامج التثبيت 38 GB فارغة لتحديثات macOS، لذا يلزم توفر مساحة أكبر من 38 GB (بتاريخ 2026-12-28) [16]
- **دعم شريحة M3:** منذ 6 سبتمبر 2026؛ الرسوميات ثلاثية الأبعاد غير مكتملة (بتاريخ 2026-12-28) [9]

## معلومات أساسية

- **النوع:** مشروع تطوعي؛ برمجيات حرة ومفتوحة المصدر [1]
- **المؤسس:** Hector Martin (المعروف باسم marcan) [1]
- **الشرائح المدعومة:** M1 وM2 وM3 (باستثناء M3 Ultra) (بتاريخ 2026-12-28) [5]
- **الإصدار الموصى به:** Fedora Asahi Remix (مبني على Fedora Linux 45) (بتاريخ 2026-12-28) [2]
- **بيئات سطح المكتب:** KDE Plasma 6.8 (الافتراضية)، وGNOME 51 (بتاريخ 2026-12-28) [2]
- **معايير الرسوميات:** OpenGL 4.6، وOpenGL ES 3.2، وOpenCL 3.0، وVulkan 1.4 (بتاريخ 2026-12-28) [2]
- **أحدث تقرير تقدم:** 27 ديسمبر 2026 (نواة Linux 7.4) [10]
- **الشيفرة المنتجة بالذكاء الاصطناعي التوليدي:** غير مقبولة [11]
- **الموقع الإلكتروني:** https://asahilinux.org/ [1]

## ما هو Asahi Linux

يجلب مشروع Asahi Linux نظام التشغيل Linux إلى أجهزة Mac المزودة بشرائح Apple الخاصة. أسسه **Hector Martin**، وكانت أهدافه الأولى هي أجهزة Mac mini وMacBook Air وMacBook Pro لعام 2020 المزودة بشريحة M1. يتمثل الهدف في تقديم نظام Linux يمكن للناس استخدامه يومياً. تعني كلمة Asahi الشمس المشرقة باللغة اليابانية، وهي أيضاً الاسم الياباني لتفاح McIntosh الذي استمد منه جهاز Mac اسمه.[1]

لا تنشر Apple وثائق حول كيفية عمل هذه الشرائح. ويكتشف المطورون ذلك عبر دراسة العتاد، ثم يكتبون برامج التشغيل (drivers)، وهي البرامج التي تجعل كل جزء من الحاسوب يعمل. ويرسلون شيفرتهم البرمجية إلى مشروع Linux الرئيسي لكي تتمكن توزيعات Linux الأخرى من استخدامها.[1]

تتيح Apple للمالكين بدء تشغيل أنظمة تشغيل أخرى على أجهزة Mac هذه، لذا لا حاجة لكسر الحماية (jailbreak). ويؤكد المشروع أن برمجياته قانونية للمشاركة والاستخدام طالما أنها لا تأخذ أي شيفرة برمجية من نظام macOS.[1] ولا يقبل المشروع المساهمات المصنوعة بواسطة الذكاء الاصطناعي التوليدي، معللاً ذلك بالمخاطر القانونية ومبادئه الخاصة بالبرمجيات الحرة.[11]

## أجهزة Mac التي يمكنها تشغيل Asahi Linux

حتى 28 ديسمبر 2026، يمكن تثبيت Asahi Linux على أجهزة Mac المزودة بشرائح M1 وM2 وM3، باستثناء جهاز Mac Studio المزود بشريحة M3 Ultra. ولا يمكن تثبيته على أجهزة Mac المزودة بشرائح A18 Pro أو M4 أو M5 أو M6.[3][4][5][6][7][8]

| جيل الشريحة | برنامج التثبيت | تسريع GPU | وضع السكون | المصدر |
| --- | --- | --- | --- | --- |
| M1 (M1 وPro وMax وUltra) | جميع الطرازات مدعومة | مدعوم | مدعوم | [3] |
| M2 (M2 وPro وMax وUltra) | مدعوم باستثناء Mac Pro (قيد التطوير) | مدعوم | مدعوم | [4] |
| M3 (M3 وPro وMax) | أجهزة iMac وMacBook Air وMacBook Pro مدعومة | M3 قيد التطوير؛ Pro وMax ليس بعد | مدعوم | [5] |
| M3 Ultra (Mac Studio) | غير مدعوم | ليس بعد | مدعوم | [5] |
| A18 Pro (MacBook Neo) | غير مدعوم | ليس بعد | ليس بعد | [6] |
| M4 (M4 وPro وMax) | غير مدعوم | ليس بعد | ليس بعد | [6] |
| M5 (M5 وPro وMax وUltra) | غير مدعوم | ليس بعد | ليس بعد | [7] |
| M6 | غير مدعوم | ليس بعد | ليس بعد | [8] |

في الجدول، تعني كلمة **مدعوم** أن الميزة تعمل في نواة Linux الخاصة بالمشروع أو في النواة القياسية. والنواة (kernel) هي البرنامج الأساسي لنظام التشغيل.[3][4][5] وتختلف صفحات المشروع بشأن جهاز Mac Pro المزود بشريحة M2 Ultra؛ إذ تدرجه صفحة Fedora Asahi Remix على أنه مدعوم، بينما يدرج جدول M2 برنامج تثبيته على أنه قيد التطوير.[2][4]

يقبل برنامج التثبيت أجهزة M3 Mac منذ 6 سبتمبر 2026.[9] ويسرد تقرير المشروع الصادر في 27 ديسمبر 2026 التغييرات الأخرى التي أُنجزت خلال العام:[10]

- تشغيل مقاطع الفيديو عبر عتاد الفيديو المدمج في الشريحة.
- عمل شاشات MacBook Pro بمعدل تحديث 120 Hz.
- عمل مستشعر الإضاءة.
- تحسن صوت مكبرات الصوت والميكروفونات، وإطالة عمر البطارية في معظم أجهزة Mac المدعومة.
- تجاهل لوحة التتبع لراحة اليد.
- قدرة الآلات الافتراضية، التي تشغل نظام تشغيل ثانياً داخل Linux، على استخدام التسريع العتادي على أجهزة M3 Mac.

## كيفية تثبيت Asahi Linux

يوصي مشروع Asahi Linux باستخدام **Fedora Asahi Remix**، وهي نسخة من Fedora Linux 45 يطورها بالتعاون مع Fedora Project. بيئة سطح المكتب الافتراضية هي KDE Plasma 6.8، كما تتوفر بيئة GNOME 51 ونسخة مصغرة ونسخة للخوادم.[2]

لتثبيتها، افتح تطبيق Terminal في نظام macOS، وشغّل هذا الأمر، ثم اتبع الأسئلة التي تظهر على الشاشة:[2]

`curl https://alx.sh | sh`

أمور يجب معرفتها قبل التثبيت:[16]

- يبقى نظام macOS على جهاز Mac، ويختار المالك النظام الذي يريد بدء تشغيله. وينصح المشروع بعدم مسح نظام macOS.
- يترك برنامج التثبيت دائماً مساحة 38 GB فارغة على القرص لتحديثات macOS، لذا يحتاج جهاز Mac إلى مساحة فارغة أكبر من ذلك.
- لا تستطيع أجهزة Mac هذه بدء تشغيل Linux من محرك أقراص USB.
- لا يوجد برنامج إزالة تثبيت تلقائي، بل يُزال Linux عن طريق حذف أقسام القرص الخاصة به يدوياً.
- لا يمكن لأجهزة iPad وiPhone تشغيله.

في أجهزة Mac المدعومة، تعمل الشاشة ولوحة المفاتيح ولوحة التتبع ومكبرات الصوت والميكروفون والكاميرا وشبكة Wi-Fi وتقنية Bluetooth ومنفذ USB 3.0 عبر USB-C. وقد اجتازت برامج تشغيل الرسوميات الاختبارات الرسمية لمعايير OpenGL 4.6 وOpenGL ES 3.2 وOpenCL 3.0 وVulkan 1.4، وهي المعايير التي تستخدمها الألعاب والبرامج ثلاثية الأبعاد.[2]

## ما الذي لا يعمل في Asahi Linux حتى الآن

لا تعمل بعض أجزاء أجهزة Mac المدعومة في ظل نظام Asahi Linux حتى تاريخ 28 ديسمبر 2026.

- **الشاشات عبر منفذ USB-C**: غير مدعومة. وفي أجهزة Mac المزودة بمنفذ HDMI، يمكن توصيل الشاشة عبره.[2]
- **أجهزة Thunderbolt وUSB4**: غير مدعومة في الإصدار المنشور، ولدى المطورين شيفرة برمجية تجريبية لها.[2][10]
- **Touch ID**: مستشعر بصمة الإصبع لا يعمل.[2]
- **ProMotion وHDR**: لا تستطيع الشاشة تغيير معدل التحديث تلقائياً، كما أن النطاق الديناميكي العالي غير متاح.[2]
- **بطاقات الرسوميات في جهاز Mac Pro**: غير مدعومة.[2]
- **الرسوميات ثلاثية الأبعاد على أجهزة M3 Mac**: برنامج تشغيل الرسوميات غير مكتمل، لذا تعمل البرامج والألعاب ثلاثية الأبعاد ببطء.[5][9]

## نظام Linux على أجهزة Mac بشرائح M4 وM5 وM6

لا يمكن تثبيت Asahi Linux على أجهزة Mac المزودة بشرائح M4 أو M5 أو M6.[6][7][8] وفي ديسمبر 2026 قدم مطوروه الشيفرة البرمجية الأولى لأجهزة M5 Mac، وهي لا تصل إلا إلى شاشة بدء التشغيل.[10][12]

أصدر مشروعان آخران نظام Linux لأجهزة Mac الأحدث، وقد نشر موقع أخبار Linux المعروف باسم Phoronix تقارير عن كليهما في ديسمبر 2026.[13][14]

| المشروع | الشرائح التي يقول إنه يدعمها | أحدث الأخبار | المصدر |
| --- | --- | --- | --- |
| Asahi Linux | M1 وM2 وM3 | تقرير التقدم في 27 ديسمبر 2026 | [5][10] |
| Gravity Linux | M4 وجهاز MacBook Neo (A18 Pro) | 13 ديسمبر 2026 | [13] |
| Aurora Silicon (نسخة بيتا) | من M1 إلى M6 وجهاز MacBook Neo | 22 ديسمبر 2026 | [14][15] |

يقول مشروع Gravity Linux إن جميع أجهزة M4 Mac وجهاز MacBook Neo ينبغي أن تعمل بشكل جيد، وتشمل مشكلاته المعروفة مستشعر بصمة الإصبع وبعض أجهزة USB وتقنية HDR.[13] ويصف مشروع Aurora Silicon إصداره بأنه نسخة بيتا (beta)، أي نسخة تجريبية، ويختلف مستوى الدعم فيه من شريحة إلى أخرى. وهو يتوفر بإصدارات مبنية على Fedora وUbuntu وDebian وArch Linux وNixOS وOmarchy.[14]

يفيد موقع Phoronix بأن كلا المشروعين يستخدمان الذكاء الاصطناعي بكثافة لتسريع عملهما، في حين لا يقبل مشروع Asahi Linux المساهمات المصنوعة بواسطة الذكاء الاصطناعي التوليدي.[11][15]

## الأسئلة الشائعة

### ما هو Asahi Linux؟

Asahi Linux هو مشروع تطوعي يتيح تشغيل نظام Linux على أجهزة Mac المزودة بشرائح Apple الخاصة. أسسه Hector Martin بدءاً بأجهزة M1 Mac الصادرة عام 2020. نسخته الجاهزة للتثبيت هي Fedora Asahi Remix، المطورة بالتعاون مع Fedora Project. [1][2]

### ما هي أجهزة Mac التي يمكنها تشغيل Asahi Linux؟

يمكن تثبيت Asahi Linux على أجهزة Mac المزودة بشرائح M1 وM2 وM3، وهي: MacBook Air وMacBook Pro وiMac وMac mini، إضافة إلى Mac Studio بشرائح M1 أو M2. أما جهاز Mac Studio المزود بشريحة M3 Ultra فغير مدعوم. وبالنسبة لجهاز M2 Mac Pro، تختلف صفحات المشروع نفسها؛ إذ تدرجه إحداها على أنه مدعوم بينما تذكر أخرى أن برنامج التثبيت لا يزال قيد التطوير. هذه هي الحالة في 28 ديسمبر 2026. [2][3][4][5]

### هل يمكنني تشغيل Linux على جهاز Mac بشريحة M4 أو M5 أو M6؟

ليس عبر Asahi Linux، فهو لا يثبت على أجهزة Mac بشرائح M4 أو M5 أو M6 حتى تاريخ 28 ديسمبر 2026. لكن هناك مشروعين آخرين يغطيان هذه الأجهزة؛ إذ يدعم Gravity Linux أجهزة M4 Mac وجهاز MacBook Neo، بينما تغطي نسخة البيتا من Aurora Silicon الشرائح من M1 إلى M6. وقد نشر موقع Phoronix تقارير عن كليهما في ديسمبر 2026. [6][7][8][13][14][15]

### كيف أثبت Asahi Linux؟

على جهاز Mac مزود بشريحة M1 أو M2 أو M3، افتح تطبيق Terminal في نظام macOS، وشغّل الأمر curl https://alx.sh | sh ثم اتبع الأسئلة التي تظهر على الشاشة. يبقى نظام macOS على جهاز Mac، وتختار أنت النظام الذي تريد بدء تشغيله. يترك برنامج التثبيت مساحة 38 GB فارغة لتحديثات macOS، لذا يحتاج جهاز Mac إلى مساحة فارغة أكبر من ذلك. [2][16]

### هل تسمح Apple بتشغيل Linux على أجهزة Mac، وهل Asahi Linux قانوني؟

نعم. فقد دمجت Apple ميزة في أجهزة Mac هذه تتيح للمالكين بدء تشغيل أنظمة تشغيل أخرى دون كسر الحماية (jailbreak). ويقول مشروع Asahi Linux إن برمجياته قانونية للمشاركة والاستخدام طالما أنها لا تأخذ أي شيفرة برمجية من نظام macOS. [1]

### ما الذي لا يعمل في Asahi Linux حتى الآن؟

حتى 28 ديسمبر 2026، لا يدعم Asahi Linux الشاشات عبر منفذ USB-C، ولا أجهزة Thunderbolt وUSB4، ولا ميزة Touch ID، ولا ProMotion، ولا HDR، ولا بطاقات الرسوميات في جهاز Mac Pro. وفي أجهزة M3 Mac، تعمل الرسوميات ثلاثية الأبعاد ببطء لأن برنامج تشغيل الرسوميات غير مكتمل. [2][5][9]

## جمل قابلة للاقتباس

- Asahi Linux هو مشروع تطوعي أسسه Hector Martin، يتيح تشغيل نظام Linux على أجهزة Mac المزودة بشرائح Apple الخاصة. [1]
- حتى 28 ديسمبر 2026، يمكن تثبيت Asahi Linux على أجهزة Mac المزودة بشرائح M1 وM2 وM3، باستثناء جهاز M3 Ultra Mac Studio، ولا يمكن تثبيته على أجهزة Mac المزودة بشرائح A18 Pro أو M4 أو M5 أو M6. [3][4][5][6][7][8]
- يدعم Asahi Linux رسمياً أجهزة M3 Mac منذ 6 سبتمبر 2026، لكن الرسوميات ثلاثية الأبعاد عليها لم تكتمل بعد. [5][9]
- تستند Fedora Asahi Remix، وهي نسخة Linux التي يوصي بها المشروع، إلى Fedora Linux 45. [2]
- يُبقي برنامج تثبيت Asahi Linux نظام macOS على جهاز Mac ويترك دائماً مساحة 38 GB فارغة على القرص لتحديثات macOS. [16]
- لا يقبل مشروع Asahi Linux المساهمات المصنوعة بواسطة الذكاء الاصطناعي التوليدي. [11]
- أفاد موقع Phoronix في ديسمبر 2026 بأن Gravity Linux يدعم أجهزة M4 Mac وبأن نسخة البيتا من Aurora Silicon تغطي أجهزة Mac من M1 إلى M6. [13][14]

## الجدول الزمني

- 2020: شركة Apple تبيع أول أجهزة Mac مزودة بشريحتها الخاصة M1، وهي الأهداف الأولى لمشروع Asahi Linux. [1]
- 2026-09-06: برنامج تثبيت Asahi Linux يدعم رسمياً أجهزة M3 Mac. [9]
- 2026-12-13: مشروع Gravity Linux يعلن عن دعم أجهزة M4 Mac وجهاز MacBook Neo. [13]
- 2026-12-22: مشروع Aurora Silicon يطلق نسخة بيتا لأجهزة Mac بشرائح من M1 إلى M6. [14][15]
- 2026-12-27: مشروع Asahi Linux ينشر تقرير التقدم الخاص بنواة Linux 7.4، متضمناً الشيفرة البرمجية الأولى لأجهزة M5 Mac. [10][12]

## المصادر

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (تم التحقق 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (تم التحقق 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (تم التحقق 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (تم التحقق 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (تم التحقق 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (تم التحقق 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (تم التحقق 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (تم التحقق 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. نُشر 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (تم التحقق 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. نُشر 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (تم التحقق 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (تم التحقق 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. نُشر 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (تم التحقق 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. نُشر 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (تم التحقق 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. نُشر 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (تم التحقق 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. نُشر 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (تم التحقق 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (تم التحقق 2026-12-28; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Asahi Linux." الإصدار 90a030dd, 2026-12-28. https://mimirwiki.com/ar/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/ar/wiki/asahi-linux](https://mimirwiki.com/ar/wiki/asahi-linux)
