---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "تُشغِّل AWS حلقة وكيل Codex من OpenAI (إصدار معاينة)"
canonical_url: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
language: ar
page_class: entity
revision_sha256: 2b3144404b1d1070e46a520e024da94ab12fb0b68749b5f4d85728f70d8db27a
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> تُعد Amazon Bedrock Managed Agents for OpenAI (BMA) خدمة معاينة من AWS أُطلقت في 28 ديسمبر 2026، وتُشغِّل حلقة وكيل Codex من OpenAI دون رسوم منفصلة لخدمة BMA خلال فترة المعاينة. يدفع العملاء فقط مقابل استدلال نماذج OpenAI على Bedrock وموارد AWS التي يستهلكها وكلاؤهم. تبقى حالة المحادثة واستدعاءات النماذج داخل Amazon Bedrock، بينما تُنفذ الأوامر والأدوات على موارد حوسبة يتحكم فيها العميل. ويُجري المطورون المصادقة باستخدام بيانات اعتماد AWS IAM وتوقيع SigV4 بدلاً من مفتاح واجهة برمجة تطبيقات OpenAI.

تُعد خدمة Amazon Bedrock Managed Agents for OpenAI (BMA) خدمةً سحابية من AWS أُطلقت في إصدار معاينة في 28 ديسمبر 2026، وهي تُشغِّل وكلاء الذكاء الاصطناعي المدعومين بنماذج OpenAI على منصة Amazon Bedrock. ووكيل الذكاء الاصطناعي هو برنامج يُقرر خطوته التالية ويُنفذ الأدوات في حلقة متكررة حتى تنتهي المهمة.

**يُعرف أيضاً بـ:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## حقائق أساسية

- **الإطلاق والحالة:** أطلقتها AWS في إصدار معاينة في 28 ديسمبر 2026 [1]
- **المحرك المُدار:** يُشغِّل حلقة وكيل Codex من OpenAI عبر مسارات OpenAI Agents API [1]
- **تسعير المعاينة:** لا توجد رسوم إضافية لخدمة BMA؛ الدفع مقابل استخدام نماذج OpenAI وموارد AWS [2]
- **المصادقة:** أدوار AWS IAM وتوقيع SigV4؛ لا حاجة إلى مفتاح واجهة برمجة تطبيقات OpenAI [2]
- **المناطق المدعومة:** us-east-1 وus-east-2 وus-west-2 وap-south-1 (مومباي) [2]
- **حدود العزل في المعاينة:** لا يوجد عزل لكل مستخدم داخل حساب ومنطقة AWS نفسيهما [4]

## معلومات أساسية

- **اسم الخدمة:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **المُزوِّد:** Amazon Web Services (AWS) مع نماذج وبيئة تشغيل خارجية من OpenAI [2]
- **حالة الإصدار:** معاينة (أُطلقت في 28 ديسمبر 2026) [1]
- **بيئة تشغيل الوكيل:** حلقة وكيل OpenAI Codex [1]
- **تنسيق واجهة برمجة التطبيقات:** OpenAI Agents API ضمن المسار /openai/v1/ [2]
- **المصادقة:** بيانات اعتماد AWS IAM والإصدار الرابع من التوقيع Signature Version 4 (SigV4) [2]
- **مناطق المعاينة:** us-east-1 وus-east-2 وus-west-2 وap-south-1 [2]
- **رسوم المعاينة:** لا توجد رسوم إضافية لخدمة BMA؛ تُطبَّق رسوم نماذج Bedrock وموارد AWS القياسية [2]
- **مشاركة البيانات مع OpenAI:** لا توجد؛ تعمل نماذج OpenAI داخل Amazon Bedrock [4]
- **محو الجلسة:** يتعذر الوصول إليها فور الحذف؛ وتُمحى بالكامل خلال 31 يوماً [4]
- **متطلبات الاستضافة الذاتية:** الإصدار 0.154.0 من codex أو أحدث (خادم التنفيذ exec server) [3]
- **المستودع المرجعي:** github.com/openai-on-aws/bedrock-managed-agents [5]

