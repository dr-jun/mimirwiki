---
title: "Olmo (Open Language Model، OLMo)"
subtitle: "عائلة نماذج لغوية مفتوحة من معهد ألين للذكاء الاصطناعي تنشر الأوزان وبيانات التدريب والشفرة البرمجية"
canonical_url: https://mimirwiki.com/ar/wiki/olmo
language: ar
page_class: entity
revision_sha256: 68a06db0574752ee160cca3f63e5e5857bb40573486c32b9c181d948c2315aae
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/olmo.md
  txt: https://mimirwiki.com/ar/wiki/olmo.txt
  json: https://mimirwiki.com/ar/wiki/olmo.json
  jsonld: https://mimirwiki.com/ar/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  es: https://mimirwiki.com/es/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/ar/wiki/olmo](https://mimirwiki.com/ar/wiki/olmo)

# Olmo (Open Language Model، OLMo)

> قدمت Ai2 عائلة Olmo لأول مرة في ورقة بحثية في فبراير 2024 مع إتاحة الأوزان المفتوحة وبيانات التدريب Dolma وشفرة التدريب. وفي 10 ديسمبر 2026 خلال مؤتمر NeurIPS، استعرضت Ai2 وGoogle Cloud نظرة أولية على الجيل القادم من Olmo، وهو نموذج مزيج خبراء (MoE) يضم 72.6 مليار معامل إجمالي و4.1 مليار معامل نشط، جرى تدريبه المسبق على 14 تريليون رمز خلال 17.8 يوماً باستخدام 3,072 شريحة Google Cloud TPU v4، مع استمرار مرحلة ما بعد التدريب واستهداف الإطلاق في أوائل عام 2027.

Olmo (Open Language Model، وكان يُكتب أصلاً OLMo) هي عائلة من النماذج اللغوية المفتوحة طورها معهد ألين للذكاء الاصطناعي (Ai2)، وتنشر أوزان النماذج إلى جانب بيانات التدريب وشفرة التدريب وإجراءات التقييم لدعم الأبحاث القابلة لإعادة الإنتاج في علم النماذج اللغوية.

**يُعرف أيضاً بـ:** Olmo, OLMo, Open Language Model

## حقائق أساسية

- **المطور:** Allen Institute for AI (Ai2) [1]
- **الورقة الأولى:** 1 فبراير 2024 (arXiv:2402.00838) [4]
- **البنية الجديدة:** MoE بـ 72.6 مليار إجمالي / 4.1 مليار نشط (بتاريخ 2026-12-10) [1]
- **التدريب على TPU:** 14 تريليون رمز في 17.8 يوماً (3,072 TPU v4) [1]
- **الإطلاق المستهدف:** أوائل 2027 (مرحلة ما بعد التدريب جارية) (بتاريخ 2026-12-13) [1]

## معلومات أساسية

- **المطور:** Allen Institute for AI (Ai2) [1]
- **الإصدار الأولي:** فبراير 2024 (ورقة OLMo) [4]
- **المخرجات المفتوحة:** الأوزان، بيانات Dolma، شفرة التدريب [1]
- **معاملات الجيل الجديد:** 72.6 مليار إجمالي / 4.1 مليار نشط لكل رمز [1]
- **عتاد التدريب:** 3,072 شريحة Google Cloud TPU v4 [1]
- **المرحلة الحالية:** ما بعد التدريب (الهدف أوائل 2027) (بتاريخ 2026-12-13) [1]

## رسالة العلم المفتوح ومسار العائلة

أطلق معهد ألين للذكاء الاصطناعي (Ai2) عائلة OLMo (Open Language Model) في ورقة بحثية بتاريخ 1 فبراير 2024 (`arXiv:2402.00838`) لمواجهة الانغلاق المتزايد في النماذج اللغوية التجارية، وذلك عبر إتاحة الأوزان مع بيانات التدريب (Dolma) وشفرة التدريب وحزم التقييم.[1][3][4] وقد شمل كل إصدار من Olmo منذ فبراير 2024 هذه المكونات حتى يتمكن الباحثون الخارجيون من تدقيق البيانات وإعادة إنتاج التجارب ودراسة سلوك النموذج مباشرة.[1][3]

