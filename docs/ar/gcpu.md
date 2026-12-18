---
title: "GCPU"
subtitle: "نظام تشغيل مفتوح المصدر يُنفّذ جدولة وكلاء الذكاء الاصطناعي وأنظمة الملفات الافتراضية والأدوات داخل ذاكرة VRAM لوحدات معالجة الرسوميات من NVIDIA"
canonical_url: https://mimirwiki.com/ar/wiki/gcpu
language: ar
page_class: entity
revision_sha256: a288302e3619b376e07f4540463060a8a22f384dbef6fded10a473df1a8379d3
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/gcpu.md
  txt: https://mimirwiki.com/ar/wiki/gcpu.txt
  json: https://mimirwiki.com/ar/wiki/gcpu.json
  jsonld: https://mimirwiki.com/ar/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  ru: https://mimirwiki.com/ru/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/ar/wiki/gcpu](https://mimirwiki.com/ar/wiki/gcpu)

# GCPU

> حظيت GCPU بتغطية واسعة في وسائل الإعلام التقنية في منتصف ديسمبر 2026، إذ تحتفظ بمساحات عمل الوكلاء وأدواتهم في VRAM لتجنب الانتقالات المتكررة إلى وحدة المعالجة المركزية للمضيف. وتذكر معايير الأداء على A100 أن زمن الاستجابة الأولى (TTFT) بلغ 80 ms عند 16 مستخدمًا (مقابل 193 ms في vLLM)، وأن تنفيذ 1,000 دورة متتالية لأدوات استغرق 0.72 s مقابل 94.0 s. وتشير التحليلات المستقلة إلى أن ادعاء «أسرع بـ130 مرة» يقارن بيئة VRAM معزولة دائمة بإطلاق بيئة Linux bwrap جديدة لكل دورة، وأن الفارق يتقلص إلى نحو 3.5 مرات في مهام Python، وأن وحدات A100 لا توفر تشفيرًا للذاكرة على مستوى العتاد. ولم تُؤكَّد بعد موقع المطورين ولا مكاسب السرعة العامة.

GCPU بيئة تشغيل تجريبية مفتوحة المصدر بترخيص Apache 2.0 من شركة Generated Computers، صُممت لتشغيل نموذج ذكاء اصطناعي ومجدول وكلاء ونظام ملفات افتراضي وأدوات مطورين (bash وgit وpython3 وsqlite3) داخل مخطط CUDA واحد دائم على وحدة معالجة رسومات من NVIDIA، مع تجميد عملية الإقلاع في وحدة المعالجة المركزية (CPU) بعد بدء التشغيل.

**يُعرف أيضاً بـ:** Generated Computers GCPU, نظام تشغيل وكلاء GPU لـ GCPU

## حقائق أساسية

- **المشروع / الترخيص:** Generated Computers / Apache 2.0 (Python وCUDA وC++) [1]
- **الآلية الأساسية:** مخطط CUDA دائم يحتوي على النموذج والمجدول ونظام الملفات الافتراضي في VRAM والأدوات (bash/git/python3/sqlite3) [1]
- **العتاد المختبَر:** NVIDIA A100-SXM4-80GB (CUDA 12.8؛ عملية إقلاع وحدة المعالجة المركزية موقوفة عبر SIGSTOP) [2]
- **معايير A100 المعلنة:** 80 ms مقابل 193 ms لزمن الاستجابة الأولى (16 مستخدمًا)؛ و0.72 s مقابل 94.0 s (1,000 دورة أدوات) [1]
- **تحذير أمني:** يستطيع جذر النظام المضيف (host root) قراءة مساحات عمل A100؛ ولم تُختبر أوضاع MIG وCC على مستوى العتاد [3]

## معلومات أساسية

- **الاسم:** GCPU [1]
- **المطوّر:** Generated Computers [1]
- **الترخيص:** Apache 2.0 [1]
- **اللغات الأساسية:** Python وCUDA وC++ [6]
- **المنصة المستهدفة:** وحدات معالجة الرسوميات من NVIDIA (اختُبرت أساسًا على A100-SXM4-80GB) [1]
- **الحمل الإضافي للذاكرة:** نحو 160 MiB لكل وكيل (بالإضافة إلى أوزان النموذج) [2]

## البنية المقيمة في وحدة معالجة الرسوميات وحلقة التنفيذ

