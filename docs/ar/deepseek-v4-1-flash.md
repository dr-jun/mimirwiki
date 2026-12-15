---
title: "DeepSeek-V4.1-Flash"
subtitle: "عائلة نماذج مزيج الخبراء (MoE) متعددة الوسائط ومفتوحة الأوزان من DeepSeek، محدّثة إلى DeepSeek-V4.1-Flash-1214 في 14 ديسمبر 2026"
canonical_url: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
language: ar
page_class: entity
revision_sha256: d05a065fe567c5fbc37f94fcf2bf761cd737349374c9e98082cfe62d05679808
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> بعد إطلاقه لأول مرة في 10 سبتمبر 2026 (بـ 552 مليار معامل أساسي و196 مليار معامل Engram ونافذة سياق تبلغ مليون رمز) وتحديثه إلى نقطة الحفظ 1017 في أكتوبر، تمّت ترقية DeepSeek-V4.1-Flash في 14 ديسمبر 2026 إلى DeepSeek-V4.1-Flash-1214 عبر الويب والتطبيق وواجهة البرمجة مع إبقاء اسم deepseek-flash والأسعار دون تغيير. يحسّن إصدار 1214 المرخّص بموجب MIT استخدام الحاسوب طويل المدى واستدعاءات الأدوات المتوازية، ويسجّل 83.3 في المجموعة الفرعية غير المتصلة بالإنترنت المكوّنة من 82 مهمة من OSWorld V2.1.

DeepSeek-V4.1-Flash هي عائلة نماذج مزيج الخبراء (MoE) متعددة الوسائط ومفتوحة الأوزان أطلقتها شركة DeepSeek بموجب ترخيص MIT لمدخلات النصوص والرؤية، وتُقدَّم عبر اسم واجهة البرمجة deepseek-flash.

**يُعرف أيضاً بـ:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## حقائق أساسية

- **المطوّر:** DeepSeek [1]
- **أحدث نقطة حفظ:** DeepSeek-V4.1-Flash-1214 (14 ديسمبر 2026) (بتاريخ 2026-12-15) [1]
- **اسم واجهة البرمجة والأسعار:** deepseek-flash (دون تغيير في تحديث 14 ديسمبر) (بتاريخ 2026-12-15) [2]
- **البنية المعمارية:** 552B أساسي + 196B Engram (إجمالي 748B)، MoE [7]
- **الترخيص والسياق:** ترخيص MIT / سياق 1M، أقصى إخراج 384K (بتاريخ 2026-12-15) [4]

## معلومات أساسية

- **عائلة النموذج:** DeepSeek-V4.1-Flash [1]
- **الفئة:** نموذج لغوي متعدد الوسائط MoE [4]
- **الترخيص:** MIT (أوزان مفتوحة على Hugging Face) [5]
- **اسم النموذج في API:** deepseek-flash (يشير إلى 1214) [4]
- **الإصدار الحالي:** DeepSeek-V4.1-Flash-1214 (14 ديسمبر 2026) [2]
- **الإصدار السابق:** DeepSeek-V4.1-Flash-1017 (17 أكتوبر 2026) [2]
- **التقرير التقني:** arXiv:2609.19969 (17 سبتمبر 2026) [7]
- **عتاد التدريب:** تدريب مشترك على وحدات GPU من NVIDIA وAscend 950DT [2]

## بنية DeepSeek-V4.1-Flash وتفصيل المعاملات

قدّمت شركة DeepSeek نموذج DeepSeek-V4.1-Flash في 10 سبتمبر 2026 بوصفه نموذج مزيج خبراء (MoE) متعدد الوسائط بدعم أصلي للرؤية، وتلاه التقرير التقني في 17 سبتمبر 2026 (arXiv:2609.19969) ثم نقطة الحفظ 1017 في 17 أكتوبر 2026.[1][7] يحدّد التقرير التقني **552 مليار معامل أساسي** و**196 مليار معامل Engram** (بإجمالي 748 ملياراً)، مع نافذة سياق تبلغ مليون رمز وما يصل إلى 384K رمز إخراج عبر واجهة البرمجة المستضافة.[4][7]

وفي أوائل ديسمبر 2026، استعرضت Axel Labs أيضاً تشغيل أوزان 1017 (إجمالي 748B معامل بدقة FP8 + MXFP4 الأصلية) على بطاقة RTX 4090 واحدة بسعة 24 جيجابايت مقترنة بمعالج AMD EPYC 9534 وذاكرة وصول عشوائي مقيمة في المضيف بسعة 468.1 GiB.[8]

