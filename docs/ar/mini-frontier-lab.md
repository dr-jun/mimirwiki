---
title: "Mini-Frontier-Lab"
subtitle: "معيار بحثي لتقييم قدرة وكلاء الذكاء الاصطناعي على إجراء أبحاث نماذج اللغة وتدريبها بصورة مستقلة"
canonical_url: https://mimirwiki.com/ar/wiki/mini-frontier-lab
language: ar
page_class: entity
revision_sha256: 42209822314a27531c9eb8ee7017da58867b6e55772e676b1cac141f1a8844ee
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/ar/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/ar/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/ar/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  es: https://mimirwiki.com/es/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/ar/wiki/mini-frontier-lab](https://mimirwiki.com/ar/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Mini-Frontier-Lab (MFL) معيار أصدرته ميتا بالتعاون مع باحثين جامعيين في ديسمبر 2026. يختبر وكلاء الذكاء الاصطناعي في 29 مهمة بحثية مفتوحة في نماذج اللغة الكبيرة على عقدة بثماني وحدات معالجة رسومية، وفي تقييمات متسلسلة تشمل دورة كاملة من خمس مهام تبدأ بأوزان عشوائية وتنتهي بنموذج محادثة. وبين ثمانية نماذج متقدمة، بلغ أعلى معدل لبلوغ عتبة أداء الخبراء البشريين من محاولة واحدة (pass@1) 3.4%.

Mini-Frontier-Lab (MFL) هو معيار بحثي مفتوح المصدر أصدره في ديسمبر 2026 باحثون من Meta FAIR وMeta TBD وجامعة ستانفورد وجامعة كاليفورنيا في بيركلي وجامعة برينستون وجامعة واشنطن، لتقييم قدرة وكلاء الذكاء الاصطناعي على أتمتة أبحاث نماذج اللغة الكبيرة (LLM) وتدريبها. ويضم 29 مهمة طويلة الأمد تُنفَّذ على عقدة حوسبة مزودة بثماني وحدات معالجة رسومية، إلى جانب تقييمات تربط عدة مهام على التوالي.

**يُعرف أيضاً بـ:** MFL

## حقائق أساسية

- **المهام الفردية:** 29 مهمة بحثية مفتوحة في نماذج اللغة الكبيرة [1]
- **سلسلة الدورة الكاملة:** 5 مهام متسلسلة (54 ساعة عمل للوكيل على 8 وحدات H200) [1]
- **أعلى معدل pass@1:** 3.4% (Fable 5.2، تجربتان من أصل 58) (بتاريخ 2026-12-07) [1]
- **ترخيص البرمجيات:** ترخيص MIT [3]

## معلومات أساسية

- **الاسم الكامل:** Mini-Frontier-Lab (MFL) [1]
- **تاريخ الإصدار:** ديسمبر 2026 [1]
- **الجهات التي ينتمي إليها المؤلفون:** Meta FAIR، وMeta TBD، وجامعة ستانفورد، وجامعة كاليفورنيا في بيركلي، وجامعة برينستون، وجامعة واشنطن (UW) [1]
- **عدد المهام:** 29 مهمة فردية، إضافة إلى مجموعات من المهام المتسلسلة [1]
- **بيئة الحوسبة:** عقدة واحدة بثماني وحدات معالجة رسومية من طراز H100 أو H200، من 3 إلى 14 ساعة، دون اتصال بالشبكة [1]
- **إصدار الحزمة:** 0.2.0 (Python 3.12 أو أحدث، Harbor) (بتاريخ 2026-12-07) [6]
- **الترخيص:** ترخيص MIT [3]
- **المستودع:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## هدف Mini-Frontier-Lab ونطاق التحسين الذاتي التكراري

قُدِّم معيار Mini-Frontier-Lab (MFL) في تقرير تقني صدر في ديسمبر 2026 وأعدّه فريق بقيادة جيا تشنغ تشو (Jiacheng Zhu) وبمشاركة باحثين من Meta FAIR وMeta TBD وجامعة ستانفورد وجامعة كاليفورنيا في بيركلي وجامعة برينستون وجامعة واشنطن.[1] يقيس المعيار قدرات التحسين الذاتي التكراري (RSI) باختبار ما إذا كان بإمكان وكلاء الذكاء الاصطناعي المستقلين تنفيذ سير عمل واقعي لأبحاث نماذج اللغة المتقدمة، بدلاً من الاكتفاء بتجارب مبسطة محدودة النطاق.[1]

تُوزَّع الشيفرة البرمجية للمعيار وإطار التقييم عبر GitHub بترخيص MIT، ضمن الحزمة `mini-frontier-lab` بالإصدار 0.2.0. وتتطلب الحزمة Python 3.12 أو أحدث، وتتكامل مع Harbor لتشغيل التجارب واحتساب درجاتها.[2][3][6]

