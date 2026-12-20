---
title: "نماذج شبكات الكهرباء CANOS"
subtitle: "عائلة الشبكات العصبية البيانية (graph neural network) من Google DeepMind للتدفق الكهربائي المتناوب السريع (AC power flow) وتحسين ازدحام الشبكة"
canonical_url: https://mimirwiki.com/ar/wiki/canos-power-grid
language: ar
page_class: concept
revision_sha256: 09d62f95aa477c535bf5352012b73957d3c76c226c007697ee08964233a42269
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/canos-power-grid.md
  txt: https://mimirwiki.com/ar/wiki/canos-power-grid.txt
  json: https://mimirwiki.com/ar/wiki/canos-power-grid.json
  jsonld: https://mimirwiki.com/ar/wiki/canos-power-grid.jsonld
translations:
  en: https://mimirwiki.com/wiki/canos-power-grid
  ko: https://mimirwiki.com/ko/wiki/canos-power-grid
  ja: https://mimirwiki.com/ja/wiki/canos-power-grid
  zh: https://mimirwiki.com/zh/wiki/canos-power-grid
  es: https://mimirwiki.com/es/wiki/canos-power-grid
  de: https://mimirwiki.com/de/wiki/canos-power-grid
  fr: https://mimirwiki.com/fr/wiki/canos-power-grid
  pt: https://mimirwiki.com/pt/wiki/canos-power-grid
  ru: https://mimirwiki.com/ru/wiki/canos-power-grid
  it: https://mimirwiki.com/it/wiki/canos-power-grid
  hi: https://mimirwiki.com/hi/wiki/canos-power-grid
---

