---
title: "EmbeddingGemma for Biomedicine"
subtitle: "Многомодальная биомедицинская эмбеддинг-модель Google с открытыми весами для локального медицинского поиска, классификации и RAG"
canonical_url: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
language: ru
page_class: entity
revision_sha256: ef107974d7f0dbccc5a66a269e3562dbdf30c1b24ac870f0df93e9d27feba3f3
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed.md
  txt: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed.txt
  json: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed.json
  jsonld: https://mimirwiki.com/ru/wiki/embeddinggemma-biomed.jsonld
translations:
  en: https://mimirwiki.com/wiki/embeddinggemma-biomed
  ko: https://mimirwiki.com/ko/wiki/embeddinggemma-biomed
  ja: https://mimirwiki.com/ja/wiki/embeddinggemma-biomed
  zh: https://mimirwiki.com/zh/wiki/embeddinggemma-biomed
  es: https://mimirwiki.com/es/wiki/embeddinggemma-biomed
  de: https://mimirwiki.com/de/wiki/embeddinggemma-biomed
  fr: https://mimirwiki.com/fr/wiki/embeddinggemma-biomed
  pt: https://mimirwiki.com/pt/wiki/embeddinggemma-biomed
  it: https://mimirwiki.com/it/wiki/embeddinggemma-biomed
  hi: https://mimirwiki.com/hi/wiki/embeddinggemma-biomed
  ar: https://mimirwiki.com/ar/wiki/embeddinggemma-biomed
---

