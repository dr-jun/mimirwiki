---
title: "INTELLECT-4"
subtitle: "نموذج لغوي عودي مرخص بموجب رخصة MIT بسعة 284 مليار معلمة (13 مليار نشطة) من تطوير Prime Intellect"
canonical_url: https://mimirwiki.com/ar/wiki/intellect-4
language: ar
page_class: entity
revision_sha256: 489c93ca1a36880d30506a8ce27dabe2f4b279532bb3cacec0f2148f6d73901a
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/intellect-4.md
  txt: https://mimirwiki.com/ar/wiki/intellect-4.txt
  json: https://mimirwiki.com/ar/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/ar/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  es: https://mimirwiki.com/es/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/ar/wiki/intellect-4](https://mimirwiki.com/ar/wiki/intellect-4)

# INTELLECT-4

> نموذج INTELLECT-4 هو نموذج نصي فقط يعتمد بنية مزيج الخبراء (MoE) بسعة 284 مليار معلمة (13 مليار نشطة) ومرخص بموجب رخصة MIT، أطلقته شركة Prime Intellect في 18 ديسمبر 2026 للمهام الوكيلية طويلة الأمد، بنافذة سياق تبلغ مليون رمز، وأوزان بدقة MXFP8، وثلاثة مستويات لجهد الاستدلال (low وhigh وmax). وفي جدول المقارنة المكون من 14 معياراً الذي نشرته Prime Intellect باستخدام أطر تشغيل مختلفة لكل نموذج، حقق INTELLECT-4 متوسطاً إجمالياً قدره 54.3% متصدراً 7 صفوف (بما في ذلك تعادل واحد)، لكنه سجل متوسط 43.2% في البرمجة، متأخراً عن Inkling 2 Small (45.8%) وGLM-5.3 Flash (45.0%).

نموذج INTELLECT-4 (يُكتب أيضاً PrimeIntellect/INTELLECT-4) هو نموذج لغوي عودي (RLM) يعتمد بنية مزيج الخبراء (MoE) بإجمالي 284 مليار معلمة، منها 13 مليار معلمة نشطة لكل رمز (token)، وبنافذة سياق تمتد إلى مليون رمز، أطلقته شركة Prime Intellect في 18 ديسمبر 2026 بموجب رخصة MIT. خضع النموذج للتدريب اللاحق انطلاقاً من النموذج الأساسي DeepSeek-V4-Flash-Base على منظومة Model Factory التابعة لشركة Prime Intellect، وهو نموذج نصي فقط، يُوزَّع أساساً بدقة MXFP8، وصُمِّم بالتكامل مع إطار التشغيل Prime Agent لكتابة شيفرات Python وتنفيذها في نواة مستمرة، واستدعاء الأدوات برمجياً، وضغط سياقه الذاتي، وتفويض المهام الفرعية إلى وكلاء فرعيين. قُدِّم تقريره التقني المصاحب (arXiv:2612.35428) في 21 ديسمبر 2026، ونُقِّح إلى الإصدار الثاني (v2) في 22 ديسمبر 2026.

**يُعرف أيضاً بـ:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## حقائق أساسية

- **تواريخ الإصدار والتقرير:** أُطلق النموذج في 2026-12-18؛ التقرير arXiv:2612.35428 الإصدار v1 في 2026-12-21، والإصدار v2 في 2026-12-22 [3]
- **البنية والحجم:** مزيج خبراء (MoE) بإجمالي 284 مليار معلمة و13 مليار نشطة؛ سياق بمليون رمز؛ نصي فقط؛ دقة MXFP8 [2]
- **النموذج الأساسي والترخيص:** DeepSeek-V4-Flash-Base؛ رخصة MIT [2]
- **تشغيل التعلم المعزز (RL):** 1,130 خطوة على مدار 9.5 أيام باستخدام 456 وحدة معالجة رسوميات B200 (أكثر من 5 ملايين مسار تنفيذي) [1]
- **المتوسط الإجمالي ومتوسط البرمجة:** 54.3% إجمالاً (تصدر 7 من 14 صفاً، مع تعادل واحد)؛ 43.2% في البرمجة (نتائج معلنة ذاتياً، بأطر تشغيل متباينة) (بتاريخ 2026-12-18) [1]

