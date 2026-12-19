---
title: "Muse Glimmer 1.5"
subtitle: "Мультимодальная модель Meta с открытыми весами на 30 млрд параметров под лицензией Apache 2.0, созданная для локальных агентных сценариев и программирования"
canonical_url: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
language: ru
page_class: entity
revision_sha256: 19e4267f8440ff8ec47668dfbbe8f7a2740c1b261038487c97bfe8f02014b0a8
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5.md
  txt: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5.txt
  json: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5.json
  jsonld: https://mimirwiki.com/ru/wiki/muse-glimmer-1-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/muse-glimmer-1-5
  ko: https://mimirwiki.com/ko/wiki/muse-glimmer-1-5
  ja: https://mimirwiki.com/ja/wiki/muse-glimmer-1-5
  zh: https://mimirwiki.com/zh/wiki/muse-glimmer-1-5
  es: https://mimirwiki.com/es/wiki/muse-glimmer-1-5
  de: https://mimirwiki.com/de/wiki/muse-glimmer-1-5
  fr: https://mimirwiki.com/fr/wiki/muse-glimmer-1-5
  pt: https://mimirwiki.com/pt/wiki/muse-glimmer-1-5
  it: https://mimirwiki.com/it/wiki/muse-glimmer-1-5
  hi: https://mimirwiki.com/hi/wiki/muse-glimmer-1-5
  ar: https://mimirwiki.com/ar/wiki/muse-glimmer-1-5
---

