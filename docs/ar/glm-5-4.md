---
title: "GLM-5.4"
subtitle: "نموذج Z.ai متعدد الوسائط للبرمجة بمعمارية Loop Transformer بحجم 750 مليار معامل، متاح الآن على Amazon Bedrock"
canonical_url: https://mimirwiki.com/ar/wiki/glm-5-4
language: ar
page_class: entity
revision_sha256: ef074243f1986b6d7466911e649d4ba5fbe1048cfb3aaeb9df1f764071bdc72f
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ar/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ar/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ar/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/ar/wiki/glm-5-4](https://mimirwiki.com/ar/wiki/glm-5-4)

# GLM-5.4

> بعد الإطلاقات المبكرة في ديسمبر عبر ZCode وAutoClaw وVercel AI Gateway، أتاحت AWS النموذج GLM 5.4 بشكل عام للعملاء المؤسسيين المؤهلين على Amazon Bedrock في 4 ديسمبر 2026، ونشرت دليل التنفيذ التفصيلي في 18 ديسمبر 2026. يعمل GLM 5.4 على Bedrock حصراً عبر ملفات تعريف الاستدلال عبر المناطق: العالمي (`global.zai.glm-5.4`) بسعر 1.40/4.40 دولار لكل مليون رمز إدخال/إخراج، والأمريكي (`us.zai.glm-5.4`) بسعر 1.54/4.84 دولار. ما زالت مقارنات زمن الاستجابة الفعلي لكل منطقة وتكلفة الاستضافة الذاتية غير مؤكدة.

GLM-5.4 نموذج رائد متعدد الوسائط للبرمجة والاستدلال متعدد الخطوات، طورته شركة Z.ai باستخدام معمارية Loop Transformer تُشغّل 28 طبقة من النموذج الأساسي GLM-5 عبر تكرارين، بحجم 750 مليار معامل، ويدعم نافذة سياق بمليون رمز وما يصل إلى 128 ألف رمز في المخرجات.

**يُعرف أيضاً بـ:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## حقائق أساسية

- **المطور والمعمارية:** Z.ai؛ Loop Transformer (28 طبقة من GLM-5 × 2، بحجم 750 مليار) [3]
- **السياق والمخرجات:** إدخال بمليون رمز، وحد أقصى 128 ألف رمز للمخرجات؛ إدخال نصي وصوري ومرئي [3]
- **تاريخ الإتاحة العامة على Bedrock:** 4 ديسمبر 2026 (نُشر دليل AWS في 18 ديسمبر 2026) [1]
- **ملفات تعريف الاستدلال على Bedrock:** العالمي (global.zai.glm-5.4) والأمريكي (us.zai.glm-5.4) فقط [3]
- **التسعير القياسي على Bedrock:** العالمي 1.40/4.40؛ الأمريكي 1.54/4.84 دولار لكل مليون رمز [3]

## معلومات أساسية

- **المطور:** Z.ai [1]
- **المعمارية:** Loop Transformer (بحجم 750 مليار معامل) [1]
- **السياق / الحد الأقصى للمخرجات:** مليون رمز / 128 ألف رمز [3]
- **الوسائط المدخلة:** نص وصور وفيديو (المخرجات: نص) [3]
- **مستوى الاستدلال:** `low` و`high` و`max` (الافتراضي: `max`) [3]
- **إطلاق Bedrock:** 4 ديسمبر 2026 (للعملاء المؤهلين) [3]
- **نقطة النهاية على Bedrock:** bedrock-runtime (استدلال عبر المناطق فقط) [3]
- **تحديث دليل Bedrock:** 18 ديسمبر 2026 [2]

## معمارية Loop Transformer والوسائط المدعومة

GLM-5.4 هو أول نموذج لشركة Z.ai مبني على معمارية Loop Transformer، إذ يُشغّل 28 طبقة من النموذج الأساسي GLM-5 عبر تكرارين في كل تمرير أمامي (forward pass)، بحجم 750 مليار معامل دون إضافة معاملات جديدة.[1][3] وتذكر Z.ai أن أداءه يضاهي أداء نماذج تتراوح بين 2 و3 تريليون معامل، ويقترن ذلك بنافذة سياق بمليون رمز، وما يصل إلى 128 ألف رمز في المخرجات، ومستوى استدلال قابل للضبط (`low` أو `high` أو `max`، والافتراضي `max`).[1][3]

على Amazon Bedrock، يقبل GLM 5.4 مدخلات نصية وصورية ومرئية، وينتج مخرجات نصية، ويدعم واجهات Responses وChat Completions وConverse وInvoke على `bedrock-runtime`.[3] وتوضح وثائق AWS أنه إلى حين نشر ترخيص مخصص لـ GLM 5.4 على Hugging Face، يُطبّق ترخيص GLM 5.3.[3]

## توفر Amazon Bedrock: الإتاحة العامة في 4 ديسمبر مقابل دليل 18 ديسمبر

يرتبط إطلاق GLM 5.4 على Amazon Bedrock بتاريخين منفصلين في ديسمبر 2026: أعلنت AWS الإتاحة العامة للعملاء المؤسسيين المؤهلين في **4 ديسمبر 2026**، ونشرت دليلها التطبيقي الذي يشمل وحدة التحكم (console) وواجهة Python API وتكامل OpenCode في **18 ديسمبر 2026**.[1][2][3]

والأهم أن Bedrock **لا** يدعم الاستدلال عند الطلب داخل المنطقة نفسها (in-Region on-demand inference) لـ GLM 5.4. ويجب على المستدعين استخدام أحد ملفي تعريف استدلال عبر المناطق (CRIS):[2][3]

| ملف تعريف الاستدلال | معرّف النموذج | نطاق التوجيه | الإدخال / الإخراج (لكل مليون رمز) | قراءة / كتابة الذاكرة المؤقتة (30 دقيقة) |
| --- | --- | --- | --- | --- |
| CRIS العالمي | `global.zai.glm-5.4` | مناطق AWS التجارية المدعومة حول العالم | 1.40 دولار / 4.40 دولار | 0.26 دولار / 1.75 دولار [2][3] |
| CRIS الجغرافي الأمريكي | `us.zai.glm-5.4` | مقصور على مناطق AWS الأمريكية المدعومة | 1.54 دولار / 4.84 دولار | 0.286 دولار / 1.925 دولار [2][3] |

وتشمل ميزات Bedrock المدعومة على `bedrock-runtime` بث الاستجابات (response streaming)، والتخزين المؤقت للمطالبات الضمني والصريح (واجهتا Responses وChat Completions)، وGuardrails، وتقييم النماذج، وإدارة المطالبات (prompt management)، وFlows، وAgents.[3] والوصول مقصور على العملاء المؤهلين، وتوجّه AWS الفرق المهتمة إلى التواصل مع مدير حسابها.[3]

## التوفر عبر Z.ai وVercel وأدوات البرمجة

قبل إطلاق Bedrock، طُرح GLM-5.4 على Vercel AI Gateway في 1 ديسمبر 2026، وأُتيح في AutoClaw في 3 ديسمبر 2026، حيث أبرزت Z.ai دعم الرؤية الأصلية (native vision) لقراءة لقطات الشاشة والتقارير، وتحميل وثائق المشروع الكاملة ضمن نافذة السياق البالغة مليون رمز.[6][8] كما توفر Z.ai وثائق مخصصة لبرمجة الوكلاء (agentic coding) باستخدام GLM-5.4 عبر ZCode.[7] وتُبرز AWS سيناريوهات برمجية موسعة، منها بناء الألعاب، وإنشاء الفيديوهات، وتصميم النماذج ثلاثية الأبعاد والميكانيكية.[1]

## نقاط غير مؤكدة

لا تنشر إعلانات AWS ولا بطاقة النموذج التي راجعناها قياسات زمن استجابة فعلية لكل منطقة، ولا معايير تأهيل كاملة للعملاء المؤهلين، ولا مقارنة شاملة للتكلفة مقابل النشر المستضاف ذاتياً.[2][3] كما تشير بطاقة النموذج من AWS إلى أن ملف ترخيص مستقل لـ GLM 5.4 على Hugging Face لم يكن منشوراً حتى ديسمبر 2026.[3]

## الأسئلة الشائعة

### متى أُطلق GLM 5.4 على Amazon Bedrock مقارنة بدليل مدونة AWS؟

بدأت الإتاحة العامة على Amazon Bedrock في 4 ديسمبر 2026 (وسُجّل ذلك في قسم What's New لدى AWS وفي بطاقة النموذج على Bedrock)، بينما نُشر دليل التنفيذ في مدونة AWS للتعلم الآلي في 18 ديسمبر 2026. [1][2][3]

### ما الفرق بين ملفي الاستدلال العالمي والأمريكي على Bedrock؟

يوجّه الملف العالمي (`global.zai.glm-5.4`) الطلبات إلى مناطق AWS التجارية المدعومة حول العالم بسعر 1.40/4.40 دولار لكل مليون رمز إدخال/إخراج. أما الملف الأمريكي (`us.zai.glm-5.4`) فيُبقي الاستدلال داخل مناطق AWS الأمريكية المدعومة بسعر 1.54/4.84 دولار لكل مليون رمز. ولا يُدعم الاستدلال عند الطلب داخل المنطقة نفسها. [2][3]

### ما حجم النموذج ونافذة السياق الخاصة بـ GLM 5.4؟

تصفه AWS بأنه معمارية Loop Transformer تُشغّل 28 طبقة من GLM-5 عبر تكرارين، بحجم 750 مليار معامل، مع نافذة سياق بمليون رمز وحد أقصى للمخرجات يبلغ 128 ألف رمز. [1][3]

### ما الترخيص المطبّق على Amazon Bedrock حالياً؟

تذكر بطاقة النموذج على Bedrock أنه إلى حين نشر ترخيص GLM 5.4 على Hugging Face، يُطبّق ترخيص GLM 5.3. [3]

## جمل قابلة للاقتباس

- GLM-5.4 هو أول نموذج لـ Z.ai مبني على معمارية Loop Transformer، يعيد استخدام 28 طبقة من النموذج الأساسي GLM-5 عبر تكرارين بحجم 750 مليار معامل، مع نافذة سياق بمليون رمز وحد أقصى للمخرجات يبلغ 128 ألف رمز. [1][3]
- أتاحت Amazon Bedrock نموذج GLM 5.4 بشكل عام للعملاء المؤهلين في 4 ديسمبر 2026، ونشرت AWS دليل تنفيذ يغطي وحدة التحكم وPython وOpenCode في 18 ديسمبر 2026. [1][2][3]
- يدعم Bedrock نموذج GLM 5.4 حصراً عبر ملفات تعريف الاستدلال عبر المناطق: global.zai.glm-5.4 (المناطق التجارية حول العالم) وus.zai.glm-5.4 (مناطق الولايات المتحدة فقط). [2][3]
- التسعير القياسي على Bedrock هو 1.40 دولار للإدخال و4.40 دولار للإخراج لكل مليون رمز في CRIS العالمي، و1.54 دولار و4.84 دولار في CRIS الأمريكي. [3]
- تذكر بطاقة نموذج Bedrock أنه إلى حين نشر ترخيص GLM 5.4 على Hugging Face، يُطبّق ترخيص GLM 5.3. [3]
- في وقت سابق من ديسمبر 2026، أُطلق GLM-5.4 على Vercel AI Gateway (في 1 ديسمبر) وفي AutoClaw (في 3 ديسمبر). [6][8]

## الجدول الزمني

- 2026-12-01: أعلنت Vercel توفر GLM 5.4 على Vercel AI Gateway. [8]
- 2026-12-03: أعلن فريق AutoClaw التابع لـ Z.ai أن GLM-5.4 أصبح متاحاً في AutoClaw مع الرؤية الأصلية وسياق بمليون رمز. [6]
- 2026-12-04: أصبح GLM 5.4 متاحاً بشكل عام على Amazon Bedrock (للعملاء المؤسسيين المؤهلين). [1][3]
- 2026-12-06: لخّصت 9to5Amazon تسعير Bedrock (1.40/4.40 دولار للملف العالمي)، ودعم المناطق، ومعرّفات النماذج. [5]
- 2026-12-18: نشرت مدونة AWS للتعلم الآلي دليل التنفيذ الذي يميّز بين ملفي الاستدلال عبر المناطق العالمي والأمريكي. [2]

## المصادر

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). نُشر 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (تم التحقق 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. نُشر 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (تم التحقق 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. نُشر 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (تم التحقق 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (تم التحقق 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. نُشر 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (تم التحقق 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). نُشر 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (تم التحقق 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (تم التحقق 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. نُشر 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (تم التحقق 2026-12-19; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "GLM-5.4." الإصدار ef074243, 2026-12-19. https://mimirwiki.com/ar/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/ar/wiki/glm-5-4](https://mimirwiki.com/ar/wiki/glm-5-4)