## معلومات أساسية

- **المطور:** Prime Intellect [1]
- **تاريخ إصدار النموذج:** 2026-12-18 [1]
- **التقرير التقني:** arXiv:2612.35428 (الإصدار v1 في 2026-12-21، والإصدار v2 في 2026-12-22؛ 53 صفحة) [3]
- **البنية المعمارية:** مزيج الخبراء (Mixture-of-Experts - DeepSeek-V4-Flash) [2]
- **المعلمات:** 284 مليار إجمالاً / 13 مليار نشطة لكل رمز [2]
- **النموذج الأساسي:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **نافذة السياق / النمط:** مليون رمز / نص فقط [2]
- **الدقة / الأوزان:** MXFP8 (يتوفر أيضاً رابط لمستودع BF16 منفصل) [2]
- **مستويات جهد الاستدلال:** low، وhigh، وmax (الافتراضي: max) [2]
- **الترخيص:** MIT [2]
- **الخدمة عبر (vLLM):** متوقع في الإصدار vLLM 0.37.0 (يتطلب بناءً ليلياً nightly build قبل ذلك) (بتاريخ 2026-12-25) [2]

## نظرة عامة على INTELLECT-4 وتواريخه ومواصفاته التقنية

أطلقت شركة Prime Intellect نموذج INTELLECT-4 في 18 ديسمبر 2026 عبر مدونتها ومنصة Hugging Face (`PrimeIntellect/INTELLECT-4`)، ثم نشرت تقريره التقني المكون من 53 صفحة بعنوان `INTELLECT-4: Technical Report` (`arXiv:2612.35428`) حيث قُدِّم الإصدار الأول في 21 ديسمبر 2026 ونُقِّح الإصدار الثاني في 22 ديسمبر 2026.[1][2][3] خضع النموذج للتدريب اللاحق انطلاقاً من `deepseek-ai/DeepSeek-V4-Flash-Base`، وهي نقطة تحقق أساسية نُشرت لأول مرة على Hugging Face في 22 أبريل 2026، وهو مستقل عن إصدارات عائلة DeepSeek الأخرى مثل DeepSeek-V4-Flash-0731 (نموذج المقارنة الذي يشترك في نقطة التحقق الأساسية نفسها).[2][8]

وفقاً لبطاقة النموذج الرسمية، يستخدم INTELLECT-4 بنية مزيج الخبراء (Mixture-of-Experts) بإجمالي 284 مليار معلمة و13 مليار معلمة نشطة لكل رمز، ويدعم نافذة سياق بسعة مليون رمز، ويقبل المدخلات النصية فقط، ويُطرح بموجب رخصة MIT.[2] تُنشر الأوزان بدقة MXFP8، مع مستودع منفصل بدقة BF16 (`PrimeIntellect/INTELLECT-4-BF16`) مرتبط من بطاقة النموذج، كما يدعم النموذج ثلاثة أوضاع لجهد الاستدلال: `low` و`high` و`max` (الوضع الافتراضي هو `max`).[2] يستغني INTELLECT-4 عن قالب محادثة Jinja، ويتطلب بدلاً من ذلك مكتبة `renderers` المخصصة من Prime Intellect لبناء المطالبات وتحليل استدعاءات الأدوات ومسارات الاستدلال.[2]

## وصفة التدريب وتصميم النموذج اللغوي العودي

دُرِّب INTELLECT-4 أصلياً بصفته نموذجاً لغوياً عودياً (RLM) مُصمَّماً بالتكامل مع إطار التشغيل Prime Agent.[1][2] وبدلاً من الاعتماد حصرياً على حلقات التبادل النصي الصرف، يعمل النموذج داخل نواة Python REPL مستمرة حيث يتعامل مع السياق بوصفه متغيرات، ويستدعي الأدوات برمجياً من داخل الشيفرة، ويضغط سياقه الذاتي للاستمرار إلى ما بعد نافذة السياق الاسمية، ويولِّد وكلاء فرعيين للمهام الفرعية.[1][2][6]

