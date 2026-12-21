---
title: "Perplexity Guardian 1 Decider (نموذج اتخاذ القرار)"
subtitle: "نموذج قرار للأمن السيبراني يقيّم سجلات الأنظمة وجلسات وكلاء الذكاء الاصطناعي بحثاً عن انتهاكات السياسات"
canonical_url: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
language: ar
page_class: entity
revision_sha256: ce0bf4294fabd4e59eab0eb4dabcc6229efc071d90302a6537b144129fedfec8
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  ru: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider (نموذج اتخاذ القرار)

> أُطلق في منتصف ديسمبر 2026 (سجل تغييرات API في 15 ديسمبر، وتغطية الإعلان العام في 16 ديسمبر)، ويفحص Guardian 1 Decider السجلات وجلسات الوكلاء ونشاط نقاط النهاية ورسائل التصيّد ومخاطر حقن الأوامر (prompt injection) عبر نافذة سياق بحجم 262,144 رمزاً. تبلغ تكلفته 0.02 دولار لكل مليون رمز إدخال مع إخراج مجاني، ويعمل عبر POST /v1/decisions أو عبر Batch API غير المتزامنة. تُظهر تقييمات ذاتية التقرير درجة AUPRC قدرها 0.9229 على مجموعة داخلية من 5,463 حالة، ومتوسط AUPRC قدره 0.8136 عبر 48 معياراً خارجياً، دون تسمية أي مختبِر خارجي سابق للإصدار.

Perplexity Guardian 1 Decider (معرّف النموذج: guardian-1-decider) هو نموذج قرار للأمن السيبراني يُقدَّم عبر Decisions API الخاصة بـ Perplexity. فبدلاً من توليد النصوص، يقيّم السجلات أو جلسات وكلاء الذكاء الاصطناعي أو المحتوى غير الموثوق مقابل أسئلة سياسات مكتوبة بلغة بسيطة، ويعيد احتمالات معايَرة.

**يُعرف أيضاً بـ:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## حقائق أساسية

- **معرّف النموذج والاسم المستعار:** guardian-1-decider / guardian-decider-latest [1]
- **تواريخ إطلاق الواجهة:** 15 ديسمبر 2026 (سجل التغييرات)؛ 16 ديسمبر (التغطية الصحفية) (بتاريخ 2026-12-16) [2]
- **التسعير:** 0.02 دولار لكل مليون رمز إدخال (الإخراج مجاني) [1]
- **نافذة السياق:** 262,144 رمزاً (256 ألفاً) [1]
- **تقييم مبني على SecDetect:** درجة AUPRC قدرها 0.9229 (5,463 حالة، ذاتية التقرير) [8]

## معلومات أساسية

- **الاسم:** Guardian 1 Decider [1]
- **المطوّر:** Perplexity AI [1]
- **معرّف النموذج:** guardian-1-decider [1]
- **الاسم المستعار المتجدد:** guardian-decider-latest [1]
- **نقطة النهاية:** POST /v1/decisions (الواجهة المباشرة وBatch API) [1]
- **نافذة السياق:** 262,144 رمزاً (الحالة + سؤال واحد) [1]
- **أنواع الأسئلة:** noul وchoice (≤255 خياراً) وscore (≤10 مستويات)؛ لا يدعم locate [1]
- **السعر:** 0.02 دولار لكل مليون رمز إدخال؛ الإخراج مجاني [1]

## نظرة عامة على Perplexity Guardian 1 Decider وإطلاقه

Perplexity Guardian 1 Decider هو أول نموذج في عائلة Perplexity Guardian للأمن السيبراني، ويعمل عبر Decisions API الخاصة بـ Perplexity (`POST /v1/decisions`).[1][8] يدرج سجل تغييرات واجهة Perplexity البرمجية دعم `guardian-1-decider` ابتداءً من 15 ديسمبر 2026، بينما تفيد VentureBeat وTMC Insight بأن Perplexity أعلنت النموذج للعموم في 16 ديسمبر 2026.[2][7][8] وعلى عكس نماذج الدردشة التوليدية، يعيد نموذج القرار درجات رقمية مُصنَّفة بدلاً من النص، ما يتيح لخطوط البرمجيات مقارنة الاحتمالات بعتبات ثابتة.[1][3]

