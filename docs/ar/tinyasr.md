---
title: "TinyASR"
subtitle: "نموذج مجاني من Telegram لتحويل الكلام إلى نص يعمل محلياً على الجهاز"
canonical_url: https://mimirwiki.com/ar/wiki/tinyasr
language: ar
page_class: entity
revision_sha256: aaf24ddd11ace20056d308464812ca05661824bf34f1b88626fcb7ba5e51a281
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/tinyasr.md
  txt: https://mimirwiki.com/ar/wiki/tinyasr.txt
  json: https://mimirwiki.com/ar/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/ar/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  es: https://mimirwiki.com/es/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/ar/wiki/tinyasr](https://mimirwiki.com/ar/wiki/tinyasr)

# TinyASR

> TinyASR هو برنامج مجاني من Telegram لتحويل الكلام إلى نص محلياً على الجهاز دون إرسال الصوت إلى خوادم بعيدة. يبلغ حجم كل حزمة لغوية ما بين 30 و38 MiB تقريباً (36.0 MiB للكورية) عبر 75 لغة، ويستهلك نحو 120 MiB من ذاكرة RAM. يعمل البرنامج على الهواتف والحواسيب ومتصفحات الويب. وهو مرخص بموجب Apache License 2.0 (بعد التحول من GPL-3.0 في 29 ديسمبر 2026)، مما يتيح استخدامه في التطبيقات التجارية. تستند جميع أرقام الدقة والسرعة المنشورة إلى اختبارات أجراها مطور المشروع.

TinyASR هو برنامج مجاني للتعرف على الكلام أطلقته شركة Telegram لتحويل الكلمات المنطوقة إلى نص مباشرةً على الهاتف أو الحاسوب. ونظراً لأنه يعمل محلياً على الجهاز، فإنه لا يرسل المقاطع الصوتية إلى خادم بعيد. يتراوح حجم كل حزمة لغوية مضغوطة بين 30 و38 MiB تقريباً، وتغطي الحزم معاً 75 لغة ونظام كتابة فرعي.

**يُعرف أيضاً بـ:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## حقائق أساسية

- **الناشر:** Telegram (على Hugging Face: TelegramMessenger/TinyASR) [1]
- **حجم الحزمة اللغوية:** حوالي 30 إلى 38 MiB (الكورية: 36.0 MiB) (بتاريخ 2026-12-29) [2]
- **اللغات المدعومة:** 75 لغة ونظام كتابة فرعي (بتاريخ 2026-12-29) [2]
- **استهلاك الذاكرة:** حوالي 120 MiB من ذاكرة RAM (بتاريخ 2026-12-29) [2]
- **الترخيص:** Apache License 2.0 (تغير من GPL-3.0 في 2026-12-29) (بتاريخ 2026-12-29) [2]
- **المنصات:** الهواتف، وأجهزة سطح المكتب، ومتصفحات الويب (WebAssembly) [2]

## معلومات أساسية

- **المطور / الناشر:** Telegram (على GitHub: dkaraush/tinyasr) [1]
- **النوع:** مكتبة ونماذج للتعرف التلقائي على الكلام محلياً على الجهاز [2]
- **معمارية النموذج:** نسخة معدلة من Zipformer (مُكمّاة بدقة INT4) [1]
- **بيانات التدريب:** YODAS v3 (من ESPnet، بترخيص CC BY 3.0) [1]
- **اللغات المدعومة:** 75 لغة ونظام كتابة فرعي (بتاريخ 2026-12-29) [2]
- **حجم تنزيل الحزمة:** حوالي 30 إلى 38 MiB مضغوطة (إجمالي 38 حزمة) (بتاريخ 2026-12-29) [1]
- **حجم الحزمة الكورية:** 36.0 MiB (بتاريخ 2026-12-29) [2]
- **استهلاك الذاكرة:** حوالي 120 MiB من ذاكرة RAM (بتاريخ 2026-12-29) [2]
- **كاشف اللغة:** tinylid (يدعم 78 لغة، بحجم ~4 MiB، يعتمد على مُرمِّز Whisper-tiny) [2]
- **لغة بيئة التشغيل:** Rust (مع واجهة C API وWebAssembly) [2]
- **الترخيص:** Apache License 2.0 (تحول من GPL-3.0 في 2026-12-29) (بتاريخ 2026-12-29) [2]
- **العرض التجريبي على الويب:** dkaraush.github.io/tinyasr/web/ [4]