وقبل تدريب جيل جديد على شرائح TPU، أثبتت Google Cloud في سبتمبر 2026 قدرتها على إعادة إنتاج التدريب المسبق والتدريب الوسيط لنموذج Olmo 3 7B على Cloud TPU باستخدام MaxText، مع مطابقة نتائج Ai2 الأصلية على PyTorch وتأكيد قابلية نقل وصفة Olmo.[1][7]

## بنية مزيج الخبراء للجيل القادم (ديسمبر 2026)

في 10 ديسمبر 2026 خلال مؤتمر NeurIPS في أتلانتا، عرضت Ai2 وGoogle Cloud تفاصيل أولية للنسخة القادمة من Olmo.[1][2][6] يعتمد النموذج بنية مزيج الخبراء (MoE) بإجمالي 72.6 مليار معامل و4.1 مليار معامل نشط لكل رمز: حيث توجه كل طبقة MoE كل رمز إلى 8 من أصل 256 خبيراً موجهاً بالإضافة إلى خبير مشترك واحد يعالج جميع الرموز.[1]

واستناداً إلى Olmo Hybrid، تجمع البنية بين آليتي انتباه بنسبة انتباه هجين تبلغ 7:1 تطبق فيها كل طبقة ثامنة انتباهاً كاملاً على الرموز السابقة.[1] وفي التقييمات الأولية لدى Ai2، حقق النموذج المدرب مسبقاً أداءً يضاهي أو يتفوق على Olmo 3 32B باستخدام حوسبة تدريب أقل بنحو 70%.[1]

## التدريب المسبق على Google Cloud TPU v4

صممت Ai2 بنية النموذج وبيانات التدريب Dolma والوصفة والتقييمات، بينما وفرت Google Cloud عتاد TPU v4 وتعاونت في التصميم المشترك المراعي للعتاد عبر JAX وMaxText وCloud Pathways (متحكم أحادي عبر 768 مضيفاً) ونوى Pallas المخصصة وGoogle Kubernetes Engine (GKE).[1][5]

وباستخدام شريحة واحدة من 3,072 شريحة Google Cloud TPU v4، درب الفريق النموذج مسبقاً على 14 تريليون رمز خلال 17.8 يوماً (422 ساعة زمنية فعلية).[1] ومن بين هذه الساعات الـ 422، خُصصت 406.5 ساعة (96.3%) لخطوات التدريب، و7.0 ساعات (1.7%) لحفظ نقاط التحقق والتقييم، و8.4 ساعات (2.0%) للتعافي من عمليات إعادة التشغيل غير المخطط لها، مع بلوغ ذروة استغلال عمليات النقطة العائمة للنموذج (MFU) نحو 30%.[1]

## الجدول الزمني للإصدار والتفاصيل غير المؤكدة

أتمت Ai2 مرحلة التدريب المسبق في نوفمبر 2026 وأعلنت في 10 ديسمبر 2026 أن مرحلة ما بعد التدريب لا تزال جارية، مع استهداف نافذة إطلاق في أوائل عام 2027.[1][6]

وحتى 13 ديسمبر 2026، لم يتم تأكيد الاسم النهائي لنموذج الجيل القادم أو تاريخ الإصدار الدقيق أو نتائج اختبارات الأداء النهائية بعد اكتمال ما بعد التدريب، كما يعكس رقم خفض حوسبة التدريب بنحو 70% مقارنة داخلية أولية أجرتها Ai2 مقابل Olmo 3 32B.[1][6]

## الأسئلة الشائعة

### ما الذي يميز Olmo عن النماذج التي تكتفي بإتاحة الأوزان المفتوحة؟

