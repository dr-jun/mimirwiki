---
title: "Perplexity Guardian 1 Decider"
subtitle: "Модель принятия решений в сфере кибербезопасности, которая оценивает журналы и сессии ИИ-агентов на предмет нарушений политик"
canonical_url: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
language: ru
page_class: entity
revision_sha256: fe1b565bb0e05c7bf3be89b2e38c10ec911f4880fb4419361a045c8e3c959d0b
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider.md
  txt: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider.txt
  json: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider.json
  jsonld: https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-guardian-1-decider
  ko: https://mimirwiki.com/ko/wiki/perplexity-guardian-1-decider
  ja: https://mimirwiki.com/ja/wiki/perplexity-guardian-1-decider
  zh: https://mimirwiki.com/zh/wiki/perplexity-guardian-1-decider
  es: https://mimirwiki.com/es/wiki/perplexity-guardian-1-decider
  de: https://mimirwiki.com/de/wiki/perplexity-guardian-1-decider
  fr: https://mimirwiki.com/fr/wiki/perplexity-guardian-1-decider
  pt: https://mimirwiki.com/pt/wiki/perplexity-guardian-1-decider
  it: https://mimirwiki.com/it/wiki/perplexity-guardian-1-decider
  hi: https://mimirwiki.com/hi/wiki/perplexity-guardian-1-decider
  ar: https://mimirwiki.com/ar/wiki/perplexity-guardian-1-decider
---

> Canonical page: [https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider)

# Perplexity Guardian 1 Decider

> Выпущена в середине декабря 2026 года (журнал изменений API: 15 декабря; публичные анонсы в прессе: 16 декабря), Guardian 1 Decider проверяет журналы, сессии агентов, активность конечных точек, фишинговые сообщения и риски промпт-инъекций в контекстном окне 262 144 токена. Стоимость составляет $0,02 за миллион входных токенов, выходные токены бесплатны. Модель работает через POST /v1/decisions или асинхронный Batch API. По собственным оценкам, AUPRC составляет 0,9229 на внутреннем наборе из 5 463 случаев и 0,8136 в среднем по 48 внешним бенчмаркам. Ни один внешний тестер до выпуска не назван.

Perplexity Guardian 1 Decider (ID модели: guardian-1-decider)  -  модель принятия решений в сфере кибербезопасности, доступная через Decisions API компании Perplexity. Вместо генерации текста она оценивает журналы, сессии ИИ-агентов или недоверенный контент на соответствие политикам, сформулированным на простом английском языке, и возвращает откалиброванные вероятности.

**Также известно как:** guardian-1-decider, guardian-decider-latest, Perplexity Guardian

## Ключевые факты

- **ID модели и алиас:** guardian-1-decider / guardian-decider-latest [1]
- **Даты выпуска API:** 15 дек. 2026 (журнал изменений); 16 дек. (пресса) (на 2026-12-16) [2]
- **Стоимость:** $0,02 за 1 млн входных токенов (выходные бесплатно) [1]
- **Контекстное окно:** 262 144 токена (256K) [1]
- **Оценка на основе SecDetect:** AUPRC 0,9229 (5 463 случая, самооценка) [8]

## Основные сведения

- **Название:** Guardian 1 Decider [1]
- **Разработчик:** Perplexity AI [1]
- **ID модели:** guardian-1-decider [1]
- **Плавающий алиас:** guardian-decider-latest [1]
- **Эндпоинт:** POST /v1/decisions (онлайн и Batch API) [1]
- **Контекстное окно:** 262 144 токена (состояние + 1 вопрос) [1]
- **Типы вопросов:** noul, choice (до 255), score (до 10); locate не поддерживается [1]
- **Стоимость:** $0,02 за 1 млн входных токенов; выход бесплатен [1]

## Обзор и выпуск Perplexity Guardian 1 Decider

Perplexity Guardian 1 Decider  -  первая модель семейства Perplexity Guardian для кибербезопасности, работающая через Decisions API компании Perplexity (`POST /v1/decisions`).[1][8] Журнал изменений API Perplexity указывает поддержку `guardian-1-decider` с 15 декабря 2026 года, а VentureBeat и TMC Insight сообщают о публичном анонсе Perplexity 16 декабря 2026 года.[2][7][8] В отличие от генеративных чат-моделей, модель принятия решений возвращает типизированные числовые оценки, а не прозу, что позволяет программным конвейерам сравнивать вероятности с фиксированными порогами.[1][3]

Основные задокументированные сценарии охватывают пять задач проверки безопасности: проверка на промпт-инъекции в веб-страницах или выходных данных инструментов; аудит сессий ИИ-агентов на соответствие заявленным политикам; аудит облачных и идентификационных журналов; деревья процессов конечных точек и shell-команды; проверка входящих фишинговых сообщений.[1] Perplexity рекомендует командам, которые используют шлюзы на основе порогов, закреплять `guardian-1-decider`, а не плавающий алиас `guardian-decider-latest`, поскольку распределения вероятностей могут смещаться между версиями.[1] VentureBeat отметил, что среди шести релизов ИИ-безопасности, рассмотренных в конце 2026 года, Guardian был единственным, доступным через самообслуживаемый API.[7]