## المهام الفردية الـ29 في Mini-Frontier-Lab وعتبة Frontier

يضم Mini-Frontier-Lab في مجلد `tasks` المتاح للعموم 29 مهمة مفتوحة طويلة الأمد تغطي خمسة أنماط لتدريب نماذج اللغة الكبيرة (التدريب المسبق، والتدريب الوسيط، والضبط الدقيق الخاضع للإشراف، والتعلم المعزز، والمواءمة)، وأربع فئات للعمل (النموذج، والبيانات، والنظام، والاستدلال).[1][4] تُنفَّذ كل مهمة دون اتصال بالشبكة على عقدة واحدة مزودة بثماني وحدات معالجة رسومية من طراز H100 أو H200، وتستغرق من 3 إلى 14 ساعة. وتتطلب من الوكلاء كتابة الشيفرة، وتوليد البيانات أو معالجتها، وبدء عمليات التدريب ومراقبتها، وتقييم حالات النموذج المحفوظة عند نقاط التحقق.[1]

لكل مهمة فردية عتبة أداء للخبراء البشريين تسمى عتبة Frontier، وتدعمها خطوات مرجعية قابلة لإعادة التنفيذ تثبت إمكانية بلوغها.[1] يُقيَّم الوكلاء بمعدل بلوغ عتبة Frontier (pass@1، أي نسبة التجارب التي تبلغ العتبة من محاولة واحدة)، وبمتوسط درجة Frontier الذي يقيس مقدار التقدم من خط الأساس نحو العتبة.[1]

## تقييمات البيئات المتسلسلة في Mini-Frontier-Lab

لمحاكاة دورة البحث والتطوير من بدايتها إلى نهايتها، يقدم Mini-Frontier-Lab تقييمات عبر بيئات متسلسلة، ينشرها في مجلد `chains`، بحيث تصبح مخرجات الوكيل من إحدى المهام مدخلات بدء المهمة التالية.[1][5] في سلسلة الدورة الكاملة، ينفّذ الوكيل خمس مهام من أصل 29 بالتتابع: التدريب المسبق، والتدريب الوسيط، والضبط الدقيق الخاضع للإشراف (SFT)، والتعلم المعزز (RL)، والتعلم المعزز من التغذية الراجعة البشرية (RLHF). ويستغرق التنفيذ 54 ساعة عمل للوكيل على عقدة مزودة بثماني وحدات H200 لتدريب نموذج لغة يبدأ بأوزان عشوائية.[1]

تُقيَّم حالات النموذج عند نقاط التحقق في الدورة الكاملة باستخدام مؤشر mini-AA عبر ستة اختبارات ومقاييس مخصصة للتقييم: GSM8K، وIFEval بالمعيار الصارم، وHumanEval بمقياس pass@1، ومعدل الفوز في المحادثة أمام SmolLM2-360M-Instruct، ومهام سطر الأوامر في TB-Lite، وعدد البتات لكل بايت على نص مخصص للتقييم.[1] وتربط مهمة مركّبة منفصلة جلسة بناء واحدة مدتها خمس ساعات على ثماني وحدات H100 بأربعة مجالات متوازية لمرحلة ما بعد التدريب: الخدمات المصرفية، والأتمتة، وسطر الأوامر، وهندسة البرمجيات (SWE).[1]

## نتائج التقييم الأولية لمعيار Mini-Frontier-Lab وحدوده

في التقرير التقني الصادر في ديسمبر 2026، قيّم المؤلفون ثمانية نماذج متقدمة باستخدام Mini-Frontier-Lab، هي Fable 5.2 وgpt-6-2-astra وOpus 5.5 وGPT-6.1 Sol وgpt-6-astra وGemini 4 Carbon وGemini 3.8 Flash وGrok 4.7.[1] كان بلوغ عتبة Frontier لأداء الخبراء البشريين نادراً. وحقق Fable 5.2 أعلى معدل لبلوغ العتبة من محاولة واحدة (pass@1)، وهو 3.4% (تجربتان من أصل 58)، بينما سجل كل من gpt-6-2-astra وOpus 5.5 وGPT-6.1 Sol نسبة 1.7%، وسجلت النماذج الأربعة الأخرى 0.0%.[1]

