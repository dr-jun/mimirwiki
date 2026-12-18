---
title: "سakana Code"
subtitle: "إطار عمل وكيل البرمجة مفتوح المصدر الصادر عن شركة Sakana AI"
canonical_url: https://mimirwiki.com/ar/wiki/sakana-code
language: ar
page_class: entity
revision_sha256: dc3b0f1f3be4338caea07894ccf2c115cc2fcea27c972a8d652e992b4db0bbec
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/sakana-code.md
  txt: https://mimirwiki.com/ar/wiki/sakana-code.txt
  json: https://mimirwiki.com/ar/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/ar/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  es: https://mimirwiki.com/es/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/ar/wiki/sakana-code](https://mimirwiki.com/ar/wiki/sakana-code)

# سakana Code

> قدمت شركة Sakana AI برنامج Sakana Code لتمكين المطورين وغير المهندسين من فحص المستودعات، وتشغيل الأوامر المقيدة بالأذونات، وتوليد تقارير أو رسوم بيانية موثقة من المستندات المحلية والجداول الإحصائية. تم نشر المحرك الأساسي واجهة سطر الأوامر (CLI) على منصة جيت هب (GitHub) تحت رخصة أباتشي 2.0 (Apache 2.0) مع بنية إضافات تغطي حلقة التحكم، ومجموعة الأدوات، واجهة المستخدم، وموجه النظام القابل للتعديل، وبرمجيات الوساطة وابتش آسبامبلي (WebAssembly). وفي حين أن برنامج الإطار نفسه مفتوح المصدر، فإن تشغيل نموذج Fugu Max v2 الافتراضي يتطلب حساباً على منصة واجهة برمجة تطبيقات ساكانا (Sakana API Platform) تتم محاسبته حسب عدد الرموز (tokens)، مع توفر رصيد مجاني ترويجي بقيمة 10 دولارات حتى 31 يناير 2027.

سakana Code (ساكانا كود) هو إطار عمل لوكيل برمجة (coding agent harness) مفتوح المصدر وقابل للتوسيع، أصدرته شركة ساكانا إيه آي (Sakana AI) في 15 ديسمبر 2026، ويوفر تطبيق سطح مكتب واجهة سطر أوامر مقترنين افتراضياً بنموذج التنسيق Fugu Max v2.

**يُعرف أيضاً بـ:** SakanaCode, وكيل برمجة Sakana AI

## حقائق أساسية

- **المطور:** Sakana AI [1]
- **تاريخ الإصدار:** 15 ديسمبر 2026 [1]
- **الرخصة:** أباتشي 2.0 (المحرك الأساسي وواجهة سطر الأوامر) [1]
- **النموذج الافتراضي:** Fugu Max v2 (منصة واجهة برمجة تطبيقات Sakana) [1]
- **الأنظمة المدعومة:** تطبيق سطح مكتب لنظام macOS؛ واجهة سطر أوامر لنظامي macOS وLinux (مع التخطيط لدعم Windows) [1]

## معلومات أساسية

- **المطور:** Sakana AI [1]
- **الإصدار الأولي:** 15 ديسمبر 2026 [1]
- **المستودع:** github.com/SakanaAI/SakanaCode [2]
- **الرخصة:** Apache 2.0 [2]
- **النموذج الافتراضي:** Fugu Max v2 [1]
- **تسعير واجهة البرمجة:** 1.00 دولار للإدخال / 4.50 دولار للإخراج / 0.10 دولار للرموز المخزنة مؤقتاً لكل مليون رمز [4]

## نظرة عامة والهندسة المعمارية

