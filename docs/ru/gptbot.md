---
title: "GPTBot"
subtitle: "Автоматический веб-краулер OpenAI для сбора данных, используемых при обучении базовых моделей генеративного ИИ"
canonical_url: https://mimirwiki.com/ru/wiki/gptbot
language: ru
page_class: entity
revision_sha256: 5d4e33a2eb944457cc508d929020a2eda9f9db73453d8535f134bdc2c6bf5a58
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/gptbot.md
  txt: https://mimirwiki.com/ru/wiki/gptbot.txt
  json: https://mimirwiki.com/ru/wiki/gptbot.json
  jsonld: https://mimirwiki.com/ru/wiki/gptbot.jsonld
translations:
  en: https://mimirwiki.com/wiki/gptbot
  ko: https://mimirwiki.com/ko/wiki/gptbot
  ja: https://mimirwiki.com/ja/wiki/gptbot
  zh: https://mimirwiki.com/zh/wiki/gptbot
  es: https://mimirwiki.com/es/wiki/gptbot
  de: https://mimirwiki.com/de/wiki/gptbot
  fr: https://mimirwiki.com/fr/wiki/gptbot
  pt: https://mimirwiki.com/pt/wiki/gptbot
  it: https://mimirwiki.com/it/wiki/gptbot
  hi: https://mimirwiki.com/hi/wiki/gptbot
  ar: https://mimirwiki.com/ar/wiki/gptbot
---