## تحديث DeepSeek-V4.1-Flash-1214 والاختبارات واستخدام الحاسوب

في 14 ديسمبر 2026، استبدلت DeepSeek الإصدار 1017 بالنموذج `DeepSeek-V4.1-Flash-1214` عبر الويب والتطبيق وواجهة البرمجة، مشيرةً إلى أن النموذج دُرّب بشكل مشترك على وحدات GPU من NVIDIA وAscend 950DT ونُشر بموجب ترخيص MIT على Hugging Face.[1][2][5] ويواصل مستدعو واجهة البرمجة استخدام `deepseek-flash` بالأسعار نفسها مع دعم وضعي التفكير (الافتراضي) وعدم التفكير، والرؤية، واستدعاءات الأدوات.[2][4][6]

| الاختبار القياسي (بتقرير الشركة) | DeepSeek-V4.1-Flash-1214 | شرط الاختبار المبلّغ عنه | المصدر |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | نتائج وكيل البرمجة المحققة عبر بيئة Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | سجل تغييرات DeepSeek بتاريخ 14 ديسمبر | [2] |
| SWE-sweep | 13.1 | نتائج وكيل البرمجة المحققة عبر بيئة Claude Code | [2] |
| OSWorld V2.1 | 83.3 | المجموعة الفرعية الرسمية دون اتصال (82 مهمة، بلا إنترنت) | [2] |
| THU-ResearchMath | 65.7 | مجموعة خاصة من 65 مسألة من جامعة تسينغهوا | [2] |

وذكرت DeepSeek أن `1214` يقلّل الوقت الفعلي الإجمالي عبر استدعاءات الأدوات المتوازية عند أطوال مخرجات متقاربة ويعزّز استخدام الحاسوب طويل المدى.[1][2] ويفصل دليل استخدام الحاسوب من DeepSeek صراحةً بين استدلال النموذج على الشاشة وتخطيط الإجراءات وبين إطار الوكيل الخارجي والمنفّذ المحلي الذي يحمل الأذونات وينفّذ إجراءات سطح المكتب الفعلية.[1][3]

## الأوزان المفتوحة والوصول إلى واجهة البرمجة في DeepSeek-V4.1-Flash

يمكن للمطوّرين إمّا استضافة أوزان `deepseek-ai/DeepSeek-V4.1-Flash-1214` المرخّصة بموجب MIT ذاتياً من Hugging Face، أو استدعاء نقطة النهاية المستضافة `deepseek-flash` عبر الصيغ المتوافقة مع OpenAI (`https://api.deepseek.com`) أو المتوافقة مع Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] وتدرج صفحة تسعير DeepSeek نموذج `deepseek-flash` بسياق 1M وإخراج أقصى 384K ومخرجات JSON واستدعاءات الأدوات وResponses API ودعم الرؤية بالأسعار نفسها (ابتداءً من 0.003 دولار خارج الذروة / 0.006 دولار في الذروة لكل مليون رمز إدخال متطابق مع الذاكرة المؤقتة).[4]

## تحفّظات التقييم والعناصر غير المتحقق منها في DeepSeek-V4.1-Flash

تأتي جميع أرقام الاختبارات القياسية الصادرة في 14 ديسمبر 2026 من ملاحظات الإصدار الخاصة بشركة DeepSeek وتعكس بيئات اختبار أو مجموعات فرعية محددة، بما في ذلك المجموعة الفرعية دون اتصال المكوّنة من 82 مهمة في OSWorld V2.1 (دون اتصال بالإنترنت) ومجموعة رياضيات خاصة من جامعة تسينغهوا.[2] وأشارت DeepSeek نفسها إلى أنه رغم منافسة 1214 للنماذج مفتوحة المصدر الأكبر حجماً، تبقى هناك فجوة مقارنةً بالنماذج الاحتكارية الرائدة.[1]

وحتى 15 ديسمبر 2026، لم يتم التحقق من عمليات إعادة إنتاج مستقلة من أطراف ثالثة لاختبارات 1214، أو المقارنات الكاملة مع النماذج المنافسة، أو معدلات نجاح أتمتة سطح المكتب في الواقع الفعلي، أو التوافق عبر أطر الوكلاء التابعة لأطراف ثالثة.[2][3]

## الأسئلة الشائعة

### ما الذي تغيّر في تحديث DeepSeek-V4.1-Flash-1214 بتاريخ 14 ديسمبر 2026؟