## ما هو TinyASR وما الميزات التي يتضمنها

TinyASR هو مكتبة ومجموعة نماذج مفتوحة المصدر للتعرف على الكلام نشرتها Telegram على منصة Hugging Face وتتم صيانتها على GitHub تحت المعرّف dkaraush/tinyasr.[1][2] يحوّل النظام الصوت المنطوق إلى نص مباشرةً على الهواتف، والحواسيب المكتبية، ومتصفحات الويب دون رفع المقاطع الصوتية إلى خوادم سحابية.[2] كُتبت المكتبة بلغة Rust مع واجهة برمجية بلغة C، وتعمل داخل المتصفحات عبر تقنية WebAssembly (تنسيق يتيح تشغيل الشفرات البرمجية بسرعة داخل صفحات الويب).[2]

تعتمد نماذج الكلام الخاصة به على نسخة مدمجة من Zipformer، وهو تصميم لشبكة عصبية مخصص للتعرف السريع على الكلام باستهلاك منخفض للذاكرة.[1][5] وتُخزَّن النماذج بصيغة مُكمّاة بدقة 4 بت (4-bit quantized، أي أرقام مضغوطة تقلص حجم الملف مع الحفاظ على دقة قريبة من النماذج الكاملة).[2] يتضمن TinyASR عدة ميزات مدمجة لمعالجة الكلام:[2] - إملاء فوري يحدّث النص أثناء التحدث، يتبعه مرور ثانٍ على التسجيل الكامل لتحقيق دقة أعلى.[2] - علامات ترقيم تلقائية، وتكبير للحروف الاستهلالية، وطوابع زمنية للكلمات، وتقسيم إلى فقرات للنصوص التي تتجاوز 300 حرف.[2] - كشف النشاط الصوتي (Silero VAD) وكشف نهاية الدور الحواري (end-of-turn detection) لتحديد بداية الكلام ونهايته.[2] - تحديد اللغة المنطوقة (tinylid)، وهي وحدة بحجم 4 MiB تغطي 78 لغة وتعتمد على مُرمِّز Whisper-tiny مُكمّى.[2][6]

## التغطية اللغوية والحجم والسرعة في TinyASR

يوفر TinyASR ما مجموعه 38 حزمة لغوية مضغوطة تغطي معاً 75 لغة ونظام كتابة فرعي.[1][2] يتراوح حجم كل حزمة مُنزَّلة بين 30 و38 MiB تقريباً، وتجمع بعض الحزم لغات متقاربة في حزمة واحدة.[2] يبلغ حجم الحزمة الكورية 36.0 MiB، وحزمة الإنجليزية (المشتركة مع الروسية والأوكرانية) 31.9 MiB، بينما يبلغ حجم الحزمة اليابانية 37.0 MiB.[2] ووفقاً لوثائق المشروع على GitHub، يستهلك تشغيل TinyASR نحو 120 MiB من ذاكرة الوصول العشوائي (RAM).[2]

ينشر المشروع أيضاً أرقام سرعة المعالجة المستمدة من اختبارات مطوره في وضع المرور الثاني ذي السياق الكامل:[2] - هاتف Samsung Galaxy Z Fold7: أسرع بنحو 48 مرة من الكلام في الوقت الفعلي.[2] - معالج Apple M5 Pro (باستخدام 4 خيوط معالجة): أسرع بنحو 155 مرة من الكلام في الوقت الفعلي.[2] - متصفح الويب عبر WebAssembly (بخيط معالجة واحد على M5 Pro): أسرع بنحو 65 مرة من الكلام في الوقت الفعلي، أو أكثر من 90 مرة باستخدام أربعة خيوط معالجة في متصفح Chrome.[2]

