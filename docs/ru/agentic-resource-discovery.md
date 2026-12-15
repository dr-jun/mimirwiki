---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Открытая спецификация федеративного обнаружения, позволяющая ИИ-клиентам находить внешние инструменты, навыки, серверы MCP и агентов до вызова"
canonical_url: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
language: ru
page_class: concept
revision_sha256: 77504cb20324e0453b2f27d1b19be2b2d7f48a40b985f69a4dcfcc9798eb0e0c
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/ru/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/ru/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/ru/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  es: https://mimirwiki.com/es/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/ru/wiki/agentic-resource-discovery](https://mimirwiki.com/ru/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Опубликованная в виде предложения v0.91 от 26 августа 2026 года (подготовлена участниками из Google и Hugging Face совместно с Р. В. Гухой), спецификация ARD дополняет AI Catalog (/.well-known/ai-catalog.json) через манифесты /.well-known/ard.json и запросы POST /search. 14 декабря 2026 года в блоге Google Developers Blog были отмечены согласованность экосистемы среди SAP Agent Gateway, AWS, Microsoft и GitHub, Cisco, Snowflake, Hugging Face и Google, а также совместные исследования криптографического доверия с MIT Media Lab и Cisco Outshift.

Agentic Resource Discovery (ARD) представляет собой открытую спецификацию обнаружения, которая позволяет ИИ-клиентам запрашивать у федеративных служб обнаружения сведения о внешних возможностях, таких как агенты, серверы MCP, навыки, плагины и API, до их вызова. ARD работает строго на этапе до выполнения и опирается на машиночитаемые реестры AI Catalog.

**Также известно как:** ARD, Agent Resource Discovery

## Ключевые факты

- **Версия спецификации:** Предложение v0.91 (26 августа 2026 года) (на 2026-12-15) [3]
- **Манифесты Well-Known:** /.well-known/ard.json и /.well-known/ai-catalog.json [1]
- **Индексируемые типы ресурсов:** Плагины агентов, навыки, серверы MCP, агенты A2A [1]
- **Статус черновика IETF:** Индивидуальный Internet-Draft (30 окт. 2026; не RFC) (на 2026-12-15) [6]
- **Участники экосистемы:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (на 2026-12-15) [1]

## Основные сведения

- **Название спецификации:** Agentic Resource Discovery (ARD) [2]
- **Аббревиатура:** ARD [2]
- **Версия предложения:** v0.91 (от 26 августа 2026 года) [3]
- **Авторы v0.91:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Сопутствующий уровень:** AI Catalog (ai-catalog.io) [4]
- **Формат описания:** Узлы и пространства имён JSON-LD [3]
- **Документ IETF:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Границы области действия:** Только обнаружение до вызова (не среда исполнения) [2]

## Назначение Agentic Resource Discovery и связь с AI Catalog

Спецификация Agentic Resource Discovery (ARD) определяет, как ИИ-клиенты запрашивают у служб обнаружения ('finders'), какие внешние возможности доступны для конкретной задачи, ещё до начала выполнения каких-либо действий.[2][3] ARD прямо не является средой исполнения и не заменяет такие протоколы, как MCP, A2A или Agent Skills; после того как клиент находит подходящую запись, он вызывает ресурс с использованием его собственного нативного протокола и средств контроля доступа.[1][2]

ARD работает поверх сопутствующей спецификации AI Catalog: издатели размещают машиночитаемые реестры ресурсов по пути `/.well-known/ai-catalog.json`, а ARD определяет готовые к поиску манифесты (`/.well-known/ard.json`), запросы `POST /search` во время выполнения и федеративные перенаправления между несколькими независимыми поисковыми службами на базе описаний JSON-LD.[1][3][4][5]

## Типы ресурсов, индексируемых Agentic Resource Discovery

Согласно обзору Google Developers Blog от 14 декабря 2026 года, каталоги AI Catalog и службы поиска ARD в настоящее время индексируют четыре основные категории ресурсов, чтобы клиенты могли постепенно загружать только те инструменты или агенты, которые нужны для рабочего процесса.[1]

| Тип ресурса | Упаковка / Дескриптор | Как ARD выполняет разрешение | Источник |
| --- | --- | --- | --- |
| Плагины агентов | Манифест `plugin.json` с необязательными `skills/` и `mcp.json` | Индексируется для обнаружения пакетов до загрузки | [1] |
| Навыки агентов | Инструкции `SKILL.md` и многофайловые пакеты | Ранжируется через `representativeQueries` для поэтапного раскрытия | [1] |
| Клиенты и серверы MCP | Карточки серверов MCP (MCP Server Cards) | `POST /search` разрешает удалённые транспортные конечные точки и версии протокола | [1] |
| Агенты A2A | Agent Card, `urn:air:<publisher>:...`, подписанный манифест доверия | Связывает возможности одноранговых агентов с проверяемым идентификатором издателя | [1] |

## Согласованность экосистемы Agentic Resource Discovery и статус черновика IETF

