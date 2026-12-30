---
title: "Dither (لغة برمجة)"
subtitle: "لغة للرسم والصوت على CPU وGPU"
canonical_url: https://mimirwiki.com/ar/wiki/dither-lang
language: ar
page_class: entity
revision_sha256: de934bc6ec0ba47718e15d1122d21e1ec6b91968d9512f70c4157766ea5f951e
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/dither-lang.md
  txt: https://mimirwiki.com/ar/wiki/dither-lang.txt
  json: https://mimirwiki.com/ar/wiki/dither-lang.json
  jsonld: https://mimirwiki.com/ar/wiki/dither-lang.jsonld
translations:
  en: https://mimirwiki.com/wiki/dither-lang
  ko: https://mimirwiki.com/ko/wiki/dither-lang
  ja: https://mimirwiki.com/ja/wiki/dither-lang
  zh: https://mimirwiki.com/zh/wiki/dither-lang
  es: https://mimirwiki.com/es/wiki/dither-lang
  de: https://mimirwiki.com/de/wiki/dither-lang
  fr: https://mimirwiki.com/fr/wiki/dither-lang
  pt: https://mimirwiki.com/pt/wiki/dither-lang
  ru: https://mimirwiki.com/ru/wiki/dither-lang
  it: https://mimirwiki.com/it/wiki/dither-lang
  hi: https://mimirwiki.com/hi/wiki/dither-lang
---

