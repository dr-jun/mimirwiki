---
title: "Google GNM Body"
subtitle: "نموذج جسم بشري ثلاثي الأبعاد كامل وبارامتري بإصدار معاينة مرخّص بموجب Apache 2.0، ضمن منظومة GNM من Google"
canonical_url: https://mimirwiki.com/ar/wiki/google-gnm-body
language: ar
page_class: entity
revision_sha256: 1c4c1a0847979d509115d61188286ae73674eee8eef103237df12662f4aa05bd
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/google-gnm-body.md
  txt: https://mimirwiki.com/ar/wiki/google-gnm-body.txt
  json: https://mimirwiki.com/ar/wiki/google-gnm-body.json
  jsonld: https://mimirwiki.com/ar/wiki/google-gnm-body.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-gnm-body
  ko: https://mimirwiki.com/ko/wiki/google-gnm-body
  ja: https://mimirwiki.com/ja/wiki/google-gnm-body
  zh: https://mimirwiki.com/zh/wiki/google-gnm-body
  es: https://mimirwiki.com/es/wiki/google-gnm-body
  de: https://mimirwiki.com/de/wiki/google-gnm-body
  fr: https://mimirwiki.com/fr/wiki/google-gnm-body
  pt: https://mimirwiki.com/pt/wiki/google-gnm-body
  ru: https://mimirwiki.com/ru/wiki/google-gnm-body
  it: https://mimirwiki.com/it/wiki/google-gnm-body
  hi: https://mimirwiki.com/hi/wiki/google-gnm-body
---

