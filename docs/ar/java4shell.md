---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "تجاوز حرج لسعة مخزن مؤقت في الكومة ضمن تنفيذ فك ترميز Base64 المضمّن في المترجم الآني C2 في OpenJDK HotSpot لمعالجات x86-64 الداعمة لـ AVX-512 VBMI"
canonical_url: https://mimirwiki.com/ar/wiki/java4shell
language: ar
page_class: concept
revision_sha256: e5980eaef3235a39927b7f2ce986edd70af6190d407a357f2993ae7327163d3a
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/java4shell.md
  txt: https://mimirwiki.com/ar/wiki/java4shell.txt
  json: https://mimirwiki.com/ar/wiki/java4shell.json
  jsonld: https://mimirwiki.com/ar/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  de: https://mimirwiki.com/de/wiki/java4shell
  fr: https://mimirwiki.com/fr/wiki/java4shell
  pt: https://mimirwiki.com/pt/wiki/java4shell
  ru: https://mimirwiki.com/ru/wiki/java4shell
  it: https://mimirwiki.com/it/wiki/java4shell
  hi: https://mimirwiki.com/hi/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/ar/wiki/java4shell](https://mimirwiki.com/ar/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> أبلغ كوانغ لونغ (Quang Luong) من Calif.io وألبرت يانغ (Albert Yang) شركة أوراكل بالثغرة. حلّلها لونغ بأسلوب «الاختراق الهجين» بمساعدة الذكاء الاصطناعي. حصلت على 9.2 وفق CVSS v4.0 (حرجة) و8.1 وفق CVSS v3.1 (عالية). يؤدي خطأ في حساب الطول أثناء فك ترميز Base64 إلى كتابة بيانات خارج حدود المخزن المؤقت. تتأثر إصدارات OpenJDK وOracle Java SE ‏17 بدءًا من 17.0.6، و21 و25 و27، إضافة إلى Oracle GraalVM ‏8u511b33-perf، على معالجات Intel Ice Lake وAMD Zen 4 وما تلاهما. أُصلحت الثغرة في OpenJDK ‏17.0.21.0.3 و21.0.13.0.3 و25.0.5.0.3 و27.0.1.0.3.

ثغرة Java4Shell (المتتبعة تحت المعرف CVE-2026-114938) هي ثغرة حرجة لتجاوز سعة المخزن المؤقت المستند إلى الكومة في الدالة الجوهرية لمُصرِّف C2 في الوقت المناسب (JIT) الخاص بآلة OpenJDK HotSpot Virtual Machine الافتراضية لـ java.util.Base64.Decoder على معالجات x86-64 الداعمة لمجموعة تعليمات AVX-512 VBMI. كُشف عن هذه الثغرة في 17 نوفمبر 2026 عبر إشعار استثنائي خارج النطاق من OpenJDK Vulnerability Advisory وتحديث أمني حرج من Oracle Critical Security Patch Update، وهي تتيح للمهاجمين عن بُعد غير المصادق عليهم إتلاف كائنات كومة Java المجاورة - مما يؤدي إلى حجب الخدمة (DoS)، أو تجاوز المصادقة، أو تنفيذ التعليمات البرمجية عن بُعد (RCE) قبل المصادقة - وذلك عن طريق إرسال حمولة Base64 مُعدَّة خصيصاً تحتوي على محرف حشو ('=') في موضع خاطئ.

**يُعرف أيضاً بـ:** CVE-2026-114938, Java4Shell, تجاوز سعة مخزن Base64 في الكومة في OpenJDK مع AVX-512, RHSB-2026-018

## حقائق أساسية

- **معرّف CVE ودرجات الخطورة:** CVE-2026-114938 ‏(CVSS v4.0: ‏9.2، حرجة / CVSS v3.1: ‏8.1، عالية) (بتاريخ 2026-11-17) [3]
- **المكوّن المتأثر:** التنفيذ المضمّن لـ Base64.Decoder في المترجم الآني C2 ضمن آلة OpenJDK HotSpot الافتراضية، على x86-64 مع AVX-512 VBMI [1]
- **متطلبات العتاد:** معالجات x86-64 الداعمة لـ AVX-512 VBMI، ومنها Intel Ice Lake وAMD Zen 4 وما تلاهما. معالجات ARM64 غير متأثرة [4]
- **إصدارات OpenJDK التي تتضمن الإصلاح:** 17.0.21.0.3 و21.0.13.0.3 و25.0.5.0.3 و27.0.1.0.3، صدرت في 17 نوفمبر 2026 (بتاريخ 2026-11-17) [1]

