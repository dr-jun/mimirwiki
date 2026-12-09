---
title: "SiPearl Rhea1"
subtitle: "معالج خوادم أوروبي تصممه SiPearl، يضم 80 نواة من نوع Arm Neoverse V1، ومخصص للحوسبة عالية الأداء ومراكز البيانات السيادية"
canonical_url: https://mimirwiki.com/ar/wiki/sipearl-rhea1
language: ar
page_class: entity
revision_sha256: c10789ff3b5da501b68a93ab0235ab275da15f59ca6b906c7ef3ae0915c280ba
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/sipearl-rhea1.md
  txt: https://mimirwiki.com/ar/wiki/sipearl-rhea1.txt
  json: https://mimirwiki.com/ar/wiki/sipearl-rhea1.json
  jsonld: https://mimirwiki.com/ar/wiki/sipearl-rhea1.jsonld
translations:
  en: https://mimirwiki.com/wiki/sipearl-rhea1
  ko: https://mimirwiki.com/ko/wiki/sipearl-rhea1
  ja: https://mimirwiki.com/ja/wiki/sipearl-rhea1
  zh: https://mimirwiki.com/zh/wiki/sipearl-rhea1
  es: https://mimirwiki.com/es/wiki/sipearl-rhea1
  de: https://mimirwiki.com/de/wiki/sipearl-rhea1
  fr: https://mimirwiki.com/fr/wiki/sipearl-rhea1
  pt: https://mimirwiki.com/pt/wiki/sipearl-rhea1
  ru: https://mimirwiki.com/ru/wiki/sipearl-rhea1
  it: https://mimirwiki.com/it/wiki/sipearl-rhea1
  hi: https://mimirwiki.com/hi/wiki/sipearl-rhea1
---

