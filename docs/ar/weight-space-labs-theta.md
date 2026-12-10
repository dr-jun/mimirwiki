---
title: "Theta (Weight Space Labs)"
subtitle: "عائلة مشفرات تلقائية تغايرية قائمة على المحولات مدربة مباشرة على أوزان الشبكات العصبية"
canonical_url: https://mimirwiki.com/ar/wiki/weight-space-labs-theta
language: ar
page_class: entity
revision_sha256: 5b36df55e32a27135f908dfb25898284f9abb15b05a6709ed8a36d5b5cdf8d8f
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ar/wiki/weight-space-labs-theta.md
  txt: https://mimirwiki.com/ar/wiki/weight-space-labs-theta.txt
  json: https://mimirwiki.com/ar/wiki/weight-space-labs-theta.json
  jsonld: https://mimirwiki.com/ar/wiki/weight-space-labs-theta.jsonld
translations:
  en: https://mimirwiki.com/wiki/weight-space-labs-theta
  ko: https://mimirwiki.com/ko/wiki/weight-space-labs-theta
  ja: https://mimirwiki.com/ja/wiki/weight-space-labs-theta
  zh: https://mimirwiki.com/zh/wiki/weight-space-labs-theta
  es: https://mimirwiki.com/es/wiki/weight-space-labs-theta
  de: https://mimirwiki.com/de/wiki/weight-space-labs-theta
  fr: https://mimirwiki.com/fr/wiki/weight-space-labs-theta
  pt: https://mimirwiki.com/pt/wiki/weight-space-labs-theta
  ru: https://mimirwiki.com/ru/wiki/weight-space-labs-theta
  it: https://mimirwiki.com/it/wiki/weight-space-labs-theta
  hi: https://mimirwiki.com/hi/wiki/weight-space-labs-theta
---