## ما تقدمه خدمة Amazon Bedrock Managed Agents for OpenAI

تُعد خدمة Amazon Bedrock Managed Agents for OpenAI (BMA) خدمةً سحابية طرحتها AWS في إصدار معاينة في 28 ديسمبر 2026.[1] وتُشغِّل الخدمة وكلاء الذكاء الاصطناعي المبنيين على نماذج OpenAI، مما يُعفي الفرق من كتابة حلقة الوكيل الخاصة بهم أو تخزين المحادثات بأنفسهم.[1][2]

تُشغِّل خدمة BMA بيئة تشغيل Codex التابعة لشركة OpenAI (agent harness) خلف نقاط نهاية مُصممة على غرار واجهة OpenAI Agents API ضمن المسار /openai/v1/.[1][2] وفي نموذج سير العمل التوضيحي من AWS، يتحقق وكيل مالي من فاتورة مورِّد بقيمة 18,400 دولار أمريكي مقارنةً بأمر شراء بقيمة 16,000 دولار أمريكي لعدد 400 ذراع شاشة.[1] وعندما يكتشف الوكيل الزيادة في السعر البالغة 2,400 دولار أمريكي، يُعلِّق الدفع ويُخطر الموظفين.[1] كما تنشر AWS قوالب مرجعية وأمثلة عملية في مستودع openai-on-aws/bedrock-managed-agents على منصة GitHub.[2][5]

تحمل خدمتان أخريان في Bedrock اسمين مشابهين. تُشغِّل خدمة Claude Managed Agents for Amazon Bedrock، المتاحة في إصدار معاينة منذ 1 ديسمبر 2026، نماذج Claude التابعة لشركة Anthropic.[6][8] ويمكن لخدمة Amazon Bedrock AgentCore تشغيل أوامر الوكيل وربط أدواته.[1][2]

## القدرات التي تديرها AWS داخل BMA

تُشغِّل AWS حلقة الوكيل واستدعاءات النماذج وسجل الجلسات على Amazon Bedrock، مما يتيح لتطبيقات العملاء التركيز على الأدوات وقواعد العمل.[1][2] ويعرض الجدول الوظائف الأساسية الست التي تديرها AWS داخل خدمة BMA.[1]

| القدرة | ما تتولاه خدمة BMA |
| --- | --- |
| حلقة الوكيل (Agent loop) | تستدعي النموذج، وتُشغِّل الأدوات المطلوبة، وتُعيد النتائج حتى تنتهي المهمة |
| تخزين الجلسات | يحفظ سجل المحادثة بحيث يمكن إيقاف العمل مؤقتاً واستئنافه بعد ساعات أو أيام |
| ضغط السياق (Context compaction) | يُكثِّف المحادثات المتنامية للبقاء ضمن نافذة سياق النموذج |
| تنسيق الوكلاء الفرعيين | يُقسِّم المهام المستقلة عبر وكلاء فرعيين متوازيين عند تفعيل هذه الميزة |
| تنسيق الأدوات | يُوجِّه استدعاءات الأدوات إلى حوسبة العميل، أو خوادم MCP، أو AgentCore Gateway |
| التوجيه المباشر (Steering) | يقبل تعليمات المستخدم الجديدة في منتصف الدور أو يُلغي تشغيلاً نشطاً |

يمكن للفرق إما حفظ إعدادات الوكلاء القابلة لإعادة الاستخدام في BMA، أو تعريف الوكيل مباشرةً (inline) عند فتح الجلسة.[2] كما يمكن إرفاق تعليمات قابلة لإعادة الاستخدام تُسمى المهارات (skills) وخوادم أدوات بروتوكول سياق النموذج Model Context Protocol (MCP) بكل وكيل.[1][2]