تفيد Prime Intellect بتشغيل خط أنابيب التدريب اللاحق الكامل على منصتها Model Factory، جامعاً بين توليد البيانات، والضبط الدقيق المُشرَف عليه (SFT)، والتعلم المعزز غير المتزامن (RL)، والتقييم.[1] أنتجت منظومة Data Factory نحو 5.2 مليون تسلسل للضبط الدقيق المُشرَف عليه وقرابة 21,400 مهمة تعلم معزز شملت هندسة البرمجيات، والعمل على الطرفية (terminal)، والأعمال المعرفية المؤسسية، والعلوم.[1] استمر التعلم المعزز غير المتزامن لمدة 1,130 خطوة على مدار 9.5 أيام باستخدام 456 وحدة معالجة رسوميات NVIDIA B200، مولِّداً أكثر من 5 ملايين مسار تنفيذي (rollouts) مع وجود أكثر من 20,000 مسار قيد التنفيذ المتزامن وأكثر من 60,000 آلة افتراضية مصغرة (microVMs) معزولة في Prime Sandboxes نشطة في وقت الذروة، إذ يمكن أن يستغرق المسار الفردي ما يصل إلى 48 ساعة.[1][3] دُرِّبت مستويات جهد الاستدلال الثلاثة جميعها في دورة تعلم معزز واحدة؛ وخلال التعلم المعزز على معيار DeepSWE، ارتفع أداء الجهد `max` من 38.0% إلى 56.6% (متوسط آخر خمس نقاط تحقق)، بينما أنهى الجهد `low` التدريب متجاوزاً النتيجة الأولية للجهد `max` مع استهلاك رموز أقل بنسبة 33%.[1]

## نتائج المعايير القياسية ومحاذير التقييم

جميع أرقام المعايير القياسية أدناه هي الأرقام المنشورة من قبل شركة Prime Intellect نفسها في تدوينة الإطلاق بتاريخ 18 ديسمبر 2026، وبطاقة النموذج، والتقرير التقني عبر 14 حزمة اختبار وكيلية.[1][2][3] لم تُثبِّت المقارنة أطر تشغيل الوكلاء بين النماذج: إذ قيَّمت Prime Intellect نموذج INTELLECT-4 داخل إطار Prime Agent، ونموذج GLM-5.3 Flash داخل Claude Code، ونموذج DeepSeek-V4-Flash-0731 داخل DeepSeek Harness، ونموذجي Inkling 2 وBeam 1.0 داخل Pi، مع تسجيل القيمة الأعلى في كل خلية بين النتيجة المنشورة سابقاً وتقييم Prime Intellect الخاص.[1][2]

| المعيار القياسي | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (نص فقط) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

إجمالاً، تفيد Prime Intellect بمتوسط غير مرجح يبلغ 54.3% لنموذج INTELLECT-4، متقدماً على Inkling 2 Small (54.0%)، وGLM-5.3 Flash (49.3%)، وDeepSeek-V4-Flash-0731 (48.0%)، وBeam 1.0 (45.3%)، وInkling 2 Mini (40.9%)، حيث تصدر INTELLECT-4 في 7 من أصل 14 صفاً (ستة منها بانفراد تام وتعادل واحد مع Inkling 2 Small في PI-OfficeQA v2 عند 76.3) وتفوق على DeepSeek-V4-Flash-0731 المشترك معه في النموذج الأساسي نفسه في 13 من أصل 14 حزمة اختبار.[1][2][3] غير أنه في التفصيل الفئوي ذاته، سجل INTELLECT-4 متوسطاً في البرمجة قدره 43.2%، متأخراً عن كل من Inkling 2 Small (45.8%) وGLM-5.3 Flash (45.0%)، في حين تصدر فئة الأعمال المعرفية بنسبة 62.0% مقابل 59.8% لنموذج Inkling 2 Small.[1] وتشير بطاقة النموذج إلى أن PI-AutomationBench وPI-OfficeQA v2 هما نسختان مدققتان خاصتان بشركة Prime Intellect مع مواصفات مهام مصححة، وأنه في اختبار GDP.pdf يقرأ النموذج النصي فقط النصوص المستخرجة بواسطة أداة LiteParse.[2] وقد خلصت مراجعة مستقلة أجراها P.K. Sharma في 19 ديسمبر 2026 إلى أن الفارق الإجمالي غير المقرب أمام Inkling 2 Small يبلغ 0.35 نقطة (ما يعني أن تغيراً بمقدار 4.9 نقطة في أي صف منفرد كفيل بعكس الصدارة)، كما أفادت بأن منصتي Artificial Analysis وVals Index لم تكونا قد أدرجتا INTELLECT-4 في ذلك الوقت.[7]