## API, стоимость и развертывание Perplexity Guardian 1 Decider

Guardian 1 Decider принимает строки, JSON-объекты или массивы в качестве `state`, включая изображения, с контекстным окном **262 144 токена (256K)**, которое охватывает состояние и один вопрос; запросы сверх этого лимита завершаются ошибкой HTTP 400.[1] Поддерживаемые форматы вопросов: `noul` (вероятность ответа «да/нет» от 0 до 1), `choice` (до 255 вариантов) и `score` (до 10 упорядоченных уровней).[1][3] Вопросы извлечения фрагментов `locate` не поддерживаются: при таком запросе возвращается HTTP 400 с сообщением "Locate is not enabled for this model".[1][2] Онлайн-вызовы принимают `mode: "web_grounding"`, при этом применимы стандартные шаблоны быстрого старта Decision API.[1][4]

Размещенная стоимость составляет **$0,02 за миллион входных токенов**, выходные токены бесплатны, плата за запрос не взимается; это совпадает с тарифом `pplx-decider-v1.3`.[1][8] Для асинхронных задач, например пакетной обработки журналов или ночного аудита сессий, Batch API принимает JSONL-файлы до 50 000 запросов `/v1/decisions` (768 000 байт на строку без учета встроенных изображений) с целевым сроком выполнения 24 часа. Параметр `mode` в пакетном режиме не поддерживается, задокументированный лимит составляет 10 запросов в секунду.[1][2][5] Для сравнения, локальный инструмент Perplexity для строки меню macOS **Decider for Mac** работает с универсальной моделью на 4B параметров `pplx-decider-flash-v1.2` по адресу `http://127.0.0.1:8080/v1/decisions`, а не с Guardian 1 Decider. При этом `pplx-decider-flash-v1.2` в размещенном API будет выведен из эксплуатации 28 декабря 2026 года.[2][6]

## Бенчмарки Perplexity Guardian 1 Decider и экономика скрининга

В самооценке Perplexity на 5 463 случаях, содержащих 2 342 нарушения политик, Guardian 1 Decider показал **AUPRC 0,9229** (площадь под кривой точности и полноты), опередив `pplx-decider-v1.3` (0,8736) и Jev 1.14 (0,8164).[8] В блоге Perplexity весь набор из 5 463 случаев назывался SecDetect, однако представитель компании сообщил VentureBeat, что он объединяет 4 463 внутренних случая SecDetect и 1 000 случаев BrowseSafe++.[7] При ограничении ложноположительных срабатываний 1% Guardian выявил 806 из 2 342 нарушений (34,4%), а при уровне ложноположительных срабатываний 5% выявил 1 759 (75,1%).[7][8] В 48 внешних бенчмарках безопасности, проведенных Perplexity, результаты оказались заметно ближе: Guardian в среднем получил **0,8136 AUPRC**, против 0,8120 у Claude Haiku 5.5 и 0,8063 у Decider v1.3.[7][8]

Perplexity также опубликовала внутренние прогнозы стоимости 30-дневного скрининга на основе почти 11 миллиардов входных токенов и почти 460 000 офлайн-запросов, выполненных с 10 ноября по 3 декабря 2026 года: **$136** для Decider Flash v1.3, **$272** для Guardian 1 Decider и Decider v1.3, **$572** для Jev 1.14, **$1 362** для Claude Haiku 5.5 и **$27 235** для Claude Sonnet 5.5 (без учета затрат на ручную проверку и последующее расследование).[8] Perplexity заявила, что скрининг более 250 000 сессий агентов обойдется примерно в $217, а ее внутренняя сортировка отметила 14 513 вызовов, которые привели к 225 объединенным обновлениям правил обнаружения и сократили объем оповещений по самому шумному правилу на 90%.[8]

## Ограничения и непроверенные данные Perplexity Guardian 1 Decider

Независимые рецензенты указали на пробелы в прозрачности тестирования и управления развертыванием. VentureBeat сообщил, что, хотя представитель Perplexity заявил, что внешние консультанты, партнеры и сотрудничающие организации тестировали Guardian до запуска, Perplexity не назвала ни одного внешнего тестера до выпуска, а для ее внутреннего бенчмарка SecDetect не объявлена дата публикации.[7] TMC Insight также предупредил, что низкая стоимость вывода не учитывает затраты аналитиков на сортировку, и рекомендовал специалистам по безопасности проверять обработку конфиденциальных данных в журналах (таких как токены, пароли и персональные данные) перед передачей производственных журналов в размещенный API.[8]

По состоянию на 21 декабря 2026 года архитектура базовой модели, число параметров, состав обучающих данных и независимые сторонние воспроизведения бенчмарков Perplexity не раскрыты в просмотренной документации и новостных источниках.[1][7][8]

## Частые вопросы

### Что такое Perplexity Guardian 1 Decider?

Это модель принятия решений в сфере кибербезопасности, доступная через Decisions API компании Perplexity (POST /v1/decisions). Она оценивает журналы, сессии ИИ-агентов или недоверенный контент по вопросам «да/нет», выбора или оценки, сформулированным на простом английском языке, и возвращает вероятности, а не сгенерированный текст. [1][3]

