---
title: "GCPU"
subtitle: "Открытая среда выполнения, которая запускает планирование задач ИИ-агентов, виртуальные файловые системы и инструменты внутри видеопамяти (VRAM) GPU NVIDIA"
canonical_url: https://mimirwiki.com/ru/wiki/gcpu
language: ru
page_class: entity
revision_sha256: a0096f873562bd30d8ec712c88ea84179140f0739ab49d35b5de01b521dfefcb
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/gcpu.md
  txt: https://mimirwiki.com/ru/wiki/gcpu.txt
  json: https://mimirwiki.com/ru/wiki/gcpu.json
  jsonld: https://mimirwiki.com/ru/wiki/gcpu.jsonld
translations:
  en: https://mimirwiki.com/wiki/gcpu
  ko: https://mimirwiki.com/ko/wiki/gcpu
  ja: https://mimirwiki.com/ja/wiki/gcpu
  zh: https://mimirwiki.com/zh/wiki/gcpu
  es: https://mimirwiki.com/es/wiki/gcpu
  de: https://mimirwiki.com/de/wiki/gcpu
  fr: https://mimirwiki.com/fr/wiki/gcpu
  pt: https://mimirwiki.com/pt/wiki/gcpu
  it: https://mimirwiki.com/it/wiki/gcpu
  hi: https://mimirwiki.com/hi/wiki/gcpu
  ar: https://mimirwiki.com/ar/wiki/gcpu
---

