---
title: "FastAPI"
subtitle: "إطار عمل Python لبناء واجهات الويب البرمجية مع دعم MCP"
canonical_url: https://mimirwiki.com/ar/wiki/fastapi
language: ar
page_class: entity
revision_sha256: db40325df08066675e60a7650ebdb863ee23588711411f5214064f77022db490
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ar/wiki/fastapi.md
  txt: https://mimirwiki.com/ar/wiki/fastapi.txt
  json: https://mimirwiki.com/ar/wiki/fastapi.json
  jsonld: https://mimirwiki.com/ar/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  es: https://mimirwiki.com/es/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/ar/wiki/fastapi](https://mimirwiki.com/ar/wiki/fastapi)

# FastAPI

> FastAPI هو إطار عمل مجاني ومفتوح المصدر بلغة Python لبناء واجهات برمجة تطبيقات الويب، وهي الجزء الذي تستدعيه البرامج الأخرى في أي خدمة إلكترونية. أحدث إصدار له هو 0.170.1، الصادر في 28 ديسمبر 2026، ويتطلب Python 3.11 أو أحدث. ومنذ الإصدار 0.169.0، يستطيع FastAPI تشغيل خادم MCP، مما يتيح لمساعدات الذكاء الاصطناعي مثل ChatGPT وClaude استدعاء دواله. ولا تحمي فحوصات تسجيل الدخول المكتوبة لواجهة الويب أدوات MCP هذه، بل تحتاج إلى مصادقة خاصة بها. وفي استطلاع أجري عام 2024، أفاد 38% من مطوري Python بأنهم يستخدمون FastAPI، متقدماً على Django (35%) وFlask (34%).

FastAPI هو إطار عمل مجاني ومفتوح المصدر لبناء واجهات برمجة تطبيقات الويب (web APIs) بلغة البرمجة Python. وواجهة برمجة تطبيقات الويب هي ذلك الجزء من الخدمة الإلكترونية الذي تستدعيه البرامج الأخرى لطلب البيانات أو تنفيذ الإجراءات. ابتكر Sebastián Ramírez إطار FastAPI، وصدر إصداره الأول في 8 ديسمبر 2018. ومنذ الإصدار 0.169.0، الصادر في 27 ديسمبر 2026، أصبح بإمكان FastAPI أيضاً إتاحة دوال Python لمساعدات الذكاء الاصطناعي عبر بروتوكول سياق النموذج (Model Context Protocol - MCP).

**يُعرف أيضاً بـ:** إطار عمل FastAPI, fastapi (حزمة Python)

## حقائق أساسية

- **الترخيص:** MIT، مجاني الاستخدام (بتاريخ 2026-12-29) [4]
- **الإصدار الأول:** 0.1.0، 8 ديسمبر 2018 (بتاريخ 2026-12-29) [5]
- **أحدث إصدار:** 0.170.1، 28 ديسمبر 2026 (بتاريخ 2026-12-29) [2]
- **دعم MCP:** مدمج منذ الإصدار 0.169.0، 27 ديسمبر 2026 (بتاريخ 2026-12-29) [1]
- **إصدار Python المطلوب:** 3.11 أو أحدث (بتاريخ 2026-12-29) [6]
- **نسبة الاستخدام:** 38% من مطوري Python في استطلاع عام 2024 (بتاريخ 2026-12-29) [7]

## معلومات أساسية

- **الاسم:** FastAPI [3]
- **النوع:** إطار عمل مفتوح المصدر بلغة Python لواجهات برمجة تطبيقات الويب [3]
- **المبتكر:** Sebastián Ramírez [6]
- **الترخيص:** MIT [4]
- **الإصدار الأول:** 0.1.0 (8 ديسمبر 2018) [5]
- **أحدث إصدار:** 0.170.1 (28 ديسمبر 2026) [2]
- **إصدار Python المطلوب:** 3.11 أو أحدث [6]
- **مبني على:** Starlette وPydantic [3]
- **دعم MCP:** منذ الإصدار 0.169.0، عبر FastMCP [1]
- **نجوم GitHub:** حوالي 105,900 (حتى 29 ديسمبر 2026) [4]
- **الموقع الرسمي:** fastapi.tiangolo.com [3]