## معلومات أساسية

- **معرّف CVE:** CVE-2026-114938 [3]
- **الاسم الشائع:** Java4Shell [4]
- **تاريخ الإفصاح:** 17 نوفمبر 2026 [1]
- **المكتشفان:** كوانغ لونغ (Quang Luong) من Calif.io وألبرت يانغ (Albert Yang)، وفقًا لأوراكل [2]
- **درجة الخطورة وفق CVSS:** CVSS v4.0: ‏9.2 (حرجة) / CVSS v3.1: ‏8.1 (عالية) [3]
- **نوع الخلل:** CWE-122 (تجاوز سعة مخزن مؤقت في الكومة) / انخفاض قيمة عدد صحيح دون الحد الأدنى عند حساب قناع الكتابة في SIMD [3]
- **إصدارات جافا المتأثرة:** OpenJDK وOracle JDK ‏17 بدءًا من 17.0.6، والإصدارات 21 و25 و27، وكذلك Oracle JDK ‏8u511b33-perf [2]
- **التخفيف المؤقت بخيارات JVM:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (أو -XX:UseAVX=2) [5]

## نظرة عامة واكتشاف الثغرة بأسلوب «الاختراق الهجين»

**Java4Shell** (`CVE-2026-114938`) ثغرة حرجة تمس سلامة الذاكرة في روتين فك ترميز Base64 المسرّع عتاديًا في آلة جافا الافتراضية [1][3][4]. ونظرًا إلى أن جافا لغة توفر سلامة الذاكرة وتستعيد الذاكرة غير المستخدمة تلقائيًا، يمرر مطوّرو التطبيقات عادةً قيمًا غير موثوق بها مباشرةً إلى `java.util.Base64.getDecoder().decode()` قبل المصادقة أو التحقق من مطابقة مخطط البيانات. ومن هذه القيم ترويسات HTTP مثل `Authorization: Basic` أو رموز JWT من نوع `Bearer`، وملفات تعريف الارتباط، وتأكيدات SAML، وحقول JSON [4][5]. وعندما يترجم مترجم HotSpot الآني (JIT) من نوع C2 دالة جافا كثيرة الاستدعاء، تستبدل الآلة الافتراضية تنفيذ `Base64.Decoder.decodeBlock` بالشفرة البايتية بتنفيذ مضمّن مكتوب يدويًا بلغة التجميع ومخصّص لمعمارية المعالج المضيف [1][4].

في نشرة التحديث التصحيحي الأمني الحرج (CSPU) لشهر نوفمبر 2026، نسبت أوراكل الإبلاغ عن `CVE-2026-114938` إلى **كوانغ لونغ (Quang Luong) من Calif.io** و**ألبرت يانغ (Albert Yang)**. وجرى التنسيق مع أوراكل وفريق الثغرات الأمنية في OpenJDK للإفصاح العلني عنها في **17 نوفمبر 2026** [1][2][4][7]. وفي الإفصاح التقني لـ Calif.io، أوضح لونغ أنه اكتشف الخلل بمنهج سمّاه **«الاختراق الهجين» (centaur hacking)**، يجمع بين فرضيات يضعها البشر بالهندسة العكسية ووكلاء يعتمدون على نماذج لغوية كبيرة، لتدقيق مولّدات روتينات SIMD بلغة التجميع المكتوبة يدويًا لمعمارية x86-64 في ملف `stubGenerator_x86_64.cpp` ضمن OpenJDK [4].

## الآلية التقنية لخطأ قناع الكتابة في AVX-512 VBMI

