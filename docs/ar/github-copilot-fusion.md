---
title: "GitHub Copilot Fusion"
subtitle: "ميزة توجيه نماذج الذكاء الاصطناعي وتنسيقها خطوة بخطوة في GitHub Copilot"
canonical_url: https://mimirwiki.com/ar/wiki/github-copilot-fusion
language: ar
page_class: entity
revision_sha256: 30bc6006d26bb4af40e631f76135ea39b056748214e7a4ee5c4c2d2a1579d702
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/ar/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/ar/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/ar/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  ru: https://mimirwiki.com/ru/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/ar/wiki/github-copilot-fusion](https://mimirwiki.com/ar/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> تطوّرت Copilot Fusion من المعاينة البحثية Project HydraFusion لدى GitHub، وأصبحت متاحة على نطاق عام في جميع خطط Copilot بتاريخ 7 ديسمبر 2026. وتستبدل الميزة الاختيار الثابت لنموذج واحد بمستويات جهد يختارها المستخدم: Standard أو High أو Max (إضافةً إلى وضع Fusion Fast التلقائي في المحادثة المضمنة داخل VS Code). وأفادت GitHub بأن Copilot Fusion Max احتل المرتبة الأولى في مؤشر Artificial Analysis Coding Agent Index بنحو ثلث تكلفة المهمة مقارنةً بـ Claude Code مع Opus 5.5 (max)، وحقق نسبة حل بلغت 71.2% في اختبار Terminal-Bench 4.1 ضمن شروط التقييم التي نشرتها GitHub.

تُعد GitHub Copilot Fusion ميزة لتوجيه النماذج المتعددة وتنسيقها في GitHub Copilot، تختار تلقائيًا نموذج الذكاء الاصطناعي وسير العمل ومستوى الاستدلال لكل دورة في مهام البرمجة الوكيلة استنادًا إلى مستوى الجهد الذي يحدده المستخدم.

**يُعرف أيضاً بـ:** Copilot Fusion, Project HydraFusion

## حقائق أساسية

- **المطوّر:** GitHub [1]
- **التوفر العام:** 7 ديسمبر 2026 (جميع خطط GitHub Copilot) [1]
- **المستويات القابلة للاختيار:** Fusion Standard وFusion High وFusion Max [2]
- **الاسم الرمزي السابق:** Project HydraFusion (معاينة في 28 أكتوبر 2026) [1]
- **المعيار المعلن:** 71.2% في Terminal-Bench 4.1 (تقييم GitHub) [1]

## معلومات أساسية

- **المطوّر:** GitHub [1]
- **المنتج الرئيسي:** GitHub Copilot [2]
- **تاريخ الإطلاق العام:** 7 ديسمبر 2026 [1]
- **التوفر:** جميع خطط GitHub Copilot [1]
- **مستويات الجهد:** Standard وHigh وMax (+ وضع Fast داخلي) [2]
- **النماذج المحلية في المعاينة:** MAI Code 1.1 Flash وQwen3.8 Flash Next [2]

## توجيه النماذج في كل دورة مقارنةً باختيار نموذج ثابت

نشأت ميزة GitHub Copilot Fusion من مشروع Project HydraFusion، ودخلت مرحلة المعاينة في 28 أكتوبر 2026، ثم توسّعت في 17 نوفمبر 2026، ووصلت إلى التوفر العام في جميع خطط GitHub Copilot في 7 ديسمبر 2026 [1][3][4].

على خلاف اختيار نموذج ذكاء اصطناعي واحد ثابت يدويًا للجلسة بأكملها، تقيّم Copilot Fusion كل دورة من مهمة البرمجة (مثل قراءة ملف، أو تشغيل الاختبارات، أو إصلاح استيراد، أو حل خلل معماري معقّد) وتوجّهها ديناميكيًا إلى النموذج وسير العمل وعمق الاستدلال المناسب، بحيث لا تتحمل الخطوات الروتينية تكلفة النماذج المتقدمة بينما تحصل الخطوات الحرجة على استدلال أقوى [1][2].

## مستويات الجهد ودعم النماذج المحلية

يختار المستخدمون مستوى جهد من منتقي النماذج بدلًا من تحديد نموذج أساسي بعينه [2][5]:

- **Fusion Standard**: يوازن بين التكلفة والجودة وزمن الاستجابة للمهام اليومية عبر اختيار نموذج واحد لكل مهمة [2].
- **Fusion High**: يوفر تنسيقًا متوازنًا لعدة نماذج مع توفير معتدل في الرموز للمهام الكبيرة والمحددة النطاق مثل إصلاح الأخطاء المعقدة أو التعديلات متعددة الملفات [2].
- **Fusion Max**: يمنح الأولوية للقدرات المتقدمة مع مراعاة كفاءة الرموز للمهام التي تتطلب استدلالًا عميقًا؛ ويعتمد توفره على تفعيل النماذج الأساسية المطلوبة ضمن سياسة المؤسسة [2][6].
- **Fusion Fast**: مستوى داخلي غير قابل للاختيار يُستخدم تلقائيًا في المحادثة المضمنة داخل Visual Studio Code عند الحاجة إلى زمن استجابة منخفض [2].

في المعاينة العامة على أجهزة Windows المدعومة، يمكن للمستخدمين الذين يثبّتون نماذج محلية مثل MAI Code 1.1 Flash أو Qwen3.8 Flash Next السماح لمستوى Fusion Standard بتوجيه الدورات المناسبة محليًا [2].

