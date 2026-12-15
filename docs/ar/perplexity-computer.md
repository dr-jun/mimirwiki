---
title: "Perplexity Computer"
subtitle: "مجموعة وكلاء ذكاء اصطناعي متعددة الخطوات من Perplexity تجمع بين التنفيذ السحابي والتشغيل المحلي عبر Portable Computer"
canonical_url: https://mimirwiki.com/ar/wiki/perplexity-computer
language: ar
page_class: entity
revision_sha256: 3f1c37a23ccdbbd109c0fb3497521cbae0028ed5fbde5fa2de628a170da31947
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/ar/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/ar/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/ar/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/ar/wiki/perplexity-computer](https://mimirwiki.com/ar/wiki/perplexity-computer)

# Perplexity Computer

> في ديسمبر 2026، نشرت NVIDIA مقالا على مدونتها الرسمية يوضح نشرها الداخلي لـ Perplexity Computer على بنية الحوسبة المسرعة من NVIDIA ونماذج Nemotron المفتوحة، مسجلة آلاف تسجيلات الموظفين خلال أربعة أيام. وبينما يوزع إصدار Perplexity Computer السحابي الاستعلامات المعقدة عبر عدة نماذج في مراكز البيانات، يعمل Portable Computer (الذي صدر لنظام Windows في 14 سبتمبر 2026) محليا مع طلب موافقة المستخدم قبل التصعيد إلى أكثر من 15 نموذجا سحابيا أو البحث على الويب.

Perplexity Computer هي سلسلة منتجات لوكلاء المهام بالذكاء الاصطناعي متعددة الخطوات طورتها شركة Perplexity، وتجمع بين البحث على الويب ومعالجة الملفات وسير العمل المرتبط بالتطبيقات. تضم المجموعة خدمة Perplexity Computer المستضافة سحابيا وإصدار Portable Computer، وهو وكيل سطح مكتب يعتمد التشغيل المحلي أولا ويشغل النماذج والتنسيق على أجهزة Windows وLinux المدعومة.

**يُعرف أيضاً بـ:** Perplexity Portable Computer, Portable Computer, بيربلكسيتي كمبيوتر

## حقائق أساسية

- **المطور:** Perplexity [1]
- **إصدارات المنتج:** Perplexity Computer (سحابي)؛ Portable Computer (محلي) [1]
- **دعم أنظمة التشغيل المحلية:** Windows وLinux (صدر Windows في 14 سبتمبر 2026) [2]
- **البنية العتادية:** وحدات معالجة الرسوميات السحابية من NVIDIA؛ وDGX Spark وRTX Spark وRTX GPUs (بتاريخ 2026-12-15) [5]
- **النماذج المحلية:** PPLX 27B وQwen 27B محليا؛ وتكامل مع Nemotron (بتاريخ 2026-12-15) [2]

## معلومات أساسية

- **مجموعة المنتجات:** Perplexity Computer [1]
- **المطور:** Perplexity [1]
- **الفئة:** وكيل مهام بالذكاء الاصطناعي متعدد الخطوات [1]
- **الإصدار المحلي:** Portable Computer (Windows وLinux) [2]
- **إطلاق Windows:** 14 سبتمبر 2026 [3]
- **التصعيد السحابي:** توجيه بموافقة المستخدم إلى أكثر من 15 نموذجا سحابيا [2]
- **شريك الحوسبة:** NVIDIA (Dynamo وFlashInfer وCuTeDSL وNemotron) [5]

## الوضع السحابي في Perplexity Computer مقابل التصميم المحلي أولا في Portable Computer

يوسع Perplexity Computer قدرات [Perplexity](https://mimirwiki.com/ar/wiki/perplexity) من البحث أحادي الخطوة إلى وكلاء مهام متعددي الخطوات قادرين على تنسيق البحث على الويب والملفات المحلية والتطبيقات المتصلة وسير العمل المجدول.[1][2] وتقسم بنيته معالجة البيانات بين التنفيذ المستضاف سحابيا وإصدار **Portable Computer** الذي يعتمد التشغيل المحلي أولا (وقد أطلق لنظام Windows في 14 سبتمبر 2026 إلى جانب دعم Linux).[2][3][6]

| البعد | Perplexity Computer (سحابي) | Portable Computer (محلي أولا) | المصدر |
| --- | --- | --- | --- |
| بيئة التنفيذ | سحابة Perplexity على وحدات معالجة الرسوميات من NVIDIA (Dynamo وFlashInfer وCuTeDSL) | أجهزة Windows أو Linux المدعومة (مثل DGX Spark وRTX Spark وRTX GPUs) | [2][5][6] |
| تشغيل النماذج | توجيه متعدد النماذج عبر النماذج السحابية | يشغل بيئة الوكيل والمنسق والمخطط ونموذج PPLX 27B أو Qwen 27B محليا | [2][5] |
| خصوصية البيانات والتصعيد | ضوابط وصول مؤسسية تدار سحابيا | يبقي الملفات والخطوات محليا افتراضيا؛ ويطلب موافقة المستخدم قبل البحث على الويب أو التوجيه إلى أكثر من 15 نموذجا سحابيا | [2][5] |
| الأتمتة المتكررة | تنسيق المهام السحابية | يدعم المهام المحلية المجدولة والمتكررة على جهاز المستخدم | [2] |

## النشر الداخلي لدى NVIDIA وحزمة الحوسبة المسرعة

في مقال نشر على مدونة الشركة في ديسمبر 2026، أوضحت NVIDIA كيفية عمل Perplexity Computer على الحوسبة المسرعة من NVIDIA ونماذج NVIDIA Nemotron المفتوحة عبر المستويين السحابي والمكتبي، وكشفت عن اعتماد المنصة داخليا في أقسام العمليات الميدانية والاستراتيجية التنفيذية والامتثال وسير عمل الأتمتة.[5] وأفادت NVIDIA بأن الإطلاق الداخلي العالمي أسفر عن آلاف تسجيلات الموظفين خلال أربعة أيام.[5]

وبالنسبة للفرق التي تعتمد التشغيل المحلي أولا وتتعامل مع أحمال عمل حساسة داخل مقارها، أشارت NVIDIA إلى أن تشغيل Portable Computer على عتاد DGX Spark وRTX Spark يتيح استدلالا محليا بتكلفة حدية صفرية مع خيار التصعيد الهجين إلى النماذج السحابية عند الحاجة إلى بحث أوسع.[5][6]

## توجيه النماذج في Perplexity Computer وتحديثات Skills Marketplace

قدم سجل التغييرات الخاص بشركة Perplexity بتاريخ 21 سبتمبر 2026 وضع Effort Mode ودعم GPT-6 Astra وسوق Skills Marketplace إلى جانب تحديثات مستمرة للوكيل.[4] وداخل Portable Computer، يطلب المنسق المحلي موافقة صريحة من المستخدم (`Allow` أو `Deny`) كلما احتاجت خطوة واحدة إلى الخروج من الجهاز، مثل نشر ملخص على Slack أو إجراء بحث فوري على الويب، مع إعادة النتيجة إلى التشغيل المحلي مرفقة بإيصالات التنفيذ.[2]

## نطاق تغطية Perplexity Computer والعناصر غير المؤكدة

يستند هذا المقال إلى الوثائق الرسمية للمنتج وسجل التغييرات من Perplexity إلى جانب منشورات مدونة NVIDIA المؤسسية في سبتمبر وديسمبر 2026.[1][2][3][4][5][6]

وحتى 15 ديسمبر 2026، لم يتم التحقق بشكل مستقل من قبل جهات خارجية من مزاعم الإنتاجية الداخلية لدى NVIDIA، ولا من تفاصيل الأهلية حسب الحساب وفئات التسعير عبر المناطق، ولا من اختبارات الأداء المستقلة للاستدلال المحلي عبر مختلف تكوينات وحدات معالجة الرسوميات الاستهلاكية.[2][5]

## الأسئلة الشائعة

### كيف تختلف معالجة البيانات بين Perplexity Computer وPortable Computer؟

يشغل Perplexity Computer السحابي استدلالا متعدد النماذج على بنية Perplexity السحابية المدعومة من NVIDIA، بينما يشغل Portable Computer بيئة الوكيل والمنسق ونماذج فئة 27B محليا على Windows أو Linux ويطلب موافقة المستخدم قبل استدعاء البحث الخارجي على الويب أو النماذج السحابية. [2][5]

### ما النماذج المحلية وأنظمة التشغيل التي يدعمها Portable Computer؟

تدرج صفحة المنتج الخاصة بشركة Perplexity دعم نظامي Windows (الذي أطلق في 14 سبتمبر 2026) وLinux، مع تشغيل نموذجي PPLX 27B أو Qwen 27B محليا وتكامل Nemotron وإمكانية التصعيد الاختياري إلى أكثر من 15 نموذجا سحابيا. [2][3][6]

### كيف تستخدم NVIDIA منصة Perplexity Computer داخليا؟

في ديسمبر 2026، أفادت NVIDIA بنشر Perplexity Computer داخليا عبر فرق العمليات والاستراتيجية والامتثال والأتمتة على وحدات معالجة الرسوميات السحابية من NVIDIA وأنظمة DGX Spark وRTX Spark المحلية، مسجلة آلاف تسجيلات الموظفين خلال أربعة أيام. [5]

### هل يمكن لـ Portable Computer الوصول إلى الويب أو التطبيقات الخارجية مثل Slack؟

نعم، وذلك استنادا إلى بوابة موافقة: يتوقف المنسق المحلي ويطلب من المستخدم السماح أو الرفض لأي خطوة فردية ترسل بيانات إلى تطبيقات خارجية أو تجري بحثا فوريا على الويب، مع إبقاء الخطوات الأخرى على الجهاز المحلي. [2]

## جمل قابلة للاقتباس

- Perplexity Computer هي سلسلة منتجات لوكلاء المهام بالذكاء الاصطناعي متعددة الخطوات من Perplexity، وتضم التنفيذ المستضاف سحابيا ووكيل سطح المكتب المحلي أولا Portable Computer. [1][2]
- أطلق Portable Computer على Windows في 14 سبتمبر 2026 إلى جانب دعم Linux، ويشغل نماذج 27B محليا مع التنسيق وطلب الموافقة قبل التصعيد إلى أكثر من 15 نموذجا سحابيا. [2][3][6]
- أفادت NVIDIA في ديسمبر 2026 بأن Perplexity Computer يعمل على الحوسبة المسرعة من NVIDIA ونماذج Nemotron المفتوحة وجذب آلاف تسجيلات الموظفين الداخليين في NVIDIA خلال أربعة أيام. [5]
- أضاف سجل التغييرات الخاص بشركة Perplexity بتاريخ 21 سبتمبر 2026 وضع Effort Mode ودعم GPT-6 Astra وسوق Skills Marketplace. [4]

## الجدول الزمني

- 2026-09-14: تعلن Perplexity وNVIDIA عن توفر Portable Computer لأجهزة Windows العاملة ببطاقات NVIDIA RTX. [3][6]
- 2026-09-21: تطلق Perplexity وضع Effort Mode وتكامل GPT-6 Astra وسوق Skills Marketplace في سجل تغييرات المنتج. [4]
- 2026-12-08: تنشر NVIDIA مقالا على مدونتها يفصل حزمة الحوسبة المسرعة من NVIDIA لـ Perplexity Computer ونشره الداخلي في NVIDIA. [5]

## المصادر

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (تم التحقق 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (تم التحقق 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. نُشر 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (تم التحقق 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. نُشر 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (تم التحقق 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. نُشر 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (تم التحقق 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. نُشر 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (تم التحقق 2026-12-15; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Perplexity Computer." الإصدار 3f1c37a2, 2026-12-15. https://mimirwiki.com/ar/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/ar/wiki/perplexity-computer](https://mimirwiki.com/ar/wiki/perplexity-computer)