تغطي حالات الاستخدام الموثّقة الأساسية خمس مهام لفحص الأمان: التحقق من حقن الأوامر في صفحات الويب أو مخرجات الأدوات، ومراجعة جلسات وكلاء الذكاء الاصطناعي مقابل بيانات السياسات، وتدقيق سجلات السحابة والهوية، ومتابعة شجرة العمليات وأوامر الصدفة على نقاط النهاية، وفحص رسائل التصيّد الواردة.[1] وتنصح Perplexity الفرق التي تنشر بوابات تعتمد على العتبات بتثبيت `guardian-1-decider` بدلاً من الاسم المستعار المتجدد `guardian-decider-latest`، لأن توزيعات الاحتمالات قد تتغير بين الإصدارات.[1] وأشارت VentureBeat إلى أنه من بين ستة إصدارات لأمن الذكاء الاصطناعي راجعتها في أواخر 2026، كان Guardian الوحيد المتاح عبر واجهة برمجية للخدمة الذاتية.[7]

## واجهة Perplexity Guardian 1 Decider البرمجية والتسعير والنشر

يقبل Guardian 1 Decider السلاسل النصية وكائنات JSON والمصفوفات كقيمة `state`، بما في ذلك الصور، بنافذة سياق تبلغ **262,144 رمزاً (256 ألفاً)** تغطي الحالة وسؤالاً واحداً؛ وتفشل الطلبات التي تتجاوز هذا الحد برمز HTTP 400.[1] وتدعم صيغ الأسئلة `noul` (احتمال نعم/لا من 0 إلى 1) و`choice` (حتى 255 خياراً) و`score` (حتى 10 مستويات مرتبة).[1][3] ولا يدعم أسئلة `locate` لاستخراج النطاقات، ويعيد عند طلبها رمز HTTP 400 مع الرسالة `"Locate is not enabled for this model"`.[1][2] وتقبل الاستدعاءات المباشرة `mode: "web_grounding"`، وتنطبق أنماط البدء السريع المعتادة لواجهة Decision API.[1][4]

تبلغ التسعيرة المستضافة **0.02 دولار لكل مليون رمز إدخال** مع إخراج مجاني وبلا رسوم لكل طلب، وهي مطابقة لـ `pplx-decider-v1.3`.[1][8] أما المهام غير المتزامنة، مثل استيعاب السجلات القديمة أو مراجعات الجلسات الليلية، فتقبل Batch API ملفات JSONL تحتوي حتى 50,000 طلب `/v1/decisions` (بحد 768,000 بايت لكل سطر دون الصور المضمنة)، وتستهدف الإنجاز خلال 24 ساعة، مع عدم دعم `mode` في الوضع الدفعي، وحد معدل موثّق قدره 10 طلبات في الثانية.[1][2][5] في المقابل، تعمل أداة Perplexity المحلية **Decider for Mac** في شريط القوائم بالنموذج العام ذي 4 مليارات معامل `pplx-decider-flash-v1.2` على `http://127.0.0.1:8080/v1/decisions`، وليس على Guardian 1 Decider (ومن المقرر إيقاف `pplx-decider-flash-v1.2` على الواجهة المستضافة في 28 ديسمبر 2026).[2][6]

## معايير الأداء واقتصاديات الفرز لـ Perplexity Guardian 1 Decider

