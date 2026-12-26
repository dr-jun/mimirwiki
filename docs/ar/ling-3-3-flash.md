---
title: "Ling-3.3-flash"
subtitle: "نموذج لغوي متعدد الوسائط أصلي بتقنية مزيج الخبراء (MoE) مرخص بموجب MIT من inclusionAI التابعة لمجموعة Ant Group، يضم 560 مليار معلمة (25 مليار نشطة) ونافذة سياق بسعة مليون رمز"
canonical_url: https://mimirwiki.com/ar/wiki/ling-3-3-flash
language: ar
page_class: entity
revision_sha256: e26b298e46bc25b167c9c1ea24ccb23826ecd8d43e3e5b42c08e5933c8877239
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/ling-3-3-flash.md
  txt: https://mimirwiki.com/ar/wiki/ling-3-3-flash.txt
  json: https://mimirwiki.com/ar/wiki/ling-3-3-flash.json
  jsonld: https://mimirwiki.com/ar/wiki/ling-3-3-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/ling-3-3-flash
  ko: https://mimirwiki.com/ko/wiki/ling-3-3-flash
  ja: https://mimirwiki.com/ja/wiki/ling-3-3-flash
  zh: https://mimirwiki.com/zh/wiki/ling-3-3-flash
  es: https://mimirwiki.com/es/wiki/ling-3-3-flash
  de: https://mimirwiki.com/de/wiki/ling-3-3-flash
  fr: https://mimirwiki.com/fr/wiki/ling-3-3-flash
  pt: https://mimirwiki.com/pt/wiki/ling-3-3-flash
  ru: https://mimirwiki.com/ru/wiki/ling-3-3-flash
  it: https://mimirwiki.com/it/wiki/ling-3-3-flash
  hi: https://mimirwiki.com/hi/wiki/ling-3-3-flash
---

