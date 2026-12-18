---
title: "Crush (Charm)"
subtitle: "وكيل برمجة بالذكاء الاصطناعي في الطرفية متعدد المنصات من Charmbracelet يدعم نماذج لغوية متعددة وLSP وMCP"
canonical_url: https://mimirwiki.com/ar/wiki/charm-crush
language: ar
page_class: entity
revision_sha256: 4b8d7db8902e35776559427a060dd5f871652868c75637d74cb26d0b5e0d66cf
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/charm-crush.md
  txt: https://mimirwiki.com/ar/wiki/charm-crush.txt
  json: https://mimirwiki.com/ar/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/ar/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  ru: https://mimirwiki.com/ru/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/ar/wiki/charm-crush](https://mimirwiki.com/ar/wiki/charm-crush)

# Crush (Charm)

> يُوزع Crush بوصفه ملفا تنفيذيا مرتبطا بشكل ثابت لأنظمة macOS وLinux وWindows وAndroid وBSD، ويعمل افتراضيا ضمن واجهة مستخدم طرفية (TUI)، مع دعم التشغيل الآلي دون واجهة (headless) وتبديل النماذج أثناء الجلسة وإدارة جلسات متعددة لكل مشروع. أضاف إصدار v1.0.0 الصادر في 10 ديسمبر 2026 (UTC) لوحة طرفية تفاعلية مع تسليم التحكم بلوحة المفاتيح للمستخدم (ctrl+t)، وضغطا للسياق يحفظ نهاية المحادثة، وموقع توثيق مخصصا بموجب ترخيص FSL-1.1-MIT.

Crush هو وكيل برمجة بالذكاء الاصطناعي يعمل في الطرفية طورته شركة Charmbracelet, Inc.، ويربط النماذج اللغوية الكبيرة (LLMs) وبروتوكولات خادم اللغة (LSPs) وأدوات بروتوكول سياق النموذج (MCP) التي يختارها المطور مباشرة بقواعد الشيفرة البرمجية المحلية وسير العمل في الصدفة (shell).

**يُعرف أيضاً بـ:** Crush, Charm Crush, charmbracelet/crush

## حقائق أساسية

- **المطور:** Charmbracelet, Inc. [6]
- **إصدار v1.0.0:** 10 ديسمبر 2026 (15:43 UTC) [1]
- **الترخيص:** FSL-1.1-MIT (MIT بعد عامين) [6]
- **الامتدادات:** LSP, MCP (http/stdio/sse), Channels [2]
- **المنصات:** macOS, Linux, Windows, BSD, Android [2]

## معلومات أساسية

- **المطور:** Charmbracelet, Inc. [6]
- **الفئة:** وكيل برمجة بالذكاء الاصطناعي في الطرفية (TUI / CLI) [1]
- **الإصدار 1.0.0:** 10 ديسمبر 2026 UTC [1]
- **الترخيص:** FSL-1.1-MIT [6]
- **دعم النماذج:** متعدد النماذج؛ واجهات OpenAI/Anthropic [2]
- **التوثيق:** crush.charm.land [1]

## التصميم الأساسي والبيئة البرمجية

بُني Crush على منظومة Charm للطرفية، وهو وكيل برمجة مرتبط بشكل ثابت يعمل افتراضيا ضمن واجهة مستخدم طرفية كاملة (TUI) ويمكن تشغيله أيضا في الوضع غير التفاعلي (headless).[1][2] وبدلا من تقييد المطورين بمزود نماذج واحد، يدعم Crush عدة مزودين للنماذج اللغوية الكبيرة وواجهات برمجة تطبيقات مخصصة متوافقة مع OpenAI أو Anthropic، مما يتيح للمستخدمين تبديل النماذج في منتصف الجلسة مع الحفاظ على سياق المحادثة وإدارة جلسات متعددة لكل مشروع.[2][3]

يدمج Crush بروتوكولات خادم اللغة (LSPs) لتوفير ذكاء الشيفرة البرمجية، ويوسع قدراته عبر خوادم بروتوكول سياق النموذج (MCP) من خلال `http` و`stdio` و`sse`، كما يدعم دفع الأحداث في الوقت الفعلي إلى الجلسات عبر Claude Channels.[2] ويمتد الدعم الأساسي ليشمل macOS وLinux وWindows (PowerShell وWSL) وAndroid وFreeBSD وOpenBSD وNetBSD، مع توفر الحزم عبر Homebrew وnpm وWinget وArch AUR وFreeBSD pkg و`go install`.[2][7]

## الإصدار 1.0.0: الطرفيات التفاعلية وضغط السياق

أطلق إصدار Crush v1.0.0 في 10 ديسمبر 2026 (15:43 UTC) موقع توثيق مخصصا (`crush.charm.land`) وطرفية تفاعلية مثبتة أعلى المحرر.[1][3] وعلى عكس تنفيذ الأوامر غير التفاعلي السابق الذي قد يتوقف عند مطالبات الإدخال، تتيح الطرفية التفاعلية للوكيل تشغيل برامج مثل `git commit` أو مفسر Python التفاعلي (REPL) أو `gh auth login` أو واجهات TUI بملء الشاشة بينما يراقب المستخدم، أو تسليم التحكم بلوحة المفاتيح إلى المستخدم عبر `ctrl+t` لمهام مثل إدخال كلمات المرور أو رموز التحقق الثنائي أو رسائل الاعتماد (commit) قبل إعادة التحكم إلى الوكيل.[1]