> Canonical page: [https://mimirwiki.com/ar/wiki/google-gnm-body](https://mimirwiki.com/ar/wiki/google-gnm-body)

# Google GNM Body

> جزء من منظومة GNM (وتُنطق مثل كلمة genome)، ويجمع GNM Body بين 352 بُعدًا مستقلًا للهوية (61 بُعدًا لمقاييس الهيكل العظمي المحوري و291 بُعدًا للسطح والأجزاء) وفضاء تعابير الوجه البالغ 383 بُعدًا في GNM Head، مع تهيكل (rig) بـ88 مفصلًا وتشويه بالمزج الخطي (LBS) بطريقة swing-twist الإجرائية. يعمل أصلًا مع NumPy وJAX وPyTorch وTensorFlow بإصدار Python 3.12 فما فوق (تم الاختبار على 3.13). لا يتضمن هذا الإصدار الأولي تصحيحات وضعيات مدرّبة، وتخطط Google لإضافتها لاحقًا دون تغيير الواجهة البرمجية.

Google GNM Body (اختصارًا لـ Generative aNthropometric Model of the Human Body) نموذج بشري ثلاثي الأبعاد مفتوح المصدر، خطي بالكامل وقابل للتفاضل وبارامتري، أصدرته Google في إصدار معاينة بتاريخ 21 ديسمبر 2026 بموجب رخصة Apache 2.0. يوحّد الجسم والرأس والوجه والعينين والأسنان واللسان واليدين المفصلية في شبكة واحدة بطوبولوجيا من 37,105 رأس (vertex).

**يُعرف أيضاً بـ:** GNM Body, Generative aNthropometric Model of the Human Body, google/GNM

## حقائق أساسية

- **إصدار المعاينة:** 21 ديسمبر 2026 (الإصدار 4.0) [4]
- **الرخصة:** Apache 2.0 [6]
- **طوبولوجيا الشبكة:** 37,105 رأسًا / 74,000 مثلث [3]
- **الهوية / التعابير:** 352 بُعدًا للهوية / 383 بُعدًا للتعابير [3]
- **الأطر الخلفية و Python:** NumPy وJAX وPyTorch وTensorFlow (Python 3.12 فما فوق) [3]

## معلومات أساسية

- **الاسم:** Google GNM Body (معاينة) [1]
- **المطوّر:** Google [8]
- **المنظومة:** GNM (وتُنطق 'genome') [2]
- **الرخصة:** Apache 2.0 (للاستخدام التجاري والبحثي) [6]
- **ارتفاع القالب:** 1.708 م (وضعية A المرتكزة على الأرض) [3]
- **الرؤوس / الأوجه:** 37,105 رؤوس؛ 37,000 رباعي / 74,000 مثلث [3]
- **التهيكل:** 64 مفصلًا تحكميًا + 24 مفصل تشويه مساعد = 88 مفصل LBS [3]
- **عدد النجوم على GitHub (حتى 22 ديسمبر):** 8,092 نجمة / 726 نسخة متفرعة (fork) [8]

## نظرة عامة على Google GNM Body والمنظومة

**Google GNM Body** توسّع **GNM** (Generative aNthropometric Model، وتُنطق `/ˈdʒiː.noʊm/` مثل كلمة *genome*)، وهي منظومة Google المفتوحة المصدر من النماذج البشرية ثلاثية الأبعاد البارامترية وأدوات الإدراك، المستضافة في `google/GNM` بموجب رخصة **Apache 2.0** (مجانية للاستخدام التجاري وغير التجاري).[2][4][6] ومن المحطات السابقة في المستودع تقرير **GNM Head** التقني (`arXiv:2607.23687`) في 28 يوليو 2026، و**GNM Prediction** (استدلال الرأس من صورة أحادية وملاءمته) في 17 ديسمبر 2026، ثم معاينة **GNM Body** في **21 ديسمبر 2026**.[4][5]

تُوزَّع الأوزان عبر Hugging Face (`google/gnm-v4`) باستخدام المحدد `GNMVariant.BODY` إلى جانب `GNMVariant.HEAD`.[7] ورغم أن النموذجين يشتركان في الواجهة البرمجية نفسها وفضاء تعابير الوجه البالغ 383 بُعدًا، **فمعاملات الهوية للرأس والجسم غير قابلة للتبادل**.[1][7] وحتى 22 ديسمبر 2026، كان مستودع `google/GNM` (الذي أُنشئ في 23 مارس 2026) يسجّل **8,092 نجمة** و**726 نسخة متفرعة**.[8]

## فضاء الشكل والتهيكل في Google GNM Body

يستخدم GNM Body شبكة واحدة بعدد **37,105 رأسًا** (37,000 رباعي الأضلاع / 74,000 مثلث) تغطي جلد الجسم الكامل واليدين وكرتي العين والأسنان/اللثة واللسان، مع ارتفاع قالب بلا معاملات في وضعية A المرتكزة على الأرض يبلغ **1.708 م**.[3] وصياغته الخطية البحتة لا تحتوي على أي طبقات عصبية، وتفصل بين **352 بُعدًا للهوية** و**383 بُعدًا لتعابير الوجه**:[1][3]

| الفضاء الجزئي | الأبعاد | النطاق |
| --- | --- | --- |
| مقياس الهيكل (`skel_*`) | 61 | مقاييس محورية لكل عظمة (5 للجذع والرقبة والرأس، و48 للذراع واليد والأصابع، و8 للساق والقدم وأصابع القدم) |
| هوية الجسم المتبقية (`body_000..099`) | 100 | تشوهات الأنسجة الرخوة والبنية على هيكل عظمي ثابت |
| فروق هوية الرأس | 183 | الوجه والرأس (100)، والأسنان واللثة (80)، وكرتا العين (3) |
| فروق هوية اليد (`hand_000..007`) | 8 | أنماط يد ثنائية متعامدة |
| تعابير الوجه (مشتركة مع Head) | 383 | العينان اليسرى واليمنى (100 لكل منهما)، والجزء السفلي من الوجه (150)، واللسان (32)، والحدقة (1) |

للتحريك (**195 درجة حرية**)، يجمع GNM Body بين **64 مفصلًا تحكميًا مصطفًا مع العظام** و**24 مفصل تشويه مساعدًا إجرائيًا بطريقة swing-twist** (أي **88 مفصل LBS** إجمالًا) لتقليل انهيار شكل غلاف الحلوى (candy-wrapper) عند التواء الأطراف.[1][3] وتتيح مصفوفة `skeletal_pca_mapping` بحجم 61 × 61 للمطورين أخذ عينات من نسب بشرية مترابطة من متغيرات كامنة عشوائية معيارية، أو تعديل أطوال كل عظمة مباشرة.[3]

## حدود المعاينة ومتطلبات الإعداد في Google GNM Body

يحدد دليل GNM Body متطلب **Python 3.12 فما فوق** (مع إشارة صفحة المنظومة الرئيسية إلى الاختبار على **Python 3.13**)، ويوفر واجهات خلفية أصلية لـ**NumPy وJAX وPyTorch وTensorFlow** بأبعاد دفعات (batch) اختيارية.[2][3]

تتضمن Google في صفحة المشروع **إخلاء مسؤولية صريحًا بشأن معاينة النموذج**: يُطلق هذا الإصدار الأولي **دون تصحيحات وضعيات مدرّبة**، ويعتمد حصريًا على تشويه المزج الخطي (LBS) مع تهيكل التواء والدوران (swing-twist) بـ88 مفصلًا.[1] وتذكر Google أن تصحيحات الوضعيات المدرّبة ستصل في إصدار لاحق **دون تغيير الواجهة البرمجية**، بما يتيح للمتبنّين الأوائل الترقية بسلاسة.[1]

## بنود غير مؤكدة في Google GNM Body

حتى 22 ديسمبر 2026، لا تحدد الوثائق الرسمية **موعد إصدار تصحيحات الوضعيات المدرّبة**، ولا **نموذجًا كاملًا للجسم للإدراك والملاءمة** مماثلًا لـ GNM Head Prediction، ولا **معايير دقة كمية** تقارن GNM Body بنماذج الجسم البارامترية الخارجية مثل SMPL-X أو MHR.[1][4][5]

## الأسئلة الشائعة

### ما هو Google GNM Body؟

Google GNM Body نموذج جسم بشري ثلاثي الأبعاد كامل، مفتوح المصدر وقابل للتفاضل وبتعديل بارامتري، أُطلق في إصدار معاينة في 21 ديسمبر 2026. يجمع الجسم والوجه واليدين والأسنان والعينين واللسان في شبكة واحدة من 37,105 رؤوس بموجب رخصة Apache 2.0. [3][4]

### هل يمكن استخدام معاملات هوية GNM Head مباشرة في GNM Body؟

لا. فرغم أن GNM Body يشترك مع GNM Head في الواجهة البرمجية وفضاء تعابير الوجه البالغ 383 بُعدًا، فإن فضاء هويته مستقل، ومعاملات الهوية غير قابلة للتبادل. [1][7]

### ما الذي يحذّر منه إخلاء مسؤولية معاينة GNM Body؟

يُطلق الإصدار دون تصحيحات وضعيات مدرّبة (ودون أي طبقات عصبية)، ويستخدم تشويه المزج الخطي مع تهيكل تواء ودوران بـ88 مفصلًا. وتخطط Google لإضافة تصحيحات الوضعيات المدرّبة لاحقًا دون كسر الواجهة البرمجية. [1][3]

### ما أطر التعلم الآلي وإصدارات Python المدعومة؟

يوفر GNM Body واجهات خلفية أصلية لـ NumPy وJAX وPyTorch وTensorFlow، ويتطلب Python 3.12 فما فوق (تم الاختبار على Python 3.13). [2][3]

### هل يُسمح باستخدام GNM Body في المشاريع التجارية؟

نعم. مستودع google/GNM وإصدار Hugging Face 4.0 مرخّصان بموجب رخصة Apache 2.0 المتساهلة، التي تشمل التطبيقات البحثية والتجارية. [2][6][7]

## جمل قابلة للاقتباس

- أصدرت Google إصدار معاينة GNM Body في 21 ديسمبر 2026، ضمن مستودع google/GNM المرخّص بموجب Apache 2.0. [4][6]
- يمثل GNM Body الجسم الكامل واليدين والعينين والأسنان واللثة واللسان في شبكة واحدة من 37,105 رؤوس (74,000 مثلث) مع قالب وضعية A بارتفاع 1.708 م. [3]
- يفصل النموذج بين 352 بُعدًا للهوية (61 هيكليًا، و100 للجسم، و183 للرأس، و8 لليد) وبين 383 بُعدًا لتعابير الوجه المشتركة مع GNM Head. [1][3]
- يستخدم تحريك الوضعيات 64 مفصلًا تحكميًا مصطفًا مع العظام و24 مفصل تواء ودوران مساعدًا إجرائيًا (88 مفصل LBS، و195 درجة حرية). [3]
- يُطلق الإصدار دون تصحيحات وضعيات مدرّبة ويعتمد على تشويه المزج الخطي، وتخطط Google لإضافة تصحيحات الوضعيات لاحقًا دون تغيير الواجهة البرمجية. [1]
- يدعم GNM Body مكتبات NumPy وJAX وPyTorch وTensorFlow على Python 3.12 فما فوق (تم الاختبار على 3.13). [2][3]

## الجدول الزمني

- 2026-03-23: إنشاء مستودع google/GNM على GitHub. [8]
- 2026-07-28: إصدار التقرير التقني الرسمي لـ GNM Head (arXiv:2607.23687). [4]
- 2026-12-17: إطلاق منظومة الإدراك GNM Prediction لـ GNM Head. [4][5]
- 2026-12-21: إطلاق معاينة GNM Body بموجب Apache 2.0 مع أوزان الإصدار 4.0 على Hugging Face. [4][7]

## المصادر

1. GNM Body: A Generative Anthropometric Model of the Human Body. Google. https://google.github.io/GNM/body/index.html (تم التحقق 2026-12-22; tier 3: official site)
2. GNM: The blueprint of digital humans. Google. https://google.github.io/GNM/ (تم التحقق 2026-12-22; tier 3: official site)
3. README_BODY.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/shape/README_BODY.md (تم التحقق 2026-12-22; tier 3: official site)
4. README.md (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/README.md (تم التحقق 2026-12-22; tier 3: official site)
5. GNM Prediction README (google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/gnm/prediction/README.md (تم التحقق 2026-12-22; tier 3: official site)
6. LICENSE (Apache 2.0, google/GNM). Google (GitHub). https://raw.githubusercontent.com/google/GNM/main/LICENSE (تم التحقق 2026-12-22; tier 3: official site)
7. google/gnm-v4 model card. Google (Hugging Face). https://huggingface.co/google/gnm-v4 (تم التحقق 2026-12-22; tier 3: official site)
8. google/GNM Repository Metadata. GitHub API. https://api.github.com/repos/google/GNM (تم التحقق 2026-12-22; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Google GNM Body." الإصدار 1c4c1a08, 2026-12-22. https://mimirwiki.com/ar/wiki/google-gnm-body
---

Canonical page: [https://mimirwiki.com/ar/wiki/google-gnm-body](https://mimirwiki.com/ar/wiki/google-gnm-body)
