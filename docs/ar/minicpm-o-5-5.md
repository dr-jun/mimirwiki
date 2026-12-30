---
title: "MiniCPM-o 5.5"
subtitle: "نموذج ذكاء اصطناعي مفتوح يسمع ويرى ويتحدث معًا"
canonical_url: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
language: ar
page_class: entity
revision_sha256: 5fcba2fd39e7493f79130d62bd630bdfc145c624fc02c819ebe1941fc906c762
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/ar/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/ar/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/ar/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  es: https://mimirwiki.com/es/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/ar/wiki/minicpm-o-5-5](https://mimirwiki.com/ar/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 هو نموذج ذكاء اصطناعي مفتوح يستمع ويتحدث في آن واحد، وقد أُطلقت أوزانه مجاناً بموجب رخصة Apache 2.0 في 29 ديسمبر 2026. يستجيب MiniCPM-o 5.5 فوراً عندما يقاطعه المستخدم أو يغيّر طلبه، كما يستدعي أدوات مثل البحث أثناء مواصلته التحدث. يضم النموذج 35 مليار معلمة (أرقام داخلية متعلَّمة) وينشّط نحو 3 مليارات منها في المرة الواحدة. ويذكر المطوّرون أن MiniCPM-o 5.5 قادر على العمل محلياً على جهاز iPad بشريحة M4. وتقتصر وسوم اللغات الرسمية له على الإنجليزية والصينية فقط.

MiniCPM-o 5.5 هو نموذج ذكاء اصطناعي مفتوح يعالج فيديو الكاميرا المباشر والصوت باستمرار أثناء التحدث واستخدام أدوات خارجية. طوّر باحثون في مجموعة THUNLP بجامعة تسينغهوا (Tsinghua University) وشركة الذكاء الاصطناعي الصينية ModelBest نموذج MiniCPM-o 5.5 بصفته إصداراً جديداً ضمن سلسلة MiniCPM-o. أتاحت ModelBest أولاً الوصول إلى واجهة برمجة التطبيقات (API) في 23 ديسمبر 2026، ثم أطلقت OpenBMB أوزان النموذج القابلة للتنزيل بموجب رخصة Apache License 2.0 في 29 ديسمبر 2026.

**يُعرف أيضاً بـ:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## حقائق أساسية

- **إطلاق واجهة برمجة التطبيقات (API):** 23 ديسمبر 2026 [1]
- **إطلاق أوزان النموذج:** 29 ديسمبر 2026 (Hugging Face وModelScope) [1]
- **الرخصة:** Apache License 2.0 (شيفرة برمجية وأوزان نموذج مجانية) [2]
- **حجم النموذج:** إجمالي 35 مليار معلمة، ونحو 3 مليارات نشطة في كل خطوة (35B-A3B MoE) [6]
- **وسوم اللغات الرسمية:** الإنجليزية والصينية فقط (بتاريخ 2026-12-30) [2]
- **صيغ الأوزان:** BF16 وGGUF وGPTQ وAWQ وINT4 [2]

## معلومات أساسية

- **المطوّر:** جامعة تسينغهوا THUNLP وModelBest (OpenBMB) [6]
- **تاريخ إطلاق واجهة API:** 2026-12-23 [1]
- **تاريخ إطلاق أوزان النموذج:** 2026-12-29 [1]
- **الرخصة:** Apache License 2.0 [2]
- **المعمارية:** مزيج الخبراء 35B-A3B (Mixture-of-Experts - MoE) [1]
- **إجمالي المعلمات:** 35 مليار [6]
- **المعلمات النشطة:** نحو 3 مليارات لكل خطوة استدلال [6]
- **نافذة السياق:** 256K رمز (بحسب تقرير Sina) [7]
- **وسوم اللغات الرسمية:** الإنجليزية، الصينية [2]
- **الصيغ المنشورة:** BF16، GGUF، GPTQ، AWQ، INT4 [2]
- **هدف الذاكرة على الجهاز:** 7.58 GiB بعد التحسين (انخفاضاً من 42.4 GiB، وفق أرقام المطوّر) [1]
- **تطبيق سطح المكتب المرافق:** CPM-o Desktop (Apache 2.0) [5]

