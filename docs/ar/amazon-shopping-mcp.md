---
title: "Amazon Shopping MCP"
subtitle: "بروتوكول تجارة بين الوكلاء يربط اكتشاف Instinct بخدمة Alexa for Shopping لإتمام الشراء"
canonical_url: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
language: ar
page_class: entity
revision_sha256: a4c9b1426f7d4b3cb83b9d5b324292601e47946d7243f8c39cdaf21b6344b51b
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/ar/wiki/amazon-shopping-mcp](https://mimirwiki.com/ar/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> متاح لجميع مستخدمي Instinct في الولايات المتحدة عبر iMessage وRCS دون الحاجة إلى ربط حساب أمازون، ويجمع التكامل بين السياق الشخصي لـ Instinct وكتالوج أمازون الذي يضم مئات الملايين من المنتجات. غير أن Instinct لا يستطيع إتمام عمليات الشراء، إذ ينتقل المستخدمون عبر رابط إحالة إلى Alexa for Shopping على موقع أمازون الإلكتروني أو تطبيقها لدراسة التفاصيل وإتمام الشراء. ووصفت TechCrunch هذه الخطوة بأنها تتناقض مع حظر أمازون لوكيل Muse التابع لـ Meta في سبتمبر 2026.

بروتوكول سياق النموذج للتسوق من أمازون (Shopping Model Context Protocol) هو تكامل تجاري بين الوكلاء أُطلق في 21 ديسمبر 2026، يتيح لمساعد ذكاء اصطناعي خارجي (يبدأ بـ Instinct) سحب توصيات منتجات مخصصة من Alexa for Shopping، مع بقاء تسجيل الدخول إلى الحساب وإتمام الشراء داخل أمازون.

**يُعرف أيضاً بـ:** بروتوكول سياق النموذج للتسوق من أمازون (Amazon Shopping Model Context Protocol), شراكة Amazon مع Instinct, Alexa for Shopping MCP

## حقائق أساسية

- **تاريخ الإطلاق:** 21 ديسمبر 2026 (الولايات المتحدة فقط) [1]
- **أول شريك:** Instinct (iMessage وRCS) [1]
- **الأساس البروتوكولي:** Shopping MCP (بروتوكول سياق النموذج) [1]
- **الحساب المطلوب:** لا للاكتشاف؛ نعم للشراء [1]
- **جهة إتمام الشراء:** Alexa for Shopping (تطبيق أمازون والموقع الإلكتروني) [2]

## معلومات أساسية

- **اسم التكامل:** Amazon Shopping MCP [1]
- **الجهة المشغِّلة:** أمازون (AI Commerce) [1]
- **أول وكيل خارجي:** Instinct (المؤسس: نوح شين (Noah Shinn)) [1]
- **تاريخ الإطلاق:** 21 ديسمبر 2026 [1]
- **القنوات:** iMessage وRCS (مستخدمو الولايات المتحدة) [1]
- **نطاق الكتالوج:** مئات الملايين من المنتجات [1]
- **جهة الإحالة:** Alexa for Shopping (التطبيق / الموقع) [2]
- **المعيار الأساسي:** بروتوكول سياق النموذج (Model Context Protocol) [6]

## نظرة عامة على Amazon Shopping MCP وإطلاق Instinct

في **21 ديسمبر 2026**، أعلنت **أمازون** عن شراكة مع مساعد الذكاء الاصطناعي الشخصي **Instinct** (الذي أسسه **نوح شين (Noah Shinn)**)، وهي أول اتفاقية معلنة تربط وكيلاً خارجياً بمتجر أمازون عبر **بروتوكول سياق النموذج للتسوق من أمازون (Shopping Model Context Protocol) (MCP)**.[1][2][3] **MCP** معيار مفتوح (تتولى صيانته مبادرة `modelcontextprotocol` مع إصدارات مواصفات مثل `2025-11-25`) مصمم لربط نماذج الذكاء الاصطناعي بالأدوات ومصادر البيانات الخارجية.[6][7][8]

وقال **إد بانتي (Ed Banti)**، نائب رئيس أمازون لوحدة AI Commerce، إن التكامل يتيح لـ**مستخدمي Instinct في الولايات المتحدة** عبر **iMessage وRCS** الحصول على توصيات مخصصة من **Alexa for Shopping** عبر كتالوج أمازون الذي يضم مئات الملايين من المنتجات.[1][5]

## سير عمل Amazon Shopping MCP ونموذج الإحالة

يفصل التكامل بين **اكتشاف المنتجات** و**إتمام الشراء**:[1][2]

| المرحلة | المنصة | هل يلزم حساب؟ |
| --- | --- | --- |
| الاكتشاف والتصفية | Instinct (iMessage / RCS) | لا يلزم إعداد أو تسجيل دخول إلى أمازون |
| البحث المعمق وسلة التسوق | Alexa for Shopping (تطبيق أمازون / الموقع) | اختياري حتى الشراء |
| إتمام الشراء النهائي | تطبيق أمازون / الموقع | نعم (تسجيل الدخول إلى حساب أمازون) |

وباستخدام أمثلة مثل أحذية الجري للماراثون ومكونات فطيرة التفاح المطابقة حسب الرمز البريدي، أوضحت أمازون أن Instinct يتذكر التفضيلات التي يذكرها المستخدم عبر المحادثات، ويحسّن الخيارات، ويمرر للمستخدم **رابط إحالة** لمتابعة العمل مع **Alexa for Shopping** على موقع أمازون الإلكتروني أو تطبيقها، لمراجعة المنتجات المكملة والأسعار وإتمام الشراء بأمان.[1][3]

## السياق الاستراتيجي لـ Amazon Shopping MCP

وصفت TechCrunch وThe Next Web نموذج Instinct بأنه نهج لتوليد العملاء المحتملين يتيح لأمازون المشاركة في التجارة القائمة على الوكلاء **وفق شروطها الخاصة**، دون التنازل عن التحكم في الشراء أو رسوم المعاملات.[2][3] وذكرت TechCrunch أن أمازون **حظرت وكيل التسوق Muse التابع لـ Meta** من منصتها التجارية في **سبتمبر 2026**، بعدما أشارت Meta إلى أن Muse قد تحصل على نسبة من المعاملات التي يتيحها الوكيل.[2][3]

لم **تُعلن** الشروط التجارية بين أمازون وInstinct.[2]

## بنود Amazon Shopping MCP غير المؤكدة

حتى 22 ديسمبر 2026، لم تكشف المصادر التي تمت مراجعتها عن **الشروط المالية أو اقتسام الإيرادات** في صفقة Instinct، ولا عن **المواصفات التقنية لواجهات البرمجة والمخططات** الخاصة بنقطة نهاية Shopping MCP المملوكة لأمازون، ولا عن **مواعيد التوسع الدولي** خارج الولايات المتحدة، ولا عن **الجداول الزمنية لإدراج وكلاء ذكاء اصطناعي خارجيين آخرين**، إذ لا تزال هذه البنود غير معلنة.[1][2]

## الأسئلة الشائعة

### ما هو Amazon Shopping MCP؟

هو تكامل تجاري بين الوكلاء مبني على مفهوم بروتوكول سياق النموذج (MCP)، يتيح لمساعدي الذكاء الاصطناعي الخارجيين مثل Instinct طلب توصيات منتجات مخصصة من أمازون عبر Alexa for Shopping. [1][3]

### هل يمكن للمستخدمين شراء المنتجات مباشرة داخل Instinct؟

لا. يتولى Instinct الاكتشاف والتوصيات، ثم يوفر رابطاً لمتابعة العمل مع Alexa for Shopping على تطبيق أمازون أو موقعها الإلكتروني لإتمام الشراء. [1][2]

### هل يحتاج مستخدمو Instinct إلى ربط حساب أمازون؟

لا يلزم أي حساب أو إعداد لاكتشاف توصيات أمازون داخل Instinct عبر iMessage أو RCS، غير أن تسجيل الدخول إلى حساب أمازون مطلوب لإتمام الشراء. [1][2]

### ما الفرق بين هذا وموقف أمازون من Muse التابع لـ Meta؟

ذكرت TechCrunch أن أمازون حظرت Muse التابع لـ Meta في سبتمبر 2026 وسط مخاوف من أن تحصل الوكلاء على نسبة من المعاملات، بينما يعيد Instinct المتسوقين إلى تطبيق أمازون أو موقعها لإتمام الشراء. [2][3]

### أين يتوفر تكامل Amazon وInstinct؟

عند الإطلاق في 21 ديسمبر 2026، يتوفر لجميع مستخدمي Instinct في الولايات المتحدة عبر iMessage وRCS. [1][5]

## جمل قابلة للاقتباس

- في 21 ديسمبر 2026، أبرمت أمازون شراكة مع Instinct عبر بروتوكول سياق النموذج للتسوق من أمازون (MCP) لتقديم توصيات تسوق بين الوكلاء. [1][3]
- الميزة متاحة لجميع مستخدمي Instinct في الولايات المتحدة عبر iMessage وRCS، دون الحاجة إلى ربط حساب أمازون لاكتشاف المنتجات. [1][5]
- لا يستطيع Instinct إتمام عمليات الشراء، إذ ينقر المستخدمون على رابط إحالة إلى Alexa for Shopping في تطبيق أمازون أو موقعها الإلكتروني لإتمام الشراء. [1][2]
- لم يُكشف عن الشروط التجارية لشراكة Amazon وInstinct. [2]
- حظرت أمازون سابقاً وكيل التسوق Muse التابع لـ Meta من منصتها التجارية في سبتمبر 2026. [2][3]

## الجدول الزمني

- 2026-09: تحظر أمازون وكيل التسوق Muse التابع لـ Meta من منصتها التجارية. [2]
- 2026-12-21: تطلق أمازون وInstinct توصيات التسوق عبر iMessage وRCS في الولايات المتحدة، مدعومة بـ Shopping MCP وAlexa for Shopping. [1][2]

## المصادر

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. نُشر 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (تم التحقق 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. نُشر 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (تم التحقق 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). نُشر 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (تم التحقق 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (تم التحقق 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). نُشر 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (تم التحقق 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (تم التحقق 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (تم التحقق 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (تم التحقق 2026-12-22; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Amazon Shopping MCP." الإصدار a4c9b142, 2026-12-22. https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/ar/wiki/amazon-shopping-mcp](https://mimirwiki.com/ar/wiki/amazon-shopping-mcp)