تستدعي حزم وكلاء الذكاء الاصطناعي التقليدية النموذج على وحدة معالجة الرسوميات، ثم تعود النتائج عبر ذاكرة المضيف إلى وحدة المعالجة المركزية لتشغيل أوامر الصدفة أو فحص الملفات أو تنفيذ الاختبارات، قبل نقل المخرجات مجددًا إلى وحدة معالجة الرسوميات.[1][4] تنقل GCPU المجدول وذاكرة كل وكيل ونظام الملفات الافتراضي في VRAM (sbx_vfs.h)، إضافةً إلى نسخ مقيمة في وحدة معالجة الرسوميات من bash وgit وpython3 وsqlite3، وذلك داخل مخطط CUDA واحد دائم على وحدة معالجة رسومات من NVIDIA.[1][2][6] وبعد تشغيل النظام وتحميل أوزان النموذج (المبني على سير عمل vLLM 0.32، ويتطلب نحو 160 MiB لكل وكيل افتراضيًا)، يُوقَف إجراء الإقلاع على المضيف مؤقتًا عبر SIGSTOP، بينما تنفذ وحدة معالجة الرسوميات جدولة الوكلاء وفك الترميز ودورات الأدوات داخليًا.[1][2]

## المعايير المعلنة مقابل السياق المستقل

على وحدة NVIDIA A100-SXM4-80GB، تُبلغ ملفات README الخاصة بـ GCPU عن زمن استجابة أول رمز (TTFT) قدره 80 ms عند 16 مستخدمًا متزامنًا مقابل 193 ms لـ vLLM، وعن استئناف متعدد الدورات في 37.5 ms مقابل 58.0 ms، واستهلاك 0.00 نواة من وحدة المعالجة المركزية مع معالجة 2,471 رمزًا في الثانية أثناء الخدمة، وعن 0.72 s مقابل 94.0 s لتنفيذ 1,000 دورة أدوات متتالية (أي أسرع بنحو 130 مرة).[1] وقد أوضحت التحليلات المستقلة التي نشرتها Tokenstrom وTechMeasured في 16 و17 ديسمبر 2026 أن عنوان «أسرع بـ130 مرة» يقيس تكلفة بدء تشغيل البيئة المعزولة: إذ تعيد GCPU استخدام بيئة VRAM معزولة مفتوحة أصلًا، بينما يطلق خط الأساس بيئة Linux bwrap جديدة مع كل أمر.[5][6] وأشارت Tokenstrom إلى أنه في أحمال Python الأثقل تقلص التفوق إلى 3.5 مرات على 8 أنوية من وحدة المعالجة المركزية، وأن فك الترميز الخالص بقي ضمن نحو 1% من vLLM، وأن اختبارًا على H100 لنموذج Qwen4-35B-A3B أظهر أن GCPU أبطأ بنسبة 14.9% من vLLM عند حجم دفعة 1، وأسرع بنسبة 27.1% عند حجم دفعة 64.[5]

## حدود العزل وقيود العتاد

تشير وثائق الأمان الخاصة بـ GCPU إلى أنه، رغم أن فحوصات البرمجيات تعزل مساحات عمل الوكلاء معجميًا داخل نظام الملفات الافتراضي في VRAM، وتستخدم سجنًا للمضيف عبر bwrap/seccomp عند تفعيل التنفيذ الخارجي، فإن وحدات NVIDIA A100 لا تدعم وضع الحوسبة السرية (Confidential Computing, CC) على مستوى العتاد، وقد اختُبرت مع تعطيل MIG.[3] ونتيجة لذلك، يستطيع جذر النظام على الجهاز المضيف قراءة مساحة عمل كل وكيل حتى في وضع التشفير البرمجي.[3][5][6] ويتطلب تشغيل وحدات GPU غير A100 تجاوز إعدادات ARCH، ولم تُختبر وحدات GPU الاستهلاكية رسميًا، كما أن استدعاء الأدوات المعتمد على معرّفات الرموز (token-id) في GCPU مرتبط بتنسيقات مُرمِّزات Qwen3.5 وQwen4 لتفعيل الوضع الكامل للوكيل داخل وحدة المعالجة الرسومية.[2][5]

## تفاصيل غير مؤكدة عن المؤسسة وقابلية التعميم

حتى 18 ديسمبر 2026، لم تُؤكَّد بعد الجغرافيا والبنية المؤسسية لشركة Generated Computers، ولا الأداء على نطاق واسع في أحمال البرمجة العامة وأحمال المؤسسات خارج السكربتات المضبوطة، ولا العزل المفروض على مستوى العتاد باستخدام NVIDIA MIG أو Confidential Computing.[3][5][6]

## الأسئلة الشائعة

### ما الذي تفعله GCPU بشكل مختلف عن إعدادات وكلاء الذكاء الاصطناعي المعتادة؟