## اختبارات دقة TinyASR مقارنةً بأنظمة Apple وGoogle وWhisper

تستند جميع أرقام الدقة المنشورة لنظام TinyASR إلى اختبارات أجراها مطور المشروع نفسه وليس جهات خارجية مستقلة.[2][3] يوضح الجدول أدناه معدلات الخطأ الواردة في ملف README الخاص بالمطور على مجموعة اختبار الكلام FLEURS، حيث تعني النسبة المئوية الأقل أخطاءً أقل.[2]

| اللغة (المقياس) | حجم الحزمة | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| الإنجليزية (معدل خطأ الكلمات) | 31.9 MiB | 7.8% | 11.6% | 7.4% |
| الألمانية (معدل خطأ الكلمات) | 30.8 MiB (مشتركة مع الفرنسية) | 7.7% | 13.6% | 6.8% |
| اليابانية (معدل خطأ الحروف) | 37.0 MiB | 7.7% | 11.9% | 6.2% |
| الكورية (معدل خطأ الحروف) | 36.0 MiB | 5.5% | 8.2% | 5.3% |
| الإسبانية (معدل خطأ الكلمات) | 30.7 MiB | 5.7% | 7.4% | 4.9% |

على مجموعة FLEURS عبر هذه اللغات الخمس، أظهر Apple Speech معدل خطأ أقل من TinyASR، في حين أظهر TinyASR معدل خطأ أقل من Google ML Kit.[2] وتختلف النتائج باختلاف مجموعات بيانات الاختبار.[2] ففي مجموعة اختبار Common Voice 17 للغة الكورية، يسجل جدول المطور نسبة 5.1% لنظام TinyASR، و6.4% لنظام Apple Speech، و11.9% لنظام Google ML Kit.[2]

تقارن صفحة الاختبارات المعيارية الأوسع للمطور نظام TinyASR بنماذج Whisper التابعة لشركة OpenAI عبر 73 لغة و209 اختبارات.[3][6] ففي اختبار FLEURS للغة الكورية، سجل TinyASR معدل خطأ (5.51%) أقل من نموذج Whisper Small (7.60%).[3] بينما سجلت النماذج الأكبر حجماً Whisper Large v3 (4.91%) وWhisper Large v3 Turbo (5.14%) معدلات خطأ أقل منه.[3] وفي اختبار Common Voice 17 للغة الكورية، حقق TinyASR معدل خطأ (5.06%) أقل من كل من Whisper Small (14.57%) وWhisper Large v3 (6.17%).[3]

## كيفية تجربة TinyASR أو دمجه في التطبيقات

يمكن لأي شخص اختبار TinyASR مباشرةً في متصفح الويب عبر العرض التجريبي المباشر المرتبط بصفحة المشروع على الرابط dkaraush.github.io/tinyasr/web/.[2][4] ونظراً لأن العرض التجريبي في المتصفح يعمل عبر WebAssembly، تتم معالجة الكلام على جهاز المستخدم نفسه بمجرد تنزيل الحزمة اللغوية.[2][4] يتيح هذا العرض للمستخدمين تجربة الإملاء الصوتي عبر الميكروفون دون الحاجة إلى تسجيل الدخول أو تثبيت برامج أصلية على الجهاز.[4]

يمكن للمطورين بناء مكتبة Rust الأصلية من GitHub مع ملفات ترويسة C الخاصة بها لاستخدامها في تطبيقات الهواتف أو أجهزة سطح المكتب.[1][2] كما تُستضاف الحزم اللغوية المُكمّاة الفردية ونقاط حفظ التدريب الكاملة بدقة float32 على منصة Hugging Face تحت المسار TelegramMessenger/TinyASR.[1] وتشير بطاقة النموذج على Hugging Face إلى أن تطبيق Telegram-Android يقدم مثالاً عملياً حقيقياً على دمج TinyASR لميزات الإملاء الفوري، والترجمة النصية التوضيحية، وكشف اللغة.[1]

