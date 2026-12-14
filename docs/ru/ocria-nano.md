---
title: "OCRia-nano"
subtitle: "Семейство оптимизированных под CPU моделей OCR и разбора макета с открытыми весами от LlamaIndex для LiteParse"
canonical_url: https://mimirwiki.com/ru/wiki/ocria-nano
language: ru
page_class: entity
revision_sha256: 4d5553c210c54917202c2a2b31c804ac171f602281402a5588bb07fd471efb96
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/ocria-nano.md
  txt: https://mimirwiki.com/ru/wiki/ocria-nano.txt
  json: https://mimirwiki.com/ru/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/ru/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  es: https://mimirwiki.com/es/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/ru/wiki/ocria-nano](https://mimirwiki.com/ru/wiki/ocria-nano)

# OCRia-nano

> После публикации статьи об OCRia-nano-1 с 8,1 миллиона параметров 23 ноября 2026 года компания LlamaIndex выпустила OCRia-nano-1.5 10 декабря 2026 года. Конвейер версии 1.5 насчитывает 32 миллиона параметров с переработанными моделями обнаружения текста, распознавания и анализа макета, обеспечивая 26 страниц в секунду в тесте LlamaIndex на 16-ядерном CPU, а открытые веса распространяются на Hugging Face по модифицированной лицензии OpenRAIL.

OCRia-nano это семейство моделей распознавания и разбора документов на базе CPU, разработанное LlamaIndex для локального парсера с открытым исходным кодом LiteParse и позволяющее извлекать текст, таблицы и порядок чтения из отсканированных и нативных документов без серверных GPU.

**Также известно как:** OCRia-nano-1.5, OCRia-nano-1

## Ключевые факты

- **Разработчик:** LlamaIndex [1]
- **Последняя версия:** OCRia-nano-1.5 (10 декабря 2026 года) [1]
- **Размер конвейера (1.5):** 32 миллиона параметров (против 8,1M в v1) [1]
- **Заявленная скорость на CPU:** 26 страниц/с на 16-ядерном CPU (тест разработчика) [1]
- **Лицензия:** Модифицированная лицензия OpenRAIL [4]

## Основные сведения

- **Семейство моделей:** OCRia-nano [3]
- **Разработчик:** LlamaIndex [1]
- **Целевая среда:** Локальный CPU (LiteParse) [5]
- **Дата выхода v1.5:** 10 декабря 2026 года [1]
- **Параметры v1.5:** 32 миллиона всего [1]
- **Лицензия весов:** Модифицированная OpenRAIL [4]

## Назначение и роль внутри LiteParse

OCRia-nano представляет собой легкое семейство моделей разбора документов от LlamaIndex, ориентированное на CPU и предназначенное для локальной работы внутри LiteParse, в отличие от серверных GPU-моделей, таких как OCRia-1.5.[1][2][5] Вместо обработки каждой страницы крупной визуально-языковой моделью на GPU, LiteParse извлекает нативный текст и геометрию PDF там, где они доступны, и вызывает модели OCRia-nano для оптического распознавания символов (OCR), определения структуры таблиц и порядка чтения документа.[5][7]

Разработчики могут вызывать OCRia-nano напрямую с помощью руководств LiteParse и параметров командной строки, описанных в справочнике LiteParse CLI.[2][6]

## Развитие от OCRia-nano-1 к OCRia-nano-1.5

23 ноября 2026 года исследователи LlamaIndex Логан Маркевич и Саймон Суо опубликовали препринт OCRia-nano-1 на arXiv, описав конвейер разбора на CPU с 8,1 миллиона параметров, объединяющий пространственное извлечение LiteParse и совместную модель восстановления таблиц и макета (LayoutNet), показавший 27,8 страниц в секунду на 16 vCPU и 59,2 балла в ParseBench-2.[7]

10 декабря 2026 года LlamaIndex выпустила OCRia-nano-1.5 с перестроенными архитектурами моделей, усиленным обнаружением и распознаванием текста и расширенным обучением на более широком спектре типов документов.[1] Конвейер распознавания документов 1.5 насчитывает в общей сложности 32 миллиона параметров и обрабатывает текст, таблицы и макет в отсканированных документах.[1][2]