14 декабря 2026 года Google Developers Blog сообщил о согласованности экосистемы вокруг открытого обнаружения агентов с участием SAP (интегрировавшей AI Catalog и ARD в общедоступный SAP Agent Gateway), AWS, Microsoft и GitHub, Cisco, Snowflake, Hugging Face и Google, наряду с эталонными реализациями, перечисленными рабочей группой ARD.[1][7] В публикации также отмечены совместные исследования MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) и Google по связыванию корпоративных каталогов и независимых разработчиков с помощью криптографического доверия.[1]

Параллельно индивидуальный документ IETF Internet-Draft `draft-jimenez-dawn-ard-initial-contact-00` (авторы: Jaime Jimenez, Junjie Bu и Jari Arkko; последнее обновление 30 октября 2026 года) описывает механизмы начального контакта для ARD.[6] В IETF Datatracker указано, что это индивидуальная заявка без определённого потока RFC, без одобрения IETF и без официального статуса в процессе стандартизации IETF.[6]

## Ограничения стандартизации и внедрения Agentic Resource Discovery

По состоянию на 15 декабря 2026 года ARD v0.91 остаётся предложением спецификации, а сопутствующий документ IETF является индивидуальным черновиком Internet-Draft, а не принятым стандартом рабочей группы или утверждённым RFC.[3][6]

Фактическая межвендорная совместимость, темпы промышленного внедрения на платформах AWS, Microsoft/GitHub, Cisco, Snowflake и других упомянутых площадках, а также точный набор функций, поддерживаемых реализацией каждого поставщика, требуют независимой проверки по каждому поставщику отдельно.[1][7]

## Частые вопросы

### Заменяет ли Agentic Resource Discovery (ARD) протоколы MCP или A2A?

Нет. ARD работает строго до вызова, помогая ИИ-клиентам находить внешние ресурсы. После обнаружения серверы MCP, агенты A2A, навыки или API вызываются через их собственные нативные протоколы и средства контроля доступа. [1][2]

### Как ARD и AI Catalog работают вместе?

AI Catalog определяет, как издатели публикуют списки ресурсов по адресу /.well-known/ai-catalog.json, а ARD надстраивается поверх него за счёт манифестов /.well-known/ard.json, запросов POST /search во время выполнения и федеративных перенаправлений между службами поиска. [1][4][5]

### Является ли ARD официальным стандартом RFC IETF?

Нет. По состоянию на 15 декабря 2026 года draft-jimenez-dawn-ard-initial-contact-00 (обновлён 30 октября 2026 года) является индивидуальным Internet-Draft без потока RFC и официального одобрения IETF, а спецификация ARD v0.91 имеет статус предложения. [3][6]

### Какие платформы были названы среди участников инициативы вокруг ARD в декабре 2026 года?

14 декабря 2026 года в блоге Google Developers Blog упоминались SAP Agent Gateway (общедоступная версия), AWS, Microsoft и GitHub, Cisco, Snowflake, Hugging Face и Google, а также совместные исследования с MIT Media Lab и Cisco Outshift. [1]

## Фразы для цитирования

- Agentic Resource Discovery (ARD) представляет собой открытую спецификацию обнаружения до вызова (Предложение v0.91 от 26 августа 2026 года) на основе JSON-LD, помогающую ИИ-клиентам находить внешние инструменты, навыки, серверы MCP и агентов. [2][3]
- ARD строится поверх AI Catalog (/.well-known/ai-catalog.json), определяя манифесты /.well-known/ard.json, запросы POST /search и федеративные перенаправления между независимыми службами поиска. [1][4][5]
- 14 декабря 2026 года Google Developers Blog сообщил о согласовании вокруг открытого обнаружения агентов с участием SAP Agent Gateway (GA), AWS, Microsoft и GitHub, Cisco, Snowflake, Hugging Face и Google. [1]
- Совместное исследование MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) и Google изучает связывание корпоративных каталогов и независимых разработчиков на основе криптографического доверия. [1]
- Документ IETF draft-jimenez-dawn-ard-initial-contact-00 (обновлён 30 октября 2026 года) является индивидуальным Internet-Draft без официального одобрения IETF или статуса RFC. [6]

## Хронология

- 2026-08-26: Опубликовано предложение спецификации ARD v0.91, заново формулирующее уровень описания федеративного обнаружения на базе JSON-LD и пространств имён. [3]
- 2026-10-30: В IETF Datatracker обновлён индивидуальный Internet-Draft draft-jimenez-dawn-ard-initial-contact-00 о начальном контакте для ARD. [6]
- 2026-12-14: Google Developers Blog подробно описывает интеграцию ARD и AI Catalog в SAP Agent Gateway, более широкое выравнивание платформ и совместные исследования доверия с MIT Media Lab и Cisco Outshift. [1]

## Источники

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. опубликовано 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (проверено 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (проверено 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. опубликовано 2026-08-26. https://agenticresourcediscovery.org/spec/ (проверено 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (проверено 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (проверено 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. опубликовано 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (проверено 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (проверено 2026-12-15; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Agentic Resource Discovery (ARD)." Версия 77504cb2, 2026-12-15. https://mimirwiki.com/ru/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/ru/wiki/agentic-resource-discovery](https://mimirwiki.com/ru/wiki/agentic-resource-discovery)
