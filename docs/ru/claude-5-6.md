---
title: "Claude Opus 5.6 и Claude Sonnet 5.6"
subtitle: "Флагманская и среднеклассовая языковые модели Anthropic, выпущенные по неизменённым ценам на токены API"
canonical_url: https://mimirwiki.com/ru/wiki/claude-5-6
language: ru
page_class: entity
revision_sha256: eb0756a07be4b4eeaf4eade0e671330c0d7ee9719a6f50cb492812c89f5368ad
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/claude-5-6.md
  txt: https://mimirwiki.com/ru/wiki/claude-5-6.txt
  json: https://mimirwiki.com/ru/wiki/claude-5-6.json
  jsonld: https://mimirwiki.com/ru/wiki/claude-5-6.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-5-6
  ko: https://mimirwiki.com/ko/wiki/claude-5-6
  ja: https://mimirwiki.com/ja/wiki/claude-5-6
  zh: https://mimirwiki.com/zh/wiki/claude-5-6
  es: https://mimirwiki.com/es/wiki/claude-5-6
  de: https://mimirwiki.com/de/wiki/claude-5-6
  fr: https://mimirwiki.com/fr/wiki/claude-5-6
  pt: https://mimirwiki.com/pt/wiki/claude-5-6
  it: https://mimirwiki.com/it/wiki/claude-5-6
  hi: https://mimirwiki.com/hi/wiki/claude-5-6
  ar: https://mimirwiki.com/ar/wiki/claude-5-6
---