## الاختبارات المعيارية ومقارنات التكلفة المعلنة من GitHub

في منشور الإطلاق بتاريخ 7 ديسمبر 2026، أفادت GitHub بأن Copilot Fusion Max جاء في المرتبة الأولى في مؤشر Artificial Analysis Coding Agent Index بنحو ثلث التكلفة لكل مهمة مقارنةً بـ Claude Code الذي يشغّل Claude Opus 5.5 (max) [1].

كما أشارت GitHub إلى أن Copilot Fusion Max حقق نسبة حل بلغت 71.2% في Terminal-Bench 4.1، متقدمًا بمقدار 5.4 نقاط مئوية على Claude Opus 5.5 وFable 5.2، مع تكلفة أقل بنسبة 88% من Fable 5.2 وبنسبة 57% من Opus 5.5 ضمن إعداد التقييم المنشور [1].

## القيود التشغيلية والعوامل الواقعية غير المؤكدة

تشير وثائق GitHub Docs إلى أن مستوى Fusion Max قد لا يكون متاحًا إذا عطّلت المؤسسة أي نموذج أساسي مطلوب لهذا المستوى [2][6]. وحتى 9 ديسمبر 2026، لا تزال إعادة التحقق المستقلة من جهات خارجية لنتائج المعايير المعلنة من GitHub، وجودة الشيفرة في مستودعات محددة، والتكلفة الفعلية وزمن الاستجابة عبر أنماط محادثة وإعدادات سياسات نماذج متنوعة غير مؤكدة [1][2].

## الأسئلة الشائعة

### كيف تختلف GitHub Copilot Fusion عن اختيار نموذج واحد؟

بدلًا من إرسال كل مطالبة في الجلسة إلى نموذج ثابت واحد، تتيح Copilot Fusion اختيار مستوى جهد (Standard أو High أو Max) وتوجّه تلقائيًا كل دورة في مهمة البرمجة إلى النموذج وسير العمل المناسبين. [1][2]

### ما خطط GitHub Copilot التي تتضمن Copilot Fusion؟

أعلنت GitHub في 7 ديسمبر 2026 أن Copilot Fusion متاحة بشكل عام في جميع خطط GitHub Copilot، مع مراعاة سياسات المؤسسة للوصول إلى النماذج في مستويات محددة مثل Fusion Max. [1][2]

### ما مستويات الجهد المتوفرة في Copilot Fusion؟

يمكن للمستخدمين اختيار Fusion Standard (توازن يومي) أو Fusion High (مهام معقدة محددة النطاق أو متعددة الملفات) أو Fusion Max (أعمق استدلال للنماذج المتقدمة). أما Fusion Fast فهو وضع تلقائي غير قابل للاختيار يُستخدم في المحادثة المضمنة في VS Code. [2]

### هل تدعم Copilot Fusion النماذج المحلية؟

في المعاينة العامة على أجهزة Windows المدعومة، يمكن اختيار النماذج المثبتة محليًا مثل MAI Code 1.1 Flash أو Qwen3.8 Flash Next تلقائيًا بواسطة Fusion Standard عند الحاجة. [2]

## جمل قابلة للاقتباس

- تطورت GitHub Copilot Fusion من Project HydraFusion ووصلت إلى التوفر العام في جميع خطط GitHub Copilot في 7 ديسمبر 2026. [1]
- تتيح Copilot Fusion للمستخدمين اختيار مستويات الجهد Standard أو High أو Max (إضافةً إلى وضع Fusion Fast التلقائي في المحادثة المضمنة في VS Code) مع توجيه ديناميكي للنماذج وسير العمل في كل دورة. [1][2][5]
- أفادت GitHub بأن Copilot Fusion Max احتل المرتبة الأولى في Artificial Analysis Coding Agent Index بنحو ثلث تكلفة Claude Code مع Opus 5.5 (max) وحقق نسبة حل 71.2% في Terminal-Bench 4.1. [1]
- في المعاينة العامة، يمكن لمستوى Fusion Standard استخدام نماذج محلية مثل MAI Code 1.1 Flash أو Qwen3.8 Flash Next عند الاقتضاء، بينما تحكم سياسات النماذج المؤسسية توفر Fusion Max. [2][6]

## الجدول الزمني

- 2026-10-28: قدّمت GitHub التوجيه والتنسيق الأولي للنماذج في Copilot Fusion عبر معاينة في سجل التغييرات. [4]
- 2026-11-17: وسّعت GitHub توفر معاينة Copilot Fusion والنماذج المدعومة وتحديثات الاختبارات المعيارية. [3]
- 2026-12-07: أعلنت GitHub التوفر العام لـ Copilot Fusion في جميع خطط Copilot إلى جانب نتائج Terminal-Bench 4.1 وArtificial Analysis. [1][2]

## المصادر

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. نُشر 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (تم التحقق 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. نُشر 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (تم التحقق 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. نُشر 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (تم التحقق 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. نُشر 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (تم التحقق 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. نُشر 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (تم التحقق 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. نُشر 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (تم التحقق 2026-12-09; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "GitHub Copilot Fusion." الإصدار 30bc6006, 2026-12-09. https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/ar/wiki/github-copilot-fusion](https://mimirwiki.com/ar/wiki/github-copilot-fusion)