حتى أقوى الوكلاء سدّوا في المتوسط أقل من نصف الفجوة بين مستويات الأداء الأساسية للمهام وعتبة Frontier، ومالوا إلى تكرار المحاولات ضمن النهج الذي اتبعوه في البداية.[1] وأشار المؤلفون إلى أن اختلاف فئات العتاد في الأجهزة المضيفة قد يؤدي إلى تفاوت الدرجات بين الأجهزة، وخلصوا إلى أن فجوة كبيرة لا تزال تفصل وكلاء الذكاء الاصطناعي الحاليين عن التحسين الذاتي التكراري الكامل.[1]

## الأسئلة الشائعة

### ما الفرق بين المهام الفردية في Mini-Frontier-Lab وتقييم الدورة الكاملة؟

تقيّم المهام الفردية أداء الوكيل في مسألة بحثية واحدة مستقلة، خلال 3 إلى 14 ساعة على ثماني وحدات معالجة رسومية، قياساً إلى عتبة Frontier لأداء الخبراء البشريين. أما تقييم الدورة الكاملة فيربط خمس مهام على التوالي (التدريب المسبق، والتدريب الوسيط، وSFT، وRL، وRLHF) خلال 54 ساعة عمل للوكيل. وتبدأ كل مرحلة من حالة النموذج المحفوظة في المرحلة السابقة، لتدريب نموذج لغة يبدأ بأوزان عشوائية. [1]

### ما أعلى معدل نجاح من محاولة واحدة أورده التقرير؟

من بين النماذج المتقدمة الثمانية التي قيّمها المؤلفون، حقق Fable 5.2 أعلى معدل لبلوغ عتبة Frontier من محاولة واحدة (pass@1)، إذ بلغها في تجربتين من أصل 58، بنسبة 3.4%. [1]

### ما بيئة العتاد والبرمجيات التي يستخدمها Mini-Frontier-Lab؟

تُنفَّذ المهام دون اتصال بالشبكة على عقدة مزودة بثماني وحدات معالجة رسومية من طراز H100 أو H200. ويُتاح المستودع مفتوح المصدر بترخيص MIT، ويتطلب Python 3.12 أو أحدث، ويستخدم Harbor لتشغيل التقييمات واحتساب درجاتها. [1][3][6]

### كيف يُقيَّم النموذج النهائي في سلسلة الدورة الكاملة؟

تُقيَّم حالات النموذج المحفوظة عند نقاط التحقق النهائية باستخدام مؤشر mini-AA، الذي يجمع ستة اختبارات ومقاييس مخصصة للتقييم: GSM8K، وIFEval بالمعيار الصارم، وHumanEval بمقياس pass@1، ومعدل الفوز في المحادثة أمام SmolLM2-360M-Instruct، ومهام سطر الأوامر في TB-Lite، وعدد البتات لكل بايت على نص مخصص للتقييم. [1]

## جمل قابلة للاقتباس

- يتألف Mini-Frontier-Lab من 29 مهمة بحثية مفتوحة طويلة الأمد في نماذج اللغة الكبيرة، تُنفَّذ دون اتصال بالشبكة على عقدة مزودة بثماني وحدات معالجة رسومية، وتستغرق كل منها من 3 إلى 14 ساعة. [1][4]
- تربط سلسلة الدورة الكاملة في Mini-Frontier-Lab خمس مهام (التدريب المسبق، والتدريب الوسيط، وSFT، وRL، وRLHF) تُنفَّذ خلال 54 ساعة عمل للوكيل على ثماني وحدات H200 لتدريب نموذج لغة كبير يبدأ بأوزان عشوائية. [1][5]
- من بين ثمانية نماذج متقدمة اختُبرت في تقرير ديسمبر 2026، حقق Fable 5.2 أعلى معدل لبلوغ عتبة Frontier لأداء الخبراء البشريين من محاولة واحدة (pass@1)، وبلغ 3.4% (تجربتان من أصل 58). [1]
- أُتيح المستودع الرسمي لـMini-Frontier-Lab بترخيص MIT، ويستخدم Python 3.12 أو أحدث مع Harbor (إصدار الحزمة 0.2.0). [2][3][6]

## الجدول الزمني

- 2026-12: أصدر باحثون من Meta FAIR وMeta TBD وعدة جامعات التقرير التقني لـMini-Frontier-Lab، ونشروا المستودع على GitHub بترخيص MIT (الإصدار 0.2.0). [1][2][3][6]

## المصادر

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. نُشر 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (تم التحقق 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). نُشر 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (تم التحقق 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). نُشر 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (تم التحقق 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). نُشر 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (تم التحقق 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). نُشر 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (تم التحقق 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). نُشر 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (تم التحقق 2026-12-07; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Mini-Frontier-Lab." الإصدار 42209822, 2026-12-07. https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/ar/wiki/mini-frontier-lab](https://mimirwiki.com/ar/wiki/mini-frontier-lab)