## ثلاثة خيارات لتشغيل الأوامر والأدوات

تُشغِّل خدمة BMA النموذج وحلقة الوكيل.[2] وتعمل الأوامر والأدوات المحلية في حساب AWS الخاص بالعميل أو على جهاز يتحكم فيه العميل.[2] ويختار العملاء واحداً من ثلاثة خيارات.[1][2]

| الخيار | ما تُجهِّزه | الأنسب للاستخدام |
| --- | --- | --- |
| بلا بيئة محلية (None) | لا يوجد إعداد حوسبة إضافي | المهام القائمة على المحادثة فقط أو الأدوات البعيدة فقط |
| استضافة ذاتية (Self-hosted) | الجهاز ومساحة العمل والشبكة وخادم التنفيذ Codex exec server | الفرق التي تستخدم أجهزة المطورين أو الحاويات الحالية |
| AgentCore Runtime | حاوية AgentCore Runtime تُشغِّل خادم التنفيذ exec server | الفرق التي ترغب في حوسبة تُديرها AWS داخل حسابها الخاص |

عند استخدام جهاز أو حاوية باستضافة ذاتية، يحتاج العملاء إلى الإصدار 0.154.0 من codex أو أحدث، والذي يُوفِّر مُوصِّل codex exec-server.[3] ويفتح خادم التنفيذ اتصالاً صادراً إلى خدمة BMA ولا يقبل أي اتصالات واردة من الخدمة.[2]

## الأمان وإقامة البيانات وحدود الوصول في المعاينة

تُجري التطبيقات المصادقة مع خدمة BMA باستخدام بيانات اعتماد أدوار AWS IAM وتوقيع الإصدار الرابع Signature Version 4 (SigV4) بدلاً من مفتاح واجهة برمجة تطبيقات OpenAI.[1][2] ولأن AWS تستضيف نماذج OpenAI داخل Amazon Bedrock، لا تُرسل خدمة BMA أي بيانات جلسات أو مُوجِّهات (prompts) إلى شركة OpenAI.[4]

تُخزِّن خدمة BMA عناصر المحادثة وأحداثها مُشفَّرةً في حالة السكون داخل منطقة AWS الخاصة بالجلسة حتى يحذف العميل الجلسة.[4] وتُشفِّر AWS السجلات المخزنة باستخدام مفتاح مملوك لشركة AWS افتراضياً، وتتيح للحسابات تقديم مفتاح AWS KMS يُديره العميل بدلاً من ذلك.[1][4] ويؤدي حذف الجلسة إلى حظر الوصول إليها فوراً، على أن يبدأ المحو الكامل عند اليوم 28 وينتهي في غضون 31 يوماً.[4] وتُسجِّل خدمة AWS CloudTrail استدعاءات واجهة برمجة تطبيقات الإدارة الخاصة بخدمة BMA تلقائياً، بينما يتطلب تسجيل أحداث بيانات الجلسات مُحدِّد أحداث متقدماً ويترتب عليه رسوم منفصلة لأحداث بيانات CloudTrail.[1][4]

ينطوي إصدار المعاينة على قيد مهم واحد: لا تفصل خدمة BMA بين المستخدمين داخل الحساب والمنطقة نفسيهما.[4] وبذلك يمكن لأي شخص يمتلك إذن IAM لجلسات ووكلاء BMA هناك عرض كل جلسة ووكيل محفوظ واستخدامهما وحذفهما، بما في ذلك الجلسات والوكلاء الذين أنشأهم أشخاص آخرون.[4]

## التسعير والمناطق المدعومة والمتطلبات الأساسية

خلال فترة المعاينة، لا تفرض AWS أي رسوم إضافية مقابل خدمة BMA نفسها.[2] ويدفع العملاء أسعار Amazon Bedrock القياسية مقابل استدلال نماذج OpenAI.[2][7] كما تدفع الحسابات مقابل موارد AWS التي يستخدمها وكلاؤها، بما في ذلك AgentCore Runtime وAmazon ECR وAmazon S3 وCloudWatch Logs والشبكات.[2] وتوضح AWS أن تسعير BMA قابل للتغيير عند التوفر العام.[2]

