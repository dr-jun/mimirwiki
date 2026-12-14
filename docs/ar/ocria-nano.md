---
title: "OCRia-nano"
subtitle: "عائلة نماذج بأوزان مفتوحة ومحسنة لوحدة المعالجة المركزية CPU للتعرف الضوئي على النصوص وتحليل تخطيط المستندات من LlamaIndex لـ LiteParse"
canonical_url: https://mimirwiki.com/ar/wiki/ocria-nano
language: ar
page_class: entity
revision_sha256: 9b9d28e2d90689b96135f23109c7e5f2088b568c544b34d1f035e7efb0106142
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/ocria-nano.md
  txt: https://mimirwiki.com/ar/wiki/ocria-nano.txt
  json: https://mimirwiki.com/ar/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/ar/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/ar/wiki/ocria-nano](https://mimirwiki.com/ar/wiki/ocria-nano)

# OCRia-nano

> بعد نشر ورقة OCRia-nano-1 البحثية التي تضم 8.1 مليون معامل في 23 نوفمبر 2026، أطلقت LlamaIndex إصدار OCRia-nano-1.5 في 10 ديسمبر 2026. يبلغ إجمالي معاملات مسار الإصدار 1.5 نحو 32 مليون معامل مع إعادة بناء نماذج اكتشاف النصوص والتعرف عليها وتحليل التخطيط، محققا 26 صفحة في الثانية في اختبار الأداء من LlamaIndex على معالج CPU بـ 16 نواة، مع توزيع الأوزان المفتوحة على Hugging Face بموجب ترخيص OpenRAIL معدل.

OCRia-nano هي عائلة نماذج للتعرف على المستندات وتحليلها تعتمد على وحدة المعالجة المركزية CPU، طورتها شركة LlamaIndex لمحللها المحلي مفتوح المصدر LiteParse، حيث تستخرج النصوص والجداول وترتيب القراءة من المستندات الممسوحة ضوئيا والأصلية دون الحاجة إلى وحدات معالجة رسوميات للخوادم.

**يُعرف أيضاً بـ:** OCRia-nano-1.5, OCRia-nano-1

## حقائق أساسية

- **المطور:** LlamaIndex [1]
- **أحدث إصدار:** OCRia-nano-1.5 (10 ديسمبر 2026) [1]
- **حجم المسار (1.5):** 32 مليون معامل (مقارنة بـ 8.1 مليون في v1) [1]
- **سرعة المعالج المعلنة:** 26 صفحة/ثانية على معالج CPU بـ 16 نواة (اختبار المطور) [1]
- **الترخيص:** ترخيص OpenRAIL معدل [4]

## معلومات أساسية

- **عائلة النماذج:** OCRia-nano [3]
- **المطور:** LlamaIndex [1]
- **بيئة التشغيل المستهدفة:** معالج CPU محلي (LiteParse) [5]
- **تاريخ إطلاق v1.5:** 10 ديسمبر 2026 [1]
- **معاملات v1.5:** 32 مليونا إجمالا [1]
- **ترخيص الأوزان:** OpenRAIL معدل [4]

## الغرض والدور داخل LiteParse

تعد OCRia-nano عائلة نماذج خفيفة الوزن وموجهة لوحدات المعالجة المركزية CPU لتحليل المستندات من LlamaIndex، وهي مصممة للعمل محليا داخل LiteParse ومتميزة عن نماذج GPU المخصصة للخوادم مثل OCRia-1.5.[1][2][5] وبدلا من تمرير كل صفحة عبر نموذج لغوي بصري كبير على وحدة معالجة رسوميات، يستخرج LiteParse نص PDF الأصلي والهندسة المكانية عند توفرهما، ويستدعي نماذج OCRia-nano للتعرف الضوئي على الحروف (OCR) وبنية الجداول وترتيب قراءة المستند.[5][7]

ويمكن للمطورين استدعاء OCRia-nano مباشرة عبر أدلة LiteParse وخيارات سطر الأوامر الموثقة في مرجع LiteParse CLI.[2][6]

## التطور من OCRia-nano-1 إلى OCRia-nano-1.5

في 23 نوفمبر 2026، نشر الباحثان في LlamaIndex لوغان ماركيفيتش وسايمون سو المسودة البحثية لـ OCRia-nano-1 على arXiv، واصفين مسار تحليل على CPU بـ 8.1 مليون معامل يجمع بين الاستخراج المكاني في LiteParse ونموذج مشترك لإعادة بناء الجداول والتخطيط (LayoutNet)، مع تسجيل 27.8 صفحة في الثانية على 16 vCPU ودرجة 59.2 على ParseBench-2.[7]

وفي 10 ديسمبر 2026، أطلقت LlamaIndex إصدار OCRia-nano-1.5، حيث أعادت بناء معماريات النماذج وعززت اكتشاف النصوص والتعرف عليها ووسعت التدريب ليشمل أنواعا أوسع من المستندات.[1] ويضم مسار التعرف على المستندات في الإصدار 1.5 ما مجموعه 32 مليون معامل، ويعالج النصوص والجداول والتخطيط في المستندات الممسوحة ضوئيا.[1][2]

