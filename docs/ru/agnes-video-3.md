---
title: "Agnes Video 3.0 Preview"
subtitle: "Предварительная модель генерации видео из текста от Agnes AI с выводом видео со звуком в 1080p через API"
canonical_url: https://mimirwiki.com/ru/wiki/agnes-video-3
language: ru
page_class: entity
revision_sha256: 08ae4ff83e9ae3326adbc9a44773db602f35f9ef7ebfb8733bcaea0ffffc93c7
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/agnes-video-3.md
  txt: https://mimirwiki.com/ru/wiki/agnes-video-3.txt
  json: https://mimirwiki.com/ru/wiki/agnes-video-3.json
  jsonld: https://mimirwiki.com/ru/wiki/agnes-video-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/agnes-video-3
  ko: https://mimirwiki.com/ko/wiki/agnes-video-3
  ja: https://mimirwiki.com/ja/wiki/agnes-video-3
  zh: https://mimirwiki.com/zh/wiki/agnes-video-3
  es: https://mimirwiki.com/es/wiki/agnes-video-3
  de: https://mimirwiki.com/de/wiki/agnes-video-3
  fr: https://mimirwiki.com/fr/wiki/agnes-video-3
  pt: https://mimirwiki.com/pt/wiki/agnes-video-3
  it: https://mimirwiki.com/it/wiki/agnes-video-3
  hi: https://mimirwiki.com/hi/wiki/agnes-video-3
  ar: https://mimirwiki.com/ar/wiki/agnes-video-3
---

