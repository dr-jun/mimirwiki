---
title: "Muse Glimmer 1.5 (ميوز غليمر 1.5)"
subtitle: "نموذج Meta متعدد الوسائط مفتوح الأوزان بحجم 30 مليار معلمة ومرخص بموجب Apache 2.0، مصمم لسير عمل الوكلاء والبرمجة على الأجهزة المحلية"
canonical_url: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
language: ar
page_class: entity
revision_sha256: b365874c5075cb6c44c555d7f72580a85c975676c864ebdeb8af10ac29d97c38
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  ru: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/ar/wiki/muse-glimmer-1-5](https://mimirwiki.com/ar/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5 (ميوز غليمر 1.5)

> أصدرت Meta نموذج Muse Glimmer 1.5 على Hugging Face وdev.meta.ai بدقة BF16 الكاملة (59.6 غيغابايت)، مع نقاط تحقق مكمّمة بـ4 بت ومدرّبة مع مراعاة التكميم (GGUF وNVFP4 وINT4)، إلى جانب صادرات ExecuTorch ومسودات فك الترميز التخميني DFlash-2 ومحرك الاستدلال مفتوح المصدر muse-inference. يقبل النموذج المدخلات النصية والصورية والمرئية مع تحكم في مستوى الاستدلال من low إلى xhigh، ويتسع لنافذة سياق بمليون رمز ضمن 32 غيغابايت من الذاكرة العشوائية باستخدام تكميم ذاكرة KV المؤقتة بـ4 بت، غير أن السرعات الفعلية على مجموعة متنوعة من أجهزة المستهلكين تنتظر اختبارات مستقلة أوسع.

Muse Glimmer 1.5 هو نموذج لغوي متعدد الوسائط كثيف (dense) مفتوح الأوزان بحجم 30 مليار معلمة، أصدرته Meta في 18 ديسمبر 2026 بموجب ترخيص Apache 2.0، ومخصص للبرمجة المحلية وسير العمل الوكيلي متعدد الخطوات على أجهزة المستهلكين.

**يُعرف أيضاً بـ:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## حقائق أساسية

- **تاريخ الإصدار:** 18 ديسمبر 2026 [1]
- **البنية والحجم:** 30 مليار معلمة كثيفة متعددة الوسائط (نص، صورة، فيديو) [1]
- **الترخيص:** Apache 2.0 (أوزان مفتوحة) [1]
- **السياق والذاكرة:** مليون رمز في نحو 21.8 إلى 22.1 جيبي بايت (GiB) (الأوزان + ذاكرة KV بـ4 بت) [1]
- **بيئات التشغيل المحلية:** muse-inference وllama.cpp وExecuTorch وvLLM وSGLang [1]

## معلومات أساسية

- **المطور:** Meta [1]
- **تاريخ الإصدار:** 18 ديسمبر 2026 [1]
- **عدد المعلمات:** 30 مليار (كثيف) [1]
- **الوسائط:** إدخال نصي وصوري ومرئي [8]
- **الترخيص:** Apache 2.0 [1]
- **صيغ التكميم:** BF16 وGGUF Q4_K وNVFP4 وINT4 وExecuTorch [8]
- **مسودة فك الترميز التخميني:** DFlash-2 (نقاط تحقق مساعدة) [8]

## تصميم النموذج ونطاق الإصدار

صدر Muse Glimmer 1.5 في 18 ديسمبر 2026، ويحتفظ بالبنية الكثيفة ذاتها بحجم 30 مليار معلمة التي يتميز بها Muse Glimmer 1.0، مع ترقية كبيرة في قدرات البرمجة والاستدلال والعمل الوكيلي متعدد الخطوات.[1][6] يقبل مدخلات نصية وصورية ومرئية أصلية، ويدعم مستوى استدلال قابلاً للتعديل من `low` إلى `xhigh`، ويحافظ على التوافق مع هياكل التشغيل (scaffold) وأنظمة الاختبار (harness) الخاصة بـ Muse Glimmer 1.0.[1][8]

أتاحت Meta الأوزان بموجب ترخيص Apache 2.0 المتساهل على Hugging Face وdev.meta.ai، مع `muse-inference`، وهو محرك استدلال محلي مفتوح المصدر مبني على PyTorch وExecuTorch وHelion.[1] وتذكر Meta أن النموذج قُيّم بموجب إطار Meta Superintelligence Scaling Framework واجتاز عتبات الإصدار قبل النشر.[1]

## صيغ التوزيع وذاكرة الأجهزة

نشرت Meta ثماني مستودعات ضمن مجموعة Muse Glimmer 1.5 ليتمكن المطورون من اختيار الصيغة التي تناسب بيئة التشغيل ووحدة معالجة الرسومات لديهم.[8]

| نقطة التحقق | الصيغة | الحجم (النموذج + مسودة DFlash-2) | حالة الاستخدام الأساسية |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17.4 غيغابايت + 1.9 غيغابايت | `llama.cpp` على Apple Silicon ووحدات المعالجة المركزية وAMD/Intel ووحدات معالجة الرسومات السابقة لجيل Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | safetensors من NVIDIA ModelOpt | 17.4 غيغابايت + 1.9 غيغابايت | `SGLang` / `vLLM` على وحدات معالجة الرسومات من NVIDIA بجيل Blackwell فما فوق [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | safetensors مضغوطة بصيغة INT4 | 16.0 غيغابايت + 1.8 غيغابايت | مطورو المحركات والمحوّلات المخصصة (ليس تحميلاً مباشراً قياسياً) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | تصدير ExecuTorch | يختلف حسب الهدف | نشر محلي عبر `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | safetensors بدقة BF16 | 59.6 غيغابايت + 5.5 غيغابايت | أبحاث الدقة الكاملة والضبط الدقيق [2][8] |

وفقاً لجدول التكميم الصادر عن Meta، تشغل الأوزان مع ذاكرة KV مؤقتة بسياق مليون رمز مكمّمة بـ4 بت نحو 22.1 جيبي بايت في INT4 (متوسط تراجع في الدقة بنسبة 2.0% عبر 16 معياراً) و21.8 جيبي بايت في NVFP4 (تراجع بنسبة 1.3%)، دون احتساب نحو 2.5 إلى 3.5 جيبي بايت من المخازن المؤقتة لعمليات الحساب والتفعيل أثناء التشغيل.[1] وتشير Meta إلى أن وحدات GPU بسعة 24 جيبي بايت تتسع لسياق 512 ألف رمز، أو لمليون رمز عند نقل مشفّر الرؤية إلى وحدة المعالجة المركزية، بينما تتسع ذاكرة الوصول العشوائي بسعة 32 غيغابايت للسياق الكامل بمليون رمز.[1]

## نتائج الاختبارات المعيارية المعلنة

عند مستوى الاستدلال `xhigh`، أعلنت Meta تحسينات ملحوظة مقارنة بـ Muse Glimmer 1.0 (بمستوى `high`) في تقييمات العمل الوكيلي والبرمجة والوسائط المتعددة وتعدد اللغات.[1][6]

| المعيار | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (البرمجة) | 74.1 | 4.4 | 63.0 |
| Terminal-Bench 4.1-AA | 34.9 | 0.5 | 21.2 |
| FrontierCode-AA 2.0 | 26.2 | 1.3 | 16.1 |
| AutomationBench-AA | 65.0 | 6.8 | 57.9 |
| Agents' Last Exam v1.1 | 39.7 | 13.2 | 28.9 |
| AA-Briefcase v1.1 (تصنيف Elo) | 1,547 | 480 | 1,485 |
| OSWorld v2.1 (الوسائط المتعددة) | 32.1 | 1.9 | 17.2 |
| VideoMME v2 | 66.0 | 52.3 | 62.8 |

تشير ملاحظة منهجية التقييم لدى Meta إلى أن النماذج التابعة لجهات خارجية قُيّمت بإعدادات مشتركة غير مضبوطة خصيصاً لكل مزود، لذا قد لا تعكس النتائج الأداء الأمثل لكل مزود.[7] وعلى مؤشر الذكاء المنشور من Artificial Analysis، استشهدت مدونة Meta بنتائج الإصدار v5.0.2 (34 عند 88.65 مليون رمز مخرجات)، بينما نقل موقع TestingCatalog عن Artificial Analysis نتيجة 31 على الإصدار v5.1.[1][6]

## ادعاءات الإنتاجية والحدود غير المتحقق منها

نشرت Meta منحنيات إنتاجية للتعبئة المسبقة (prefill) وفك الترميز (decode) عبر NVIDIA RTX 5090 (NVFP4 وINT4) وA100 وAMD MI300X وApple M5 Max، وأظهرت أن RTX 5090 (NVFP4) تبلغ 258.6 رمزاً في الثانية في فك الترميز عند 128 رمز إدخال، و12.9 ألف رمز في الثانية في التعبئة المسبقة عند 2 ألف رمز إدخال.[1] غير أن ملف `GETTING_STARTED.md` لدى Meta يحذر من أن الدعم في محركات الاستدلال لا يزال قيد الإضافة عبر طلبات السحب (draft pull requests)، لذا لا ينبغي توقع السرعات المثلى قبل دمج تلك التغييرات.[8]

ما زالت السرعة الفعلية، واستهلاك الذاكرة المستدام، وموثوقية استخدام الأدوات على مجموعة متنوعة من الحواسيب المحمولة الاستهلاكية ووحدات GPU الأقدم وإعدادات المعالجة المركزية فقط، غير متحقق منها خارج المعايير المنشورة من Meta.

## الأسئلة الشائعة

### ما الترخيص الذي يستخدمه Muse Glimmer 1.5؟

أصدرت Meta نموذج Muse Glimmer 1.5 بموجب ترخيص Apache 2.0 للأوزان المفتوحة. [1][6]

### أي نقطة تحقق على Hugging Face ينبغي للمستخدمين الاستهلاكيين اختيارها؟

توصي Meta بـ Muse-Glimmer-1.5-30B-GGUF (17.4 غيغابايت + 1.9 غيغابايت للمسودة المرفقة) لاستخدامه مع llama.cpp على Apple Silicon ووحدات المعالجة المركزية وAMD/Intel ووحدات معالجة الرسومات السابقة لجيل Blackwell، وبصيغة NVFP4 مع SGLang أو vLLM على وحدات معالجة الرسومات من NVIDIA بجيل Blackwell فما فوق. أما نقطة تحقق INT4 فمخصصة لمطوري المحركات والمحوّلات المخصصة. [3][4][5][8]

### كم من الذاكرة يحتاج سياق بمليون رمز؟

مع تكميم ذاكرة KV بـ4 بت، تستهلك الأوزان مع ذاكرة KV بسياق مليون رمز نحو 21.8 جيبي بايت (NVFP4) إلى 22.1 جيبي بايت (INT4)، دون احتساب نحو 2.5 إلى 3.5 جيبي بايت من مخازن التشغيل المؤقتة. وتقول Meta إن 32 غيغابايت من ذاكرة الوصول العشوائي تتسع لسياق مليون رمز، بينما تتسع وحدات GPU بسعة 24 جيبي بايت لسياق 512 ألف رمز، أو لمليون رمز مع نقل مشفّر الرؤية إلى وحدة المعالجة المركزية. [1]

### هل تتوفر اختبارات أجهزة مستقلة بالفعل؟

ليس بعد في مصادر يوم الإصدار هذه. وتشير Meta أيضاً إلى أن تكاملات المحركات ما زالت قيد العمل، وقد تتحسن السرعات بعد دمج تلك التغييرات. [8]

## جمل قابلة للاقتباس

- في 18 ديسمبر 2026، أصدرت Meta نموذج Muse Glimmer 1.5، وهو نموذج كثيف متعدد الوسائط (نص وصورة وفيديو) بحجم 30 مليار معلمة، بموجب ترخيص Apache 2.0. [1][8]
- توزع Meta خمسة متغيرات أساسية: BF16 (59.6 غيغابايت)، وGGUF Q4_K (17.4 غيغابايت)، وNVFP4 (17.4 غيغابايت)، وINT4 المضغوط (16.0 غيغابايت)، وExecuTorch، مقترنة بمسودات DFlash-2 لفك الترميز التخميني. [2][3][4][5][8]
- مع تكميم ذاكرة KV بـ4 بت، تستهلك الأوزان مع سياق بمليون رمز نحو 21.8 جيبي بايت (NVFP4، تراجع 1.3%) أو 22.1 جيبي بايت (INT4، تراجع 2.0%)، دون احتساب نحو 2.5 إلى 3.5 جيبي بايت من المخازن المؤقتة للتشغيل. [1]
- عند مستوى الاستدلال xhigh، تُبلغ Meta عن نتيجة 74.1 في DeepSWE v1.1، و34.9 في Terminal-Bench 4.1-AA، و65.0 في AutomationBench-AA. [1]
- تشير منهجية التقييم لدى Meta إلى أن خطوط الأساس للنماذج التابعة لجهات خارجية استخدمت إعدادات مشتركة غير مضبوطة خصيصاً لكل مزود. [7]
- تحذر Meta في ملف GETTING_STARTED.md من أن دعم المحركات في المصدر لا يزال قيد الإضافة، ولا ينبغي توقع السرعات المثلى بعد. [8]

## الجدول الزمني

- 2026-12-04: استخدمت Meta نتائج مؤشر الذكاء Artificial Analysis الإصدار v5.0.2 في مخطط المقارنة الخاص بالإصدار. [7]
- 2026-12-18: أصدرت Meta أوزان Muse Glimmer 1.5 (BF16 وGGUF وNVFP4 وINT4 وExecuTorch) ومسودات DFlash-2 وmuse-inference بموجب ترخيص Apache 2.0. [1][2][8]

## المصادر

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. نُشر 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (تم التحقق 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). نُشر 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (تم التحقق 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). نُشر 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (تم التحقق 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). نُشر 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (تم التحقق 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). نُشر 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (تم التحقق 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. نُشر 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (تم التحقق 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (تم التحقق 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). نُشر 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (تم التحقق 2026-12-19; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Muse Glimmer 1.5 (ميوز غليمر 1.5)." الإصدار b365874c, 2026-12-19. https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/ar/wiki/muse-glimmer-1-5](https://mimirwiki.com/ar/wiki/muse-glimmer-1-5)