سakana Code هو إطار عمل لوكيل برمجة مصمم لتنسيق نماذج اللغة عبر مسارات عمل تطوير Software وتطوير تحليل المستندات. أعلنت عنه شركة Sakana AI في 15 ديسمبر 2026، ويتم إصداره كتطبيق سطح مكتب لنظام التشغيل macOS إلى جانب واجهة سطر أوامر لنظامي macOS وLinux، مع إدراج دعم نظام Windows ضمن الخطط المستقبلية. تم نشر الكود المصدري للمحرك الأساسي وواجهة سطر الأوامر في مستودع GitHub العام SakanaAI/SakanaCode تحت رخصة Apache 2.0. وبدلاً من تقييد المستخدم بمسار عمل واحد، يوفر إطار العمل بنية إضافات معيارية تتيح للمطورين تبديل أو تمديد حلقة التحكم الخاصة بالوكيل، ومجموعة الأدوات المتاحة، واجهة المستخدم، وتوجيه النظام القابل للتعديل، وبرمجيات الوساطة القائمة على WebAssembly.[1][2][5]

## القدرات وسير العمل

إلى جانب قراءة وتعديل الكود المصدري، يستطيع Sakana Code فحص الملفات المحلية، وتنفيذ أوامر شل (shell) بإذن صريح من المستخدم، وتحليل مستندات العمل أو جداول البيانات لإنتاج تقارير ورسوم بيانية موثقة. ووفقاً لملاحظات الإصدار الخاصة بشركة Sakana AI والتغطية الصحفية التكنولوجية اليابانية، يدعم عميل سطح المكتب أيضاً استيراد الملفات من Google Drive بحيث يمكن للمستخدمين من غير المهندسين دمج سحابة المستندات مع تحليل مساحة العمل المحلية. يتم دمج مطالبات الأذونات وتعليمات النظام القابلة للتعديل داخل إطار العمل لتمكين فرق العمل من فحص وتقييد كيفية تفاعل الوكيل مع البيئات المحلية.[1][5][6]

## النموذج الافتراضي وتسعير واجهة برمجة التطبيقات

يأتي برنامج Sakana Code مقترناً افتراضياً بنموذج Fugu Max v2، وهو نسخة محدثة من نموذج التنسيق Fugu Max التابع لشركة Sakana AI والذي تم إطلاقه لأول مرة في سبتمبر 2026. ومن المهم التمييز بين برمجيات إطار العمل مفتوح المصدر وخدمة النموذج المُستضاف: فبينما يتم توزيع Sakana Code نفسه بموجب رخصة Apache 2.0، فإن استدعاء نموذج Fugu Max v2 يتطلب التسجيل على منصة واجهة برمجة تطبيقات Sakana. وفي كتالوج نماذج منصة Sakana API، يبلغ سعر Fugu Max v2 نحو 1.00 دولار لكل مليون رمز إدخال، و4.50 دولار لكل مليون رمز إخراج، و0.10 دولار لكل مليون رمز إدخال مخزن مؤقتاً. ولتشجيع التبني المبكر، قدمت Sakana AI رصيداً مجانياً لواجهة برمجة التطبيقات بقيمة 10 دولارات حتى 31 يناير 2027، والذي ذكرت ITmedia أنه محصور لأول 5000 حساب.[1][3][4][6]

## التاحة والتفاصيل غير المؤكدة

عند الإطلاق، يقتصر تطبيق سطح المكتب على نظام التشغيل macOS، بينما يتم دعم مستخدمي Linux من خلال واجهة سطر الأوامر (CLI)، ويظل دعم Windows عنصراً مستقبلياً في خارطة الطريق. ونظراً لأن الإصدار قد حدث في 15 ديسمبر 2026، فلم يتم توثيق مقارنات المعايير المستقلة التابعة لجهات خارجية ضد أطر عمل وكلاء البرمجة المنافسة، أو مستويات نشر المؤسسات أو المناطق، أو النفقات النموذجية للرموز في العالم الحقيقي تحت أحمال العمل الثقيلة متعددة الخطوات بشكل مستقل حتى الآن.[1][5][6]

## الأسئلة الشائعة

### هل استخدام Sakana Code مجاني تماماً؟