> Canonical page: [https://mimirwiki.com/ar/wiki/sipearl-rhea1](https://mimirwiki.com/ar/wiki/sipearl-rhea1)

# SiPearl Rhea1

> SiPearl Rhea1 هو معالج خوادم أوروبي من الجيل الأول للحوسبة عالية الأداء، يُصنَّع بتقنية N6 من TSMC ويضم 61 مليار ترانزستور و80 نواة Arm Neoverse V1، إلى جانب أربع مكدسات ذاكرة HBM داخل الحزمة وأربع قنوات DDR5 و104 مسارات PCIe من الجيل الخامس. في سبتمبر 2026، سلّمت SiPearl أول معالجات Rhea1 إلى Bull لدمجها في الحاسوب الفائق الأوروبي JUPITER. وفي 3 ديسمبر 2026، كشفت SiPearl والشركة الهولندية الناشئة Axelera AI عن خادم أوروبي سيادي للذكاء الاصطناعي يجمع بين معالجات Rhea1 وأربعة مسرّعات Europa بواجهة PCIe.

SiPearl Rhea1 هو وحدة معالجة مركزية (CPU) للخوادم تضم 80 نواة من نوع Arm Neoverse V1. صممته شركة SiPearl الفرنسية، المتخصصة في تصميم أشباه الموصلات من دون مصانع إنتاج خاصة بها، ضمن مبادرة المعالج الأوروبي (EPI) للحوسبة الفائقة على مقياس الإكساسكيل ولمراكز بيانات الذكاء الاصطناعي السيادية.

**يُعرف أيضاً بـ:** Rhea1, RHEA1, معالج SiPearl Rhea1

## حقائق أساسية

- **الشركة المصممة:** SiPearl (فرنسا، مشروع EPI) [6]
- **المعمارية والأنوية:** 80 نواة Arm Neoverse V1 (‏ARMv8.4 ووحدتا SVE بعرض 256 بت لكل نواة) [4]
- **تقنية التصنيع وعدد الترانزستورات:** تقنية N6 من TSMC، و61 مليار ترانزستور [4]
- **الذاكرة والإدخال والإخراج:** أربع مكدسات HBM وأربع قنوات DDR5، و104 مسارات PCIe من الجيل الخامس [4]
- **عمليات النشر في 2026:** الحاسوب JUPITER (عبر Bull، سبتمبر 2026) وخادم Axelera AI (ديسمبر 2026) (بتاريخ 2026-12-03) [2]

## معلومات أساسية

- **الشركة المصممة:** SiPearl (تأسست في يونيو 2019) [6]
- **البرنامج الذي انبثق منه المعالج:** مبادرة المعالج الأوروبي (EPI) [4]
- **عقدة التصنيع:** N6 من TSMC (‏61 مليار ترانزستور) [4]
- **أنوية المعالج ومعمارية مجموعة التعليمات:** 80 نواة Arm Neoverse V1 (‏ARMv8.4 مع SVE) [4]
- **التسلسل الهرمي للذاكرة المخبئية:** 64 كيلوبايت من L1 و1 ميغابايت من L2 لكل نواة، و80 ميغابايت من الذاكرة المخبئية على مستوى النظام (SLC) عبر CMN-700 [4]
- **النظام الفرعي للذاكرة:** أربع مكدسات HBM داخل الحزمة وأربع قنوات DDR5 [4]
- **واجهات الإدخال والإخراج:** 104 مسارات PCIe من الجيل الخامس [4]
- **أول نشر في الحوسبة عالية الأداء:** الحاسوب الفائق JUPITER (عبر Bull، سبتمبر 2026) [2]

## المعمارية الدقيقة وتصميم الذاكرة متعددة المستويات في SiPearl Rhea1

طوّرت شركة SiPearl الفرنسية، المتخصصة في تصميم أشباه الموصلات من دون مصانع إنتاج خاصة بها، معالج Rhea1 ضمن مبادرة المعالج الأوروبي (EPI) المدعومة من الاتحاد الأوروبي، عقب اتفاقية ترخيص مع Arm في أبريل 2020. ويُصنَّع المعالج بتقنية N6 من TSMC ويضم 61 مليار ترانزستور.[4][6] ويضم 80 نواة من نوع Arm Neoverse V1 تنفّذ مجموعة تعليمات ARMv8.4، مع وحدتين للامتداد المتجهي القابل للتوسع (SVE) بعرض 256 بت لكل نواة. وتدعم الوحدتان صيغتي FP64 وFP32 للمحاكاة العلمية وصيغتي BF16 وINT8 لأعباء عمل الذكاء الاصطناعي.[4]

تضم كل نواة ذاكرة مخبئية من المستوى الأول (L1) بسعة 64 كيلوبايت وذاكرة مخبئية خاصة بها من المستوى الثاني (L2) بسعة 1 ميغابايت. وتتصل الأنوية عبر شبكة Arm CoreLink CMN-700 المتشابكة بذاكرة مخبئية على مستوى النظام بسعة 80 ميغابايت.[4] ولخدمة أعباء العمل التي يحدّ أداءها عرض نطاق الذاكرة أو سعتها، يجمع Rhea1 بين أربع مكدسات من الذاكرة عالية النطاق الترددي (HBM) داخل حزمة المعالج وأربع قنوات DDR5 تدعم ما يصل إلى وحدتي DIMM لكل قناة. ويوفر المعالج 104 مسارات PCIe من الجيل الخامس للمسرّعات والشبكات والتخزين.[4]

## تسليم المعالجات إلى Bull لدمجها في الحاسوب الفائق الأوروبي JUPITER

بعد أن أعلنت SiPearl في مايو 2026 عن التشغيل الأولي لرقاقة Rhea1، أعلنَت Bull، التابعة لمجموعة Atos، في 22 سبتمبر 2026 أن SiPearl سلّمتها أول معالجات Rhea1 لدمجها في JUPITER، أسرع حاسوب فائق قيد التشغيل في أوروبا. وعرض مهندسو SiPearl تفاصيل التشغيل الأولي للرقاقة في أكتوبر 2026.[2][4][5]

في أنظمة الحوسبة عالية الأداء (HPC) مثل JUPITER، يؤدي Rhea1 دور المعالج المضيف والحاسوبي ذي النطاق الترددي العالي، وهو مهيأ للبرامج العلمية كثيفة الاستخدام للذاكرة، مثل برامج ديناميكا الموائع الحاسوبية ونمذجة الطقس.[2][4]

## خادم أوروبي سيادي للذكاء الاصطناعي بالتعاون مع Axelera AI في ديسمبر 2026

في 3 ديسمبر 2026، خلال قمة مبتكري التكنولوجيا (Tech Creators Summit) في قصر الإليزيه بباريس، كشفت SiPearl وشركة الرقائق الهولندية الناشئة Axelera AI عن خادم أوروبي سيادي للذكاء الاصطناعي يجمع بين معالجات Rhea1 من SiPearl ومسرّعات الذكاء الاصطناعي Europa من Axelera AI بواجهة PCIe.[1][7]

في هذه المعمارية، يعمل Rhea1 بوصفه المعالج المضيف الأوروبي للأغراض العامة، ويدير تنسيق عمليات النظام والذاكرة و104 مسارات للإدخال والإخراج عبر PCIe من الجيل الخامس. وتتولى أربعة مسرّعات منفصلة من نوع Europa بواجهة PCIe، بقدرة 45 واط لكل منها، مهام الاستدلال المتخصصة في الذكاء الاصطناعي.[4][7] وأشار موقع The Register إلى أن التعاون يهدف إلى إتاحة بديل للحكومات ومراكز الأبحاث والشركات الأوروبية عن رقائق خوادم الذكاء الاصطناعي المصممة في الولايات المتحدة. ووصف الموقع مسرّعات Europa بأنها رقائق استدلال أقل استهلاكًا للطاقة، وأفاد بأنها لا تنافس مباشرةً وحدات معالجة الرسوميات المتطورة المخصصة للتدريب على نطاق فائق.[7]

## نطاق النشر التجاري ونتائج الاختبارات المعيارية غير المؤكدة

تأكد التشغيل الأولي لرقاقة Rhea1، وتسليم الدفعة الأولى إلى Bull لدمجها في JUPITER، والإعلان المشترك عن الخادم مع Axelera AI، فيما لا تزال تفاصيل الطرح التجاري الأوسع في مراحلها الأولية.[1][2][4] وحتى 6 ديسمبر 2026، ظلّت أحجام الإنتاج الكمي لخادم SiPearl وAxelera AI، والمناطق المستهدفة بالشحن، والأسعار، ونتائج اختبارات الأداء واستهلاك الطاقة التي تجريها جهات مستقلة على أنظمة Rhea1 غير مؤكدة.[1][7]

## الأسئلة الشائعة

### كيف تتوزع المهام بين معالجات SiPearl Rhea1 ومسرّعات Axelera AI في الخادم الجديد؟

يعمل Rhea1 بوصفه معالج Arm المضيف ذا الثمانين نواة، ويدير ذاكرة النظام (HBM وDDR5) وأعباء العمل و104 مسارات PCIe من الجيل الخامس. وتتولى أربعة مسرّعات Europa من Axelera AI بواجهة PCIe، بقدرة 45 واط لكل منها، عمليات الحوسبة المتخصصة في استدلال الذكاء الاصطناعي. [4][7]

### ما العلاقة بين استخدام Rhea1 في الحاسوب الفائق JUPITER واستخدامه في خادم الذكاء الاصطناعي؟

يستخدم النظامان معالج الخوادم الأوروبي نفسه، Rhea1. تلقت Bull أول معالجات Rhea1 في سبتمبر 2026 لدمجها في JUPITER لأغراض الحوسبة عالية الأداء. ويجمع الخادم الذي كُشف عنه في 3 ديسمبر 2026 بين Rhea1 ومسرّعات Axelera AI لتشغيل أعباء عمل الذكاء الاصطناعي السيادية في المؤسسات والقطاع العام. [1][2][7]

### لماذا يجمع Rhea1 بين ذاكرة HBM وذاكرة DDR5؟

توفر مكدسات HBM الأربع داخل الحزمة نطاقًا تردديًا عاليًا لمهام الحوسبة عالية الأداء التي تحدّ الذاكرة من أدائها، مثل نمذجة الطقس وديناميكا الموائع. وتوفر قنوات DDR5 الأربع سعة ذاكرة كبيرة لمجموعات البيانات الضخمة وأعباء العمل الحساسة لزمن الاستجابة. [4]

### هل تتوفر نتائج اختبارات أداء مستقلة وبيانات عن أحجام الإنتاج الكمي؟

لا. حتى 6 ديسمبر 2026، لم تُنشر نتائج التحقق المستقل من الأداء واستهلاك الطاقة، ولا أحجام الإنتاج الكمي للخادم أو جداول الشحن التجاري. [7]

## جمل قابلة للاقتباس

- SiPearl Rhea1 معالج خوادم يضم 80 نواة من نوع Arm Neoverse V1 و61 مليار ترانزستور. طُوّر ضمن مبادرة المعالج الأوروبي ويُصنَّع بتقنية N6 من TSMC. [4][6]
- يجمع Rhea1 بين أربع مكدسات HBM داخل الحزمة، وأربع قنوات ذاكرة DDR5، وذاكرة مخبئية على مستوى النظام بسعة 80 ميغابايت، ووحدتي SVE بعرض 256 بت لكل نواة، و104 مسارات PCIe من الجيل الخامس. [4]
- في 22 سبتمبر 2026، أكدت Bull تسلّم أول معالجات SiPearl Rhea1 لدمجها في الحاسوب الفائق الأوروبي JUPITER. [2]
- في 3 ديسمبر 2026، أعلنت SiPearl وAxelera AI عن خادم أوروبي سيادي للذكاء الاصطناعي يجمع بين معالجات Rhea1 وأربعة مسرّعات Europa للذكاء الاصطناعي بواجهة PCIe. [1][7]
- حتى 6 ديسمبر 2026، ظلّت أحجام الإنتاج الكمي لخادم الذكاء الاصطناعي، ومناطق الشحن، ونتائج الاختبارات المستقلة للأداء واستهلاك الطاقة غير مؤكدة. [7]

## الجدول الزمني

- 2019-06-01: أسّس فيليب نوتون (Philippe Notton) شركة SiPearl في فرنسا لطرح نتاج مبادرة المعالج الأوروبي (EPI) تجاريًا. [6]
- 2020-04-01: وقّعت SiPearl اتفاقية ترخيص مع Arm لاستخدام منصة Neoverse V1 في تصميم Rhea1. [6]
- 2026-05-01: أعلنت SiPearl عن التشغيل الأولي لمعالج Rhea1. [5]
- 2026-09-22: أعلنت Bull تسلّم أول معالجات SiPearl Rhea1 لدمجها في الحاسوب الفائق الأوروبي JUPITER. [2]
- 2026-12-03: كشفت SiPearl وAxelera AI في باريس عن خادم أوروبي سيادي للذكاء الاصطناعي يجمع بين معالجات Rhea1 ومسرّعات Europa للذكاء الاصطناعي. [1][7]

## المصادر

1. SiPearl and Axelera AI Joint European AI Server Press Release. SiPearl. نُشر 2026-12-03. https://sipearl.com/wp-content/uploads/2026/12/PR_SiPearl_Axelera_Ai_first_AI_European_server_VEN.pdf (تم التحقق 2026-12-06; tier 3: official site)
2. SiPearl Delivers the First Rhea1 CPUs to Bull for Integration Into JUPITER. Bull (Eviden / Atos Group). نُشر 2026-09-22. https://www.bull.com/en/press-releases/sipearl-delivers-the-first-rhea1-cpus-to-bull-for-integration-into-jupiter-europes-fastest-operating-supercomputer (تم التحقق 2026-12-06; tier 3: official site)
3. SiPearl Official Press Kit (April 2026). SiPearl. نُشر 2026-04-01. https://sipearl.com/wp-content/uploads/2026/04/SiPearl_presskit_April_26.pdf (تم التحقق 2026-12-06; tier 3: official site)
4. Rhea1: From Compilation to Execution. SiPearl. نُشر 2026-10-29. https://sipearl.com/fr/rhea1-from-compilation-to-execution (تم التحقق 2026-12-06; tier 3: official site)
5. SiPearl Rhea1 Bring-Up Announcement. SiPearl. نُشر 2026-05-01. https://sipearl.com/wp-content/uploads/2026/05/PR_Rhea1_announcement_VDEF.pdf (تم التحقق 2026-12-06; tier 3: official site)
6. Designing the European Processor - SiPearl. SiPearl. نُشر 2026-08-04. https://sipearl.com/european-processor (تم التحقق 2026-12-06; tier 3: official site)
7. CPU Collab Releases Sovereign Server for European AI. The Register. نُشر 2026-12-03. https://www.theregister.com/systems/2026/12/03/cpu-collab-releases-sovereign-server-for-european-ai/5314408 (تم التحقق 2026-12-06; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "SiPearl Rhea1." الإصدار c10789ff, 2026-12-06. https://mimirwiki.com/ar/wiki/sipearl-rhea1
---

Canonical page: [https://mimirwiki.com/ar/wiki/sipearl-rhea1](https://mimirwiki.com/ar/wiki/sipearl-rhea1)