## ما الذي يفعله FastAPI

FastAPI هو إطار عمل لبناء واجهات برمجة تطبيقات الويب باستخدام Python.[3] وإطار العمل هو مجموعة من الأجزاء الجاهزة، بحيث لا يضطر المطورون إلى كتابة كل شيء بأنفسهم. في FastAPI، يكتب المطور دوال Python عادية ويحدد نوع القيمة المطلوب لكل مدخل.[3] ثم يتحقق FastAPI من الطلبات الواردة بمطابقتها مع تلك التحديدات وينشئ صفحات ويب توثق واجهة برمجة التطبيقات.[3]

بُني FastAPI على مكتبتين أخريين من مكتبات Python؛ حيث تتولى Starlette جانب الويب، وتتحقق Pydantic من البيانات.[3] ابتكر Sebastián Ramírez إطار FastAPI وأصدره بموجب رخصة MIT التي تتيح الاستخدام المجاني.[4][6] وصدر الإصدار الأول، 0.1.0، في 8 ديسمبر 2018.[5] ويتطلب أحدث إصدار Python 3.11 أو أحدث.[6]

## أحدث إصدارات FastAPI

شهد FastAPI خمسة إصدارات بين 25 و28 ديسمبر 2026.[2] وأحدثها هو 0.170.1.[2]

| الإصدار | التاريخ | التغيير الرئيسي |
| --- | --- | --- |
| 0.168.5 | 25 ديسمبر 2026 | معالجة أسرع للطلبات في التطبيقات ذات العناوين العديدة |
| 0.169.0 | 27 ديسمبر 2026 | إضافة دعم MCP |
| 0.169.1 | 27 ديسمبر 2026 | إصلاح آلية التحقق من قيم الطلبات المفردة |
| 0.170.0 | 28 ديسمبر 2026 | الرد على طلبات `HEAD` تلقائياً لعناوين `GET` |
| 0.170.1 | 28 ديسمبر 2026 | إصلاح خطأ في استجابات `205` |

قاس مطورو FastAPI أداء الإصدار 0.168.5 بأنفسهم. وفي اختبار شمل 600 عنوان، عالج هذا الإصدار الطلبات المتكررة بسرعة تفوق الإصدار 0.168.4 بمقدار مرتين إلى 9 مرات.[2] وأشاروا إلى أن مقدار التحسن في أي تطبيق فعلي يعتمد على المهام الأخرى التي يؤديها التطبيق.[2]

لم يصل FastAPI بعد إلى الإصدار 1.0. ولذلك فإن أي تغيير في الرقم الأوسط، مثل الانتقال من 0.169 إلى 0.170، قد يجلب تغييرات تعطل الشيفرة البرمجية القائمة.[11] ومن ثم تنصح الوثائق الرسمية المطورين بتثبيت رقم الإصدار الذي يستخدمونه.[11]

## كيفية إضافة خادم MCP إلى FastAPI

بروتوكول سياق النموذج (Model Context Protocol - MCP) هو معيار يتيح لتطبيقات الذكاء الاصطناعي العثور على دوال البرامج الأخرى واستخدامها.[1][10] ومع FastAPI، يتم ذلك في ثلاث خطوات:[1]

- تثبيت FastAPI مع إضافة MCP: `uv add "fastapi[standard,mcp]"`
- إنشاء خادم MCP داخل التطبيق: `mcp = app.mcp()`
- كتابة `@mcp.tool` فوق كل دالة يُسمح لتطبيقات الذكاء الاصطناعي باستخدامها

يعمل الخادم بعد ذلك على العنوان `/mcp` الخاص بالتطبيق.[1] ويتولى مشروع FastMCP، وهو مشروع منفصل مفتوح المصدر، العمل في الخلفية.[1] ويقارن الجدول بين الطريقتين المتاحتين لتقديم أي دالة.[1]