> Canonical page: [https://mimirwiki.com/ru/wiki/claude-5-6](https://mimirwiki.com/ru/wiki/claude-5-6)

# Claude Opus 5.6 и Claude Sonnet 5.6

> Запущенные 21 декабря 2026 года на платформах Anthropic, в Claude Duet и AWS Bedrock, Opus 5.6 и Sonnet 5.6 предлагают контекстное окно на 1 млн токенов по фиксированным стандартным ценам за токен ($4/$20 и $2/$10 за миллион токенов; скидка 50% через Batch API). Sonnet 5.6 стал моделью по умолчанию в бесплатном тарифе claude.ai. Обе модели требуют сохранения мышления (preserved thinking), для Opus 5.6 действует 30-дневное хранение данных как для Covered Model, а консервативные меры перенаправления запросов охватывают кибербезопасность, криптографию и исследования предобучения LLM.

Claude Opus 5.6 и Claude Sonnet 5.6 são флагманская и среднеклассовая большие языковые модели Anthropic, выпущенные 21 декабря 2026 года. Они сохраняют стандартные цены API поколения 5.5 ($4/$20 и $2/$10 за миллион токенов), расширяя возможности в программировании, научных исследованиях, пространственном рассуждении и мерах безопасности.

**Также известно как:** Claude 5.6, Claude Opus 5.6, Claude Sonnet 5.6

## Ключевые факты

- **Дата выпуска:** 21 декабря 2026 года (на 2026-12-21) [1]
- **Цена API Opus 5.6:** $4 за входные / $20 за выходные токены на миллион [3]
- **Цена API Sonnet 5.6:** $2 за входные / $10 за выходные токены на миллион [3]
- **AAII v5.1 (AI Times):** Opus 5.6: 65 (№1) / Sonnet 5.6: 59 (на 2026-12-22) [7]
- **Контекстное окно:** 1 млн токенов по стандартной цене [3]

## Основные сведения

- **Модели:** Claude Opus 5.6 и Claude Sonnet 5.6 [1]
- **Разработчик:** Anthropic [1]
- **Дата выпуска:** 21 декабря 2026 года [1]
- **Идентификаторы AWS Bedrock:** global.anthropic.claude-opus-5-6 / sonnet-5-6 [2]
- **Быстрый режим Opus 5.6:** $8 / $40 за миллион токенов (до 2,5 раза быстрее, GCP) [1]
- **Скидка Batch API:** 50% на входные и выходные токены [3]
- **Хранение данных Opus 5.6:** 30-дневное хранение для Covered Model по соображениям безопасности [6]
- **Модель по умолчанию в бесплатном тарифе:** Claude Sonnet 5.6 на claude.ai [1]

## Обзор и выпуск Claude Opus 5.6 и Claude Sonnet 5.6

21 декабря 2026 года Anthropic одновременно выпустила **Claude Opus 5.6** (флагманская модель) и **Claude Sonnet 5.6** (среднеклассовая модель) на claude.ai, Claude Platform API, **Claude Duet** и Amazon Web Services (AWS) Bedrock (`global.anthropic.claude-opus-5-6` и `global.anthropic.claude-sonnet-5-6`).[1][2] Anthropic сделала **Sonnet 5.6** новой моделью по умолчанию для **бесплатного тарифа** claude.ai и представила **Claude 3D Builds**, новый тип артефактов, который использует улучшенное пространственное рассуждение для создания и доработки трёхмерных моделей по текстовым запросам.[1][7]

Вместе с запуском Anthropic объявила праздничную акцию: до двойных лимитов использования для подходящих тарифов Pro, Max, Ultra, Team и корпоративных тарифов с оплатой за места, действующую с 21 декабря 2026 года по 3 января 2027 года до 16:00 по тихоокеанскому времени (PT) (для аккаунтов, созданных до 21 декабря, до 10:00 PT), а также разовый бесплатный сброс использования, который можно активировать до 24 декабря.[1]

## Цены Claude 5.6, хранение данных и изменения API

Стандартные цены API за токены остаются без изменений по сравнению с поколением 5.5, включая полное **контекстное окно на 1 млн токенов** (тарификация по той же ставке за токен сверх 200 тыс. токенов).[3][7] **Claude Opus 5.6** стоит **$4 за миллион входных токенов** и **$20 за миллион выходных токенов**, а **Claude Sonnet 5.6** стоит **$2 за входные** и **$10 за выходные**.[3] Асинхронный **Batch API** даёт **скидку 50%** на входные и выходные токены.[3] Необязательный **быстрый режим (fast mode)** для Opus 5.6 работает до 2,5 раза быстрее и стоит **$8 за входные / $40 за выходные токены на миллион** (доступен в Google Cloud на момент запуска, в нативной Claude Platform появится позже; несовместим с Batch API).[1][3]

Два технических момента миграции важны для разработчиков. Во-первых, в **руководстве по миграции** для `claude-sonnet-5-6` сказано, что мышление нельзя отключить, режим усилия (effort) по умолчанию переходит с `high` на `medium`, а редактирование более ранних реплик диалога по умолчанию возвращает ошибки; также добавлены проверки **сохранённого мышления (preserved thinking)** в более ранних блоках мышления.[4][5] Во-вторых, Anthropic относит **Claude Opus 5.6** к **Covered Model** в соответствии с политикой безопасности от 9 июня 2026 года, что требует **30-дневного хранения** запросов и ответов на всех платформах (потребительские тарифы web, desktop и mobile уже сохраняли данные и не затронуты).[6]

## Бенчмарки и возможности Claude 5.6

В отчёте о бенчмарках, который цитирует AI Times (со ссылкой на Artificial Analysis Intelligence Index, **AAII v5.1**, при максимальном уровне усилия рассуждения), **Claude Opus 5.6** занял первое место с **65 баллами**, опередив Claude Fable 5.2 (62), GPT-6.3 Astra (61) и Opus 5.5 (55).[7] **Claude Sonnet 5.6** вырос на 7 баллов, с 52 у Sonnet 5.5 до **59 баллов**, и сравнялся с Google Gemini 4 Neon.[7] AI Times также сообщил, что Opus 5.6 лидирует в индексе агентов программирования Artificial Analysis (60 баллов против 59 у Gemini 4 Neon и 58 у Opus 5.5), поднял показатель **FrontierPhysics** с 24% до 34% и снизил галлюцинации в **AA-Omniscience** с 50% до 31%, немного уступив Gemini 4 Neon в AutomationBench 1.5 (63% против 71%).[7]

По опубликованным Anthropic таблицам Opus 5.6 набрал **73,0%** в Terminal-Bench 4.1 и **79,3%** в Terminal-Bench-Science 0.1 (с 58,7%, немного выше GPT-6.3 Astra с 78,9%).[1][7] Anthropic отметила, что в Claude Code Opus 5.6 при настройках по умолчанию может стоить примерно на 10% дороже, так как подтягивает в контекст больше инструментов, тогда как Sonnet 5.6 на уровне усилия Low снижает стоимость и при этом превосходит Sonnet 5.5.[1] AI Times добавил, что Sonnet 5.6 обнаружил 94% намеренно внесённых ошибок в тесте на документе из 540 страниц (против 65% у предшественника).[7]

## Меры безопасности Claude 5.6 и неподтверждённые пункты

Опираясь на политическую публикацию от 18 декабря 2026 года, которую подготовил Сэм Макканлиш, соучредитель и ответственный за Responsible Scaling Officer, Anthropic применяет расширенные меры безопасности, блокирующие **исследования предобучения больших языковых моделей (LLM)**, начиная с Opus 5.6. Также с Fable 5.2 внесены корректировки обучения, призванные не допустить существенного опережения возможностей LLM R&D по сравнению с Opus 5.5.[8] Обычная разработка программного обеспечения и машинное обучение без LLM (например, системы рекомендаций или предотвращение мошенничества) не затрагиваются.[8] На момент запуска Anthropic отметила, что меры по кибербезопасности, ограниченным исследованиям ИИ и криптографии, как правило, **перенаправляют некоторые запросы на более раннюю модель**, и признала, что эти меры консервативны и поначалу могут давать ложные срабатывания.[1]

По состоянию на 22 декабря 2026 года прямой доступ к оригинальной статье Artificial Analysis при проверке вернул HTTP 404, поэтому данные AAII v5.1 и сравнения стоимости задач опираются на отчёт AI Times со ссылкой на Artificial Analysis.[7] Частота ложных срабатываний блокировки предобучения LLM на пограничных задачах тонкой настройки или исследований, а также точная дата запуска быстрого режима в нативной Claude Platform остаются неподтверждёнными в цитируемых источниках.[1][8]

## Частые вопросы

### Когда были выпущены Claude Opus 5.6 и Claude Sonnet 5.6?

Anthropic выпустила обе модели одновременно 21 декабря 2026 года на claude.ai, в Claude Platform API, Claude Duet и AWS Bedrock. [1][2]

### Сколько стоят Claude Opus 5.6 и Sonnet 5.6 через API?

Стандартные цены не изменились по сравнению с 5.5: Opus 5.6 стоит $4 за миллион входных токенов и $20 за миллион выходных, а Sonnet 5.6 стоит $2 за входные и $10 за выходные токены во всём контекстном окне на 1 млн токенов. Batch API даёт скидку 50% на входные и выходные токены. [3]

### Какая модель сейчас по умолчанию в бесплатном тарифе claude.ai?

Новой моделью по умолчанию в бесплатном тарифе claude.ai стала Claude Sonnet 5.6. [1]

### Требует ли Claude Opus 5.6 30-дневного хранения данных через API?

Да. Anthropic относит Claude Opus 5.6 к Covered Model в соответствии с политикой безопасности от 9 июня 2026 года, что требует хранения запросов и ответов в течение 30 дней на каждой платформе, где модель доступна. [6]

### Какие меры безопасности исследований ИИ применяются к Opus 5.6?

Начиная с Opus 5.6 Anthropic блокирует исследования предобучения LLM и перенаправляет некоторые запросы в области кибербезопасности, ограниченных исследований ИИ и криптографии на более раннюю модель. Обычное программирование и машинное обучение без LLM не затрагиваются. [1][8]

## Фразы для цитирования

- Anthropic выпустила Claude Opus 5.6 и Claude Sonnet 5.6 21 декабря 2026 года на платформах Anthropic, в Claude Duet и AWS Bedrock. [1][2]
- Стандартные цены API составляют $4/$20 за миллион токенов для Opus 5.6 и $2/$10 для Sonnet 5.6 во всём контекстном окне на 1 млн токенов, при скидке 50% через Batch API. [3]
- Быстрый режим Opus 5.6 работает до 2,5 раза быстрее и стоит $8 за входные и $40 за выходные токены на миллион в Google Cloud. [1]
- По данным AI Times со ссылкой на AAII v5.1, Opus 5.6 набрал 65 баллов (№1), а Sonnet 5.6 набрал 59, сравнявшись с Gemini 4 Neon. [7]
- Claude Opus 5.6 относится к Covered Model и подлежит 30-дневному хранению запросов и ответов по соображениям безопасности на всех платформах. [6]
- Начиная с Opus 5.6 Anthropic применяет меры, блокирующие исследования предобучения LLM, и перенаправляет помеченные запросы в области кибербезопасности, криптографии и исследований ИИ на более раннюю модель. [1][8]

## Хронология

- 2026-06-09: Вступает в силу 30-дневная политика хранения данных Anthropic для Covered Model. [6]
- 2026-12-18: Anthropic объявляет о расширенных мерах, блокирующих исследования предобучения LLM, начиная со следующей модели Opus. [8]
- 2026-12-21: Claude Opus 5.6 и Claude Sonnet 5.6 запускаются на Anthropic, в Claude Duet и AWS Bedrock. [1][2]
- 2027-01-03: Запланировано окончание праздничной акции Anthropic с двойными лимитами использования (16:00 PT). [1]

## Источники

1. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. опубликовано 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (проверено 2026-12-22; tier 3: official site)
2. Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS. AWS Machine Learning Blog. опубликовано 2026-12-21. https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/ (проверено 2026-12-22; tier 3: official site)
3. Pricing - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/about-claude/pricing (проверено 2026-12-22; tier 3: official site)
4. Claude Sonnet 5.6 migration guide - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide (проверено 2026-12-22; tier 3: official site)
5. Preserved thinking - Claude Platform Docs. Anthropic. https://platform.claude.com/docs/en/build-with-claude/preserved-thinking (проверено 2026-12-22; tier 3: official site)
6. Data retention practices for Covered Models. Claude Help Center. https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models (проверено 2026-12-22; tier 3: official site)
7. 앤트로픽, '오퍼스·소네트 5.6' 출시...성능 높이고 가격은 그대로. AI타임스 (AI Times). опубликовано 2026-12-22. https://www.aitimes.com/news/articleView.html?idxno=218726 (проверено 2026-12-22; tier 2: academic or news)
8. Expanding our safeguards on AI research. Anthropic. опубликовано 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (проверено 2026-12-22; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Claude Opus 5.6 и Claude Sonnet 5.6." Версия eb0756a0, 2026-12-22. https://mimirwiki.com/ru/wiki/claude-5-6
---

Canonical page: [https://mimirwiki.com/ru/wiki/claude-5-6](https://mimirwiki.com/ru/wiki/claude-5-6)