## Условия тестирования разработчика и лицензирование

В публикации о выпуске от 10 декабря 2026 года LlamaIndex сообщила о пропускной способности 26 страниц в секунду для OCRia-nano-1.5 в тестовой среде с 16-ядерным CPU.[1] Эта цифра отражает тестовую конфигурацию разработчика на 16-ядерном CPU, а не гарантированную скорость на всех пользовательских или серверных процессорах.[1]

Веса модели размещены на Hugging Face (`llamaindex/OCRia-nano`, обновлено 10 декабря 2026 года) по модифицированной лицензии OpenRAIL, приведенной в файле `LICENSE` репозитория.[3][4]

## Неподтвержденная воспроизводимость на разных процессорах и языках

По состоянию на 14 декабря 2026 года независимыми сторонними тестами не подтверждено, воспроизводит ли OCRia-nano-1.5 заявленную производителем скорость 26 страниц в секунду и точность на различных типах документов, неанглийских языках, зашумленных сканах и других архитектурах CPU.[1][3]

## Частые вопросы

### Какие элементы документа обрабатывает OCRia-nano-1.5?

OCRia-nano-1.5 это CPU-конвейер на 32 миллиона параметров для LiteParse, который извлекает текст, таблицы, а также макет и порядок чтения из отсканированных и нативных документов. [1][2][5]

### При каких условиях была измерена скорость 26 страниц в секунду?

LlamaIndex сообщила о скорости 26 страниц в секунду для OCRia-nano-1.5 в собственном бенчмарке на 16-ядерном CPU, объявленном 10 декабря 2026 года. [1]

### Чем OCRia-nano-1.5 отличается от OCRia-nano-1?

OCRia-nano-1 (статья на arXiv от 23 ноября 2026 года) использовал конвейер на 8,1 миллиона параметров, тогда как в OCRia-nano-1.5 (10 декабря 2026 года) архитектура была перестроена до 32 миллионов параметров с более сильным обнаружением и распознаванием текста. [1][7]

### Какая лицензия распространяется на веса модели OCRia-nano?

Публичные веса модели на Hugging Face (llamaindex/OCRia-nano) распространяются по модифицированной лицензии OpenRAIL. [3][4]

## Фразы для цитирования

- LlamaIndex выпустила OCRia-nano-1.5 10 декабря 2026 года как CPU-конвейер для OCR и разбора макета на 32 миллиона параметров для LiteParse. [1][2][5]
- LlamaIndex сообщила, что OCRia-nano-1.5 обрабатывает 26 страниц в секунду в тесте на 16-ядерном CPU. [1]
- Предыдущая статья об OCRia-nano-1 на arXiv (23 ноября 2026 года) представила CPU-конвейер разбора на 8,1 миллиона параметров, объединяющий LiteParse и LayoutNet. [7]
- Публичные веса OCRia-nano, размещенные на Hugging Face (llamaindex/OCRia-nano), регулируются модифицированной лицензией OpenRAIL. [3][4]

## Хронология

- 2026-11-23: Исследователи LlamaIndex публикуют статью об OCRia-nano-1 на arXiv с описанием CPU-конвейера разбора на 8,1M параметров для LiteParse. [7]
- 2026-12-10: LlamaIndex выпускает OCRia-nano-1.5 (32M параметров, 26 страниц/с на 16-ядерном CPU) и обновляет репозиторий модели на Hugging Face. [1][3]

## Источники

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. опубликовано 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (проверено 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (проверено 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). опубликовано 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (проверено 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (проверено 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (проверено 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (проверено 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. опубликовано 2026-11-23. https://arxiv.org/abs/2611.38018 (проверено 2026-12-14; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "OCRia-nano." Версия 4d5553c2, 2026-12-14. https://mimirwiki.com/ru/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/ru/wiki/ocria-nano](https://mimirwiki.com/ru/wiki/ocria-nano)
