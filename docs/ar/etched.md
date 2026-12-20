---
title: "إتشد (Etched)"
subtitle: "شركة ناشئة أمريكية لرقائق الذكاء الاصطناعي تصمم معالجات ASIC متخصصة للاستدلال (inference) وعناقيد بمستوى الرف (rack-scale)"
canonical_url: https://mimirwiki.com/ar/wiki/etched
language: ar
page_class: entity
revision_sha256: bd1bcbd5909ca5210870cdb19aa236d35ed3d3e2efbc3869231906663cb9b51c
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/etched.md
  txt: https://mimirwiki.com/ar/wiki/etched.txt
  json: https://mimirwiki.com/ar/wiki/etched.json
  jsonld: https://mimirwiki.com/ar/wiki/etched.jsonld
translations:
  en: https://mimirwiki.com/wiki/etched
  ko: https://mimirwiki.com/ko/wiki/etched
  ja: https://mimirwiki.com/ja/wiki/etched
  zh: https://mimirwiki.com/zh/wiki/etched
  es: https://mimirwiki.com/es/wiki/etched
  de: https://mimirwiki.com/de/wiki/etched
  fr: https://mimirwiki.com/fr/wiki/etched
  pt: https://mimirwiki.com/pt/wiki/etched
  ru: https://mimirwiki.com/ru/wiki/etched
  it: https://mimirwiki.com/it/wiki/etched
  hi: https://mimirwiki.com/hi/wiki/etched
---

