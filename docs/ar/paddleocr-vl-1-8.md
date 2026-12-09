---
title: "PaddleOCR-VL-1.8"
subtitle: "نموذج مدمج للرؤية واللغة من PaddlePaddle لتحليل المستندات على مرحلتين"
canonical_url: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
language: ar
page_class: entity
revision_sha256: a6e9518bc04e322698c90e94bf00a1be298ad132bb3b14b1f76c1fa77213906a
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  es: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8](https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 هو نموذج مفتوح المصدر لتحليل المستندات بترخيص Apache-2.0، أصدره فريق PaddlePaddle في ديسمبر 2026 بوصفه المسار الافتراضي في PaddleOCR 3.8.0. يعمل على مرحلتين باستخدام PP-DocLayoutV4 لتحليل التخطيط ونموذج للرؤية واللغة يضم 900 مليون معلَمة للتعرّف على المحتوى. ويستهدف الصفحات المصوّرة أو المشوّهة والمحارف النادرة وأنظمة كتابة الأقليات العرقية في الصين.

PaddleOCR-VL-1.8 هو نظام مدمج للرؤية واللغة لتحليل المستندات، أصدره فريق PaddlePaddle في ديسمبر 2026. يستخرج النظام النص المنظّم والجداول والصيغ وترتيب القراءة من الصور وملفات PDF. ويجمع بين نموذج جديد لتحليل تخطيط الصفحة يُسمّى PP-DocLayoutV4 ونموذج للرؤية واللغة يضم 900 مليون معلَمة للتعرّف على محتوى مناطق الصفحة. وهو مسار تحليل المستندات الافتراضي في PaddleOCR 3.8.0.

**يُعرف أيضاً بـ:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## حقائق أساسية

- **المطوّر:** فريق PaddlePaddle [1]
- **تاريخ الإصدار:** 2026-12-03 (الإصدار 3.8.0) [6]
- **حجم نموذج التعرّف:** 900 مليون معلَمة [1]
- **الترخيص:** Apache-2.0 (بتاريخ 2026-12-07) [3]

## معلومات أساسية

- **المطوّر:** فريق PaddlePaddle (تشنغ تسوي (Cheng Cui) وآخرون) [2]
- **التقرير التقني:** arXiv:2612.04209 (2026-12-02) [2]
- **إصدار البرنامج:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **نموذج تحليل التخطيط:** PP-DocLayoutV4 [2]
- **نموذج التعرّف:** نموذج للرؤية واللغة يضم 900 مليون معلَمة [1]
- **الترخيص:** Apache-2.0 (بتاريخ 2026-12-07) [3]
- **معدل المعالجة (A100):** 4.34 صفحة في الثانية (بحسب تقرير المطوّر) (بتاريخ 2026-12-04) [1]
- **متطلبات التشغيل:** Python 3.9 أو أحدث، وPaddleX 3.8.x (بتاريخ 2026-12-03) [6]

## بنية PaddleOCR-VL-1.8 ذات المرحلتين ونموذج PP-DocLayoutV4

يحتفظ PaddleOCR-VL-1.8 ببنية سلسلة PaddleOCR-VL ذات المرحلتين، التي تفصل تحليل تخطيط الصفحة عن التعرّف على محتوى كل منطقة فيها.[1][2] وعوضًا عن تمرير صفحة كاملة كثيفة المحتوى إلى نموذج كبير متعدد الوسائط يعالجها من البداية إلى النهاية، تحدد المرحلة الأولى مواضع المناطق وترتيب قراءتها، ليقرأ نموذج الرؤية واللغة، الذي يضم 900 مليون معلَمة، كل عنصر على حدة بعد اقتصاصه.[1]

في المرحلة الأولى، يقدّم PaddleOCR-VL-1.8 نموذج PP-DocLayoutV4، الذي يتنبأ بمربعات إحاطة رباعية الأضلاع، ويقدّر هندسة الصفحة لإتاحة تصحيح التشوّه اختياريًا، ويرتّب عناصر التخطيط عبر نمذجة علاقات التعاقب والأسبقية معًا في تمريرة أمامية واحدة.[2][6] وفي المستندات متعددة الصفحات، يدعم المسار دمج الجداول الممتدة عبر الصفحات، وإعادة بناء التسلسل الهرمي للعناوين، وإعادة وصل أجزاء الفقرات.[6]

## التعرّف على الحالات قليلة التكرار وأنظمة الكتابة التي يغطيها PaddleOCR-VL-1.8

يستهدف PaddleOCR-VL-1.8 حالات الإخفاق التي لا تزال تظهر في المستندات الممسوحة ضوئيًا أو المصوّرة في ظروف واقعية، ومنها المحارف الصينية النادرة، وأنظمة كتابة الأقليات العرقية، والكتب القديمة، والجداول المعقّدة، والصيغ الرياضية.[1][2] ووفقًا للتقرير التقني (arXiv:2612.04209)، أعاد فريق التطوير بناء بيانات تدريب نموذج التعرّف عبر استخراج البيانات مع إزالة التلوّث، ووسمها بالتوافق، وتوليد بيانات اصطناعية موجّهة، والتحسين المتكرر استنادًا إلى الأخطاء.[2]

يفيد الفريق في ملاحظات إصدار PaddleOCR v3.8.0 بأن دقة التعرّف على المحارف الصينية النادرة ارتفعت من 47.92% إلى 98.91%.[6] وفي الاختبار المعياري CMLOCRBench، الذي يغطي ثمانية أنظمة كتابة لأقليات عرقية في الصين، يحقق PaddleOCR-VL-1.8 نتيجة 0.868 وفق مقياس 1-CER، أي متوسط دقة قدره 86.8%، ويضيف دعمًا مدمجًا للكتابة المنغولية التقليدية ولنظام كتابة لغة يي المعياري في ليانغشان (Liangshan Standard Yi).[2][6]

## نتائج اختبارات PaddleOCR-VL-1.8 ومعدل معالجة الاستدلال بحسب المطوّر

قيّم فريق PaddlePaddle نموذج PaddleOCR-VL-1.8 باستخدام أربعة اختبارات معيارية عامة لتحليل المستندات. وبلغ متوسط درجاته في الاختبارات الأربعة 93.58، وهو أعلى متوسط إجمالي بين نماذج التعرّف الضوئي على المحارف (OCR) المتخصصة والنماذج متعددة الوسائط العامة التي اختبرها المؤلفون.[1][2]

| الاختبار المعياري | الدرجة التي أبلغ عنها المطوّر |
| --- | --- |
| OmniDocBench v1.6 | 97.44 |
| Real5-OmniDocBench | 94.67 |
| Wild-OmniDocBench | 91.18 |
| MDPBench (17 لغة) | 91.02 |

وفيما يخص سرعة تقديم الخدمة، يفيد فريق PaddlePaddle بأن معدل تحليل المستندات بلغ 4.34 صفحة في الثانية باستخدام وحدة معالجة رسومات واحدة من طراز NVIDIA A100 عند معالجة عدد كبير من الطلبات بالتوازي.[1] جميع درجات الاختبارات المعيارية وقياسات السرعة واردة عن المطوّر. ولا تتناول وثائق الإصدار إعادة إنتاج النتائج على يد جهات مستقلة، ولا الأداء عند اختلاف جودة المسح الضوئي أو اللغات أو تكوينات العتاد.[1][2]

## نشر PaddleOCR-VL-1.8 ودمجه في PaddleOCR 3.8.0

أصبح PaddleOCR-VL-1.8 مسار تحليل المستندات الافتراضي في PaddleOCR v3.8.0، الذي صدر في 3 ديسمبر 2026 بترخيص Apache-2.0.[3][5][6] ويتطلب تشغيل المسار Python 3.9 أو أحدث وPaddleX 3.8.x.[6]

وفقًا لملاحظات الإصدار والوثائق، تشمل خيارات النشر الاستدلال المحلي، والتعرّف على محتوى المناطق باستخدام مكتبة Transformers، وصور Docker للتشغيل مع اتصال بالإنترنت أو بدونه على وحدات معالجة الرسومات القياسية من NVIDIA ووحدات SM120، مع استخدام صور خادم vLLM 0.19.0 نفسها. وتشمل الخيارات أيضًا تقديم الخدمة باستقرار عالٍ (HPS) باستخدام صور PaddleX 3.8 وحزمة تطوير البرمجيات (SDK) المطابقة لها.[4][5][6]

## الأسئلة الشائعة

### ما هو PaddleOCR-VL-1.8؟

PaddleOCR-VL-1.8 هو نظام للرؤية واللغة يحلل المستندات على مرحلتين، أصدره فريق PaddlePaddle في ديسمبر 2026. ويجمع بين محلّل التخطيط PP-DocLayoutV4 ونموذج للرؤية واللغة يضم 900 مليون معلَمة للتعرّف على المحتوى. وهو مسار تحليل المستندات الافتراضي في PaddleOCR 3.8.0. [1][2][6]

### لماذا يفصل PaddleOCR-VL-1.8 تحليل التخطيط عن التعرّف على النص؟

يتيح هذا الفصل لنموذج PP-DocLayoutV4 تحديد مواضع المناطق بإطارات رباعية الأضلاع، وتعيين ترتيب القراءة، وتصحيح هندسة الصفحة اختياريًا في تمريرة واحدة، بينما يعالج نموذج الرؤية واللغة المدمج، الذي يضم 900 مليون معلَمة، كل منطقة على حدة بعد اقتصاصها. [1][2][6]

### ما نتائج الاختبارات المعيارية التي أعلنها مطوّرو PaddleOCR-VL-1.8؟

أعلن فريق PaddlePaddle عن درجات بلغت 97.44 في OmniDocBench v1.6، و94.67 في Real5-OmniDocBench، و91.18 في Wild-OmniDocBench، و91.02 في MDPBench الذي يغطي 17 لغة، بمتوسط قدره 93.58. وأعلن أيضًا عن معدل معالجة بلغ 4.34 صفحة في الثانية باستخدام وحدة معالجة رسومات واحدة من طراز A100. [1][2]

### ما أنظمة الكتابة التي أضيفت إلى PaddleOCR-VL-1.8، وما التحسينات التي طرأت على التعرّف على الحالات قليلة التكرار؟

يفيد المطوّرون بأن دقة التعرّف على المحارف الصينية النادرة ارتفعت من 47.92% إلى 98.91%، وأن متوسط الدقة بلغ 86.8% (0.868 وفق مقياس 1-CER) عبر ثمانية أنظمة كتابة لأقليات عرقية في الصين ضمن CMLOCRBench. وأضاف النموذج دعمًا مدمجًا للكتابة المنغولية التقليدية ولنظام كتابة لغة يي المعياري في ليانغشان. [2][6]

## جمل قابلة للاقتباس

- يجمع PaddleOCR-VL-1.8 بين نموذج تحليل التخطيط PP-DocLayoutV4 ونموذج للرؤية واللغة يضم 900 مليون معلَمة للتعرّف على المحتوى، ضمن مسار لتحليل المستندات على مرحلتين. [1][2]
- أصبح PaddleOCR-VL-1.8 مسار تحليل المستندات الافتراضي في PaddleOCR v3.8.0، الذي صدر في 3 ديسمبر 2026. [5][6]
- في تقييمات المطوّر، سجّل PaddleOCR-VL-1.8 درجات بلغت 97.44 في OmniDocBench v1.6، و94.67 في Real5-OmniDocBench، و91.18 في Wild-OmniDocBench، و91.02 في MDPBench. [1][2]
- يفيد فريق PaddlePaddle بأن معدل تحليل المستندات باستخدام PaddleOCR-VL-1.8 بلغ 4.34 صفحة في الثانية على وحدة معالجة رسومات واحدة من طراز NVIDIA A100. [1]
- يحقق PaddleOCR-VL-1.8 نتيجة 0.868 وفق مقياس 1-CER في CMLOCRBench عبر ثمانية أنظمة كتابة لأقليات عرقية في الصين، ويدعم دعمًا مدمجًا الكتابة المنغولية التقليدية ونظام كتابة لغة يي المعياري في ليانغشان. [2][6]

## الجدول الزمني

- 2026-12-02: نشر فريق PaddlePaddle التقرير التقني لـ PaddleOCR-VL-1.8 على arXiv (arXiv:2612.04209). [2]
- 2026-12-03: صدر PaddleOCR v3.8.0 على GitHub، مع اعتماد PaddleOCR-VL-1.8 وPP-DocLayoutV4 ضمن المسار الافتراضي لتحليل المستندات. [6][5]
- 2026-12-04: نشر فريق PaddlePaddle مقال الإعلان عن إصدار PaddleOCR-VL-1.8 على Hugging Face. [1]
- 2026-12-06: حُدّثت بطاقة نموذج PaddlePaddle/PaddleOCR-VL-1.8 على Hugging Face بموجب ترخيص Apache-2.0. [3]

## المصادر

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). نُشر 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (تم التحقق 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). نُشر 2026-12-02. https://arxiv.org/abs/2612.04209 (تم التحقق 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). نُشر 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (تم التحقق 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (تم التحقق 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (تم التحقق 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). نُشر 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (تم التحقق 2026-12-07; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "PaddleOCR-VL-1.8." الإصدار a6e9518b, 2026-12-07. https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8](https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8)
