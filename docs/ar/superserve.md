---
title: "Superserve"
subtitle: "منصة بيئات معزولة (Sandbox) قائمة على آلات Firecracker الافتراضية المصغرة (microVMs)، مع حزم SDKs وواجهة سطر أوامر (CLI) وخادم MCP مفتوحة المصدر برخصة Apache-2.0 لوكلاء الذكاء الاصطناعي طويلي التشغيل"
canonical_url: https://mimirwiki.com/ar/wiki/superserve
language: ar
page_class: entity
revision_sha256: 1270dee3749baedc53266ddb0e01bbb284d3883474d714fcb2b7854d3e63ac01
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/superserve.md
  txt: https://mimirwiki.com/ar/wiki/superserve.txt
  json: https://mimirwiki.com/ar/wiki/superserve.json
  jsonld: https://mimirwiki.com/ar/wiki/superserve.jsonld
translations:
  en: https://mimirwiki.com/wiki/superserve
  ko: https://mimirwiki.com/ko/wiki/superserve
  ja: https://mimirwiki.com/ja/wiki/superserve
  zh: https://mimirwiki.com/zh/wiki/superserve
  es: https://mimirwiki.com/es/wiki/superserve
  de: https://mimirwiki.com/de/wiki/superserve
  fr: https://mimirwiki.com/fr/wiki/superserve
  pt: https://mimirwiki.com/pt/wiki/superserve
  ru: https://mimirwiki.com/ru/wiki/superserve
  it: https://mimirwiki.com/it/wiki/superserve
  hi: https://mimirwiki.com/hi/wiki/superserve
---

