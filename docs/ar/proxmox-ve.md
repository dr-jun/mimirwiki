---
title: "بيئة بروكسموكس الافتراضية (Proxmox VE)"
subtitle: "منصة مؤسسية مفتوحة المصدر لمحاكاة الخوادم افتراضياً تجمع بين KVM وLXC والعنقدة والتخزين المعرّف بالبرمجيات"
canonical_url: https://mimirwiki.com/ar/wiki/proxmox-ve
language: ar
page_class: entity
revision_sha256: 46993a3a2ba8b205da5a1c8718b136833830f2de890c733bfd0fe9ad7ca1908a
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ar/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/ar/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/ar/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/ar/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/ar/wiki/proxmox-ve](https://mimirwiki.com/ar/wiki/proxmox-ve)

# بيئة بروكسموكس الافتراضية (Proxmox VE)

> منصة Proxmox VE هي بيئة محاكاة افتراضية مفتوحة المصدر مرخصة بموجب AGPLv3 تجمع بين أجهزة KVM الافتراضية وحاويات LXC والعنقدة متعددة السادة والتعافي المتكامل من الكوارث. يعمل أحدث إصداراتها، Proxmox VE 9.3 (25 نوفمبر 2026)، على نظام Debian Trixie (13.8) مع النواة 7.0 (7.3 اختيارية)، وQEMU 11.1، وLXC 7.0، وZFS 2.4، وCeph Tentacle/Umbrella، بينما تتوفر اشتراكات مؤسسية اختيارية بتكلفة 120 أو 370 أو 550 أو 1,100 يورو لكل مقبس معالج سنوياً. وفي 22 ديسمبر 2026، أصدرت Proxmox الإشعار الأمني PSA-2026-00144-1 لمعالجة خمس ثغرات في طرفيات التحكم، منها CVE-2026-157312 (CVSS 3.1: 9.9، وCVSS 4.0: 9.4)، في حزمتي spiceterm (<3.4.3) وvncterm (<1.9.3)؛ ولم تتأثر الطرفيات المبنية على xterm.js، كما لم يُؤكَّد أي استغلال نشط للثغرة حتى 25 ديسمبر 2026.

بيئة بروكسموكس الافتراضية (Proxmox Virtual Environment أو Proxmox VE) هي منصة مفتوحة المصدر لإدارة المحاكاة الافتراضية للخوادم تطورها شركة Proxmox Server Solutions GmbH. تُرخَّص المنصة بموجب رخصة جنو أفيرو العمومية الإصدار الثالث (AGPLv3)، وتدمج مراقب الأجهزة الافتراضية KVM وحاويات لينكس (LXC) والتخزين المعرّف بالبرمجيات والشبكات وعناقيد التوافر العالي في حزمة إدارة موحدة تعمل عبر الويب وسطر الأوامر.

**يُعرف أيضاً بـ:** Proxmox VE, PVE, بيئة بروكسموكس الافتراضية (Proxmox Virtual Environment)

## حقائق أساسية

- **المطور:** Proxmox Server Solutions GmbH [2]
- **الرخصة:** رخصة جنو أفيرو العمومية الإصدار 3 (AGPLv3) [2]
- **أحدث إصدار:** Proxmox VE 9.3 (25 نوفمبر 2026) (بتاريخ 2026-11-25) [3]
- **أسعار الاشتراكات:** 120 / 370 / 550 / 1,100 يورو لكل مقبس معالج سنوياً [4]
- **الإشعار الأمني PSA-2026-00144-1:** أُصلِح في spiceterm >= 3.4.3 وvncterm >= 1.9.3 (بتاريخ 2026-12-22) [5]

## معلومات أساسية

- **المنتج:** بيئة بروكسموكس الافتراضية (Proxmox VE) [1]
- **المطور:** Proxmox Server Solutions GmbH [2]
- **الرخصة:** GNU AGPLv3 [2]
- **المحاكاة الافتراضية الأساسية:** KVM (أجهزة افتراضية كاملة) وLXC (حاويات) [1]
- **أحدث إصدار:** 9.3 (صدر في 25 نوفمبر 2026) (بتاريخ 2026-11-25) [3]
- **نظام التشغيل الأساسي (9.3):** Debian Trixie (13.8)، النواة 7.0 (7.3 اختيارية) [3]
- **المكونات الرئيسية (9.3):** QEMU 11.1، وLXC 7.0، وZFS 2.4، وCeph 20.2.5 / 21.2.0 [3]
- **فئات الاشتراك السنوي:** 120 / 370 / 550 / 1,100 يورو لكل مقبس [4]

## نظرة عامة والهندسة المعمارية

**بيئة بروكسموكس الافتراضية (Proxmox Virtual Environment أو Proxmox VE)** هي منصة مفتوحة المصدر مبنية على دبيان (Debian) لإدارة المحاكاة الافتراضية للخوادم، تطورها وتصونها شركة **Proxmox Server Solutions GmbH**.[1][2] تصدر المنصة بموجب **رخصة جنو أفيرو العمومية، الإصدار الثالث (AGPLv3)**، وتجمع بين **المحاكاة الافتراضية الكاملة عبر KVM** (لتشغيل أجهزة لينكس وويندوز الافتراضية) و**حاويات لينكس (LXC)** خفيفة الوزن ضمن منصة موحدة معرّفة بالبرمجيات.[1][2]

يدير مسؤولو النظم عُقَد الحوسبة، والتخزين المعرّف بالبرمجيات، والشبكات المعرّفة بالبرمجيات، والنسخ الاحتياطي، وعناقيد التوافر العالي (HA) متعددة السادة من خلال واجهة ويب متكاملة أو أدوات سطر الأوامر.[1][2][4] ويمكن تثبيت Proxmox VE مباشرة على العتاد المادي (Bare metal) باستخدام صور ISO، أو فوق نظام دبيان مثبت مسبقاً.[2]

## إصدار Proxmox VE 9.3 وأبرز المزايا

صدر الإصدار **Proxmox VE 9.3** في **25 نوفمبر 2026**، مبنياً على **Debian Trixie (13.8)** مع اعتماد **نواة لينكس 7.0** كإصدار مستقر افتراضي (وتوفر النواة **7.3** كخيار إضافي).[3] وتشمل مكونات الحزمة المدمجة كلاً من **QEMU 11.1**، و**LXC 7.0**، و**ZFS 2.4**، و**Ceph Tentacle 20.2.5**، و**Ceph Umbrella 21.2.0**.[3]

وتتضمن أبرز الإضافات الموضحة في ملاحظات خارطة طريق Proxmox VE 9.3 ما يلي:[3]

- **إعداد موجَّه لوحدات LVM المشتركة وتعدد المسارات (Multipath):** طريقة عرض جديدة لشبكات منطقة التخزين (SAN) ضمن المسار `Datacenter -> SAN` تعرض حالة المسارات والاستخدام لوحدات التخزين المنطقية (LUNs) عبر عُقَد العنقود، وتوفر إعداداً موجَّهاً لوحدات LVM المشتركة عبر بروتوكولات iSCSI، والقنوات الليفية (Fibre Channel)، وNVMe over Fabrics.[3]
- **سجلات تشغيلية منظمة:** عروض سجلات مرمزة بالألوان في لوحة سجل النظام (System Log)، ولوحة جديدة لسجل الوصول إلى واجهة برمجة التطبيقات (API Access Log) ضمن `Node -> System`، ولوحة سجل حزم APT ضمن `Node -> Updates` تعرض عمليات الحزم وسجلات التغييرات.[3]
- **تحديثات الشبكات المعرّفة بالبرمجيات (SDN):** تحسينات على مناطق وأنسجة SDN، بما في ذلك تعزيزات لنسيج WireGuard.[3]

## الاشتراكات وفئات الدعم

بينما تتوفر الشيفرة المصدرية لمنصة Proxmox VE مجاناً بموجب رخصة AGPLv3، تقدم شركة Proxmox اشتراكات سنوية تُحتسب لكل مقبس معالج (CPU socket)، وتتيح الوصول إلى مستودع المؤسسات (Enterprise Repository)، والتكامل مع أداة Proxmox Datacenter Manager، ومستويات متدرجة من الدعم الفني (الأسعار صافية وغير شاملة لضريبة القيمة المضافة):[2][4]

| فئة الاشتراك | السعر السنوي (لكل مقبس معالج) | شروط الدعم الرئيسية |
| --- | --- | --- |
| **Community (المجتمعي)** | **120 يورو** | دعم عبر منتدى المجتمع؛ الوصول إلى مستودع المؤسسات [4] |
| **Basic (الأساسي)** | **370 يورو** | 3 تذاكر دعم سنوياً؛ استجابة خلال يوم عمل واحد [4] |
| **Standard (القياسي)** | **550 يورو** | 10 تذاكر دعم سنوياً؛ استجابة خلال 4 ساعات؛ دعم على مدار الساعة (24/7) مقرر بحلول نهاية عام 2026؛ دعم عن بُعد عبر SSH وتحديثات دون اتصال [4] |
| **Premium (المتميز)** | **1,100 يورو** | تذاكر غير محدودة؛ استجابة خلال ساعتين؛ دعم على مدار الساعة (24/7) (متاح منذ 19 أكتوبر 2026)؛ دعم عن بُعد عبر SSH وتحديثات دون اتصال [4] |

## الإشعار الأمني لطرفيات التحكم: PSA-2026-00144-1 وCVE-2026-157312

في **22 ديسمبر 2026**، نشرت شركة Proxmox الإشعار الأمني الرسمي **`PSA-2026-00144-1`** لمعالجة ثغرات أمنية متعددة في **`spiceterm`** و**`vncterm`**، وهما البرنامجان العاملان على الخادم المضيف لتوفير طرفيات التحكم الافتراضية عبر بروتوكولي SPICE وVNC.[5] وأوضحت Proxmox أن هذه الثغرات سمحت **لمهاجم مصادق عليه يمتلك صلاحية الوصول إلى تلك الطرفيات** بتنفيذ **شيفرات برمجية عشوائية بصلاحيات الجذر (root) على المضيف**.[5] ومن المهم الإشارة إلى أن **طرفيات التحكم المبنية على `xterm.js` لم تتأثر**.[5] اكتشف هذه المشكلات وأبلغ عنها بشكل خاص الباحث **John JEAN (Wargan)**، وقد جمعت Proxmox خمسة معرّفات تحت هذا الإشعار: **`CVE-2026-157310`**، و**`CVE-2026-157311`**، و**`CVE-2026-157312`**، و**`CVE-2026-157313`**، و**`CVE-2026-157866`**.[5]

| البند | التفاصيل |
| --- | --- |
| **الإشعار الرئيسي** | `PSA-2026-00144-1` (نُشر في 22 ديسمبر 2026) [5] |
| **المعرّف الأشد خطورة** | **`CVE-2026-157312`** (طفح كومة/أعداد صحيحة في `spiceterm` قبل الإصدار 3.4.3؛ جهة الترقيم CNA: VulnCheck) [7][8] |
| **تصنيفات الخطورة** | **CVSS v3.1: 9.9 (حرجة)**؛ **CVSS v4.0: 9.4 (حرجة)** (مُعيَّنة من قِبل VulnCheck؛ حالة صفحة NVD: `Awaiting Enrichment`) [7] |
| **الطرفيات المتأثرة / الآمنة** | المتأثرة: Proxmox VE <= 9.3، طرفيات SPICE (`spiceterm <= 3.4.2`) وVNC (`vncterm <= 1.9.2`). **غير المتأثرة:** الطرفيات المبنية على `xterm.js` [5][9] |
| **إصدارات الحزم المُرقَّعة** | **`spiceterm >= 3.4.3`** و**`vncterm >= 1.9.3`** [5][6] |
| **حالة الاستغلال** | **لا توجد تقارير مؤكدة** حتى **25 ديسمبر 2026**؛ غير مدرجة في كتالوج الثغرات المستغلة المعروفة (KEV) التابع لوكالة CISA [10] |

وفقاً لمستودع git الرسمي لحزمة `spiceterm`، صدر الإصدار `3.4.3` في 22 ديسمبر 2026 متضمناً إصلاحات لتقييد أحجام الطرفية المطلوبة، والتحقق من أحجام مقاطع ورسائل `vdagent`، وإصلاح الذاكرة الداعمة للمؤشر، وتحديد طلبات المصادقة.[6] ويحدد إشعار مكتشف الثغرة (**John Jean, Wargan**) أن الأنظمة المتأثرة هي **Proxmox VE 9.3 والإصدارات الأقدم** (`spiceterm <= 3.4.2` و`vncterm <= 1.9.2`)، وأن الاستغلال يتطلب حساباً يحمل صلاحية **`VM.Console`** على حاوية (أو، بالنسبة لمشكلة `LibVNCServer` المدمجة، الوصول إلى الطرفية على جهاز افتراضي مزود بعرض تسلسلي أو صلاحية `PVEVMAdmin`).[9] وأشار تحليل صادر عن شركة **StepSecurity** إلى أن **Proxmox VE 8** وصل إلى نهاية الدعم في أغسطس 2026، مع عدم العثور على حزمة مُرقَّعة في مستودع `pve-no-subscription` حتى **24 ديسمبر 2026**، كما أفاد بعدم وجود أي استغلال نشط معروف حتى **25 ديسمبر 2026**.[10]

بالنسبة للأنظمة المتأثرة، يمكن لمسؤولي النظم فحص الإصدارات المثبتة على كل عقدة باستخدام الأمر `dpkg-query -W spiceterm vncterm`، وتحديث الحزم عبر `apt update && apt install --only-upgrade spiceterm vncterm` (تشير StepSecurity إلى أن ترقية هاتين الحزمتين لا تتطلب إعادة تشغيل الخوادم المضيفة أو إيقاف الأنظمة الضيفة)، وتقييد صلاحيات `VM.Console` في البيئات التي يتعذر فيها تطبيق الترقيع الفوري.[5][10] وبشكل منفصل، أصدرت Proxmox في اليوم التالي، الموافق **23 ديسمبر 2026**، الإشعار **`PSA-2026-00148-1`** (`CVE-2026-137688`) لمعالجة ثغرة مستقلة للهروب من الضيف إلى المضيف في مكوّن `vhost-net` التابع لـ QEMU، والتي أُصلحت في الحزمة `pve-qemu-kvm >= 11.1.3-5`.[5]

## الأسئلة الشائعة

### ما هي بيئة بروكسموكس الافتراضية (Proxmox VE)؟

Proxmox VE هي منصة مفتوحة المصدر مبنية على دبيان لإدارة المحاكاة الافتراضية للخوادم، تطورها شركة Proxmox Server Solutions GmbH بموجب رخصة GNU AGPLv3. تدمج المنصة أجهزة KVM الافتراضية وحاويات LXC والتخزين والشبكات وعناقيد التوافر العالي في واجهة ويب موحدة وسطر أوامر. [1][2]

### ما هو أحدث إصدار من Proxmox VE ومتى صدر؟

صدر الإصدار Proxmox VE 9.3 في 25 نوفمبر 2026، مبنياً على Debian Trixie (13.8) مع النواة 7.0 كإصدار مستقر افتراضي (والنواة 7.3 كخيار إضافي)، إلى جانب QEMU 11.1، وLXC 7.0، وZFS 2.4، وCeph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### كم تبلغ تكلفة اشتراكات Proxmox VE؟

تبلغ الأسعار السنوية الصافية لكل مقبس معالج 120 يورو لفئة Community، و370 يورو لفئة Basic، و550 يورو لفئة Standard، و1,100 يورو لفئة Premium. أصبح الدعم على مدار الساعة (24/7) لفئة Premium متاحاً في 19 أكتوبر 2026، بينما من المقرر توفيره لفئة Standard بحلول نهاية عام 2026. [4]

### ما هي طرفيات التحكم في Proxmox VE المتأثرة بالإشعار PSA-2026-00144-1 والثغرة CVE-2026-157312؟

تتأثر طرفيات التحكم الافتراضية العاملة ببروتوكولي SPICE وVNC والتي يخدمها برنامجا spiceterm (قبل الإصدار 3.4.3) وvncterm (قبل الإصدار 1.9.3)، مما يسمح لمستخدم الطرفية المصادق عليه بتنفيذ شيفرات عشوائية بصلاحيات الجذر على المضيف. وتؤكد Proxmox صراحةً أن الطرفيات المبنية على xterm.js غير متأثرة. [5]

### كيف يمكن لمسؤولي النظم التحقق من الثغرة CVE-2026-157312 وإصلاحها على عُقَد Proxmox VE؟

يمكن تشغيل الأمر dpkg-query -W spiceterm vncterm للتأكد من تثبيت الإصدارين spiceterm >= 3.4.3 وvncterm >= 1.9.3، وتطبيق الإصلاحات عبر الأمر apt update && apt install --only-upgrade spiceterm vncterm. وفي حال تأخر التحديث، يُنصح بتقييد صلاحية الوصول VM.Console. ولم يُؤكَّد أي استغلال نشط للثغرة في الواقع. [5][10]

### هل أُصلحت الثغرة CVE-2026-157312 في الإصدار Proxmox VE 8؟

لم يُعثر على أي حزمة مُرقَّعة للإصدار Proxmox VE 8 في مستودع pve-no-subscription حتى 24 ديسمبر 2026 وفقاً لشركة StepSecurity، التي أشارت إلى أن دعم Proxmox VE 8 قد انتهى في أغسطس 2026. [10]

## جمل قابلة للاقتباس

- منصة Proxmox VE هي منصة مفتوحة المصدر لمحاكاة الخوادم افتراضياً مرخصة بموجب AGPLv3 تجمع بين KVM وLXC، وتطورها شركة Proxmox Server Solutions GmbH. [1][2]
- انطلق الإصدار Proxmox VE 9.3 في 25 نوفمبر 2026 على نظام Debian Trixie (13.8) مع النواة 7.0 افتراضياً (7.3 اختيارية)، وQEMU 11.1، وLXC 7.0، وZFS 2.4، وCeph Tentacle 20.2.5، وCeph Umbrella 21.2.0. [3]
- تبلغ الأسعار السنوية الصافية للاشتراك لكل مقبس معالج 120 يورو (Community)، و370 يورو (Basic)، و550 يورو (Standard)، و1,100 يورو (Premium، مع دعم على مدار الساعة 24/7 بدءاً من 19 أكتوبر 2026). [4]
- يغطي الإشعار الرسمي PSA-2026-00144-1 (الصادر في 22 ديسمبر 2026) خمس ثغرات (من CVE-2026-157310 إلى 157313 وCVE-2026-157866) أبلغ عنها الباحث John JEAN (Wargan)، ويعالجها في الإصدارين spiceterm >= 3.4.3 وvncterm >= 1.9.3. [5]
- تؤكد شركة Proxmox أن طرفيات التحكم المبنية على xterm.js لم تتأثر بالإشعار الأمني PSA-2026-00144-1. [5]
- تُدرج سجلات NVD وMITRE الثغرة CVE-2026-157312 (المُعيَّنة من قِبل VulnCheck) بدرجة خطورة 9.9 (حرجة) وفق مقياس CVSS v3.1 و9.4 (حرجة) وفق مقياس CVSS v4.0، مع إظهار صفحة NVD لحالة Awaiting Enrichment. [7][8]
- يحدد مكتشف الثغرة John Jean (Wargan) الإصدارات المتأثرة بأنها Proxmox VE 9.3 وما قبله (spiceterm <= 3.4.2 وvncterm <= 1.9.2)، مع اشتراط امتلاك صلاحية VM.Console على حاوية (أو جهاز افتراضي بعرض تسلسلي / صلاحية PVEVMAdmin لمشكلة LibVNCServer المدمجة). [9]
- لم تعثر شركة StepSecurity على حزمة مُرقَّعة للإصدار المنتهي الدعم Proxmox VE 8 في مستودع pve-no-subscription حتى 24 ديسمبر 2026، وأفادت بعدم وجود استغلال نشط مؤكد (وعدم إدراجها في قائمة CISA KEV) حتى 25 ديسمبر 2026. [10]
- بشكل منفصل، عالج الإشعار PSA-2026-00148-1 (الصادر في 23 ديسمبر 2026) الثغرة CVE-2026-137688 في الحزمة pve-qemu-kvm >= 11.1.3-5. [5]

## الجدول الزمني

- 2026-10-19: إتاحة خدمة الدعم على مدار الساعة (24/7) لفئة Proxmox Premium، بما يشمل المشتركين الحاليين في الفئة المتميزة. [4]
- 2026-11-25: إطلاق الإصدار Proxmox VE 9.3 على نظام Debian Trixie (13.8) مع النواة 7.0، وQEMU 11.1، وLXC 7.0، وZFS 2.4، وميزة الإعداد الموجَّه لوحدات LVM المشتركة وتعدد المسارات. [3]
- 2026-12-17: الباحث John JEAN (Wargan) يُبلِغ شركة Proxmox بشكل خاص عن الثغرة CVE-2026-157312. [9][10]
- 2026-12-22: شركة Proxmox تنشر الإشعار PSA-2026-00144-1 وتطرح الإصدارين spiceterm 3.4.3 وvncterm 1.9.3؛ وجهة VulnCheck تنشر الثغرة CVE-2026-157312 (بدرجة CVSS 3.1 9.9 / v4.0 9.4). [5][6][7][8]
- 2026-12-23: شركة Proxmox تنشر إشعاراً منفصلاً برقم PSA-2026-00148-1 (للثغرة CVE-2026-137688)، مع إصلاحها في الحزمة pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: شركة StepSecurity تنشر تحليلاً للثغرة CVE-2026-157312 مشيرةً إلى عدم العثور على حزمة مُرقَّعة للإصدار المنتهي الصلاحية Proxmox VE 8 في مستودع pve-no-subscription حتى 24 ديسمبر 2026. [10]
- 2026-12-25: شركة StepSecurity تفيد بعدم وجود أي استغلال نشط مؤكد للثغرة CVE-2026-157312 وتشير إلى عدم إدراجها في كتالوج الثغرات المستغلة المعروفة التابع لوكالة CISA. [10]

## المصادر

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (تم التحقق 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (تم التحقق 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (تم التحقق 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (تم التحقق 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). نُشر 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (تم التحقق 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (تم التحقق 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). نُشر 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (تم التحقق 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). نُشر 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (تم التحقق 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). نُشر 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (تم التحقق 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. نُشر 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (تم التحقق 2026-12-27; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "بيئة بروكسموكس الافتراضية (Proxmox VE)." الإصدار 46993a3a, 2026-12-27. https://mimirwiki.com/ar/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/ar/wiki/proxmox-ve](https://mimirwiki.com/ar/wiki/proxmox-ve)