## ما هو MiniCPM-o 5.5

MiniCPM-o 5.5 هو نموذج ذكاء اصطناعي مفتوح متعدد الوسائط يشاهد الفيديو المباشر ويستمع إلى الصوت ويتحدث ويستدعي أدوات خارجية في الوقت نفسه.[1][2] بنى مختبر معالجة اللغات الطبيعية بجامعة تسينغهوا (THUNLP) وشركة الذكاء الاصطناعي الصينية ModelBest هذا النموذج في إطار مشروع OpenBMB.[1][6] ويصف المطوّرون MiniCPM-o 5.5 بأنه ما يسمّونه أول نموذج وكيل شامل الوسائط (omni-modal agent model) في العالم يعمل بتخاطب مزدوج كامل أصلي (native full-duplex).[1][6]

قدّمت ModelBest نموذج MiniCPM-o 5.5 خلال فعالية TechDay الخاصة بها في 23 ديسمبر 2026، حيث أتاحت عرضاً تجريبياً عبر الإنترنت وواجهة برمجة تطبيقات (API) للمطوّرين.[1][6] وبعد ستة أيام، في 29 ديسمبر 2026، فتحت OpenBMB المصدر لأوزان النموذج القابلة للتنزيل والوثائق وأدلة النشر.[1] وكانت تقارير سابقة نشرتها Pandaily وSina في 24 ديسمبر قد غطّت إطلاق واجهة API قبل إتاحة الملفات القابلة للتنزيل للعموم.[6][7] ويلخّص الجدول أدناه المواصفات الأساسية المنشورة على صفحات OpenBMB في GitHub وHugging Face وفي التقارير الصحفية حتى 30 ديسمبر 2026.[1][2][6]

| البند | التفاصيل |
| --- | --- |
| إطلاق واجهة API | 23 ديسمبر 2026 |
| إطلاق أوزان النموذج | 29 ديسمبر 2026 |
| الرخصة | Apache 2.0 |
| الحجم | إجمالي 35 مليار معلمة، ونحو 3 مليارات نشطة في آن واحد |
| اللغات المدرجة | الإنجليزية، الصينية |
| صيغ الملفات | BF16، GGUF، GPTQ، AWQ، INT4 |

المعلمات (Parameters) هي الأرقام الداخلية المتعلَّمة التي يستخدمها نموذج الذكاء الاصطناعي لفهم المدخلات وتوليد الردود.[6] ويعتمد MiniCPM-o 5.5 تصميم مزيج الخبراء (Mixture-of-Experts - MoE) الذي يخزّن 35 مليار معلمة في المجمل بينما لا ينشّط سوى نحو 3 مليارات منها في كل خطوة.[6][7] وأفادت Sina بأن MiniCPM-o 5.5 يدعم نافذة سياق بسعة 256K رمز، وهي التي تحدد مقدار سجل المحادثة الذي يمكن للنموذج إبقاؤه نشطاً.[7]

## كيف يستمع MiniCPM-o 5.5 ويتحدث ويتصرف

يعتمد MiniCPM-o 5.5 التفاعل المزدوج الكامل (full-duplex interaction)، وهو نمط تواصل ثنائي الاتجاه يشبه المكالمة الهاتفية حيث يستطيع الطرفان التحدث والاستماع في الوقت نفسه.[1][2] وعادةً ما تنتظر الأنظمة الصوتية السابقة حتى يتوقف المستخدم عن الكلام قبل معالجة الرد.[2][7] أما MiniCPM-o 5.5 فيواصل قراءة إطارات الكاميرا المباشرة وصوت الميكروفون حتى أثناء تحدثه أو تشغيله لأدوات خارجية.[1][2]

