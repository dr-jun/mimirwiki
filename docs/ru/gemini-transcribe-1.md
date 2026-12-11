---
title: "Gemini Transcribe 1"
subtitle: "Семейство моделей автоматического распознавания речи Google для записанного и потокового аудио"
canonical_url: https://mimirwiki.com/ru/wiki/gemini-transcribe-1
language: ru
page_class: entity
revision_sha256: f2b07ee85ce195ed0d84b83cfd0b8f01434c8121c9960f3ffebf5a7fd35202b4
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/gemini-transcribe-1.md
  txt: https://mimirwiki.com/ru/wiki/gemini-transcribe-1.txt
  json: https://mimirwiki.com/ru/wiki/gemini-transcribe-1.json
  jsonld: https://mimirwiki.com/ru/wiki/gemini-transcribe-1.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-transcribe-1
  ko: https://mimirwiki.com/ko/wiki/gemini-transcribe-1
  ja: https://mimirwiki.com/ja/wiki/gemini-transcribe-1
  zh: https://mimirwiki.com/zh/wiki/gemini-transcribe-1
  es: https://mimirwiki.com/es/wiki/gemini-transcribe-1
  de: https://mimirwiki.com/de/wiki/gemini-transcribe-1
  fr: https://mimirwiki.com/fr/wiki/gemini-transcribe-1
  pt: https://mimirwiki.com/pt/wiki/gemini-transcribe-1
  it: https://mimirwiki.com/it/wiki/gemini-transcribe-1
  hi: https://mimirwiki.com/hi/wiki/gemini-transcribe-1
  ar: https://mimirwiki.com/ar/wiki/gemini-transcribe-1
---

