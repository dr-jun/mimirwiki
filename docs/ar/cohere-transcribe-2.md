---
title: "Cohere Transcribe 2"
subtitle: "عائلة نماذج مفتوحة الأوزان من Cohere للتعرّف الآلي على الكلام، بترخيص Apache 2.0 وطوابع زمنية على مستوى الكلمات"
canonical_url: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
language: ar
page_class: entity
revision_sha256: e2a1435fd0158227b1b18d16561aa03ab4d3769443cb3fb80db4114f2aa8c4aa
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/ar/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/ar/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/ar/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/ar/wiki/cohere-transcribe-2](https://mimirwiki.com/ar/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> أصدرت Cohere عائلة نماذج التعرّف على الكلام Cohere Transcribe 2 في 7 ديسمبر 2026 بترخيص Apache 2.0، بنسخة أساسية بملياري معلمة (cohere-transcribe-2.0) ونسخة Nano بـ450 مليون معلمة (cohere-transcribe-2.0-nano). يفرّغ كلا النموذجين الكلام في 14 لغة منها الكورية، ويولّدان طوابع زمنية للكلمات بدقة 10 مللي ثانية من عملية الترميز نفسها، ويتيحان التفريغ الحرفي أو المنقّح. ووفقًا لـCohere، بلغ معدل الخطأ على مستوى الكلمات (WER) بالإنجليزية 4.39% للنموذج الأساسي و5.22% لنموذج Nano.

Cohere Transcribe 2 عائلة نماذج مفتوحة الأوزان للتعرّف الآلي على الكلام (ASR)، أصدرتها Cohere في 7 ديسمبر 2026 بترخيص Apache 2.0. تضم العائلة نموذجًا أساسيًا بملياري معلمة (cohere-transcribe-2.0) ونموذجًا مصغّرًا بـ450 مليون معلمة (cohere-transcribe-2.0-nano)، وتدعم 14 لغة منها الكورية، إلى جانب الكشف التلقائي عن اللغة والطوابع الزمنية على مستوى الكلمات.

**يُعرف أيضاً بـ:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## حقائق أساسية

- **تاريخ الإصدار:** 2026-12-07 [1]
- **أحجام النماذج:** مليارا معلمة (الأساسي) و450 مليون معلمة (Nano) [3]
- **الترخيص:** Apache 2.0 [3]
- **اللغات المدعومة:** 14 لغة، منها الكورية [3]
- **معدل الخطأ المعلَن على مستوى الكلمات بالإنجليزية:** 4.39% (مليارا معلمة) / 5.22% (Nano) [1]

## معلومات أساسية

- **المطوّر:** Cohere / Cohere Labs [5]
- **تاريخ الإصدار:** 2026-12-07 [1]
- **معرّفات النماذج:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **عدد المعلمات:** مليارا معلمة للنموذج الأساسي و450 مليون معلمة لنموذج Nano، أي نحو نصف مليار في ملخّص الورقة التقنية [3]
- **الترخيص:** Apache 2.0 (أوزان مفتوحة وإتاحة عبر واجهة برمجة التطبيقات) [3]
- **اللغات:** 14 لغة (الإنجليزية والكورية واليابانية والصينية والعربية، وتسع لغات أخرى هي ثماني لغات أوروبية والفيتنامية) [3]
- **دقة الطوابع الزمنية:** 10 مللي ثانية على مستوى الكلمات، من دون أداة محاذاة منفصلة [7]
- **الحد الأقصى لحجم الملف عبر واجهة برمجة التطبيقات:** 25 ميغابايت (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## نماذج Cohere Transcribe 2 وترخيصها

أصدرت Cohere عائلة Cohere Transcribe 2 في 7 ديسمبر 2026، وأتاحت أوزانها المفتوحة على Hugging Face بترخيص Apache 2.0، إلى جانب الوصول المستضاف عبر نقطة نهاية تفريغ الصوت (Audio Transcriptions) في واجهة Cohere وعمليات النشر المخصّصة عبر Model Vault.[1][3][4][5][6] تضم العائلة نموذجين يستقبلان الصوت ويخرجان النص ويستخدمان مخطط واجهة برمجة التطبيقات نفسه. خُصّص `cohere-transcribe-2.0`، الذي يضم ملياري معلمة، للتفريغ عالي الدقة للاجتماعات والمحتوى الإعلامي والتسجيلات المشوّشة أو الملتقطة من مسافة بعيدة. أما `cohere-transcribe-2.0-nano`، الذي يضم 450 مليون معلمة قُرّبت إلى نصف مليار في ملخّص الورقة التقنية، فخُصّص للحواسيب المحمولة والهواتف والأجهزة الطرفية وأعباء العمل التي تتطلب معدلات معالجة مرتفعة.[2][3][7]

## قدرات Cohere Transcribe 2 ولغاته وحدوده

يدعم كل من Cohere Transcribe 2 وTranscribe 2 Nano أربع عشرة لغة، هي الإنجليزية والفرنسية والألمانية والإيطالية والإسبانية والبرتغالية واليونانية والهولندية والبولندية والصينية المندرينية واليابانية والكورية والفيتنامية والعربية.[3] تقبل واجهة برمجة التطبيقات ملفات الصوت بصيغ FLAC وMP3 وMPEG وMPGA وOGG وWAV حتى حجم 25 ميغابايت.[3]

تشمل القدرات المضافة مقارنةً بنموذج الجيل الأول `cohere-transcribe-03-2026` طوابع زمنية لبداية كل كلمة ونهايتها بدقة 10 مللي ثانية، يولّدها المُرمِّز مباشرةً في المرور نفسه من دون أداة محاذاة منفصلة، والكشف التلقائي عن اللغة (`language=auto`)، وإمكانية الاختيار بين التفريغ الحرفي (`verbatim`) الذي يحافظ على مظاهر التلعثم والتردد، والتفريغ المنقّح (`clean`) الذي يحذف الكلمات الحشوية.[2][7] وتتيح رؤوس توليد الطوابع الزمنية في المُرمِّز أيضًا إجراء المحاذاة القسرية بصورة مستقلة.[7] وتوضح وثائق Cohere الرسمية أن نماذج Cohere Transcribe مخصّصة لتفريغ الكلام إلى نص، ولا توفّر تمييز المتحدثين بحسب المقاطع (speaker diarization) أو ترجمة الكلام.[3]

## نتائج القياس المعلنة ومعدل المعالجة في Cohere Transcribe 2

وفقًا لتدوينة الإصدار والتقرير التقني اللذين نشرتهما Cohere في 7 ديسمبر 2026، حقّق `cohere-transcribe-2.0` متوسط معدل خطأ على مستوى الكلمات (WER) بلغ 4.39% عبر سبع مجموعات بيانات عامة باللغة الإنجليزية على لوحة Hugging Face Open ASR Leaderboard. ويمثّل ذلك انخفاضًا قدره 1.87 نقطة مئوية، أي تراجعًا في عدد الأخطاء بنسبة 30%، مقارنةً بـ`cohere-transcribe-03-2026` الذي بلغ معدل الخطأ لديه 6.26%.[1][2] وبلغ معدل الخطأ المعلَن لـ`cohere-transcribe-2.0-nano` بالإنجليزية 5.22%، مع نحو ربع عدد المعلمات.[1][2]

عبر ست لغات أوروبية على لوحة Open ASR Leaderboard، أعلنت Cohere متوسط معدل خطأ بلغ 2.55% للنموذج ذي الملياري معلمة و3.77% لنموذج Nano، كما أعلنت متوسطًا قدره 2.99% للنموذج ذي الملياري معلمة عبر 14 لغة في مجموعة FLEURS.[1] وأفادت ورقة Cohere التقنية بأن تشغيل المُرمِّز على إطارات صوتية مُجمّعة في vLLM حقّق معدل معالجة يعادل أربعة إلى سبعة أمثال ما تحققه نماذج التعرّف الآلي على الكلام المفتوحة المنافسة التي تدعم الطوابع الزمنية على مستوى الكلمات.[7] ونظرًا لاختلاف مقاييس التقييم بين اللغات، لا يمكن تطبيق معدلات الخطأ بالإنجليزية مباشرةً على دقة التفريغ بالكورية.[1][3]

## جوانب لم تُتحقّق منها جهات مستقلة في Cohere Transcribe 2 حتى ديسمبر 2026

حتى 8 ديسمبر 2026، وردت جميع المقاييس المنشورة للدقة والمحاذاة القسرية (FA-Bench) ومعدل المعالجة باستخدام vLLM في مواد الإصدار والتقرير التقني الصادرين عن Cohere نفسها.[1][7] وما زال من غير المؤكّد ما إذا كانت جهات خارجية مستقلة قد أعادت إنتاج النتائج، كما لم تتأكد دقة التفريغ بالكورية في بيئات التشغيل الفعلية عبر أنواع مختلفة من الميكروفونات ومجالات استخدام متنوعة، ولا زمن الاستجابة المقاس عند تشغيل Transcribe 2 Nano محليًا على أجهزة استهلاكية محددة.[1][7]

## الأسئلة الشائعة

### ما الفرق بين Cohere Transcribe 2 وTranscribe 2 Nano؟

يضم Cohere Transcribe 2 (cohere-transcribe-2.0) ملياري معلمة، ويستهدف تحقيق أعلى دقة ممكنة، بمعدل خطأ معلَن على مستوى الكلمات بالإنجليزية قدره 4.39%. ويضم Transcribe 2 Nano (cohere-transcribe-2.0-nano) 450 مليون معلمة، بمعدل خطأ معلَن قدره 5.22% بالإنجليزية، وهو موجّه للحواسيب المحمولة والهواتف والأجهزة الطرفية وأعباء العمل كبيرة الحجم. يدعم النموذجان اللغات الأربع عشرة نفسها وميزات الطوابع الزمنية نفسها. [1][2][3]

### هل يدعم Cohere Transcribe 2 اللغة الكورية والطوابع الزمنية على مستوى الكلمات؟

نعم. يدعم كل من النموذج ذي الملياري معلمة ونموذج Nano أربع عشرة لغة منها الكورية، إلى جانب الكشف التلقائي عن اللغة وتوليد طوابع زمنية لبداية كل كلمة ونهايتها بدقة 10 مللي ثانية في عملية الترميز نفسها. [2][3][7]

### هل يدعم Cohere Transcribe 2 تمييز المتحدثين بحسب المقاطع أو ترجمة الكلام؟

لا. توضح وثائق Cohere الرسمية أن نماذج Transcribe مخصّصة للتعرّف الآلي على الكلام، ولا توفّر تمييز المتحدثين بحسب المقاطع أو ترجمة الكلام. [3]

### هل يمكن استضافة Cohere Transcribe 2 ذاتيًا بموجب ترخيص مفتوح؟

نعم. أُتيحت أوزان كل من cohere-transcribe-2.0 وcohere-transcribe-2.0-nano على Hugging Face بترخيص Apache 2.0، مع دعم تشغيلهما عبر vLLM وخيارات للوصول عبر واجهة برمجة تطبيقات تستضيفها Cohere. [3][5][6][7]

## جمل قابلة للاقتباس

- في 7 ديسمبر 2026، أصدرت Cohere نموذج cohere-transcribe-2.0 بملياري معلمة ونموذج cohere-transcribe-2.0-nano بـ450 مليون معلمة، بترخيص Apache 2.0. [1][3][5][6]
- يدعم كلا نموذجي Cohere Transcribe 2 أربع عشرة لغة منها الكورية، والكشف التلقائي عن اللغة، والتفريغ الحرفي والمنقّح، والطوابع الزمنية على مستوى الكلمات بدقة 10 مللي ثانية. [2][3][7]
- أعلنت Cohere أن متوسط معدل الخطأ على مستوى الكلمات عبر سبع مجموعات بيانات باللغة الإنجليزية بلغ 4.39% لنموذج Transcribe 2 و5.22% لنموذج Transcribe 2 Nano، مقابل 6.26% لنموذج cohere-transcribe-03-2026. [1][2]
- تفيد ورقة Cohere التقنية بأن معدل المعالجة في vLLM يعادل أربعة إلى سبعة أمثال معدل النماذج المفتوحة المنافسة للتعرّف الآلي على الكلام التي تدعم الطوابع الزمنية على مستوى الكلمات وإجراء المحاذاة القسرية بصورة مستقلة. [7]
- تقبل واجهة Cohere لتفريغ الصوت (Audio Transcriptions API) ملفات بصيغ FLAC وMP3 وMPEG وMPGA وOGG وWAV حتى حجم 25 ميغابايت. [3]

## الجدول الزمني

- 2026-03-01: تصدر Cohere نموذجها من الجيل الأول للتعرّف على الكلام، cohere-transcribe-03-2026، بملياري معلمة. [3]
- 2026-07-01: تصدر Cohere نموذج cohere-transcribe-arabic-07-2026، وهو نسخة من نموذج الجيل الأول خضعت للضبط الدقيق للغة العربية. [3]
- 2026-12-07: تصدر Cohere نموذج Cohere Transcribe 2 بملياري معلمة ونموذج Transcribe 2 Nano بـ450 مليون معلمة بترخيص Apache 2.0، مع طوابع زمنية على مستوى الكلمات وكشف تلقائي عن اللغة، وتنشر تقريرًا تقنيًا. [1][2][7]

## المصادر

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. نُشر 2026-12-07. https://cohere.com/blog/transcribe-2 (تم التحقق 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. نُشر 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (تم التحقق 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. نُشر 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (تم التحقق 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. نُشر 2026-12-07. https://docs.cohere.com/v2/docs/models (تم التحقق 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). نُشر 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (تم التحقق 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). نُشر 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (تم التحقق 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. نُشر 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (تم التحقق 2026-12-08; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Cohere Transcribe 2." الإصدار e2a1435f, 2026-12-08. https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/ar/wiki/cohere-transcribe-2](https://mimirwiki.com/ar/wiki/cohere-transcribe-2)
