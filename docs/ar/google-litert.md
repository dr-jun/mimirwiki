---
title: "Google LiteRT"
subtitle: "بيئة تشغيل متعددة المنصات من Google للتعلم الآلي على الجهاز وللذكاء الاصطناعي التوليدي، حُدّثت بمسرّعات الحواسيب المكتبية في 17 ديسمبر 2026"
canonical_url: https://mimirwiki.com/ar/wiki/google-litert
language: ar
page_class: entity
revision_sha256: 84017599966daffb2e647200ed1e3002a5846fa10df9975b19004f0d33e55687
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/google-litert.md
  txt: https://mimirwiki.com/ar/wiki/google-litert.txt
  json: https://mimirwiki.com/ar/wiki/google-litert.json
  jsonld: https://mimirwiki.com/ar/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  ru: https://mimirwiki.com/ru/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/ar/wiki/google-litert](https://mimirwiki.com/ar/wiki/google-litert)

# Google LiteRT

> في 17 ديسمبر 2026، قدّمت Google ثلاثة مسرّعات عتادية أصلية للحواسيب المكتبية في LiteRT لتشغيل Gemma 4 محلياً: NVIDIA TensorRT RTX (Windows/Linux)، وApple Core AI على محرك Apple Neural Engine (macOS)، وIntel OpenVINO على وحدات Intel NPU (Windows). وأفادت اختبارات الأداء الداخلية لدى Google بتسريع معالجة السياقات الطويلة (prefill/decode) وخفض كبير في استهلاك الطاقة مقارنةً بالمسارات الأساسية على أجهزة مختارة، إلا أن الاختبارات المستقلة عبر العتاد المختلف لم تؤكد بعد مدى تعميم هذه المكاسب.

Google LiteRT هي بيئة تشغيل للتعلم الآلي والذكاء الاصطناعي التوليدي على الجهاز، طوّرتها Google AI Edge لتحقيق نشر عالي الأداء عبر الهواتف والحواسيب المكتبية والأجهزة الطرفية.

**يُعرف أيضاً بـ:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## حقائق أساسية

- **الجهة المطوّرة:** Google AI Edge [4]
- **تاريخ تحديث الحواسيب المكتبية:** 17 ديسمبر 2026 [1]
- **الواجهات الخلفية الجديدة:** NVIDIA TensorRT RTX وApple Core AI وIntel OpenVINO [1]
- **النماذج التجريبية الرئيسية:** Gemma 4 26B-A4B وGemma 4 E2B وGemma 4 12B [1]
- **مستودعات المصدر:** github.com/google-ai-edge/LiteRT و LiteRT-LM [6]

## معلومات أساسية

- **المطوّر:** Google AI Edge [4]
- **التصنيف:** بيئة تشغيل للاستدلال على الجهاز في التعلم الآلي والذكاء الاصطناعي التوليدي [6]
- **المكوّن المرافق للنماذج اللغوية الكبيرة:** LiteRT-LM [7]
- **الواجهات الخلفية للحواسيب المكتبية (ديسمبر 2026):** TensorRT RTX 1.7 وCore AI وOpenVINO [1]
- **أنظمة التشغيل المستهدفة:** Windows وLinux وmacOS والهواتف والأجهزة الطرفية [1]
- **تحفّظ على الاختبارات:** اختبارات داخلية لدى Google (ديسمبر 2026)؛ تتفاوت النتائج حسب نوع العمل [1]

## ما الذي تقدّمه LiteRT وLiteRT-LM

LiteRT هي بيئة تشغيل Google على الجهاز لتشغيل نماذج التعلم الآلي والذكاء الاصطناعي التوليدي عبر منصات الأطراف، وهي توفر واجهة برمجية محمولة تُغني عن كتابة شيفرة تجميع خاصة بكل مورّد.[1][6] وإلى جانب وثائق بيئة التشغيل العامة، تحافظ Google على LiteRT-LM المخصصة لتشغيل النماذج اللغوية الكبيرة محلياً.[7]

في 17 ديسمبر 2026، أعلنت Google عن مسرّعات عتادية أصلية للحواسيب المكتبية صُممت بالتعاون مع NVIDIA وApple وIntel لتسريع التشغيل المحلي لنماذج Gemma 4 مفتوحة الأوزان عبر وحدات GPU وNPU.[1]

