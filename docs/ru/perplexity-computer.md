---
title: "Perplexity Computer"
subtitle: "Линейка многошаговых ИИ-агентов Perplexity, объединяющая облачную оркестрацию и локальное выполнение в Portable Computer"
canonical_url: https://mimirwiki.com/ru/wiki/perplexity-computer
language: ru
page_class: entity
revision_sha256: bdad215975f7362f98c54feecdc1591a89ad0923c0d34da949bc78fe1c875399
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/ru/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/ru/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/ru/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  es: https://mimirwiki.com/es/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/ru/wiki/perplexity-computer](https://mimirwiki.com/ru/wiki/perplexity-computer)

# Perplexity Computer

> В декабре 2026 года NVIDIA опубликовала запись в корпоративном блоге о внутреннем внедрении Perplexity Computer на базе ускоренных вычислений NVIDIA и открытых моделей Nemotron, сообщив о тысячах регистраций сотрудников за четыре дня. Облачный Perplexity Computer маршрутизирует сложные запросы между несколькими моделями в дата-центрах, тогда как Portable Computer (выпущен для Windows 14 сентября 2026 года) работает локально с подтверждаемой пользователем эскалацией к более чем 15 облачным моделям или веб-поиску.

Perplexity Computer представляет собой линейку многошаговых ИИ-агентов для выполнения задач, разработанную компанией Perplexity и объединяющую веб-поиск, работу с файлами и сценарии в подключенных приложениях. Она включает облачную версию Perplexity Computer и Portable Computer, локально-ориентированного настольного агента, запускающего модели и оркестрацию на поддерживаемых компьютерах с Windows и Linux.

**Также известно как:** Perplexity Portable Computer, Portable Computer

## Ключевые факты

- **Разработчик:** Perplexity [1]
- **Редакции продукта:** Perplexity Computer (облако); Portable Computer (локально) [1]
- **Поддержка локальных ОС:** Windows и Linux (Windows выпущена 14 сен 2026) [2]
- **Аппаратный стек:** Облачные GPU NVIDIA; DGX Spark, RTX Spark, GPU RTX (на 2026-12-15) [5]
- **Локальные модели:** PPLX 27B, Qwen 27B локально; интеграция с Nemotron (на 2026-12-15) [2]

## Основные сведения

- **Семейство продуктов:** Perplexity Computer [1]
- **Разработчик:** Perplexity [1]
- **Категория:** Многошаговый ИИ-агент задач [1]
- **Локальная версия:** Portable Computer (Windows, Linux) [2]
- **Выход на Windows:** 14 сентября 2026 года [3]
- **Облачная эскалация:** Маршрутизация к 15+ облачным моделям по запросу одобрения [2]
- **Вычислительный партнер:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Облачный режим Perplexity Computer и локально-ориентированная архитектура Portable Computer