في تقييم ذاتي التقرير أجرته Perplexity على 5,463 حالة تحتوي 2,342 انتهاكاً للسياسات، حقق Guardian 1 Decider درجة **0.9229 AUPRC** (المساحة تحت منحنى الدقة والاستدعاء)، متقدماً على `pplx-decider-v1.3` (0.8736) وJev 1.14 (0.8164).[8] وصفت مدونة Perplexity المجموعة الكاملة المكونة من 5,463 حالة بأنها SecDetect، لكن متحدثاً باسم الشركة أخبر VentureBeat بأنها تجمع 4,463 حالة داخلية من SecDetect مع 1,000 حالة من BrowseSafe++.[7] وعند تثبيت معدل الإنذارات الكاذبة عند 1%، رصد Guardian 806 من أصل 2,342 انتهاكاً (34.4%)، وعند معدل 5% رصد 1,759 انتهاكاً (75.1%).[7][8] وعبر 48 معياراً خارجياً للأمان أجرتها Perplexity، كانت النتائج أقرب بكثير: بلغ متوسط Guardian **0.8136 AUPRC**، مقابل 0.8120 لـ Claude Haiku 5.5 و0.8063 لـ Decider v1.3.[7][8]

نشرت Perplexity أيضاً توقعات تكلفة فرز داخلية لمدة 30 يوماً، استناداً إلى نحو 11 مليار رمز إدخال عبر ما يقارب 460,000 طلب غير متصل نُفّذت بين 10 نوفمبر و3 ديسمبر 2026: **136 دولاراً** لـ Decider Flash v1.3، و**272 دولاراً** لـ Guardian 1 Decider وDecider v1.3، و**572 دولاراً** لـ Jev 1.14، و**1,362 دولاراً** لـ Claude Haiku 5.5، و**27,235 دولاراً** لـ Claude Sonnet 5.5 (دون احتساب المراجعة البشرية وتكاليف التحقيق اللاحقة).[8] وذكرت Perplexity أن فرز أكثر من 250,000 جلسة وكيل سيكلف نحو 217 دولاراً، وأن فرزها الداخلي وضع علامة على 14,513 استدعاءً أدى إلى 225 تحديثاً مدمجاً لقواعد الكشف، ما خفّض حجم التنبيهات في أكثر قواعدها ضجيجاً بنسبة 90%.[8]

## القيود والبنود غير المؤكدة لـ Perplexity Guardian 1 Decider

أبرز مراجعون مستقلون فجوات في الشفافية المتعلقة بالاختبار وحوكمة النشر. فقد ذكرت VentureBeat أنه رغم قول متحدث باسم Perplexity إن مستشارين خارجيين وشركاء ومتعاونين اختبروا Guardian قبل الإطلاق، لم تسمِّ Perplexity أي مختبِر خارجي سابق للإصدار، ولا يوجد موعد معلن لنشر معيار SecDetect الداخلي.[7] كما حذّرت TMC Insight من أن انخفاض سعر الاستدلال لا يأخذ في الحسبان تكاليف فرز المحللين، ونصحت قادة الأمن بمراجعة طريقة معالجة السجلات الحساسة، مثل الرموز المميزة وكلمات المرور والبيانات الشخصية، قبل إرسال سجلات الإنتاج إلى واجهة برمجية مستضافة.[8]

حتى 21 ديسمبر 2026، لم تكشف الوثائق والمصادر الإخبارية التي جرت مراجعتها هنا عن بنية النموذج الأساسي، ولا عن عدد معاملاته، ولا عن تركيبة بيانات تدريبه، ولا عن أي إعادة إنتاج مستقلة من طرف ثالث لدرجات Perplexity المعيارية.[1][7][8]

## الأسئلة الشائعة

### ما هو Perplexity Guardian 1 Decider؟

هو نموذج قرار للأمن السيبراني يُقدَّم عبر Decisions API الخاصة بـ Perplexity (POST /v1/decisions)، ويقيّم السجلات أو جلسات وكلاء الذكاء الاصطناعي أو المحتوى غير الموثوق مقابل أسئلة بلغة بسيطة من نوع نعم/لا أو الاختيار أو التقييم، ويعيد احتمالات بدلاً من نص مُولَّد. [1][3]

### كم تبلغ تكلفة Guardian 1 Decider وما حد السياق فيه؟

تبلغ تكلفته 0.02 دولار لكل مليون رمز إدخال مع إخراج مجاني وبلا رسوم لكل طلب. ونافذة السياق لديه 262,144 رمزاً (256 ألفاً) تغطي مدخلات الحالة مع سؤال واحد. [1]

### هل يدعم Guardian 1 Decider أسئلة locate، أو يعمل في Decider for Mac؟