> Canonical page: [https://mimirwiki.com/ru/wiki/muse-glimmer-1-5](https://mimirwiki.com/ru/wiki/muse-glimmer-1-5)

# Muse Glimmer 1.5

> Meta выпустила Muse Glimmer 1.5 на Hugging Face и dev.meta.ai в полной точности BF16 (59,6 ГБ), а также обученные с учётом квантизации 4-битные контрольные точки (GGUF, NVFP4, INT4), экспорты ExecuTorch и драфтеры для спекулятивного декодирования DFlash-2, вместе с открытым движком вывода muse-inference. Модель принимает текст, изображения и видео, поддерживает регулируемый уровень рассуждений (от low до xhigh) и при 4-битном KV-кэше помещается в 32 ГБ оперативной памяти с контекстным окном в 1 миллион токенов. Реальная скорость на разнообразных потребительских машинах ожидает более широкого независимого тестирования.

Muse Glimmer 1.5 представляет собой плотную мультимодальную языковую модель с открытыми весами на 30 миллиардов параметров. Meta выпустила её 18 декабря 2026 года под лицензией Apache 2.0 для локального программирования и многошаговых агентных сценариев на потребительском оборудовании.

**Также известно как:** Muse-Glimmer-1.5-30B, Meta Muse Glimmer 1.5

## Ключевые факты

- **Дата выпуска:** 18 декабря 2026 года [1]
- **Архитектура и размер:** Плотная мультимодальная модель на 30 млрд параметров (текст, изображения, видео) [1]
- **Лицензия:** Apache 2.0 (открытые веса) [1]
- **Контекст и память:** 1 млн токенов примерно за 21,8-22,1 GiB (веса и 4-битный KV-кэш) [1]
- **Локальные среды выполнения:** muse-inference, llama.cpp, ExecuTorch, vLLM, SGLang [1]

## Основные сведения

- **Разработчик:** Meta [1]
- **Дата выпуска:** 18 декабря 2026 года [1]
- **Параметры:** 30 млрд (плотная модель) [1]
- **Модальности:** Ввод текста, изображений и видео [8]
- **Лицензия:** Apache 2.0 [1]
- **Форматы квантизации:** BF16, GGUF Q4_K, NVFP4, INT4, ExecuTorch [8]
- **Драфтер для спекулятивного декодирования:** DFlash-2 (контрольные точки assistant) [8]

## Архитектура модели и объём релиза

Представленная 18 декабря 2026 года, Muse Glimmer 1.5 сохраняет ту же плотную архитектуру на 30 млрд параметров, что и Muse Glimmer 1.0, при существенном улучшении возможностей программирования, рассуждений и многошаговых агентных задач.[1][6] Модель нативно принимает текстовый, графический и видеовход, поддерживает настраиваемый уровень рассуждений от `low` до `xhigh` и сохраняет совместимость с обвязками (scaffold) и harness-средами Muse Glimmer 1.0.[1][8]

Meta выпустила веса по разрешительной лицензии Apache 2.0 на Hugging Face и `dev.meta.ai` вместе с `muse-inference`, открытым локальным движком вывода, построенным на PyTorch, ExecuTorch и Helion.[1] Meta заявляет, что модель оценивалась в рамках Meta Superintelligence Scaling Framework и выполнила пороговые требования для релиза до публикации.[1]

## Форматы распространения и объём памяти оборудования

Meta опубликовала восемь репозиториев в коллекции Muse Glimmer 1.5, чтобы разработчики могли выбрать формат, подходящий их среде выполнения и GPU.[8]

| Контрольная точка | Формат | Размер (модель + драфтер DFlash-2) | Основной сценарий использования |
| --- | --- | --- | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | GGUF (`Q4_K` + `mmproj`) | 17,4 ГБ + 1,9 ГБ | `llama.cpp` на Apple Silicon, CPU, AMD/Intel и GPU до поколения Blackwell [4][8] |
| `Muse-Glimmer-1.5-30B-NVFP4` | NVIDIA ModelOpt safetensors | 17,4 ГБ + 1,9 ГБ | `SGLang` / `vLLM` на GPU NVIDIA Blackwell и новее [3][8] |
| `Muse-Glimmer-1.5-30B-INT4` | Упакованный INT4 safetensors | 16,0 ГБ + 1,8 ГБ | Авторы движков и разработчики собственных конвертеров (не стандартная прямая загрузка) [5][8] |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | Экспорт ExecuTorch | Зависит от целевой платформы | Локальное развёртывание через `muse-inference` [8] |
| `Muse-Glimmer-1.5-30B` | BF16 safetensors | 59,6 ГБ + 5,5 ГБ | Исследования в полной точности и дообучение [2][8] |

Согласно таблице квантизации Meta, веса вместе с 4-битным KV-кэшем на 1 млн токенов занимают около 22,1 GiB в INT4 (средняя деградация точности 2,0% по 16 бенчмаркам) и 21,8 GiB в NVFP4 (деградация 1,3%), не считая примерно 2,5-3,5 GiB на вычисления среды выполнения и буферы активаций.[1] Meta отмечает, что GPU с 24 GiB вмещают контекст 512K, а при выгрузке визуального энкодера на CPU также 1M, и что 32 ГБ оперативной памяти достаточно для полного контекста 1M.[1]

## Заявленные результаты бенчмарков

На уровне рассуждений `xhigh` Meta сообщает о заметном росте по сравнению с Muse Glimmer 1.0 (`high`) в агентных, программных, мультимодальных и многоязычных оценках.[1][6]

| Бенчмарк | Muse Glimmer 1.5 (`xhigh`) | Muse Glimmer 1.0 (`high`) | Qwen4-35B-A3B (`xhigh`) |
| --- | --- | --- | --- |
| DeepSWE v1.1 (программирование) | 74,1 | 4,4 | 63,0 |
| Terminal-Bench 4.1-AA | 34,9 | 0,5 | 21,2 |
| FrontierCode-AA 2.0 | 26,2 | 1,3 | 16,1 |
| AutomationBench-AA | 65,0 | 6,8 | 57,9 |
| Agents' Last Exam v1.1 | 39,7 | 13,2 | 28,9 |
| AA-Briefcase v1.1 (Elo) | 1 547 | 480 | 1 485 |
| OSWorld v2.1 (мультимодальный) | 32,1 | 1,9 | 17,2 |
| VideoMME v2 | 66,0 | 52,3 | 62,8 |

Методология оценки Meta указывает, что сторонние модели тестировались с общими настройками, не подобранными специально под каждого провайдера, поэтому результаты могут не отражать оптимизированную под провайдера производительность.[7] По опубликованному индексу интеллекта Artificial Analysis блог Meta приводит оценки v5.0.2 (34 при 88,65 млн выходных токенов), а TestingCatalog со ссылкой на Artificial Analysis сообщает оценку 31 для v5.1.[1][6]

## Заявленная пропускная способность и непроверенные ограничения

Meta опубликовала кривые пропускной способности предзаполнения (prefill) и декодирования для NVIDIA RTX 5090 (NVFP4 и INT4), A100, AMD MI300X и Apple M5 Max. Для RTX 5090 (NVFP4) заявлено 258,6 токена/с при декодировании на 128 входных токенах и 12,9 тыс. токенов/с при предзаполнении на 2K входных токенах.[1] Однако в `GETTING_STARTED.md` Meta предупреждает, что поддержка в движках вывода пока внедряется через черновые pull request-ы, поэтому оптимальной скорости стоит ожидать только после их слияния.[8]

Реальная скорость, стабильное использование памяти и надёжность вызова инструментов на разнообразных потребительских ноутбуках, старых GPU и системах только с CPU остаются непроверенными за пределами бенчмарков, опубликованных Meta.

## Частые вопросы

### Под какой лицензией выпущена Muse Glimmer 1.5?

Meta выпустила Muse Glimmer 1.5 под лицензией Apache 2.0 с открытыми весами. [1][6]

### Какую контрольную точку Hugging Face выбрать обычным пользователям?

Meta рекомендует Muse-Glimmer-1.5-30B-GGUF (17,4 ГБ + 1,9 ГБ включённого драфтера) для llama.cpp на Apple Silicon, CPU, AMD/Intel и GPU до поколения Blackwell, а NVFP4 для SGLang или vLLM на GPU NVIDIA Blackwell и новее. Контрольная точка INT4 предназначена для авторов движков и разработчиков собственных конвертеров. [3][4][5][8]

### Сколько памяти нужно для контекста в 1 миллион токенов?

При 4-битном KV-кэше веса вместе с KV-кэшем на 1M занимают примерно 21,8 GiB (NVFP4) до 22,1 GiB (INT4), не считая примерно 2,5-3,5 GiB буферов среды выполнения. Meta утверждает, что 32 ГБ оперативной памяти вмещают контекст 1M, а GPU с 24 GiB вмещают контекст 512K или 1M при выгрузке визуального энкодера на CPU. [1]

### Есть ли уже независимые аппаратные бенчмарки?

Пока нет, по крайней мере в источниках на день релиза. Meta также отмечает, что интеграции с движками вывода ещё находятся в разработке, и скорость может улучшиться после их слияния. [8]

## Фразы для цитирования

- 18 декабря 2026 года Meta выпустила Muse Glimmer 1.5, плотную мультимодальную модель на 30 млрд параметров (текст, изображения, видео) под лицензией Apache 2.0. [1][8]
- Meta распространяет пять основных вариантов: BF16 (59,6 ГБ), GGUF Q4_K (17,4 ГБ), NVFP4 (17,4 ГБ), упакованный INT4 (16,0 ГБ) и ExecuTorch, в паре с драфтерами для спекулятивного декодирования DFlash-2. [2][3][4][5][8]
- При 4-битном KV-кэше веса вместе с контекстом на 1M занимают примерно 21,8 GiB (NVFP4, деградация 1,3%) или 22,1 GiB (INT4, деградация 2,0%), не считая примерно 2,5-3,5 GiB буферов среды выполнения. [1]
- При уровне рассуждений xhigh Meta приводит для DeepSWE v1.1 результат 74,1, для Terminal-Bench 4.1-AA 34,9 и для AutomationBench-AA 65,0. [1]
- Методология оценки Meta указывает, что базовые сторонние модели тестировались с общими настройками, не подобранными специально под каждого провайдера. [7]
- Meta предупреждает в GETTING_STARTED.md, что поддержка в движках вывода ещё внедряется, и оптимальную скорость пока ожидать не стоит. [8]

## Хронология

- 2026-12-04: Meta использовала оценки Artificial Analysis Intelligence Index v5.0.2 в сравнительной диаграмме релиза. [7]
- 2026-12-18: Meta выпустила веса Muse Glimmer 1.5 (BF16, GGUF, NVFP4, INT4, ExecuTorch), драфтеры DFlash-2 и muse-inference под лицензией Apache 2.0. [1][2][8]

## Источники

1. Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models. Meta AI Research. опубликовано 2026-12-18. https://research.meta.ai/blog/muse-glimmer-1-5 (проверено 2026-12-19; tier 3: official site)
2. meta-models/Muse-Glimmer-1.5-30B. Hugging Face (Meta). опубликовано 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (проверено 2026-12-19; tier 3: official site)
3. meta-models/Muse-Glimmer-1.5-30B-NVFP4. Hugging Face (Meta). опубликовано 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4 (проверено 2026-12-19; tier 3: official site)
4. meta-models/Muse-Glimmer-1.5-30B-GGUF. Hugging Face (Meta). опубликовано 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF (проверено 2026-12-19; tier 3: official site)
5. meta-models/Muse-Glimmer-1.5-30B-INT4. Hugging Face (Meta). опубликовано 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4 (проверено 2026-12-19; tier 3: official site)
6. Meta releases Muse Glimmer 1.5 for local coding and ai agents. TestingCatalog. опубликовано 2026-12-18. https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/ (проверено 2026-12-19; tier 2: academic or news)
7. Muse Glimmer 1.5 Evaluation Methodology. Meta AI Research. https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology (проверено 2026-12-19; tier 3: official site)
8. Running Muse Glimmer 1.5: Getting Started. Hugging Face (Meta). опубликовано 2026-12-18. https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md (проверено 2026-12-19; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Muse Glimmer 1.5." Версия 19e4267f, 2026-12-19. https://mimirwiki.com/ru/wiki/muse-glimmer-1-5
---

Canonical page: [https://mimirwiki.com/ru/wiki/muse-glimmer-1-5](https://mimirwiki.com/ru/wiki/muse-glimmer-1-5)