## ثلاث واجهات خلفية للحواسيب المكتبية قُدّمت في 17 ديسمبر 2026

| الواجهة الخلفية | نظام التشغيل / العتاد المستهدف | نموذج Gemma 4 المختبر | ادعاء الاختبار الداخلي لدى Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows وLinux (وحدات RTX، مثل RTX 5080 وRTX Spark) | Gemma 4 26B-A4B (MoE) | ملء السياق (prefill) بحجم 64 ألف توكن: 7,157 توكن/ث (أسرع بمقدار 1.6 مرة من llama.cpp؛ وزمن الوصول الأول TTFT من 15.1 ث إلى 9.0 ث)، وفك الترميز (decode) 159.8 توكن/ث (أسرع بمقدار 1.4 مرة، أي بزيادة 48%) [1] |
| Apple Core AI (ANE) | macOS (محرك Neural Engine في MacBook Pro M4 Pro) | Gemma 4 E2B | تلخيص أسرع بمقدار 1.5 مرة مع استهلاك طاقة أقل بمقدار 13.2 مرة (نحو 92%) مقارنةً بواجهة GPU الافتراضية في LiteRT [1][2] |
| Intel OpenVINO toolkit | Windows (وحدة NPU في Core Ultra Series 3، مثل 386H) | Gemma 4 12B | فك ترميز أسرع بنحو 1.3 مرة، باستهلاك طاقة فك الترميز لكل توكن على مستوى الشريحة يقارب نصف ما تستهلكه وحدة GPU المدمجة (WebGPU) [1] |

تستهدف كل واجهة خلفية فئة جهاز ونسخة نموذج مختلفتين، إذ تُجمّع النماذج أو تُخصّصها عند أول تحميل وتخزنها مؤقتاً محلياً.[1]

## ملاحظات حول ذاكرة السياق الطويل وقابلية النقل

بالنسبة إلى Gemma 4 26B-A4B على بطاقة NVIDIA GeForce RTX 5080 بذاكرة VRAM سعتها 16 GB، أشارت Google إلى أن أوزان الخبراء (expert weights) تستهلك نحو 11.6 GB، لذا تُبقي LiteRT ذاكرات KV المؤقتة في VRAM وتنقل الأوزان الفائضة عبر الذاكرة المعيّنة للمضيف في CUDA (CUDA host-mapped memory)، بما يدعم سياقاً يصل إلى 256 ألف توكن (ويتطلب السياقان 128 ألف و256 ألف توكن ما لا يقل عن 20 GiB من ذاكرة المضيف الحرة).[1] وعلى حاسوب Microsoft Surface Laptop Ultra المزود بـ NVIDIA RTX Spark، وبسياق 32 ألف توكن، أفادت Google بمعدل ملء سياق بلغ 3,687 توكن/ث (ما خفّض زمن الوصول الأول من 14.8 ث إلى 8.6 ث، أي بنسبة 42%) ومعدل فك ترميز بلغ 72.7 توكن/ث.[1]

وأشارت Google أيضاً إلى أن TensorRT RTX متاحة كواجهة خلفية اختيارية ضمن مجموعة أدوات Antigravity SDK لوكلاء البرمجة، إلى جانب أدلة تكامل مستقلة لنظامي Windows وLinux.[1]

## نطاق الاختبارات والعوامل غير المتحقق منها

جميع أرقام التسريع وكفاءة الطاقة المعلنة في 17 ديسمبر 2026 مصدرها اختبارات أداء داخلية لدى Google، أُجريت ضمن عتاد وإعدادات محددة لخطة طاقة Windows 11 والتكميم وظروف الذاكرة المؤقتة الدافئة (warm-cache)، مثل LiteRT-LM مع TensorRT RTX 1.7 بتكميم INT4 من نوع blockwise QAT مقارنةً بـ llama.cpp v1.1.1 مع Unsloth QAT UD-Q4_K_XL دون المسوّدة MTP.[1] ولم يتأكد بعد ما إذا كانت مكاسب مماثلة ستتحقق عبر وحدات GPU أخرى وأنظمة تشغيل ومشغّلات (drivers) وأعمال مختلفة وتشغيل بذاكرة مؤقتة باردة (cold-cache)، وذلك في انتظار اختبارات مستقلة أوسع.

## الأسئلة الشائعة

### ما المسرّعات المكتبية التي أضافتها Google إلى LiteRT في ديسمبر 2026؟