| السؤال | واجهة برمجة تطبيقات الويب | أداة MCP |
| --- | --- | --- |
| من يستدعيها؟ | مواقع الويب والتطبيقات والبرامج الأخرى | تطبيقات الذكاء الاصطناعي مثل ChatGPT وCodex وClaude |
| كيف تُميَّز في الشيفرة؟ | `@app.get` وعلامات مماثلة | `@mcp.tool` |
| أين تُدرَج؟ | في صفحة التوثيق الخاصة بواجهة برمجة التطبيقات | في قائمة الأدوات الخاصة بخادم MCP |
| هل تنطبق فحوصات تسجيل الدخول الخاصة بـ FastAPI؟ | نعم | لا |

عندما يكون للتطبيق عنوان عام، يجب أن يحمل الإعداد `FASTAPI_PUBLIC_URL` ذلك العنوان. وتقوم خدمة FastAPI Cloud بضبطه تلقائياً.[1]

## فحوصات تسجيل الدخول في FastAPI لا تحمي أدوات MCP

يستطيع أي شخص يمكنه الوصول إلى خادم MCP الخاص بتطبيق FastAPI استخدام أدواته، ما لم يضف المطور آلية مصادقة.[1] ففحوصات تسجيل الدخول التي يشغلها FastAPI قبل تنفيذ أي دالة، وتسمى التبعيات (dependencies)، لا تنطبق على أدوات MCP. ويظل هذا صحيحاً حتى عندما يُضبط الفحص على مستوى التطبيق بأكمله.[1]

ولحماية الأدوات، يمرر المطور مزود مصادقة من FastMCP عند إنشاء الخادم، كما في `app.mcp(auth=...)`.[1] وتصف وثائق FastMCP الخاصة طريقة مختلفة تحول تطبيق FastAPI قائماً إلى أدوات MCP دفعة واحدة.[9]

## عدد المطورين الذين يستخدمون FastAPI وتكلفة الاستضافة

كان FastAPI إطار عمل الويب الأكثر استخداماً في لغة Python وفق استطلاع أجرته مؤسسة برمجيات بايثون (Python Software Foundation) وشركة JetBrains عام 2024. وقد شارك فيه أكثر من 30,000 مطور Python خلال شهري أكتوبر ونوفمبر 2024.[7]

| السنة | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

حُمِّلت حزمة FastAPI نحو 582 مليون مرة في الشهر الذي سبق 29 ديسمبر 2026، وفقاً لإحصاءات PyPI Stats.[12] وفي ذلك اليوم، كان المشروع يحمل نحو 105,900 نجمة على GitHub، وهي علامة يمنحها المستخدمون للمشاريع التي تعجبهم.[4]

إطار FastAPI مجاني، كما يبيع فريق FastAPI خدمة استضافة تسمى FastAPI Cloud. وكانت أسعارها في 29 ديسمبر 2026 على النحو التالي:[8]

| الخطة | السعر الشهري | التطبيقات | أعضاء الفريق |
| --- | --- | --- | --- |
| Hobby | $0 | 3 | 1 |
| Pro | $20 لكل فريق، بالإضافة إلى الاستخدام | 25 | حتى 10 |

## الأسئلة الشائعة

### فيمَ يُستخدم FastAPI؟

يُستخدم FastAPI لبناء واجهات برمجة تطبيقات الويب بلغة Python. وتتيح واجهة برمجة تطبيقات الويب لمواقع الويب والتطبيقات والبرامج الأخرى طلب البيانات أو الإجراءات من خدمة ما. ومنذ الإصدار 0.169.0، يمكن لـ FastAPI أيضاً إتاحة دوال Python لمساعدات الذكاء الاصطناعي عبر MCP. [1][3]

### هل FastAPI مجاني؟