المحرك الأساسي لـ Sakana Code وواجهة سطر الأوامر مفتوحا المصدر بموجب رخصة Apache 2.0، ولكن استخدام نموذج Fugu Max v2 المُستضاف الافتراضي يتطلب حساباً على منصة Sakana API Platform تتم محاسبته حسب عدد الرموز، مع توفر رصيد ترويجي بقيمة 10 دولارات متاح حتى 31 يناير 2027. [1][2][4][6]

### ما هي أنظمة التشغيل التي يدعمها Sakana Code عند الإطلاق؟

عند الإطلاق في 15 ديسمبر 2026، يدعم Sakana Code تطبيق سطح مكتب لنظام macOS وواجهة سطر أوامر لنظامي macOS وLinux، مع التخطيط لتوفير دعم نظام Windows. [1][5]

### كيف يمكن للمطورين تخصيص Sakana Code؟

يوفر Sakana Code بنية إضافات تتيح استبدال أو توسيع حلقة التحكم، ومجموعة الأدوات، واجهة المستخدم، وموجه النظام القابل للتعديل، وبرمجيات الوساطة WebAssembly. [1][2]

### هل يمكن لغير المهندسين استخدام Sakana Code للمستندات غير البرمجية؟

نعم. يدعم Sakana Code تحليل المستندات المحلية وجداول البيانات لإنتاج تقارير ورسوم بيانية موثقة، ويمكن لتطبيق سطح المكتب الخاص به استيراد الملفات من Google Drive. [1][5][6]

## جمل قابلة للاقتباس

- أصدرت شركة Sakana AI برنامج Sakana Code في 15 ديسمبر 2026 كإطار عمل قابل للتوسيع لوكيل البرمجة يتضمن تطبيق سطح مكتب لنظام macOS واجهة سطر أوامر لنظامي macOS وLinux. [1][5]
- تم نشر المحرك الأساسي لـ Sakana Code وواجهة سطر الأوامر على GitHub تحت رخصة Apache 2.0 مع دعم الإضافات لحلقة التحكم ومجموعة الأدوات واجهة المستخدم وبرمجيات الوساطة WebAssembly. [1][2]
- يستخدم Sakana Code نموذج Fugu Max v2 كنموذج تنسيق افتراضي عبر منصة Sakana API Platform. [1][4]
- تم إدراج تسعير واجهة برمجة التطبيقات لنموذج Fugu Max v2 بمبلغ 1.00 دولار لكل مليون رمز إدخال، و4.50 دولار لكل مليون رمز إخراج، و0.10 دولار لكل مليون رمز إدخال مخزن مؤقتاً. [4][6]
- قدمت Sakana AI رصيد واجهة برمجة تطبيقات ترويجي بقيمة 10 دولارات حتى 31 يناير 2027، وأفادت ITmedia بأنه متاح لأول 5000 حساب. [1][6]

## الجدول الزمني

- 2026-09-11: شركة Sakana AI تقدم نموذج التنسيق Fugu Max. [3]
- 2026-12-15: شركة Sakana AI تصدر برنامج Sakana Code (تطبيق سطح المكتب وواجهة سطر الأوامر) بموجب رخصة Apache 2.0 إلى جانب نموذج Fugu Max v2 على منصة Sakana API. [1][2][5]
- 2027-01-31: تاريخ انتهاء الصلاحية المجدول لعرض رصيد واجهة برمجة التطبيقات المجاني بقيمة 10 دولارات عند الإطلاق. [1][6]

## المصادر

1. Sakana Code Release. Sakana AI. نُشر 2026-12-15. https://sakana.ai/sakana-code-release/ (تم التحقق 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (تم التحقق 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. نُشر 2026-09-11. https://sakana.ai/fugu-max-release/ (تم التحقق 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (تم التحقق 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). نُشر 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (تم التحقق 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. نُشر 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (تم التحقق 2026-12-17; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "سakana Code." الإصدار dc3b0f1f, 2026-12-17. https://mimirwiki.com/ar/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/ar/wiki/sakana-code](https://mimirwiki.com/ar/wiki/sakana-code)