توضح OpenBMB أن MiniCPM-o 5.5 يعمل على إطار عمل يُسمى OmniAgent-Flow.[1][2] ويستخدم OmniAgent-Flow تقنية الإرسال المتعدد بتقسيم الزمن (time-division multiplexing - TDM)، وهي تقنية جدولة تقسّم كل ثانية إلى فترات زمنية سريعة للفيديو والصوت والكلام والاستنتاج واستدعاء الأدوات.[1][2] ولأن جميع التدفقات تشترك في خط زمني واحد، يتكيّف النموذج فوراً عندما يقاطعه المستخدم أو يغيّر التعليمات.[1][2] وأشارت Pandaily إلى أن النموذج السابق MiniCPM-o 4.5 كان قادراً على المشاهدة والاستماع والتحدث في آن واحد، بينما يضيف MiniCPM-o 5.5 الاستنتاج المباشر واستخدام الأدوات في منتصف المحادثة.[6]

كما يمكن للمطوّرين تخصيص MiniCPM-o 5.5 عبر طبقة تُسمى DuFlex.[1][2] وتتيح DuFlex للمطوّرين ضبط ما يراقبه النموذج في بث الفيديو أو الشاشة، ومتى يلتزم الصمت، وما إذا كانت الردود ستظهر على هيئة كلام منطوق أو بطاقات مرئية.[2][6] وللمهام الأطول، أطلقت OpenBMB تطبيقاً مفتوح المصدر يُسمى CPM-o Desktop.[5] ويبقي CPM-o Desktop نموذج MiniCPM-o 5.5 متولياً المحادثة المباشرة في الواجهة بينما يرسل المهام الطويلة إلى الخلفية.[1][5] وعبر ناقل رسائل يُسمى AgentBus، ينسّق التطبيق أدوات البرمجة العاملة في الخلفية مثل Codex وClaude Code.[1][5]

## تشغيل MiniCPM-o 5.5 على جهاز محلي أو خادم

صمّمت OpenBMB نموذج MiniCPM-o 5.5 ليعمل على الأجهزة المحلية وعلى محركات الاستدلال في الخوادم على حد سواء.[1][2] التكميم (Quantization) هو أسلوب ضغط يخزّن أرقام النموذج بدقة أصغر بحيث يتسع في ذاكرة أقل ويعمل بسرعة أكبر.[2][3] وتذكر OpenBMB أن برمجية جدولة الخبراء الاستشرافية Lookahead Expert Scheduling 2.0 (LES 2.0) وتحسينات التكميم خفّضت استهلاك الذاكرة على الجهاز بنسبة 82 في المئة، من 42.4 GiB إلى 7.58 GiB.[1][2]

وتفيد OpenBMB بأن هذه التحسينات تخفّض زمن استجابة اتخاذ القرار عند المئين الخامس والتسعين (P95 decision latency)، أي الوقت اللازم لأبطأ 5 في المئة من قرارات الإطارات، من 2.28 ثانية إلى 0.88 ثانية.[1][2] وبناءً على هذه التغييرات، تذكر OpenBMB أن MiniCPM-o 5.5 يستطيع تشغيل تفاعل مزدوج كامل في الوقت الفعلي محلياً على جهاز iPad بشريحة M4.[1][2] وبالنسبة لحواسيب Mac المزوّدة بشرائح Apple Silicon، يشير مستودع CPM-o Desktop إلى إعداد محلي بنقرة واحدة لصيغة Q4_K_M يوصي بذاكرة موحّدة سعتها 32 GB ونحو 23 GiB للتنزيل.[5] ويعرض مستودع GGUF على Hugging Face ملفات مضغوطة مثل 21.2 GB لصيغة Q4_K_M بدقة 4-bit و36.9 GB لصيغة Q8_0 بدقة 8-bit.[3] أما ملف F16 غير المضغوط بدقة 16-bit فيبلغ حجمه 69.4 GB.[3]

