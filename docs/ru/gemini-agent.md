---
title: "Агент Gemini"
subtitle: "Корпоративный ИИ-агент Google для многошаговой работы между приложениями и специализированных агентов-коллег"
canonical_url: https://mimirwiki.com/ru/wiki/gemini-agent
language: ru
page_class: entity
revision_sha256: 3be60cf019523aa93449107b50aaa2b7118603f4648c45b27be1cb7aefa08c5d
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/gemini-agent.md
  txt: https://mimirwiki.com/ru/wiki/gemini-agent.txt
  json: https://mimirwiki.com/ru/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/ru/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  es: https://mimirwiki.com/es/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/ru/wiki/gemini-agent](https://mimirwiki.com/ru/wiki/gemini-agent)

# Агент Gemini

> Агент Gemini - рабочий ИИ-агент Google, выполняющий многошаговые задачи в Google Workspace и подключенных корпоративных инструментах с использованием постоянного облачного выполнения и общей памяти. Анонсированный в октябре 2026 года и вышедший на глобальный уровень 9 декабря 2026 года, он оптимизирован для Gemini 4 Neon, поддерживает личные и командные minis и позволяет администраторам подключать модели Anthropic Claude и предварительные версии моделей OpenAI.

Агент Gemini (Gemini agent) - корпоративный агент искусственного интеллекта, разработанный Google и подключаемый к корпоративным данным и инструментам для выполнения многошаговых рабочих процессов в Google Workspace и сторонних приложениях. Представленный 8 октября 2026 года, он начал глобальное расширение 9 декабря 2026 года вместе со специализированными агентами minis и единой консолью администратора.

**Также известно как:** Gemini agent for business, Gemini Minis

## Ключевые факты

- **Разработчик:** Google (Google Cloud и Workspace) [1]
- **Первый анонс:** 2026-10-08 (Gemini at Work) [4]
- **Глобальное расширение:** 2026-12-09 (поэтапное развертывание) (на 2026-12-09) [1]
- **Основная модель:** Оптимизирован для Gemini 4 Neon (на 2026-12-09) [3]
- **Консоль администратора:** gemini.admin.google.com (на 2026-12-09) [2]

## Основные сведения

- **Разработчик:** Google [1]
- **Первый анонс:** 2026-10-08 [4]
- **Начало глобального развертывания:** 2026-12-09 (на 2026-12-09) [1]
- **Специализированные агенты:** Личные minis и командные minis (предварительная версия) (на 2026-12-09) [2]
- **Поддерживаемые модели:** Семейство Gemini 4; Claude 5.5 по выбору; OpenAI в предварительной версии (на 2026-12-09) [3]
- **Стандарт интеграции:** Нативные коннекторы и Model Context Protocol (MCP) [3]
- **Среда выполнения:** Микро-ВМ Agent Compute Engine (изолированные песочницы) [6]
- **Каталоги идентификации:** Google Cloud Identity, Microsoft Entra ID, Okta (на 2026-12-09) [3]
- **Консоль администратора:** gemini.admin.google.com (на 2026-12-09) [2]

## Обзор и история развертывания агента Gemini

Агент Gemini - рабочий ИИ-агент, представленный генеральным директором Google Cloud Томасом Курианом на мероприятии Gemini at Work 8 октября 2026 года для выполнения многошаговой интеллектуальной работы, анализа данных, генерации медиа и программирования на основе высокоуровневых целей.[4] В отличие от одношаговых чат-инструментов, агент Gemini работает в облаке постоянно через веб, мобильные устройства (iOS и Android), CLI и интегрированные приложения, сохраняя сеансовую, семантическую, процедурную и эпизодическую память между устройствами.[3][4]

9 декабря 2026 года генеральный директор Google и Alphabet Сундар Пичаи вместе с Google Cloud и Google Workspace объявили о поэтапном глобальном расширении агента Gemini, представив специализированных агентов minis и единую консоль администратора.[1][2][3] Независимый репортаж The Verge подтвердил поэтапное развертывание интеграций с Workspace, мультимодельных опций и командных minis в предварительной версии.[7] С 9 декабря 2026 года доступ открылся для новых клиентов самообслуживания Google Workspace Business Standard и Business Plus (как внутри приложений Workspace, так и в отдельном веб- и мобильном интерфейсе) и клиентов Business Starter (только в отдельном веб- и мобильном интерфейсе).[2] Действующие клиенты подходящих тарифов Business и Enterprise подключаются поэтапно в последующие недели, тогда как Enterprise Starter, Google Workspace for Education и личные аккаунты Google One исключены из начального этапа; точные даты доступа для отдельных организаций и итоговая региональная доступность не раскрываются.[2]

