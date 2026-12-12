---
title: "Tinker Serving"
subtitle: "خدمة استدلال مُدارة بلا خوادم من Thinking Machines Lab للنماذج المخصصة التي ضُبطت بدقة على Tinker"
canonical_url: https://mimirwiki.com/ar/wiki/tinker-serving
language: ar
page_class: entity
revision_sha256: c4919bc705626c771e022c6535c5344e8dbb5f388da08214e08fe3ac5fbb2736
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/tinker-serving.md
  txt: https://mimirwiki.com/ar/wiki/tinker-serving.txt
  json: https://mimirwiki.com/ar/wiki/tinker-serving.json
  jsonld: https://mimirwiki.com/ar/wiki/tinker-serving.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinker-serving
  ko: https://mimirwiki.com/ko/wiki/tinker-serving
  ja: https://mimirwiki.com/ja/wiki/tinker-serving
  zh: https://mimirwiki.com/zh/wiki/tinker-serving
  es: https://mimirwiki.com/es/wiki/tinker-serving
  de: https://mimirwiki.com/de/wiki/tinker-serving
  fr: https://mimirwiki.com/fr/wiki/tinker-serving
  pt: https://mimirwiki.com/pt/wiki/tinker-serving
  ru: https://mimirwiki.com/ru/wiki/tinker-serving
  it: https://mimirwiki.com/it/wiki/tinker-serving
  hi: https://mimirwiki.com/hi/wiki/tinker-serving
---