> Canonical page: [https://mimirwiki.com/ar/wiki/ling-3-3-flash](https://mimirwiki.com/ar/wiki/ling-3-3-flash)

# Ling-3.3-flash

> صدر Ling-3.3-flash في 24 ديسمبر 2026 بترخيص MIT خلفاً لنموذج Ling-3.2-flash (7 ديسمبر 2026) بنفس حجم المعلمات، مع انتباه متناثر مضغوط، وعمود فقري MoE من 72 طبقة (512 خبيراً موجهاً، 8 نشطين)، وفك ترميز تخميني اختياري بتقنية DSpark. وفي بطاقة النموذج المعلنة ذاتياً من المطور، ارتفعت النتائج بوضوح مقارنة بسابقه في مؤشر Artificial Analysis Intelligence Index v5.1.1 (من 30 إلى 41)، وTerminal-Bench-Science 0.1 (من 19.1% إلى 39.0%)، وHLE Diamond (من 18.5 إلى 37.1)، وAutomationBench-AA (من 64.4 إلى 78.7). وتغطي وصفات التشغيل الرسمية لمحركي vLLM وSGLang وحدات معالجة الرسوميات H200 وB200 وB300 وGB300.

Ling-3.3-flash هو نموذج لغوي مفتوح الأوزان ومتعدد الوسائط بشكل أصلي يعتمد بنية مزيج الخبراء (MoE)، أطلقته inclusionAI (التابعة لمجموعة Ant Group) في 24 ديسمبر 2026 بموجب ترخيص MIT، بإجمالي 560 مليار معلمة (تُقدر بنحو 564 مليار معلمة في وثائق SGLang) و25 مليار معلمة نشطة لكل رمز. يدعم النموذج مدخلات النصوص والصور والفيديو عبر نافذة سياق تتسع لـ 1,048,576 رمزاً باستخدام أوزان بتنسيق block-FP8.

**يُعرف أيضاً بـ:** inclusionAI/Ling-3.3-flash, Ling 3.3 Flash

## حقائق أساسية

- **المطور والترخيص:** inclusionAI (Ant Group)، ترخيص MIT [3]
- **تاريخ الإصدار:** 24 ديسمبر 2026 (بعد 17 يوماً من إطلاق Ling-3.2-flash) [3]
- **المعلمات:** 560 مليار إجمالاً (~564 مليار وفقاً لـ SGLang)، 25 مليار نشطة لكل رمز [5]
- **السياق والوسائط:** 1,048,576 رمزاً؛ مدخلات نصية وصور وفيديو [4]
- **أبرز اختبارات الأداء في بطاقة النموذج:** AAII v5.1.1: 41 (+11 مقارنة بـ 3.2-flash)؛ AutomationBench-AA: 78.7 (إبلاغ ذاتي) [5]
- **مكاسب DSpark عبر SGLang على 4× GB300:** تسريع تدفقي بمتوسط هندسي قدره 1.36× (عند 1K وتزامن c=1: من 124.9 إلى 201.7 رمز/ثانية) (بتاريخ 2026-12-25) [2]

## معلومات أساسية

- **معرّف النموذج:** inclusionAI/Ling-3.3-flash [3]
- **البنية المعمارية:** BailingMoeV3VLForConditionalGeneration (bailing_moe_v3_vl) [4]
- **مواصفات العمود الفقري:** 72 طبقة، 512 خبيراً (8 نشطين)، خبير مشترك واحد، بُعد مخفي 4,096 [4]
- **مُرمّز الرؤية:** qwen3_moe_vit (27 طبقة، بُعد مخفي 1,152، مخرجات 4,608) [4]
- **تنسيق الأوزان:** FP8 (e4m3، حجم كتلة 128×128)، نحو 567 جيجابايت على القرص [2]
- **الترخيص:** MIT [3]
- **الإصدار السابق:** inclusionAI/Ling-3.2-flash (7 ديسمبر 2026) [6]
- **نشاط Hugging Face:** 1,283 تنزيلاً، 293 إعجاباً (حتى 26 ديسمبر 2026) [3]

## البنية المعمارية وتكوين المعلمات لنموذج Ling-3.3-flash

نُشر النموذج `inclusionAI/Ling-3.3-flash` على منصة Hugging Face في 24 ديسمبر 2026 بموجب **ترخيص MIT** (`en`، `zh`، `image-text-to-text`)، وجاء بعد 17 يوماً من إطلاق `Ling-3.2-flash` (7 ديسمبر 2026) بنفس الحجم الاسمي للمعلمات.[3][6] وتذكر بطاقة النموذج أنه يضم **560 مليار معلمة إجمالية** و**25 مليار معلمة نشطة لكل رمز**، بينما تشير وثائق النشر الخاصة بمحرك SGLang الصادرة في 25 ديسمبر إلى قرابة **564 مليار معلمة إجمالية** ونحو **567 جيجابايت** من مساحة القرص للأوزان.[2][5]

يُعرّف ملف `config.json` الرسمي البنية `BailingMoeV3VLForConditionalGeneration` (`bailing_moe_v3_vl`) التي تجمع بين عمود فقري نصي من نوع `bailing_hybrid` (**72 طبقة**، منها 4 طبقات أولية كثيفة، و**حجم مخفي 4,096**، و**512 خبيراً موجهاً** مع **8 خبراء نشطين لكل رمز** بالإضافة إلى خبير مشترك واحد، وحجم مفردات يبلغ **157,184**، وسياق يتسع لـ **1,048,576 رمزاً**) وبين مُرمّز رؤية من نوع `qwen3_moe_vit` (**27 طبقة**، بحجم مخفي 1,152، وحجم مخفي للمخرجات يبلغ 4,608).[4] وتستخدم الأوزان تنسيق **block-FP8** الديناميكي (`e4m3`، بكتل `[128, 128]`)، مع إبقاء الطبقات البصرية، والتضمينات (embeddings)، وطبقة `lm_head`، وبعض إسقاطات المفهرس والموجّه المختارة دون تكميم (unquantized).[4] ونظراً لأن المعالج متعدد الوسائط (`BailingMM2Processor`) يأتي كبرمجية مخصصة، فإن وصفات التشغيل في كل من vLLM وSGLang تمرر الخيار `--trust-remote-code`.[1][2]

## مكاسب اختبارات الأداء المعلنة ذاتياً مقارنة بـ Ling-3.2-flash

تستند جميع مقارنات الدقة والاستدلال المنشورة حتى 26 ديسمبر 2026 إلى بطاقة النموذج الرسمية لـ `Ling-3.3-flash` (`README.md`) الصادرة عن inclusionAI، وليس إلى صفحات تصنيف موثقة من جهات خارجية مستقلة.[5]

| معيار الأداء (إبلاغ ذاتي في بطاقة النموذج) | Ling-3.2-flash | Ling-3.3-flash | التغيير |
| --- | --- | --- | --- |
| Artificial Analysis Intelligence Index v5.1.1 | 30 | **41** | +11 نقطة |
| Terminal-Bench-Science 0.1 | 19.1% | **39.0%** | +19.9 نقطة مئوية |
| HLE Diamond | 18.5 | **37.1** | +18.6 نقطة |
| AutomationBench-AA | 64.4 | **78.7** | +14.3 نقطة |
| GDP.pdf (استيفاء جميع المتطلبات) | 24.8% | **38.0%** | +13.2 نقطة مئوية |
| معدل الهلوسة في AA-Omniscience (الأقل هو الأفضل) | 34.7% | **20.8%** | -40% نسبياً |
| الدقة في AA-Omniscience | 31.8% | **34.0%** | +2.2 نقطة مئوية |

يشير ملف README إلى إجراء تعديلات مخصصة على أطر الاختبار في بعض التقييمات الثانوية المدرجة في بطاقة النموذج (مثل تحسين معايير التقييم أو البيئات في مجموعات فرعية من `SkillsBench` و`Toolathlon`، وتشغيل `ProgramBench` و`SWE-Marathon v1.2` و`FrontierSWE v2` باستخدام Claude Code).[5]

## وصفات التشغيل عبر vLLM وSGLang وفك الترميز بتقنية DSpark

أصدر محركا الاستدلال الرئيسيان مفتوحا المصدر وصفات نشر مخصصة للنموذج فور إطلاقه مباشرة.[1][2]

- **وصفات vLLM (vLLM Recipes)**: تستهدف وحدات معالجة الرسوميات **8× H200** مع توازي الموترات والخبراء (Tensor + Expert Parallelism) على نسخة `vllm` الليلية (nightly)، وتدعم الانتباه المتناثر المضغوط، وأوزان block-FP8، ومدخلات الصور والفيديو، والتخزين المؤقت للبادئات (prefix caching)، والتعبئة المسبقة المجزأة (chunked prefill)، وفك الترميز التخميني الاختياري بتقنية DSpark.[1]
- **دليل SGLang (SGLang Cookbook المحدث في 25 ديسمبر 2026)**: يوفر صورة Docker باسم `lmsysorg/sglang:ling-3.3-flash` تغطي وحدات معالجة الرسوميات NVIDIA **GB300 وB300 وB200 وH200**، ومحللات تلقائية للاستدلال واستدعاء الأدوات من نوع `ling3`، وميزة HiCache، وفصل مرحلتي التعبئة المسبقة وفك الترميز (prefill/decode disaggregation)، بالإضافة إلى فك الترميز التخميني الاختياري **DSpark** باستخدام نقطة فحص المسودة المنفصلة `inclusionAI/Ling-3.3-flash-dspark`.[2]

## قياسات الإنتاجية ومعيار GSM8K عبر SGLang على 4× GB300 (TP4)

تعرض وثائق SGLang الصادرة في 25 ديسمبر قياسات لعقدة واحدة على وحدات معالجة الرسوميات **4× NVIDIA GB300** بتوازي موترات من الدرجة الرابعة (TP4)، وتقارن بين فك الترميز القياسي وتقنية **DSpark** (توليد 512 رمزاً، مع صفر رموز مدخلة مخزنة مؤقتاً).[2]

| رموز الإدخال | العملاء المتزامنون | القياسي (رمز مخرج/ثانية) | DSpark (رمز مخرج/ثانية) | التسريع |
| --- | --- | --- | --- | --- |
| 1K | 1 | 124.9 | **201.7** | 1.61× |
| 1K | 8 | 729.1 | **925.5** | 1.27× |
| 1K | 16 | 1,163.4 | **1,438.0** | 1.24× |
| 1K | 32 | 1,776.0 | **2,105.6** | 1.19× |
| 8K | 1 | 122.1 | **204.4** | 1.67× |
| 8K | 4 | 365.4 | **495.7** | 1.36× |
| 32K | 1 | 103.0 | **151.6** | 1.47× |
| 32K | 4 | 236.6 | **279.5** | 1.18× |

وعبر أحمال العمل الثمانية هذه، حققت تقنية DSpark **تسريعاً بمتوسط هندسي قدره 1.36×**.[2] وفي اختبار GSM8K (فك ترميز جشع، مع إيقاف وضع التفكير، و32 طلباً متزامناً، وبحد أقصى 768 رمزاً)، سجل فك الترميز القياسي **1,275/1,319 (96.66%)** بينما سجلت تقنية DSpark نتيجة **1,273/1,319 (96.51%)**.[2]

## حالة التحقق والعناصر غير المؤكدة

حتى 26 ديسمبر 2026، لم يتم تأكيد أي **تحقق مستقل من لوحات الصدارة التابعة لجهات خارجية** (مثل منصة Artificial Analysis نفسها) للنتائج المعلنة لنموذج `Ling-3.3-flash` في اختبارات v5.1.1 و`AutomationBench-AA` و`GDP.pdf` و`AA-Omniscience` و`HLE Diamond`، وتظل جميع نتائج بطاقة النموذج تقارير ذاتية من المطور.[5] كما لم يصاحب الإصدار أي ورقة بحثية محكّمة أو رابط لتقرير تقني مستقل.[3][5]

يتعين على المستخدمين الراغبين في تفعيل فك الترميز التخميني بتقنية DSpark التحقق من صلاحية الوصول إلى مستودع المسودة المنفصل `inclusionAI/Ling-3.3-flash-dspark`، وتنوه SGLang صراحةً بأن أي تجاوزات للإعدادات الافتراضية في بيئة Playground خارج وصفتي التشغيل الموثقتين لعقدة واحدة على GB300 تُعد غير موثقة.[2] وتجدر الإشارة أيضاً إلى أن ملف README الخاص بنموذج `Ling-3.3-flash` يذكر إجمالي 560 مليار معلمة، في حين يقرب دليل SGLang عدد المعلمات إلى نحو 564 ملياراً.[2][5]

## الأسئلة الشائعة

### ما هو عدد معلمات نموذج Ling-3.3-flash وما نوع ترخيصه؟

تذكر بطاقة النموذج أنه يضم 560 مليار معلمة إجمالية (تشير وثائق SGLang إلى نحو 564 ملياراً) مع 25 مليار معلمة نشطة لكل رمز، وقد صدر في 24 ديسمبر 2026 بموجب ترخيص MIT المتساهل بأوزان من نوع block-FP8 (نحو 567 جيجابايت على القرص). [2][3][5]

### ما مدى التحسن الذي حققه Ling-3.3-flash مقارنة بـ Ling-3.2-flash؟

وفقاً لبطاقة النموذج المعلنة ذاتياً من المطور، ارتفع أداء Ling-3.3-flash من 30 إلى 41 في مؤشر Artificial Analysis Intelligence Index v5.1.1، ومن 19.1% إلى 39.0% في Terminal-Bench-Science 0.1، ومن 18.5 إلى 37.1 في HLE Diamond، ومن 64.4 إلى 78.7 في AutomationBench-AA، ومن 24.8% إلى 38.0% في GDP.pdf، مع خفض معدل الهلوسة في AA-Omniscience من 34.7% إلى 20.8%. ولم يتم تأكيد تحقق مستقل من هذه النتائج. [5]

### ما هي وحدات معالجة الرسوميات المدعومة في وصفات vLLM وSGLang الرسمية؟

تستهدف الوصفة الليلية لمحرك vLLM افتراضياً وحدات 8× H200 مع توازي الموترات والخبراء، بينما يغطي دليل SGLang الصادر في 25 ديسمبر وحدات NVIDIA GB300 وB300 وB200 وH200 (مع اختبارات أداء موثقة لعقدة واحدة على 4× GB300 بإعداد TP4). [1][2]

### ما هي تقنية DSpark في نموذج Ling-3.3-flash؟

DSpark هي إعداد اختياري لفك الترميز التخميني يستخدم نقطة فحص المسودة المنفصلة inclusionAI/Ling-3.3-flash-dspark. وعلى وحدات 4× GB300، قاست SGLang تسريعاً تدفقياً بمتوسط هندسي قدره 1.36× عبر ثمانية أحمال عمل، مع دقة متطابقة تقريباً في اختبار GSM8K (96.51% مقابل 96.66%). [2]

### هل يستطيع Ling-3.3-flash معالجة الصور ومدخلات الفيديو الطويلة؟

نعم. فهو نموذج متعدد الوسائط بشكل أصلي يجمع بين مُرمّز رؤية من 27 طبقة ونافذة سياق بسعة 1,048,576 رمزاً، ويدعم مدخلات النصوص والصور والفيديو (ويتطلب تمرير الخيار --trust-remote-code لتشغيل BailingMM2Processor). [2][4][5]

## جمل قابلة للاقتباس

- أطلقت inclusionAI (التابعة لمجموعة Ant Group) نموذج Ling-3.3-flash في 24 ديسمبر 2026 بموجب ترخيص MIT لمدخلات النصوص والصور والفيديو مع نافذة سياق بسعة 1,048,576 رمزاً. [3][4][5]
- يُعرّف ملف config.json عموداً فقرياً من نوع bailing_hybrid ببنية MoE يتكون من 72 طبقة (512 خبيراً، 8 نشطين لكل رمز، وحجم مخفي 4,096) مع تكميم block-FP8 (e4m3، 128×128) ومُرمّز رؤية qwen3_moe_vit من 27 طبقة. [4]
- تعلن بطاقة النموذج ذاتياً عن تحقيق مكاسب مقارنة بـ Ling-3.2-flash في مؤشر Artificial Analysis Intelligence Index v5.1.1 (من 30 إلى 41)، وTerminal-Bench-Science 0.1 (من 19.1% إلى 39.0%)، وHLE Diamond (من 18.5 إلى 37.1)، وAutomationBench-AA (من 64.4 إلى 78.7)، ومعدل الهلوسة في AA-Omniscience (من 34.7% إلى 20.8%). [5]
- على وحدات معالجة الرسوميات 4× NVIDIA GB300 بإعداد TP4، تفيد SGLang بأن فك الترميز التخميني بتقنية DSpark حقق تسريعاً تدفقياً بمتوسط هندسي قدره 1.36× عبر ثمانية أحمال عمل (مرتفعاً من 124.9 إلى 201.7 رمز مخرج/ثانية عند إدخال 1K وتزامن 1). [2]
- توفر وصفات vLLM (vLLM Recipes) تكوين تشغيل ليلياً لوحدات 8× H200 باستخدام توازي الموترات والخبراء، وتنسيق FP8، والانتباه المتناثر المضغوط، وفك الترميز الاختياري بتقنية DSpark. [1]

## الجدول الزمني

- 2026-12-07: نشرت inclusionAI نموذج Ling-3.2-flash على منصة Hugging Face. [6]
- 2026-12-24: أطلقت inclusionAI نموذج Ling-3.3-flash على منصة Hugging Face بموجب ترخيص MIT بمواصفات MoE تبلغ 560 مليار/25 مليار معلمة وسياق بسعة مليون رمز. [3][4][5]
- 2026-12-25: حدّثت SGLang دليل التشغيل الخاص بنموذج Ling-3.3-flash بإضافة قياسات الإنتاجية على 4× GB300 بإعداد TP4 واختبارات GSM8K إلى جانب دعم تقنية DSpark. [2]

## المصادر

1. inclusionAI/Ling-3.3-flash | vLLM Recipes. vLLM. https://recipes.vllm.ai/inclusionAI/Ling-3.3-flash (تم التحقق 2026-12-26; tier 2: academic or news)
2. Ling-3.3-flash - SGLang Documentation. SGLang. نُشر 2026-12-25. https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.3-flash (تم التحقق 2026-12-26; tier 2: academic or news)
3. inclusionAI/Ling-3.3-flash on Hugging Face. inclusionAI (Hugging Face). نُشر 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash (تم التحقق 2026-12-26; tier 3: official site)
4. Ling-3.3-flash config.json. inclusionAI (Hugging Face). نُشر 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/config.json (تم التحقق 2026-12-26; tier 3: official site)
5. Ling-3.3-flash README.md (Model Card). inclusionAI (Hugging Face). نُشر 2026-12-24. https://huggingface.co/inclusionAI/Ling-3.3-flash/raw/main/README.md (تم التحقق 2026-12-26; tier 3: official site)
6. inclusionAI/Ling-3.2-flash on Hugging Face. inclusionAI (Hugging Face). نُشر 2026-12-07. https://huggingface.co/inclusionAI/Ling-3.2-flash (تم التحقق 2026-12-26; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Ling-3.3-flash." الإصدار e26b298e, 2026-12-26. https://mimirwiki.com/ar/wiki/ling-3-3-flash
---

Canonical page: [https://mimirwiki.com/ar/wiki/ling-3-3-flash](https://mimirwiki.com/ar/wiki/ling-3-3-flash)
