---
title: "Cohere Transcribe 2"
subtitle: "Семейство моделей Cohere для автоматического распознавания речи с открытыми весами, лицензией Apache 2.0 и временными метками для каждого слова"
canonical_url: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
language: ru
page_class: entity
revision_sha256: e68fec42c7030c35e2bfcc5a978ea71590b5e27b919bc45b99ddab1bd0224626
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/ru/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/ru/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/ru/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  es: https://mimirwiki.com/es/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/ru/wiki/cohere-transcribe-2](https://mimirwiki.com/ru/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 выпущено 7 декабря 2026 года под лицензией Apache 2.0 в двух вариантах: базовая модель с 2 млрд параметров (cohere-transcribe-2.0) и Nano с 450 млн параметров (cohere-transcribe-2.0-nano). Обе модели распознают речь на 14 языках, включая корейский, за один проход кодировщика формируют временные метки слов с разрешением 10 мс и поддерживают дословную и очищенную транскрипцию. По данным Cohere, доля ошибок на уровне слов (WER) для английского языка составляет 4,39 % у базовой модели и 5,22 % у Nano.

Cohere Transcribe 2 представляет собой семейство моделей автоматического распознавания речи (ASR) с открытыми весами, выпущенное компанией Cohere 7 декабря 2026 года под лицензией Apache 2.0. В семейство входят базовая модель с 2 млрд параметров (cohere-transcribe-2.0) и компактная модель с 450 млн параметров (cohere-transcribe-2.0-nano). Обе поддерживают 14 языков, включая корейский, автоматически определяют язык и формируют временные метки для каждого слова.

**Также известно как:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Ключевые факты

- **Дата выпуска:** 2026-12-07 [1]
- **Размеры моделей:** 2 млрд параметров (базовая модель) и 450 млн (Nano) [3]
- **Лицензия:** Apache 2.0 [3]
- **Поддерживаемые языки:** 14 языков (включая корейский) [3]
- **Опубликованные показатели WER для английского языка:** 4,39 % (2 млрд параметров) / 5,22 % (Nano) [1]

## Основные сведения

