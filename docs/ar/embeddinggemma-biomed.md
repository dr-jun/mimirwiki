---
title: "EmbeddingGemma for Biomedicine"
subtitle: "نموذج التضمين الطبي الحيوي متعدد الوسائط مفتوح الأوزان من جوجل للبحث الطبي المحلي والتصنيف والـ RAG"
canonical_url: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
language: ar
page_class: entity
revision_sha256: b7c15a5bf432d832c80b896ca051305df14edafa5a3793d2f2549b6d95722b7d
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  ru: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/ar/wiki/embeddinggemma-biomed](https://mimirwiki.com/ar/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> بناءً على EmbeddingGemma 2 (المبني على Gemma 4)، تتيح نقطة التحقق الموحدة ذات الـ 740 مليون معامل للمطورين تحميل 270 مليون معامل نشط للنص فقط (حوالي 550 ميجابايت من الذاكرة) أو 440 مليون للنص والرؤية (حوالي 880 ميجابايت في bfloat16)، مع دعم نافذة سياق تبلغ 8192 رمزاً، واختصار Matryoshka إلى 512 أو 256 بُعداً، والتنفيذ على الجهاز باستخدام LiteRT-LM. تقرر جوجل تفوقها في 32 من أصل 33 مهمة طبية حيوية أساسية مقارنة بخطوط الأساس المتخصصة، مشيرة إلى أن الأوزان تخضع لشروط استخدام HAI-DEF وتتطلب التحقق الخاص بالمهمة قبل أي استخدام في منتجات سريرية. تظل القابلية للتكرار في المستشفيات المستقلة غير مؤكدة.

EmbeddingGemma for Biomedicine هو نموذج تضمين متعدد الوسائط مدمج مفتوح الأوزان أصدرته جوجل في 17 ديسمبر 2026 تحت مظلة أسس مطوري الذكاء الاصطناعي الصحي (HAI-DEF)، والذي يقوم بربط الصور الطبية والنصوص السريرية وملفات تعبير الجينات الخلوية الفردية في فضاء متجهي مشترَك أبعاده 768.

**يُعرف أيضاً بـ:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## حقائق أساسية

- **المطور:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **تاريخ الإصدار:** 17 ديسمبر 2026 [1]
- **الهندسة والحجم:** قاعدة EmbeddingGemma 2 / Gemma 4؛ 740 مليون مدمجة (270 مليون نص، 440 مليون نص+رؤية) [2]
- **المخرجات والسياق:** متجهات بأبعاد 768 (قابلة للاختصار إلى 512/256 عبر MRL)؛ سياق 8192 رمزاً [2]
- **شروط الاستخدام:** شروط استخدام Health AI Developer Foundations (HAI-DEF) [6]

## معلومات أساسية

- **المطور:** Google Health / Google [1]
- **تاريخ الإصدار:** 17 ديسمبر 2026 [1]
- **الهندسة الأساسية:** EmbeddingGemma 2 (المبني على Gemma 4) [2]
- **الوسائط:** صور طبية (ثنائية الأبعاد/متعددة الزوايا)، نص سريري، تعبير جيني خلوي فردي [2]
- **بعد المتجه:** 768 بُعداً (اختصار MRL إلى 512 أو 256 بُعداً) [2]
- **الدعم على الجهاز:** حزم LiteRT-LM (270 مليون، 440 مليون، 740 مليون) [3]

## النظرة العامة والنطاق متعدد الوسائط

في 17 ديسمبر 2026، أصدرت جوجل نموذج EmbeddingGemma for Biomedicine كجزء من حزمة أسس مطوري الذكاء الاصطناعي الصحي (HAI-DEF)[1][2]. بدلاً من توليد إجابات نثرية مباشرة، يخرج النموذج تضمينات رقمية بحيث يمكن للمطورين بناء سير عمل بحث محلي وخاص، وتصنيف، وتوليد معزز بالاسترجاع (RAG) عبر بيانات الرعاية الصحية غير المتجانسة دون نقل سجلات المرضى إلى خوادم خارجية[2]. وهو يسقط الصور الطبية ثنائية الأبعاد والمتعددة الزوايا (الأشعة، التصوير الشعاعي للثدي، الأمراض الجلدية، طب العيون، علم الأنسجة المرضية)، والنصوص السريرية (السجلات الصحية الإلكترونية، الملاحظات، الإرشادات، الأدبيات الطبية الحيوية)، وملفات تعبير الجينات الخلوية الفردية المتسلسلة في فضاء متجهي واحد أبعاده 768[2]

## التصميم المعياري، نافذة السياق، والتنفيذ على الجهاز

بناءً على EmbeddingGemma 2 (الذي يستخدم Gemma 4)، تتميز نقطة التحقق الموحدة ذات الـ 740 مليون معامل بأنها معيارية: يمكن للمطورين تحميل 270 مليون معامل نشط لأحمال عمل النص فقط (حوالي 550 ميجابايت من الذاكرة النشطة في bfloat16) أو 440 مليون معامل نشط للنص والرؤية (حوالي 880 ميجابايت في bfloat16)، مع إسقاط جميع المتغيرات في نفس الفضاء المتجهي[2]. يدعم النموذج نافذة سياق تبلغ 8192 رمزاً قادرة على ترميز تقارير الأشعة الكاملة، أو ملخصات مرضى FHIR متعددة الموارد، أو صور الأشعة السينية للثدي ذات الزوايا الأربع في تمريرة واحدة، ويدعم اختصار Matryoshka Representation Learning (MRL) من 768 إلى 512 أو 256 بُعداً لمؤشرات المتجهات الأصغر[2]. توزع جوجل الأوزان عبر Google Cloud Model Garden، وHugging Face، وKaggle، ومستودع GitHub الخاص بـ Google Health، وحزم LiteRT-LM على الجهاز الموثقة في Google AI Edge[3][4][5]

## تقييمات المطورين وشروط الاستخدام

في وثائق المطورين الخاصة بها، تقرر جوجل أن EmbeddingGemma for Biomedicine يتفوق على خطوط الأساس المتخصصة في 32 من أصل 33 مهمة طبية حيوية أساسية، بما في ذلك 26 من أصل 27 معياراً للصور والنصوص السريرية مقابل MedSigLIP وجميع المعايير الستة للمسبار الخطي البشري الفردي مقابل scFoundation[2]. أدى دمج الصور الشعاعية للثدي متعددة الزوايا إلى رفع معدل AUROC للصفر (zero-shot) لـ BI-RADS على VinDr-Mammo من 63.91 (زاوية واحدة) إلى 75.29 (أربع زوايا)، وأدى إقران النموذج بـ MedGemma 2 26B A4B إلى تحسين الأداء عبر جميع معايير RAG السريرية ومتعددة الوسائط العشرة[2]. تخضع أوزان النموذج لشروط استخدام Health AI Developer Foundations، وتشير بطاقة نموذج جوجل إلى أن النتائج المبلغ عنها تعكس معايير تقييم محددة وأن التطبيقات اللاحقة تتطلب تحققاً مخصصاً خاصاً بالمهمة[3][6]

## الأداء السريري غير المؤكد والقيود

اعتباراً من 18 ديسمبر 2026، تظل القابلية للتكرار في المستشفيات المستقلة للبحث والتصنيف، وتكاليف الحوسبة التشغيلية في الواقع عبر بيئات تكنولوجيا المعلومات السريرية المتنوعة، والموافقة التنظيمية لأي منتج تجاري للمستخدم النهائي مبني على EmbeddingGemma for Biomedicine غير مؤكدة[2][3][6]

## الأسئلة الشائعة

### ماذا يخرج EmbeddingGemma for Biomedicine؟

يخرج متجهات رقمية بأبعاد 768 (قابلة للاختصار إلى 512 أو 256 بُعداً عبر Matryoshka Representation Learning) للبحث عن التشابه والتصنيف واسترجاع RAG بدلاً من توليد نص سريري حر الشكل. [2]

### ما هي أنواع البيانات الطبية الحيوية التي يمكنه دمجها معاً؟

يقوم بترميز الصور الطبية ثنائية الأبعاد والمتعددة الزوايا (الأشعة، التصوير الشعاعي للثدي، الأمراض الجلدية، طب العيون، علم الأنسجة المرضية)، والنصوص السريرية (السجلات الصحية الإلكترونية، الملاحظات، الإرشادات، الأدبيات)، وملفات تعبير الجينات الخلوية الفردية المتسلسلة في فضاء متجهي مشترَك واحد. [2]

### هل يمكن تشغيل EmbeddingGemma for Biomedicine محلياً أو على الجهاز؟

نعم. فهو يستخدم حوالي 550 ميجابايت (270 مليون للنص فقط) أو 880 ميجابايت (440 مليون للنص والرؤية) في bfloat16 ويتم توزيعه مع حزم LiteRT-LM على الجهاز لسير العمل المحلي في المستشفيات أو الحواف. [2][3][4]

### ما هي الرخصة أو الشروط التي تحكم أوزان النموذج؟

يخضع استخدام أوزان EmbeddingGemma for Biomedicine لشروط استخدام Health AI Developer Foundations (HAI-DEF) من جوجل، وتتطلب المنتجات الطبية المشتقة تحققاً مستقل خاصاً بالمهمة. [3][6]

## جمل قابلة للاقتباس

- أصدرت جوجل نموذج EmbeddingGemma for Biomedicine في 17 ديسمبر 2026 بموجب شروط HAI-DEF لربط الصور الطبية والنصوص السريرية وملفات الخلايا الفردية في فضاء متجهي مشترَك أبعاده 768. [1][2]
- تيح نقطة التحقق المعيارية ذات الـ 740 مليون معامل تحميل 270 مليون معامل نشط للنص (~550 ميجابايت) أو 440 مليون للنص والرؤية (~880 ميجابايت في bfloat16)، مع نافذة سياق تبلغ 8192 رمزاً واختصار MRL إلى 512 أو 256 بُعداً. [2]
- تقرر جوجل تفوقها في 32 من أصل 33 مهمة طبية حيوية أساسية على خطوط الأساس المتخصصة (بما في ذلك 26 من أصل 27 ضد MedSigLIP و6 من أصل 6 ضد scFoundation) وتحسينات عبر 10 معايير RAG باستخدام MedGemma 2 26B A4B. [2]
- توزع الأوزان عبر Model Garden وHugging Face وKaggle وGitHub وLiteRT-LM بموجب شروط استخدام HAI-DEF، مع ضرورة التحقق الخاص بالمهمة قبل النشر السريري. [3][4][5][6]

## الجدول الزمني

- 2024-11-15: تحديث جوجل لشروط استخدام Health AI Developer Foundations (HAI-DEF) التي تحكم أوزان نموذج الذكاء الاصطناعي الصحي المفتوح الخاص بها. [6]
- 2026-12-17: تعلن جوجل عن EmbeddingGemma for Biomedicine وتنشر وثائق المطورين وبطاقة النموذج والأوزان المفتوحة. [1][2][3]
- 2026-12-18: يقوم Google AI Edge بتحديث وثائق نشر LiteRT-LM على الجهاز لنموذج EmbeddingGemma for Biomedicine. [4]

## المصادر

1. EmbeddingGemma for Biomedicine Official Announcement. Google. نُشر 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (تم التحقق 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. نُشر 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (تم التحقق 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. نُشر 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (تم التحقق 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. نُشر 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (تم التحقق 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (تم التحقق 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. نُشر 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (تم التحقق 2026-12-18; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "EmbeddingGemma for Biomedicine." الإصدار b7c15a5b, 2026-12-18. https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/ar/wiki/embeddinggemma-biomed](https://mimirwiki.com/ar/wiki/embeddinggemma-biomed)