## Интеграция в Google Workspace и minis

Агент Gemini работает непосредственно внутри приложений Google Workspace, включая Gmail, Google Chat, Docs, Sheets, Slides, Drive и Calendar.[2][3] В AI Inbox почты Gmail пользователи могут одним нажатием делегировать многошаговые задачи, например извлекать графики из Drive для подготовки ответов или сводить переписку с поставщиками в таблицы отслеживания Sheets, при этом механизмы подтверждения с участием человека приостанавливают отправку внешних писем или приглашений в календарь.[2]

Чтобы отделить личный контекст пользователя от общих рабочих процессов команды, Google представила двухагентную модель со специализированными агентами minis.[2][3] Личные minis действуют как приватные расширения агента Gemini отдельного пользователя в рамках его существующих прав и не могут отправлять внешние сообщения без явного одобрения.[2][3] Командные minis выступают агентами-коллегами с выделенной учетной записью Workspace, адресом электронной почты (`name@agents.yourcompany.com`), хранилищем Drive, Calendar и облачным компьютером; по умолчанию они не имеют доступа к личным данным и видят только папки, ветки и пространства Chat, явно предоставленные им.[2][3] В Google Chat и Google Docs коллеги могут использовать `@mention` для командного mini, чтобы сортировать задачи или предлагать правки с отслеживанием изменений в истории версий под его собственной подтвержденной учетной записью.[2] Предварительное развертывание началось с командных minis, а личные minis и многопользовательская совместная работа с командными minis в Chat, Docs и электронной почте запланированы на последующие этапы.[2]

## Выбор моделей и опора на корпоративные данные

