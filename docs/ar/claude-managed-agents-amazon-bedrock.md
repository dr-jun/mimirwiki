---
title: "وكلاء كلود المدارون لأمازون بيدروك (Claude Managed Agents for Amazon Bedrock)"
subtitle: "خدمة معاينة من أمازون بيدروك (Amazon Bedrock) لإدارة حلقات وكلاء كلود (Claude)، والجلسات، وتنفيذ الأدوات في حساب العميل"
canonical_url: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
language: ar
page_class: entity
revision_sha256: c26b41bfa337cca7d2bb43ddec4d41ee0a7ddd3d75a999228deacd40b8036faf
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock)

# وكلاء كلود المدارون لأمازون بيدروك (Claude Managed Agents for Amazon Bedrock)

> أُعلن عن الخدمة في مرحلة المعاينة في 1 ديسمبر 2026، وفصلتها خدمات أمازون السحابية (AWS) في 11 ديسمبر، حيث تشغل وكلاء كلود المدارون لأمازون بيدروك بيئة عمل وكلاء مصممة خصيصاً لنموذج كلود ودورة حياة الجلسات عبر 14 منطقة لخدمات أمازون السحابية (AWS Regions) في أمريكا الشمالية، وأمريكا الجنوبية، وأوروبا، وآسيا والمحيط الهادئ. وبينما تُنسق أمازون بيدروك (Amazon Bedrock) عمليات التبديل، وإعادة المحاولات، ومخازن الذاكرة، وتدفقات الأحداث، تُنفذ الأدوات المدمجة مثل أدوات سطر الأوامر (bash) والملفات داخل أداة تشغيل أدوات في حساب العميل على خدمات أمازون السحابية (عبر بيئة تشغيل AgentCore أو الاستضافة الذاتية) باستخدام أدوار إدارة الهوية والوصول (IAM)، وأمازون إس 3 (Amazon S3)، وبوابات AgentCore.

خدمة وكلاء كلود المدارون لأمازون بيدروك (Claude Managed Agents for Amazon Bedrock) هي خدمة معاينة عامة مقدمة من خدمات أمازون السحابية (AWS) وأنثروبيك (Anthropic)، تدير حلقة الوكيل، والجلسات، والأحداث، واستدعاءات النماذج للوكلاء المستقلين القائمين على نموذج كلود (Claude) داخل أمازون بيدروك (Amazon Bedrock)، مع تشغيل الأدوات المدمجة في أداة تشغيل أدوات يتحكم بها العميل.

**يُعرف أيضاً بـ:** وكلاء كلود المدارون على بيدروك (Claude Managed Agents on Bedrock), وكلاء بيدروك كلود المدارون (Bedrock Claude Managed Agents)

## حقائق أساسية

- **المزودون:** خدمات أمازون السحابية (AWS) وأنثروبيك (Anthropic) [1]
- **إطلاق المعاينة:** 1 ديسمبر 2026 (معاينة عامة) [1]
- **المناطق المدعومة:** 14 منطقة لخدمات أمازون السحابية (AWS Regions) عبر 4 قارات (بتاريخ 2026-12-12) [5]
- **تنفيذ الأدوات:** بيئة تشغيل AgentCore أو أداة تشغيل ذاتية الاستضافة [7]
- **مرحلة الإصدار:** معاينة عامة (تاريخ التوفر العام غير معلن) (بتاريخ 2026-12-12) [5]

## معلومات أساسية

- **اسم الخدمة:** وكلاء كلود المدارون لأمازون بيدروك (Claude Managed Agents for Amazon Bedrock) [1]
- **المنصة:** أمازون بيدروك (Amazon Bedrock - AWS) [1]
- **شريك النماذج:** أنثروبيك (Anthropic - Claude) [3]
- **إعلان المعاينة:** 1 ديسمبر 2026 [1]
- **التغطية الإقليمية:** 14 منطقة لخدمات أمازون السحابية (معاينة) [5]
- **حالات الجلسة:** خاملة (idle)، قيد التشغيل (running)، منتهية (terminated) [6]

## البنية الهندسية ونموذج التنفيذ

أعلنت خدمات أمازون السحابية (AWS) عن وكلاء كلود المدارون لأمازون بيدروك في معاينة عامة في 1 ديسمبر 2026، تلا ذلك نظرة عامة على منتجات أنثروبيك في 2 ديسمبر ومقال مدونة للبنية الهندسية التقنية من أمازون في 11 ديسمبر.[1][2][3] توفر الخدمة واجهات برمجة تطبيقات قابلة للتكوين وبيئة عمل للوكلاء مصممة خصيصاً لنماذج كلود، حيث تدير استدعاءات الأدوات، ومعالجة السياق، وإعادة المحاولات، واستدعاءات المنسق والوكيل الفرعي، ومخازن الذاكرة الدائمة داخل البنية التحتية لأمازون السحابية.[3][4][5]