> Canonical page: [https://mimirwiki.com/ar/wiki/etched](https://mimirwiki.com/ar/wiki/etched)

# إتشد (Etched)

> إتشد (Etched) شركة أمريكية ناشئة للرقائق مقرها سان خوسيه بولاية كاليفورنيا، تطور سيليكون استدلال بتقنية TSMC N4P باسم Sohu، وأنظمة عناقيد استدلال بمستوى الرف. وبدعم من Jane Street وSequoia وSK hynix، وبلوغ تقييمها 21 مليار دولار في أغسطس 2026، لفتت الشركة الأنظار في 18 ديسمبر 2026 حين أبلغت OpenAI أن نماذجها ضبطت نواة Kimi-K3 Gated MLA على عتاد Etched لتبلغ 97% من خط السقف النظري (roofline) خلال 28 ساعة.

إتشد (Etched) شركة أمريكية لأشباه موصلات الذكاء الاصطناعي، تأسست عام 2022 ومقرها سان خوسيه، وتصمم رقائق استدلال متخصصة وأنظمة بمستوى الرف الكامل. سلّمت أول رف لها إلى Jane Street، وأعلنت في أغسطس 2026 جولة تمويل بقيمة 700 مليون دولار بتقييم 21 مليار دولار. وفي 18 ديسمبر 2026 أعلنت OpenAI نتائج تحسين آلي للنوى (kernels) على عتاد Etched.

**يُعرف أيضاً بـ:** Etched.ai, Sohu

## حقائق أساسية

- **التأسيس / المقر:** 2022 / سان خوسيه، كاليفورنيا [4]
- **أول شحنة رف:** 2026-08-18 (Jane Street) [4]
- **أحدث تقييم معلن:** 21 مليار دولار (جولة 700 مليون دولار، أغسطس 2026) (بتاريخ 2026-08-18) [4]
- **عقدة التصنيع:** TSMC N4P (4 نانومتر) [5]
- **نتيجة نواة Kimi-K3 في 18 ديسمبر:** 97% من خط السقف النظري خلال 28 ساعة (بتاريخ 2026-12-18) [1]

## معلومات أساسية

- **الشركة:** إتشد (Etched) [5]
- **تاريخ التأسيس:** 2022 [6]
- **المؤسسون:** Gavin Uberti وChris Zhu وRobert Wachen [7]
- **المقر الرئيسي:** 3155 Olsen Dr، سان خوسيه، كاليفورنيا [4]
- **التركيز على المنتج:** عناقيد استدلال متقدمة ومعالجات ASIC (Sohu) [5]
- **عقدة التصنيع:** TSMC N4P (4 نانومتر) [5]
- **حجم الفريق:** أكثر من 400 مهندس (بتاريخ 2026-12-20) [5]
- **التقييم (أغسطس 2026):** 21 مليار دولار (جولة 700 مليون دولار بقيادة Jane Street) (بتاريخ 2026-08-18) [4]
- **عميل ومستثمر رئيسي:** Jane Street وSequoia وa16z وSK hynix [6]

## خلفية Etched وتركيزها على عتاد الاستدلال

أسسها Gavin Uberti وChris Zhu وRobert Wachen في عام 2022، وانضم إليهم Mark Ross، الرئيس التقني السابق لشركة Cypress Semiconductor. ومقر الشركة في 3155 Olsen Drive في سان خوسيه بولاية كاليفورنيا.[4][6][7] وقد صُممت رقاقتها الرئيسية، المسماة Sohu، في الأصل لاستدلال نماذج المحولات (transformer) على عملية TSMC ذات 4 نانومتر (`N4P`).[5][7]

في يوليو 2026، قال الشريك المؤسس والمدير التشغيلي Robert Wachen لموقع TechCrunch إن Etched تبيع أنظمة كاملة بمستوى الرف بدلاً من الرقائق المنفردة، وإن هذه الأنظمة تشغّل نماذج مزيج الخبراء (Mixture of Experts) مثل DeepSeek وQwen، إضافة إلى تصاميم غير قائمة على المحولات مثل Mamba.[6] وذكرت Etched على موقعها الرسمي أنها تسلمت رقائق A0 من TSMC بتقنية N4P في وقت سابق من عام 2026، وأن لديها أكثر من 400 مهندس من فريق يضم خبرات من [NVIDIA](https://mimirwiki.com/ar/wiki/nvidia) ووحدات Google TPU وBroadcom وSK hynix وTSMC، وأنها تتحقق من منتجات بمستوى الرف لتلبية طلب عملاء بقيمة مليار دولار.[5]

## جولات تمويل Etched وأول شحنة رف

توسعت Etched بسرعة عبر عدة جولات تمويل معلنة بين عامي 2024 و2026.[4][6][7]

| التاريخ | الحدث المعلن | المبلغ / التقييم | الجهة المقودة / المستثمرون البارزون |
| --- | --- | --- | --- |
| 2024-06-25 | الجولة A (Series A) | 120 مليون دولار (إجمالي التمويل 125.36 مليون دولار) | Primary Venture Partners، Positive Sum [7] |
| 2025-12 | تمويل لاحق | 500 مليون دولار / تقييم 5 مليارات دولار | أوردته TechCrunch [6] |
| 2026-07-23 | الجولة C (Series C) | 300 مليون دولار / تقييم 10.3 مليار دولار | Sequoia (مع a16z وSK hynix وJane Street) [6] |
| 2026-08-18 | شحن أول رف إلى Jane Street | 700 مليون دولار / تقييم 21 مليار دولار | Jane Street (مع Kleiner Perkins وSequoia وa16z وBlackstone) [4] |

وبشكل منفصل، تذكر الصفحة الرئيسية لـ Etched أنها جمعت 800 مليون دولار عبر أربعة تمويلات غير معلنة، من بينها استثمار استراتيجي من VentureTech Alliance.[5]

## نتائج تحسين النوى بين Etched وOpenAI في ديسمبر 2026

في 18 ديسمبر 2026، أعلنت [OpenAI](https://mimirwiki.com/ar/wiki/openai) وEtched عن تعاون كتبت بموجبه نماذج OpenAI نوى استدلال منخفضة المستوى لعتاد Etched وضبطتها تلقائياً، معتمدة فقط على توثيق بنية Etched ونموذج البرمجة الخاص بها، وهو توثيق لم يكن ضمن بيانات تدريب النماذج.[1][2]

| المهمة / النواة (18 ديسمبر 2026) | النتيجة المعلنة | الزمن / الدقة العددية |
| --- | --- | --- |
| نواة Kimi-K3 Gated MLA (من الصفر) | 97% من خط السقف النظري | 28 ساعة؛ تشابه جيب التمام (cosine similarity) أعلى من 0.999 [1] |
| إنتاجية Kimi-K3 2.8T في مرحلة التعبئة (prefill) لكل رقاقة | زيادة بنسبة 14.21% مقارنة بنسخة محسّنة يدوياً من المهندسين | 30 ساعة؛ تشابه جيب التمام أعلى من 0.999 [1] |
| فك التشفير (decode) لنموذج [DeepSeek](https://mimirwiki.com/ar/wiki/deepseek)-V3.1 بحجم 671B | زيادة 27% عند C=1، و49% عند C=16، و116% عند C=256 | تباعد KL أقل من أو يساوي 0.015 [1] |
| نواة فك التشفير Kimi KDA (C=8) | زيادة 21.25% مقارنة بخط الأساس الذي وضعه المهندسون | نسبة إلى خط الأساس الهندسي [1] |

يصف خط السقف النظري (roofline) الحد الأعلى النظري لأداء حمل عمل معين، بالنظر إلى حدود الحوسبة وعرض النطاق الترددي للذاكرة في الرقاقة.[1][2] وذكر موقع TokenPost أن نموذج Kimi-K3 من Moonshot AI، الذي أُطلق في يوليو 2026، يحتوي على 2.8 تريليون معامل، وشدّد على أن رقم 97% ينطبق على نواة واحدة ونموذج واحد وبنية رقاقة واحدة.[2]

## حدود تجربة Etched والبنود غير المؤكدة

تتضمن إفصاحات OpenAI وEtched الصادرة في 18 ديسمبر 2026 نتائج تحسين للنوى قاس المورّد أداءها بنفسه على عتاد من الجيل الأول المبكر، وهي ليست اختبارات أداء شاملة لإنتاجية النموذج كاملاً من البداية إلى النهاية.[1][2] وحتى 20 ديسمبر 2026، لم تُؤكَّد إعادة الإنتاج من طرف ثالث مستقل، ولا قابلية التعميم على عمليات أخرى غير المذكورة، ولا الأداء التجاري في الإنتاج الكامل.[1][2][3]

## الأسئلة الشائعة

### ما الذي تصنعه Etched؟

تصمم Etched معالجات ASIC متخصصة لاستدلال الذكاء الاصطناعي (المعروفة في الأصل بالاسم Sohu، ومبنية على TSMC N4P)، إضافة إلى عناقيد استدلال متقدمة كاملة بمستوى الرف. ورغم أن التغطية الأولى ركزت على المحولات، تقول الشركة إن أنظمتها تشغّل أيضاً نماذج مزيج الخبراء وبنى غير قائمة على المحولات مثل Mamba. [5][6][7]

### ماذا أعلنت OpenAI وEtched في 18 ديسمبر 2026؟

أبلغت OpenAI أن نماذجها قرأت توثيق Etched (الذي لم يكن ضمن بيانات التدريب) وكتبت نواة Kimi-K3 Gated MLA بلغت 97% من خط السقف النظري خلال 28 ساعة، ورفعت إنتاجية Kimi-K3 2.8T في مرحلة التعبئة بنسبة 14.21% خلال 30 ساعة، وسرّعت فك تشفير DeepSeek-V3.1 بحجم 671B بنسبة تتراوح بين 27% و116% حسب درجة التزامن. [1][2]

### هل تعني نسبة 97% من خط السقف النظري أن سرعة النموذج الكامل تبلغ 97% من الذروة؟

لا. خط السقف النظري هو الحد النظري لعملية معينة بالنظر إلى حدود الحوسبة وعرض النطاق الترددي للذاكرة. والرقم المعلن، 97%، ينطبق على نواة Gated MLA واحدة لنموذج Kimi-K3 على عتاد Etched، وليس على الإنتاجية الكاملة من البداية إلى النهاية لنموذج بأكمله. [1][2]

### ما آخر تمويل وأحدث إنجاز معلن لـ Etched في الشحن؟

في 18 أغسطس 2026 أعلنت Etched أنها سلّمت أول رف لها إلى Jane Street، وجمعت 700 مليون دولار بتقييم 21 مليار دولار بقيادة Jane Street، بعد جولة Series C بقيمة 300 مليون دولار بتقييم 10.3 مليار دولار أُوردت في يوليو 2026. [4][6]

## جمل قابلة للاقتباس

- تأسست Etched عام 2022 ومقرها في سان خوسيه بولاية كاليفورنيا، وتطور رقائق استدلال بتقنية TSMC N4P وعناقيد بمستوى الرف. [4][5][6]
- في 18 أغسطس 2026 سلّمت Etched أول رف إلى Jane Street، وجمعت 700 مليون دولار بتقييم 21 مليار دولار. [4]
- في يوليو 2026 أفادت TechCrunch بأن Etched أغلقت جولة Series C بقيمة 300 مليون دولار بقيادة Sequoia وبتقييم 10.3 مليار دولار، بمشاركة SK hynix وJane Street. [6]
- في 18 ديسمبر 2026 أفادت OpenAI بأن نماذجها أنشأت نواة Kimi-K3 Gated MLA لعتاد Etched بلغت 97% من خط السقف النظري خلال 28 ساعة. [1][2]
- أفادت OpenAI بزيادة 14.21% في إنتاجية مرحلة التعبئة لنموذج Kimi-K3 2.8T المحسّن يدوياً خلال 30 ساعة، وبمكاسب في فك تشفير DeepSeek-V3.1 بحجم 671B بنسبة 27% عند C=1 و49% عند C=16 و116% عند C=256. [1]
- ينطبق رقم 97% من خط السقف النظري على تجربة نواة Gated MLA واحدة فقط، ولا يثبت إعادة إنتاجه بشكل مستقل ولا الإنتاجية الكاملة للنموذج في الإنتاج. [1][2]

## الجدول الزمني

- 2022: تأسست Etched لتطوير رقائق استدلال متخصصة للذكاء الاصطناعي. [6][7]
- 2024-06-25: أغلقت Etched جولة Series A بقيمة 120 مليون دولار لتطوير رقاقة Sohu للمحولات على عملية TSMC بحجم 4 نانومتر. [7]
- 2026-07-23: أغلقت Etched جولة Series C بقيمة 300 مليون دولار وبتقييم 10.3 مليار دولار بقيادة Sequoia. [6]
- 2026-08-18: سلّمت Etched أول رف إلى Jane Street، وجمعت 700 مليون دولار بتقييم 21 مليار دولار. [4]
- 2026-12-18: أعلنت OpenAI وEtched عن نتائج تحسين آلي للنوى بلغت 97% من خط السقف النظري على نواة Kimi-K3 Gated MLA. [1][2]

## المصادر

1. From better models to faster inference with Etched. OpenAI. نُشر 2026-12-18. https://openai.com/index/faster-inference-with-etched/ (تم التحقق 2026-12-20; tier 3: official site)
2. OpenAI Says Models Tuned Kimi-K3 Kernel to 97% of Roofline. TokenPost. نُشر 2026-12-18. https://www.tokenpost.com/news/technology/78607 (تم التحقق 2026-12-20; tier 2: academic or news)
3. OpenAI models tune an Etched chip kernel to 97% of peak in 28 hours. Dealroom News. نُشر 2026-12-19. https://dealroom.co/news/183494-openai-models-tune-an-etched-chip-kernel-to-97-of-peak-in-28-hours/ (تم التحقق 2026-12-20; tier 2: academic or news)
4. From Zero to One. Etched. نُشر 2026-08-18. https://www.etched.com/progress/from-zero-to-one (تم التحقق 2026-12-20; tier 3: official site)
5. Etched. Etched. https://www.etched.com/ (تم التحقق 2026-12-20; tier 3: official site)
6. AI chip startup Etched defies skeptics, hits $10.3B valuation from big-name investors. TechCrunch. نُشر 2026-07-23. https://techcrunch.com/2026/07/23/ai-chip-startup-etched-defies-skeptics-hits-10-3b-valuation-from-big-name-investors/ (تم التحقق 2026-12-20; tier 2: academic or news)
7. Etched is building an AI chip that only runs one type of model. TechCrunch. نُشر 2024-06-25. https://techcrunch.com/2024/06/25/etched-is-building-an-ai-chip-that-only-runs-transformer-models/ (تم التحقق 2026-12-20; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "إتشد (Etched)." الإصدار bd1bcbd5, 2026-12-20. https://mimirwiki.com/ar/wiki/etched
---

Canonical page: [https://mimirwiki.com/ar/wiki/etched](https://mimirwiki.com/ar/wiki/etched)
