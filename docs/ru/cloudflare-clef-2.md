---
title: "Clef 2 (Cloudflare)"
subtitle: "Мультимодальная модель принятия решений второго поколения с открытыми весами от Cloudflare в Workers AI"
canonical_url: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
language: ru
page_class: entity
revision_sha256: 541b6a04f9cbd412e9fa75a7ceed2b8e814a7d6c1635520b65702e174483ea39
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/ru/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/ru/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/ru/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  es: https://mimirwiki.com/es/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/ru/wiki/cloudflare-clef-2](https://mimirwiki.com/ru/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Выпущенная Cloudflare 11 декабря 2026 года модель Clef 2 построена на базовой архитектуре Qwen4 со смесью экспертов (MoE) и открытыми весами под лицензией Apache 2.0 на Hugging Face. Она использует тот же API System One и тариф 0,24 доллара за миллион входных токенов (без платы за выходные токены), что и модель Clef первого поколения, расширяет мультимодальный ввод с 4 до 32 изображений на запрос при окне контекста в 65 536 токенов и ориентирована на задачи классификации, маршрутизации, вызова инструментов и структурированного рассуждения.

Clef 2 (@cf/cloudflare/clef-2) является мультимодальной моделью принятия решений второго поколения с открытыми весами от Cloudflare, выпущенной 11 декабря 2026 года на платформе Workers AI для оценки текста, JSON и до 32 изображений за один запрос с возвратом типизированных вероятностей по заранее заданным вариантам за один проход.

**Также известно как:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Ключевые факты

- **Разработчик:** Cloudflare [1]
- **Дата выпуска:** 11 декабря 2026 года [1]
- **ID модели в Workers AI:** @cf/cloudflare/clef-2 [2]
- **Архитектура и лицензия:** Qwen4 MoE; открытые веса Apache 2.0 [1]
- **Стоимость в Workers AI:** $0,24 / 1 млн входных токенов ($0 выходные) (на 2026-12-13) [2]

## Основные сведения

- **Разработчик:** Cloudflare [1]
- **ID модели:** @cf/cloudflare/clef-2 [2]
- **Базовая архитектура:** Qwen4 со смесью экспертов (MoE) [1]
- **Лицензия:** Apache 2.0 [3]
- **Окно контекста:** 65 536 токенов [2]
- **Лимит изображений:** До 32 изображений на запрос [1]

## Архитектура модели и выпуск

Компания Cloudflare представила Clef 2 (`@cf/cloudflare/clef-2`) 11 декабря 2026 года вслед за запуском 1 октября 2026 года моделей принятия решений первого поколения Clef и Clef-flash.[1][4] В отличие от диалоговых моделей свободного формата, генерирующих произвольный текст, модель принятия решений принимает состояние (текст, JSON или изображения) вместе со схемой типизированных вопросов и возвращает распределения вероятностей по каждому допустимому варианту за один проход.[2][5]

Clef 2 перешла на базовую архитектуру Qwen4 со смесью экспертов (`qwen4_moe`) и опубликована с открытыми весами на Hugging Face (`Cloudflare/clef-2`) под лицензией Apache 2.0, наряду с размещенным доступом в Cloudflare Workers AI (с нулевым хранением данных) и сторонней маршрутизацией через OpenRouter.[1][2][3][7]

## Мультимодальный ввод, ограничения API и тарификация

Clef 2 использует тот же API моделей принятия решений System One, что и Clef первого поколения, и поддерживает окно контекста объемом 65 536 токенов.[1][2][5] Ее мультимодальные возможности увеличены с 4 изображений в первом поколении Clef до 32 изображений на запрос при оценке общего набора фотографий, страниц документов или снимков экрана, тогда как примечание к выпуску Cloudflare рекомендует ограничение в 12 изображений, если требуются отдельные ответы для каждого изображения.[1][2] API моделей принятия решений поддерживает до 64 вопросов в одном запросе.[5]

В Workers AI стоимость Clef 2 составляет 0,24 доллара за миллион входных токенов без взимания платы за выходные токены.[1][2][6] Изображения приводятся к размерам, кратным 32 пикселям (масштабируются в диапазоне примерно от 65 000 пикселей до 1 мегапикселя), и тарифицируются как патчи 32x32 пикселя плюс 3 граничных токена с ограничением не более 1 024 токенов на изображение.[2]

## Заявленные тесты производительности и скорости