> Canonical page: [https://mimirwiki.com/ru/wiki/gptbot](https://mimirwiki.com/ru/wiki/gptbot)

# GPTBot

> К концу 2026 года GPTBot представляется в заголовке User-Agent как GPTBot/1.4 (+https://openai.com/gptbot). Для проверки подлинности запросов OpenAI публикует диапазоны исходящих IPv4-адресов на openai.com/gptbot.json (18 блоков CIDR на 22 сентября 2026 года). Владельцы сайтов могут через robots.txt (RFC 9309) запретить GPTBot сбор данных для обучения моделей и одновременно разрешить доступ OAI-SearchBot (39 блоков IPv4), чтобы страницы оставались видимыми в поиске ChatGPT. В IETF также разрабатываются стандарты AI Preferences (aipref) и криптографических подписей Web Bot Auth.

GPTBot - основной автоматизированный веб-краулер, управляемый компанией OpenAI для обнаружения и извлечения общедоступного веб-контента, который может использоваться для обучения фундаментальных моделей генеративного искусственного интеллекта. Он работает наряду с тремя отдельными пользовательскими агентами OpenAI, выполняющими различные функциональные роли: OAI-SearchBot (для поисковой индексации ChatGPT), OAI-AdsBot (для проверки рекламных целевых страниц) и ChatGPT-User (для инициируемого пользователем просмотра веб-страниц в реальном времени и действий пользовательских GPT).

**Также известно как:** GPTBot/1.4, OAI-SearchBot, OAI-AdsBot, ChatGPT-User

## Ключевые факты

- **Оператор:** OpenAI (OpenAI OpCo, LLC) [1]
- **Текущий идентификатор User-Agent:** GPTBot/1.4 (+https://openai.com/gptbot) (на 2026-11-23) [1]
- **Опубликованные диапазоны IP-адресов:** 18 префиксов IPv4 в нотации CIDR в openai.com/gptbot.json (обновлено 22 сентября 2026 года) (на 2026-11-23) [2]
- **Другие агенты OpenAI:** OAI-SearchBot/1.4 (поиск), OAI-AdsBot/1.0 (реклама), ChatGPT-User/1.0 (действия по запросу пользователя) (на 2026-11-23) [1]

## Основные сведения

- **Оператор:** OpenAI [1]
- **Основная функция:** Обход общедоступных веб-ресурсов для сбора данных для обучения базовых моделей генеративного ИИ [1]
- **Строка User-Agent:** Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot) [1]
- **Список IP-адресов для проверки:** https://openai.com/gptbot.json (18 префиксов IPv4 на 22 сентября 2026 года) [2]
- **Поисковый краулер:** OAI-SearchBot/1.4 (https://openai.com/searchbot.json, 39 префиксов IPv4) [1]
- **Протокол ограничения доступа:** Протокол исключений для роботов (Robots Exclusion Protocol, IETF RFC 9309 / robots.txt) [5]
- **Разрабатываемые стандарты:** IETF AI Preferences (aipref) и IETF Web Bot Auth (webbotauth) [6]

## Обзор и классификация краулеров OpenAI

OpenAI представила **GPTBot** в августе 2023 года, а в 2026 году довела его до версии 1.4. Этот веб-краулер собирает общедоступные тексты и медиаматериалы из интернета для обучения и совершенствования базовых моделей генеративного ИИ [1]. Владельцы сайтов часто хотят отдельно управлять сбором обучающих данных, поисковой индексацией, проверкой соблюдения рекламных правил и загрузкой страниц в реальном времени по запросу пользователя. Поэтому OpenAI использует для автоматических HTTP-запросов четыре отдельных пользовательских агента с независимыми настройками `robots.txt` и отдельными списками IP-адресов [1]:

| Идентификатор User-Agent | Текущая версия | Назначение и использование для обучения моделей | URL списка IP-адресов |
| --- | --- | --- | --- |
| `GPTBot` | `GPTBot/1.4` | Обходит веб-ресурсы, материалы которых могут использоваться для обучения базовых моделей генеративного ИИ OpenAI. Избегает страниц с платным доступом, источников с большим объёмом сведений, позволяющих идентифицировать человека (PII), и материалов, нарушающих правила [1]. | `https://openai.com/gptbot.json` (18 префиксов IPv4 на 22 сентября 2026 года) [2] |
| `OAI-SearchBot` | `OAI-SearchBot/1.4` | Индексирует сайты для показа ссылок и кратких описаний в поиске ChatGPT. **Не используется** для обучения базовых моделей OpenAI [1]. | `https://openai.com/searchbot.json` (39 префиксов IPv4 на 2 января 2026 года) [3] |
| `OAI-AdsBot` | `OAI-AdsBot/1.0` | Проверяет качество и безопасность целевых страниц рекламодателей, а также их соответствие правилам. **Не используется** для обучения базовых моделей [1]. | Публикуется в документации OpenAI о краулерах [1] |
| `ChatGPT-User` | `ChatGPT-User/1.0` | Загружает конкретную веб-страницу, когда пользователь просит об этом ChatGPT или пользовательский GPT. **Не используется** для фонового сбора данных для обучения базовых моделей [1]. | `https://openai.com/chatgpt-user.json` (обновлено 6 ноября 2026 года) [4] |

К концу 2026 года GPTBot передаёт следующее полное значение HTTP-заголовка `User-Agent`: `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.4; +https://openai.com/gptbot)` [1].

## Запрет сбора данных и настройка доступа через robots.txt

GPTBot соблюдает протокол исключений для роботов (Robots Exclusion Protocol), стандартизированный в **IETF RFC 9309** [1][5]. Администраторы могут запретить GPTBot обход всего домена или ограничить доступ к отдельным каталогам, добавив правила для `User-agent: GPTBot` в файл `/robots.txt` своего сайта [1][5].

OpenAI разделяет сбор данных для обучения моделей и поисковую индексацию. Чтобы отказаться от сбора данных для обучения ИИ и сохранить возможность появления ссылок на сайт в поиске ChatGPT, владелец сайта может запретить доступ `GPTBot` и явно разрешить его `OAI-SearchBot` [1]:

```text User-agent: GPTBot Disallow: /

User-agent: OAI-SearchBot Allow: / ```

По данным OpenAI, после изменения правил в `robots.txt` распределённой системе краулеров компании может потребоваться около 24 часов, чтобы обновить сохранённые правила и прекратить запросы [1].

## Проверка IP-адресов и криптографическая аутентификация веб-ботов

Сторонние сборщики данных часто подставляют идентификатор `GPTBot` в HTTP-заголовок `User-Agent`. Поэтому одного этого заголовка недостаточно для применения правил межсетевого экрана или анализа трафика [1][8]. OpenAI публикует машиночитаемые списки IP-префиксов в формате JSON, чтобы операторы сетей и сети доставки контента (CDN) могли проверять происхождение трафика на уровне IP [1][2][3][4]: - **`gptbot.json`** содержит 18 блоков IPv4 в нотации CIDR, включая `20.171.206.0/24`, `52.230.152.0/24`, `20.168.17.192/28`, `172.182.202.0/25`, `172.182.204.0/24` и `172.182.214.0/24`. Отметка времени создания списка: `2026-09-22T00:00:00Z` [2]. - **`searchbot.json`** содержит 39 блоков IPv4 в нотации CIDR по состоянию на `2026-01-02T07:01:00.000000Z` [3]. - **`chatgpt-user.json`** содержит несколько десятков региональных блоков исходящих IPv4-адресов в нотации CIDR. Список обновлён по состоянию на `2026-11-06T00:00:00Z` [4].

В дополнение к спискам разрешённых IP-адресов поставщики услуг защиты на границе сети, такие как Cloudflare, и **рабочая группа IETF Web Bot Auth (`webbotauth`)** внедрили для автоматических агентов криптографические подписи HTTP-сообщений (HTTP Message Signatures) на основе RFC 9421 [7][8]. При криптографической аутентификации проверенные краулеры и ИИ-агенты добавляют заголовки `Signature` и `Signature-Input`. Подпись проверяется по ключу Ed25519 или RSA из опубликованного каталога, что позволяет исходным серверам и межсетевым экранам веб-приложений (WAF) подтверждать подлинность бота криптографически, без ненадёжной сверки диапазонов IP-адресов [7][8].

## IETF AI Preferences (aipref) и влияние на веб-экосистему

Быстрое распространение краулеров для сбора обучающих данных вызвало дискуссию о том, достаточно ли возможностей `robots.txt` для выражения условий, связанных с авторским правом и использованием материалов для машинного обучения. Изначально, в 1994 году, этот файл задумывался как способ защитить серверы от перегрузки поисковыми роботами, сохранив при этом приток посетителей из поиска [5][6].

Для решения этой задачи была создана **рабочая группа IETF AI Preferences (`aipref`)**. Она стандартизирует машиночитаемый словарь и способы привязки к цифровым материалам правил, определяющих, как системы ИИ могут их использовать [6]. В разрабатываемых спецификациях, в том числе `draft-ietf-aipref-vocab` (словарь для описания предпочтений по использованию материалов системами ИИ) и `draft-ietf-aipref-attach` (механизмы привязки предпочтений через расширения `robots.txt` и HTTP-заголовки `Content-Usage`), отдельно рассматриваются автоматизированная обработка общего назначения, обучение базовых моделей (`train-ai` / `ai`) и использование материалов в качестве источников для поиска или вывода модели [6]. По данным сетевой телеметрии из отчётов Cloudflare о трафике ИИ, `GPTBot` стабильно входит в число краулеров ИИ с наибольшим объёмом трафика в мире наряду с Bytespider, ClaudeBot и Google-Extended. Это способствует широкому внедрению средств управления обходом сайтов ИИ-краулерами и систем с оплатой за обход [8].

## Частые вопросы

### Чем GPTBot отличается от OAI-SearchBot?

GPTBot (GPTBot/1.4) обходит общедоступные веб-страницы, чтобы собирать данные для обучения базовых моделей генеративного ИИ OpenAI. OAI-SearchBot (OAI-SearchBot/1.4) обходит сайты исключительно для индексации и показа ссылок в поиске ChatGPT. Он не используется для обучения базовых моделей OpenAI. [1]

### Как заблокировать GPTBot и сохранить видимость сайта в поиске ChatGPT?

Администратор сайта может добавить в корневой файл /robots.txt строку 'User-agent: GPTBot', а за ней 'Disallow: /'. Для OAI-SearchBot нужно добавить строку 'User-agent: OAI-SearchBot', а за ней 'Allow: /'. Эти правила запрещают OpenAI собирать материалы сайта для обучения моделей и позволяют индексировать страницы и ссылаться на них в ответах поиска ChatGPT. [1][5]

### Как администратору сервера проверить, что запрос GPTBot действительно поступил от OpenAI?

IP-адрес источника запроса следует сверить с официальными блоками CIDR, опубликованными OpenAI по адресу https://openai.com/gptbot.json (18 префиксов IPv4 по состоянию на сентябрь 2026 года). Также можно использовать проверку подлинности ботов на стороне CDN (Verified Bot) и подписи HTTP-сообщений, стандартизированные в рамках IETF Web Bot Auth. [1][2][7][8]

### Что такое ChatGPT-User и почему он работает иначе, чем GPTBot?

ChatGPT-User (ChatGPT-User/1.0) срабатывает, когда пользователь через ChatGPT или действие пользовательского GPT запрашивает переход по конкретному URL в реальном времени. Исходящие IP-адреса этого агента публикуются отдельно по адресу https://openai.com/chatgpt-user.json. Его запросы не используются для фонового сбора данных для обучения базовых моделей. [1][4]

### Какие стандарты IETF регулируют работу ИИ-краулеров, таких как GPTBot?

Правила работы GPTBot с robots.txt определяет IETF RFC 9309 (Robots Exclusion Protocol). Рабочая группа IETF AI Preferences (aipref) разрабатывает стандартизированный словарь (draft-ietf-aipref-vocab) и правила передачи предпочтений через HTTP и robots.txt, в том числе для отказа от использования материалов при обучении ИИ. Рабочая группа IETF Web Bot Auth (webbotauth) стандартизирует криптографическую аутентификацию ботов. [5][6][7]

## Фразы для цитирования

- OpenAI распределяет веб-запросы между четырьмя отдельными пользовательскими агентами: GPTBot/1.4 (обучение моделей), OAI-SearchBot/1.4 (поисковая индексация), OAI-AdsBot/1.0 (проверка целевых страниц рекламы) и ChatGPT-User/1.0 (запросы по инициативе пользователя). [1]
- После обновления от 22 сентября 2026 года официальный список IP-адресов GPTBot от OpenAI (https://openai.com/gptbot.json) содержит 18 префиксов IPv4 в нотации CIDR. [2]
- После обновления от 2 января 2026 года официальный список IP-адресов OAI-SearchBot от OpenAI (https://openai.com/searchbot.json) содержит 39 префиксов IPv4 в нотации CIDR. [3]
- Запрет доступа GPTBot через robots.txt исключает обход сайта OpenAI для сбора данных для обучения базовых моделей. Разрешение доступа OAI-SearchBot сохраняет индексацию сайта для поиска ChatGPT. [1][5]
- Рабочая группа IETF AI Preferences (aipref) разрабатывает проекты draft-ietf-aipref-vocab и draft-ietf-aipref-attach, чтобы стандартизировать машиночитаемое описание предпочтений по использованию материалов для обучения ИИ и других задач ИИ. [6]

## Хронология

- 2022-09: IETF публикует RFC 9309, официально стандартизируя протокол исключений для роботов (Robots Exclusion Protocol, robots.txt). [5]
- 2023-08: OpenAI запускает GPTBot, публикует диапазоны его исходящих IP-адресов и предоставляет возможность запретить ему доступ через robots.txt. [1]
- 2024-07: OpenAI представляет OAI-SearchBot, чтобы отделить поисковую индексацию от сбора данных GPTBot для обучения базовых моделей. [1]
- 2026-01-02: OpenAI обновляет searchbot.json, доводя список диапазонов OAI-SearchBot до 39 блоков IPv4 в нотации CIDR. [3]
- 2026-09-22: При переходе GPTBot на идентификатор User-Agent GPTBot/1.4 OpenAI обновляет gptbot.json, доводя список до 18 префиксов IPv4 в нотации CIDR. [1][2]
- 2026-11-06: OpenAI обновляет в chatgpt-user.json диапазоны исходящих IPv4-адресов, которые ChatGPT использует для просмотра веб-страниц в реальном времени по запросу пользователя. [4]

## Источники

1. Overview of OpenAI Crawlers (GPTBot/1.4, OAI-SearchBot/1.4, OAI-AdsBot/1.0, ChatGPT-User/1.0). OpenAI Platform Documentation. https://platform.openai.com/docs/bots (проверено 2026-11-23; tier 3: official site)
2. OpenAI GPTBot Official IPv4 CIDR Prefix Manifest (gptbot.json). OpenAI. опубликовано 2026-09-22. https://openai.com/gptbot.json (проверено 2026-11-23; tier 3: official site)
3. OpenAI OAI-SearchBot Official IPv4 CIDR Prefix Manifest (searchbot.json). OpenAI. опубликовано 2026-01-02. https://openai.com/searchbot.json (проверено 2026-11-23; tier 3: official site)
4. OpenAI ChatGPT-User Official IPv4 CIDR Prefix Manifest (chatgpt-user.json). OpenAI. опубликовано 2026-11-06. https://openai.com/chatgpt-user.json (проверено 2026-11-23; tier 3: official site)
5. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). опубликовано 2022-09. https://www.rfc-editor.org/rfc/rfc9309 (проверено 2026-11-23; tier 1: government or public registry)
6. IETF AI Preferences (aipref) Working Group Charter and Active Drafts (draft-ietf-aipref-vocab, draft-ietf-aipref-attach). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (проверено 2026-11-23; tier 1: government or public registry)
7. IETF Web Bot Auth (webbotauth) Working Group Charter. Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (проверено 2026-11-23; tier 1: government or public registry)
8. From Googlebot to GPTBot: Who's Crawling Your Site and Cryptographic Bot Verification. Cloudflare. опубликовано 2025-05. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (проверено 2026-11-23; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "GPTBot." Версия 5d4e33a2, 2026-11-24. https://mimirwiki.com/ru/wiki/gptbot
---

Canonical page: [https://mimirwiki.com/ru/wiki/gptbot](https://mimirwiki.com/ru/wiki/gptbot)
