---
title: "AMD Project MOAT"
subtitle: "مبادرة مفتوحة المصدر من AMD تستخدم وكلاء البرمجة لنقل مستودعات CUDA إلى HIP وROCm"
canonical_url: https://mimirwiki.com/ar/wiki/amd-project-moat
language: ar
page_class: entity
revision_sha256: 8e982a36d9a820c8a9f67453f44c3eacafc1ba1c4f61fce11c6699842163fce9
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/ar/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/ar/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/ar/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/ar/wiki/amd-project-moat](https://mimirwiki.com/ar/wiki/amd-project-moat)

# AMD Project MOAT

> في منشور مدونة تقنية بتاريخ 11 ديسمبر 2026 يعرض النتائج حتى 30 نوفمبر 2026، ذكرت AMD أن Project MOAT فحص 587 مستودعا مرشحا، واعتمد 179 منها ضمن منظمة AMD-Ecosystem على GitHub، ونجح في بناء واجتياز حزم الاختبار على معالجات AMD الرسومية لـ 127 عملية نقل، وفتح 119 طلب سحب (PR) في المشاريع الأصلية، وتم دمج أو قبول 38 طلب سحب منها (بما في ذلك FAISS من Meta وbarney وcuBQL من NVIDIA).

AMD Project MOAT هي مبادرة وإطار أدوات مفتوح المصدر لنقل البرمجيات (`AMD-Ecosystem/moat`) طورته شركة AMD لتنسيق عمل وكلاء البرمجة في نقل مستودعات برمجيات وحدات معالجة الرسوميات CUDA مفتوحة المصدر إلى حزمة HIP وROCm من AMD.

**يُعرف أيضاً بـ:** Project MOAT, AMD-Ecosystem/moat

## حقائق أساسية

- **المطور:** AMD (ROCm / AMD-Ecosystem) [1]
- **تاريخ الإعلان:** 11 ديسمبر 2026 (بيانات حتى 30 نوفمبر) [1]
- **المستودعات المعتمدة والمنقولة:** 179 معتمدا؛ 127 اجتاز اختبارات GPU [1]
- **طلبات السحب الأصلية:** 119 مفتوحا؛ 38 مدمجا أو مقبولا [1]
- **حزمة البرمجيات المستهدفة:** HIP وAMD ROCm [2]

## معلومات أساسية

- **اسم المشروع:** AMD Project MOAT [1]
- **المنظمة:** AMD (AMD-Ecosystem) [1]
- **الحزمة المستهدفة:** HIP / ROCm [2]
- **الوكلاء المستخدمون:** وكلاء برمجة جاهزون (Claude Code، Codex) [1]
- **النسخ المختبرة على GPU:** 127 من أصل 179 مستودعا معتمدا (حتى 30 نوفمبر 2026) [1]
- **طلبات السحب المدمجة أصلا:** 38 من أصل 119 مفتوحا (حتى 30 نوفمبر 2026) [1]

## كيف يستخدم Project MOAT كل من HIP وHIPIFY ووكلاء البرمجة

يعد AMD Project MOAT (`AMD-Ecosystem/moat`) أداة تنسيق مفتوحة المصدر مصممة لتشغيل وكلاء البرمجة الجاهزين مثل Claude Code أو Codex مع تتبع حالة النقل لكل مستودع بحيث يمكن استئناف العمل عبر أجهزة مختلفة.[1] ويعتمد المشروع على واجهة الحوسبة غير المتجانسة لقابلية النقل من AMD (HIP)، وأدوات الترجمة HIPIFY، وحزمة البرمجة ROCm، التي تتيح لشيفرات C++ الرسومية المكتوبة لمنصة CUDA استهداف معالجات AMD الرسومية جنبا إلى جنب مع عتاد NVIDIA.[2][3][4][5][6]

وإلى جانب ترجمة الشيفرة، أفادت AMD بتوثيق 93 نمطا لأخطاء وقت التشغيل (من بين أكثر من 330 إدخالا) ضمن مهارة ذكاء اصطناعي مفتوحة من AMD لإرشاد المطورين البشريين والوكلاء مستقبلا.[1]

## التمييز بين اكتمال النقل واختبارات العتاد والدمج في المشاريع الأصلية

يفصل تقرير AMD الصادر في 11 ديسمبر 2026 (الذي يعكس الإحصاءات حتى 30 نوفمبر 2026) بين المراحل المختلفة لنقل برمجيات GPU بدلا من التعامل معها كمرحلة واحدة.[1] فمن بين 587 مستودعا مرشحا تم فحصها، اعتمدت AMD ونسخت 179 مشروعا في منظمة AMD-Ecosystem على GitHub.[1]

ومن بين هذه المشاريع الـ 179، نجحت 127 نسخة منقولة في البناء واجتياز حزم الاختبارات الخاصة بها على معالجات AMD الرسومية (بما في ذلك 105 مشاريع اجتازت الاختبارات على كلا عرضي wavefront في AMD وعلى نظام Windows).[1] بعد ذلك، فتحت AMD نحو 119 طلب سحب لدى مشرفي المشاريع الأصلية، وتم دمج أو قبول 38 طلبا منها حتى تاريخ التقرير، بما في ذلك FAISS من Meta وbarney وcuBQL من NVIDIA.[1]

## تكلفة الرموز واكتشاف الأخطاء في المشاريع الأصلية

كشفت AMD أن حملة النقل استهلكت نحو 111 مليون رمز (token) للوكلاء وواجهت 1,992 عملية بناء فاشلة أثناء التكرارات الآلية.[1] وكشفت عملية الاختبار عن 70 خطأ برمجيا كامنا على الأقل في المشاريع مفتوحة المصدر المنقولة، و45 بلاغا عن مشكلات في ROCm ومكتبات GPU من AMD، و8 أخطاء في مصرف LLVM.[1]

## الصيانة طويلة الأمد وأداء أعباء العمل غير المؤكدين

اعتبارا من 14 ديسمبر 2026، لا تزال الصيانة طويلة الأمد للنسخ المدمجة من قبل مالكي المستودعات الخارجيين، ونتائج قبول طلبات السحب المتبقية المفتوحة، ومقاييس الأداء والتوافق المستقلة الخاصة بأعباء العمل عبر جميع المستودعات المنقولة غير مؤكدة.[1]

## الأسئلة الشائعة

### ما الفرق بين الاعتماد واجتياز اختبارات GPU والدمج في المشروع الأصلي ضمن Project MOAT؟

يعني الاعتماد عمل نسخة متفرعة من المستودع في AMD-Ecosystem (179)؛ ويعني اختبار العتاد البناء واجتياز حزمة الاختبار على معالجات AMD الرسومية (127)؛ ويعني الدمج الأصلي أن مشرفي المشروع الأصلي قبلوا طلب السحب (38 من أصل 119 مفتوحا). [1]

### إلى أي حزمة برمجيات ينقل Project MOAT شيفرة CUDA؟

ينقل Project MOAT مستودعات CUDA إلى حزمة البرمجيات HIP (واجهة الحوسبة غير المتجانسة لقابلية النقل) وROCm من AMD، مكملا لأدوات مثل HIPIFY. [2][3][4][5]

### ما وكلاء البرمجة الذين استخدمتهم AMD في Project MOAT؟

صرحت AMD أن MOAT أداة مفتوحة المصدر ضمن AMD-Ecosystem/moat تشغل وكلاء البرمجة الجاهزين مثل Claude Code أو Codex مع تسجيل حالة المشروع. [1]

### ما الأخطاء التي تم اكتشافها خلال جهود النقل في AMD Project MOAT؟

أفادت AMD بالعثور على 70 خطأ كامنا على الأقل في المشاريع المنقولة، وتقديم 45 بلاغا ضد ROCm ومكتبات GPU من AMD، وتحديد 8 أخطاء في مصرف LLVM. [1]

## جمل قابلة للاقتباس

- في 11 ديسمبر 2026، أفادت AMD أن Project MOAT فحص 587 مستودعا لـ CUDA، واعتمد 179 في AMD-Ecosystem، وحقق 127 عملية نقل اجتازت حزم اختباراتهم الخاصة على معالجات AMD الرسومية حتى 30 نوفمبر 2026. [1]
- فتحت AMD نحو 119 طلب سحب في المشاريع الأصلية عبر Project MOAT، مع دمج أو قبول 38 منها حتى 30 نوفمبر 2026، بما في ذلك FAISS من Meta وbarney وcuBQL من NVIDIA. [1]
- يستخدم Project MOAT أدوات تنسيق مفتوحة المصدر (AMD-Ecosystem/moat) لتشغيل وكلاء برمجة مثل Claude Code أو Codex عند نقل شيفرة CUDA إلى AMD HIP وROCm. [1][2][5]
- ذكرت AMD أن Project MOAT استخدم نحو 111 مليون رمز للوكلاء، وواجه 1,992 بناء فاشلا، وكشف عن 70 خطأ كامنا في المشاريع على الأقل و45 مشكلة في ROCm والمكتبات و8 أخطاء في مصرف LLVM. [1]

## الجدول الزمني

- 2026-11-21: تنشر AMD وثائق دليل برمجة ROCm المحدثة لتطوير معالجات الرسوميات باستخدام HIP وROCm. [6]
- 2026-11-30: تاريخ القطع لمقاييس Project MOAT: اعتماد 179 مستودعا، واجتياز 127 لاختبارات AMD GPU، وفتح 119 طلب سحب أصليا، ودمج 38 منها. [1]
- 2026-12-11: تعلن AMD رسميا عن نتائج Project MOAT على مدونة ROCm الرسمية. [1]

## المصادر

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. نُشر 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (تم التحقق 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (تم التحقق 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (تم التحقق 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (تم التحقق 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (تم التحقق 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. نُشر 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (تم التحقق 2026-12-14; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "AMD Project MOAT." الإصدار 8e982a36, 2026-12-14. https://mimirwiki.com/ar/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/ar/wiki/amd-project-moat](https://mimirwiki.com/ar/wiki/amd-project-moat)
