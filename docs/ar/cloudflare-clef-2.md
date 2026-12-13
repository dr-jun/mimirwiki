---
title: "Clef 2 (Cloudflare)"
subtitle: "نموذج اتخاذ القرار متعدد الوسائط مفتوح الأوزان من الجيل الثاني لدى Cloudflare على Workers AI"
canonical_url: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
language: ar
page_class: entity
revision_sha256: 588c1cd420eb501c7ee34530d46505365d838b6ee4c61edb30376e0fd3802fb1
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/ar/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/ar/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/ar/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/ar/wiki/cloudflare-clef-2](https://mimirwiki.com/ar/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> أطلقت Cloudflare نموذج Clef 2 في 11 ديسمبر 2026 بالاعتماد على بنية Qwen4 القائمة على مزيج الخبراء (MoE) مع أوزان مفتوحة بموجب ترخيص Apache 2.0 على Hugging Face. ويستخدم النموذج واجهة برمجة تطبيقات System One نفسها وتسعيرة 0.24 دولار لكل مليون رمز إدخال (دون أي رسوم على رموز الإخراج) المعتمدة في الجيل الأول من Clef، مع توسيع الإدخال متعدد الوسائط من 4 إلى ما يصل إلى 32 صورة لكل طلب ضمن نافذة سياق تبلغ 65,536 رمزا، ويستهدف مهام التصنيف والتوجيه واستدعاء الأدوات والاستدلال المنظم.

يعد Clef 2 (@cf/cloudflare/clef-2) نموذج اتخاذ القرار متعدد الوسائط مفتوح الأوزان من الجيل الثاني لشركة Cloudflare، وقد أُطلق في 11 ديسمبر 2026 على منصة Workers AI لتقييم النصوص وبيانات JSON وما يصل إلى 32 صورة في الطلب الواحد وإرجاع احتمالات محددة النوع عبر خيارات معرفة مسبقا في تمريرة واحدة.

**يُعرف أيضاً بـ:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## حقائق أساسية

- **المطور:** Cloudflare [1]
- **تاريخ الإصدار:** 11 ديسمبر 2026 [1]
- **معرف النموذج في Workers AI:** @cf/cloudflare/clef-2 [2]
- **البنية والترخيص:** Qwen4 MoE؛ أوزان مفتوحة بترخيص Apache 2.0 [1]
- **تسعيرة Workers AI:** 0.24 دولار / مليون رمز إدخال (0 دولار للإخراج) (بتاريخ 2026-12-13) [2]

## معلومات أساسية

- **المطور:** Cloudflare [1]
- **معرف النموذج:** @cf/cloudflare/clef-2 [2]
- **البنية الأساسية:** Qwen4 بمزيج الخبراء (MoE) [1]
- **الترخيص:** Apache 2.0 [3]
- **نافذة السياق:** 65,536 رمزا [2]
- **حد الصور:** حتى 32 صورة لكل طلب [1]

## بنية النموذج والإطلاق

قدمت Cloudflare نموذج Clef 2 (`@cf/cloudflare/clef-2`) في 11 ديسمبر 2026، بعد إطلاقها في 1 أكتوبر 2026 لنموذجي اتخاذ القرار من الجيل الأول Clef وClef-flash.[1][4] وعلى خلاف نماذج المحادثة المفتوحة التي تولد نصوصا حرة، يستقبل نموذج اتخاذ القرار حالة (نصا أو JSON أو صورا) مع مخطط لأسئلة محددة النوع ويعيد توزيعات الاحتمال لجميع الخيارات المسموح بها في تمريرة واحدة.[2][5]

ينتقل Clef 2 إلى بنية Qwen4 القائمة على مزيج الخبراء (`qwen4_moe`) ويُنشر بأوزان مفتوحة على Hugging Face (`Cloudflare/clef-2`) بموجب ترخيص Apache 2.0، إلى جانب توفره مستضافا على Cloudflare Workers AI (مع عدم الاحتفاظ بالبيانات) وعبر التوجيه من جهات خارجية من خلال OpenRouter.[1][2][3][7]

## المدخلات متعددة الوسائط وحدود الواجهة والفوترة

يستخدم Clef 2 واجهة برمجة تطبيقات نماذج القرار System One نفسها المستخدمة في الجيل الأول من Clef ويدعم نافذة سياق تبلغ 65,536 رمزا.[1][2][5] وترتفع قدرته متعددة الوسائط من 4 صور في Clef الأول إلى ما يصل إلى 32 صورة لكل طلب عند تقييم مجموعة مشتركة من الصور الفوتوغرافية أو صفحات المستندات أو لقطات الشاشة، بينما تنصح مذكرة الإطلاق من Cloudflare بحد أقصى قدره 12 صورة عند الحاجة إلى إجابات منفصلة لكل صورة.[1][2] وتدعم واجهة نماذج القرار ما يصل إلى 64 سؤالا في الطلب الواحد.[5]

على منصة Workers AI، يُسعّر Clef 2 بمبلغ 0.24 دولار لكل مليون رمز إدخال دون أي رسوم على رموز الإخراج.[1][2][6] وتُعدل أبعاد الصور إلى مضاعفات 32 بكسلا (بمقياس يتراوح تقريبا بين 65,000 بكسل و1 ميجابكسل) وتُحتسب كرقاع بحجم 32x32 بكسلا مضافا إليها 3 رموز حدودية، بحد أقصى 1,024 رمزا لكل صورة.[2]

## اختبارات المورد القياسية وادعاءات السرعة

في سجل تغييرات الإطلاق بتاريخ 11 ديسمبر 2026، أفادت Cloudflare بأن Clef 2 يستجيب عادة خلال نحو 100 مللي ثانية ويعمل بسرعة تصل إلى 2.7 ضعف مقارنة بالجيل الأول من Clef على المدخلات الطويلة.[1] وفي قائمة الاختبارات القياسية التي أعلنتها Cloudflare، سجل Clef 2 تحسنا مقارنة بالجيل الأول في مهام التصنيف والاستدلال واستدعاء الأدوات، بما في ذلك 99.4 في BFCL case exact، و96.7 في دقة When2Call (ارتفاعا من 72.5)، و99.8 في دقة PhishNChips (ارتفاعا من 79.4)، و91.0 في دقة MMLU-Pro (ارتفاعا من 66.0)، و94.9 في دقة MuSR (ارتفاعا من 83.8).[1]

كما قارنت Cloudflare نموذج Clef 2 بنماذج اتخاذ قرار منافسة مثل Jev 1.14 وPerplexity Decider v1.3 وLiquid d1.3-ultra وBaseten Bison 1 وOpenAI GPT-6 Luna (Decisions) وMicrosoft-Decision-1.1 وGoogle Gemini Decision 1 في تقييمات مختارة.[1]

## نطاق التحقق المستقل

تستند جميع أرقام زمن الاستجابة (الاستجابة النموذجية البالغة نحو 100 مللي ثانية والتسريع حتى 2.7 ضعف في المدخلات الطويلة) ونتائج الاختبارات القياسية المنشورة عند الإطلاق إلى حزمة التقييم الخاصة بشركة Cloudflare.[1] وحتى 13 ديسمبر 2026، لم يتم تأكيد اختبارات قياسية مستقلة من جهات خارجية عبر أحمال عمل إنتاجية وأعداد صور متغيرة وأحمال حركة مرور فعلية، وتعتمد الدقة وزمن الاستجابة في الواقع العملي على تصميم المهمة وحجم الطلب.[1][2]

## الأسئلة الشائعة

### ما هو نموذج Cloudflare Clef 2؟

Clef 2 (@cf/cloudflare/clef-2) هو نموذج اتخاذ القرار متعدد الوسائط مفتوح الأوزان من الجيل الثاني لدى Cloudflare على Workers AI، ويقرأ النصوص وJSON وما يصل إلى 32 صورة ويعيد احتمالات الخيارات للأسئلة محددة النوع في تمريرة واحدة. [1][2]

### ما البنية والترخيص اللذان يستخدمهما Clef 2؟

يعتمد Clef 2 على بنية Qwen4 بمزيج الخبراء (MoE)، وتنشر أوزانه على Hugging Face بموجب ترخيص Apache 2.0. [1][3]

### ما تكلفة Clef 2 على Cloudflare Workers AI؟

اعتبارا من 13 ديسمبر 2026، تسعر Workers AI نموذج Clef 2 بمبلغ 0.24 دولار لكل مليون رمز إدخال دون رسوم على رموز الإخراج؛ وتُحوّل الصور المدخلة إلى رموز إدخال بحد أقصى 1,024 رمزا لكل صورة. [2][6]

### كم عدد الصور التي يمكن لنموذج Clef 2 معالجتها في طلب واحد؟

يقبل Clef 2 ما يصل إلى 32 صورة في الطلب الواحد (مقارنة بـ 4 صور في الجيل الأول من Clef)، مع توجيه مذكرة الإطلاق من Cloudflare إلى حد أقصى يبلغ 12 صورة لكل طلب عند الحاجة إلى إجابات منفصلة لكل صورة. [1][2]

## جمل قابلة للاقتباس

- أطلقت Cloudflare نموذج Clef 2 (@cf/cloudflare/clef-2) في 11 ديسمبر 2026 على Workers AI بأوزان مفتوحة بموجب ترخيص Apache 2.0 على Hugging Face استنادا إلى بنية Qwen4 بمزيج الخبراء. [1][2][3]
- يدعم Clef 2 نافذة سياق تبلغ 65,536 رمزا وما يصل إلى 32 صورة لكل طلب (مع الإشارة إلى 12 صورة للإجابات المنفصلة لكل صورة)، بينما تعالج واجهة برمجة تطبيقات نماذج القرار ما يصل إلى 64 سؤالا لكل طلب. [1][2][5]
- تحتسب Workers AI تكلفة Clef 2 بمعدل 0.24 دولار لكل مليون رمز إدخال مع عدم فرض رسوم على رموز الإخراج، وتضع حدا أقصى قدره 1,024 رمز إدخال لكل صورة محولة إلى رموز. [1][2][6]
- تشير اختبارات الإطلاق القياسية من Cloudflare إلى زمن استجابة نموذجي يبلغ نحو 100 مللي ثانية ومكاسب كبيرة في الدقة مقارنة بالجيل الأول من Clef في مهام تشمل When2Call وPhishNChips وMMLU-Pro وMuSR. [1]

## الجدول الزمني

- 2026-10-01: أطلقت Cloudflare نموذجي اتخاذ القرار مفتوحي الأوزان من الجيل الأول، Clef وClef-flash، على Workers AI. [4]
- 2026-12-08: أنشأت Cloudflare مستودع النموذج مفتوح الأوزان Cloudflare/clef-2 على Hugging Face بموجب ترخيص Apache 2.0. [3]
- 2026-12-11: أطلقت Cloudflare نموذج Clef 2 (@cf/cloudflare/clef-2) على Workers AI ببنية Qwen4 MoE ودعم 32 صورة وإدراجه على OpenRouter. [1][2][7]

## المصادر

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. نُشر 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (تم التحقق 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (تم التحقق 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). نُشر 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (تم التحقق 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. نُشر 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (تم التحقق 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. نُشر 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (تم التحقق 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. نُشر 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (تم التحقق 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. نُشر 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (تم التحقق 2026-12-13; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Clef 2 (Cloudflare)." الإصدار 588c1cd4, 2026-12-13. https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/ar/wiki/cloudflare-clef-2](https://mimirwiki.com/ar/wiki/cloudflare-clef-2)