يكمن السبب الجذري للثغرة `CVE-2026-114938` في المسار السريع الذي يستخدم **AVX-512 VBMI** (تعليمات معالجة البايتات المتجهية) على x86-64 ضمن تنفيذ `decodeBlock` المضمّن في المترجم الآني C2 في OpenJDK [1][4]. في فك ترميز Base64 القياسي، تنتج كل أربعة بايتات ASCII مرمّزة ثلاثة بايتات بعد فك الترميز، ولذلك ينتج عن مدخل Base64 يملأ سجل AVX-512 (`ZMM`) بسعة 64 بايتًا ما يصل إلى 48 بايتًا من المخرجات [4]. وعند مصادفة محرف خارج أبجدية Base64 أو محرف حشو داخل كتلة SIMD، يُفترض أن ينهي التنفيذ الحلقة المتجهية ويسلّم البايتات المتبقية إلى حلقة جافا التي تعالج العناصر منفردة [4].

قد يؤدي خطأ في حساب الطول المتبقي عند التعامل مع الأعداد الصحيحة الموقّعة وغير الموقّعة إلى توليد قناع كتابة غير صحيح لتعليمة التخزين الأخيرة في SIMD [4]. وقد تتسبب الكتابة الناتجة في تجاوز حدود مصفوفة البايتات الوجهة في كومة جافا [4].

عرضت Calif.io حالتين يمكن فيهما إحداث الخلل بصورة متكررة، بحسب الحد الأدنى الذي يشترطه التنفيذ المضمّن في إصدار JDK المعني [4]: - **OpenJDK ‏21 و25 و27**: قد تتجاوز الكتابة نهاية المصفوفة وتمتد إلى ترويسة كائن جافا التالي مباشرةً في الكومة وحقوله [4]. - **OpenJDK ‏17 (من 17.0.6 إلى 17.0.21)**: يتحقق هذا الإصدار من حد أدنى أكبر لحجم المخزن المؤقت قبل دخول حلقة AVX-512 [4].

حُجبت المدخلات المحددة والتفاصيل التنفيذية اللازمة لإعادة إنتاج الثغرة.

## إصدارات جافا ومعماريات المعالجات المتأثرة والأثر على المؤسسات

يتطلب استغلال `CVE-2026-114938` اجتماع شرطين، هما استخدام إصدار متأثر من آلة جافا الافتراضية ومعالج x86-64 يدعم **AVX-512 VBMI** [1][2][4]:

| الجانب | البيئات المتأثرة | البيئات غير المتأثرة |
| --- | --- | --- |
| **إصدارات جافا وOpenJDK** | OpenJDK وOracle Java SE من **17.0.6 إلى 17.0.21**، ومن **21.0.0 إلى 21.0.13**، ومن **25.0.0 إلى 25.0.5**، ومن **27.0.0 إلى 27.0.1**، وكذلك Oracle GraalVM / JDK ‏**8u511b33-perf** [1][2] | إصدارا OpenJDK ‏8 و11 القياسيان، إذ يفتقران إلى التنفيذ المضمّن لفك ترميز Base64 باستخدام AVX-512 VBMI، وإصدارات OpenJDK من 17.0.1 إلى 17.0.5 [1][4][5] |
| **معماريات المعالجات** | **x86-64 مع AVX-512 VBMI**، وتشمل Intel Ice Lake وTiger Lake وSapphire Rapids وEmerald Rapids وGranite Rapids، وAMD Zen 4 ‏(EPYC Genoa/Bergamo) وZen 5 ‏(EPYC Turin) [4][5] | **ARM64 / AArch64**، ومنها AWS Graviton وApple Silicon وAmpere، ومعالجات x86-64 الأقدم التي تفتقر إلى AVX-512 VBMI، مثل Intel Skylake-SP وAMD Zen 2 وZen 3 [4][5] |

يمكن أن تؤدي الكتابة خارج الحدود إلى إتلاف كائنات مجاورة في مخزن التخصيص المحلي لخيط التنفيذ (TLAB). وقد يشمل الأثر إتلاف رموز أمنية أو إتاحة قراءة البيانات وكتابتها في مواضع يختارها المهاجم داخل عملية آلة جافا الافتراضية [4]. وأثبتت Calif.io ومورّدو البرمجيات المؤسسية أو أكدوا وجود أثر قبل المصادقة في عدد من تطبيقات جافا ومنصاتها الوسيطة الرئيسية، منها **Keycloak** و**Atlassian Jira وConfluence** و**JFrog Artifactory** و**Jenkins** و**PingFederate** [4][7].

