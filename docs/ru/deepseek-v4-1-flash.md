---
title: "DeepSeek-V4.1-Flash"
subtitle: "Семейство мультимодальных MoE-моделей DeepSeek с открытыми весами, обновлённое до DeepSeek-V4.1-Flash-1214 14 декабря 2026 года"
canonical_url: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
language: ru
page_class: entity
revision_sha256: 117706f653bb7b8c2cfa13f3d3aaf8a2ee16d4ffb8d0c920b96f4a7fa500cb16
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Выпущенная 10 сентября 2026 года (552B базовых и 196B Engram-параметров, окно контекста 1M токенов) и обновлённая в октябре до чекпойнта 1017, модель DeepSeek-V4.1-Flash 14 декабря 2026 года была обновлена до DeepSeek-V4.1-Flash-1214 в веб-версии, приложении и API с сохранением имени deepseek-flash и прежних тарифов. Релиз 1214 под лицензией MIT улучшает длительное управление компьютером и параллельный вызов инструментов и набирает 83.3 на офлайн-подмножестве из 82 задач OSWorld V2.1.

DeepSeek-V4.1-Flash это семейство мультимодальных моделей Mixture-of-Experts (MoE) с открытыми весами, выпущенное компанией DeepSeek под лицензией MIT для текстовых и визуальных входных данных и доступное по API под именем deepseek-flash.

**Также известно как:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Ключевые факты

- **Разработчик:** DeepSeek [1]
- **Последний чекпойнт:** DeepSeek-V4.1-Flash-1214 (14 дек 2026) (на 2026-12-15) [1]
- **Имя API и тарифы:** deepseek-flash (без изменений после обновления 14 дек) (на 2026-12-15) [2]
- **Архитектура:** 552B базовых + 196B Engram (748B всего), MoE [7]
- **Лицензия и контекст:** Лицензия MIT / контекст 1M, макс. вывод 384K (на 2026-12-15) [4]

## Основные сведения

- **Семейство моделей:** DeepSeek-V4.1-Flash [1]
- **Категория:** Мультимодальная языковая модель MoE [4]
- **Лицензия:** MIT (открытые веса на Hugging Face) [5]
- **Имя модели в API:** deepseek-flash (указывает на 1214) [4]
- **Текущая версия:** DeepSeek-V4.1-Flash-1214 (14 дек 2026) [2]
- **Предыдущая версия:** DeepSeek-V4.1-Flash-1017 (17 окт 2026) [2]
- **Технический отчёт:** arXiv:2609.19969 (17 сентября 2026) [7]
- **Оборудование для обучения:** Совместное обучение на GPU NVIDIA и Ascend 950DT [2]

## Архитектура и распределение параметров DeepSeek-V4.1-Flash

Компания DeepSeek представила DeepSeek-V4.1-Flash 10 сентября 2026 года как мультимодальную модель Mixture-of-Experts (MoE) со встроенной поддержкой изображений, затем 17 сентября 2026 года опубликовала технический отчёт (arXiv:2609.19969), а 17 октября 2026 года выпустила чекпойнт 1017.[1][7] В отчёте указаны **552 миллиарда базовых параметров** и **196 миллиардов параметров Engram** (всего 748 миллиардов), окно контекста в 1 миллион токенов и до 384K выходных токенов через размещённый API.[4][7]

В начале декабря 2026 года компания Axel Labs также продемонстрировала запуск весов 1017 (748B суммарных параметров в исходной точности FP8 + MXFP4) на одной видеокарте RTX 4090 с 24 ГБ памяти в паре с процессором AMD EPYC 9534 и 468.1 GiB резидентной оперативной памяти хоста.[8]

## Обновление DeepSeek-V4.1-Flash-1214, бенчмарки и управление компьютером

14 декабря 2026 года DeepSeek заменила версию 1017 на `DeepSeek-V4.1-Flash-1214` в веб-интерфейсе, приложении и API, отметив, что модель обучалась совместно на GPU NVIDIA и Ascend 950DT и опубликована на Hugging Face под лицензией MIT.[1][2][5] Пользователи API продолжают обращаться к `deepseek-flash` по прежним ценам с поддержкой режима рассуждений (по умолчанию) и обычного режима, зрения и вызовов инструментов.[2][4][6]

| Бенчмарк (данные компании) | DeepSeek-V4.1-Flash-1214 | Условия тестирования | Источник |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Результаты агента программирования в среде Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | Журнал изменений DeepSeek от 14 декабря | [2] |
| SWE-sweep | 13.1 | Результаты агента программирования в среде Claude Code | [2] |
| OSWorld V2.1 | 83.3 | Официальное офлайн-подмножество (82 задачи, без интернета) | [2] |
| THU-ResearchMath | 65.7 | Закрытый набор из 65 задач Университета Цинхуа | [2] |

В DeepSeek заявили, что `1214` сокращает общее время выполнения за счёт параллельного вызова инструментов при сопоставимой длине ответа и усиливает длительное управление компьютером.[1][2] Руководство DeepSeek по управлению компьютером явно разделяет анализ экрана и планирование действий модели и внешний агентный фреймворк с локальным исполнителем, который хранит разрешения и выполняет реальные действия на рабочем столе.[1][3]

## Открытые веса и доступ к API DeepSeek-V4.1-Flash