أضافت Google واجهة NVIDIA TensorRT RTX (Windows/Linux)، وApple Core AI الذي يستهدف محرك Apple Neural Engine (macOS)، وIntel OpenVINO الذي يستهدف وحدات NPU في Intel Core Ultra Series 3 (Windows). [1]

### هل تستهدف الواجهات الخلفية الثلاث نموذج Gemma 4 نفسه؟

لا. عرضت Google نموذج Gemma 4 26B-A4B على NVIDIA TensorRT RTX، ونموذج Gemma 4 E2B على Apple Core AI/Neural Engine، ونموذج Gemma 4 12B على Intel OpenVINO/NPU. [1]

### هل تم التحقق بشكل مستقل من التسريع بمقدار 1.6 مرة وخفض استهلاك الطاقة بمقدار 13.2 مرة؟

لا. هذه الأرقام مصدرها اختبارات أداء داخلية لدى Google في ديسمبر 2026، باستخدام نماذج وصيغ تكميم وإعدادات طاقة وعتاد محددة؛ وتتفاوت النتائج حسب نوع العمل والجهاز. [1]

### كم تبلغ ذاكرة النظام المطلوبة لسياق 256 ألف توكن على RTX 5080؟

تنص ملاحظة هامش اختبار Google على أن تشغيل سياقي 128 ألف و256 ألف توكن على RTX 5080 بذاكرة VRAM سعتها 16 GB يتطلب ما لا يقل عن 20 GiB من ذاكرة المضيف الحرة. [1]

## جمل قابلة للاقتباس

- Google LiteRT بيئة تشغيل للتعلم الآلي والذكاء الاصطناعي التوليدي على الجهاز، تُقرن بـ LiteRT-LM لنشر النماذج اللغوية الكبيرة محلياً. [6][7]
- في 17 ديسمبر 2026، أعلنت Google عن واجهات خلفية للمسرّعات المكتبية في LiteRT هي NVIDIA TensorRT RTX وApple Core AI وIntel OpenVINO. [1]
- في اختبار Google الداخلي لسياق 64 ألف توكن على RTX 5080 لنموذج Gemma 4 26B-A4B، بلغت TensorRT RTX 1.7 معدل ملء سياق 7,157 توكن/ث (وزمن الوصول الأول TTFT 9.0 ث مقابل 15.1 ث على llama.cpp) ومعدل فك ترميز 159.8 توكن/ث (بزيادة 48%). [1]
- على جهاز MacBook Pro بمعالج M4 Pro، أفادت Google بأن نموذج Gemma 4 E2B على محرك Apple Neural Engine عبر Core AI يعمل أسرع بمقدار 1.5 مرة مع استهلاك طاقة أقل بمقدار 13.2 مرة من الواجهة الافتراضية لوحدة GPU في LiteRT. [1][2]
- على NPU من نوع Intel Core Ultra 9 386H عبر OpenVINO، أفادت Google بأن نموذج Gemma 4 12B حقق فك ترميز أسرع بنحو 1.3 مرة، باستهلاك طاقة يقارب نصف ما تستهلكه وحدة GPU المدمجة (WebGPU) لكل توكن على مستوى الشريحة. [1]
- أشارت Google إلى أن جميع أرقام الحواسيب المكتبية لشهر ديسمبر 2026 تعكس اختبارات داخلية في ظل إعدادات تكميم محددة وظروف ذاكرة مؤقتة دافئة. [1]

## الجدول الزمني

- 2026-12-17: نشرت مدونة Google Developers الإعلان عن مسرّعات TensorRT RTX وApple Core AI وIntel OpenVINO لـ LiteRT لتشغيل Gemma 4 على الحواسيب المكتبية. [1]
- 2026-12-18: سلّطت التغطية الصحفية الضوء على ادعاءات Google المتعلقة بزمن الوصول على RTX 5080 وخفض استهلاك الطاقة على Neural Engine في M4 Pro. [2]

## المصادر

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. نُشر 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (تم التحقق 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. نُشر 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (تم التحقق 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (تم التحقق 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (تم التحقق 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (تم التحقق 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (تم التحقق 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (تم التحقق 2026-12-19; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Google LiteRT." الإصدار 84017599, 2026-12-19. https://mimirwiki.com/ar/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/ar/wiki/google-litert](https://mimirwiki.com/ar/wiki/google-litert)