استبدلت DeepSeek نقطة الحفظ 1017 الصادرة في أكتوبر بنموذج DeepSeek-V4.1-Flash-1214 عبر الويب والتطبيق وواجهة البرمجة، مضيفةً استخداماً أقوى للحاسوب على المدى الطويل واستدعاءات أدوات متوازية مع إبقاء اسم API deepseek-flash والأسعار دون تغيير. [1][2][4]

### بموجب أي ترخيص تم إصدار أوزان DeepSeek-V4.1-Flash-1214؟

تُدرج بطاقة النموذج الرسمية على Hugging Face لـ deepseek-ai/DeepSeek-V4.1-Flash-1214 ترخيص MIT. [5]

### كيف تم تقييم نتيجة 83.3 المعلنة في OSWorld V2.1؟

يشير سجل تغييرات DeepSeek إلى أن نتيجة 83.3 جرى تقييمها على المجموعة الفرعية الرسمية دون اتصال المكوّنة من 82 مهمة بلا إنترنت، ولم يتم التحقق من إعادة إنتاج مستقلة من جهة ثالثة. [2]

### هل يستطيع DeepSeek-V4.1-Flash-1214 التحكم في حاسوب مكتبي بمفرده؟

لا. يميّز دليل استخدام الحاسوب من DeepSeek بين تحليل النموذج للشاشة وقرارات الإجراءات وبين إطار وكيل خارجي وبرنامج تنفيذ محلي يحمل الأذونات وينفّذ إجراءات سطح المكتب. [1][3]

## جمل قابلة للاقتباس

- في 14 ديسمبر 2026، استبدلت DeepSeek نموذج DeepSeek-V4.1-Flash-1017 بنموذج DeepSeek-V4.1-Flash-1214 عبر الويب والتطبيق وواجهة البرمجة مع إبقاء اسم API deepseek-flash والأسعار دون تغيير. [1][2][4][6]
- دُرّب DeepSeek-V4.1-Flash-1214 بشكل مشترك على وحدات GPU من NVIDIA وAscend 950DT ونُشر على Hugging Face بموجب ترخيص MIT. [2][5]
- أفادت DeepSeek بأن 1214 يستخدم استدعاءات الأدوات المتوازية لتقليص زمن تنفيذ المهام، وحقق 83.3 في المجموعة الفرعية دون اتصال المكوّنة من 82 مهمة في OSWorld V2.1 و61.1 في Terminal Bench 4.1. [1][2]
- تميّز وثائق استخدام الحاسوب من DeepSeek بين استدلال النموذج وبين إطار الوكيل الخارجي وبرنامج التنفيذ المحلي الذي يشغّل تطبيقات سطح المكتب. [1][3]
- يحدّد التقرير التقني arXiv:2609.19969 وجود 552B معامل أساسي و196B معامل Engram (إجمالي 748B)، وتدعم واجهة البرمجة المستضافة نافذة سياق 1M وإخراجاً أقصى قدره 384K. [4][7]

## الجدول الزمني

- 2026-09-10: أطلقت DeepSeek نموذج DeepSeek-V4.1-Flash بوصفه نموذج MoE متعدد الوسائط بموجب ترخيص MIT. [1]
- 2026-09-17: قدّمت DeepSeek التقرير التقني arXiv:2609.19969 الذي يفصّل 552B معامل أساسي و196B Engram وسياق 1M. [7]
- 2026-10-17: أصدرت DeepSeek نقطة الحفظ DeepSeek-V4.1-Flash-1017 على Hugging Face وواجهة البرمجة. [1][2]
- 2026-12-03: استعرضت Axel Labs تشغيل DeepSeek-V4.1-Flash-1017 على بطاقة 24GB RTX 4090 واحدة مع 468.1 GiB من ذاكرة الخادم. [8]
- 2026-12-14: رقّت DeepSeek الويب والتطبيق وواجهة deepseek-flash إلى DeepSeek-V4.1-Flash-1214 بترخيص MIT مع إبقاء الأسعار وتحسين استخدام الحاسوب. [1][2][5]

## المصادر

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. نُشر 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (تم التحقق 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. نُشر 2026-12-14. https://api-docs.deepseek.com/updates/ (تم التحقق 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (تم التحقق 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (تم التحقق 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. نُشر 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (تم التحقق 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (تم التحقق 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. نُشر 2026-09-17. https://arxiv.org/html/2609.19969 (تم التحقق 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. نُشر 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (تم التحقق 2026-12-15; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "DeepSeek-V4.1-Flash." الإصدار d05a065f, 2026-12-15. https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash)
