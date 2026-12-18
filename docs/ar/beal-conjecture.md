---
title: "حدسية بيل (Beal Conjecture)"
subtitle: "حدسية في نظرية الأعداد تعمم مبرهنة فيرما الأخيرة وتنص على أن حلول x^i + y^j = z^k بالأعداد الصحيحة الموجبة مع i و j و k >= 3 تشترك في عامل أولي"
canonical_url: https://mimirwiki.com/ar/wiki/beal-conjecture
language: ar
page_class: entity
revision_sha256: 4c0b2edc6c80a3825bb7807bc4e0be182a39ca2315565a4cc3a8d442447e78b1
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/beal-conjecture.md
  txt: https://mimirwiki.com/ar/wiki/beal-conjecture.txt
  json: https://mimirwiki.com/ar/wiki/beal-conjecture.json
  jsonld: https://mimirwiki.com/ar/wiki/beal-conjecture.jsonld
translations:
  en: https://mimirwiki.com/wiki/beal-conjecture
  ko: https://mimirwiki.com/ko/wiki/beal-conjecture
  ja: https://mimirwiki.com/ja/wiki/beal-conjecture
  zh: https://mimirwiki.com/zh/wiki/beal-conjecture
  es: https://mimirwiki.com/es/wiki/beal-conjecture
  de: https://mimirwiki.com/de/wiki/beal-conjecture
  fr: https://mimirwiki.com/fr/wiki/beal-conjecture
  pt: https://mimirwiki.com/pt/wiki/beal-conjecture
  ru: https://mimirwiki.com/ru/wiki/beal-conjecture
  it: https://mimirwiki.com/it/wiki/beal-conjecture
  hi: https://mimirwiki.com/hi/wiki/beal-conjecture
---

