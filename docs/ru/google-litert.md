---
title: "Google LiteRT"
subtitle: "Кроссплатформенная среда выполнения Google для ML и генеративного ИИ на устройстве, обновлённая настольными аппаратными ускорителями 17 декабря 2026 года"
canonical_url: https://mimirwiki.com/ru/wiki/google-litert
language: ru
page_class: entity
revision_sha256: e78e7a99c40ccf7e40234c6e2a84c85d223acc623a15f595a1c880d8023cf866
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/google-litert.md
  txt: https://mimirwiki.com/ru/wiki/google-litert.txt
  json: https://mimirwiki.com/ru/wiki/google-litert.json
  jsonld: https://mimirwiki.com/ru/wiki/google-litert.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-litert
  ko: https://mimirwiki.com/ko/wiki/google-litert
  ja: https://mimirwiki.com/ja/wiki/google-litert
  zh: https://mimirwiki.com/zh/wiki/google-litert
  es: https://mimirwiki.com/es/wiki/google-litert
  de: https://mimirwiki.com/de/wiki/google-litert
  fr: https://mimirwiki.com/fr/wiki/google-litert
  pt: https://mimirwiki.com/pt/wiki/google-litert
  it: https://mimirwiki.com/it/wiki/google-litert
  hi: https://mimirwiki.com/hi/wiki/google-litert
  ar: https://mimirwiki.com/ar/wiki/google-litert
---