تُقدِّم AWS إصدار معاينة BMA في أربع مناطق:[2]

- شرق الولايات المتحدة (فرجينيا الشمالية، us-east-1)[2]
- شرق الولايات المتحدة (أوهايو، us-east-2)[2]
- غرب الولايات المتحدة (أوريغون، us-west-2)[2]
- آسيا والمحيط الهادئ (مومباي، ap-south-1)[2]

لا تندرج منطقة آسيا والمحيط الهادئ (سيول) ضمن قائمة مناطق المعاينة.[2] ويتطلب البدء حساب AWS في منطقة مدعومة، وصلاحية وصول في Bedrock إلى نماذج OpenAI، ودورَين من أدوار IAM.[1][3] ويُحدِّد العملاء أسماء النماذج باستخدام مُعرِّف ملف تعريف الاستدلال المسبوق ببادئة جغرافية (inference profile ID)، مثل us.openai.gpt-5.4 (للولايات المتحدة فقط) أو global.openai.gpt-5.6-luna (لأي منطقة تجارية).[1][3] وفي منطقة مومباي، لا تقبل خدمة BMA سوى البادئتين global وin لملفات تعريف الاستدلال.[3]

## الأسئلة الشائعة

### ما هي خدمة Amazon Bedrock Managed Agents for OpenAI؟

تُعد خدمة Amazon Bedrock Managed Agents for OpenAI (BMA) خدمة معاينة من AWS أُطلقت في 28 ديسمبر 2026، وتُشغِّل حلقة وكيل Codex من OpenAI على منصة Amazon Bedrock. وتُدير AWS تخزين المحادثات وتوجيه الأدوات واستدعاءات النماذج، بينما تعمل الأوامر في موارد حوسبة يتحكم فيها العميل. [1][2]

### كم تبلغ تكلفة Amazon Bedrock Managed Agents for OpenAI؟

لا تفرض AWS رسوماً منفصلة على خدمة BMA خلال فترة المعاينة. ويدفع العملاء مقابل استخدام نماذج OpenAI وفق تسعير Amazon Bedrock، بالإضافة إلى موارد AWS مثل AgentCore Runtime وS3 وCloudWatch Logs والشبكات. وتُشير AWS إلى أن تسعير BMA قد يتغير عند التوفر العام. [2][7]

### هل أحتاج إلى مفتاح واجهة برمجة تطبيقات OpenAI لاستخدام Amazon Bedrock Managed Agents؟

لا، لا يحتاج المطورون إلى مفتاح واجهة برمجة تطبيقات OpenAI لاستخدام خدمة BMA. إذ تُوقِّع التطبيقات الطلبات باستخدام بيانات اعتماد أدوار AWS IAM وSigV4، وتُشغِّل AWS نماذج OpenAI داخل Amazon Bedrock دون مشاركة بيانات الجلسات مع OpenAI. [2][4]

### أين تُشغِّل خدمة Amazon Bedrock Managed Agents الأوامر والأدوات؟

تعمل الأوامر والأدوات المحلية خارج الحلقة المُدارة في Bedrock، وذلك داخل بيئة تنفيذ يتحكم فيها العميل. ويمكن للفرق اختيار عدم إعداد بيئة محلية للمهام البعيدة فقط، أو جهاز باستضافة ذاتية يُشغِّل الإصدار 0.154.0 من codex أو أحدث، أو حاوية Amazon Bedrock AgentCore Runtime. [1][2][3]

### هل خدمة Amazon Bedrock Managed Agents for OpenAI متاحة بشكل عام؟