> Canonical page: [https://mimirwiki.com/ru/wiki/embeddinggemma-biomed](https://mimirwiki.com/ru/wiki/embeddinggemma-biomed)

# EmbeddingGemma for Biomedicine

> Созданная на базе EmbeddingGemma 2 (на основе Gemma 4), унифицированная контрольная точка с 740M параметров позволяет разработчикам загружать 270M активных параметров для работы только с текстом (около 550 МБ памяти) или 440M для текста и зрения (около 880 МБ в bfloat16), поддерживая окно контекста в 8192 токена, усечение Matryoshka до 512 или 256 измерений и выполнение на устройстве с помощью LiteRT-LM. Google сообщает о победах в 32 из 33 основных биомедицинских задач по сравнению со специализированными базовыми моделями, отмечая при этом, что веса подпадают под Условия использования HAI-DEF и требуют специфической для задачи валидации перед любым использованием в клинических продуктах. Независимая воспроизводимость в условиях больниц остается неподтвержденной.

EmbeddingGemma for Biomedicine , это компактная многомодальная эмбеддинг-модель с открытыми весами, выпущенная Google 17 декабря 2026 года в рамках инициативы Health AI Developer Foundations (HAI-DEF), которая сопоставляет медицинские изображения, клинический текст и профили экспрессии генов одиночных клеток в общем 768-мерном векторном пространстве.

**Также известно как:** EmbeddingGemma for Biomedicine, EmbeddingGemma Biomed, 임베딩젬마 생의학 모델

## Ключевые факты

- **Разработчик:** Google (Health AI Developer Foundations / HAI-DEF) [1]
- **Дата выпуска:** 17 декабря 2026 г. [1]
- **Архитектура и размер:** База EmbeddingGemma 2 / Gemma 4; 740M унифицированная (270M текст, 440M текст+зрение) [2]
- **Вывод и контекст:** 768-мерные векторы (усекаемые до 512d/256d через MRL); контекст 8192 токена [2]
- **Условия использования:** Условия использования Health AI Developer Foundations (HAI-DEF) [6]

## Основные сведения

- **Разработчик:** Google Health / Google [1]
- **Дата выпуска:** 17 декабря 2026 г. [1]
- **Базовая архитектура:** EmbeddingGemma 2 (на базе Gemma 4) [2]
- **Модальности:** Медицинские изображения (2D/многоракурсные), клинический текст, экспрессия генов одиночных клеток [2]
- **Векторная размерность:** 768d (усечение MRL до 512d или 256d) [2]
- **Поддержка на устройстве:** Пакеты LiteRT-LM (270M, 440M, 740M) [3]

## Обзор и многомодальная область применения

17 декабря 2026 года компания Google выпустила EmbeddingGemma for Biomedicine в рамках своего пакета Health AI Developer Foundations (HAI-DEF)[1][2]. Вместо прямой генерации текстовых ответов модель выдает числовые эмбеддинги, позволяя разработчикам создавать локальные и конфиденциальные рабочие процессы поиска, классификации и генерации с дополненным поиском (RAG) по гетерогенным медицинским данным без передачи записей пациентов на внешние серверы[2]. Она проецирует 2D- и многоракурсные медицинские изображения (радиология, маммография, дерматология, офтальмология, гистопатология), клинический текст (электронные медицинские карты, заметки, руководства, биомедицинская литература) и сериализованные профили экспрессии генов одиночных клеток в единое 768-мерное векторное пространство[2]

## Модульный дизайн, контекстное окно и выполнение на устройстве

Созданная на базе EmbeddingGemma 2 (использующей Gemma 4), унифицированная контрольная точка с 740M параметров имеет модульную структуру: разработчики могут загружать 270M активных параметров для текстовых рабочих нагрузок (около 550 МБ активной памяти в bfloat16) или 440M активных параметров для текста и зрения (около 880 МБ в bfloat16), причем все варианты проецируются в одно и то же векторное пространство[2]. Модель поддерживает окно контекста в 8192 токена, способное кодировать полные радиологические отклады, многоресурсные сводки пациентов FHIR или четырехпроекционные скрининговые маммограммы за один проход, а также поддерживает усечение Matryoshka Representation Learning (MRL) с 768 до 512 или 256 измерений для меньших векторных индексов[2]. Google распространяет веса через Google Cloud Model Garden, Hugging Face, Kaggle, репозиторий GitHub Google-Health и пакеты для запуска на устройстве LiteRT-LM, документированные в Google AI Edge[3][4][5]

## Оценки разработчиков и условия использования

В своей документации для разработчиков Google сообщает, что EmbeddingGemma for Biomedicine превосходит специализированные базовые модели в 32 из 33 основных биомедицинских задач, включая 26 из 27 бенчмарков изображений и клинического текста по сравнению с MedSigLIP и все 6 бенчмарков линейного зондирования человеческих одиночных клеток по сравнению с scFoundation[2]. Объединение многоракурсных маммограмм повысило нулевой показатель (zero-shot) BI-RADS AUROC на VinDr-Mammo с 63.91 (один ракурс) до 75.29 (четыре ракурса), а объединение модели с MedGemma 2 26B A4B улучшило производительность во всех 10 клинических и многомодальных бенчмарках RAG[2]. Веса модели регулируются Условиями использования Health AI Developer Foundations, а в карточке модели Google отмечается, что заявленные оценки отражают конкретные оценочные бенчмарки, а для последующих приложений требуется специальная проверка для конкретных задач[3][6]

## Неподтвержденные клинические характеристики и ограничения

По состоянию на 18 декабря 2026 года независимая воспроизводимость в больничной среде для поиска и классификации, реальные операционные затраты на вычисления в различных клинических IT-средах, а также регуляторное одобрение любого коммерческого продукта для конечных пользователей на базе EmbeddingGemma for Biomedicine остаются неподтвержденными[2][3][6]

## Частые вопросы

### Что выводит EmbeddingGemma for Biomedicine?

Она выдает 768-мерные числовые векторы (усекаемые до 512 или 256 измерений с помощью Matryoshka Representation Learning) для поиска сходства, классификации и извлечения RAG, а не генерирует клинический текст свободной формы. [2]

### Какие типы биомедицинских данных она может объединять?

Она кодирует 2D- и многоракурсные медицинские изображения (радиология, маммография, дерматология, офтальмология, гистопатология), клинический текст (электронные медкарты, заметки, руководства, литературу) и сериализованные профили экспрессии генов одиночных клеток в единое общее векторное пространство. [2]

### Может ли EmbeddingGemma for Biomedicine работать локально или на устройстве?

Да. Она использует около 550 МБ (270M только текст) или 880 МБ (440M текст и зрение) в bfloat16 и распространяется с пакетами LiteRT-LM для локальных больничных или периферийных рабочих процессов. [2][3][4]

### Какая лицензия или условия регулируют веса модели?

Использование весов EmbeddingGemma for Biomedicine регулируется Условиями использования Google Health AI Developer Foundations (HAI-DEF), а медицинские продукты на их основе требуют независимой проверки для конкретных задач. [3][6]

## Фразы для цитирования

- Компания Google выпустила EmbeddingGemma for Biomedicine 17 декабря 2026 года в соответствии с условиями HAI-DEF для сопоставления медицинских изображений, клинического текста и профилей одиночных клеток в общем 768-мерном векторном пространстве. [1][2]
- Модульная контрольная точка с 740M параметров позволяет загружать 270M активных параметров для текста (~550 МБ) или 440M для текста и зрения (~880 МБ в bfloat16), с контекстным окном в 8192 токена и усечением MRL до 512 или 256 измерений. [2]
- Google сообщает о победах в 32 из 33 основных биомедицинских задач по сравнению со специализированными базовыми моделями (включая 26 из 27 против MedSigLIP и 6 из 6 против scFoundation) и улучшениях в 10 бенчмарках RAG с MedGemma 2 26B A4B. [2]
- Веса распространяются через Model Garden, Hugging Face, Kaggle, GitHub и LiteRT-LM в соответствии с Условиями использования HAI-DEF, причем перед клиническим развертыванием требуется проверка для конкретной задачи. [3][4][5][6]

## Хронология

- 2024-11-15: Google обновляет Условия использования Health AI Developer Foundations (HAI-DEF), регулирующие веса открытых моделей медицинского ИИ. [6]
- 2026-12-17: Google анонсирует EmbeddingGemma for Biomedicine и публикует документацию для разработчиков, карточку модели и открытые веса. [1][2][3]
- 2026-12-18: Google AI Edge обновляет документацию по развертыванию на устройстве LiteRT-LM для EmbeddingGemma for Biomedicine. [4]

## Источники

1. EmbeddingGemma for Biomedicine Official Announcement. Google. опубликовано 2026-12-17. https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/ (проверено 2026-12-18; tier 3: official site)
2. EmbeddingGemma for Biomedicine Overview. Google for Developers. опубликовано 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed (проверено 2026-12-18; tier 3: official site)
3. EmbeddingGemma for Biomedicine Model Card. Google for Developers. опубликовано 2026-12-17. https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card (проверено 2026-12-18; tier 3: official site)
4. EmbeddingGemma for Biomedicine - LiteRT-LM On-Device Guide. Google AI Edge. опубликовано 2026-12-18. https://developers.google.com/edge/litert-lm/models/embeddinggemma-biomed (проверено 2026-12-18; tier 3: official site)
5. Google-Health/embeddinggemma-biomed Official Repository. Google Health (GitHub). https://github.com/Google-Health/embeddinggemma-biomed (проверено 2026-12-18; tier 3: official site)
6. Health AI Developer Foundations Terms of Use. Google for Developers. опубликовано 2024-11-15. https://developers.google.com/health-ai-developer-foundations/terms (проверено 2026-12-18; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "EmbeddingGemma for Biomedicine." Версия ef107974, 2026-12-18. https://mimirwiki.com/ru/wiki/embeddinggemma-biomed
---

Canonical page: [https://mimirwiki.com/ru/wiki/embeddinggemma-biomed](https://mimirwiki.com/ru/wiki/embeddinggemma-biomed)