> Canonical page: [https://mimirwiki.com/ar/wiki/canos-power-grid](https://mimirwiki.com/ar/wiki/canos-power-grid)

# نماذج شبكات الكهرباء CANOS

> CANOS عائلة نماذج من Google DeepMind للشبكات العصبية البيانية المقيّدة بالفيزياء، لتحسين شبكات الكهرباء. نُشر النموذج الأصلي في مارس 2024 لمسألة التدفق الأمثل للقدرة المتناوبة (AC-OPF)، ثم توسعت العائلة في ديسمبر 2026 بنموذجي CANOS-PST (الذي يتحكم في محولات الإزاحة الطورية ويخفض الحمل الزائد بنسبة 31% في الاختبارات التركيبية) وCANOS-Switch (الذي يعيد تهيئة مفاتيح المحطات الفرعية ويخفض الحمل الزائد بنسبة 21% في الاختبارات التركيبية)، بتسريع يُقاس بالمللي ثانية.

CANOS عائلة من نماذج البحث القائمة على الشبكات العصبية البيانية من Google DeepMind، تحل مسألة تحسين شبكات الكهرباء المتناوبة مع احترام فيزياء الشبكة. وبعد توسيع مُحلّل AC-OPF لعام 2024، قدّمت DeepMind في 11 ديسمبر 2026 نموذجي CANOS-PST وCANOS-Switch لخفض ازدحام الخطوط باستخدام محولات الإزاحة الطورية ومفاتيح المحطات الفرعية.

**يُعرف أيضاً بـ:** CANOS, CANOS-PST, CANOS-Switch

## حقائق أساسية

- **ورقة CANOS الأصلية:** 26 مارس 2024 (arXiv:2403.17660) [4]
- **مدونة CANOS-PST وSwitch:** 11 ديسمبر 2026 (Google DeepMind) [1]
- **جهاز التحكم في CANOS-PST:** محولات الإزاحة الطورية (PSTs) [1]
- **جهاز التحكم في CANOS-Switch:** مفاتيح المحطات الفرعية (الطوبولوجيا) [1]
- **خفض الحمل الزائد في الاختبارات التركيبية:** 31% (PST) / 21% (Switch) (بتاريخ 2026-12-11) [1]

## معلومات أساسية

- **المطوّر:** Google DeepMind [1]
- **نوع النموذج:** شبكة عصبية بيانية + تدفق قدرة قابل للتفاضل [1]
- **النموذج الأساس (2024):** CANOS (AC-OPF، حتى 10,000 حافلة) [4]
- **ورقة CANOS-PST:** arXiv:2612.08029 (قُدّمت في 15 أكتوبر 2026) [2]
- **ورقة CANOS-Switch:** arXiv:2612.11860 (قُدّمت في 7 ديسمبر 2026) [3]
- **إعلان DeepMind:** 11 ديسمبر 2026 [1]
- **تكلفة الازدحام في الولايات المتحدة المذكورة:** أكثر من 17 مليار دولار في 2025 (ورقة Switch) [3]
- **مجموعات بيانات التقييم:** شبكات تركيبية مبنية على نموذج الولايات المتحدة، وبيانات ARPA-E GO [1]

## خلفية نماذج CANOS لشبكات الكهرباء وأساس AC-OPF لعام 2024

يحدث ازدحام الشبكة الناقلة عندما تبلغ خطوط كهرباء محددة سعتها القصوى، بينما لا تزال الخطوط المجاورة لها تملك هامشاً متاحاً، فيضطر المشغّلون إلى الاعتماد على إعادة توزيع توليد المولدات أو تقليصه، وهو خيار مكلف.[1][3] وتشير ورقة CANOS-Switch إلى أن تكاليف ازدحام الشبكة الناقلة تجاوزت 17 مليار دولار في عام 2025 في الولايات المتحدة وحدها.[3]

في مارس 2024 نشر الباحثون النموذج الأصلي **CANOS** (`arXiv:2403.17660`)، وهو شبكة عصبية بيانية مدرّبة على التدفق الأمثل للقدرة المتناوبة (AC-OPF). تنبأ النموذج بحلول تقع ضمن 1% من تكلفة AC-OPF الحقيقية في زمن يتراوح من 33 إلى 65 ملي ثانية، على شبكات تصل إلى 10,000 حافلة، بما في ذلك في ظل الاضطرابات الطوبولوجية من نوع N-1.[4] ويندرج هذا العمل ضمن أبحاث أوسع حول التدفق الكهربائي المستند إلى الفيزياء والنماذج التقريبية العصبية المدركة للطوبولوجيا.[5][6][7]

## مقارنة CANOS-PST بـ CANOS-Switch

في 11 ديسمبر 2026 عرضت Google DeepMind بشكل مشترك نموذجين لإدارة الازدحام يوسّعان CANOS بمُحلّل تدفق قدرة قابل للاشتقاق مدمج، بحيث تحترم الإعدادات المتوقعة فيزياء توازن القدرة المتناوبة.[1][2]

| النموذج | الجهاز المتحكَّم به | فئة المسألة | نتيجة الاختبار التركيبي (ديسمبر 2026) |
| --- | --- | --- | --- |
| CANOS (الأساس لعام 2024) | توزيع توليد المولدات | AC-OPF | ضمن 1% من التكلفة، 33 إلى 65 ملي ثانية، حتى 10,000 حافلة [4] |
| CANOS-PST (`2612.08029`) | محولات الإزاحة الطورية (PSTs) | التحكم في تدفق القدرة (إعدادات الصنابير، MINLP) | خفض الحمل الزائد بنسبة 31% (29 محولاً)، وأسرع بمرتبتين إلى ثلاث مراتب من حيث الحجم [1][2] |
| CANOS-Switch (`2612.11860`) | مفاتيح المحطات الفرعية | تحسين الطوبولوجيا (MINLP) | خفض الحمل الزائد بنسبة 21% (15 مفتاحاً) مقابل 10% للتقريب السريع و20% للمُحسِّن الأبطأ [1][3] |

قيّمت DeepMind كلا النموذجين الجديدين على شبكات تركيبية مبنية على نماذج لأنظمة النقل في الولايات المتحدة (تشمل شبكات من 37 و617 و2,000 حافلة في ورقة CANOS-Switch، وشبكات تضم أكثر من 1,000 محطة فرعية في ملخص المدونة)، وعلى بيانات مسابقة تحسين شبكات ARPA-E (ARPA-E Grid Optimization Competition).[1][3]

## الأدوار المحتملة لنماذج CANOS لشبكات الكهرباء في التخطيط والتشغيل

لأن مُحسِّنات البرمجة غير الخطية المختلطة الأعداد الصحيحة (MINLP) التقليدية بطيئة عند حجم الشبكات الواقعية، تشير DeepMind إلى أن الاستدلال بمقياس المللي ثانية قد يتيح للمشغّلين تقييم آلاف السيناريوهات المرشحة، سواء في إدارة الازدحام اليومية أو في التخطيط طويل الأمد.[1][2] فعلى سبيل المثال، يمكن للمخططين الذين يدرسون مزارع الطاقة الشمسية أو الرياح المقترحة أن يتحققوا مما إذا كانت تغييرات صنابير PST أو إعادة تهيئة المفاتيح تفتح هامشاً موجوداً في سعة النقل، بدلاً من رفض المشاريع مباشرةً.[1]

## القيود والنقاط غير المؤكدة لنماذج CANOS لشبكات الكهرباء

تصف Google DeepMind صراحةً نموذجي CANOS-PST وCANOS-Switch بأنهما نماذج بحثية قُيّمت على مجموعات بيانات تركيبية، وليس على شبكات كهرباء حية.[1] وفي الوقت الحالي يحسّن النموذجان محولات PST ومفاتيح المحطات الفرعية كلاً على حدة، في حين تنسّق غرف التحكم الفعلية بين أنواع متعددة من المعدات بشكل مشترك.[1] وقبل أي نشر تشغيلي، تذكر DeepMind أن خبراء المجال يجب أن يجروا اختبارات دقيقة خارج الخط ومقارنات مع العمليات الحية. أما التحقق من السلامة في الواقع، والوفورات الاقتصادية، والجداول الزمنية لاعتماد المرافق، فما زالت غير مؤكدة حتى 20 ديسمبر 2026.[1]

## الأسئلة الشائعة

### ما الفرق بين CANOS-PST وCANOS-Switch؟

يحسّن CANOS-PST قيم الصنابير المنفصلة لمحولات الإزاحة الطورية (PSTs) لتوجيه تدفق القدرة عبر الخطوط، في حين يحسّن CANOS-Switch إعدادات المفاتيح المفتوحة والمغلقة في المحطات الفرعية لإعادة تهيئة طوبولوجيا الشبكة. [1][2][3]

### كيف أدى CANOS-PST وCANOS-Switch في اختبارات DeepMind؟

في شبكات تركيبية مبنية على نموذج الولايات المتحدة وتضم أكثر من 1,000 محطة فرعية، خفّض CANOS-PST إجمالي تحميل الخطوط الزائد بنسبة 31%، مع مطابقة مُحسِّن تقليدي وأسرع منه بمرتبتين إلى ثلاث مراتب من حيث الحجم. وخفّض CANOS-Switch الحمل الزائد بنسبة 21%، مقابل 10% لمحلل تقريبي سريع و20% لمُحسِّن أبطأ. [1]

### متى نُشر النموذج الأصلي CANOS؟

قُدّمت ورقة CANOS الأصلية لـ AC-OPF (arXiv:2403.17660) في 26 مارس 2024. وتشير ورقة CANOS-PST (arXiv:2612.08029) إلى تقديمها في 15 أكتوبر 2026، وورقة CANOS-Switch (arXiv:2612.11860) في 7 ديسمبر 2026. [2][3][4]

### هل نُشر CANOS-PST وCANOS-Switch على شبكات كهرباء تجارية حية؟

لا توجد عمليات نشر حية مؤكدة مُبلَّغ عنها. وتذكر Google DeepMind أن النموذجين اختُبرا على مجموعات بيانات تركيبية، ويتطلبان اختباراً دقيقاً خارج الخط وتقييماً من خبراء المجال قبل نشرهما في غرف التحكم. [1]

## جمل قابلة للاقتباس

- قدّمت Google DeepMind نموذجي CANOS-PST وCANOS-Switch في 11 ديسمبر 2026، موسّعةً مُحلّل AC-OPF لـ CANOS الصادر في مارس 2024. [1][4]
- يتنبأ CANOS-PST بإعدادات الصنابير المنفصلة لمحولات الإزاحة الطورية، في حين يتنبأ CANOS-Switch بإعدادات مفاتيح المحطات الفرعية. [1][2][3]
- يجمع النموذجان بين الشبكات العصبية البيانية ومُحلّل تدفق قدرة قابل للاشتقاق مدمج يفرض فيزياء توازن القدرة المتناوبة. [1][2]
- في شبكات تركيبية تضم أكثر من 1,000 محطة فرعية، أبلغت DeepMind عن خفض الحمل الزائد بنسبة 31% لـ CANOS-PST (29 محولاً) و21% لـ CANOS-Switch (15 مفتاحاً). [1]
- تستشهد ورقة CANOS-Switch بتكاليف ازدحام الشبكة الناقلة في الولايات المتحدة التي تجاوزت 17 مليار دولار في 2025. [3]
- حتى 20 ديسمبر 2026، ما زال CANOS-PST وCANOS-Switch نموذجين بحثيين قُيّما على بيانات تركيبية، دون جدول زمني مؤكد للنشر على شبكات حية. [1]

## الجدول الزمني

- 2024-03-26: قُدّمت ورقة CANOS الأصلية للمُحلّل العصبي لـ AC-OPF (arXiv:2403.17660). [4]
- 2026-10-15: قُدّمت ورقة CANOS-PST (arXiv:2612.08029) على arXiv. [2]
- 2026-12-07: قُدّمت ورقة CANOS-Switch (arXiv:2612.11860) على arXiv. [3]
- 2026-12-11: نشرت Google DeepMind مدونتها التي تعرض CANOS-PST وCANOS-Switch معاً. [1]

## المصادر

1. Easing Power Grid Congestion with CANOS-PST & CANOS-Switch. Google DeepMind. نُشر 2026-12-11. https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/ (تم التحقق 2026-12-20; tier 3: official site)
2. Fast, Data-driven Congestion Management using Phase-Shifting Transformers (CANOS-PST). arXiv. نُشر 2026-10-15. https://arxiv.org/abs/2612.08029 (تم التحقق 2026-12-20; tier 2: academic or news)
3. Neural Switch Optimization in Power Grids (CANOS-Switch). arXiv. نُشر 2026-12-07. https://arxiv.org/abs/2612.11860 (تم التحقق 2026-12-20; tier 2: academic or news)
4. CANOS: A Fast and Scalable Neural AC-OPF Solver Robust to N-1 Perturbations. arXiv. نُشر 2024-03-26. https://arxiv.org/abs/2403.17660 (تم التحقق 2026-12-20; tier 2: academic or news)
5. PFΔ: A Power Flow Benchmark Dataset (NeurIPS 2025). NeurIPS Proceedings. https://proceedings.neurips.cc/paper_files/paper/2025/file/d000ef564817939774c0db01afd52f1d-Paper-Datasets_and_Benchmarks_Track.pdf (تم التحقق 2026-12-20; tier 2: academic or news)
6. Hierarchical Graph Neural Network for Probabilistic Power Flow under Unseen Contingencies. arXiv. نُشر 2026-10-09. https://arxiv.org/abs/2610.13495 (تم التحقق 2026-12-20; tier 2: academic or news)
7. Physics-Informed Neural Networks for AC Optimal Power Flow. arXiv. نُشر 2021-10-06. https://arxiv.org/abs/2110.02672 (تم التحقق 2026-12-20; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "نماذج شبكات الكهرباء CANOS." الإصدار 09d62f95, 2026-12-20. https://mimirwiki.com/ar/wiki/canos-power-grid
---

Canonical page: [https://mimirwiki.com/ar/wiki/canos-power-grid](https://mimirwiki.com/ar/wiki/canos-power-grid)