## المنظومة مفتوحة المصدر ومتطلبات الخدمة عبر vLLM

إلى جانب الأوزان، تدرج Prime Intellect خمسة مستودعات مفتوحة المصدر مرتبطة بنموذج INTELLECT-4، وهي: `prime-rl`، و`verifiers`، و`prime-agent`، و`nano-rlm`، و`renderers`.[2] يوفر مستودع `prime-rl` (برخصة Apache 2.0) بنية تحتية للتعلم المعزز غير المتزامن والضبط الدقيق المُشرَف عليه تدعم FSDP2، وvLLM، وتوازي الخبراء والسياق، والتدريب بدقات FP8/MXFP8/NVFP4، بالإضافة إلى وصفة `intellect-4`.[4] وتدير مكتبة `verifiers` بيئات التعلم المعزز والتقييمات المرتبطة بمنصة Environments Hub التابعة لشركة Prime Intellect وبمستودع `prime-rl`.[5] أما `prime-agent` (برخصة MIT) فينفذ إطار نواة Python REPL المستمرة مع وكلاء فرعيين عبر `rlm.spawn(...)`، واستمرارية مدعومة بخدمة خلفية (daemon)، وتحديثات مستمرة لحالة الإطار عبر `/refine`، ووضعَي `/goal` و`/autonomous`؛ وتحذر وثائقه من أن عمليات العامل (worker) والنواة لا تمثل صندوق رمل أمنياً (security sandbox) لأن أوامر Python والصدفة (shell) التي يولدها النموذج تُنفَّذ بصلاحيات المستخدم.[6]

للاستضافة الذاتية، تحدد بطاقة النموذج تشغيل الخدمة عبر vLLM باستخدام الخيارات `--tokenizer-mode intellect4`، و`--reasoning-parser intellect4`، و`--tool-call-parser intellect4`، و`--enable-auto-tool-choice`، إلى جانب مثال يستخدم `--tensor-parallel-size 4` و`--kv-cache-dtype fp8`.[2] يتوفر الدعم حالياً في الفرع الرئيسي `main` لمشروع vLLM ومن المتوقع طرحه في الإصدار `0.37.0` من vLLM؛ وإلى حين صدور ذلك الإصدار، يتعين على المستخدمين تثبيت بناء ليلي (nightly build) من vLLM.[2] وتوصي Prime Intellect بمعاملات معاينة تشمل درجة حرارة (temperature) بقيمة `1.0` وtop-p بقيمة `0.95`.[2] كما يتاح الوصول إلى INTELLECT-4 عبر منصتي Prime Inference وOpenRouter وفقاً لتدوينة الإطلاق.[1]

## تفاصيل غير مؤكدة ونطاق التغطية

حتى 25 ديسمبر 2026، لم تتأكد في المصادر المستشهد بها أي عمليات إعادة إنتاج مستقلة من أطراف ثالثة لنتائج المعايير الأربعة عشر الخاصة بنموذج INTELLECT-4، أو نتائج تقييم اللغة الكورية، أو الميزانيات الحاسوبية الكاملة للضبط الدقيق المُشرَف عليه (SFT) والتكاليف المالية للتدريب بالدولار.[1][2][3][7] وتشير بطاقة النموذج الرسمية إلى أن القائمة الكاملة للغات المدعومة لم تُحسم بعدُ خارج نطاق اللغة الإنجليزية، كما لم تطرح Prime Intellect تسلسلات الضبط الدقيق المُشرَف عليه البالغة 5.2 مليون تسلسل أو مهام التعلم المعزز البالغ عددها قرابة 21,400 مهمة التي ولدتها منظومة Data Factory.[1][2] ولا يُحسم جدول الإصدار العام ما إذا كانت جميع النماذج المنافسة ستحقق نتائج مختلفة داخل إطار Prime Agent، أو كيف سيكون أداء INTELLECT-4 مقارنةً بمنافسيه في ظل إطار تشغيل قياسي موحد عبر حزم الاختبار الأربع عشرة كافة.[1][2][3]