منذ إصدارها الأول في فبراير 2024، لا تنشر عائلة Olmo من Ai2 أوزان النموذج فحسب، بل تنشر أيضاً بيانات التدريب (Dolma) وشفرة التدريب وإجراءات التقييم لتمكين الباحثين من إعادة إنتاج كامل المسار وتدقيقه. [1][3][4]

### ما أعداد المعاملات في الجيل القادم من Olmo المعلن عنه في ديسمبر 2026؟

هو نموذج مزيج خبراء يضم 72.6 مليار معامل إجمالي و4.1 مليار معامل نشط لكل رمز، حيث يوجه كل رمز إلى 8 من أصل 256 خبيراً موجهاً إضافة إلى خبير مشترك واحد. [1]

### كيف جرى التدريب المسبق للجيل القادم من Olmo؟

دربته Ai2 وGoogle Cloud مسبقاً على 14 تريليون رمز خلال 17.8 يوماً (422 ساعة) باستخدام شريحة واحدة من 3,072 شريحة Google Cloud TPU v4 تعمل عبر JAX وMaxText وCloud Pathways وPallas وGKE. [1][5]

### هل صدر نموذج Olmo من الجيل القادم بالفعل؟

لا. حتى 13 ديسمبر 2026، لا تزال مرحلة ما بعد التدريب جارية؛ وتستهدف Ai2 الإطلاق في أوائل عام 2027، ولم يتم بعد تأكيد الاسم النهائي للنموذج أو درجات التقييم الكاملة. [1][6]

## جمل قابلة للاقتباس

- قدمت Ai2 نموذج OLMo لأول مرة في ورقة بحثية بتاريخ 1 فبراير 2024 (arXiv:2402.00838) ونشرت الأوزان وبيانات التدريب Dolma وشفرة التدريب عبر عائلة Olmo. [1][3][4]
- في 10 ديسمبر 2026، كشفت Ai2 عن النتائج الأولية للتدريب المسبق لنموذجها من الجيل القادم Olmo القائم على مزيج الخبراء بـ 72.6 مليار معامل إجمالي و4.1 مليار معامل نشط لكل رمز. [1][2][6]
- تم التدريب المسبق للجيل القادم من Olmo على 14 تريليون رمز خلال 17.8 يوماً باستخدام 3,072 شريحة Google Cloud TPU v4 مع JAX وMaxText وCloud Pathways. [1][5]
- أفادت Ai2 في تقييمات أولية بتحقيق أداء مماثل أو أفضل من Olmo 3 32B باستخدام حوسبة تدريب أقل بنحو 70%، بينما تتواصل مرحلة ما بعد التدريب نحو هدف أوائل عام 2027. [1][6]

## الجدول الزمني

- 2024-02-01: تنشر Ai2 ورقة OLMo الأصلية (arXiv:2402.00838)، مطلقة عائلة نماذجها اللغوية المفتوحة مع الأوزان والبيانات والشفرة. [4]
- 2026-09-24: تنشر Google Cloud دراسة حالة تعيد إنتاج التدريب المسبق والتدريب الوسيط لنموذج Olmo 3 7B على TPU باستخدام MaxText. [7]
- 2026-12-10: تشارك Ai2 وGoogle Cloud في مؤتمر NeurIPS النتائج الأولية لنموذج Olmo MoE القادم (72.6B/4.1B) المدرب مسبقاً على 14 تريليون رمز عبر 3,072 شريحة TPU v4. [1][2][6]

## المصادر

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). نُشر 2026-12-10. https://allenai.org/blog/google-cloud-neurips (تم التحقق 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (تم التحقق 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (تم التحقق 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). نُشر 2024-02-01. https://arxiv.org/abs/2402.00838 (تم التحقق 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. نُشر 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (تم التحقق 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. نُشر 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (تم التحقق 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. نُشر 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (تم التحقق 2026-12-13; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Olmo (Open Language Model، OLMo)." الإصدار 68a06db0, 2026-12-13. https://mimirwiki.com/ar/wiki/olmo
---

Canonical page: [https://mimirwiki.com/ar/wiki/olmo](https://mimirwiki.com/ar/wiki/olmo)