## الإصدارات المصحّحة وخيارات التخفيف في JVM وإرشادات CISA

في 17 نوفمبر 2026، أصدر مشروع OpenJDK وأوراكل وRed Hat ‏(`RHSB-2026-018`) وAmazon Corretto وEclipse Temurin وAzul إصدارات طارئة خارج الجدول المعتاد. عطّلت هذه الإصدارات توليد قناع AVX-512 VBMI المعيب أو صحّحت التحقق من الحدود عند توليده [1][2][5]: - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**التخفيف باستخدام خيارات سطر أوامر JVM**. في أنظمة الإنتاج التي يتعذر فيها تحديث JDK فورًا، يمكن للمسؤولين تعطيل التنفيذ المضمّن لفك ترميز Base64 في C2 أو منع تنفيذ تعليمات AVX-512 بإضافة أحد الخيارين التاليين إلى `JAVA_OPTS` وإعادة تشغيل آلة جافا الافتراضية [4][5]: ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` أو تحديد مستوى AVX عند مستوى أدنى من AVX-512: ```text -XX:UseAVX=2 ```

**تنبيه CISA وإجراءات التخفيف عند حدود التطبيق**. في 17 نوفمبر 2026، أصدرت الوكالة الأمريكية للأمن السيبراني وأمن البنية التحتية (CISA)، بمساهمة من المركز الكندي للأمن السيبراني، تنبيهًا حثّ المؤسسات على حصر حزم JDK وبيئات تشغيل جافا، بما فيها المضمّنة في تطبيقات الجهات الخارجية وصور الحاويات والأجهزة، وإعطاء الأولوية لتحديث الأنظمة المتاحة عبر الإنترنت [6]. وعند تعذّر تثبيت التصحيحات فورًا، توصي الوكالة بتدابير تعويضية مؤقتة تشمل تقييد مدخلات Base64 والتحقق منها عند حدود التطبيق، وفرض حدود على حجم المدخلات، وتقييد الوصول من دون مصادقة، مع رصد بيئات التشغيل غير المصرّح بها، والأعطال غير المتوقعة لآلة جافا الافتراضية، وعمليات جافا المشبوهة [6].

## الأسئلة الشائعة

### ما ثغرة Java4Shell ‏(CVE-2026-114938)؟

Java4Shell ‏(CVE-2026-114938) ثغرة حرجة من نوع تجاوز سعة مخزن مؤقت في الكومة، درجتها 9.2 وفق CVSS v4.0 و8.1 وفق CVSS v3.1. تقع في التنفيذ المضمّن لـ java.util.Base64.Decoder في المترجم الآني C2 ضمن OpenJDK HotSpot على x86-64 مع AVX-512 VBMI. أُفصح عنها في 17 نوفمبر 2026، وتتيح لمهاجمين عن بُعد إتلاف كائنات متجاورة في كومة جافا بإرسال سلاسل Base64 مشوّهة. [1][3][4]

### ما إصدارات جافا والمعالجات المتأثرة بالثغرة CVE-2026-114938؟

تتأثر إصدارات OpenJDK وOracle Java SE ‏17 من 17.0.6 إلى 17.0.21، و21 حتى 21.0.13، و25 حتى 25.0.5، و27 حتى 27.0.1، إضافة إلى Oracle JDK ‏8u511b33-perf، عند تشغيلها على معالجات x86-64 التي تدعم AVX-512 VBMI، مثل Intel Ice Lake وAMD Zen 4 وما تلاهما. ولا تتأثر خوادم ARM64 أو إصدارات OpenJDK ‏8 و11 القياسية. [1][2][4][5]

### كيف يؤدي خطأ فك ترميز Base64 إلى تجاوز سعة مخزن مؤقت في كومة جافا؟

عند معالجة بيانات حشو غير متوقعة، قد ينخفض الطول المحسوب دون الحد الأدنى، فينتج قناع كتابة غير صحيح. وقد تؤدي الكتابة الناتجة إلى تجاوز نهاية المصفوفة وإتلاف كائن مجاور في كومة جافا. حُجبت تفاصيل إعادة إنتاج الثغرة. [4]

### ما إصدارات OpenJDK التي تتضمن إصلاح Java4Shell؟

أُصلحت الثغرة في إصدارات OpenJDK ‏17.0.21.0.3 و21.0.13.0.3 و25.0.5.0.3 و27.0.1.0.3، التي صدرت خارج الجدول المعتاد في 17 نوفمبر 2026، وكذلك في التحديث التصحيحي الأمني الحرج المقابل من أوراكل لشهر نوفمبر 2026 وإصدارات Red Hat من OpenJDK. [1][2][5]

### كيف يمكن التخفيف من CVE-2026-114938 باستخدام خيارات JVM من دون تحديث جافا؟

يمكن للمسؤولين تعطيل التنفيذ المضمّن المصاب بإضافة ‎-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics أو ‎-XX:UseAVX=2 إلى خيارات بدء تشغيل JVM، ثم إعادة تشغيل عملية جافا. [4][5]

## جمل قابلة للاقتباس

- أُفصح عن CVE-2026-114938 ‏(Java4Shell) في 17 نوفمبر 2026، بدرجة 9.2 (حرجة) وفق CVSS v4.0 و8.1 (عالية) وفق CVSS v3.1. [1][2][3]
- تنجم CVE-2026-114938 عن انخفاض قيمة عدد صحيح دون الحد الأدنى عند حساب قناع الكتابة في AVX-512 VBMI ضمن تنفيذ Base64.Decoder المضمّن في المترجم الآني C2 في OpenJDK، مما يؤدي إلى كتابة بيانات خارج حدود المخزن المؤقت في الكومة. [4]
- نسبت نشرة التحديث التصحيحي الأمني الحرج لأوراكل في نوفمبر 2026 الإبلاغ عن CVE-2026-114938 إلى كوانغ لونغ (Quang Luong) من Calif.io وألبرت يانغ (Albert Yang). تتأثر بالثغرة إصدارات OpenJDK ‏17 بدءًا من 17.0.6، والإصدارات 21 و25 و27، على معالجات x86-64 التي تدعم AVX-512 VBMI. معالجات ARM64 وإصدارات OpenJDK ‏8 و11 القياسية غير متأثرة. [1][2][4][5][7]
- أصلح OpenJDK الثغرة CVE-2026-114938 في الإصدارات الطارئة 17.0.21.0.3 و21.0.13.0.3 و25.0.5.0.3 و27.0.1.0.3. ويمكن التخفيف منها باستخدام ‎-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics. [1][5]

## الجدول الزمني

- 2023-01: نُقل تنفيذ فك ترميز Base64 باستخدام AVX-512 VBMI، المضمّن في المترجم الآني C2، إلى الإصدار OpenJDK ‏17.0.6، وكان يتضمن خللًا كامنًا في حساب قناع الكتابة. [1][4]
- 2026-11-17: نشر OpenJDK نشرة الثغرات الأمنية المؤرخة في 17 نوفمبر 2026، وأصدرت أوراكل تحديثًا تصحيحيًا أمنيًا حرجًا خارج الجدول المعتاد، وأصدرت CISA تنبيهًا يحثّ على تثبيت تصحيحات CVE-2026-114938 فورًا. وصدرت إصدارات OpenJDK ‏17.0.21.0.3 و21.0.13.0.3 و25.0.5.0.3 و27.0.1.0.3. [1][2][6]
- 2026-11-18: نشر كوانغ لونغ (Quang Luong) من Calif.io التحليل التقني للسبب الجذري للثغرة بعنوان «Java4Shell»، وأصدرت Red Hat النشرة الأمنية RHSB-2026-018. [4][5]

## المصادر

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. نُشر 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (تم التحقق 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. نُشر 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (تم التحقق 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). نُشر 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (تم التحقق 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). نُشر 2026-11-18. https://calif.io/java4shell (تم التحقق 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. نُشر 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (تم التحقق 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). نُشر 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (تم التحقق 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. نُشر 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (تم التحقق 2026-11-23; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Java4Shell (CVE-2026-114938)." الإصدار e5980eae, 2026-11-24. https://mimirwiki.com/ar/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/ar/wiki/java4shell](https://mimirwiki.com/ar/wiki/java4shell)