## تغيير ترخيص TinyASR وبيانات التدريب والقيود

اعتباراً من 29 ديسمبر 2026، يدرج كل من مستودع GitHub وصفحة النموذج على Hugging Face مكتبة TinyASR ونماذجها تحت ترخيص Apache License 2.0.[1][2] فبعد الإطلاق مباشرةً، استخدم المشروع ترخيص GPL-3.0 قبل أن يتحول إلى Apache License 2.0 في 29 ديسمبر 2026 الساعة 12:33 بالتوقيت العالمي المنسق (UTC).[2] وبموجب ترخيص Apache License 2.0، يحق للمطورين استخدام TinyASR في التطبيقات المجانية أو التجارية شريطة الاحتفاظ بإشعار حقوق النشر ونص الترخيص.[2]

دُرِّبت النماذج بشكل أساسي على مجموعة بيانات YODAS v3، وهي مجموعة بيانات كلامية من YouTube مرخصة بموجب المشاع الإبداعي (CC BY 3.0) مقدمة من مشروع ESPnet، في حين تحمل أداة Silero VAD ترخيص MIT.[1][2] وينبغي للمستخدمين أخذ قيدين في الاعتبار.[2][3] أولهما أن جميع أرقام السرعة والدقة المنشورة مستمدة من اختبارات مطور المشروع نفسه، وثانيهما أن معدلات الخطأ تتفاوت بشكل كبير باختلاف اللغات ومجموعات البيانات.[2][3]

## الأسئلة الشائعة

### هل يعمل TinyASR دون اتصال بالإنترنت؟

نعم. بمجرد تنزيل الحزمة اللغوية، يعمل TinyASR بالكامل على الهاتف أو الحاسوب أو المتصفح دون إرسال الصوت إلى خادم بعيد. [2][4]

### هل يدعم TinyASR اللغة الكورية؟

نعم. يتضمن TinyASR حزمة للغة الكورية بحجم 36.0 MiB ضمن اللغات وأنظمة الكتابة الفرعية المدعومة البالغ عددها 75. وفي اختبارات المطور للغة الكورية، سجل معدل خطأ في الحروف بنسبة 5.5% على مجموعة FLEURS و5.1% على مجموعة Common Voice 17. [2]

### هل TinyASR أكثر دقة من أنظمة التعرف على الكلام من Apple أو Google؟

تعتمد النتائج على اللغة ومجموعة الاختبار، كما أن جميع المقارنات المنشورة صادرة عن مطور TinyASR نفسه. ففي اختبارات FLEURS للغات الإنجليزية والكورية واليابانية والإسبانية والألمانية، سجل Apple Speech معدلات خطأ أقل من TinyASR، بينما سجل TinyASR معدلات خطأ أقل من Google ML Kit. وفي اختبار Common Voice 17 للغة الكورية، حقق TinyASR معدل خطأ أقل من كليهما. [2][3]

### ما هو حجم TinyASR؟

يتراوح حجم تنزيل كل حزمة لغوية مضغوطة بين 30 و38 MiB تقريباً، ويبلغ حجم الحزمة الكورية 36.0 MiB. ووفقاً لوثائق GitHub، يستهلك TinyASR نحو 120 MiB من ذاكرة RAM أثناء التشغيل. [2]

### هل استخدام TinyASR مجاني داخل التطبيقات؟

نعم. TinyASR مجاني ومرخص بموجب Apache License 2.0 اعتباراً من 29 ديسمبر 2026، بعد التحول من ترخيص GPL-3.0 في وقت سابق من ذلك اليوم. ويمكن للمطورين تضمينه في التطبيقات التجارية مع الاحتفاظ بإشعار حقوق النشر ونص الترخيص. [1][2]

### من طوّر TinyASR؟