لا في الحالتين. يعيد Guardian 1 Decider رمز HTTP 400 لأسئلة locate لاستخراج النطاقات، ويشغّل Decider for Mac النموذج المنفصل pplx-decider-flash-v1.2 محلياً، وليس Guardian 1 Decider. [1][6]

### كيف كان أداء Guardian 1 Decider في المعايير؟

في تقييمات أجرتها Perplexity بنفسها، حقق 0.9229 AUPRC على مجموعة من 5,463 حالة (4,463 حالة من SecDetect إضافة إلى 1,000 حالة من BrowseSafe++ وفقاً لمتحدث باسم الشركة نقلته VentureBeat)، ومتوسط 0.8136 AUPRC عبر 48 معياراً خارجياً، وهو قريب جداً من Claude Haiku 5.5 الذي بلغ 0.8120. [7][8]

### هل تحقق طرف مستقل من تقييمات Guardian 1 Decider؟

لم تذكر VentureBeat، حتى 18 ديسمبر 2026، أي مختبِر خارجي سابق للإصدار مسمّى ولا أي إعادة إنتاج من طرف ثالث، ولا يوجد موعد معلن لإصدار SecDetect للعموم. [7]

## جمل قابلة للاقتباس

- أضاف سجل تغييرات واجهة Perplexity البرمجية دعم guardian-1-decider اعتباراً من 15 ديسمبر 2026، بينما أفادت VentureBeat وTMC Insight بإعلان Perplexity للعموم في 16 ديسمبر 2026. [2][7][8]
- يُسعَّر Guardian 1 Decider بمعدل 0.02 دولار لكل مليون رمز إدخال مع إخراج مجاني، ويملك نافذة سياق بحجم 262,144 رمزاً. [1]
- يجيب Guardian 1 Decider عن أسئلة noul وchoice (حتى 255 خياراً) وscore (حتى 10 مستويات)، ويرفض أسئلة locate برمز HTTP 400. [1][2]
- في تقييم Perplexity على 5,463 حالة (تضم 2,342 انتهاكاً)، حقق Guardian 1 Decider درجة 0.9229 AUPRC، فرصد 34.4% من الانتهاكات عند معدل إنذار كاذب 1% و75.1% عند معدل 5%. [7][8]
- عبر 48 معياراً خارجياً للأمان أجرتها Perplexity، بلغ متوسط Guardian 1 Decider 0.8136 AUPRC مقابل 0.8120 لـ Claude Haiku 5.5. [7][8]
- لم تسمِّ Perplexity أي مختبِر خارجي سابق للإصدار لـ Guardian 1 Decider، ولا يوجد موعد معلن لإصدار SecDetect. [7]

## الجدول الزمني

- 2026-11-10: بداية نافذة عمل الفرز غير المتصل الداخلي لدى Perplexity (حتى 3 ديسمبر) المستخدمة في توقعات التكلفة. [8]
- 2026-12-15: يدرج سجل تغييرات واجهة Perplexity البرمجية توفر guardian-1-decider على Decisions API. [2]
- 2026-12-16: أعلنت VentureBeat وTMC Insight الإعلان العام من Perplexity عن Guardian 1 Decider. [7][8]
- 2026-12-18: تنشر VentureBeat مقارنة تدقيقية لستة نماذج لأمن الذكاء الاصطناعي تشير إلى الواجهة ذاتية الخدمة لـ Guardian والمختبِرين غير المسمّين. [7]
- 2026-12-28: موعد الإيقاف المجدول لنموذج pplx-decider-flash-v1.2 المستضاف (وهو غير مرتبط بـ Guardian 1 Decider). [2]

## المصادر

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (تم التحقق 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. نُشر 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (تم التحقق 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (تم التحقق 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (تم التحقق 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (تم التحقق 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (تم التحقق 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. نُشر 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (تم التحقق 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. نُشر 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (تم التحقق 2026-12-21; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Perplexity Guardian 1 Decider (نموذج اتخاذ القرار)." الإصدار ce0bf429, 2026-12-21. https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider)