> Canonical page: [https://mimirwiki.com/ar/wiki/superserve](https://mimirwiki.com/ar/wiki/superserve)

# Superserve

> وفقاً لموقع Superserve ومستودعها على GitHub، تستهدف المنصة أطر تشغيل الوكلاء مثل Claude Code وCodex وCursor وOpenCode وHermes وOpenClaw عبر آلات افتراضية معزولة تُفوتر كخدمة مُدارة تبدأ من 20 دولاراً شهرياً (بالإضافة إلى فترة تجريبية مجانية محدودة). يغطي المستودع المرخص بموجب Apache-2.0 حزم SDKs للعميل، وواجهة سطر الأوامر (CLI)، وخادم MCP، وشفرة وحدة التحكم، ولا يشمل بيئة تشغيل خادم Firecracker المستضافة. وتستند معايير الأداء وادعاءات الامتثال إلى مواد المشروع ولم تخضع لتدقيق مستقل في المصادر المراجعة.

تُعد Superserve منصة بيئة معزولة سحابية مبنية على الأجهزة الافتراضية المصغرة من Firecracker لوكلاء الذكاء الاصطناعي (AI) طويلي التشغيل، حيث توفر أقراصاً دائمة، وميزة الإيقاف المؤقت والاستئناف مع الحفاظ على حالة الجهاز الافتراضي، وتفريع اللقطات، وقواعد حركة المرور الصادرة، ووسيط أسرار يعمل بتبديل بيانات الاعتماد. مستودعها العام على GitHub (superserve-ai/superserve) مرخص بموجب Apache-2.0، ويوزع حزم تطوير البرمجيات (SDKs) للغتي TypeScript وPython، وواجهة سطر الأوامر (CLI)، وخادم بروتوكول سياق النموذج (MCP)، ووحدة التحكم عبر الويب، والوثائق.

**يُعرف أيضاً بـ:** superserve-ai/superserve, @superserve/sdk, @superserve/cli, @superserve/mcp

## حقائق أساسية

- **نطاق المصدر المفتوح / الترخيص:** Apache-2.0 (حزم SDKs، وCLI، وخادم MCP، ووحدة التحكم، والوثائق؛ لا يشمل بيئة تشغيل الخادم) [1]
- **لغات SDK المدعومة:** TypeScript (@superserve/sdk 0.15.0) وPython (superserve 0.15.0، يتطلب Python >=3.9) [2]
- **حزم CLI / MCP:** @superserve/cli (2.0.0) و@superserve/mcp (0.8.0) [1]
- **تسعير الخدمة المُدارة (حسب الموقع):** فترة تجريبية مجانية محدودة؛ تبدأ الخطط المدفوعة من 20 دولاراً شهرياً (تتضمن رصيد استخدام بقيمة 20 دولاراً) (بتاريخ 2026-12-23) [3]
- **النشر في سحابة خاصة افتراضية (VPC):** AWS أو GCP أو Azure VPC (تهيئة للشركاء الأوائل؛ لا تتوفر بيئة تشغيل عامة للاستضافة الذاتية) [3]
- **مستودع GitHub:** 533 نجمة، و63 تفريعاً (أُنشئ في 10 أكتوبر 2025؛ آخر دفع في 22 ديسمبر 2026) (بتاريخ 2026-12-23) [1]

## معلومات أساسية

- **اسم المشروع:** Superserve [3]
- **المستودع:** github.com/superserve-ai/superserve [1]
- **رخصة المستودع:** رخصة Apache 2.0 [1]
- **مكدس المستودع الأحادي (Monorepo):** مساحات عمل Bun، وTurborepo، وuv، ووحدة تحكم Next.js 16، ووثائق Mintlify [2]
- **حزم تطوير البرمجيات (SDKs):** TypeScript (@superserve/sdk)، وPython (superserve) [2]
- **المحاكاة الافتراضية (ادعاء الموقع):** آلات Firecracker الافتراضية المصغرة (microVMs) على خوادم معدنية مباشرة (bare-metal) مع تخزين NVMe [3]
- **تكاملات الوكلاء (حسب الموقع):** Claude Code، وCodex، وCursor، وLangChain، وOpenCode، وKilo Code، وHermes، وOpenClaw، وAgno [3]
- **حالة الامتثال (ادعاء الموقع):** يصرح بالتوافق مع HIPAA؛ وشهادة SOC 2 Type II قيد التدقيق (بتاريخ 2026-12-23) [3]
- **الموقع الإلكتروني:** https://www.superserve.ai/ [3]

## نظرة عامة ونطاق المصدر المفتوح

**Superserve** هي منصة سحابية للبيئات المعزولة (Sandbox) مصممة لوكلاء الذكاء الاصطناعي (AI) طويلي التشغيل الذين يحتاجون إلى بيئات مستمرة عبر الجولات الحوارية أو الأيام أو الأسابيع.[3] ووفقاً للموقع الإلكتروني للمشروع وإدراجاته في أدلة المنتجات، تعمل كل بيئة معزولة بوصفها **آلة Firecracker افتراضية مصغرة (Firecracker microVM)** (وهي تقنية محاكاة افتراضية خفيفة الوزن) على خوادم معدنية مباشرة (bare-metal) مدعومة بوحدات تخزين NVMe، مما يعزلها عن البيئات المعزولة الأخرى وعن الجهاز المحلي للمطور.[3][7]

يُظهر فحص المستودع العام على GitHub (`superserve-ai/superserve`، الذي أُنشئ في 10 أكتوبر 2025؛ وحصد 533 نجمة و63 تفريعاً حتى 23 ديسمبر 2026) تمييزاً مهماً في النطاق:[1][2] - **ما هو مفتوح المصدر (Apache-2.0)**: يحتوي المجلد `packages/` على `cli` (`@superserve/cli`)، و`mcp` (`@superserve/mcp`)، و`python-sdk` (`superserve`، يتطلب Python >=3.9)، و`sdk` (`@superserve/sdk`)، و`ui`، و`tailwind-config`، و`typescript-config`؛ ويحتوي المجلد `apps/` على `console` (لوحة تحكم مبنية بإطار Next.js 16)، و`mcp`، و`ui-docs`؛ بالإضافة إلى المجلد `docs/` (بواسطة Mintlify) واختبارات شاملة من الطرف إلى الطرف، وتُدار جميعها باستخدام مساحات عمل Bun وTurborepo وuv.[1][2] وبالمثل، ينص موقع المشروع على أن "حزم SDK للغتي TypeScript وPython، وواجهة سطر الأوامر (CLI)، وخادم MCP متاحة على GitHub بموجب رخصة Apache-2.0."[3] - **ما لا يتضمنه المستودع العام**: لا يشتمل المستودع على مراقب الأجهزة الافتراضية (hypervisor) لآلات Firecracker المصغرة المستضافة ولا على بيئة تشغيل خادم مستوى التحكم (control-plane).[1] وبالنسبة للبنية التحتية الخاصة، يعرض الموقع خيار **"النشر في سحابتك الخاصة الافتراضية (Deploy in your own VPC)"** عبر AWS أو GCP أو Azure لمجموعة صغيرة من الشركاء الأوائل، بدلاً من توفير وثائق استضافة ذاتية مفتوحة المصدر.[3]

## الميزات وخادم MCP وضوابط الأمان (ادعاءات المشروع)

وفقاً لموقع Superserve الإلكتروني وإعلانات المدونة وملخصات أدلة الطرف الثالث، توفر المنصة القدرات التالية:[3][4][6][7] - **الإيقاف المؤقت والاستئناف وتفريع اللقطات**: يعمل الإيقاف المؤقت على حفظ نقطة مرجعية (checkpoint) للذاكرة والعمليات الجارية وحالة نظام الملفات على القرص، ويوقف فوترة الحوسبة أثناء الخمول؛ وتؤدي الأوامر اللاحقة أو استدعاءات `connect()` إلى استئناف عمل البيئة المعزولة. وتتيح اللقطات (Snapshots) تفريع نسخ مستقلة من حالة مُعدّة ومشتركة لإجراء عمليات تشغيل متوازية أو تقييمات.[3][7] - **الشبكات القابلة للبرمجة**: تدعم قوائم السماح والحظر لحركة البيانات الصادرة (egress) بناءً على نطاقات CIDR وأسماء النطاقات، وتسجيل طلبات HTTP/HTTPS الصادرة (المسموح بها أو المحظورة أو الفاشلة)، وعناوين URL للمعاينة سواء كانت عامة أو محمية برموز وصول (tokens).[3][7] - **وسيط الأسرار (Secrets broker)**: تشير مدونة المشروع وأوصاف المتجر إلى أن مفاتيح واجهات برمجة التطبيقات (API keys) لا توضع مباشرة داخل البيئة المعزولة؛ وبدلاً من ذلك، تحتفظ متغيرات البيئة برموز وكيلة (proxy tokens)، ويجري تبديلها ببيانات الاعتماد الحقيقية عند حافة الشبكة فقط للمضيفين الصادرين المعتمدين، مع تدقيق سجلات الاستخدام.[4][7] - **الواجهات والتكاملات**: تدعم المنصة لغتي TypeScript وPython، وواجهة REST API، وواجهة سطر الأوامر (`superserve mcp serve`)، وحزمة `@superserve/mcp` (الموثقة في CorpusIQ لإعدادات MCP عبر الإدخال والإخراج القياسي stdio باستخدام المتغير `SUPERSERVE_API_KEY` أو تسجيل الدخول عبر CLI من خلال المسار `~/.superserve/config.json`).[3][6] وتصف منشورات المدونة المنشورة بين مايو ونوفمبر 2026 تكاملات مع تقييمات Harbor/Terminal-Bench، وCursor Cloud Agents، وPhaser، وClaude Managed Agents، وHermes، وOpenClaw.[4] - **بيانات التسعير والامتثال**: تصرح Superserve بأن بإمكان المستخدمين البدء بفترة تجريبية مجانية محدودة (دون الحاجة إلى بطاقة ائتمان)، مع خطط مدفوعة تبدأ من **20 دولاراً شهرياً** تشمل رصيد استخدام بقيمة 20 دولاراً، بالإضافة إلى فئتي Pro وEnterprise.[3] ويذكر موقعها الإلكتروني أنها **"متوافقة مع HIPAA"** مع كون شهادة **"SOC 2 Type II قيد التدقيق"**، ويوفر رابطاً إلى مركز الثقة (trust center).[3]

## إصدارات الحزم والمقارنات غير المتحقق منها

حتى 23 ديسمبر 2026، يُدرج الفرع الرئيسي (`main`) لمستودع GitHub كلاً من الحزمة `@superserve/sdk` بالإصدار **0.15.0**، وحزمة Python `superserve` بالإصدار **0.15.0**، والحزمة `@superserve/cli` بالإصدار **2.0.0**، والحزمة `@superserve/mcp` بالإصدار **0.8.0**.[1] وكان منشور مجتمعي سابق على منصة daily.dev (بتاريخ 14 مايو 2026) قد أشار إلى إصدار أقدم من حزمة SDK وهو `0.6.0`.[5]

تعرض الصفحة الرئيسية لموقع Superserve رسماً بيانياً لزمن استجابة بدء التشغيل منسوباً إلى **"ComputeSDK, Oct 23, 2026"** يُظهر الوسيط الزمني من استدعاء `create()` حتى تنفيذ الأمر الأول عبر 100 بيئة معزولة متزامنة (`0.41 ثانية` لمنصة Superserve، مقارنة بالقيم المدرجة لكل من Cloudflare بواقع `0.68 ثانية`، وVercel بواقع `0.72 ثانية`، وModal بواقع `1.07 ثانية`، وDaytona بواقع `1.09 ثانية`، وE2B بواقع `1.44 ثانية`، وGoogle Cloud Run بواقع `3.12 ثانية`).[3] ونظراً لعدم الاطلاع بشكل مستقل على منهجية اختبار ComputeSDK الأساسية أو تكوين العتاد أو مجموعة البيانات الخام والتحقق منها في هذه المراجعة، فإن هذه الأرقام مُسجلة حصراً بوصفها **ادعاءات معروضة من قِبل المشروع**، وليست تصنيفاً مستقلاً ومثبتاً للأداء.[3]

## القيود والعناصر غير المؤكدة

حتى 23 ديسمبر 2026، لم يتم تأكيد العناصر التالية في المصادر التي جرت مراجعتها:[1][3] - عمليات تدقيق أمني مستقلة من طرف ثالث لعزل البيئات المعزولة، أو مقاومة القنوات الجانبية (side-channel resistance)، أو استكمال شهادة SOC 2 Type II (المدرجة في الموقع على أنها "قيد التدقيق").[3] - جداول التسعير الكاملة لفئتي Pro وEnterprise، والحدود القصوى الدقيقة لرصيد الفترة التجريبية المجانية، وشروط اتفاقية مستوى الخدمة (SLA).[3] - إعادة إنتاج مستقلة أو منهجية خام وراء الرسم البياني لزمن الاستجابة المنسوب إلى ComputeSDK والمعروض على الصفحة الرئيسية لموقع Superserve.[3] - شفرة برمجية عامة للنشر الذاتي أو تعليمات لتشغيل الواجهة الخلفية لـ Firecracker خارج نطاق خدمة Superserve المُدارة أو خدمة VPC للشركاء الأوائل.[1][3]

## الأسئلة الشائعة

### هل الواجهة الخلفية الكاملة لمنصة Superserve مفتوحة المصدر؟

لا. يحتوي مستودع GitHub المرخص بموجب Apache-2.0 (superserve-ai/superserve) على حزم SDK للغتي TypeScript وPython، وواجهة سطر الأوامر (CLI)، وخادم MCP، ووحدة تحكم Next.js، وحزم واجهة المستخدم، والوثائق، والاختبارات. أما بيئة تشغيل آلات Firecracker المصغرة المستضافة ومستوى التحكم فليسا مدرجين في ذلك المستودع؛ ويُقدم الاستخدام عبر السحابة الخاصة من خلال برنامج تهيئة VPC للشركاء الأوائل. [1][2][3]

### ما هي لغات حزم تطوير البرمجيات (SDK) والأدوات التي توفرها Superserve؟

يتضمن المستودع كلاً من TypeScript (@superserve/sdk 0.15.0)، وPython (superserve 0.15.0، ويتطلب Python 3.9 أو أحدث)، وواجهة سطر أوامر (@superserve/cli 2.0.0)، وخادم MCP (@superserve/mcp 0.8.0)، وواجهة برمجة تطبيقات REST API. [1][2][3]

### كيف يعمل وسيط الأسرار في Superserve وفقاً لمواد المشروع؟

وفقاً لمدونة Superserve وإدراجها في المتجر، لا تُخزن مفاتيح API مباشرة داخل البيئة المعزولة. إذ تحتفظ متغيرات البيئة برموز وكيلة (proxy tokens)، وتقوم المنصة بتبديلها ببيانات الاعتماد الحقيقية عند حافة الشبكة فقط للمضيفين الصادرين المعتمدين مع تسجيل حركة الاستخدام. [4][7]

### هل جرى التحقق بشكل مستقل من أن Superserve أسرع من E2B أو Modal أو Daytona؟

تستشهد الصفحة الرئيسية لموقع Superserve برسم بياني من ComputeSDK مؤرخ في 23 أكتوبر 2026 يُدرج وسيط زمن بدء تشغيل يبلغ 0.41 ثانية لعدد 100 بيئة معزولة متزامنة. ونظراً لعدم التحقق بشكل مستقل من منهجية الاختبار الأساسية والبيانات الخام في المصادر المراجعة، فإنه لا يوجد تأكيد مستقل على أن Superserve أسرع من المنصات المنافسة. [3]

### ما هي تفاصيل التسعير والامتثال التي تصرح بها Superserve؟

يُدرج موقعها الإلكتروني فترة تجريبية مجانية محدودة لا تتطلب بطاقة ائتمان، وخططاً مدفوعة تبدأ من 20 دولاراً شهرياً (تشمل رصيد استخدام بقيمة 20 دولاراً)، مع فئتي Pro وEnterprise للبيئات المعزولة الأكبر حجماً. كما يصرح الموقع بأنها متوافقة مع معيار HIPAA وأن شهادة SOC 2 Type II قيد التدقيق حالياً. [3]

## جمل قابلة للاقتباس

- يخضع مستودع GitHub المسمى superserve-ai/superserve لرخصة Apache-2.0، ويوزع حزم SDK للغتي TypeScript (@superserve/sdk 0.15.0) وPython (superserve 0.15.0، للإصدارات >=3.9)، وحزمة @superserve/cli (2.0.0)، وحزمة @superserve/mcp (0.8.0)، وواجهة مستخدم وحدة التحكم، والوثائق، ولا يشمل بيئة تشغيل خادم Firecracker المستضافة. [1][2]
- تصف Superserve بيئاتها المعزولة بأنها آلات Firecracker افتراضية مصغرة تدعم الإيقاف المؤقت والاستئناف (مع حفظ الذاكرة والعمليات والقرص)، وتفريع اللقطات، وقواعد حركة البيانات الصادرة حسب نطاقات CIDR وأسماء النطاقات، وتسجيل الطلبات، وتبديل بيانات الاعتماد عند حافة الشبكة. [3][4][7]
- يذكر موقع Superserve الإلكتروني أن الخطط المدفوعة تبدأ من 20 دولاراً شهرياً (متضمنة رصيد استخدام بقيمة 20 دولاراً)، وأن النشر في السحابة الخاصة يتم عبر تهيئة VPC للشركاء الأوائل على AWS وGCP وAzure، كما يدعي التوافق مع HIPAA وكون شهادة SOC 2 Type II قيد التدقيق. [3]
- تعرض الصفحة الرئيسية لموقع Superserve رسماً بيانياً لزمن استجابة بدء التشغيل منسوباً إلى ComputeSDK (بتاريخ 23 أكتوبر 2026) يُدرج زمن 0.41 ثانية لمنصة Superserve، إلا أنه لم تتم مراجعة المنهجية الخام أو التحقق المستقل. [3]
- يوثق موقع CorpusIQ تهيئة حزمة @superserve/mcp عبر المتغير SUPERSERVE_API_KEY أو تسجيل الدخول بواسطة واجهة سطر الأوامر (~/.superserve/config.json) باستخدام نقل الإدخال والإخراج القياسي (stdio). [6]

## الجدول الزمني

- 2025-10-10: إنشاء المستودع العام superserve-ai/superserve على منصة GitHub. [1]
- 2026-05-14: منصة daily.dev تستعرض المستودع، مشيرة إلى إصدار أقدم من حزمة SDK وهو 0.6.0. [5]
- 2026-06-19: منصة Superserve تنشر تدوينة تقدم فيها ميزة تبديل بيانات الاعتماد عند الحافة Superserve Secrets (عقب تدوينة نُشرت في 12 يونيو حول التكامل مع Claude Managed Agents). [4]
- 2026-10-01: منصة Superserve تنشر تدوينة تكامل حول تشغيل Cursor Cloud Agents على بيئات Superserve المعزولة. [4]
- 2026-11-04: منصة Superserve تنشر دليلاً حول تشغيل تقييمات Harbor وTerminal-Bench في بيئات سحابية معزولة متوازية. [4]
- 2026-12-22: دفع أحدث إيداع (commit) إلى الفرع الرئيسي لمستودع superserve-ai/superserve (رُصد في 23 ديسمبر 2026). [1]

## المصادر

1. superserve-ai/superserve: Sandbox infrastructure for AI Agents. GitHub / Superserve. https://github.com/superserve-ai/superserve (تم التحقق 2026-12-23; tier 3: official site)
2. Superserve README.md. GitHub / Superserve. https://raw.githubusercontent.com/superserve-ai/superserve/main/README.md (تم التحقق 2026-12-23; tier 3: official site)
3. Superserve | Virtual machines for long-running agents. Superserve. https://www.superserve.ai/ (تم التحقق 2026-12-23; tier 3: official site)
4. Blog | Superserve - Virtual machines for long-horizon agents. Superserve. https://www.superserve.ai/blog/ (تم التحقق 2026-12-23; tier 3: official site)
5. GitHub - superserve-ai/superserve: Sandbox infrastructure for AI Agents. daily.dev. نُشر 2026-05-14. https://daily.dev/posts/yba8xuinv (تم التحقق 2026-12-23; tier 2: academic or news)
6. Superserve MCP - Sandbox Infrastructure for AI Agents. CorpusIQ Docs. https://www.corpusiq.io/docs/hermes/mcp/servers/external/superserve-mcp (تم التحقق 2026-12-23; tier 2: academic or news)
7. Superserve: Firecracker VM Sandboxes for AI Agents, Pricing. The AI Agent Marketplace. https://theaiagentmarketplace.ai/launches/superserve (تم التحقق 2026-12-23; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Superserve." الإصدار 1270dee3, 2026-12-23. https://mimirwiki.com/ar/wiki/superserve
---

Canonical page: [https://mimirwiki.com/ar/wiki/superserve](https://mimirwiki.com/ar/wiki/superserve)