لا، لا تزال خدمة BMA في مرحلة المعاينة وليست في مرحلة التوفر العام حتى ديسمبر 2026. وتُقدِّم AWS إصدار المعاينة في أربع مناطق: شرق الولايات المتحدة (فرجينيا الشمالية، us-east-1)، وشرق الولايات المتحدة (أوهايو، us-east-2)، وغرب الولايات المتحدة (أوريغون، us-west-2)، وآسيا والمحيط الهادئ (مومباي، ap-south-1)، بينما لا تندرج سيول ضمن القائمة. [1][2]

### كيف تختلف خدمة Bedrock Managed Agents for OpenAI عن خدمة Claude Managed Agents على Bedrock؟

تُشغِّل خدمة Amazon Bedrock Managed Agents for OpenAI نماذج OpenAI باستخدام حلقة وكيل Codex من OpenAI. أما خدمة Claude Managed Agents for Amazon Bedrock، المتاحة في إصدار معاينة منذ 1 ديسمبر 2026، فتُشغِّل نماذج Claude التابعة لشركة Anthropic. [1][6][8]

## جمل قابلة للاقتباس

- أطلقت AWS خدمة Amazon Bedrock Managed Agents for OpenAI (BMA) في إصدار معاينة في 28 ديسمبر 2026، لتشغيل حلقة وكيل Codex من OpenAI على منصة Amazon Bedrock. [1]
- تُتيح خدمة BMA نقاط نهاية تتبع واجهة OpenAI Agents API ضمن المسار /openai/v1/ وتُصادق على الاستدعاءات باستخدام AWS IAM وSigV4 بدلاً من مفتاح واجهة برمجة تطبيقات OpenAI. [2]
- لا تفرض AWS رسوماً منفصلة على خدمة BMA خلال فترة المعاينة، وتُحاسب العملاء فقط على استدلال نماذج OpenAI على Bedrock وموارد AWS مثل AgentCore Runtime وECR وS3 وCloudWatch Logs والشبكات. [2][7]
- يتوفر إصدار معاينة BMA في أربع مناطق تابعة لخدمة AWS: وهي us-east-1 وus-east-2 وus-west-2 وap-south-1 (مومباي). [2]
- تحتفظ خدمة BMA ببيانات المحادثات مُشفَّرةً في منطقة AWS الخاصة بالجلسة دون إرسالها إلى OpenAI، وتجعل الجلسات المحذوفة غير قابلة للوصول فوراً، وتُكمل محوها في غضون 31 يوماً. [4]
- لا توفِّر خدمة BMA في إصدار المعاينة عزلاً لكل مستخدم، مما يعني أن أي شخص لديه صلاحية وصول عبر IAM إلى جلسات ووكلاء BMA في الحساب والمنطقة نفسيهما يمكنه عرضها واستخدامها وحذفها جميعاً. [4]
- تتطلب خدمة BMA مُعرِّفات ملفات تعريف استدلال مسبوقة ببادئة جغرافية (حيث لا تقبل مومباي سوى البادئتين global. وin.) وتتطلب الإصدار 0.154.0 من codex أو أحدث لبيئات التنفيذ ذاتية الاستضافة. [3]

## الجدول الزمني

- 2026-12-01: أعلنت AWS عن إصدار المعاينة لخدمة Claude Managed Agents for Amazon Bedrock، وهي خدمة مماثلة لنماذج Claude التابعة لشركة Anthropic. [8]
- 2026-12-28: أطلقت AWS خدمة Amazon Bedrock Managed Agents for OpenAI (BMA) في إصدار معاينة عبر أربع مناطق تابعة لخدمة AWS. [1][2]

## المصادر

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. نُشر 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (تم التحقق 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (تم التحقق 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (تم التحقق 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (تم التحقق 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (تم التحقق 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. نُشر 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (تم التحقق 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (تم التحقق 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). نُشر 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (تم التحقق 2026-12-29; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." الإصدار 2b314440, 2026-12-29. https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai)