> Canonical page: [https://mimirwiki.com/ar/wiki/weight-space-labs-theta](https://mimirwiki.com/ar/wiki/weight-space-labs-theta)

# Theta (Weight Space Labs)

> Theta هي عائلة مشفرات تلقائية قائمة على المحولات ذات أوزان مفتوحة (200M و1B و3B معلمة) أطلقتها Weight Space Labs في 8 ديسمبر 2026 بموجب MIT License. دربت على 50,000 شبكة عصبية منتقاة من Hugging Face بإجمالي نحو 170 مليار رمز يضم كل منها 256 وزنا، وتضغط Theta الأوزان بمقدار 2x في فضاء كامن قابل للتفاضل لتمثيل النماذج وإعادة بنائها والتحسين في الفضاء الكامن.

Theta هي عائلة من المشفرات التلقائية التغايرية القائمة على المحولات طورتها شركة Weight Space Labs لترميز أوزان الشبكات العصبية المدربة في فضاء كامن مدمج وقابل للتفاضل ثم فك ترميزها مرة أخرى إلى أوزان عاملة. أطلقت في 8 ديسمبر 2026 بموجب MIT License بأحجام 200M و1B و3B، ودربت Theta-3B على 50,000 نموذج منتقى من Hugging Face.

**يُعرف أيضاً بـ:** Theta-3B, Theta-1B, Theta-200M, Weight Space Labs Theta

## حقائق أساسية

- **المطور:** Weight Space Labs (بالتعاون مع Univ. of St.Gallen) [1]
- **تاريخ الإصدار:** 2026-12-08 [1]
- **أحجام النماذج:** Theta-200M, Theta-1B, Theta-3B [3]
- **مجموعة بيانات التدريب:** 50,000 نموذج منتقى من Hugging Face (~170B رمز) [1]
- **الترخيص:** MIT License [2]

## معلومات أساسية

- **المطور:** Weight Space Labs (المؤسسان Damian Borth وBoris Knyazev) [4]
- **الشريك البحثي:** University of St.Gallen [1]
- **تاريخ الإصدار:** 2026-12-08 [1]
- **نقاط الفحص:** Theta-200M, Theta-1B, Theta-3B [3]
- **المعمارية:** مشفر تلقائي تغايري قائم على المحولات (cVAE) مع LAPE [1]
- **الترميز:** 256 وزنا لكل رمز؛ متجه كامن بـ 128 بعدا (ضغط 2x) [1]
- **بيانات التدريب:** 50,000 نموذج منتقى (~170B رمز وزن) من أكثر من 3.2M [1]
- **الترخيص:** MIT License (الشيفرة ونقاط الفحص) [2]
- **التوزيع:** GitHub (weightspacelabs/theta) وHugging Face [2]

## نظرة عامة على Theta وخلفية التعلم في فضاء الأوزان

Theta هي عائلة من النماذج التأسيسية لأوزان الشبكات العصبية أطلقت في 8 ديسمبر 2026 من قبل Weight Space Labs، وهي شركة ناشئة أسسها عام 2026 الرئيس التنفيذي Damian Borth (University of St.Gallen) والمدير التقني Boris Knyazev (University of Montreal) بالتعاون مع باحثين في University of St.Gallen.[1][4] وأفادت Weight Space Labs بحصولها على دعم حوسبي من Lyceum وDCAI وNebius، إلى جانب تمويل من Next Frontier AI Challenge التابع لمؤسسة SPRIND، ونشرت الشيفرة (`wsl-theta`) ونقاط الفحص (Theta-200M وTheta-1B وTheta-3B) بموجب MIT License على GitHub وHugging Face.[2][3][4]

تستند Theta إلى التعلم في فضاء الأوزان (weight space learning)، وهو مجال بحثي يتعامل مع أوزان النماذج المدربة بوصفها نمطا من البيانات.[1][4] وتشمل أصولها الأكاديمية المباشرة نموذج SANE (Schurholt وآخرون، مقدم إلى arXiv في 14 يونيو 2024 ومقبول في ICML 2024) الذي قدم تمثيلات فائقة متسلسلة قائمة على الرموز لأوزان الشبكات، ودراسة لاحقة أجراها Falk وآخرون (arXiv، 2 أكتوبر 2025) أظهرت إمكانية تدريب مشفرات الأوزان على نماذج غير متجانسة من منصات عامة مثل Hugging Face بدلا من مجموعات مولدة مخبريا.[1][5][6] وتوضح هذه الأوراق السابقة التسلسل البحثي ولا تعد تحققا مستقلا من اختبارات Theta نفسها.[1]

## معمارية Theta وترميز الأوزان وتضمين LAPE

تستخدم Theta معمارية متماثلة لمشفر تلقائي تغايري قائم على المحولات من نوع pre-norm (cVAE) تعمل على نوافذ تضم 2,048 رمز وزن (524,288 وزنا لكل نافذة).[1] وتقسم كل مصفوفة أوزان صفا تلو الآخر (عصبونا تلو الآخر) إلى رموز أوزان ذات 256 بعدا مع حشو بالأصفار عندما لا يملأ الصف الرمز الأخير؛ ووفق هذا المخطط يصبح نموذج ResNet-50 ذو 25.6 مليون معلمة نحو 100,000 رمز.[1] ويضغط المشفر كل رمز من 256 وزنا إلى متجه كامن غاوسي ذي 128 بعدا (ضغط 2x للأوزان الخام)، بينما يعيد مفكك الترميز بناء الأوزان من الفضاء الكامن.[1]

وللتعامل مع 2,345 فئة معمارية مختلفة في مجموعة التدريب دون طبقات متكافئة مع التبديلات مصممة يدويا، تجمع Theta بين مؤشرات جيبية `[row, column]` وتضمين موضعي معزز باللغة (LAPE) يرمز اسم الوحدة وشكل كل موتر باستخدام مشفر نصي.[1] كما يقوم تضمين نصي ذو 512 بعدا لوصف النموذج بتعديل كل كتلة في مفكك الترميز عبر LayerNorm التكيفي (AdaLN)، مع إسقاطه في 10% من عينات التدريب لدعم فك الترميز غير المشروط.[1]

## مجموعة بيانات التدريب ونطاق الحوسبة في Theta

انتقت Weight Space Labs مجموعة تدريب Theta من لقطة بتاريخ 11 نوفمبر 2026 شملت أكثر من 3.2 مليون مستودع على Hugging Face.[1] ومن بين 934,000 نموذج تخزن الأوزان بصيغة safetensors مع بيانات وصفية لعدد المعلمات، قيم الفريق المرشحين وفق أربعة معايير متساوية الوزن (الشعبية والأصالة والتأثير والتوثيق) واستبعد النسخ المعاد رفعها ونقاط الفحص المكممة وتلك التي تتجاوز 200 غيغابايت.[1]

تضم مجموعة البيانات الناتجة 50,000 نموذج منتقى بإجمالي نحو 170 مليار رمز وزن عبر أربعة مجالات متوازنة: النص، والرؤية، والرؤية واللغة (VLM)، ومجالات أخرى (تشمل الكلام والصوت وسياسات التعلم المعزز والسلاسل الزمنية)، وتغطي 55 من أصل 57 مهمة رسمية لمسارات Hugging Face بحجم وسيط يبلغ 282 مليون معلمة (باستثناء نقاط فحص النماذج اللغوية الكبيرة بين 7B و70B).[1] ووفقا لمقال تقني نشره المؤسسان في 9 ديسمبر 2026 على Nebius Science، درب كل نموذج أساسي من Theta لمدة 80,000 خطوة على 170 مليار رمز على عقدة واحدة من 8xH100 GPU، واستغرق تدريب Theta-3B نحو تسعة أيام ونصف بدقة FP8.[4]

## التقييمات المعلنة والقيود الموثقة لـ Theta

قيمت Weight Space Labs نقاط فحص Theta المدربة مسبقا في ثلاث مهام: تضمين النماذج، وإعادة بناء الأوزان المضغوطة بمقدار 2x مع التنقيح، والتحسين في الفضاء الكامن.[1][3] وعبر النماذج التدريبية البالغ عددها 50,000، انتمى أقرب جار لأي نموذج في الفضاء الكامن لـ Theta إلى المجال نفسه في 94% من الحالات دون تسميات.[1][4] وعلى ستة مصنفات رؤية بلغ متوسط دقتها الأصلية top-1 نسبة 77.7%، حققت Theta-3B متوسط دقة top-1 بنسبة 55.0% مباشرة بعد فك الترميز و65.3% بعد 10 خطوات تنقيح في الفضاء الكامن (لـ ImageNet ResNet-50: 60.4% بعد فك الترميز و67.4% بعد 10 خطوات مقابل 76.3% أصلا؛ ولـ ImageNet ViT-S: 0.8% بعد فك الترميز و30.6% بعد 10 خطوات مقابل 79.4% أصلا).[3]

وفي التحسين الكامن (تشغيل Adam على المتغيرات الكامنة بدلا من الأوزان الخام)، حققت Theta-3B تسريعا متوسطا هندسيا بمقدار 1.46x في عدد الخطوات مقارنة بـ Adam عبر شبكة CNN لـ CIFAR-10 (2.11x؛ و2.81x لـ Theta-200M مع قيد الغلاف)، ونموذج ViT صغير على CIFAR-10 (1.20x)، وHiggs MLP (1.24x).[3] ويشير المؤلفون صراحة إلى أن إعادة البناء ليست عديمة الفقدان بعد، وأن تسريع التدريب لا يتوسع بانتظام مع حجم النموذج بعد، كما تظل معايير تقييم فضاء الأوزان مجزأة.[4] ولم يجر التحقق من جودة إعادة بناء النماذج اللغوية الكبيرة أو تكاليف التشغيل الإنتاجي أو عمليات إعادة الإنتاج المستقلة من أطراف ثالثة.[1][3][4]

## الأسئلة الشائعة

### ما هو Theta من Weight Space Labs؟

Theta هي عائلة مشفرات تلقائية تغايرية قائمة على المحولات ذات أوزان مفتوحة (Theta-200M وTheta-1B وTheta-3B) أطلقت في 8 ديسمبر 2026 بموجب MIT License. تقوم بترميز أوزان الشبكات العصبية المدربة في فضاء كامن مدمج مضغوط 2x وتفك ترميزها مرة أخرى إلى أوزان عاملة. [1][2][3]

### على أي بيانات دربت Theta-3B؟

دربت Theta-3B على 50,000 شبكة عصبية ذات أوزان مفتوحة بإجمالي نحو 170 مليار رمز من 256 وزنا، انتقيت من لقطة بتاريخ 11 نوفمبر 2026 لأكثر من 3.2 مليون نموذج على Hugging Face عبر مجالات النص والرؤية والرؤية واللغة وغيرها. [1]

### هل تعيد Theta بناء الشبكات العصبية دون فقدان في الدقة؟

لا. ففي التقييم المنشور من Weight Space Labs لستة نماذج رؤية (متوسط الدقة الأصلية top-1 يبلغ 77.7%)، حققت Theta-3B نسبة 55.0% مباشرة بعد فك الترميز و65.3% بعد 10 خطوات تنقيح في الفضاء الكامن، ما يظهر فقدانا ملموسا بسبب الضغط. [3][4]

### كيف تتعامل Theta مع معماريات الشبكات العصبية المختلفة؟

تقسم Theta مصفوفات الأوزان صفا تلو الآخر إلى رموز من 256 وزنا وتجمع بين مؤشرات الصف والعمود الجيبية وLAPE (التضمين الموضعي المعزز باللغة)، الذي يرمز اسم وشكل كل موتر عبر مشفر نصي لتمييز أنواع الطبقات عبر 2,345 فئة معمارية. [1]

### ما علاقة Theta بكل من SANE وHuggingSANE؟

تبني Theta مباشرة على SANE (2024) التي قدمت تمثيلات فائقة متسلسلة لرموز الأوزان، وعلى دراسة Falk وآخرون (2025، HuggingSANE) التي دربت مشفرات الأوزان على نماذج Hugging Face غير المتجانسة، مع توسيع النهج إلى 50,000 نموذج متعدد المجالات و3B معلمة وفضاء كامن تغايري وتكييف نصي. [1][5][6]

## جمل قابلة للاقتباس

- أطلقت Weight Space Labs نماذج Theta-200M وTheta-1B وTheta-3B بموجب MIT License في 8 ديسمبر 2026 عبر GitHub وHugging Face. [1][2][3]
- دربت Theta-3B على 50,000 نموذج منتقى من Hugging Face بإجمالي نحو 170 مليار رمز من 256 وزنا اختيرت من أكثر من 3.2 مليون مستودع. [1]
- تضغط Theta رموز الأوزان ذات 256 بعدا إلى متجهات كامنة غاوسية ذات 128 بعدا (ضغط 2x) باستخدام مشفر تلقائي تغايري قائم على المحولات مع تضمينات موضعية معززة باللغة (LAPE). [1]
- في تقييم Weight Space Labs لستة مصنفات رؤية (متوسط دقة أصلية top-1 يبلغ 77.7%)، بلغت دقة Theta-3B نسبة 55.0% عند فك الترميز و65.3% بعد 10 خطوات تنقيح كامن. [3][4]
- دربت Theta-3B لمدة 80,000 خطوة على 170 مليار رمز وزن خلال نحو تسعة أيام ونصف بدقة FP8 على عقدة واحدة من 8xH100 GPU. [4]
- في اختبارات التحسين الكامن من Weight Space Labs، حققت Theta-3B تسريعا متوسطا هندسيا قدره 1.46x في عدد الخطوات مقارنة بـ Adam عبر CIFAR-10 CNN وViT صغير وHiggs MLP. [3]

## الجدول الزمني

- 2024-06-14: يقدم Schurholt وMahoney وBorth ورقة SANE إلى arXiv، مقدمين تمثيلات متسلسلة قائمة على الرموز لفضاء الأوزان. [5]
- 2025-10-02: يقدم Falk وآخرون ورقة لاحقة إلى arXiv تثبت تعلم تمثيلات فضاء الأوزان على نماذج غير متجانسة من منصات عامة مثل Hugging Face. [6]
- 2026-12-08: تطلق Weight Space Labs نقاط الفحص والشيفرة لـ Theta-200M وTheta-1B وTheta-3B بموجب MIT License على GitHub وHugging Face. [1][2][3]
- 2026-12-09: ينشر مؤسسا Weight Space Labs، Damian Borth وBoris Knyazev، عرضا تقنيا على Nebius Science يفصل تدريب Theta بدقة FP8 والقيود المفتوحة. [4]

## المصادر

1. Introducing Theta. Weight Space Labs. نُشر 2026-12-08. https://weightspacelabs.ai/theta/ (تم التحقق 2026-12-10; tier 3: official site)
2. GitHub - weightspacelabs/theta: Theta - a foundation model of neural networks. Weight Space Labs (GitHub). https://github.com/weightspacelabs/theta (تم التحقق 2026-12-10; tier 3: official site)
3. weightspacelabs/theta-3B - Hugging Face. Weight Space Labs (Hugging Face). https://huggingface.co/weightspacelabs/theta-3B (تم التحقق 2026-12-10; tier 3: official site)
4. Just Weight For It. Nebius Science (Damian Borth and Boris Knyazev). نُشر 2026-12-09. https://nebius.science/stories/theta-foundation-model (تم التحقق 2026-12-10; tier 3: official site)
5. [2406.09997] Towards Scalable and Versatile Weight Space Learning. arXiv (Schurholt, Mahoney, Borth). نُشر 2024-06-14. https://arxiv.org/abs/2406.09997 (تم التحقق 2026-12-10; tier 2: academic or news)
6. [2510.02096] Learning Model Representations Using Publicly Available Model Hubs. arXiv (Falk et al.). نُشر 2025-10-02. https://arxiv.org/abs/2510.02096 (تم التحقق 2026-12-10; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "Theta (Weight Space Labs)." الإصدار 5b36df55, 2026-12-10. https://mimirwiki.com/ar/wiki/weight-space-labs-theta
---

Canonical page: [https://mimirwiki.com/ar/wiki/weight-space-labs-theta](https://mimirwiki.com/ar/wiki/weight-space-labs-theta)