نعم. FastAPI برمجية مفتوحة المصدر بموجب رخصة MIT، واستخدامه مجاني. أما خدمة الاستضافة التابعة للفريق، FastAPI Cloud، فهي منفصلة؛ وكانت توفر خطة Hobby مجانية وخطة Pro بسعر 20 دولاراً لكل فريق شهرياً في 29 ديسمبر 2026. [6][8]

### ما أحدث إصدار من FastAPI، وما إصدار Python الذي يحتاجه؟

أحدث إصدار هو 0.170.1، وقد صدر في 28 ديسمبر 2026. ويتطلب Python 3.11 أو أحدث. [2][6]

### كيف يدعم FastAPI بروتوكول MCP؟

أضاف الإصدار 0.169.0، الصادر في 27 ديسمبر 2026، طريقة مدمجة لتشغيل خادم MCP. يثبت المطور FastAPI مع الإضافة mcp، وينشئ الخادم باستخدام app.mcp()، ويميز كل دالة يُسمح لتطبيقات الذكاء الاصطناعي باستخدامها. ويعمل الخادم على العنوان /mcp. [1][2]

### هل تحمي فحوصات تسجيل الدخول في FastAPI أدوات MCP؟

لا. فتبعيات FastAPI، بما في ذلك تلك المضبوطة على مستوى التطبيق بأكمله، لا تنطبق على أدوات MCP. ومن دون مصادقة منفصلة، يستطيع أي شخص يصل إلى خادم MCP استخدام أدواته. ويتعين على المطور إضافة مزود مصادقة من FastMCP. [1]

### هل FastAPI أوسع استخداماً من Django أو Flask؟

نعم، وفق استطلاع مطوري Python لعام 2024؛ إذ استخدم 38% من المشاركين FastAPI، واستخدم 35% إطار Django، واستخدم 34% إطار Flask. أما في استطلاع عام 2023، فكان FastAPI متأخراً عن كليهما بنسبة 29% مقابل 33% لكل منهما. [7]

## جمل قابلة للاقتباس

- FastAPI هو إطار عمل مجاني ومفتوح المصدر بلغة Python لبناء واجهات برمجة تطبيقات الويب، ابتكره Sebastián Ramírez. [3][6]
- صدر الإصدار الأول من FastAPI، وهو 0.1.0، في 8 ديسمبر 2018. [5]
- كان أحدث إصدار من FastAPI في 29 ديسمبر 2026 هو 0.170.1. [2][6]
- يتمتع FastAPI بدعم مدمج لبروتوكول سياق النموذج (Model Context Protocol - MCP) منذ الإصدار 0.169.0، الصادر في 27 ديسمبر 2026. [1][2]
- لا تنطبق فحوصات تسجيل الدخول في FastAPI على أدوات MCP، بل تحتاج تلك الأدوات إلى مصادقة خاصة بها. [1]
- في استطلاع مطوري Python لعام 2024، استخدم 38% من المشاركين FastAPI، و35% إطار Django، و34% إطار Flask. [7]
- يتطلب الإصدار الحالي من FastAPI لغة Python بالإصدار 3.11 أو أحدث. [6]

## الجدول الزمني

- 2018-12-08: صدور FastAPI 0.1.0، وهو الإصدار الأول. [5]
- 2026-12-25: الإصدار 0.168.5 يجعل التطبيقات ذات العناوين العديدة أسرع. [2]
- 2026-12-27: الإصدار 0.169.0 يضيف دعم MCP. [2]
- 2026-12-28: صدور الإصدارين 0.170.0 و0.170.1. [2]

## المصادر

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (تم التحقق 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. نُشر 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (تم التحقق 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (تم التحقق 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (تم التحقق 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. نُشر 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (تم التحقق 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. نُشر 2026-12-28. https://pypi.org/project/fastapi/ (تم التحقق 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (تم التحقق 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (تم التحقق 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (تم التحقق 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (تم التحقق 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (تم التحقق 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (تم التحقق 2026-12-29; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "FastAPI." الإصدار db40325d, 2026-12-29. https://mimirwiki.com/ar/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/ar/wiki/fastapi](https://mimirwiki.com/ar/wiki/fastapi)
