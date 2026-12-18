---
title: "Mistral 5"
subtitle: "عائلة نماذج المزيج من الخبراء (MoE) متعددة الوسائط ذات الأوزان المفتوحة NemoChonk من Mistral AI، والتي تم الكشف عنها في معاينة مع Nano و Flash"
canonical_url: https://mimirwiki.com/ar/wiki/mistral-5
language: ar
page_class: entity
revision_sha256: 5ad20e827970fc90893e4991ccf89f6554a2cda601bb7b1d83231ad2ea95dfac
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/mistral-5.md
  txt: https://mimirwiki.com/ar/wiki/mistral-5.txt
  json: https://mimirwiki.com/ar/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/ar/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  ru: https://mimirwiki.com/ru/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/ar/wiki/mistral-5](https://mimirwiki.com/ar/wiki/mistral-5)

# Mistral 5

> تم التدريب المسبق بشكل مشترك مع NVIDIA من خلال تحالف Nemotron، ويقبل كلا نموذجي المعاينة مدخلات النصوص والصور، وينتجان مخرجات نصية، ويدعمان نافذة سياق بمليون رمز، ويقدمان جهداً استدلالياً قابلاً للتعديل (منخفض، عالي، أقصى). يحتوي Mistral 5 Nano على 95.2B معلمة إجمالية و 6.7B معلمة نشطة للتشغيل على وحدة معالجة رسومية H100 أو H200 واحدة، بينما يتوسع Mistral 5 Flash إلى 422.1B معلمة إجمالية و 24.1B معلمة نشطة. يستخدم كلاهما رخصة الوزن المفتوح لنظام بيئة Mistral 5، مما يتطلب اتفاقية تجارية منفصلة لمزودي خدمات Model-as-a-Service أو المؤسسات التي تتجاوز إيراداتها مليار دولار في فترة 12 شهراً متتالية.

Mistral 5 (التي يلقبها البعض بـ NemoChonks) هي عائلة من نماذج الذكاء الاصطناعي متعددة الوسائط ذات الأوزان المفتوحة تعتمد على مزيج الخبراء (MoE)، تم الكشف عنها في معاينة بواسطة شركة الذكاء الاصطناعي الفرنسية Mistral AI في 17 ديسمبر 2026، بدءاً من Mistral 5 Nano و Mistral 5 Flash.

**يُعرف أيضاً بـ:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, ميسترال 5

## حقائق أساسية

- **المطور:** Mistral AI (تم التدريب المسبق بشكل مشترك مع NVIDIA عبر تحالف Nemotron) [2]
- **تاريخ إطلاق المعاينة:** 17 ديسمبر 2026 (معاينات Nano و Flash) [1]
- **حجم Mistral 5 Nano:** 95.2B إجمالي / 6.7B معلمات نشطة (1x H100 أو H200) [2]
- **حجم Mistral 5 Flash:** 422.1B إجمالي / 24.1B معلمات نشطة (8x H100 / 4x H200 / 2x B200 أو B300) [3]
- **السياق والوسائط:** نافذة سياق بمليون رمز؛ إدخال نصوص وصور، إخراج نصي [2]

## معلومات أساسية

- **المطور:** Mistral AI (مع NVIDIA) [1]
- **تاريخ المعاينة:** 17 ديسمبر 2026 [1]
- **النماذج المعاينة:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **البنية:** مزيج الخبراء (MoE)، محلل الكلمات n4-v6 (~262k مفردات) [2]
- **نافذة السياق:** 1,000,000 رمز [2]
- **الرخصة:** رخصة الوزن المفتوح لنظام بيئة Mistral 5 (MIT معدلة) [4]

## نظرة عامة ومعاينة ديسمبر 2026