> Canonical page: [https://mimirwiki.com/ru/wiki/gcpu](https://mimirwiki.com/ru/wiki/gcpu)

# GCPU

> Широко освещённая в технических СМИ в середине декабря 2026 года, GCPU хранит рабочие пространства агентов и инструменты в VRAM, чтобы избежать обращений к ЦП хоста. В бенчмарках на A100 заявлено 80 мс TTFT при 16 пользователях (против 193 мс у vLLM) и 0,72 с против 94,0 с за 1000 последовательных ходов с инструментами. Независимые разборы отмечают, что заявление «в 130 раз быстрее» сравнивает постоянную песочницу в VRAM с запуском новой песочницы Linux bwrap на каждом ходу. На задачах Python разрыв сокращается примерно до 3,5x, а на A100 отсутствует аппаратное шифрование памяти. Местонахождение разработчика и общее ускорение остаются не подтверждёнными.

GCPU, экспериментальная среда выполнения с открытым исходным кодом по лицензии Apache 2.0 от Generated Computers, предназначена для запуска модели ИИ, планировщика агентов, виртуальной файловой системы и инструментов разработчика (bash, git, python3, sqlite3) внутри единого постоянного CUDA-графа на GPU NVIDIA. После запуска она замораживает процесс загрузки ЦП.

**Также известно как:** Generated Computers GCPU, GCPU, ОС агентов для GPU

## Ключевые факты

- **Проект / лицензия:** Generated Computers / Apache 2.0 (Python, CUDA, C++) [1]
- **Основной механизм:** Постоянный CUDA-граф, объединяющий модель, планировщик, VFS в VRAM и инструменты (bash/git/python3/sqlite3) [1]
- **Протестированное оборудование:** NVIDIA A100-SXM4-80GB (CUDA 12.8; процесс загрузки ЦП приостанавливается через SIGSTOP) [2]
- **Заявленные бенчмарки A100:** 80 мс против 193 мс TTFT (16 пользователей); 0,72 с против 94,0 с (1000 ходов с инструментами) [1]
- **Оговорка по безопасности:** Root на хосте может читать рабочие пространства на A100; аппаратные режимы MIG и CC не тестировались [3]

## Основные сведения

- **Название:** GCPU [1]
- **Разработчик:** Generated Computers [1]
- **Лицензия:** Apache 2.0 [1]
- **Основные языки:** Python, CUDA, C++ [6]
- **Целевая платформа:** GPU NVIDIA (в основном протестирован на A100-SXM4-80GB) [1]
- **Накладные расходы памяти:** около 160 МиБ на агента (плюс веса модели) [2]

## Архитектура с размещением в GPU и цикл выполнения

Традиционные стеки ИИ-агентов запускают модель на GPU, затем передают результаты через память хоста на ЦП, чтобы выполнить shell-команды, проверить файлы или запустить тесты, и только после этого возвращают выходные данные на GPU.[1][4] GCPU переносит планировщик, память для каждого агента, виртуальную файловую систему в VRAM (sbx_vfs.h) и версии bash, git, python3 и sqlite3, работающие на GPU, внутри единого постоянного CUDA-графа на GPU NVIDIA.[1][2][6] После запуска системы и загрузки весов модели (на основе рабочего процесса vLLM 0.32, по умолчанию требуется около 160 МиБ на агента) процесс загрузки на хосте приостанавливается через SIGSTOP, а GPU внутренне выполняет планирование агентов, декодирование и ходы с инструментами.[1][2]

## Заявленные бенчмарки и независимый контекст

На NVIDIA A100-SXM4-80GB в README GCPU приводятся время до первого токена (TTFT) 80 мс при 16 одновременных пользователях против 193 мс у vLLM, время возобновления многоходовой сессии 37,5 мс против 58,0 мс, использование 0,00 ядер ЦП при 2471 токене/с во время обслуживания и 0,72 секунды против 94,0 секунды на 1000 последовательных ходов с инструментами (примерно в 130 раз быстрее).[1] Независимые разборы, опубликованные Tokenstrom и TechMeasured 16–17 декабря 2026 года, уточнили, что заголовок «в 130 раз быстрее» измеряет накладные расходы на запуск песочницы: GCPU повторно использует уже открытую песочницу в VRAM, тогда как базовый вариант запускает новую песочницу Linux bwrap на каждую команду.[5][6] Tokenstrom отметил, что на более тяжёлых задачах Python отрыв сократился до 3,5x на 8 ядрах ЦП, чистое декодирование оставалось в пределах около 1% от vLLM, а тест H100 с Qwen4-35B-A3B показал, что GCPU медленнее vLLM на 14,9% при батче 1 и быстрее на 27,1% при батче 64.[5]

## Границы изоляции и аппаратные ограничения

В документации GCPU по безопасности отмечается, что программные проверки изолируют рабочие пространства агентов лексически внутри виртуальной файловой системы в VRAM, а при включённом внешнем выполнении используют изоляцию хоста bwrap/seccomp. Однако GPU NVIDIA A100 не поддерживают аппаратный режим конфиденциальных вычислений (Confidential Computing, CC), а тестирование проводилось с отключённым MIG.[3] Поэтому root на хост-машине по-прежнему может прочитать рабочее пространство каждого агента даже в программном режиме шифрования.[3][5][6] Для GPU, отличных от A100, требуется переопределение настроек ARCH, потребительские GPU официально не тестировались, а вызов инструментов по token-id в GCPU привязан к форматам токенизаторов Qwen3.5 и Qwen4 для полного режима агента внутри GPU.[2][5]

## Неподтверждённые сведения об организации и обобщаемость результатов

По состоянию на 18 декабря 2026 года не подтверждены географическое местоположение и корпоративная структура Generated Computers, производительность в масштабе производства для общих задач программирования и корпоративных нагрузок вне контролируемых скриптов, а также аппаратно обеспечиваемая изоляция с помощью NVIDIA MIG или Confidential Computing.[3][5][6]

## Частые вопросы

### Чем GCPU отличается от стандартных настроек ИИ-агентов?

GCPU размещает модель, планировщик, виртуальную файловую систему и версии bash, git, python3 и sqlite3 внутри постоянного CUDA-графа в VRAM GPU NVIDIA. После запуска процесс загрузки ЦП замораживается, поэтому обращения к хосту во время ходов с инструментами не требуются. [1][2]

### Что на самом деле измеряет бенчмарк GCPU «в 130 раз быстрее»?

Независимые проверки фактов объясняют, что он сравнивает 1000 последовательных ходов с инструментами при повторном использовании открытой песочницы в VRAM (0,72 с) с запуском новой песочницы Linux bwrap на каждом ходу (94,0 с). На реальных задачах Python ускорение падает примерно до 3,5x на 8 ядрах ЦП. [1][5][6]

### Какие GPU и модели официально тестируются с GCPU?

Основная полностью протестированная карта: NVIDIA A100-SXM4-80GB (потребительские GPU официально не тестировались). Полный режим инструментов с вычислениями на GPU опирается на форматы токенизатора и вызова инструментов Qwen3.5 и Qwen4, а другие модели работают только в режиме API чата. [1][2][5]

### Защищён ли GCPU аппаратно от скомпрометированной хост-машины?

Нет. В документации GCPU по безопасности указано, что на протестированных A100 root на хосте может читать рабочие пространства каждого агента, поскольку у этих GPU нет аппаратного Confidential Computing, а аппаратные режимы MIG и CC остаются не протестированными. [3][5][6]

## Фразы для цитирования

- GCPU, проект с открытым исходным кодом по лицензии Apache 2.0 от Generated Computers, выполняет декодирование модели, планирование, виртуальную файловую систему в VRAM и инструменты bash/git/python3/sqlite3 внутри постоянного CUDA-графа на GPU NVIDIA. [1][2][6]
- На A100-SXM4-80GB GCPU показывает 80 мс против 193 мс TTFT при 16 пользователях и 0,72 с против 94,0 с за 1000 последовательных ходов с инструментами. [1][4]
- Независимые разборы уточнили, что цифра 130x отражает повторное использование постоянной песочницы по сравнению с новым запуском bwrap. На задачах Python разрыв сокращается примерно до 3,5x, а результаты H100 с Qwen4-35B-A3B отстают от vLLM на 14,9% при батче 1 и опережают его на 27,1% при батче 64. [5][6]
- В документации GCPU по безопасности отмечается, что аппаратные MIG и Confidential Computing не тестировались, а root на хосте может читать рабочие пространства агентов на GPU A100. [3][5][6]

## Хронология

- 2026-12-14: Техническая статья подчёркивает архитектуру GCPU с выполнением ходов инструментов на GPU для агентов программирования. [7]
- 2026-12-16: Tom's Hardware и Tokenstrom публикуют материалы и проверки бенчмарков, разбирающие заявление GCPU о 130x для песочницы. [4][5]
- 2026-12-18: TechMeasured анализирует методологию бенчмарков GCPU на A100 и ограничения безопасности при root-доступе к хосту. [6]

## Источники

1. Generated-Computers/GCPU README. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/README.md (проверено 2026-12-18; tier 3: official site)
2. GCPU Documentation - RUNNING.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/RUNNING.md (проверено 2026-12-18; tier 3: official site)
3. GCPU Documentation - SECURITY_DEPLOYMENT.md. Generated Computers (GitHub). https://raw.githubusercontent.com/Generated-Computers/GCPU/main/docs/SECURITY_DEPLOYMENT.md (проверено 2026-12-18; tier 3: official site)
4. Developers build an open-source OS that runs AI agents inside an Nvidia GPU. Tom's Hardware. опубликовано 2026-12-16. https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu (проверено 2026-12-18; tier 2: academic or news)
5. GCPU fact-check: what's really behind '130x faster' for an agent OS on the GPU. Tokenstrom. опубликовано 2026-12-16. https://tokenstrom.com/posts/gcpu-fact-check-what-s-really-behind-130x-faster-for-an-agent-os-on-th/ (проверено 2026-12-18; tier 2: academic or news)
6. GCPU runs AI agents, Bash, Git and Python inside an Nvidia GPU. What the 130x claim measures, and the limits. TechMeasured. опубликовано 2026-12-18. https://techmeasured.com/repos/gcpu-open-source-agent-os-inside-nvidia-gpu-130x-sandbox-claim-what-it-measures-limits (проверено 2026-12-18; tier 2: academic or news)
7. GCPU keeps a coding agent's tool turns on the GPU. Guangba Yu. опубликовано 2026-12-14. https://yuxiaoba.github.io/tech/en/gcpu-resident-agents/ (проверено 2026-12-18; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "GCPU." Версия a0096f87, 2026-12-18. https://mimirwiki.com/ru/wiki/gcpu
---

Canonical page: [https://mimirwiki.com/ru/wiki/gcpu](https://mimirwiki.com/ru/wiki/gcpu)