> Canonical page: [https://mimirwiki.com/ru/wiki/google-litert](https://mimirwiki.com/ru/wiki/google-litert)

# Google LiteRT

> 17 декабря 2026 года Google представила в LiteRT три нативных настольных аппаратных ускорителя для локального запуска Gemma 4: NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI на Apple Neural Engine (macOS) и Intel OpenVINO на NPU Intel (Windows). По внутренним тестам Google, на отдельных устройствах отмечены более быстрые префилл и декодирование при длинном контексте и заметное снижение энергопотребления по сравнению с базовыми путями выполнения. Независимые тесты на разном оборудовании пока не подтвердили, насколько широко применимы эти преимущества.

Google LiteRT  -  среда выполнения для машинного обучения и генеративного ИИ на устройстве, разработанная Google AI Edge для высокопроизводительного развёртывания на мобильных, настольных и периферийных платформах.

**Также известно как:** LiteRT, LiteRT-LM, Google AI Edge LiteRT

## Ключевые факты

- **Разработчик:** Google AI Edge [4]
- **Дата обновления для настольных систем:** 17 декабря 2026 года [1]
- **Новые бэкенды:** NVIDIA TensorRT RTX, Apple Core AI, Intel OpenVINO [1]
- **Демонстрационные модели:** Gemma 4 26B-A4B, Gemma 4 E2B, Gemma 4 12B [1]
- **Исходные репозитории:** github.com/google-ai-edge/LiteRT и LiteRT-LM [6]

## Основные сведения

- **Разработчик:** Google AI Edge [4]
- **Категория:** Среда вывода ML и генеративного ИИ на устройстве [6]
- **Компаньон для LLM:** LiteRT-LM [7]
- **Настольные бэкенды (декабрь 2026):** TensorRT RTX 1.7, Core AI, OpenVINO [1]
- **Целевые ОС:** Windows, Linux, macOS, мобильные и периферийные устройства [1]
- **Оговорка о бенчмарках:** Внутренние запуски Google (декабрь 2026); зависит от нагрузки [1]

## Что делают LiteRT и LiteRT-LM

LiteRT  -  среда выполнения Google для запуска моделей машинного обучения и генеративного ИИ на периферийных платформах. Она предоставляет переносимый API, который избавляет от написания специфичного для вендора кода компиляции.[1][6] Помимо общей документации по среде выполнения, Google поддерживает LiteRT-LM специально для локального запуска больших языковых моделей.[7]

17 декабря 2026 года Google объявила о нативных настольных аппаратных ускорителях, созданных совместно с NVIDIA, Apple и Intel, для ускорения локального выполнения открытых моделей Gemma 4 на GPU и NPU.[1]

## Три настольных бэкенда, представленных 17 декабря 2026 года

| Бэкенд | ОС / целевое оборудование | Протестированная модель Gemma 4 | Заявленный внутренний результат Google |
| --- | --- | --- | --- |
| NVIDIA TensorRT RTX 1.7 | Windows и Linux (GPU RTX, например RTX 5080 / RTX Spark) | Gemma 4 26B-A4B (MoE) | Префилл 64k: 7 157 ток/с (в 1,6 раза быстрее llama.cpp; TTFT с 15,1 с до 9,0 с); декодирование 159,8 ток/с (в 1,4 раза быстрее, +48%) [1] |
| Apple Core AI (ANE) | macOS (Neural Engine MacBook Pro M4 Pro) | Gemma 4 E2B | Суммаризация в 1,5 раза быстрее при энергопотреблении в 13,2 раза меньше (примерно на 92%) по сравнению с бэкендом GPU LiteRT по умолчанию [1][2] |
| Intel OpenVINO toolkit | Windows (NPU Core Ultra Series 3, например 386H) | Gemma 4 12B | Декодирование примерно в 1,3 раза быстрее при примерно вдвое меньшей энергии декодирования на токен SoC по сравнению со встроенным GPU (WebGPU) [1] |

Каждый бэкенд нацелен на отдельный класс устройств и вариант модели, компилируя или специализируя модели при первой загрузке и кэшируя их локально.[1]

## Заметки о длинном контексте, памяти и переносимости

Для Gemma 4 26B-A4B на NVIDIA GeForce RTX 5080 с 16 ГБ VRAM Google отметила, что веса экспертов занимают примерно 11,6 ГБ, поэтому LiteRT хранит KV-кэши в VRAM, а переполнение весов передаёт через память, отображённую на хост CUDA (host-mapped memory). Это позволяет работать с контекстом до 256k (для 128k и 256k требуется не менее 20 GiB свободной системной памяти).[1] На Microsoft Surface Laptop Ultra с NVIDIA RTX Spark при контексте 32k Google сообщила о префилле 3 687 ток/с (время до первого токена сократилось на 42%, с 14,8 с до 8,6 с) и декодировании 72,7 ток/с.[1]

Google также отметила, что TensorRT RTX доступен как бэкенд, который можно включить по выбору пользователя (opt-in) в наборе инструментов для агентов-программистов Antigravity SDK, а также в отдельных руководствах по интеграции для Windows и Linux.[1]

## Объём бенчмарков и непроверенные факторы

Все данные об ускорении и энергоэффективности, опубликованные 17 декабря 2026 года, получены во внутренних бенчмарках Google на конкретном оборудовании, при настройках плана электропитания Windows 11, определённом квантовании и прогретом кэше (например, LiteRT-LM TensorRT RTX 1.7 с блочным INT4 QAT в сравнении с llama.cpp v1.1.1 с Unsloth QAT UD-Q4_K_XL без драфтера MTP).[1] Сохраняется ли подобный эффект на других GPU, драйверах, операционных системах и нагрузках, а также при холодном кэше, пока не подтверждено до появления более широких независимых бенчмарков.

## Частые вопросы

### Какие настольные ускорители Google добавила в LiteRT в декабре 2026 года?

Google добавила NVIDIA TensorRT RTX (Windows/Linux), Apple Core AI, нацеленный на Apple Neural Engine (macOS), и Intel OpenVINO, нацеленный на NPU Intel Core Ultra Series 3 (Windows). [1]

### Все три бэкенда работают с одной и той же моделью Gemma 4?

Нет. Google продемонстрировала Gemma 4 26B-A4B на NVIDIA TensorRT RTX, Gemma 4 E2B на Apple Core AI/Neural Engine и Gemma 4 12B на Intel OpenVINO/NPU. [1]

### Подтверждены ли независимо ускорение в 1,6 раза и снижение энергопотребления в 13,2 раза?

Нет. Эти цифры получены во внутренних бенчмарках Google за декабрь 2026 года с использованием конкретных моделей, форматов квантования, настроек электропитания и оборудования. Результаты зависят от нагрузки и устройства. [1]

### Сколько системной памяти нужно для контекста 256k на RTX 5080?

В сноске к бенчмарку Google указано, что для запуска контекста 128k и 256k на RTX 5080 с 16 ГБ VRAM требуется не менее 20 GiB свободной системной памяти. [1]

## Фразы для цитирования

- Google LiteRT  -  среда выполнения для ML и генеративного ИИ на устройстве, которую дополняет LiteRT-LM для локального развёртывания LLM. [6][7]
- 17 декабря 2026 года Google объявила о бэкендах-ускорителях для настольных систем в LiteRT: NVIDIA TensorRT RTX, Apple Core AI и Intel OpenVINO. [1]
- В проведённом Google внутреннем тесте с контекстом 64k на RTX 5080 для Gemma 4 26B-A4B TensorRT RTX 1.7 достиг 7 157 ток/с при префилле (TTFT 9,0 с против 15,1 с у llama.cpp) и 159,8 ток/с при декодировании (+48%). [1]
- На MacBook Pro с M4 Pro Google сообщила, что Gemma 4 E2B на Apple Neural Engine через Core AI работает в 1,5 раза быстрее и расходует в 13,2 раза меньше энергии, чем бэкенд GPU LiteRT по умолчанию. [1][2]
- На NPU Intel Core Ultra 9 386H через OpenVINO Google сообщила, что Gemma 4 12B декодирует примерно в 1,3 раза быстрее при примерно вдвое меньшей энергии декодирования на токен SoC по сравнению со встроенным GPU (WebGPU). [1]
- Google отметила, что все настольные показатели за декабрь 2026 года отражают внутренние бенчмарки в конкретных условиях квантования и прогретого кэша. [1]

## Хронология

- 2026-12-17: Блог Google для разработчиков объявил о ускорителях TensorRT RTX, Apple Core AI и Intel OpenVINO для LiteRT, которые запускают Gemma 4 на настольных системах. [1]
- 2026-12-18: Отраслевые издания осветили заявленную задержку на RTX 5080 и снижение энергопотребления на Neural Engine M4 Pro. [2]

## Источники

1. Run Gemma 4 faster on desktop with new LiteRT accelerators. Google Developers Blog. опубликовано 2026-12-17. https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/ (проверено 2026-12-19; tier 3: official site)
2. Google says Gemma 4 skips the MacBook Pro GPU and summarizes with 92% less energy. MACCUS. опубликовано 2026-12-18. https://maccus.fr/en/gemma-4-litert-accelerators/ (проверено 2026-12-19; tier 2: academic or news)
3. Getting started with LiteRT | Google AI Edge. Google for Developers. https://developers.google.com/edge/litert/overview (проверено 2026-12-19; tier 3: official site)
4. LiteRT: High-Performance On-Device Machine Learning Framework. Google for Developers. https://developers.google.com/edge/litert (проверено 2026-12-19; tier 3: official site)
5. LLM inference on the Raspberry Pi 5 (LiteRT-LM slides). Igalia. https://www.igalia.com/downloads/slides/JoseMariaCasanovaCrespo-LLMinferenceontheRaspberryPi5.pdf (проверено 2026-12-19; tier 2: academic or news)
6. google-ai-edge/LiteRT README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT/main/README.md (проверено 2026-12-19; tier 3: official site)
7. google-ai-edge/LiteRT-LM README. GitHub (Google AI Edge). https://raw.githubusercontent.com/google-ai-edge/LiteRT-LM/main/README.md (проверено 2026-12-19; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Google LiteRT." Версия e78e7a99, 2026-12-19. https://mimirwiki.com/ru/wiki/google-litert
---

Canonical page: [https://mimirwiki.com/ru/wiki/google-litert](https://mimirwiki.com/ru/wiki/google-litert)