Агент Gemini оптимизирован для Gemini 4 Neon и динамически распределяет запросы между Gemini 4 Argon и Gemini 4 Hydrogen в зависимости от сложности задачи и требований к задержке.[3] Google также поддерживает сторонние базовые модели в пределах того же периметра безопасности при добровольном включении администратором: с 9 декабря 2026 года администраторы могут активировать [Claude](https://mimirwiki.com/ru/wiki/claude) Opus 5.5 и Claude Sonnet 5.5 от Anthropic в Google Cloud, а выход моделей OpenAI в предварительную версию запланирован на следующую неделю.[1][3][7]

Для доступа к корпоративным данным без копирования таблиц агент Gemini подключается к Google Agentic Data Cloud, включая Knowledge Catalog (включенный по умолчанию в предварительной версии для семантических бизнес-определений и контроля доступа) и Borderless Lakehouse для прямых запросов к BigQuery, операционным базам данных, AWS, Azure, Databricks и Snowflake.[3] По собственным тестам Google, привязка агентов к Knowledge Catalog обеспечила почти в 4 раза более высокую точность, снижение задержки до 33% и сокращение расхода токенов до 75%.[1][3] Через нативные коннекторы и открытый протокол [Model Context Protocol](https://mimirwiki.com/ru/wiki/model-context-protocol) (MCP) агент Gemini интегрируется более чем с 20 проверенными стартовыми партнерами, включая Salesforce (включая Slack и Tableau), Jira, Microsoft 365, ServiceNow, GitHub и Workday.[2][3]

## Вычислительная инфраструктура и корпоративное управление

Агент Gemini выполняет задачи внутри эфемерных аппаратно-изолированных песочниц микро-ВМ на базе Agent Compute Engine, представленного Google Cloud 22 октября 2026 года.[3][6] Работая на инфраструктурном процессоре разгрузки (IPU) Google Titanium, каждая микро-ВМ использует совместное использование памяти по принципу copy-on-write, быстрое создание контрольных точек и восстановление при простоях, выделенное постоянное хранилище Hyperdisk и криптографически подтвержденную SPIFFE-идентификацию Agent Identity с передачей служебных учетных данных извне песочницы.[6]

Для контроля на уровне всей организации Google 9 декабря 2026 года запустила единую консоль администратора (`gemini.admin.google.com`), позволяющую командам ИТ и безопасности управлять агентами, назначенными ответственными сотрудниками, коннекторами, навыками, доступностью моделей, правилами соответствия требованиям и лимитами расходов в реальном времени.[2][3][5] Исходящий трафик к инструментам проходит через Agent Gateway с проверкой Model Armor на внедрение промптов и утечки данных, а каждый вызов инструмента фиксируется в неизменяемых журналах аудита.[3][6] Google заявляет, что промпты, данные и контекст Workspace и корпоративных клиентов не используются для обучения базовых моделей Gemini без явного разрешения, а создание командных minis по умолчанию отключено для корпоративных организаций до активации администраторами.[2][3]

## Частые вопросы

### Что такое агент Gemini?

Агент Gemini - корпоративный ИИ-агент Google, который подключается к Google Workspace, корпоративным базам данных и сторонним инструментам для выполнения многошаговой работы в облаке. Он был анонсирован 8 октября 2026 года и начал поэтапное глобальное расширение 9 декабря 2026 года. [1][3][4]

### Чем личные minis отличаются от командных minis?

Личные minis работают под учетной записью и правами Workspace конкретного пользователя для личных задач и требуют его подтверждения для внешних сообщений. Командные minis получают собственную подтвержденную учетную запись Workspace и почту (`name@agents.yourcompany.com`), не имеют исходного доступа к личным данным и работают только с явно предоставленными файлами и пространствами. [2][3]

### Может ли агент Gemini использовать модели Anthropic или OpenAI?

Да. Хотя он оптимизирован для Gemini 4 Neon с динамической маршрутизацией между моделями Gemini 4, с 9 декабря 2026 года администраторы могут дополнительно включить Anthropic Claude Opus 5.5 и Claude Sonnet 5.5, а модели OpenAI выходят в предварительную версию на следующей неделе. [1][3][7]

### Какие тарифы Google Workspace входят в первоначальное развертывание в декабре 2026 года?

С 9 декабря 2026 года развертывание началось для новых клиентов самообслуживания Business Standard и Business Plus (в приложениях и отдельно) и Business Starter (только отдельные веб- и мобильная версии). Существующие подходящие тарифы Business и Enterprise подключаются в последующие недели, а Enterprise Starter, Education и личные аккаунты Google One изначально исключены. [2]

### Как Google обеспечивает безопасность и управление агентом Gemini?

Задачи выполняются в эфемерных аппаратно-изолированных микро-ВМ Agent Compute Engine с криптографической Agent Identity, проверкой межсетевого экрана Agent Gateway, защитой Model Armor от внедрения промптов и централизованным управлением на gemini.admin.google.com. Google заявляет, что корпоративные данные Workspace не используются для обучения базовых моделей без разрешения. [2][3][6]

## Фразы для цитирования

- Google Cloud впервые представила агент Gemini как универсальный рабочий ИИ-агент 8 октября 2026 года на мероприятии Gemini at Work. [4]
- 9 декабря 2026 года Google начала поэтапное глобальное расширение агента Gemini внутри Google Workspace вместе со специализированными агентами minis и консолью администратора gemini.admin.google.com. [1][2][3]
- Командные minis получают выделенную учетную запись Workspace и адрес электронной почты (`name@agents.yourcompany.com`) без доступа по умолчанию к личным данным пользователей. [2][3]
- С 9 декабря 2026 года администраторы агента Gemini могут подключить Anthropic Claude Opus 5.5 и Claude Sonnet 5.5 в Google Cloud, а предварительная версия моделей OpenAI запланирована на следующую неделю. [1][3][7]
- Начальная доступность 9 декабря 2026 года охватывает новых клиентов самообслуживания Workspace Business Standard, Business Plus и Business Starter (только отдельная версия), исключая Enterprise Starter, Education и личные аккаунты Google One. [2]
- Агент Gemini выполняет задачи в эфемерных аппаратно-изолированных микро-ВМ на базе Google Cloud Agent Compute Engine, Agent Gateway и Model Armor. [3][6]

## Хронология

- 2026-10-08: Генеральный директор Google Cloud Томас Куриан представляет рабочий агент Gemini на Gemini at Work 2026. [4]
- 2026-10-15: Google Cloud подробно описывает рабочие процессы для стартапов, подключение по MCP и лимиты расходов Cloud Billing в реальном времени для агента Gemini. [5]
- 2026-10-22: Google Cloud представляет микро-ВМ Agent Compute Engine и расширенные средства управления Agent Gateway, лежащие в основе агента Gemini. [6]
- 2026-12-09: Google объявляет о поэтапном глобальном расширении агента Gemini в Google Workspace, предварительном запуске командных minis, мультимодельном подключении и единой консоли администратора. [1][2][3][7]

## Источники

1. Gemini agent for business expands globally. Google. опубликовано 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (проверено 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. опубликовано 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (проверено 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. опубликовано 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (проверено 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. опубликовано 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (проверено 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. опубликовано 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (проверено 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. опубликовано 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (проверено 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. опубликовано 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (проверено 2026-12-10; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Агент Gemini." Версия 3be60cf0, 2026-12-10. https://mimirwiki.com/ru/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/ru/wiki/gemini-agent](https://mimirwiki.com/ru/wiki/gemini-agent)