- **Разработчик:** Cohere / Cohere Labs [5]
- **Дата выпуска:** 2026-12-07 [1]
- **Идентификаторы моделей:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Число параметров:** 2 млрд у базовой модели и 450 млн у Nano (около 0,5 млрд в аннотации статьи) [3]
- **Лицензия:** Apache 2.0 (открытые веса и доступ через API) [3]
- **Языки:** 14 языков (EN, KO, JA, ZH, AR и ещё 9 европейских языков и вьетнамский в совокупности) [3]
- **Разрешение временных меток:** 10 мс для каждого слова, без отдельного модуля выравнивания [7]
- **Ограничение размера файла в API:** 25 МБ (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Модели Cohere Transcribe 2 и условия лицензирования

Cohere выпустила Cohere Transcribe 2 7 декабря 2026 года. Компания опубликовала открытые веса на Hugging Face под лицензией Apache 2.0, предоставила доступ к моделям через собственную конечную точку Audio Transcriptions API и предложила выделенные развёртывания в Model Vault.[1][3][4][5][6] Обе модели принимают аудио и возвращают текст, используя общую схему API. `cohere-transcribe-2.0` (2 млрд параметров) предназначена для высокоточной транскрипции совещаний и медиаматериалов, а также речи в шумной обстановке и при записи с удалённого микрофона. `cohere-transcribe-2.0-nano` (450 млн параметров, округлённых до 0,5 млрд в аннотации технической статьи) предназначена для ноутбуков, телефонов, периферийных устройств и задач, требующих высокой пропускной способности.[2][3][7]

## Возможности, языки и ограничения Cohere Transcribe 2

Cohere Transcribe 2 и Transcribe 2 Nano поддерживают 14 языков: английский, французский, немецкий, итальянский, испанский, португальский, греческий, нидерландский, польский, китайский (мандаринский), японский, корейский, вьетнамский и арабский.[3] API принимает аудиофайлы в форматах FLAC, MP3, MPEG, MPGA, OGG и WAV размером до 25 МБ.[3]

По сравнению с моделью первого поколения `cohere-transcribe-03-2026` добавлены временные метки начала и конца каждого слова с разрешением 10 мс, автоматическое определение языка (`language=auto`) и два режима транскрипции. Метки формируются за тот же проход кодировщика без отдельного модуля выравнивания. Дословный режим `verbatim` сохраняет запинки и другие нарушения беглости речи, а режим `clean` удаляет слова-паразиты.[2][7] Выходные блоки кодировщика, отвечающие за временные метки, также позволяют выполнять принудительное выравнивание аудио с заданным текстом как отдельную задачу.[7] Согласно официальной документации Cohere, модели Transcribe предназначены для преобразования речи в текст и не поддерживают диаризацию (разметку речи по говорящим) или перевод речи.[3]

## Опубликованные результаты тестирования и пропускная способность Cohere Transcribe 2

Согласно публикации о выпуске и техническому отчёту Cohere от 7 декабря 2026 года, средняя доля ошибок на уровне слов (WER) у `cohere-transcribe-2.0` составила 4,39 % на семи общедоступных англоязычных наборах данных рейтинга Hugging Face Open ASR Leaderboard. Это на 1,87 процентного пункта ниже показателя `cohere-transcribe-03-2026` (6,26 % WER) и соответствует сокращению числа ошибок на 30 %.[1][2] У `cohere-transcribe-2.0-nano` показатель WER для английского языка составил 5,22 % при примерно вчетверо меньшем числе параметров.[1][2]

Для шести европейских языков в Open ASR Leaderboard компания Cohere сообщила о среднем WER 2,55 % у модели с 2 млрд параметров и 3,77 % у Nano. На FLEURS средний WER модели с 2 млрд параметров по 14 языкам составил 2,99 %.[1] По данным технической статьи Cohere, обработка упакованных аудиокадров кодировщиком в vLLM обеспечила пропускную способность в 4–7 раз выше, чем у других открытых моделей ASR с поддержкой временных меток для каждого слова.[7] Метрики оценки различаются между языками, поэтому по показателям WER для английского нельзя напрямую судить о точности транскрипции корейской речи.[1][3]

## Неподтверждённые характеристики Cohere Transcribe 2 по состоянию на декабрь 2026 года

По состоянию на 8 декабря 2026 года все опубликованные показатели точности распознавания, принудительного выравнивания (FA-Bench) и пропускной способности в vLLM получены из материалов о выпуске и технического отчёта самой Cohere.[1][7] Независимое воспроизведение результатов, точность распознавания корейской речи в реальных условиях эксплуатации с разными микрофонами и в разных предметных областях, а также измеренная задержка при работе Transcribe 2 Nano непосредственно на конкретных потребительских устройствах остаются неподтверждёнными.[1][7]

## Частые вопросы

### Чем Cohere Transcribe 2 отличается от Transcribe 2 Nano?

Cohere Transcribe 2 (cohere-transcribe-2.0) имеет 2 млрд параметров и рассчитана на максимальную точность. По данным Cohere, её WER для английского языка составляет 4,39 %. Transcribe 2 Nano (cohere-transcribe-2.0-nano) имеет 450 млн параметров и предназначена для ноутбуков, телефонов, периферийных устройств и обработки больших объёмов аудио. Её опубликованный WER для английского языка составляет 5,22 %. Обе модели поддерживают одни и те же 14 языков и одинаковые возможности формирования временных меток. [1][2][3]

### Поддерживает ли Cohere Transcribe 2 корейский язык и временные метки для каждого слова?

Да. Базовая модель с 2 млрд параметров и Nano поддерживают 14 языков, включая корейский, и автоматически определяют язык. Обе модели формируют временные метки начала и конца каждого слова с разрешением 10 мс за тот же проход кодировщика. [2][3][7]

### Поддерживает ли Cohere Transcribe 2 диаризацию или перевод речи?

Нет. Согласно официальной документации Cohere, модели Transcribe предназначены для автоматического распознавания речи и не поддерживают диаризацию (разметку речи по говорящим) или перевод речи. [3]

### Можно ли самостоятельно развернуть Cohere Transcribe 2 по открытой лицензии?

Да. Веса cohere-transcribe-2.0 и cohere-transcribe-2.0-nano опубликованы на Hugging Face под лицензией Apache 2.0. Обе модели можно развернуть с помощью vLLM или использовать через API Cohere. [3][5][6][7]

## Фразы для цитирования

- 7 декабря 2026 года Cohere выпустила cohere-transcribe-2.0 (2 млрд параметров) и cohere-transcribe-2.0-nano (450 млн параметров) под лицензией Apache 2.0. [1][3][5][6]
- Обе модели Cohere Transcribe 2 поддерживают 14 языков, включая корейский, автоматически определяют язык, поддерживают дословную и очищенную транскрипцию и формируют временные метки для каждого слова с разрешением 10 мс. [2][3][7]
- По данным Cohere, средний WER на семи англоязычных наборах данных составил 4,39 % у Transcribe 2, 5,22 % у Transcribe 2 Nano и 6,26 % у cohere-transcribe-03-2026. [1][2]
- В технической статье Cohere сообщается, что пропускная способность в vLLM в 4–7 раз выше, чем у конкурирующих открытых моделей ASR с временными метками для каждого слова. Также описана возможность выполнять принудительное выравнивание как отдельную задачу. [7]
- API Cohere Audio Transcriptions принимает файлы в форматах FLAC, MP3, MPEG, MPGA, OGG и WAV размером до 25 МБ. [3]

## Хронология

- 2026-03-01: Cohere выпускает модель распознавания речи первого поколения cohere-transcribe-03-2026 с 2 млрд параметров. [3]
- 2026-07-01: Cohere выпускает cohere-transcribe-arabic-07-2026, версию модели первого поколения, дообученную для арабского языка. [3]
- 2026-12-07: Cohere выпускает Cohere Transcribe 2 (2 млрд параметров) и Transcribe 2 Nano (450 млн параметров) под лицензией Apache 2.0. Обе модели поддерживают временные метки для каждого слова и автоматическое определение языка. Вместе с моделями компания публикует технический отчёт. [1][2][7]

## Источники

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. опубликовано 2026-12-07. https://cohere.com/blog/transcribe-2 (проверено 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. опубликовано 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (проверено 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. опубликовано 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (проверено 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. опубликовано 2026-12-07. https://docs.cohere.com/v2/docs/models (проверено 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). опубликовано 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (проверено 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). опубликовано 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (проверено 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. опубликовано 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (проверено 2026-12-08; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Cohere Transcribe 2." Версия e68fec42, 2026-12-08. https://mimirwiki.com/ru/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/ru/wiki/cohere-transcribe-2](https://mimirwiki.com/ru/wiki/cohere-transcribe-2)