> Canonical page: [https://mimirwiki.com/ru/wiki/gemini-transcribe-1](https://mimirwiki.com/ru/wiki/gemini-transcribe-1)

# Gemini Transcribe 1

> Gemini Transcribe 1 является семейством моделей автоматического распознавания речи (ASR), выпущенным Google 2026-12-10 (17:00 UTC). Оно объединяет Gemini Transcribe 1 для записанного аудио (до 8 часов на вход, временные метки на уровне слов, 93 языка) и Gemini Transcribe Live 1 для потокового аудио в реальном времени (до 10 минут на соединение с возобновлением сеанса, 88 языков). Диаризация дикторов поддерживает до 8 говорящих на коротких фрагментах в пределах задокументированных ограничений.

Gemini Transcribe 1 представляет собой семейство моделей автоматического распознавания речи (ASR), анонсированное Google 2026-12-10 в 17:00 UTC. Gemini Transcribe 1 транскрибирует заранее записанное аудио длительностью до 8 часов на один вход с временными метками на уровне слов, а Gemini Transcribe Live 1 передает промежуточные и итоговые транскрипты для потокового аудио в реальном времени. Модели поддерживают 93 языка для записей и 88 для потокового режима, включая корейский.

**Также известно как:** Gemini Transcribe Live 1, Google Gemini Transcribe 1

## Ключевые факты

- **Разработчик:** Google / Google DeepMind [1]
- **Дата выхода:** 2026-12-10 17:00 UTC (12-11 02:00 KST) [1]
- **Макс. длительность входа:** 8 часов (запись); 10 мин/соединение (Live) (на 2026-12-11) [2]
- **Языковой охват:** 93 (запись) / 88 (Live), включая корейский (на 2026-12-11) [3]

## Основные сведения

- **Семейство моделей:** Gemini Transcribe 1 / Live 1 [1]
- **Разработчик:** Google / Google DeepMind [3]
- **Задача:** Автоматическое распознавание речи (ASR) [1]
- **Анонс:** 2026-12-10 17:00 UTC [1]
- **Лимит для записей:** До 8 часов на один вход (на 2026-12-11) [2]
- **Лимит Live-соединения:** До 10 минут на одно соединение (на 2026-12-11) [2]
- **Поддерживаемые языки:** 93 (запись), 88 (Live) (на 2026-12-11) [3]
- **Каналы распространения:** Google Cloud и Gemini API [7]

## Обзор Gemini Transcribe 1

Gemini Transcribe 1 является семейством моделей автоматического распознавания речи (ASR) компании Google, представленным 2026-12-10 в 17:00 UTC (2026-12-11 в 02:00 KST).[1][7] Семейство включает два специализированных варианта: Gemini Transcribe 1 для заранее записанных аудиофайлов и Gemini Transcribe Live 1 для потокового распознавания речи в реальном времени.[1][7]

Google распространяет модели через Google Cloud и Gemini API, при этом доступность на платформах, идентификаторы моделей, а также тарифы API на входное аудио и выходной текст описываются в отдельной документации.[2][4][7]

## Записанное аудио и диаризация дикторов в Gemini Transcribe 1

Gemini Transcribe 1 обрабатывает одиночные записанные аудиовходы длительностью до 8 часов и формирует временные метки на уровне слов.[2] Согласно карточке модели и документации Google, модель для записей поддерживает 93 языка, включая корейский, хотя часть языков остается экспериментальной.[2][3]

Диаризация дикторов (разделение реплик по говорящим) поддерживает до 8 дикторов только на коротких записях.[1][2][3] В публикации о запуске и карточке модели Google этот предел указан как менее 15 минут, тогда как документация Google Cloud указывает до 15 минут и помечает диаризацию для трех и более дикторов как экспериментальную функцию.[1][2][3]

## Транскрибация в реальном времени в Gemini Transcribe Live 1

Gemini Transcribe Live 1 распознает речь в реальном времени, возвращая как промежуточные, так и окончательные результаты транскрибации по мере речи дикторов.[1][2] Потоковая модель поддерживает 88 языков, включая корейский, при этом часть языков отмечена как экспериментальная.[3]

Документация Google Cloud устанавливает максимальную длительность одного потокового соединения в 10 минут и описывает требования к возобновлению сеанса для более продолжительных сессий в реальном времени.[2]

## Внешняя оценка и неподтвержденная область применения Gemini Transcribe 1

Независимый трекер бенчмарков Artificial Analysis включает Gemini Transcribe 1 в свой рейтинг непотокового распознавания речи и публикует методику оценки speech-to-text, включая рамки тестирования коэффициента ошибок по словам (WER).[5][6]

По состоянию на 2026-12-11 фактическая точность транскрибации по всем языкам, акцентам и условиям телефонии, а также реальные суммы счетов клиентов при различных способах развертывания не могут быть обобщены исключительно на основе эталонных наборов данных или прейскурантных тарифов.[4][6]

## Частые вопросы

### В чем разница между Gemini Transcribe 1 и Gemini Transcribe Live 1?

Gemini Transcribe 1 транскрибирует заранее записанное аудио длительностью до 8 часов на вход с временными метками по словам на 93 языках, тогда как Gemini Transcribe Live 1 обрабатывает потоковое аудио в реальном времени с промежуточными и итоговыми результатами на 88 языках. [1][2][3]

### Какие ограничения действуют для диаризации дикторов в Gemini Transcribe 1?

Диаризация до 8 дикторов применяется только к коротким записям (менее 15 минут в блоге и карточке модели; до 15 минут в документации Google Cloud), а диаризация для трех и более дикторов помечена в документации Cloud как экспериментальная. [1][2][3]

### Как долго может работать потоковое соединение Gemini Transcribe Live 1?

Документация Google Cloud указывает до 10 минут на одно соединение, а также требования к возобновлению сеанса для продолжения работы за пределами этого окна. [2]

### Поддерживает ли Gemini Transcribe 1 корейский язык?

Да. Корейский язык входит в число 93 языков, поддерживаемых Gemini Transcribe 1, и 88 языков, поддерживаемых Gemini Transcribe Live 1, хотя часть поддерживаемых языков имеет экспериментальный статус. [3]

## Фразы для цитирования

- Google анонсировала модели автоматического распознавания речи Gemini Transcribe 1 и Gemini Transcribe Live 1 2026-12-10 в 17:00 UTC. [1][7]
- Gemini Transcribe 1 поддерживает до 8 часов записанного аудио на один вход с временными метками на уровне слов на 93 языках, включая корейский. [2][3]
- Диаризация до 8 дикторов применяется только к коротким фрагментам (менее 15 минут в карточке модели, до 15 минут в документации Cloud), при этом 3 и более дикторов отмечены в документации Cloud как экспериментальная функция. [1][2][3]
- Gemini Transcribe Live 1 возвращает промежуточные и итоговые потоковые транскрипты на 88 языках, а Google Cloud документирует лимит в 10 минут на соединение и правила возобновления сеанса. [2][3]
- Artificial Analysis включает Gemini Transcribe 1 в рейтинг непотокового распознавания речи в соответствии со своей опубликованной методикой оценки ASR. [5][6]

## Хронология

- 2026-12-10: Google анонсирует Gemini Transcribe 1 и Gemini Transcribe Live 1 в 17:00 UTC и обновляет документацию Google Cloud и журнал изменений Gemini API. [1][2][7]

## Источники

1. Gemini Transcribe 1 launch announcement. Google. опубликовано 2026-12-10. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/ (проверено 2026-12-11; tier 3: official site)
2. Gemini Transcribe 1 model documentation. Google Cloud. опубликовано 2026-12-10. https://docs.cloud.google.com/gemini/platform/models/gemini/transcribe-1 (проверено 2026-12-11; tier 3: official site)
3. Gemini Transcribe 1 Model Card. Google DeepMind. https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-Transcribe-1-Model-Card.pdf (проверено 2026-12-11; tier 3: official site)
4. Gemini API Pricing. Google AI Studio. https://aistudio.google.com/docs/pricing.md (проверено 2026-12-11; tier 3: official site)
5. Non-Streaming Speech-to-Text Leaderboard. Artificial Analysis. https://artificialanalysis.ai/speech-to-text/non-streaming (проверено 2026-12-11; tier 2: academic or news)
6. Speech-to-Text Evaluation Methodology. Artificial Analysis. https://artificialanalysis.ai/methodology/speech-to-text (проверено 2026-12-11; tier 2: academic or news)
7. Gemini API Changelog (2026-12-10). Google AI Studio. опубликовано 2026-12-10. https://aistudio.google.com/docs/changelog (проверено 2026-12-11; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Gemini Transcribe 1." Версия f2b07ee8, 2026-12-11. https://mimirwiki.com/ru/wiki/gemini-transcribe-1
---

Canonical page: [https://mimirwiki.com/ru/wiki/gemini-transcribe-1](https://mimirwiki.com/ru/wiki/gemini-transcribe-1)