> Canonical page: [https://mimirwiki.com/ar/wiki/beal-conjecture](https://mimirwiki.com/ar/wiki/beal-conjecture)

# حدسية بيل (Beal Conjecture)

> في 14 ديسمبر 2026، نشرت OpenAI مسودة بحثية من 45 صفحة ('Beal's conjecture and primes of order three') وملفات توثيق صوري بلغة Lean في مستودع openai/math مدعية برهنة حدسية بيل. وبحلول 15 ديسمبر 2026، نشر عالم الرياضيات في معهد ماساتشوستس للتقنية (MIT) أندرو ساذرلاند فحوصات تحقق تؤكد نجاح بناء وحدات Lean وفحوصات التصدير الآلية، مع الإشارة إلى أن برهان Lean يختلف عن برهان الورقة البحثية وأن مراجعة الأقران المستقلة وتقييم الجائزة لا يزالان معلقين.

حدسية بيل (Beal conjecture) هي حدسية في نظرية الأعداد تنص على أنه إذا تحقق x^i + y^j = z^k لأعداد صحيحة موجبة x و y و z وأسس صحيحة i و j و k >= 3، فإن x و y و z يجب أن تشترك في قاسم أولي مشترك. صاغها أندرو بيل عام 1993 (وبصورة مستقلة تيدمان وزاغيير عام 1994)، وهي تعمم مبرهنة فيرما الأخيرة وتحمل جائزة قدرها مليون دولار لبرهان محكم أو مثال مضاد.

**يُعرف أيضاً بـ:** حدسية بيل, حدسية تيدمان-زاغيير, حدسية مولدين

## حقائق أساسية

- **نص الحدسية:** إذا كان x^i + y^j = z^k (i,j,k >= 3)، فإن gcd(x,y,z) > 1 [1]
- **النشأة:** أندرو بيل (1993؛ أُعلن عنها 1997)؛ تيدمان وزاغيير (1994) [1]
- **جائزة بيل:** مليون دولار لبرهان محكم من الأقران أو مثال مضاد [5]
- **مسودة 14 ديسمبر 2026:** مخطوطة OpenAI من 45 صفحة + توثيق Lean في openai/math (بتاريخ 2026-12-16) [1]
- **حالة فحص MIT:** نجاح بناء Lean v4.34.1 المعزول وفحوصات التصدير (15 ديسمبر) (بتاريخ 2026-12-15) [4]

## معلومات أساسية

- **اسم المسألة:** حدسية بيل (Beal Conjecture) [1]
- **المجال:** نظرية الأعداد (المعادلات الديوفانتية) [1]
- **المعادلة:** x^i + y^j = z^k (أعداد صحيحة موجبة؛ i, j, k >= 3) [1]
- **تاريخ الصياغة:** 1993 (أندرو بيل)؛ 1994 (تيدمان-زاغيير) [1]
- **الجائزة:** 1,000,000 دولار (جائزة بيل، تتطلب برهاناً محكماً) [5]
- **المسودة الحديثة:** OpenAI (14 ديسمبر 2026؛ 45 صفحة + شيفرة Lean) [1]
- **حالة مراجعة الأقران:** بانتظار المراجعة الرياضية المستقلة (حتى 16 ديسمبر 2026) [6]

## نص حدسية بيل وعلاقتها بمبرهنة فيرما الأخيرة

تنص حدسية بيل على أنه إذا حققت الأعداد الصحيحة الموجبة x و y و z المعادلة x^i + y^j = z^k بأسس صحيحة i و j و k >= 3، فإن عدداً أولياً ما يقسم الأساسات الثلاثة x و y و z.[1][5] وبصيغة مكافئة، لا توجد للمعادلة حلول بأعداد صحيحة موجبة أولية نسبياً مثنى مثنى عندما تكون الأسس الثلاثة 3 على الأقل.[1][5] فعلى سبيل المثال، 3^3 + 6^3 = 3^5 (27 + 216 = 243) و 2^3 + 2^3 = 2^4 (8 + 8 = 16) يشترك كل منهما في عامل أولي مشترك (3 و 2 على التوالي).[5]

في الحالة الخاصة للأسس المتساوية (i = j = k >= 3)، تكافئ الحدسية مبرهنة فيرما الأخيرة.[1] صاغ أندرو بيل المسألة في صيف عام 1993 وأعلن عنها عام 1997 مع جائزة مالية (رُفعت لاحقاً إلى مليون دولار) لبرهان محكم من الأقران أو مثال مضاد؛ كما نُسبت الحدسية نفسها بصورة مستقلة إلى روبرت تيدمان ودون زاغيير عام 1994.[1][5][6]

## مسودة OpenAI في ديسمبر 2026 والنتائج المدعاة

في 14 ديسمبر 2026، نشرت OpenAI مسودة بحثية من 45 صفحة بعنوان *Beal's conjecture and primes of order three* إلى جانب مواد التوثيق الصوري والتحقق بلغة Lean في مستودعها العام `openai/math` على GitHub.[1][2][3] وفي الملخص، تدعي OpenAI تقديم برهان لحدسية بيل (وبالتالي برهان جديد لمبرهنة فيرما الأخيرة)، إضافة إلى حلول لمعادلة ناغل-ليونغغرين (Nagell-Ljunggren) في الأعداد الصحيحة الموجبة ومعادلة كاتالان ذات الإشارة (signed Catalan equation) فوق الأعداد النسبية.[1] وتعتمد المخطوطة في خطوتها التحليلية الأساسية على حدود للأعداد الأولية التي تظهر من الرتبة الثالثة في المجاميع الأولية للأعداد الصحيحة من النوع 3-full.[1]

## فحوصات التحقق بلغة Lean في MIT وحالة مراجعة الأقران

في 15 ديسمبر 2026، نشر عالم الرياضيات في معهد ماساتشوستس للتقنية (MIT) أندرو ساذرلاند سجل تحقق عاماً للإيداع `d8a83e95f278` في مستودع `openai/math` (الإصدار Lean v4.34.1)، مميزاً بين التوثيق الصوري المدقق آلياً بلغة Lean وبين المخطوطة المقروءة بشرياً.[4]

| جانب التحقق | الحالة المسجلة (15-16 ديسمبر 2026) | المصدر |
| --- | --- | --- |
| بناء Lean المعزول | ناجح (Lean v4.34.1، 194 ثانية، 0 أخطاء، 0 توقفات مفاجئة) | [4] |
| مدققات التصدير | نجحت بالتتابع (بعد نفاد الذاكرة في التشغيل المتوازي الأولي)؛ تعتمد على حسابات نواة محدودة كبيرة | [4] |
| التوافق بين الورقة و Lean | تشير وثيقة النطاق الخاصة بـ OpenAI إلى أن برهان Lean لحدسية بيل يختلف عن البرهان الوارد في الورقة المرافقة | [4] |
| مراجعة الأقران المستقلة | لم تكتمل بعد؛ أشارت AFP/Omni إلى أن البرهان المدعى ينتظر مراجعة مستقلة من علماء الرياضيات | [6] |

## نطاق توثيق حدسية بيل والعناصر غير المؤكدة

تستند هذه المقالة إلى مسودة OpenAI المؤرخة في 14 ديسمبر 2026، ومستودع `openai/math` وملف README الخاص بالتحقق، وصفحة حالة التحقق التي نشرها أندرو ساذرلاند في MIT بتاريخ 15 ديسمبر، والشرح الرياضي من Maths Spelled Out، وتقرير Omni بتاريخ 16 ديسمبر نقلاً عن AFP.[1][2][3][4][5][6]

حتى 16 ديسمبر 2026، لم تُؤكد بعد المراجعة الرياضية المستقلة من الأقران للورقة الكاملة والتوثيق الصوري، ولا التحقق من مطابقة الصياغة الرسمية والبديهيات للحدسية المنشورة، ولا أي بت رسمي في جائزة بيل.[4][6]

## الأسئلة الشائعة

### ما الذي تنص عليه حدسية بيل؟

تنص على أنه إذا تحقق x^i + y^j = z^k في الأعداد الصحيحة الموجبة وكانت الأسس i و j و k جميعها 3 على الأقل، فإن x و y و z يجب أن تشترك في عامل أولي مشترك. [1][5]

### كيف ترتبط حدسية بيل بمبرهنة فيرما الأخيرة؟

عندما تتساوى الأسس الثلاثة (i = j = k >= 3)، فإن حدسية بيل تقتضي مبرهنة فيرما الأخيرة وتكافئها. [1][4]

### ماذا أصدرت OpenAI في 14 ديسمبر 2026؟

أصدرت OpenAI مسودة بحثية من 45 صفحة بعنوان ('Beal's conjecture and primes of order three') وشيفرة توثيق صوري بلغة Lean في مستودع openai/math على GitHub مدعية برهنة الحدسية. [1][2][3]

### ما الذي أكده سجل التحقق الصادر عن MIT في 15 ديسمبر 2026 وما الذي لا يزال مفتوحاً؟

أفاد عالم الرياضيات في MIT أندرو ساذرلاند بأن البناء المعزول لإصدار Lean v4.34.1 وفحوصات التصدير التتابعية قد نجحت، مع الإشارة إلى أن برهان Lean يختلف عن برهان الورقة البحثية ويعتمد على حسابات نواة محدودة كبيرة؛ ولم تجر بعد مراجعة الأقران المستقلة أو تقييم الجائزة. [4][6]

## جمل قابلة للاقتباس

- تنص حدسية بيل على أنه إذا حققت الأعداد الصحيحة الموجبة x و y و z المعادلة x^i + y^j = z^k بأعداد صحيحة i و j و k >= 3، فإن x و y و z تشترك في قاسم أولي مشترك. [1][5]
- صاغ أندرو بيل الحدسية عام 1993 (وبصورة مستقلة تيدمان وزاغيير عام 1994)، وهي تعمم مبرهنة فيرما الأخيرة وتحمل جائزة قدرها مليون دولار لبرهان محكم من الأقران أو مثال مضاد. [1][5][6]
- في 14 ديسمبر 2026، نشرت OpenAI مسودة بحثية من 45 صفحة ('Beal's conjecture and primes of order three') وملفات تحقق بلغة Lean في github.com/openai/math مدعية التوصل إلى برهان. [1][2][3]
- في 15 ديسمبر 2026، أفاد عالم الرياضيات في MIT أندرو ساذرلاند بأن وحدات Lean v4.34.1 الخاصة بـ OpenAI اجتازت البناء المعزول وفحوصات التصدير التتابعية، مع ملاحظة اختلاف برهان Lean عن الورقة المرافقة. [4]
- حتى 16 ديسمبر 2026، لم يستكمل البرهان الذي ادعته OpenAI مراجعة الأقران الرياضية المستقلة أو أي تحكيم لجائزة بيل. [6]

## الجدول الزمني

- 1993: أندرو بيل يصوغ الحدسية (أُعلن عنها علناً عام 1997 مع جائزة مالية؛ وصاغ تيدمان وزاغيير الحدسية نفسها عام 1994). [1][5]
- 2026-12-14: OpenAI تنشر المسودة البحثية المكونة من 45 صفحة 'Beal's conjecture and primes of order three' وملفات التوثيق الصوري بلغة Lean في github.com/openai/math. [1][2][3]
- 2026-12-15: عالم الرياضيات في MIT أندرو ساذرلاند ينشر نتائج التحقق التي تؤكد نجاح بناء Lean v4.34.1 المعزول وفحوصات التصدير مع الإشارة إلى اختلافات عن الورقة البحثية. [4]

## المصادر

1. Beal's conjecture and primes of order three (Preprint PDF). OpenAI (via alphaXiv). نُشر 2026-12-14. https://www.alphaxiv.org/abs/2612.beals-conjecture-and-primes-of-order-three.pdf (تم التحقق 2026-12-16; tier 2: academic or news)
2. openai/math Public Repository. OpenAI (GitHub). https://github.com/openai/math (تم التحقق 2026-12-16; tier 3: official site)
3. Verification README: Beal's conjecture and primes of order three. OpenAI (GitHub). https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/verification/README.md (تم التحقق 2026-12-16; tier 3: official site)
4. Beal's conjecture and Fermat's Last Theorem: verification status. Andrew Sutherland, Massachusetts Institute of Technology (MIT). نُشر 2026-12-15. https://math.mit.edu/~drew/beal/ (تم التحقق 2026-12-16; tier 2: academic or news)
5. Beal conjecture. Maths Spelled Out. نُشر 2026-12-15. https://www.matweb.cz/en/beal-conjecture/ (تم التحقق 2026-12-16; tier 2: academic or news)
6. Open AI pastar sig ha lost ett kant matteproblem igen. Omni (citing AFP). نُشر 2026-12-16. https://omni.se/openai-pastar-sig-ha-lost-ett-kant-matteproblem-igen/a/8PBp5d (تم التحقق 2026-12-16; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "حدسية بيل (Beal Conjecture)." الإصدار 4c0b2edc, 2026-12-16. https://mimirwiki.com/ar/wiki/beal-conjecture
---

Canonical page: [https://mimirwiki.com/ar/wiki/beal-conjecture](https://mimirwiki.com/ar/wiki/beal-conjecture)