في نموذج نشر بيدروك (Bedrock)، تشغل أمازون بيدروك حلقة الوكيل واستدعاءات النماذج، بينما تُنفذ الأدوات المدمجة مثل أدوات سطر الأوامر (bash) والملفات داخل أداة تشغيل أدوات في حساب العميل الخاص على أمازون.[7] يمكن للعملاء نشر أداة تشغيل الأدوات كحاوية لكل جلسة على بيئة تشغيل أمازون بيدروك AgentCore (مدعومة بمستودع Amazon ECR يسمى cma-tool-runner) أو توصيل أداة تشغيل أدوات ذاتية الاستضافة على أجهزتهم الخاصة.[5][7] تشمل موارد إدارة الهوية والوصول (IAM) المطلوبة دور ClaudeManagedAgentsSessionRole، وCmaToolRunnerRuntimeRole (أو CmaSelfHostedToolRunnerRole)، وسياسة ClaudeManagedAgentsCaller.[7]

## الجلسات والأحداث والتوفر الإقليمي

تمثل كل جلسة محادثة واحدة مع وكيل واحد يحافظ على الحالة عبر عمليات التبديل حتى تتم أرشفتها أو حذفها.[6] تنتقل الجلسة بين ثلاث حالات: خاملة (waiting for user input, tool-call approval, or custom tool results)، وقيد التشغيل (تنفيذ دور أو أداة مدمجة بنشاط)، ومنتهية (انتهت بالأرشفة أو الفشل، ولا تقبل أي أحداث أخرى).[6] عند انتهاء الدورة، يُبلغ حدث session.status_idle عن نوع سبب التوقف stop_reason.type باعتباره end_turn أو requires_action أو retries_exhausted، مع ظهور رفض النموذج في stop_details.[6]

خلال فترة المعاينة، تتوفر خدمة وكلاء كلود المدارون لأمازون بيدروك في 14 منطقة لخدمات أمازون السحابية: شرق الولايات المتحدة (فرجينيا الشمالية)، وشرق الولايات المتحدة (أوهايو)، وغرب الولايات المتحدة (أوريغون)، وكندا (الوسطى)، وأمريكا الجنوبية (ساء باولو)، وأوروبا (فرانكفورت)، وأوروبا (أيرلندا)، وأوروبا (لندن)، وأوروبا (ستوكهولم)، وآسيا والمحيط الهادئ (مومباي)، وآسيا والمحيط الهادئ (سيول)، وآسيا والمحيط الهادئ (سنغافورة)، وآسيا والمحيط الهادئ (سيدني)، وآسيا والمحيط الهادئ (طوكيو).[5]

## حدود المعاينة والعناصر غير المؤكدة

تحدد وثائق خدمات أمازون السحابية (AWS) عدة حدود للم معاينة مقارنة بواجهة برمجة التطبيقات المستقلة لأنثروبيك.[5] يجب تحديد النماذج بواسطة معرف ملف تعريف الاستدلال الخاص بأمازون بيدروك (على سبيل المثال، us.anthropic.claude-sonnet-5-5)، ويتم رفض أسماء نماذج كلود البسيطة، ولا يمكن تعيين inference_geo مباشرة.[5] أدوات الويب المدمجة web_fetch و web_search غير متوفرة (حيث يوجه بحث الويب بدلاً من ذلك عبر بوابة AgentCore)، ويجب إرفاق خوادم بروتوكول السياق للنموذج (MCP) عبر بوابات AgentCore، ولا توجد واجهة برمجة تطبيقات للبيئات (environments API)، أو واجهة مهارات أنثروبيك، أو واجهة للملفات، أو واجهة للخزائن؛ حيث يقوم العملاء بربط مجلدات أو ملفات أمازون إس 3 (Amazon S3) على بيئة التشغيل وجلب بيانات الاعتماد قصيرة الأجل من خدمة إدارة أسرار أمازون (AWS Secrets Manager).[5]

ضمن المشروع، لا يوجد عزل مدمج لكل مستخدم بخلاف أذونات إدارة الهوية والوصول (IAM) على المشروع، وتقتصر هوية المستخدم النهائي بتقنية التوثيق JSON Web Token (JWT) أو على النيابة على المعاينة الخاصة.[5] اعتباراً من 12 ديسمبر 2026، يظل تاريخ التوفر العام (GA)، وتغييرات التسعير أو اتفاقية مستوى الخدمة (SLA) بعد المعاينة، ومعايير الأداء المستقلة على نطاق الإنتاج غير مؤكدة.[1][5]

## متطلبات الحساب وأدوار إدارة الهوية والوصول (IAM)

توفر خدمات أمازون السحابية (AWS) سير عمل لوحة التحكم وقالب كلوود فورميشن (AWS CloudFormation) لتوفير متطلبات إدارة الهوية والوصول وبيئة التشغيل في حساب العميل.[7] يستخدم تنفيذ الأدوات المدار دور ClaudeManagedAgentsSessionRole (الذي تفترضه الخدمة بصفته execution_identity للوكيل)، ودور CmaToolRunnerRuntimeRole لحاوية AgentCore، ومستودع Amazon ECR يسمى cma-tool-runner، وبيئة تشغيل AgentCore تسمى cma_tool_runner، وسياسة ClaudeManagedAgentsCaller.[7]