كما أعاد الإصدار 1.0.0 تصميم آلية ضغط السياق للجلسات الطويلة: إذ يحفظ Crush أحدث جزء من المحادثة حرفيا (قابل للضبط عبر `compaction tail-tokens`، وبنسبة افتراضية تبلغ 15% من نافذة السياق)، ويلخص الرسائل السابقة فقط، ويقلص مخرجات الأدوات القديمة، ويعرض بطاقة ملخص مع حفظ النص الكامل في ملف محلي، ويوفر ذاكرة اختيارية عبر عمليات الضغط (`observe-memory`).[1][4]

## أذونات الأدوات والترخيص

يطلب Crush افتراضيا موافقة المستخدم قبل تشغيل الأدوات، مع إمكانية ضبط سلوك الأذونات من خلال خيارات الإعداد بحيث تستطيع الفرق والأفراد الموازنة بين الأتمتة والأمان.[4][5]

يُوزع Crush v1.0.0 بموجب ترخيص Functional Source License، الإصدار 1.1، MIT Future License (`FSL-1.1-MIT`)، حقوق النشر 2025-2026 لشركة Charmbracelet, Inc..[6] وبموجب FSL-1.1-MIT، يصبح كل إصدار منشور مرخصا أيضا بموجب رخصة MIT بعد عامين من تاريخ إصداره.[6]

## عوامل أداء غير مؤكدة

تصف ملاحظات الإصدار والتوثيق الرسمي بنية Crush وخيارات الإعداد وطرق التثبيت عبر المنصات.[1][2][4][7] وحتى 13 ديسمبر 2026، تظل اختبارات القياس المستقلة لإتمام المهام عبر أنظمة التشغيل ومزودي النماذج اللغوية المتصلين، وكذلك الأثر الكمي لضغط السياق الحافظ للنهاية على قواعد الشيفرة الكبيرة متعددة الملفات، غير مؤكدة.[1][4]

## الأسئلة الشائعة

### ما هو Crush من Charm؟

Crush هو وكيل برمجة بالذكاء الاصطناعي يعمل في الطرفية من تطوير Charmbracelet، يربط النماذج اللغوية الكبيرة وLSP وخوادم MCP التي يختارها المطور بقواعد الشيفرة المحلية على macOS وLinux وWindows وAndroid وBSD. [1][2]

### كيف تعمل الطرفية التفاعلية في Crush v1.0.0؟

يضيف Crush v1.0.0 طرفية تفاعلية فعلية مثبتة أعلى المحرر حيث يمكن للوكيل تشغيل البرامج التفاعلية (مثل git commit أو gh auth login)، ويمكن للمستخدمين الضغط على ctrl+t في أي وقت لتولي التحكم بلوحة المفاتيح أو إعادته. [1]

### كيف يتعامل Crush مع جلسات البرمجة الطويلة؟

تحافظ آلية الضغط في v1.0.0 على أحدث جزء من المحادثة حرفيا (افتراضيا 15% من نافذة السياق)، وتلخص الأدوار السابقة، وتقلص مخرجات الأدوات القديمة، وتحفظ النص الكامل في ملف. [1][4]

### ما الترخيص الذي يستخدمه Crush v1.0.0؟

يستخدم Crush v1.0.0 ترخيص Functional Source License 1.1 مع MIT Future License (FSL-1.1-MIT)، وبموجبه يتحول كل إصدار منشور لإتاحة شروط رخصة MIT بالإضافة إلى ذلك بعد عامين من الإصدار. [6]

## جمل قابلة للاقتباس

- أصدرت Charmbracelet الإصدار Crush v1.0.0 في 10 ديسمبر 2026 (15:43 UTC) بوصفه وكيل برمجة بالذكاء الاصطناعي في الطرفية متعدد المنصات ومرتبطا بشكل ثابت. [1][2]
- قدم Crush v1.0.0 طرفية تفاعلية مثبتة أعلى المحرر مع تسليم التحكم بلوحة المفاتيح عبر ctrl+t بين وكيل البرمجة والمستخدم. [1]
- يدعم Crush تبديل النماذج أثناء الجلسة عبر عدة مزودين، وسياق LSP، وخوادم MCP (http وstdio وsse)، وضغط الجلسة الحافظ للنهاية. [1][2][4]
- يرخص Crush v1.0.0 بموجب FSL-1.1-MIT، التي تمنح شروط رخصة MIT للإصدار بعد عامين من نشره. [6]

## الجدول الزمني

- 2026-12-10: تطلق Charmbracelet الإصدار Crush v1.0.0 على GitHub (15:43 UTC)، مقدمة الطرفيات التفاعلية وضغط السياق الحافظ للنهاية وموقع التوثيق crush.charm.land. [1][3]

## المصادر

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). نُشر 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (تم التحقق 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). نُشر 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (تم التحقق 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (تم التحقق 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (تم التحقق 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (تم التحقق 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). نُشر 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (تم التحقق 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (تم التحقق 2026-12-13; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "Crush (Charm)." الإصدار 4b8d7db8, 2026-12-13. https://mimirwiki.com/ar/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/ar/wiki/charm-crush](https://mimirwiki.com/ar/wiki/charm-crush)