وللمطوّرين الذين يشغّلون خوادم محلية أو سحابية، تدرج OpenBMB دعماً لكل من vLLM وvLLM-Omni وSGLang-Omni وllama.cpp وllama.cpp-omni وHugging Face Transformers.[1][2] وفي صفحة النماذج المدعومة الرسمية في vLLM، يظهر openbmb/MiniCPM-o-5_5 ضمن معمارية MiniCPMO مع ملاحظة تفيد بدعم المخرجات النصية.[4] كما تقول OpenBMB إن النموذج عمل على رقائق Huawei Ascend وIntel وAMD وMetaX وHoumo AI وCalculet منذ يوم الإطلاق، مع دعم مزيد من الرقائق عبر FlagOS.[1]

## نتائج اختبارات MiniCPM-o 5.5 التي أعلنها المطوّرون

نشرت OpenBMB نتائج الاختبارات المعيارية لنموذج MiniCPM-o 5.5 على صفحاتها في GitHub وHugging Face.[1][2] وقد قاس المطوّرون جميع النتائج الواردة في الجدول أدناه وأعلنوها مباشرة، وتصف OpenBMB هذه النتائج بأنها الأفضل في فئتها (state-of-the-art) بين النماذج شاملة الوسائط التي يقل حجمها عن 100 مليار معلمة.[1][2]

| الاختبار | MiniCPM-o 5.5 | نموذج المقارنة |
| --- | --- | --- |
| Omni-StreamingEval | 76.6 | Doubao-Seed-Realtime-1.0 61.5 |
| FDB v1.5 | 86.4 | GPT-Live-1 80.1 |
| FDB v3 | 60.0 | Gemini 4 Live 59.0 |

وقد اختلفت النتائج التي عُرضت في وقت سابق خلال فعالية TechDay لشركة ModelBest في 23 ديسمبر اختلافاً طفيفاً في اختبارين معياريين.[6][7] إذ أوردت Pandaily وSina أرقام عرض TechDay بواقع 75.1 في Omni-StreamingEval و88.3 في FDB v1.5، إلى جانب 60 في المئة في FDB v3.[6][7] كما نقلت Pandaily نتائج أعلنها المطوّرون بلغت 37 في OmniLiveAct، وهو اختبار ModelBest الخاص لاستخدام الأدوات أثناء البث المباشر، و87.7 في اختبار الوكيل الصوتي tau-Voice.[6]

وأوردت Sina أرقام تقييم إضافية من ModelBest تقارن MiniCPM-o 5.5 بنموذج الرؤية واللغة MiniCPM-V 4.7 35B-A3B.[7] وفي اختبارات المطوّرين تلك، حقق MiniCPM-o 5.5 متوسطاً بلغ 70.8 في فهم الرؤية و79.4 في المهام اللغوية.[7] وقدّمت ModelBest هذه النتائج دليلاً على أن إضافة الصوت المباشر حافظت على القدرات الأساسية في النصوص والصور.[7]

## ترخيص MiniCPM-o 5.5 وتنزيلاته ودعم اللغات

توزّع OpenBMB الشيفرة البرمجية وأوزان النموذج لـ MiniCPM-o 5.5 بموجب رخصة Apache License 2.0.[1][2] وتحدد رخصة البرمجيات الشروط القانونية لاستخدام الشيفرة أو ملفات النموذج، وتسمح رخصة Apache 2.0 بالاستخدام الشخصي والبحثي والتجاري مجاناً مع نسبة العمل إلى مصدره.[1][2] كما يُنشر تطبيق CPM-o Desktop المرافق من OpenBMB بموجب رخصة Apache License 2.0.[5]