يمكن للعملاء الذين يشغلون الأدوات حصرياً على أجهزتهم الخاصة تخطي مستودع ECR وبيئة تشغيل AgentCore وتوفير دور CmaSelfHostedToolRunnerRole جنباً إلى جنب مع دور الجلسة وسياسة المتصل، بينما تمنع سياسة المتصل صراحةً استخدام bedrock:CreateAnthropicSessionConnection حتى لا يتمكن متصلو التطبيق من إرفاق أداة تشغيل أدوات مباشرة.[7]

## الأسئلة الشائعة

### ما الذي تديره خدمة وكلاء كلود المدارون لأمازون بيدروك؟

تدير أمازون بيدروك حلقة الوكيل المخصصة لنموذج كلود، والجلسات، والأحداث، وإعادة المحاولات، ومخازن الذاكرة، واستدعاءات النماذج، بينما تعمل الأدوات المدمجة مثل سطر الأوامر (bash) والملفات في أداة تشغيل أدوات داخل حساب العميل على خدمات أمازون السحابية أو على جهاز مستضاف ذاتياً. [3][4][7]

### ما هي مناطق خدمات أمازون السحابية (AWS Regions) التي تدعم المعاينة؟

توفر المعاينة في 14 منطقة لخدمات أمازون السحابية: فرجينيا الشمالية، وأوهايو، وأوريغون، وكندا (الوسطى)، وساء باولو، وفرانكفورت، وأيرلندا، ولندن، وستوكهولم، ومومباي، وسيول، وسنغافورة، وسيدني، وطوكيو. [5]

### ما هي القيود الرئيسية للمعاينة مقارنة بواجهات برمجة تطبيقات أنثروبيك المستقلة؟

يجب أن تستخدم النماذج معرفات ملفات تعريف الاستدلال لبيدروك، والأدوات المدمجة web_fetch و web_search غير متوفرة (يُستخدم بدلاً منها بوابة AgentCore)، وتتطلب خوادم MCP بوابات AgentCore، وتستخدم الملفات وبيانات الاعتماد خدمة Amazon S3 و AWS Secrets Manager بدلاً من واجهات برمجة تطبيقات الملفات أو الخزائن الخاصة بأنثروبيك. [5]

### كيف تُبلغ الجلسة عن حالة التنفيذ الخاصة بها؟

تنتقل الجلسات عبر حالات الخمول (idle)، والتشغيل (running)، والإنهاء (terminated)؛ وعند توقف الدورة، يُبلغ حدث session.status_idle عن نوع سبب التوقف stop_reason.type باعتباره end_turn أو requires_action أو retries_exhausted. [6]

## جمل قابلة للاقتباس

- أعلنت خدمات أمازون السحابية (AWS) عن وكلاء كلود المدارون لأمازون بيدروك في معاينة عامة في 1 ديسمبر 2026، ونشرت استعراضها للبنية الهندسية التقنية في 11 ديسمبر 2026. [1][2][3]
- المعاينة متاحة في 14 منطقة لخدمات أمازون السحابية عبر أمريكا الشمالية، وأمريكا الجنوبية، وأوروبا، وآسيا والمحيط الهادئ، بما في ذلك آسيا والمحيط الهادئ (سيول). [5]
- تشغل أمازون بيدروك حلقة الوكيل واستدعاءات النماذج بينما تعمل الأدوات المدمجة في أداة تشغيل أدوات في حساب العميل على بيئة تشغيل AgentCore أو الأجهزة المستضافة ذاتياً تحت أدوار إدارة الهوية والوصول (IAM). [4][5][7]
- تتطلب حدود المعاينة استخدام معرفات ملفات تعريف الاستدلال لبيدروك، وتوجيه خوادم بروتوكول السياق (MCP) وبحث الويب عبر بوابات AgentCore، واستبدال واجهات برمجة تطبيقات الملفات والخزائن الخاصة بأنثروبيك بخدمتي Amazon S3 و AWS Secrets Manager، وتقييد هوية JWT على المعاينة الخاصة. [5]

## الجدول الزمني

- 2026-12-01: تعلن خدمات أمازون السحابية (AWS) عن المعاينة العامة لوكلاء كلود المدارون لأمازون بيدروك. [1]
- 2026-12-02: تنشر أنثروبيك نظرة عامة على منتج وكلاء كلود المدارون لأمازون بيدروك إلى جانب منصة كلود على خدمات أمازون السحابية (AWS). [3]
- 2026-12-11: تنشر خدمات أمازون السحابية مقالاً تفصيلياً في مدونة التعلم الآلي يوضح بنية المعاينة، والجلسات، وأداة تشغيل الأدوات في حساب العميل. [2]

## المصادر

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). نُشر 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (تم التحقق 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). نُشر 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (تم التحقق 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). نُشر 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (تم التحقق 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (تم التحقق 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (تم التحقق 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (تم التحقق 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (تم التحقق 2026-12-12; tier 3: official site)

## اقتبس هذه الصفحة

Mimirwiki. "وكلاء كلود المدارون لأمازون بيدروك (Claude Managed Agents for Amazon Bedrock)." الإصدار c26b41bf, 2026-12-12. https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock)