في 17 ديسمبر 2026، أعلن مختبر الذكاء الاصطناعي الفرنسي Mistral AI عن معاينة عائلة نماذج Mistral 5، والتي تسمى رسمياً NemoChonks، وأصدر أوزاناً مفتوحة لكل من Mistral 5 Nano و Mistral 5 Flash[1][6]. تم التدريب المسبق كلا النموذجين بشكل مشترك مع NVIDIA من خلال تحالف Nemotron وهما مصممان لتقديم قدرات استدلال وبرمجة بمستوى الحدود بصمات معلمات نشطة أصغر من نماذج الحدود ذات الأوزان المفتوحة المنافسة[1][2][3]. نقلت تقارير مستقلة من TechCrunch عن نائب الرئيس للعلوم في Mistral، بيير ستوك، قوله إن الإصدار يأتي بعد أربعة أشهر من Mistral Flash 4 ويهدف إلى المنافسة في الأوزان المفتوحة ضد مختبرات الذكاء الاصطناعي الصينية الرئيسية بما في ذلك DeepSeek[6].

## بنية النموذج والمواصفات

تستخدم كلا نسختي المعاينة من Mistral 5 بنية مزيج الخبراء المتفرقة (MoE) مع محلل الكلمات n4-v6 (حوالي 262,000 مفردة)، وتقبل مدخلات النصوص والصور لإنتاج مخرجات نصية، وتدعم نافذة سياق بمليون رمز، وتكشف عن عناصر تحكم في الجهد الاستدلالي لكل طلب (منخفض، عالي، وأقصى، والافتراضي عالي)[2][3]. يحتوي Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) على 95.2 مليار معلمة إجمالية مع 6.7 مليار معلمة نشطة بدقة MXFP4 وهو بحجم يسمح بخدمته على وحدة معالجة رسومية واحدة NVIDIA H100 أو H200[2]. يتوسع Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) إلى 422.1 مليار معلمة إجمالية مع 24.1 مليار معلمة نشطة، مستهدفاً مهام العملاء والبرمجة متعددة الخطوات على أجهزة 8x H100 أو 4x H200 أو 2x B200 أو 2x B300[3]. نشرت Mistral أيضاً مستودع GitHub مخصصاً يدعم نشر كلا نقطتي التحقق للمعاينة بشكل ذاتي الاستضافة[5].

## رخصة الوزن المفتوح لنظام بيئة Mistral 5

على عكس إطلاقات Apache 2.0 المتساهلة، يتم توزيع معاينات Mistral 5 بموجب رخصة الوزن المفتوح لنظام بيئة Mistral 5، وهي نسخة معدلة من رخصة MIT[4]. تسمح الرخصة بالاستخدام المجاني والتعديل والضبط الدقيق والتوزيع لمعظم المطورين، ولكنها تتطلب ترخيصاً تجارياً منفصلاً من Mistral قبل أي استخدام إذا كان المرخص له أو الشركات التابعة له تشغل نشاط Model-as-a-Service (عرض النموذج عبر واجهات برمجة التطبيقات أو النقاط النهائية المستضافة حيث تسيطر أطراف ثالثة على المدخلات أو المعلمات أو بيانات التدريب) أو تحقق أكثر من مليار دولار من الإيرادات الإجمالية خلال أي فترة متتالية مدتها 12 شهراً[4]. تستثني الرخصة منتجات المستخدم النهائي التي تكون قدرات نموذجها مدمجة حصرياً في ميزات محددة من تعريف Model-as-a-Service وتسمح بالاستخدام من خلال خدمات Mistral المستضافة الخاصة بموجب شروطها المنفصلة[4].

## الجوانب غير المؤكدة والأسئلة المفتوحة

اعتباراً من 18 ديسمبر 2026، لم تعلن Mistral AI عن تاريخ إصدار التوافر العام لنقاط التحقق النهائية لـ Mistral 5 بعد المعاينة[1][2][3]. تظل قياسات المعايير المستقلة من طرف ثالث عبر تكوين الأجهزة المختلفة والقرارات القانونية الخاصة بالمنظمة بموجب رخصة الوزن المفتوح المعدلة غير مؤكدة[4][6].

## الأسئلة الشائعة

### ما الفرق بين Mistral 5 Nano و Mistral 5 Flash؟