يمكن للمستخدمين تنزيل ملفات MiniCPM-o 5.5 من Hugging Face وModelScope، في حين تتوفر الوثائق وشيفرة الإعداد على GitHub.[1][2] وتوفّر OpenBMB خمس صيغ للأوزان على Hugging Face وModelScope: صيغة BF16 للدقة الكاملة، بالإضافة إلى نسخ مكمّمة بصيغ GGUF وGPTQ وAWQ وINT4.[2][3] كما تنشر OpenBMB نموذج مسودة اختيارياً يُسمى DSpark بصيغة BF16 لتسريع فك ترميز النصوص والرؤية، مع الإشارة إلى أن DSpark لا يدعم نمط التخاطب المزدوج الكامل.[2]

وفي بطاقة النموذج الرسمية على Hugging Face الخاصة بـ openbmb/MiniCPM-o-5_5، لا تتضمن البيانات الوصفية المدرجة للغات سوى الإنجليزية والصينية.[2] ولا تظهر اللغة الكورية في وسوم اللغات الرسمية للنموذج.[2] وبصورة منفصلة، تأتي واجهة المستخدم لتطبيق CPM-o Desktop مزوّدة بست لغات مدمجة للقوائم: الصينية المبسّطة والإنجليزية والفرنسية والروسية واليابانية والكورية.[5]

## الأسئلة الشائعة

### ما هو MiniCPM-o 5.5؟

MiniCPM-o 5.5 هو نموذج ذكاء اصطناعي مفتوح من مجموعة THUNLP بجامعة تسينغهوا وشركة ModelBest يشاهد ويستمع ويتحدث ويستدعي الأدوات في الوقت نفسه. يعتمد معمارية مزيج الخبراء (Mixture-of-Experts) بسعة 35 مليار معلمة، وينشّط منها نحو 3 مليارات معلمة في كل خطوة. [1][6]

### هل استخدام MiniCPM-o 5.5 مجاني؟

إن أوزان نموذج MiniCPM-o 5.5 وشيفرته البرمجية متاحة للتنزيل والاستخدام مجاناً بموجب رخصة Apache License 2.0، التي تشمل الاستخدامين الشخصي والتجاري. وقد فتحت OpenBMB المصدر لملفات النموذج في 29 ديسمبر 2026، عقب إطلاق ModelBest لواجهة API في 23 ديسمبر. [1][2]

### من أين يمكنني تنزيل MiniCPM-o 5.5؟

يمكنك تنزيل أوزان نموذج MiniCPM-o 5.5 من Hugging Face عبر openbmb/MiniCPM-o-5_5 وopenbmb/MiniCPM-o-5_5-gguf، أو من ModelScope. وتُنشر الشيفرة المصدرية وأدلة الإعداد وروابط API في مستودع OpenBMB/MiniCPM-o على GitHub، بينما يُستضاف تطبيق سطح المكتب في OpenBMB/CPM-o-Desktop. [1][2][3][5]

### هل يمكن تشغيل MiniCPM-o 5.5 على جهاز iPad أو حاسوب محمول؟

تذكر OpenBMB أن MiniCPM-o 5.5 يعمل محلياً في الوقت الفعلي على جهاز iPad بشريحة M4 باستخدام LES 2.0 والتكميم اللذين خفّضا استهلاك الذاكرة إلى 7.58 GiB. وبالنسبة لحواسيب Mac المزوّدة بشرائح Apple Silicon، يوصي مستودع CPM-o Desktop بذاكرة موحّدة سعتها 32 GB لإعداده المحلي بصيغة Q4_K_M. [1][2][5]

### كيف يقارَن MiniCPM-o 5.5 بنموذجي GPT-Live-1 وGemini 4 Live؟

في اختبارات المطوّرين التي نشرتها OpenBMB، سجّل MiniCPM-o 5.5 نتيجة 86.4 في اختبار FDB v1.5 مقابل 80.1 لنموذج GPT-Live-1. وفي اختبارات OpenBMB نفسها، سجّل MiniCPM-o 5.5 نتيجة 60.0 في FDB v3 مقابل 59.0 لنموذج Gemini 4 Live، و76.6 في Omni-StreamingEval مقابل 61.5 لنموذج Doubao-Seed-Realtime-1.0. [1][2]

### هل يدعم MiniCPM-o 5.5 اللغة الكورية؟