> Canonical page: [https://mimirwiki.com/ar/wiki/tinker-serving](https://mimirwiki.com/ar/wiki/tinker-serving)

# Tinker Serving

> Tinker Serving هي خدمة استدلال مُدارة لبيئات الإنتاج من Thinking Machines Lab، أُطلقت في إصدار تجريبي عام في 9 ديسمبر 2026 للنماذج المخصصة على Tinker. تعمل عبر نقاط نهاية مجهزة مسبقًا في الولايات المتحدة ومعزولة عن طفرات أحمال التدريب. وتدعم واجهات متوافقة مع OpenAI وAnthropic، إلى جانب حزمة تطوير منخفضة المستوى لبث نتائج الاستدلال. ودعمت عند الإطلاق سبعة نماذج بسياق يبلغ 256 ألف رمز، وتستهدف إتاحة لا تقل عن 99.9% خلال الفترة التجريبية.

Tinker Serving هي خدمة استدلال مُدارة بلا خوادم أطلقها Thinking Machines Lab في إصدار تجريبي عام في 9 ديسمبر 2026 لتشغيل النماذج المخصصة التي ضُبطت بدقة على منصة Tinker. وتتيح للمطورين توجيه طلبات بيئة الإنتاج إلى نقاط تحقق LoRA محفوظة عبر نقاط نهاية مخصصة، من دون تصدير أوزان النماذج أو إدارة البنية التحتية للنشر.

**يُعرف أيضاً بـ:** الإصدار التجريبي العام من Tinker Serving

## حقائق أساسية

- **المطوّر:** Thinking Machines Lab [1]
- **إطلاق الإصدار التجريبي العام:** 2026-12-09 (من دون قائمة انتظار) [1]
- **النماذج المدعومة في الإصدار التجريبي:** 7 نماذج (نافذة سياق من 256 ألف رمز لكل نموذج عند تقديم الاستدلال) (بتاريخ 2026-12-11) [1]
- **الإتاحة المستهدفة في الإصدار التجريبي:** 99.9% على الأقل (هدف، من دون اتفاقية مستوى خدمة) (بتاريخ 2026-12-11) [1]
- **منطقة النشر:** الولايات المتحدة (US) (بتاريخ 2026-12-11) [2]

## معلومات أساسية

- **اسم الخدمة:** Tinker Serving [1]
- **المزوّد:** Thinking Machines Lab [1]
- **حالة الإصدار:** إصدار تجريبي عام (أُطلق في 2026-12-09) (بتاريخ 2026-12-11) [1]
- **المنصة الأم:** Tinker (أُعلن عنها في 2025-10-01) [6]
- **نقطة نهاية الخدمة:** https://serving.thinkingmachines.dev [3]
- **الواجهات المتوافقة:** OpenAI وAnthropic Messages وحزمة تطوير الاستدلال (Inference SDK) [1]
- **نموذج التسعير:** أسعار معالجة المدخلات (Prefill) وأخذ العينات (Sample) لكل مليون رمز (بتاريخ 2026-12-11) [4]
- **منطقة تقديم الخدمة:** الولايات المتحدة (بتاريخ 2026-12-11) [2]
- **مستودع حزمة التطوير:** github.com/thinking-machines-lab/tinker (Apache-2.0) [5]

## خلفية Tinker Serving وإطلاق الإصدار التجريبي العام

أعلن Thinking Machines Lab عن Tinker لأول مرة في 1 أكتوبر 2025 بوصفها واجهة برمجة تطبيقات مُدارة للضبط الدقيق للنماذج اللغوية مفتوحة الأوزان باستخدام التكيّف منخفض الرتبة (LoRA) عبر عناقيد حوسبة مشتركة، وأرفق بها حزمة تطوير مفتوحة المصدر بلغة بايثون صدرت بترخيص Apache-2.0.[5][6] وفي 9 ديسمبر 2026، أطلق Thinking Machines Lab خدمة Tinker Serving في إصدار تجريبي عام أُتيح لحاملي مفاتيح واجهة Tinker الحاليين من دون قائمة انتظار.[1]

صُممت Tinker Serving لربط سير عمل ما بعد التدريب مباشرةً بالاستدلال في التطبيقات، بحيث تتمكن الفرق من تقديم الاستدلال باستخدام نقاط تحقق مخصصة من دون تصدير الأوزان أو تشغيل عناقيد منفصلة للاستدلال.[1] ونشر مطورون من خارج المختبر، مثل BottleCap AI، نماذج مفتوحة الأوزان خضعت لتدريب لاحق، منها Qwen4-35B-A3B، وهو أحد النماذج الأساسية السبعة المتاحة في الإصدار التجريبي من Tinker Serving.[1][7]

## بنية Tinker Serving وواجهاتها وسير عمل نقاط التحقق

تفصل Tinker Serving الاستدلال في بيئة الإنتاج عن مهام التدريب، إذ تستخدم نقاط نهاية مخصصة للاستدلال ذات سعة مجهزة مسبقًا وممنوحة الأولوية، مع مراقبة حالة التشغيل لحظيًا.[1] ويذكر Thinking Machines Lab أن الخدمة مهيأة لتقليل زمن إصدار أول رمز (TTFT) في بيئة الإنتاج، وأنها معزولة عن الطفرات المفاجئة في أحمال التدريب، وتستهدف إتاحة لا تقل عن 99.9% خلال الفترة التجريبية.[1]

يدرّب المطورون نقطة تحقق LoRA باستخدام نموذج أساسي متوافق مع الخدمة، ويحفظون الأوزان باستخدام `save_weights_for_sampler`، ثم ينتظرون انتهاء جلسة التدريب قبل إرسال طلب إلى `https://serving.thinkingmachines.dev`.[3] وتتضمن الطلبات سلسلة نصية للنموذج تفصل فيها فاصلة منقوطة بين معرّف النموذج المستخدم للاستدلال ومسار نقطة التحقق `tinker://`.[3] وتدعم Tinker Serving نقاط نهاية متوافقة مع OpenAI (`/prod/oai/api/v1` للمسارين `/chat/completions` و`/completions`)، ونقاط نهاية متوافقة مع Anthropic (`/prod/anthropic/api` للمسارين `/v1/messages` و`/v1/messages/count_tokens`)، وحزمة تطوير منخفضة المستوى لبث نتائج الاستدلال (Inference SDK) تتيح الوصول إلى الرموز الخام والقيم الكاملة للوغاريتمات الاحتمالية (logprobs).[1][3]

## النماذج المدعومة في Tinker Serving وأسعار الإصدار التجريبي

خلال الفترة التجريبية العامة، يُسعَّر الاستدلال في Tinker Serving بالسعر نفسه لأخذ العينات العادي على Tinker، ويُحسب السعر لكل مليون رمز، مع أسعار مخفّضة لرموز المدخلات المخزّنة مؤقتًا في مرحلة المعالجة الأولية (Prefill).[1][4] وحتى 11 ديسمبر 2026، توفّر Tinker Serving سبعة نماذج، يدعم كل منها نافذة سياق تبلغ 256 ألف رمز عند تقديم الاستدلال. وتظل تكييفات LoRA متوافقة عبر أطوال السياق المختلفة للنموذج الأساسي نفسه.[4]

| النموذج | نافذة السياق | معالجة المدخلات (دولار لكل مليون رمز) | معالجة المدخلات المخزّنة مؤقتًا (دولار لكل مليون رمز) | أخذ العينات (دولار لكل مليون رمز) |
| --- | --- | --- | --- | --- |
| Inkling 2 Small | 256 ألفًا | $0.30 | $0.03 | $1.00 |
| Inkling 2 Mini | 256 ألفًا | $0.15 | $0.015 | $0.50 |
| GLM-5.3 | 256 ألفًا | $3.78 | $0.756 | $12.15 |
| GLM-5.3-Flash | 256 ألفًا | $0.60 | $0.12 | $1.40 |
| DeepSeek-V4.1-Flash-1017 | 256 ألفًا | $0.35 | $0.035 | $1.40 |
| Qwen4-35B-A3B | 256 ألفًا | $0.12 | $0.012 | $0.96 |
| Qwen3.8-27B | 256 ألفًا | $0.50 | $0.10 | $3.50 |

يجب على المستخدمين قبول ملحق Tinker Serving وإعداد الفوترة قبل إرسال طلبات الاستدلال، ويمكنهم تنزيل نقاط التحقق في أي وقت.[3][4]

## التعامل مع البيانات وحدود الإصدار التجريبي العام من Tinker Serving

وفقًا لوثائق Tinker Serving، لا يستخدم Thinking Machines Lab موجّهات العملاء أو المخرجات أو نقاط التحقق لتدريب نماذجه أو ضبطها بدقة، ولا يحتفظ بالموجّهات أو المخرجات بعد اكتمال الطلب، سواء ورد عبر الواجهة المتوافقة مع OpenAI أو الواجهة المتوافقة مع Anthropic أو حزمة تطوير الاستدلال (Inference SDK).[2] ويُستثنى من ذلك الفحص لأغراض الثقة والسلامة، إذ تفحص مصنّفات آلية للسلامة عيّنة من الطلبات لرصد مخالفات سياسة الاستخدام المقبول، وتُحتفظ بالعناصر التي تُعلَّم للمراجعة لمدة 30 يومًا أو أكثر إذا اقتضى القانون ذلك. وتُعالَج استفسارات المؤسسات بشأن الاستثناء من الفحص عبر البريد الإلكتروني.[2]

حتى 11 ديسمبر 2026، تعمل Tinker Serving في منطقة الولايات المتحدة بمجموعة محدودة من الميزات التجريبية، مع حدود افتراضية لعدد الطلبات المتزامنة بهدف الحفاظ على موثوقية الخدمة.[1][2] ولم يُفصح عن قياسات مستقلة للإتاحة، أو ضمانات تعاقدية رسمية لمستوى الخدمة، أو مواعيد انتهاء المرحلة التجريبية، أو خطط للتوسع إلى نماذج أو مناطق جغرافية إضافية.[1][2]

## الأسئلة الشائعة

### ما الفرق بين Tinker Serving والتدريب على Tinker؟

تُنفَّذ على Tinker مهام الضبط الدقيق مثل تحديثات LoRA. وتعمل Tinker Serving عبر نقاط نهاية منفصلة ومخصصة للاستدلال، بسعة مجهزة مسبقًا لتقليل زمن إصدار أول رمز ومعزولة عن طفرات طلبات التدريب. [1][6]

### ما واجهات برمجة التطبيقات التي يمكن استخدامها للوصول إلى Tinker Serving؟

يمكن للتطبيقات الوصول إلى Tinker Serving عبر المسارات المتوافقة مع OpenAI (/chat/completions و/completions)، أو مسارات Messages المتوافقة مع Anthropic (/v1/messages و/v1/messages/count_tokens)، أو حزمة تطوير منخفضة المستوى لبث نتائج الاستدلال تتيح الوصول إلى الرموز الخام والقيم الكاملة للوغاريتمات الاحتمالية (logprobs). [1][3]

### ما النماذج التي يدعمها الإصدار التجريبي العام من Tinker Serving؟

عند إطلاقها في 9 ديسمبر 2026، دعمت Tinker Serving سبعة نماذج بنافذة سياق تبلغ 256 ألف رمز لكل منها: Inkling 2 Small وInkling 2 Mini وGLM-5.3 وGLM-5.3-Flash وDeepSeek-V4.1-Flash-1017 وQwen3.8-27B وQwen4-35B-A3B. [1][4]

### هل تمثّل نسبة الإتاحة البالغة 99.9% نتيجة مقاسة أم هدفًا للمرحلة التجريبية؟

يصف Thinking Machines Lab نسبة إتاحة لا تقل عن 99.9% بأنها هدف للفترة التجريبية العامة. وهي لا تستند إلى قياس سابق ولا تمثّل ضمانًا تعاقديًا رسميًا. [1][2]

### هل يستخدم Thinking Machines Lab موجّهات Tinker Serving أو مخرجاتها في التدريب؟

لا. تنص وثائق Tinker Serving على أن الموجّهات والمخرجات ونقاط التحقق لا تُستخدم لتدريب النماذج أو ضبطها بدقة، ولا يُحتفظ بها بعد اكتمال الطلب، مع استثناء يتيح الاحتفاظ لمدة 30 يومًا إذا علّم مصنّف آلي للسلامة طلبًا من العيّنة للمراجعة. [2]

## جمل قابلة للاقتباس

- أطلق Thinking Machines Lab خدمة Tinker Serving في إصدار تجريبي عام في 9 ديسمبر 2026، من دون قائمة انتظار لحاملي مفاتيح واجهة Tinker الحاليين. [1]
- تعمل Tinker Serving عبر نقاط نهاية مخصصة للاستدلال ذات سعة مجهزة مسبقًا ومعزولة عن طفرات أحمال التدريب، وتستهدف إتاحة لا تقل عن 99.9% خلال الفترة التجريبية. [1]
- تدعم Tinker Serving واجهات متوافقة مع OpenAI وواجهات Messages متوافقة مع Anthropic، إلى جانب حزمة تطوير منخفضة المستوى لبث نتائج الاستدلال تتيح الوصول إلى الرموز الخام والقيم الكاملة للوغاريتمات الاحتمالية (logprobs). [1][3]
- عند إطلاق الإصدار التجريبي العام، دعمت Tinker Serving سبعة نماذج بنافذة سياق تبلغ 256 ألف رمز لكل منها، وكانت أسعارها لكل مليون رمز مطابقة لأسعار أخذ العينات العادي على Tinker. [1][4]
- تعمل Tinker Serving في منطقة الولايات المتحدة ولا تستخدم موجّهات العملاء أو المخرجات أو نقاط التحقق لتدريب نماذج Thinking Machines Lab. [2]
- لتشغيل نموذج مضبوط بدقة على Tinker Serving، يحفظ المطورون أوزان LoRA باستخدام save_weights_for_sampler، وبعد انتهاء جلسة التدريب يمرّرون معرّف النموذج المستخدم للاستدلال ومسار نقطة التحقق مفصولين بفاصلة منقوطة. [3]

## الجدول الزمني

- 2025-10-01: أعلن Thinking Machines Lab عن إصدار تجريبي خاص من Tinker بوصفها واجهة برمجة تطبيقات مُدارة للضبط الدقيق للنماذج مفتوحة الأوزان باستخدام LoRA. [6]
- 2026-12-08: أضاف Thinking Machines Lab نموذج Qwen4-35B-A3B إلى مجموعة نماذج Tinker. [1]
- 2026-12-09: أطلق Thinking Machines Lab خدمة Tinker Serving في إصدار تجريبي عام لسبعة نماذج، مع دعم واجهات متوافقة مع OpenAI وAnthropic وحزمة تطوير لبث نتائج الاستدلال. [1]

## المصادر

1. Tinker Serving: Public Beta. Thinking Machines Lab. نُشر 2026-12-09. https://thinkingmachines.ai/news/tinker-serving/ (تم التحقق 2026-12-11; tier 3: official site)
2. Overview - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/overview/ (تم التحقق 2026-12-11; tier 3: official site)
3. Get Started - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/serving/quickstart/ (تم التحقق 2026-12-11; tier 3: official site)
4. Models & Pricing - Tinker Documentation. Thinking Machines Lab. https://tinker-docs.thinkingmachines.ai/tinker/models/models_and_pricing/ (تم التحقق 2026-12-11; tier 3: official site)
5. thinking-machines-lab/tinker: Training API and CLI. Thinking Machines Lab. https://github.com/thinking-machines-lab/tinker (تم التحقق 2026-12-11; tier 3: official site)
6. Announcing Tinker. Thinking Machines Lab. نُشر 2025-10-01. https://thinkingmachines.ai/news/announcing-tinker/ (تم التحقق 2026-12-11; tier 3: official site)
7. ThinkingCap: Qwen4-35B-A3B. BottleCap AI. نُشر 2026-12-09. https://bottlecapai.com/post/thinkingcap-qwen4-35b-a3b/ (تم التحقق 2026-12-11; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Tinker Serving." الإصدار c4919bc7, 2026-12-11. https://mimirwiki.com/ar/wiki/tinker-serving
---

Canonical page: [https://mimirwiki.com/ar/wiki/tinker-serving](https://mimirwiki.com/ar/wiki/tinker-serving)
