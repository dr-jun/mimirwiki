---
title: "اكتشاف الموارد الوكيلة (ARD)"
subtitle: "مواصفة اكتشاف اتحادية مفتوحة تمكن عملاء الذكاء الاصطناعي من تحديد مواقع الأدوات الخارجية والمهارات وخوادم MCP والوكلاء قبل الاستدعاء"
canonical_url: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
language: ar
page_class: concept
revision_sha256: 1420f459a388f6efd795fa290b303b240b6b8578ff177334e44597ce5fee2496
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/ar/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/ar/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/ar/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/ar/wiki/agentic-resource-discovery](https://mimirwiki.com/ar/wiki/agentic-resource-discovery)

# اكتشاف الموارد الوكيلة (ARD)

> نُشرت المواصفة بوصفها المقترح v0.91 في 26 أغسطس 2026 (أعدها مساهمون من Google وHugging Face إلى جانب R.V. Guha)، وتقترن بمواصفة AI Catalog (/.well-known/ai-catalog.json) عبر ملفات بيان /.well-known/ard.json واستعلامات POST /search. وفي 14 ديسمبر 2026، سلطت مدونة Google Developers Blog الضوء على توافق المنظومة عبر SAP Agent Gateway وAWS وMicrosoft وGitHub وCisco وSnowflake وHugging Face وGoogle، إضافة إلى أبحاث مشتركة في الثقة التشفيرية مع MIT Media Lab وCisco Outshift.

اكتشاف الموارد الوكيلة (ARD) هو مواصفة اكتشاف مفتوحة تتيح لعملاء الذكاء الاصطناعي الاستعلام من خدمات الاكتشاف الاتحادية عن القدرات الخارجية مثل الوكلاء وخوادم MCP والمهارات والإضافات وواجهات برمجة التطبيقات قبل استدعائها. يعمل ARD حصراً في مرحلة ما قبل التنفيذ ويبني على قوائم AI Catalog القابلة للقراءة آلياً.

**يُعرف أيضاً بـ:** ARD, Agentic Resource Discovery, Agent Resource Discovery

## حقائق أساسية

- **إصدار المواصفة:** مقترح v0.91 (26 أغسطس 2026) (بتاريخ 2026-12-15) [3]
- **ملفات البيان Well-Known:** /.well-known/ard.json و /.well-known/ai-catalog.json [1]
- **أنواع الموارد المفهرسة:** إضافات الوكلاء، المهارات، خوادم MCP، وكلاء A2A [1]
- **حالة مسودة IETF:** مسودة Internet-Draft فردية (30 أكتوبر 2026؛ ليست RFC) (بتاريخ 2026-12-15) [6]
- **توافق المنظومة:** SAP، AWS، Microsoft/GitHub، Cisco، Snowflake، HF، Google (بتاريخ 2026-12-15) [1]

## معلومات أساسية

- **اسم المواصفة:** اكتشاف الموارد الوكيلة (ARD) [2]
- **الاختصار:** ARD [2]
- **إصدار المقترح:** v0.91 (بتاريخ 26 أغسطس 2026) [3]
- **مؤلفو v0.91:** Junjie Bu (Google) وR.V. Guha وShaun Smith (HF) [3]
- **الطبقة المكملة:** AI Catalog (ai-catalog.io) [4]
- **تنسيق الوصف:** عقد ونطاقات أسماء JSON-LD [3]
- **تقديم IETF:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **حدود النطاق:** اكتشاف ما قبل الاستدعاء فقط (وليس بيئة تشغيل) [2]

## الغرض من اكتشاف الموارد الوكيلة وعلاقته بمواصفة AI Catalog

يحدد اكتشاف الموارد الوكيلة (ARD) الكيفية التي يسأل بها عملاء الذكاء الاصطناعي خدمات الاكتشاف ('finders') عن القدرات الخارجية المتاحة لمهمة معينة قبل تنفيذ أي إجراء.[2][3] ولا يُعد ARD بيئة تنفيذ على الإطلاق، كما لا يحل محل بروتوكولات مثل MCP أو A2A أو Agent Skills؛ فبمجرد أن يعثر العميل على إدخال مطابق، يستدعي ذلك المورد باستخدام بروتوكوله الأصلي وضوابط الوصول الخاصة به.[1][2]

يعمل ARD فوق المواصفة المكملة AI Catalog: إذ ينشر الناشرون قوائم موارد قابلة للقراءة آلياً على المسار `/.well-known/ai-catalog.json`، بينما يحدد ARD ملفات بيان جاهزة للبحث (`/.well-known/ard.json`)، واستعلامات `POST /search` أثناء التشغيل، وإحالات اتحادية عبر عدة خدمات بحث مستقلة باستخدام أوصاف JSON-LD.[1][3][4][5]

## أنواع الموارد المفهرسة في اكتشاف الموارد الوكيلة

وفقاً للملخص المنشور في مدونة Google Developers Blog بتاريخ 14 ديسمبر 2026، تفهرس قوائم AI Catalog ومكتشفات ARD حالياً أربع فئات رئيسية من الموارد حتى يتمكن العملاء من تحميل الأدوات أو الوكلاء اللازمين لسير العمل بشكل تدريجي فقط.[1]

| نوع المورد | الحزم / الواصف | كيف يعالجها ARD | المصدر |
| --- | --- | --- | --- |
| إضافات الوكلاء | ملف بيان `plugin.json` مع `skills/` و`mcp.json` اختياريين | مفهرسة لاكتشاف الحزم قبل التحميل | [1] |
| مهارات الوكلاء | تعليمات `SKILL.md` وحزم متعددة الملفات | مرتبة عبر `representativeQueries` للكشف التدريجي | [1] |
| عملاء وخوادم MCP | بطاقات خادم MCP (MCP Server Cards) | يحل `POST /search` نقاط نهاية النقل البعيد وإصدارات البروتوكول | [1] |
| وكلاء A2A | بطاقة الوكيل، `urn:air:<publisher>:...`، بيان ثقة موقع | يربط قدرات الوكلاء النظراء بهوية ناشر قابلة للتحقق | [1] |

## توافق منظومة اكتشاف الموارد الوكيلة وحالة مسودة IETF

في 14 ديسمبر 2026، أفادت مدونة Google Developers Blog بوجود توافق في المنظومة حول الاكتشاف المفتوح للوكلاء يضم SAP (التي دمجت AI Catalog وARD في SAP Agent Gateway المتاح للعموم) وAWS وMicrosoft وGitHub وCisco وSnowflake وHugging Face وGoogle، إلى جانب تطبيقات مرجعية أدرجتها مجموعة عمل ARD.[1][7] كما سلط المقال الضوء على أبحاث مشتركة من MIT Media Lab (Project NANDA) وCisco Outshift (AGNTCY) وGoogle لربط كتالوجات المؤسسات والمطورين المستقلين بثقة تشفيرية.[1]

وبالتوازي، توثق مسودة IETF الفردية `draft-jimenez-dawn-ard-initial-contact-00` (من تأليف Jaime Jimenez وJunjie Bu وJari Arkko، وآخر تحديث لها في 30 أكتوبر 2026) آليات الاتصال الأولي لبروتوكول ARD.[6] ويشير سجل IETF Datatracker إلى أنها مقدمة بصفة فردية دون مسار RFC محدد، ودون اعتماد من IETF، ودون صفة رسمية في عملية معايير IETF.[6]

## حدود التقييس والاعتماد في اكتشاف الموارد الوكيلة

اعتباراً من 15 ديسمبر 2026، لا يزال ARD v0.91 مقترح مواصفة، كما تظل وثيقة IETF المصاحبة مسودة Internet-Draft فردية وليست معياراً معتمداً من مجموعة عمل أو وثيقة RFC نهائية.[3][6]

ويتطلب كل من التوافق الفعلي بين الموردين، ومعدلات الاعتماد الإنتاجي عبر AWS وMicrosoft/GitHub وCisco وSnowflake والمنصات الأخرى المذكورة، والنطاق الدقيق للميزات المدعومة في تطبيق كل مورد، تحققاً مستقلاً لكل مورد على حدة.[1][7]

## الأسئلة الشائعة

### هل يحل اكتشاف الموارد الوكيلة (ARD) محل MCP أو A2A؟

لا. يعمل ARD حصراً قبل الاستدعاء لمساعدة عملاء الذكاء الاصطناعي في العثور على الموارد الخارجية. وبمجرد اكتشافها، تُستدعى خوادم MCP أو وكلاء A2A أو المهارات أو واجهات برمجة التطبيقات عبر بروتوكولاتها الأصلية وضوابط الوصول الخاصة بها. [1][2]

### كيف يعمل ARD وAI Catalog معاً؟

تحدد مواصفة AI Catalog كيفية إدراج الناشرين للموارد في /.well-known/ai-catalog.json، بينما يبني ARD فوقها بملفات بيان /.well-known/ard.json واستعلامات POST /search أثناء التشغيل وإحالات اتحادية بين خدمات البحث. [1][4][5]

### هل يُعد ARD معياراً رسمياً RFC من IETF؟

لا. اعتباراً من 15 ديسمبر 2026، تُعد draft-jimenez-dawn-ard-initial-contact-00 (المحدثة في 30 أكتوبر 2026) مسودة Internet-Draft فردية دون مسار RFC أو اعتماد رسمي من IETF، كما أن مواصفة ARD v0.91 هي مقترح. [3][6]

### ما المنصات التي ذُكرت بوصفها متوافقة حول ARD في ديسمبر 2026؟

ذكرت مدونة Google Developers Blog في 14 ديسمبر 2026 كلاً من SAP Agent Gateway (التوافر العام) وAWS وMicrosoft وGitHub وCisco وSnowflake وHugging Face وGoogle، إضافة إلى أبحاث مشتركة مع MIT Media Lab وCisco Outshift. [1]

## جمل قابلة للاقتباس

- اكتشاف الموارد الوكيلة (ARD) هو مواصفة اكتشاف مفتوحة لما قبل الاستدعاء (المقترح v0.91، 26 أغسطس 2026) تستخدم JSON-LD لمساعدة عملاء الذكاء الاصطناعي على تحديد مواقع الأدوات الخارجية والمهارات وخوادم MCP والوكلاء. [2][3]
- يبني ARD على AI Catalog (/.well-known/ai-catalog.json) بتحديد ملفات بيان /.well-known/ard.json واستعلامات POST /search وإحالات اتحادية عبر خدمات بحث مستقلة. [1][4][5]
- في 14 ديسمبر 2026، أفادت مدونة Google Developers Blog بتوافق حول الاكتشاف المفتوح للوكلاء يشمل SAP Agent Gateway (GA) وAWS وMicrosoft وGitHub وCisco وSnowflake وHugging Face وGoogle. [1]
- تستكشف أبحاث مشتركة بين MIT Media Lab (Project NANDA) وCisco Outshift (AGNTCY) وGoogle ربط كتالوجات المؤسسات بالمطورين المستقلين عبر الثقة التشفيرية. [1]
- تُعد وثيقة IETF draft-jimenez-dawn-ard-initial-contact-00 (المحدثة في 30 أكتوبر 2026) مسودة Internet-Draft فردية دون اعتماد رسمي من IETF أو حالة RFC. [6]

## الجدول الزمني

- 2026-08-26: نشر مقترح مواصفة ARD v0.91 لإعادة صياغة طبقة وصف الاكتشاف الاتحادي باستخدام JSON-LD ونطاقات الأسماء. [3]
- 2026-10-30: تحديث المسودة الفردية draft-jimenez-dawn-ard-initial-contact-00 حول الاتصال الأولي في ARD على IETF Datatracker. [6]
- 2026-12-14: مدونة Google Developers Blog تفصل دمج ARD وAI Catalog في SAP Agent Gateway وتوافق المنظومة الأوسع والأبحاث المشتركة حول الثقة مع MIT Media Lab وCisco Outshift. [1]

## المصادر

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. نُشر 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (تم التحقق 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (تم التحقق 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. نُشر 2026-08-26. https://agenticresourcediscovery.org/spec/ (تم التحقق 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (تم التحقق 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (تم التحقق 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. نُشر 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (تم التحقق 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (تم التحقق 2026-12-15; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "اكتشاف الموارد الوكيلة (ARD)." الإصدار 1420f459, 2026-12-15. https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/ar/wiki/agentic-resource-discovery](https://mimirwiki.com/ar/wiki/agentic-resource-discovery)