أطلقت شركة Telegram نظام TinyASR عبر حسابها TelegramMessenger على منصة Hugging Face، بينما تتم صيانة مكتبة التشغيل المكتوبة بلغة Rust والعرض التجريبي للويب على GitHub تحت المعرّف dkaraush/tinyasr. كما تشير بطاقة المشروع على Hugging Face إلى تطبيق Telegram-Android كمثال على دمجه. [1][2]

## جمل قابلة للاقتباس

- TinyASR هو مكتبة للتعرف على الكلام محلياً على الجهاز ومجموعة نماذج بدقة 4 بت نشرتها Telegram، وتعمل على الهواتف والحواسيب ومتصفحات الويب دون إرسال الصوت إلى خادم. [1][2]
- يغطي TinyASR ما يصل إلى 75 لغة ونظام كتابة فرعي عبر 38 حزمة لغوية مضغوطة يبلغ حجم كل منها نحو 30 إلى 38 MiB، بما في ذلك حزمة للغة الكورية بحجم 36.0 MiB. [1][2]
- وفقاً لوثائق TinyASR على GitHub، يستهلك تشغيل المكتبة نحو 120 MiB من ذاكرة RAM. [2]
- في 29 ديسمبر 2026، غيّر مشروع TinyASR ترخيصه من GPL-3.0 إلى Apache License 2.0 على كل من GitHub وHugging Face. [1][2]
- في اختبارات FLEURS التي أجراها المطور للغات الإنجليزية والكورية واليابانية والإسبانية والألمانية، سجل Apple Speech معدلات خطأ أقل من TinyASR، بينما سجل TinyASR معدلات خطأ أقل من Google ML Kit. [2]
- في اختبار Common Voice 17 للغة الكورية الذي أجراه المطور، سجل TinyASR معدل خطأ في الحروف بلغ 5.1% مقارنةً بنسبة 6.4% لنظام Apple Speech و11.9% لنظام Google ML Kit. [2]
- أفاد مطور TinyASR بأن سرعات المعالجة في المرور الثاني بلغت نحو 48 ضعف الوقت الفعلي على هاتف Galaxy Z Fold7، و155 ضعفاً على معالج Apple M5 Pro، و65 ضعفاً عبر WebAssembly أحادي الخيط. [2]
- دُرِّبت نماذج TinyASR بشكل أساسي على مجموعة بيانات YODAS v3 من ESPnet، وتتضمن أداة لكشف اللغة المنطوقة بحجم 4 MiB تدعم 78 لغة وتُسمى tinylid. [1][2]

## الجدول الزمني

- 2022-12-06: شركة OpenAI تنشر الورقة البحثية لنموذج التعرف على الكلام Whisper، الذي شكّل مُرمِّزه الصغير (tiny encoder) لاحقاً الأساس لوحدة tinylid في TinyASR. [2][6]
- 2023-10-17: باحثون ينشرون الورقة البحثية لمُرمِّز الكلام Zipformer الذي يشكّل الأساس لتصميم نماذج TinyASR. [1][5]
- 2026-12: شركة Telegram تطلق نماذج TinyASR على منصة Hugging Face إلى جانب مكتبة Rust وصفحة الاختبارات المعيارية والعرض التجريبي على المتصفح. [1][2][3][4]
- 2026-12-29: مشروع TinyASR يحوّل ترخيصه من GPL-3.0 إلى Apache License 2.0 على منصتي GitHub وHugging Face. [1][2]

## المصادر

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (تم التحقق 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (تم التحقق 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (تم التحقق 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (تم التحقق 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). نُشر 2023-10-17. https://arxiv.org/abs/2310.11230 (تم التحقق 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). نُشر 2022-12-06. https://arxiv.org/abs/2212.04356 (تم التحقق 2026-12-29; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "TinyASR." الإصدار aaf24ddd, 2026-12-29. https://mimirwiki.com/ar/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/ar/wiki/tinyasr](https://mimirwiki.com/ar/wiki/tinyasr)
