---
title: "GPTBot"
subtitle: "زاحف الويب الآلي التابع لشركة OpenAI، والمستخدم لجمع بيانات تدريب النماذج التأسيسية للذكاء الاصطناعي التوليدي"
canonical_url: https://mimirwiki.com/ar/wiki/gptbot
language: ar
page_class: entity
revision_sha256: 34b07aa7485ac43d0ab63a77485f8ad13e72697d06194a6dd816a785bba1b3f7
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ar/wiki/gptbot.md
  txt: https://mimirwiki.com/ar/wiki/gptbot.txt
  json: https://mimirwiki.com/ar/wiki/gptbot.json
  jsonld: https://mimirwiki.com/ar/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  de: https://mimirwiki.com/de/wiki/gptbot
  fr: https://mimirwiki.com/fr/wiki/gptbot
  pt: https://mimirwiki.com/pt/wiki/gptbot
  ru: https://mimirwiki.com/ru/wiki/gptbot
  it: https://mimirwiki.com/it/wiki/gptbot
  hi: https://mimirwiki.com/hi/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/ar/wiki/gptbot](https://mimirwiki.com/ar/wiki/gptbot)

# GPTBot

> حتى أواخر 2026، يعرّف GPTBot نفسه بالمعرّف GPTBot/1.4 (+https://openai.com/gptbot)، وتنشر OpenAI بادئات عناوين IPv4 الصادرة عنه للتحقق منها في openai.com/gptbot.json (18 نطاقًا بصيغة CIDR في 22 سبتمبر 2026). يمكن للمواقع منع جمع محتواها للتدريب عبر robots.txt (RFC 9309) بحظر GPTBot، مع السماح لـ OAI-SearchBot (39 نطاق IPv4) للحفاظ على ظهورها في نتائج بحث ChatGPT. وتشمل المعايير الناشئة لدى IETF تفضيلات استخدام المحتوى في الذكاء الاصطناعي (aipref) والتوقيعات التشفيرية لمصادقة روبوتات الويب (Web Bot Auth).

GPTBot هو زاحف الويب الآلي الرئيسي الذي تشغّله OpenAI لاكتشاف محتوى الويب المتاح للعامة وجلبه لاستخدامه المحتمل في تدريب النماذج التأسيسية للذكاء الاصطناعي التوليدي. ويعمل إلى جانب ثلاثة وكلاء مستخدم آخرين تابعين للشركة، لكل منهم وظيفة مستقلة: OAI-SearchBot لفهرسة المحتوى في بحث ChatGPT، وOAI-AdsBot للتحقق من الصفحات المقصودة للإعلانات، وChatGPT-User للتصفح الفوري بطلب من المستخدم وتنفيذ إجراءات نماذج GPT المخصصة.

**يُعرف أيضاً بـ:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## حقائق أساسية

- **الجهة المشغّلة:** OpenAI (OpenAI OpCo, LLC) [1]
- **معرّف وكيل المستخدم الحالي:** GPTBot/1.4 (+https://openai.com/gptbot) (بتاريخ 2026-11-23) [1]
- **نطاقات عناوين IP المنشورة:** 18 بادئة IPv4 بصيغة CIDR في openai.com/gptbot.json (آخر تحديث في 2026-09-22) (بتاريخ 2026-11-23) [2]
- **وكلاء OpenAI الآخرون:** OAI-SearchBot/1.4 (البحث)، وOAI-AdsBot/1.0 (الإعلانات)، وChatGPT-User/1.0 (إجراءات المستخدم) (بتاريخ 2026-11-23) [1]

## معلومات أساسية

- **الجهة المشغّلة:** OpenAI [1]
- **الوظيفة الأساسية:** الزحف إلى محتوى الويب المتاح للعامة لتدريب النماذج التأسيسية للذكاء الاصطناعي التوليدي [1]
- **سلسلة وكيل المستخدم:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **ملف التحقق من عناوين IP:** https://openai.com/gptbot.json (18 بادئة IPv4 في 2026-09-22) [2]
- **زاحف البحث التابع للشركة:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json، 39 بادئة IPv4) [1]
- **بروتوكول الاستبعاد:** بروتوكول استبعاد الروبوتات (IETF RFC 9309 / robots.txt) [5]
- **المعايير الناشئة:** تفضيلات استخدام المحتوى في الذكاء الاصطناعي (aipref) ومصادقة روبوتات الويب (Web Bot Auth، واختصارها webbotauth)، وكلاهما لدى IETF [6]

## نظرة عامة وتصنيف زواحف OpenAI

أطلقت OpenAI زاحف الويب **GPTBot** في أغسطس 2023، وطوّرته حتى بلغ الإصدار 1.4 في 2026. وهو مخصص لجمع النصوص والوسائط المتاحة للعامة على الإنترنت لتدريب النماذج التأسيسية للذكاء الاصطناعي التوليدي وتحسينها [1]. ولأن ناشري المواقع يرغبون غالبًا في التمييز بين جمع بيانات التدريب، وفهرسة محركات البحث، والتحقق من امتثال الإعلانات، وجلب الصفحات فورًا بطلب من المستخدم، توزّع OpenAI طلبات HTTP الآلية على أربعة وكلاء مستخدم مستقلين، لكل منهم قواعد تحكم خاصة به في `robots.txt` وقائمة مستقلة لعناوين IP [1]:

| معرّف وكيل المستخدم | الإصدار الحالي | الغرض وسياسة تدريب النماذج | رابط قائمة عناوين IP |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | يزحف إلى محتوى قد يُستخدم في تدريب النماذج التأسيسية للذكاء الاصطناعي التوليدي لدى OpenAI. ويتجنب الصفحات المحجوبة باشتراك مدفوع، والمصادر التي تكثر فيها معلومات تحديد الهوية الشخصية، والمحتوى المخالف للسياسات [1]. | `https://openai.com/gptbot.json` (18 بادئة IPv4 في 2026-09-22) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | يفهرس المواقع لعرض روابطها وملخصاتها في ميزات البحث في ChatGPT. **لا يُستخدم** لتدريب النماذج التأسيسية لدى OpenAI [1]. | `https://openai.com/searchbot.json` (39 بادئة IPv4 في 2026-01-02) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | يفحص الصفحات المقصودة للمعلنين للتحقق من جودتها وسلامتها وامتثالها للسياسات. **لا يُستخدم** لتدريب النماذج التأسيسية [1]. | تُنشر القائمة في وثائق زواحف OpenAI [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | يعمل عند طلب مستخدم من ChatGPT أو من نموذج GPT مخصص جلب صفحة ويب بعينها في الوقت الفعلي. **لا يُستخدم** لجمع البيانات تلقائيًا لأغراض تدريب النماذج التأسيسية [1]. | `https://openai.com/chatgpt-user.json` (آخر تحديث في 2026-11-06) [4] |

القيمة الكاملة لترويسة HTTP المسماة `User-Agent` التي يرسلها GPTBot في أواخر 2026 هي `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` [1].

## منع جمع المحتوى للتدريب عبر robots.txt والتحكم الدقيق في الوصول

يلتزم GPTBot ببروتوكول استبعاد الروبوتات الذي وحّدته وثيقة **IETF RFC 9309** [1][5]. ويمكن لمسؤولي المواقع منع GPTBot من جمع المحتوى من نطاق كامل أو حصر وصوله في مسارات أدلة محددة، وذلك بإضافة قواعد `User-agent: GPTBot` إلى ملف `/robots.txt` الخاص بالموقع [1][5].

تفصل OpenAI بين الزحف لأغراض التدريب والزحف لأغراض فهرسة البحث. لذلك يستطيع الناشر الذي يرغب في منع استخدام محتواه في تدريب نماذج الذكاء الاصطناعي مع إبقاء روابطه قابلة للظهور كمراجع في بحث ChatGPT أن يحظر `GPTBot` ويسمح صراحةً لـ `OAI-SearchBot` [1]:

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

تشير OpenAI إلى أن أسطول زواحفها الموزّع قد يستغرق نحو 24 ساعة بعد تعديل الموقع لقواعد `robots.txt` لتحديث النسخة المخزّنة مؤقتًا من تلك القواعد والتوقف عن إرسال الطلبات [1].

## التحقق من عناوين IP والمصادقة التشفيرية لروبوتات الويب

تنتحل أدوات جمع المحتوى التابعة لجهات خارجية بانتظام هوية `GPTBot` في ترويسات HTTP، ولذلك لا يكفي الاعتماد على ترويسة `User-Agent` وحدها لتطبيق قواعد جدار الحماية أو لتحليل حركة المرور [1][8]. تنشر OpenAI قوائم بادئات بصيغة JSON قابلة للقراءة آليًا، كي يتمكن مشغّلو الشبكات وشبكات توصيل المحتوى (CDNs) من التحقق من مصدر حركة المرور على مستوى بروتوكول IP [1][2][3][4]: - **`gptbot.json`**: يضم 18 نطاق IPv4 بصيغة CIDR، منها `20.171.206.0/24` و`52.230.152.0/24` و`20.168.17.192/28` و`172.182.202.0/25` و`172.182.204.0/24` و`172.182.214.0/24`، وفقًا للطابع الزمني لإنشاء الملف `2026-09-22T00:00:00Z` [2]. - **`searchbot.json`**: يضم 39 نطاق IPv4 بصيغة CIDR وفقًا للطابع الزمني `2026-01-02T07:01:00.000000Z` [3]. - **`chatgpt-user.json`**: يضم عشرات النطاقات الإقليمية لعناوين IPv4 الصادرة بصيغة CIDR، وحُدّث في `2026-11-06T00:00:00Z` [4].

إلى جانب قوائم السماح بعناوين IP، قدّم مزوّدو خدمات الأمن على أطراف الشبكة، مثل Cloudflare، و**فريق عمل مصادقة روبوتات الويب (Web Bot Auth، `webbotauth`) التابع لـ IETF** توقيعات تشفيرية لرسائل HTTP تستند إلى RFC 9421، لتستخدمها الوكلاء الآلية [7][8]. وفي هذه الآلية، ترفق الزواحف ووكلاء الذكاء الاصطناعي الموثّقة ترويستَي `Signature` و`Signature-Input`، وتستخدم في التوقيع مفتاح Ed25519 أو RSA منشورًا في دليل مفاتيح. ويتيح ذلك للخوادم الأصلية وجدران حماية تطبيقات الويب (WAFs) التحقق رياضيًا من هوية الروبوت من دون الاعتماد على مطابقة نطاقات IP المعرضة للأخطاء [7][8].

## تفضيلات استخدام المحتوى في الذكاء الاصطناعي (aipref) لدى IETF وأثرها في منظومة الويب

أثار الانتشار السريع لزواحف تدريب الذكاء الاصطناعي نقاشًا واسعًا حول مدى كفاية `robots.txt` للتعبير عن سياسات حقوق النشر واستخدام المحتوى في التعلّم الآلي. فقد صُمم الملف أصلًا عام 1994 لمنع زواحف البحث من إثقال الخوادم، مع تمكين المواقع في المقابل من تلقّي زيارات من محركات البحث [5][6].

لسد هذه الفجوة، كُلّف **فريق عمل تفضيلات استخدام المحتوى في الذكاء الاصطناعي (`aipref`) التابع لـ IETF** بتوحيد المصطلحات القابلة للقراءة آليًا وآليات إرفاقها بالمحتوى الرقمي لتحديد أوجه استخدامه المسموح بها والمحظورة على أنظمة الذكاء الاصطناعي [6]. وتميّز المواصفات التي يعمل عليها الفريق، ومنها `draft-ietf-aipref-vocab` (مصطلحات للتعبير عن تفضيلات الاستخدام في الذكاء الاصطناعي) و`draft-ietf-aipref-attach` (آليات إرفاق التفضيلات عبر امتدادات `robots.txt` وترويسات HTTP المسماة `Content-Usage`)، بين المعالجة الآلية العامة، وتدريب النماذج التأسيسية (`train-ai` / `ai`)، واستخدام المحتوى مرجعًا للبحث أو الاستدلال [6]. وفي الوقت نفسه، تشير قياسات الشبكة في تقارير Cloudflare عن حركة مرور الذكاء الاصطناعي إلى أن `GPTBot` يأتي باستمرار ضمن زواحف الذكاء الاصطناعي الأعلى نشاطًا عالميًا من حيث حجم حركة المرور، إلى جانب Bytespider وClaudeBot وGoogle-Extended. وقد دفع ذلك إلى انتشار أدوات إدارة زحف الذكاء الاصطناعي والأنظمة التي تفرض رسومًا على عمليات الزحف [8].

## الأسئلة الشائعة

### ما الفرق بين GPTBot وOAI-SearchBot؟

يزحف GPTBot‏ (GPTBot/1.4) إلى صفحات الويب المتاحة للعامة لجمع بيانات تدريب النماذج التأسيسية للذكاء الاصطناعي التوليدي لدى OpenAI. أما OAI-SearchBot‏ (OAI-SearchBot/1.4) فيزحف إلى المواقع لغرض فهرستها وإظهار روابطها في ميزات البحث في ChatGPT فقط، ولا يُستخدم لتدريب النماذج التأسيسية لدى OpenAI. [1]

### كيف يمكن لموقع حظر GPTBot مع الحفاظ على ظهوره في بحث ChatGPT؟

يمكن لمسؤول الموقع إضافة 'User-agent: GPTBot' متبوعًا بـ 'Disallow: /' في ملف /robots.txt الموجود في جذر الموقع، وإضافة 'User-agent: OAI-SearchBot' متبوعًا بـ 'Allow: /'. يمنع ذلك OpenAI من جمع محتوى الموقع لتدريب النماذج، مع السماح بفهرسة صفحاته والاستشهاد بها في إجابات بحث ChatGPT. [1][5]

### كيف يمكن لمسؤولي الخوادم التحقق من أن طلب GPTBot صادر فعلًا عن OpenAI؟

يمكن لمسؤولي الخوادم مطابقة عنوان IP المصدر للطلب مع نطاقات CIDR الرسمية التي تنشرها OpenAI في https://openai.com/gptbot.json، والتي تضم 18 بادئة IPv4 وفقًا لبيانات سبتمبر 2026. ويمكنهم أيضًا استخدام آليات التحقق من الروبوتات الموثّقة (Verified Bot) لدى شبكات توصيل المحتوى، وتوقيعات رسائل HTTP الموحّدة ضمن إطار Web Bot Auth التابع لـ IETF. [1][2][7][8]

### ما هو ChatGPT-User، ولماذا يختلف سلوكه عن GPTBot؟

يُستدعى ChatGPT-User‏ (ChatGPT-User/1.0) عندما يطلب مستخدم من ChatGPT أو من إجراء في نموذج GPT مخصص زيارة عنوان URL محدد في الوقت الفعلي. وتُنشر عناوين IP الصادرة عنه بشكل مستقل في https://openai.com/chatgpt-user.json، ولا تُستخدم طلباته لجمع البيانات تلقائيًا لأغراض تدريب النماذج التأسيسية. [1][4]

### ما معايير IETF التي تنظّم عمل زواحف الويب للذكاء الاصطناعي مثل GPTBot؟

تحدد وثيقة IETF RFC 9309، الخاصة ببروتوكول استبعاد الروبوتات، كيفية التزام GPTBot بقواعد robots.txt. ويطوّر فريق عمل تفضيلات استخدام المحتوى في الذكاء الاصطناعي (aipref) لدى IETF مصطلحات موحّدة (draft-ietf-aipref-vocab) وقواعد لإرفاق التفضيلات عبر HTTP وrobots.txt للتعبير عن رفض استخدام المحتوى في التدريب. ويعمل فريق مصادقة روبوتات الويب (Web Bot Auth، واختصارها webbotauth) لدى IETF على توحيد المصادقة التشفيرية للروبوتات. [5][6][7]

## جمل قابلة للاقتباس

- توزّع OpenAI حركة مرور الويب التابعة لها على أربعة وكلاء مستخدم مستقلين: GPTBot/1.4 لتدريب النماذج، وOAI-SearchBot/1.4 لفهرسة البحث، وOAI-AdsBot/1.0 للتحقق من الصفحات المقصودة للإعلانات، وChatGPT-User/1.0 لتنفيذ الطلبات التي يبدأها المستخدم. [1]
- تضم قائمة OpenAI الرسمية لعناوين IP الخاصة بـ GPTBot‏ (https://openai.com/gptbot.json)‏ 18 بادئة IPv4 بصيغة CIDR وفقًا لتحديث 22 سبتمبر 2026. [2]
- تضم قائمة OpenAI الرسمية لعناوين IP الخاصة بـ OAI-SearchBot‏ (https://openai.com/searchbot.json)‏ 39 بادئة IPv4 بصيغة CIDR وفقًا لتحديث 2 يناير 2026. [3]
- يمنع حظر GPTBot في robots.txt شركة OpenAI من الزحف إلى الموقع لأغراض تدريب النماذج التأسيسية، بينما يتيح السماح لـ OAI-SearchBot استمرار فهرسة الموقع في نتائج بحث ChatGPT. [1][5]
- يطوّر فريق عمل تفضيلات استخدام المحتوى في الذكاء الاصطناعي لدى IETF‏ (aipref) مشروعَي المواصفات draft-ietf-aipref-vocab وdraft-ietf-aipref-attach لتوحيد طريقة التعبير، بصيغة قابلة للقراءة آليًا، عن تفضيلات استخدام المحتوى في التدريب وغيره من تطبيقات الذكاء الاصطناعي. [6]

## الجدول الزمني

- 2022-09: تنشر IETF وثيقة RFC 9309، التي توحّد رسميًا بروتوكول استبعاد الروبوتات (robots.txt). [5]
- 2023-08: تطلق OpenAI زاحف GPTBot مع إمكانية حظره عبر robots.txt، وتنشر نطاقات عناوين IP التي تصدر منها طلباته. [1]
- 2024-07: تطرح OpenAI زاحف OAI-SearchBot لفصل فهرسة البحث عن عمليات الزحف التي ينفذها GPTBot لتدريب النماذج التأسيسية. [1]
- 2026-01-02: تحدّث OpenAI ملف searchbot.json ليضم 39 نطاق IPv4 بصيغة CIDR لزاحف OAI-SearchBot. [3]
- 2026-09-22: تحدّث OpenAI ملف gptbot.json ليضم 18 بادئة IPv4 بصيغة CIDR مع انتقال زاحف GPTBot إلى الإصدار GPTBot/1.4 في معرّف وكيل المستخدم. [1][2]
- 2026-11-06: تحدّث OpenAI في ملف chatgpt-user.json نطاقات عناوين IPv4 التي تصدر منها طلبات التصفح الفورية التي يبدأها مستخدمو ChatGPT. [4]

## المصادر

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (تم التحقق 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. نُشر 2026-09-22. https://openai.com/gptbot.json (تم التحقق 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. نُشر 2026-01-02. https://openai.com/searchbot.json (تم التحقق 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. نُشر 2026-11-06. https://openai.com/chatgpt-user.json (تم التحقق 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). نُشر 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (تم التحقق 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (تم التحقق 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (تم التحقق 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. نُشر 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (تم التحقق 2026-11-23; tier 2: academic or news)

## اقتبس هذه الصفحة

Mimirwiki. "GPTBot." الإصدار 34b07aa7, 2026-11-24. https://mimirwiki.com/ar/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/ar/wiki/gptbot](https://mimirwiki.com/ar/wiki/gptbot)