> Canonical page: [https://mimirwiki.com/ru/wiki/agnes-video-3](https://mimirwiki.com/ru/wiki/agnes-video-3)

# Agnes Video 3.0 Preview

> В декабре 2026 года компания Agnes AI объявила, что модель Agnes Video 3.0 Preview заняла первое место в рейтинге генерации видео из текста Artificial Analysis AA-Video-T2V v2.1 с показателем Эло 1178 по итогам 6362 слепых попарных голосований. Официальная документация API указывает прейскурантную цену генерации видео 1080p из текста на уровне 0,08 доллара США за секунду (4,80 доллара США за минуту), тогда как независимые обзоры разработчиков отмечают такие эксплуатационные ограничения, как асинхронный опрос и лимиты частоты запросов.

Agnes Video 3.0 Preview (идентификатор модели: agnes-video-3.0-preview) - это предварительная модель генерации видео из текста, разработанная Agnes AI, которая создает видео в разрешении 1080p с синхронизированным звуком по текстовым запросам через асинхронный API.

**Также известно как:** agnes-video-3.0-preview, Agnes Video 3.0

## Ключевые факты

- **Разработчик:** Agnes AI [1]
- **ID модели API:** agnes-video-3.0-preview [1]
- **Разрешение и тариф:** 1080p по цене 0,08 USD за секунду [1]
- **Заявленный ранг:** 1-е место в AA-Video-T2V v2.1 (Эло 1178) [2]
- **Модальность:** Текст в видео со звуком [2]

## Основные сведения

- **Название модели:** Agnes Video 3.0 Preview [1]
- **ID модели:** agnes-video-3.0-preview [1]
- **Разработчик:** Agnes AI [1]
- **Формат вывода:** Видео 1080p со звуком (до 15 с) [4]
- **Базовая цена:** 0,08 USD/с (4,80 USD/мин) [1]
- **Анонс:** Декабрь 2026 года [2]

## Возможности модели и спецификация API

Agnes Video 3.0 Preview (идентификатор API `agnes-video-3.0-preview`) является моделью предварительного доступа от Agnes AI для генерации видео со звуком в разрешении 1080p по текстовым подсказкам.[1][2] В официальной документации указана базовая стоимость 0,08 доллара США за секунду (что соответствует 0,40 доллара США за 5-секундный ролик или 4,80 доллара США за минуту), при этом приоритетный доступ предоставляется через кредиты Agent Plan, конвертируемые из базовой цены.[1][4][6]

API работает асинхронно: разработчики отправляют задачу на создание видео из текста и периодически опрашивают статус ее выполнения для получения готового ролика.[1] В материалах релиза Agnes AI указано, что модель генерирует видео со звуком длительностью до 15 секунд, а независимые технические обзоры отмечают, что предварительный API поддерживает только режим генерации видео из текста.[4][5]

## Результат в рейтинге Artificial Analysis

В пресс-релизе от 11 декабря 2026 года, распространенном через PR Newswire, компания Agnes AI заявила, что 9 декабря 2026 года модель Agnes Video 3.0 Preview заняла первое место в рейтинге генерации видео из текста Artificial Analysis AA-Video-T2V v2.1 с рейтингом Эло 1178 на основании 6362 слепых попарных голосований.[2][3] В этом бенчмарке эксперты сравнивают два видео со звуком, созданных по одному и тому же текстовому запросу, не зная названий моделей.[2]

По данным Agnes AI, на момент объявления модель опережала Utopai X и Wan 3.0 на шесть пунктов Эло и заняла первые места в категориях «Освещение и материалы» (Lighting & Materials), «Синхронизация звука» (Audio Synchronization) и в четырех из десяти оцениваемых пользовательских категорий.[2] Поскольку рейтинг Artificial Analysis постоянно обновляется по мере добавления новых моделей и голосов, опубликованные позиции отражают срез на момент измерения.[3]

## Производственные ограничения и отзывы разработчиков

Независимые аналитические обзоры разработчиков, опубликованные 10 и 12 декабря 2026 года, изучили расхождения между позициями в рейтинге и работой API в промышленной эксплуатации.[4][6] В обзорах отмечались незначительные разрывы по Эло в верхней части таблицы, различия позиций по отдельным категориям, ограничения частоты запросов к API (по сообщениям, от 2 до 5 запросов в минуту в зависимости от тарифа), таймауты асинхронного опроса и биллинг с конвертацией кредитов по условиям Agent Plan.[1][4][6]

## Неподтвержденная общедоступность и долгосрочные условия

По состоянию на 13 декабря 2026 года компания Agnes AI не подтвердила независимую воспроизводимость результатов во внешних наборах оценки видео, дату завершения этапа предварительного доступа, а также цены, лимиты запросов и расширение функциональности (например, поддержку генерации видео из изображений) после завершения предварительной фазы.[1][4]

## Частые вопросы

### Что генерирует Agnes Video 3.0 Preview и какова стоимость?

Agnes Video 3.0 Preview генерирует видео 1080p с синхронизированным звуком по текстовым запросам через API agnes-video-3.0-preview по базовой цене 0,08 доллара США за секунду (0,40 доллара США за 5 секунд). [1][4]

### Что измерял рейтинг Artificial Analysis?

Рейтинг AA-Video-T2V v2.1 использует слепые попарные сравнения людьми результатов генерации видео со звуком по тексту. В декабре 2026 года Agnes AI сообщила о рейтинге Эло 1178 на основании 6362 голосов. [2][3]

### Чем условия работы промышленного API отличаются от показателей в рейтинге?

В то время как рейтинг измеряет визуальное и звуковое предпочтение при слепом попарном сравнении, использование API в производстве зависит от асинхронного опроса задач, лимитов частоты запросов, правил начисления кредитов Agent Plan и ограничения исключительно текстовым вводом. [1][4][6]

### Когда Agnes Video 3.0 выйдет из стадии предварительного доступа?

По состоянию на 13 декабря 2026 года Agnes AI не объявляла дату окончания предварительного доступа и не утвердила окончательные тарифы и условия доступности после этого этапа. [1][4]

## Фразы для цитирования

- Agnes Video 3.0 Preview (agnes-video-3.0-preview) является предварительной моделью Agnes AI для генерации видео 1080p из текста со стоимостью 0,08 доллара США за секунду в официальной документации API. [1][4]
- Компания Agnes AI объявила, что Agnes Video 3.0 Preview заняла первое место в рейтинге Artificial Analysis AA-Video-T2V v2.1 с показателем Эло 1178 по итогам 6362 слепых голосований. [2][3]
- В представленном срезе AA-Video-T2V v2.1 модель Agnes Video 3.0 Preview опередила Utopai X и Wan 3.0 на шесть пунктов Эло и заняла первые места в категориях освещения и материалов, а также синхронизации звука. [2]
- Независимые обзоры разработчиков указали, что промышленное использование предполагает асинхронный опрос, лимиты частоты запросов API, конвертацию кредитов Agent Plan и поддержку только режима «текст в видео». [1][4][6]

## Хронология

- 2026-12-09: Agnes AI объявляет о выходе Agnes Video 3.0 Preview на 1-е место в рейтинге генерации видео из текста Artificial Analysis (Эло 1178). [2]
- 2026-12-10: Технологические издания и блоги для разработчиков публикуют разбор параметров API, цены (0,08 доллара/с) и лимитов запросов Agnes Video 3.0 Preview. [5][6]
- 2026-12-11: Agnes AI распространяет пресс-релиз через PR Newswire с подробной разбивкой результатов бенчмарка AA-Video-T2V v2.1 на 6362 голосах. [2]
- 2026-12-12: Nureta публикует независимый анализ тарифов, ограничений и правил модерации контента API Agnes Video 3.0 Preview. [4]

## Источники

1. Agnes Video 3.0 Preview - Agnes-Ai Docs. Agnes AI. https://wiki.agnes-ai.com/en/docs/agnes-video-30-preview (проверено 2026-12-13; tier 3: official site)
2. Agnes Video 3.0 Preview Ranks #1 on the Artificial Analysis Text-to-Video Leaderboard. PR Newswire APAC (Agnes AI). опубликовано 2026-12-11. https://en.prnasia.com/releases/apac/agnes-video-3-0-preview-ranks-1-on-the-artificial-analysis-text-to-video-leaderboard-560292.shtml (проверено 2026-12-13; tier 3: official site)
3. Text-to-Video Leaderboard. Artificial Analysis. https://artificialanalysis.ai/video/leaderboard/text-to-video (проверено 2026-12-13; tier 2: academic or news)
4. Agnes Video 3.0 API: Price, Limits and Content Rules. Nureta Developer. опубликовано 2026-12-12. https://developer.nureta.ai/blog/agnes-video-3-api (проверено 2026-12-13; tier 2: academic or news)
5. Agnes Video 3.0 Preview Release Coverage. ITHome. опубликовано 2026-12-10. https://www.ithome.com/1/039/640.htm (проверено 2026-12-13; tier 2: academic or news)
6. Agnes Video 3.0 Takes #1 in Text-to-Video AI, With 5 API Catches. Developers Codex. опубликовано 2026-12-10. https://developerscodex.com/agnes-video-3-0-preview/ (проверено 2026-12-13; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Agnes Video 3.0 Preview." Версия 08ae4ff8, 2026-12-13. https://mimirwiki.com/ru/wiki/agnes-video-3
---

Canonical page: [https://mimirwiki.com/ru/wiki/agnes-video-3](https://mimirwiki.com/ru/wiki/agnes-video-3)