### Сколько стоит Guardian 1 Decider и каков его лимит контекста?

Стоимость составляет $0,02 за миллион входных токенов, выходные токены бесплатны, плата за запрос не взимается. Контекстное окно равно 262 144 токенам (256K) и охватывает входное состояние плюс один вопрос. [1]

### Поддерживает ли Guardian 1 Decider вопросы locate или работает ли он в Decider for Mac?

Нет в обоих случаях. Guardian 1 Decider возвращает HTTP 400 на вопросы извлечения фрагментов locate, а Decider for Mac локально запускает отдельную 4B-модель pplx-decider-flash-v1.2, а не Guardian 1 Decider. [1][6]

### Как Guardian 1 Decider показал себя в бенчмарках?

В самостоятельных оценках Perplexity он получил AUPRC 0,9229 на наборе из 5 463 случаев (4 463 SecDetect и 1 000 BrowseSafe++ по данным представителя, которого цитировал VentureBeat) и средний AUPRC 0,8136 по 48 внешним бенчмаркам. Это очень близко к результату Claude Haiku 5.5 (0,8120). [7][8]

### Были ли оценки Guardian 1 Decider независимо проверены?

Нет. По данным VentureBeat на 18 декабря 2026 года, ни один внешний тестер до выпуска и ни одно стороннее воспроизведение не были названы, а дата публичного выпуска SecDetect не объявлена. [7]

## Фразы для цитирования

- Журнал изменений API Perplexity добавил поддержку guardian-1-decider с 15 декабря 2026 года, а VentureBeat и TMC Insight сообщили о его публичном анонсе 16 декабря 2026 года. [2][7][8]
- Guardian 1 Decider стоит $0,02 за миллион входных токенов, выходные токены бесплатны, контекстное окно составляет 262 144 токена. [1]
- Guardian 1 Decider отвечает на вопросы noul, choice (до 255 вариантов) и score (до 10 уровней), а вопросы locate отклоняет с HTTP 400. [1][2]
- На оценке Perplexity из 5 463 случаев (2 342 нарушения) Guardian 1 Decider получил AUPRC 0,9229, выявив 34,4% нарушений при 1% FPR и 75,1% при 5% FPR. [7][8]
- По 48 внешним бенчмаркам безопасности, проведенным Perplexity, Guardian 1 Decider в среднем получил AUPRC 0,8136 против 0,8120 у Claude Haiku 5.5. [7][8]
- Perplexity не назвала ни одного внешнего тестера до выпуска для Guardian 1 Decider, а для SecDetect не объявлена дата публикации. [7]

## Хронология

- 2026-11-10: Начало периода внутренней офлайн-нагрузки скрининга Perplexity (до 3 декабря), использованного для прогнозов стоимости. [8]
- 2026-12-15: Журнал изменений API Perplexity указывает доступность guardian-1-decider в Decisions API. [2]
- 2026-12-16: VentureBeat и TMC Insight сообщают о публичном анонсе Guardian 1 Decider компанией Perplexity. [7][8]
- 2026-12-18: VentureBeat публикует сравнительный обзор шести моделей ИИ-безопасности, отмечая самообслуживаемый API Guardian и неназванных тестеров. [7]
- 2026-12-28: Запланированная дата вывода из эксплуатации размещенной модели pplx-decider-flash-v1.2 (не связана с Guardian 1 Decider). [2]

## Источники

1. Guardian - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/guardian (проверено 2026-12-21; tier 3: official site)
2. Changelog - Perplexity API Documentation. Perplexity AI. опубликовано 2026-12-15. https://docs.perplexity.ai/docs/resources/changelog (проверено 2026-12-21; tier 3: official site)
3. Decisions - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decisions (проверено 2026-12-21; tier 3: official site)
4. Decisions Quickstart - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/quickstart (проверено 2026-12-21; tier 3: official site)
5. Batch API - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/agent-api/batch (проверено 2026-12-21; tier 3: official site)
6. Decider for Mac - Perplexity API Documentation. Perplexity AI. https://docs.perplexity.ai/docs/decisions/decider-for-mac (проверено 2026-12-21; tier 3: official site)
7. Perplexity, Google, Anthropic and others are releasing AI security models. Their testing records reveal gaps buyers need to investigate. VentureBeat. опубликовано 2026-12-18. https://venturebeat.com/security/perplexity-google-anthropic-and-others-are-releasing-ai-security-models-their-testing-records-reveal-gaps-buyers-need-to-investigate (проверено 2026-12-21; tier 2: academic or news)
8. Perplexity Launches Guardian 1 Decider for Security Logs. TMC Insight. опубликовано 2026-12-16. https://insight.tmcnet.com/insight/perplexity-launches-guardian-1-decider-for-security-logs-9d8d8d (проверено 2026-12-21; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Perplexity Guardian 1 Decider." Версия fe1b565b, 2026-12-21. https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider
---

Canonical page: [https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider](https://mimirwiki.com/ru/wiki/perplexity-guardian-1-decider)