Разработчики могут самостоятельно развернуть веса `deepseek-ai/DeepSeek-V4.1-Flash-1214` с Hugging Face под лицензией MIT или вызывать размещённую точку `deepseek-flash` в форматах, совместимых с OpenAI (`https://api.deepseek.com`) или Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] На странице тарифов DeepSeek для `deepseek-flash` указаны контекст 1M, максимальный вывод 384K, вывод JSON, вызовы инструментов, Responses API и поддержка зрения по прежним ценам (от $0.003 в непиковые часы / $0.006 в пиковые часы за 1M входных токенов при попадании в кэш).[4]

## Оговорки к оценке и неподтверждённые данные DeepSeek-V4.1-Flash

Все показатели бенчмарков от 14 декабря 2026 года взяты из собственных заметок к релизу DeepSeek и отражают конкретные тестовые среды или подмножества, включая офлайн-подмножество из 82 задач OSWorld V2.1 (без доступа в интернет) и закрытый математический набор Университета Цинхуа.[2] Сама компания DeepSeek отметила, что хотя 1214 конкурирует с более крупными открытыми моделями, разрыв с ведущими проприетарными моделями сохраняется.[1]

По состоянию на 15 декабря 2026 года независимые сторонние воспроизведения бенчмарков 1214, сравнения на полных наборах тестов с конкурирующими моделями, показатели реальной автоматизации рабочего стола и совместимость со сторонними агентными фреймворками не подтверждены.[2][3]

## Частые вопросы

### Что изменилось в обновлении DeepSeek-V4.1-Flash-1214 от 14 декабря 2026 года?

DeepSeek заменила октябрьский чекпойнт 1017 на DeepSeek-V4.1-Flash-1214 в веб-версии, приложении и API, усилив длительное управление компьютером и параллельные вызовы инструментов при сохранении имени API deepseek-flash и прежних тарифов. [1][2][4]

### Под какой лицензией выпущены веса DeepSeek-V4.1-Flash-1214?

Официальная карточка модели на Hugging Face для deepseek-ai/DeepSeek-V4.1-Flash-1214 указывает лицензию MIT. [5]

### Как оценивался заявленный результат 83.3 в OSWorld V2.1?

В журнале изменений DeepSeek отмечено, что результат 83.3 получен на официальном офлайн-подмножестве из 82 задач без доступа к интернету, а независимое стороннее воспроизведение не подтверждено. [2]

### Может ли DeepSeek-V4.1-Flash-1214 самостоятельно управлять настольным компьютером?

Нет. Руководство DeepSeek по управлению компьютером отделяет анализ экрана и выбор действий моделью от внешнего агентного фреймворка и локальной программы выполнения, которая хранит разрешения и выполняет действия на рабочем столе. [1][3]

## Фразы для цитирования

- 14 декабря 2026 года DeepSeek заменила DeepSeek-V4.1-Flash-1017 на DeepSeek-V4.1-Flash-1214 в веб-версии, приложении и API, сохранив имя API deepseek-flash и тарифы без изменений. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 обучалась совместно на GPU NVIDIA и Ascend 950DT и была опубликована на Hugging Face под лицензией MIT. [2][5]
- DeepSeek сообщила, что 1214 использует параллельные вызовы инструментов для сокращения реального времени задач и набрала 83.3 на офлайн-подмножестве из 82 задач OSWorld V2.1 и 61.1 на Terminal Bench 4.1. [1][2]
- Документация DeepSeek по управлению компьютером разделяет рассуждения модели и внешний агентный фреймворк с локальной программой выполнения, управляющей приложениями рабочего стола. [1][3]
- Технический отчёт arXiv:2609.19969 указывает 552B базовых параметров и 196B параметров Engram (748B всего), а размещённый API поддерживает окно контекста 1M и максимальный вывод 384K. [4][7]

## Хронология

- 2026-09-10: DeepSeek выпускает DeepSeek-V4.1-Flash как мультимодальную MoE-модель под лицензией MIT. [1]
- 2026-09-17: DeepSeek публикует технический отчёт arXiv:2609.19969 с описанием 552B базовых и 196B Engram-параметров и контекста 1M. [7]
- 2026-10-17: DeepSeek выпускает чекпойнт DeepSeek-V4.1-Flash-1017 на Hugging Face и в API. [1][2]
- 2026-12-03: Axel Labs демонстрирует запуск DeepSeek-V4.1-Flash-1017 на одной видеокарте 24 ГБ RTX 4090 и 468.1 GiB серверной ОЗУ. [8]
- 2026-12-14: DeepSeek обновляет веб-версию, приложение и API deepseek-flash до DeepSeek-V4.1-Flash-1214 под лицензией MIT, сохраняя тарифы и улучшая управление компьютером. [1][2][5]

## Источники

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. опубликовано 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (проверено 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. опубликовано 2026-12-14. https://api-docs.deepseek.com/updates/ (проверено 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (проверено 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (проверено 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. опубликовано 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (проверено 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (проверено 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. опубликовано 2026-09-17. https://arxiv.org/html/2609.19969 (проверено 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. опубликовано 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (проверено 2026-12-15; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "DeepSeek-V4.1-Flash." Версия 117706f6, 2026-12-15. https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash](https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash)