Perplexity Computer расширяет [Perplexity](https://mimirwiki.com/ru/wiki/perplexity) от одношагового поиска до многошаговых агентов задач, способных координировать веб-исследование, локальные файлы, подключенные приложения и запланированные сценарии.[1][2] Его архитектура разделяет обработку данных между облачным выполнением и локально-ориентированной версией **Portable Computer** (выпущенной для Windows 14 сентября 2026 года вместе с поддержкой Linux).[2][3][6]

| Параметр | Perplexity Computer (облако) | Portable Computer (локально в первую очередь) | Источник |
| --- | --- | --- | --- |
| Среда выполнения | Облако Perplexity на GPU NVIDIA (Dynamo, FlashInfer, CuTeDSL) | Поддерживаемый компьютер Windows или Linux (например, DGX Spark, RTX Spark, GPU RTX) | [2][5][6] |
| Выполнение моделей | Мультимодельная маршрутизация среди облачных моделей | Запускает агентную среду, оркестратор, планировщик и PPLX 27B или Qwen 27B локально | [2][5] |
| Конфиденциальность и эскалация | Корпоративный контроль доступа под управлением облака | По умолчанию сохраняет файлы и шаги локально; запрашивает разрешение пользователя перед веб-поиском или маршрутизацией к 15+ облачным моделям | [2][5] |
| Повторяющаяся автоматизация | Оркестрация задач в облаке | Поддерживает запланированные повторяющиеся локальные задачи на устройстве пользователя | [2] |

## Внутреннее внедрение в NVIDIA и стек ускоренных вычислений

В публикации корпоративного блога в декабре 2026 года NVIDIA подробно описала, как Perplexity Computer работает на ускоренных вычислениях NVIDIA и открытых моделях NVIDIA Nemotron на облачном и настольном уровнях, а также сообщила о внутреннем внедрении платформы в подразделениях полевых операций, исполнительной стратегии, комплаенса и автоматизации.[5] По данным NVIDIA, глобальный внутренний запуск привел к тысячам регистраций сотрудников за четыре дня.[5]

Для локально-ориентированных команд, обрабатывающих конфиденциальные рабочие нагрузки на собственной инфраструктуре, NVIDIA отметила, что запуск Portable Computer на оборудовании DGX Spark и RTX Spark обеспечивает локальный инференс с нулевыми предельными затратами и возможностью гибридной эскалации к облачным моделям при необходимости более широкого поиска.[5][6]

## Маршрутизация моделей Perplexity Computer и обновления Skills Marketplace

В журнале изменений Perplexity от 21 сентября 2026 года были представлены Effort Mode, поддержка GPT-6 Astra и Skills Marketplace наряду с текущими обновлениями агента.[4] Внутри Portable Computer локальный оркестратор запрашивает явное одобрение пользователя (`Allow` или `Deny`) каждый раз, когда отдельному шагу требуется выход за пределы устройства, например публикация сводки в Slack или выполнение веб-поиска в реальном времени, возвращая результат с квитанциями обратно в локальный сеанс.[2]

## Охват сведений о Perplexity Computer и неподтвержденные элементы

Эта статья основана на официальной документации продукта и журнале изменений Perplexity, а также на публикациях корпоративного блога NVIDIA за сентябрь и декабрь 2026 года.[1][2][3][4][5][6]

По состоянию на 15 декабря 2026 года независимое стороннее воспроизведение заявлений NVIDIA о внутренней продуктивности, подробные условия доступа по уровням аккаунтов и тарифы по регионам, а также независимые тесты производительности локального инференса на различных конфигурациях потребительских GPU остаются неподтвержденными.[2][5]

## Частые вопросы

### Как различается обработка данных в Perplexity Computer и Portable Computer?

Облачный Perplexity Computer выполняет мультимодельный инференс в облачной инфраструктуре Perplexity на базе NVIDIA, тогда как Portable Computer запускает агентную среду, оркестратор и модели класса 27B локально на Windows или Linux и запрашивает разрешение пользователя перед обращением к внешнему веб-поиску или облачным моделям. [2][5]

### Какие локальные модели и операционные системы поддерживает Portable Computer?

На странице продукта Perplexity указана поддержка Windows (выпущенной 14 сентября 2026 года) и Linux с локальным запуском моделей PPLX 27B или Qwen 27B, интеграцией Nemotron и опциональной эскалацией к более чем 15 облачным моделям. [2][3][6]

### Как NVIDIA использует Perplexity Computer внутри компании?

В декабре 2026 года NVIDIA сообщила о внутреннем развертывании Perplexity Computer в командах операций, стратегии, комплаенса и автоматизации на облачных GPU NVIDIA и локальных системах DGX Spark/RTX Spark, отметив тысячи регистраций сотрудников за четыре дня. [5]

### Может ли Portable Computer обращаться к веб-поиску или внешним приложениям, таким как Slack?

Да, при условии одобрения: локальный оркестратор приостанавливает работу и просит пользователя разрешить или запретить каждый отдельный шаг, отправляющий данные во внешние приложения или выполняющий живой веб-поиск, оставляя остальные шаги на локальном устройстве. [2]

## Фразы для цитирования

- Perplexity Computer является линейкой многошаговых ИИ-агентов для задач от Perplexity, объединяющей облачное выполнение и локально-ориентированный настольный агент Portable Computer. [1][2]
- Portable Computer вышел на Windows 14 сентября 2026 года вместе с поддержкой Linux, запуская локальные модели 27B и оркестрацию с эскалацией к 15+ облачным моделям по запросу одобрения. [2][3][6]
- В декабре 2026 года NVIDIA сообщила, что Perplexity Computer работает на ускоренных вычислениях NVIDIA и открытых моделях Nemotron и привлек тысячи внутренних регистраций сотрудников NVIDIA за четыре дня. [5]
- Журнал изменений Perplexity от 21 сентября 2026 года добавил Effort Mode, поддержку GPT-6 Astra и Skills Marketplace. [4]

## Хронология

- 2026-09-14: Perplexity и NVIDIA объявляют о доступности Portable Computer для ПК с Windows на базе NVIDIA RTX. [3][6]
- 2026-09-21: Perplexity выпускает Effort Mode, интеграцию с GPT-6 Astra и Skills Marketplace в журнале изменений продукта. [4]
- 2026-12-08: NVIDIA публикует статью в блоге с подробным описанием стека ускоренных вычислений NVIDIA для Perplexity Computer и его внутреннего внедрения в NVIDIA. [5]

## Источники

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (проверено 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (проверено 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. опубликовано 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (проверено 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. опубликовано 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (проверено 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. опубликовано 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (проверено 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. опубликовано 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (проверено 2026-12-15; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Perplexity Computer." Версия bdad2159, 2026-12-15. https://mimirwiki.com/ru/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/ru/wiki/perplexity-computer](https://mimirwiki.com/ru/wiki/perplexity-computer)