تدرج بطاقة النموذج الرسمية لـ MiniCPM-o 5.5 على Hugging Face اللغتين الإنجليزية والصينية فقط ضمن وسوم اللغات، من دون إدراج الكورية. أما تطبيق سطح المكتب المرافق المنفصل CPM-o Desktop فيتضمن الكورية ضمن لغات واجهته الست المدمجة. [2][5]

## جمل قابلة للاقتباس

- أطلقت ModelBest واجهة API لنموذج MiniCPM-o 5.5 في 23 ديسمبر 2026، وفتحت OpenBMB المصدر لأوزان النموذج القابلة للتنزيل في 29 ديسمبر 2026. [1][6]
- طُوّر MiniCPM-o 5.5 على يد مجموعة THUNLP بجامعة تسينغهوا وشركة ModelBest، وصدر بموجب رخصة Apache License 2.0. [1][2][6]
- يستخدم MiniCPM-o 5.5 معمارية مزيج الخبراء 35B-A3B بإجمالي 35 مليار معلمة ونحو 3 مليارات معلمة نشطة أثناء الاستدلال. [1][6]
- تذكر OpenBMB أن تحسينات التشغيل على الجهاز باستخدام LES 2.0 تخفّض استهلاك ذاكرة MiniCPM-o 5.5 من 42.4 GiB إلى 7.58 GiB وزمن استجابة القرار عند P95 من 2.28 ثانية إلى 0.88 ثانية، مما يتيح التشغيل المحلي على جهاز iPad بشريحة M4. [1][2]
- في الاختبارات المعيارية الذاتية التي أعلنها المطوّرون على GitHub وHugging Face، سجّل MiniCPM-o 5.5 نتيجة 76.6 في Omni-StreamingEval و86.4 في FDB v1.5 و60.0 في FDB v3. [1][2]
- تنشر OpenBMB أوزان MiniCPM-o 5.5 بصيغ BF16 وGGUF وGPTQ وAWQ وINT4 على منصتي Hugging Face وModelScope. [2][3]
- تدرج صفحة النماذج المدعومة الرسمية في vLLM النموذج openbmb/MiniCPM-o-5_5 ضمن معمارية MiniCPMO مع دعم المخرجات النصية. [4]
- تدرج بطاقة النموذج على Hugging Face الخاصة بـ openbmb/MiniCPM-o-5_5 اللغتين الإنجليزية والصينية فقط ضمن بياناتها الوصفية الرسمية للغات. [2]

## الجدول الزمني

- 2026-12-23: تكشف ModelBest النقاب عن MiniCPM-o 5.5 خلال فعالية TechDay الخاصة بها وتتيح الوصول إلى واجهة API والعرض التجريبي عبر الإنترنت. [1][6][7]
- 2026-12-24: تنشر كل من Pandaily وSina تغطية لإطلاق MiniCPM-o 5.5 في فعالية TechDay ونتائج الاختبارات المعيارية التي أعلنها المطوّرون. [6][7]
- 2026-12-29: تفتح OpenBMB المصدر لأوزان نموذج MiniCPM-o 5.5 بموجب رخصة Apache License 2.0 على منصتي Hugging Face وModelScope. [1][2][5]
- 2026-12-30: يضيف CPM-o Desktop إعداداً محلياً بنقرة واحدة لصيغة Q4_K_M لحواسيب Mac المزوّدة بشرائح Apple Silicon وميزة LivePilot للتحكم بحواسيب macOS. [5]

## المصادر

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (تم التحقق 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (تم التحقق 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (تم التحقق 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (تم التحقق 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (تم التحقق 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. نُشر 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (تم التحقق 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. نُشر 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (تم التحقق 2026-12-30; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "MiniCPM-o 5.5." الإصدار 5fcba2fd, 2026-12-30. https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/ar/wiki/minicpm-o-5-5](https://mimirwiki.com/ar/wiki/minicpm-o-5-5)