В журнале изменений от 11 декабря 2026 года Cloudflare сообщила, что Clef 2 обычно отвечает примерно за 100 миллисекунд и работает до 2,7 раза быстрее модели Clef первого поколения на длинных входных данных.[1] В опубликованной Cloudflare подборке тестов Clef 2 продемонстрировала рост показателей относительно первого поколения в задачах классификации, рассуждения и вызова инструментов, включая 99,4 по метрике BFCL case exact, 96,7 точности на When2Call (против 72,5), 99,8 на PhishNChips (против 79,4), 91,0 на MMLU-Pro (против 66,0) и 94,9 на MuSR (против 83,8).[1]

Cloudflare также сравнила Clef 2 в отдельных оценках с конкурирующими моделями принятия решений, такими как Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 и Google Gemini Decision 1.[1]

## Границы независимой проверки

Все показатели задержки (типичный отклик ~100 мс, ускорение до 2,7x на длинных входах) и результаты тестов, опубликованные при запуске, получены на собственном наборе оценок Cloudflare.[1] По состоянию на 13 декабря 2026 года независимые сторонние тесты на производственных нагрузках, при разном количестве изображений и реальном объеме трафика не подтверждены, а фактическая точность и задержка зависят от постановки задачи и размера запроса.[1][2]

## Частые вопросы

### Что такое Cloudflare Clef 2?

Clef 2 (@cf/cloudflare/clef-2) представляет собой мультимодальную модель принятия решений второго поколения с открытыми весами от Cloudflare на платформе Workers AI, которая обрабатывает текст, JSON и до 32 изображений и возвращает вероятности вариантов для типизированных вопросов за один проход. [1][2]

### Какую архитектуру и лицензию использует Clef 2?

Clef 2 построена на базовой архитектуре Qwen4 со смесью экспертов (MoE), а ее веса опубликованы на Hugging Face под лицензией Apache 2.0. [1][3]

### Сколько стоит Clef 2 в Cloudflare Workers AI?

По состоянию на 13 декабря 2026 года в Workers AI стоимость Clef 2 составляет 0,24 доллара за миллион входных токенов без платы за выходные токены; входные изображения преобразуются во входные токены с ограничением 1 024 токена на изображение. [2][6]

### Сколько изображений Clef 2 может обработать за один запрос?

Clef 2 принимает до 32 изображений на запрос (против 4 в Clef первого поколения), при этом в примечании к выпуску Cloudflare рекомендуется ограничиваться 12 изображениями на запрос, когда требуются отдельные ответы по каждому изображению. [1][2]

## Фразы для цитирования

- Cloudflare выпустила Clef 2 (@cf/cloudflare/clef-2) 11 декабря 2026 года в Workers AI с открытыми весами под лицензией Apache 2.0 на Hugging Face на основе архитектуры Qwen4 со смесью экспертов. [1][2][3]
- Clef 2 поддерживает окно контекста в 65 536 токенов и до 32 изображений на запрос (при рекомендации 12 изображений для отдельных ответов по каждому изображению), а API моделей принятия решений обрабатывает до 64 вопросов за запрос. [1][2][5]
- Workers AI тарифицирует Clef 2 по ставке 0,24 доллара за миллион входных токенов без платы за выходные токены, ограничивая каждое токенизированное изображение 1 024 входными токенами. [1][2][6]
- В стартовых тестах Cloudflare сообщается о типичной задержке около 100 мс и значительном росте точности по сравнению с Clef первого поколения в задачах When2Call, PhishNChips, MMLU-Pro и MuSR. [1]

## Хронология

- 2026-10-01: Cloudflare представляет в Workers AI модели принятия решений первого поколения с открытыми весами Clef и Clef-flash. [4]
- 2026-12-08: Cloudflare создает репозиторий модели с открытыми весами Cloudflare/clef-2 на Hugging Face под лицензией Apache 2.0. [3]
- 2026-12-11: Cloudflare запускает Clef 2 (@cf/cloudflare/clef-2) в Workers AI с базовой архитектурой Qwen4 MoE, поддержкой 32 изображений и публикацией на OpenRouter. [1][2][7]

## Источники

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. опубликовано 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (проверено 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (проверено 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). опубликовано 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (проверено 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. опубликовано 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (проверено 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. опубликовано 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (проверено 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. опубликовано 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (проверено 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. опубликовано 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (проверено 2026-12-13; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Clef 2 (Cloudflare)." Версия 541b6a04, 2026-12-13. https://mimirwiki.com/ru/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/ru/wiki/cloudflare-clef-2](https://mimirwiki.com/ru/wiki/cloudflare-clef-2)