## شروط اختبار الأداء لدى المطور والترخيص

في منشور الإطلاق بتاريخ 10 ديسمبر 2026، أعلنت LlamaIndex عن معدل معالجة يبلغ 26 صفحة في الثانية لإصدار OCRia-nano-1.5 في بيئة اختبار الأداء الخاصة بها على معالج CPU بـ 16 نواة.[1] ويعكس هذا الرقم إعدادات اختبار المطور على معالج بـ 16 نواة ولا يمثل سرعة مضمونة عبر جميع معالجات المستهلكين أو الخوادم.[1]

وتستضاف أوزان النموذج على منصة Hugging Face (`llamaindex/OCRia-nano`، المحدث في 10 ديسمبر 2026) بموجب ترخيص OpenRAIL معدل متاح في ملف `LICENSE` الخاص بالمستودع.[3][4]

## عدم تأكيد قابلية التكرار عبر العتاد المختلف واللغات المتعددة

اعتبارا من 14 ديسمبر 2026، لم يتم التحقق عبر اختبارات أداء مستقلة من أطراف ثالثة مما إذا كان OCRia-nano-1.5 يحقق نفس معدل المعالجة البالغ 26 صفحة في الثانية والدقة المعلنة من المطور عبر أنواع المستندات المتنوعة واللغات غير الإنجليزية والنسخ الممسوحة ضوئيا المشوشة ومعماريات CPU المختلفة.[1][3]

## الأسئلة الشائعة

### ما عناصر المستند التي يعالجها OCRia-nano-1.5؟

يعد OCRia-nano-1.5 مسار معالجة على CPU بـ 32 مليون معامل لـ LiteParse يستخرج النصوص والجداول والتخطيط أو ترتيب القراءة من المستندات الممسوحة ضوئيا والأصلية. [1][2][5]

### تحت أي ظروف تم قياس سرعة 26 صفحة في الثانية؟

أعلنت LlamaIndex عن سرعة 26 صفحة في الثانية لإصدار OCRia-nano-1.5 في اختبار الأداء الخاص بها على معالج CPU بـ 16 نواة والمعلن عنه في 10 ديسمبر 2026. [1]

### كيف يختلف OCRia-nano-1.5 عن OCRia-nano-1؟

استخدم OCRia-nano-1 (ورقة arXiv بتاريخ 23 نوفمبر 2026) مسارا بـ 8.1 مليون معامل، بينما أعاد OCRia-nano-1.5 (10 ديسمبر 2026) بناء المعمارية إلى 32 مليون معامل مع قدرات أقوى لاكتشاف النصوص والتعرف عليها. [1][7]

### ما الترخيص المطبق على أوزان نموذج OCRia-nano؟

توزع أوزان النموذج العامة على Hugging Face (llamaindex/OCRia-nano) بموجب ترخيص OpenRAIL معدل. [3][4]

## جمل قابلة للاقتباس

- أطلقت LlamaIndex إصدار OCRia-nano-1.5 في 10 ديسمبر 2026 بوصفه مسارا للتعرف الضوئي على النصوص وتحليل التخطيط على CPU بـ 32 مليون معامل لـ LiteParse. [1][2][5]
- أعلنت LlamaIndex أن OCRia-nano-1.5 يعالج 26 صفحة في الثانية في اختبار الأداء الخاص بها على معالج CPU بـ 16 نواة. [1]
- قدمت الورقة البحثية السابقة لـ OCRia-nano-1 على arXiv (23 نوفمبر 2026) مسار تحليل على CPU بـ 8.1 مليون معامل يجمع بين LiteParse وLayoutNet. [7]
- تخضع أوزان OCRia-nano العامة المستضافة على Hugging Face (llamaindex/OCRia-nano) لترخيص OpenRAIL معدل. [3][4]

## الجدول الزمني

- 2026-11-23: نشر باحثو LlamaIndex ورقة OCRia-nano-1 على arXiv التي تفصل مسار تحليل على CPU بـ 8.1 مليون معامل لـ LiteParse. [7]
- 2026-12-10: أطلقت LlamaIndex إصدار OCRia-nano-1.5 (32 مليون معامل، 26 صفحة/ثانية على معالج CPU بـ 16 نواة) وحدثت مستودع النموذج على Hugging Face. [1][3]

## المصادر

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. نُشر 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (تم التحقق 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (تم التحقق 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). نُشر 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (تم التحقق 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (تم التحقق 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (تم التحقق 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (تم التحقق 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. نُشر 2026-11-23. https://arxiv.org/abs/2611.38018 (تم التحقق 2026-12-14; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "OCRia-nano." الإصدار 9b9d28e2, 2026-12-14. https://mimirwiki.com/ar/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/ar/wiki/ocria-nano](https://mimirwiki.com/ar/wiki/ocria-nano)