يحتوي Mistral 5 Nano على 95.2B إجمالي و 6.7B معلمات نشطة ويتناسب مع وحدة معالجة رسومية H100 أو H200 واحدة، بينما يحتوي Mistral 5 Flash على 422.1B إجمالي و 24.1B معلمات نشطة تستهدف أحمال عمل الوكلاء والبرمجة الأثقل عبر إعدادات وحدات معالجة رسومية متعددة. [2][3]

### ما هي المدخلات وطول السياق الذي تدعمه نماذج معاينة Mistral 5؟

يقبل كل من Mistral 5 Nano و Mistral 5 Flash مدخلات النصوص والصور، وينتجان مخرجات نصية، ويدعمان نافذة سياق بمليون رمز، ويسمحان بجهد استدلال منخفض أو عالي أو أقصى لكل طلب. [2][3]

### من تعاون مع Mistral AI في التدريب المسبق لـ Mistral 5؟

قامت Mistral AI بالتدريب المسبق بشكل مشترك لكل من Mistral 5 Nano Preview و Mistral 5 Flash Preview مع NVIDIA من خلال تحالف Nemotron. [1][2][3]

### هل يمكن لأي شركة استضافة Mistral 5 بنفسها مجاناً؟

يمكن لمعظم المطورين استخدام وتعديل الأوزان بحرية بموجب رخصة الوزن المفتوح لنظام بيئة Mistral 5، ولكن يجب على مزودي Model-as-a-Service والمؤسسات التي تحقق أكثر من مليار دولار من الإيرادات الإجمالية في 12 شهراً متتالية الحصول على ترخيص تجاري منفصل من Mistral. [4]

## جمل قابلة للاقتباس

- كشفت Mistral AI عن عائلة معاينة Mistral 5 (NemoChonk) في 17 ديسمبر 2026 مع أوزان مفتوحة لـ Mistral 5 Nano و Mistral 5 Flash، والتي تم تدريبها مسبقاً بشكل مشترك مع NVIDIA عبر تحالف Nemotron. [1][2][3]
- يحتوي Mistral 5 Nano Preview على 95.2B إجمالي و 6.7B معلمات نشطة ويعمل على وحدة معالجة رسومية H100 أو H200 واحدة، بينما يحتوي Mistral 5 Flash Preview على 422.1B إجمالي و 24.1B معلمات نشطة. [2][3]
- تدعم كلا نموذجي المعاينة نافذة سياق بمليون رمز، وإدخال النصوص والصور مع إخراج نصي، ومحلل الكلمات n4-v6 (~262k مفردات)، وجهداً استدلالياً منخفضاً/عالی/أقصى قابلاً للتعديل. [2][3]
- رخصة الوزن المفتوح لنظام بيئة Mistral 5 هي رخصة MIT معدلة تتطلب اتفاقية تجارية منفصلة لمزودي Model-as-a-Service أو المرخص لهم الذين يتجاوزون مليار دولار من الإيرادات الإجمالية المتتالية لمدة 12 شهراً. [4]

## الجدول الزمني

- 2026-12-17: تعلن Mistral AI عن معاينات Mistral 5 Nano و Mistral 5 Flash (NemoChonks) على مدونتها و Hugging Face و GitHub. [1][2][3][5][6]

## المصادر

1. Mistral 5. Nano and Flash. Mistral AI. نُشر 2026-12-17. https://mistral.ai/news/mistral-5/ (تم التحقق 2026-12-18; tier 3: official site)
2. بطاقة نموذج Mistral 5 Nano - NemoChonk 95B (معاينة). Mistral AI (Hugging Face). نُشر 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (تم التحقق 2026-12-18; tier 3: official site)
3. بطاقة نموذج Mistral 5 Flash Preview (NemoChonk 422B). Mistral AI (Hugging Face). نُشر 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (تم التحقق 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (تم التحقق 2026-12-18; tier 3: official site)
5. مستودع Mistral5-NemoChonk-Preview الرسمي. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (تم التحقق 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. نُشر 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (تم التحقق 2026-12-18; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Mistral 5." الإصدار 5ad20e82, 2026-12-18. https://mimirwiki.com/ar/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/ar/wiki/mistral-5](https://mimirwiki.com/ar/wiki/mistral-5)