تضع GCPU النموذج والمجدول ونظام الملفات الافتراضي ونسخًا من bash وgit وpython3 وsqlite3 داخل مخطط CUDA دائم في VRAM لوحدة NVIDIA، وتُجمّد عملية الإقلاع في وحدة المعالجة المركزية بعد بدء التشغيل لتجنب الانتقالات إلى المضيف أثناء دورات الأدوات. [1][2]

### ما الذي يقيسه معيار «أسرع بـ130 مرة» الخاص بـ GCPU فعلًا؟

توضح عمليات التدقيق المستقلة أنه يقارن 1,000 دورة أدوات متتالية تعيد استخدام بيئة VRAM معزولة مفتوحة (0.72 s) بإطلاق بيئة Linux bwrap جديدة في كل دورة (94.0 s). وعلى مهام Python الحقيقية ينخفض التفوق إلى نحو 3.5 مرات على 8 أنوية من وحدة المعالجة المركزية. [1][5][6]

### ما وحدات GPU والنماذج التي اختُبرت رسميًا مع GCPU؟

وحدة NVIDIA A100-SXM4-80GB هي البطاقة الرئيسية المختبرة بالكامل (لم تُختبر وحدات GPU الاستهلاكية رسميًا). ويعتمد وضع الأدوات الكامل داخل وحدة المعالجة الرسومية على تنسيقات مُرمِّز Qwen3.5 وQwen4 واستدعاء الأدوات، بينما تعمل النماذج الأخرى في وضع واجهة الدردشة البرمجية فقط. [1][2][5]

### هل GCPU معزولة على مستوى العتاد عن جهاز مضيف مُخترق؟

لا. تنص وثائق الأمان الخاصة بـ GCPU على أن جذر النظام المضيف يستطيع قراءة مساحة عمل كل وكيل على وحدات A100 المختبرة، لأنها تفتقر إلى Confidential Computing على مستوى العتاد، وأن أوضاع MIG وCC على مستوى العتاد لم تُختبر بعد. [3][5][6]

## جمل قابلة للاقتباس

- GCPU مشروع مفتوح المصدر بترخيص Apache 2.0 من شركة Generated Computers، يُشغّل فك ترميز النموذج والجدولة ونظام ملفات افتراضي في VRAM وأدوات bash وgit وpython3 وsqlite3 داخل مخطط CUDA دائم على وحدة معالجة رسومات من NVIDIA. [1][2][6]
- على وحدة A100-SXM4-80GB، تُبلغ GCPU عن زمن TTFT قدره 80 ms مقابل 193 ms عند 16 مستخدمًا، وعن 0.72 s مقابل 94.0 s لتنفيذ 1,000 دورة أدوات متتالية. [1][4]
- أوضحت التحليلات المستقلة أن رقم 130 مرة يعكس إعادة استخدام البيئة المعزولة الدائمة مقابل إطلاق bwrap جديد، وأن الفارق يتقلص إلى نحو 3.5 مرات في مهام Python، وأن نتائج Qwen4-35B-A3B على H100 تتخلف عن vLLM بنسبة 14.9% عند حجم دفعة 1، وتتفوق عليه بنسبة 27.1% عند حجم دفعة 64. [5][6]
- تشير وثائق الأمان الخاصة بـ GCPU إلى أن MIG وConfidential Computing على مستوى العتاد لم تُختبرا بعد، وأن جذر النظام المضيف يستطيع قراءة مساحات عمل الوكلاء على وحدات A100. [3][5][6]

## الجدول الزمني

- 2026-12-14: تسلّط مقالة تقنية الضوء على بنية GCPU المقيمة في وحدة معالجة الرسوميات لدورات الأدوات الخاصة بوكلاء البرمجة. [7]
- 2026-12-16: تنشر Tom's Hardware وTokenstrom تغطيات وتدقيقات للمعايير تفحص ادعاء GCPU بـ«أسرع 130 مرة» في البيئات المعزولة. [4][5]
- 2026-12-18: تراجع TechMeasured منهجية قياس GCPU على A100 وحدود أمان جذر النظام المضيف. [6]

## المصادر

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (تم التحقق 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (تم التحقق 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (تم التحقق 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. نُشر 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (تم التحقق 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. نُشر 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (تم التحقق 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. نُشر 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (تم التحقق 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. نُشر 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (تم التحقق 2026-12-18; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "GCPU." الإصدار a288302e, 2026-12-18. https://mimirwiki.com/ar/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/ar/wiki/gcpu](https://mimirwiki.com/ar/wiki/gcpu)