## الأسئلة الشائعة

### ما هو نموذج INTELLECT-4 ومتى أُطلق؟

نموذج INTELLECT-4 هو نموذج لغوي عودي مرخص بموجب رخصة MIT بسعة 284 مليار معلمة (13 مليار نشطة)، أطلقته شركة Prime Intellect في 18 ديسمبر 2026. قُدِّم تقريره التقني المصاحب (arXiv:2612.35428) في 21 ديسمبر 2026 ونُقِّح إلى الإصدار الثاني (v2) في 22 ديسمبر 2026. [1][2][3]

### ما هو عدد معلمات INTELLECT-4 ونافذة سياقه ونموذجه الأساسي؟

يمتلك INTELLECT-4 إجمالي 284 مليار معلمة مع 13 مليار معلمة نشطة لكل رمز ضمن بنية مزيج الخبراء (Mixture-of-Experts)، ونافذة سياق بسعة مليون رمز، ومدخلات نصية فقط، وأوزاناً بدقة MXFP8 (إضافة إلى مستودع BF16 مرتبط)، وثلاثة أوضاع لجهد الاستدلال (low وhigh وmax). وقد خضع للتدريب اللاحق انطلاقاً من النموذج الأساسي deepseek-ai/DeepSeek-V4-Flash-Base. [2][8]

### هل يتفوق INTELLECT-4 على Inkling 2 Small وGLM-5.3 Flash؟

في جدول المقارنة المكون من 14 معياراً الذي نشرته Prime Intellect (باستخدام أطر تشغيل مختلفة لكل نموذج)، يحتل INTELLECT-4 المرتبة الأولى إجمالاً بمتوسط 54.3% مقابل Inkling 2 Small (54.0%) وGLM-5.3 Flash (49.3%)، متصدراً 7 من أصل 14 صفاً بما في ذلك تعادل واحد. ومع ذلك، يسجل INTELLECT-4 في معايير البرمجة متوسط 43.2%، متأخراً عن كل من Inkling 2 Small (45.8%) وGLM-5.3 Flash (45.0%)، كما لم تتأكد بعدُ عمليات إعادة إنتاج مستقلة لهذه النتائج. [1][2][7]

### كيف يمكن تشغيل INTELLECT-4 محلياً باستخدام vLLM؟

تتطلب الاستضافة الذاتية لنموذج INTELLECT-4 استخدام محرك vLLM مع خيارات intellect4 لوضع المُجزِّئ اللغوي (tokenizer) ومحلل الاستدلال ومحلل استدعاء الأدوات، ومن المتوقع توفر الدعم في الإصدار vLLM 0.37.0 (ما يستلزم تثبيت بناء ليلي nightly build من vLLM قبل ذلك). وتعتمد بطاقة النموذج توازي الموترات الرباعي (4-way tensor parallelism)، وذاكرة تخزين مؤقت KV بدقة FP8، مع إعدادات معاينة موصى بها عند درجة حرارة 1.0 وtop-p بقيمة 0.95. [2]

### ما الأدوات مفتوحة المصدر التي أطلقتها Prime Intellect مع INTELLECT-4؟

تقرن Prime Intellect أوزان النموذج المرخصة بموجب رخصة MIT بكل من prime-rl (إطار عمل للتعلم المعزز غير المتزامن والضبط الدقيق برخصة Apache 2.0)، وverifiers (مكتبة بيئات التعلم المعزز)، وprime-agent (إطار تشغيل النماذج اللغوية العودية برخصة MIT)، وnano-rlm، وrenderers. أما مجموعة بيانات التدريب نفسها فلم تُدرج ضمن المواد المطروحة. [1][2][4][5][6]

### كيف دُرِّب نموذج INTELLECT-4؟