> Canonical page: [https://mimirwiki.com/ar/wiki/dither-lang](https://mimirwiki.com/ar/wiki/dither-lang)

# Dither (لغة برمجة)

> Dither هي لغة برمجة ابتكرها Lingdong Huang في مختبر MIT Media Lab لإنشاء برامج رسوميات وصوت تعمل على وحدات المعالجة المركزية (CPU) ووحدات معالجة الرسوميات (GPU). ويمكن للمبرمجين تشغيل الشيفرة نفسها مباشرة في الوضع المُفسَّر أو تحويلها إلى C أو JavaScript بعد الانتهاء. وتُصرِّف Dither الشيفرة مباشرة إلى مُظلِّلات (shaders)، وهي برامج صغيرة تعمل على بطاقة الرسوميات، كما تدعم أنظمة Windows وmacOS وLinux ومتصفحات الويب. وبإمكان أي شخص تجربة Dither دون تثبيتها عبر محرر إلكتروني في المتصفح، ويوضح المطوّر أن اللغة لا تزال قيد التطوير النشط وتضم أجزاءً غير مكتملة.

Dither هي لغة برمجة مُصممة للبرمجة الإبداعية (creative coding)، أي كتابة برامج ترسم الصور وتُولّد الصوت. ويعمل Lingdong Huang من مجموعة Future Sketches في مختبر الوسائط بمعهد ماساتشوستس للتكنولوجيا (MIT Media Lab) على تطوير Dither منذ عام 2025. ويمكن للمبرمجين تشغيل شيفرة Dither مباشرة دون تصريف، أو تحويلها إلى لغة C أو JavaScript أو مُظلِّلات بطاقة الرسوميات (shaders).

**يُعرف أيضاً بـ:** dither-lang, لغة Dither, LingDong Dither

## حقائق أساسية

- **المبتكر:** Lingdong Huang (MIT Media Lab، مجموعة Future Sketches) [7]
- **أول إصدار ثنائي:** v0.0.1 (11 أغسطس 2025) [3]
- **أحدث إصدار:** v0.0.4 (5 أكتوبر 2026) (بتاريخ 2026-12-30) [3]
- **المنصات المدعومة:** Windows وmacOS وLinux ومتصفحات الويب [2]
- **أهداف التنفيذ:** آلة Dither الافتراضية، وC، وJavaScript/HTML، ومُظلِّلات GPU [2]
- **حالة التطوير:** قيد التطوير النشط؛ بعض المكونات لا تعمل بالكامل بعد (بتاريخ 2026-12-30) [2]

## معلومات أساسية

- **الاسم:** Dither (dither-lang) [2]
- **المطوّر:** Lingdong Huang [1]
- **المجموعة البحثية:** مجموعة Future Sketches، مختبر MIT Media Lab [7]
- **الغرض:** البرمجة الإبداعية للرسوميات البصرية والصوت [1]
- **أول إصدار ثنائي:** v0.0.1 (11 أغسطس 2025) [3]
- **أحدث إصدار:** v0.0.4 (5 أكتوبر 2026) (بتاريخ 2026-12-30) [3]
- **امتداد الملف:** .dh [2]
- **أوضاع التنفيذ:** مُفسَّر (Dither VM) ومُصرَّف (C وJavaScript) [2]
- **دعم GPU:** تصريف شيفرة Dither مباشرة إلى مُظلِّلات (shaders) [2]
- **المنصات:** Windows وmacOS وLinux ومتصفحات الويب [2]
- **أدوات المتصفح:** محرر نصوص عبر الإنترنت ومحرر قائم على الكتل [1]
- **رخصة المستودع:** لا توجد رخصة مدرجة على GitHub (بتاريخ 2026-12-30) [2]

## ما هي Dither

Dither هي لغة برمجة أُنشئت للبرمجة الإبداعية، أي بناء الفنون البصرية والرسوميات التفاعلية والصوت باستخدام الشيفرة البرمجية.[1][2] ويطور Lingdong Huang لغة Dither بصفته طالب ماجستير في سنته الأولى ضمن مجموعة Future Sketches في مختبر الوسائط بمعهد ماساتشوستس للتكنولوجيا (MIT Media Lab).[1][7] وقد حصل Huang على درجة البكالوريوس في علوم الحاسوب والفنون من جامعة كارنيغي ميلون (Carnegie Mellon University) عام 2019.[7]

تدرس مجموعة Future Sketches البرمجيات بوصفها مادة للفن والتصميم وتبني أدوات للبرمجة الإبداعية.[8] ووفقاً لموقع Dither الإلكتروني، يمكن للمبرمجين تشغيل شيفرة Dither فوراً دون خطوة بناء، أو تحويل الشيفرة المكتملة إلى لغة C أو JavaScript.[1][2] كما يمكن للمبرمجين كتابة المُظلِّلات (shaders)، وهي برامج صغيرة تعمل على بطاقة الرسوميات (GPU)، باللغة نفسها.[1][2]

يذكر الموقع الرسمي للغة Dither أن صياغتها تبدو مألوفة للقادمين من اللغات الشبيهة بلغة C.[1] ويقدم الموقع اللغة بمثال الإخراج المكوّن من سطر واحد `io.println("hello world from dither!")`.[1]

## ميزات Dither

تُدرج وثائق Dither خمسة خيارات تصميمية أساسية للغة اعتمدها مبتكرها.[1][2]

- **الاختيار بين التفسير والتصريف:** يمكن للمبرمجين تشغيل الشيفرة مباشرة في الوضع المُفسَّر أثناء التحرير، ثم ترجمتها إلى C أو JavaScript عند الانتهاء.[2]
- **استنتاج الأنواع:** تكتشف Dither تلقائياً نوع البيانات لكل متغير، فلا يضطر المبرمجون إلى كتابة تسميات الأنواع على كل متغير.[1][2]
- **حسابات المتجهات والمصفوفات المدمجة:** تُدمج العمليات على المتجهات والمصفوفات (شبكات الأرقام المستخدمة لتحديد المواضع ثنائية وثلاثية الأبعاد) في بنية الصياغة مباشرة.[1][2]
- **مكتبات البكسل والصوت:** تركز المكتبات القياسية على رسم وحدات البكسل على الشاشة وإرسال الصوت إلى مكبرات الصوت.[1][2]
- **محررات المتصفح:** يوفر الموقع الرسمي محرر شيفرة عبر الإنترنت ومحرراً شبيهاً ببيئة Scratch يتيح للمستخدمين سحب الكتل وتوصيلها.[1]

وعلى المستوى الداخلي، تُحوّل Dither أولاً الشيفرة المصدرية إلى تمثيل وسيط منخفض المستوى (intermediate representation).[2] ثم تترجم Dither تلك الشيفرة الوسيطة إلى C أو JavaScript، أو تُشغّلها مباشرة داخل آلة Dither الافتراضية (برنامج ينفّذ الشيفرة خطوة بخطوة).[2]

## كيفية تشغيل Dither

يمكن للمستخدمين تجربة Dither دون تثبيت أي برمجيات عبر فتح محرر الشيفرة الإلكتروني أو محرر الكتل على موقع Dither الرسمي.[1][2] وللاستخدام المحلي، يوزّع المبتكر أدوات سطر أوامر لأنظمة macOS وWindows وLinux، إلى جانب تطبيق سطح مكتب لنظام macOS يُسمى `DitherIDE`.[3]

يوضح الجدول أدناه الخيارات الأربعة الرئيسية لسطر الأوامر الموثّقة في مستودع Dither.[2]

| الأمر | الوظيفة |
| --- | --- |
| `dither -x file.dh` | التشغيل المباشر في الوضع المُفسَّر على آلة Dither الافتراضية |
| `dither -xvt c file.dh` | الترجمة إلى لغة C والتشغيل (يتطلب مُصرِّف C مثل GCC أو Clang أو MSVC) |
| `dither -xvt html file.dh` | الترجمة إلى JavaScript وتشغيل خادم محلي للتنفيذ في متصفح الويب |
| `dither -i` | فتح صدفة تفاعلية لإدخال الشيفرة سطراً تلو الآخر |

يتطلب بناء Dither من الشيفرة المصدرية توفر مُصرِّف C/C++ (مثل GCC أو Clang أو MSVC) وبيئة Node.js بالإصدار 18 أو أحدث، وفقاً لدليل التطوير في المستودع.[4] كما يتطلب تشغيل التطبيقات الرسومية المحلية من المصدر تصريف واجهة نوافذ خلفية خاصة بالمنصة، مثل Cocoa على macOS أو X11/GLX على Linux.[4]

## الرسوميات والصوت في Dither

تربط Dither ميزات العتاد مثل الرسوميات والصوت بواجهات البرمجة الأصلية لكل نظام تشغيل، مع الحفاظ على واجهة Dither موحدة ومتسقة.[2] ويعرض الموقع الرسمي أربع وحدات إبداعية رئيسية: الرسم ثنائي الأبعاد (`std/drw`)، وإخراج الصوت المباشر (`std/snd`)، والتصيير ثلاثي الأبعاد المُسرَّع عبر GPU (`std/rdr`)، ومُظلِّلات الشذرات على GPU (`std/frag`).[1] ويشير الموقع إلى أن وحدة الرسم ثنائي الأبعاد تستخدم أوامر شبيهة بأداة Processing، وهي أداة أخرى مخصصة للبرمجة البصرية.[1]

يضم مستودع Dither ملفات نماذج بامتداد `.dh` داخل مجلد `examples` تغطي الرسم التفاعلي (`mousepaint.dh`)، والصوت (`piano.dh`)، والإضاءة (`light2d.dh`)، وتشتيت الألوان أو التنقيط (`odither.dh`).[5] كما يدير المبتكر Lingdong Huang مستودعاً منفصلاً على GitHub باسم `dither-sketches` يحتوي على مشاهد ثلاثية الأبعاد وألعاب ومناظر طبيعية توليدية مكتوبة بلغة Dither.[2][6]

## حالة التطوير وإصدارات Dither

يوضح Lingdong Huang في مقدمة ملف README الخاص بلغة Dither أن اللغة قيد التطوير النشط وأن بعض المكونات لا تعمل بالكامل بعد.[2] وتسجّل صفحة الإصدارات على GitHub أربعة إصدارات ثنائية بين أغسطس 2025 وأكتوبر 2026.[3]

- **v0.0.1 (11 أغسطس 2025):** أول إصدار تجريبي لسطر الأوامر لأنظمة macOS وWindows وLinux.[3]
- **v0.0.2 (13 نوفمبر 2025):** إضافة الصدفة التفاعلية `-i`، وإعادة تسمية المكتبات القياسية، وتوسيع وحدات الماكرو.[3]
- **v0.0.3 (3 أبريل 2026):** طرح حزمة تجريبية بحجم 8 MB تضم بيئة تطوير متكاملة لسطح المكتب على macOS وأدوات سطر الأوامر.[3]
- **v0.0.4 (5 أكتوبر 2026):** أحدث إصدار ثنائي حتى تاريخ 30 ديسمبر 2026، ويوفر أدوات سطر الأوامر (CLI) لأنظمة macOS وWindows وLinux بالإضافة إلى تطبيق `DitherIDE` لنظام macOS.[3]

وحتى تاريخ 30 ديسمبر 2026، لا يُدرج مستودع Dither على GitHub أي رخصة برمجية.[2]

## الأسئلة الشائعة

### ما هي Dither؟

Dither هي لغة برمجة مُصممة للبرمجة الإبداعية، تتيح للمستخدمين كتابة برامج ترسم الصور وتُنتج الصوت. وتدعم تشغيل الشيفرة مباشرة في الوضع المُفسَّر، والتصريف إلى لغة C أو JavaScript، وتصريف الشيفرة إلى مُظلِّلات GPU. [1][2]

### من ابتكر Dither؟

ابتكر Lingdong Huang لغة Dither بصفته طالب ماجستير في سنته الأولى ضمن مجموعة Future Sketches في مختبر الوسائط بمعهد ماساتشوستس للتكنولوجيا (MIT Media Lab). وقد تخرج Huang في جامعة كارنيغي ميلون (Carnegie Mellon University) عام 2019 بشهادة في علوم الحاسوب والفنون. [1][7][8]

### كيف يمكنني تجربة Dither دون تثبيتها؟

يمكن لأي شخص تجربة Dither في متصفح الويب باستخدام المحرر الإلكتروني (Online Editor) أو محرر الكتل الشبيه ببيئة Scratch (Blocks Editor) على موقع Dither الرسمي. ويستطيع المستخدمون تعديل برامج النماذج وتشغيلها مباشرة على الصفحة دون تنزيل أي ملفات. [1][2]

### هل يمكن للغة Dither العمل على GPU؟

نعم، تُصرِّف Dither الشيفرة المكتوبة بها مباشرة إلى مُظلِّلات (shaders)، وهي برامج صغيرة تعمل على بطاقة الرسوميات (GPU). كما يعرض الموقع الرسمي تصييراً ثلاثي الأبعاد مُسرَّعاً عبر GPU إلى جانب مُظلِّلات الشذرات (fragment shaders). [1][2]

### ما الأنظمة التي تدعمها Dither؟

تعمل Dither ومكتباتها القياسية على أنظمة Windows وmacOS وLinux ومتصفحات الويب. ويوفر الإصدار v0.0.4 الصادر في 5 أكتوبر 2026 ملفات ثنائية لسطر الأوامر لأنظمة Windows وmacOS وLinux، بالإضافة إلى تطبيق سطح المكتب DitherIDE لنظام macOS. [2][3]

### هل اكتمل تطوير Dither؟

لا، يذكر المطوّر على صفحة Dither في GitHub أن اللغة قيد التطوير النشط ولا تزال تضم مكونات لا تعمل بالكامل. وحتى تاريخ 30 ديسمبر 2026، فإن أحدث إصدار هو v0.0.4 الصادر في 5 أكتوبر 2026. [2][3]

## جمل قابلة للاقتباس

- Dither هي لغة برمجة مخصصة للبرمجة الإبداعية يطورها Lingdong Huang في مجموعة Future Sketches بمختبر MIT Media Lab. [1][7]
- تترجم Dither الشيفرة المصدرية إلى صيغة وسيطة يمكن تشغيلها مباشرة على آلة Dither الافتراضية أو تصريفها إلى لغة C أو JavaScript. [2]
- تُصرِّف Dither شيفرة Dither مباشرة إلى مُظلِّلات بطاقة الرسوميات وتعمل مع مكتباتها القياسية على أنظمة Windows وmacOS وLinux ومتصفحات الويب. [1][2]
- تتضمن Dither استنتاجاً تلقائياً للأنواع، وعمليات مدمجة للمتجهات والمصفوفات، ومكتبات للبكسل والصوت، ومحرري نصوص وكتل يعملان في المتصفح. [1][2]
- صدر أول إصدار ثنائي من Dither، وهو v0.0.1، في 11 أغسطس 2025، وصدر أحدث إصدار، وهو v0.0.4، في 5 أكتوبر 2026. [3]
- يتطلب بناء Dither من الشيفرة المصدرية مُصرِّف C/C++ (مثل GCC أو Clang أو MSVC) وبيئة Node.js بالإصدار v18 أو أحدث. [4]
- يذكر مطوّر Dither أن اللغة قيد التطوير النشط مع وجود مكونات غير مكتملة، ولا يُدرج مستودع GitHub أي رخصة حتى تاريخ 30 ديسمبر 2026. [2]

## الجدول الزمني

- 2025-08-11: ينشر Lingdong Huang الإصدار v0.0.1، وهو أول إصدار ثنائي تجريبي لسطر الأوامر من لغة Dither. [3]
- 2025-11-13: يضيف الإصدار Dither v0.0.2 الصدفة التفاعلية -i ومكتبات قياسية محدّثة. [3]
- 2026-04-03: يقدم الإصدار Dither v0.0.3 حزمة تجريبية تضم بيئة تطوير متكاملة لسطح المكتب على macOS وأدوات CLI. [3]
- 2026-10-05: يوفر الإصدار Dither v0.0.4 ملفات ثنائية لسطر الأوامر لأنظمة macOS وWindows وLinux إلى جانب تطبيق DitherIDE لنظام macOS. [3]

## المصادر

1. Dither: a programming language for creative coding. Lingdong Huang. https://dither-lang.netlify.app/ (تم التحقق 2026-12-30; tier 3: official site)
2. LingDong-/dither-lang: A New Language for Creative Coding. GitHub. نُشر 2026-12-29. https://github.com/LingDong-/dither-lang (تم التحقق 2026-12-30; tier 3: official site)
3. Releases · LingDong-/dither-lang. GitHub. نُشر 2026-10-05. https://github.com/LingDong-/dither-lang/releases (تم التحقق 2026-12-30; tier 3: official site)
4. dither-lang/DEVELOPMENT.md. GitHub. https://github.com/LingDong-/dither-lang/blob/main/DEVELOPMENT.md (تم التحقق 2026-12-30; tier 3: official site)
5. dither-lang/examples. GitHub. https://github.com/LingDong-/dither-lang/tree/main/examples (تم التحقق 2026-12-30; tier 3: official site)
6. LingDong-/dither-sketches: Sketches in the Dither Programming Language. GitHub. https://github.com/LingDong-/dither-sketches (تم التحقق 2026-12-30; tier 3: official site)
7. Overview, Lingdong Huang. MIT Media Lab. https://www.media.mit.edu/people/lingdong/overview/ (تم التحقق 2026-12-30; tier 2: academic or news)
8. Overview, Future Sketches. MIT Media Lab. https://www.media.mit.edu/groups/future-sketches/overview/ (تم التحقق 2026-12-30; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Dither (لغة برمجة)." الإصدار de934bc6, 2026-12-30. https://mimirwiki.com/ar/wiki/dither-lang
---

Canonical page: [https://mimirwiki.com/ar/wiki/dither-lang](https://mimirwiki.com/ar/wiki/dither-lang)