خضع INTELLECT-4 لضبط دقيق مُشرَف عليه على 5.2 مليون تسلسل من Data Factory، أعقبه تعلم معزز غير متزامن لمدة 1,130 خطوة على مدار 9.5 أيام باستخدام 456 وحدة معالجة رسوميات B200. وعالجت دورة التعلم المعزز قرابة 21,400 مهمة وولَّدت أكثر من 5 ملايين مسار تنفيذي عبر ما يزيد على 60,000 آلة افتراضية مصغرة (microVMs) معزولة. [1][3]

## جمل قابلة للاقتباس

- أطلقت شركة Prime Intellect نموذج INTELLECT-4 في 18 ديسمبر 2026 بموجب رخصة MIT، وقدمت التقرير التقني arXiv:2612.35428 في 21 ديسمبر 2026 (ونُقِّح الإصدار الثاني v2 في 22 ديسمبر 2026). [1][2][3]
- نموذج INTELLECT-4 هو نموذج نصي فقط يعتمد بنية مزيج الخبراء بإجمالي 284 مليار معلمة و13 مليار معلمة نشطة، ونافذة سياق بمليون رمز، وأوزان بدقة MXFP8، وإعدادات لجهد الاستدلال تشمل low وhigh وmax، وقد خضع للتدريب اللاحق انطلاقاً من DeepSeek-V4-Flash-Base. [2][8]
- استمر التعلم المعزز غير المتزامن لنموذج INTELLECT-4 لمدة 1,130 خطوة على مدار 9.5 أيام على 456 وحدة معالجة رسوميات NVIDIA B200 مع أكثر من 5 ملايين مسار تنفيذي. [1][3]
- في المقارنة الذاتية التي نشرتها Prime Intellect عبر 14 معياراً باستخدام أطر تشغيل مختلفة لكل نموذج، حقق INTELLECT-4 متوسطاً إجمالياً قدره 54.3% (متصدراً 7 من أصل 14 صفاً بما في ذلك تعادل واحد عند 76.3 في معيار PI-OfficeQA v2) و62.0% في الأعمال المعرفية. [1][2][3]
- في التفصيل المعياري ذاته الصادر عن Prime Intellect، سجل INTELLECT-4 متوسط 43.2% في معايير البرمجة، متأخراً عن Inkling 2 Small (45.8%) وGLM-5.3 Flash (45.0%). [1]
- تتطلب الاستضافة الذاتية لنموذج INTELLECT-4 عبر vLLM استخدام خيارات intellect4 لوضع المُجزِّئ اللغوي ومحلل الاستدلال ومحلل استدعاء الأدوات؛ ومن المتوقع توفر الدعم في الإصدار vLLM 0.37.0، مع اشتراط استخدام بناء ليلي قبل صدور ذلك الإصدار. [2]

## الجدول الزمني

- 2026-04-22: نشر نقطة التحقق الأساسية DeepSeek-V4-Flash-Base على منصة Hugging Face من قبل deepseek-ai. [8]
- 2026-12-18: إطلاق Prime Intellect أوزان نموذج INTELLECT-4 (برخصة MIT) بالتزامن مع تدوينة الإعلان الرسمي. [1][2]
- 2026-12-21: تقديم Prime Intellect التقرير التقني INTELLECT-4: Technical Report (arXiv:2612.35428 v1). [3]
- 2026-12-22: تنقيح التقرير التقني INTELLECT-4: Technical Report إلى الإصدار الثاني (arXiv:2612.35428v2). [3]

## المصادر

1. INTELLECT-4. Prime Intellect. نُشر 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (تم التحقق 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). نُشر 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (تم التحقق 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. نُشر 2026-12-21. https://arxiv.org/abs/2612.35428 (تم التحقق 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (تم التحقق 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (تم التحقق 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (تم التحقق 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. نُشر 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (تم التحقق 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). نُشر 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (تم التحقق 2026-12-25; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "INTELLECT-4." الإصدار 489c93ca, 2026-12-25. https://mimirwiki.com/ar/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/ar/wiki/intellect-4](https://mimirwiki.com/ar/wiki/intellect-4)
