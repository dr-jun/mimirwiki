---
title: "AMD Project MOAT"
subtitle: "Инициатива AMD с открытым исходным кодом для переноса CUDA GPU-репозиториев на HIP и ROCm с помощью ИИ-агентов"
canonical_url: https://mimirwiki.com/ru/wiki/amd-project-moat
language: ru
page_class: entity
revision_sha256: 3dbd490996c1b6fb4b104a60ff6f09ac946367825cdb9dbf9400eaa448a2761f
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/ru/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/ru/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/ru/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  es: https://mimirwiki.com/es/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/ru/wiki/amd-project-moat](https://mimirwiki.com/ru/wiki/amd-project-moat)

# AMD Project MOAT

> В техническом блоге от 11 декабря 2026 года с данными на 30 ноября 2026 года компания AMD сообщила, что в рамках Project MOAT было отобрано 587 репозиториев-кандидатов, 179 из них приняты в организацию AMD-Ecosystem на GitHub, 127 портированных проектов успешно собраны и прошли наборы тестов на GPU AMD, открыто 119 pull-запросов (PR) в исходные репозитории, а 38 PR были приняты или влиты (включая FAISS от Meta и barney и cuBQL от NVIDIA).

AMD Project MOAT - это инициатива с открытым исходным кодом и инструментальный фреймворк (`AMD-Ecosystem/moat`), созданный компанией AMD для оркестрации ИИ-агентов программирования при переносе открытых CUDA GPU-репозиториев на стек HIP и ROCm от AMD.

**Также известно как:** Project MOAT, AMD-Ecosystem/moat

## Ключевые факты

- **Разработчик:** AMD (ROCm / AMD-Ecosystem) [1]
- **Дата анонса:** 11 декабря 2026 г. (данные на 30 нояб.) [1]
- **Принятые и портированные репозитории:** 179 принято; 127 прошли тесты на GPU [1]
- **Pull-запросы в апстрим:** 119 открыто; 38 принято или влито [1]
- **Целевой программный стек:** HIP и AMD ROCm [2]

## Основные сведения

- **Название проекта:** AMD Project MOAT [1]
- **Организация:** AMD (AMD-Ecosystem) [1]
- **Целевой стек:** HIP / ROCm [2]
- **Используемые агенты:** Готовые агенты программирования (Claude Code, Codex) [1]
- **Порты, проверенные на GPU:** 127 из 179 принятых репозиториев (на 30 нояб. 2026 г.) [1]
- **Принятые PR в апстриме:** 38 из 119 открытых (на 30 нояб. 2026 г.) [1]

## Как Project MOAT использует HIP, HIPIFY и агентов программирования

AMD Project MOAT (`AMD-Ecosystem/moat`) представляет собой инструмент оркестрации с открытым исходным кодом, предназначенный для управления готовыми агентами программирования, такими как Claude Code или Codex, с сохранением состояния переноса каждого репозитория, чтобы работу можно было продолжать на других машинах.[1] Он опирается на интерфейс переносимости гетерогенных вычислений AMD (HIP), утилиты трансляции HIPIFY и программный стек ROCm, которые позволяют GPU-коду на C++, написанному для CUDA, работать на GPU AMD наряду с оборудованием NVIDIA.[2][3][4][5][6]

Помимо трансляции кода, AMD сообщила о фиксации 93 шаблонов ошибок времени выполнения (из более чем 330 записей) в открытом навыке AMD AI для помощи будущим разработчикам и агентам при портировании.[1]

## Разграничение завершения переноса, тестирования на оборудовании и слияний в апстриме

В отчете AMD от 11 декабря 2026 года (содержащем статистику по состоянию на 30 ноября 2026 года) отдельные этапы портирования GPU-ПО четко разделены и не приравниваются друг к другу.[1] Из 587 проверенных репозиториев-кандидатов AMD приняла и форкнула 179 в организацию AMD-Ecosystem на GitHub.[1]

Из этих 179 проектов 127 портированных версий собрались и прошли собственные наборы тестов на GPU AMD (включая 105, прошедших тесты при обеих ширинах wavefront AMD и в Windows).[1] Далее AMD открыла 119 pull-запросов сопровождающим исходных проектов, из которых на дату отчета были приняты или влиты 38, включая FAISS от Meta и barney и cuBQL от NVIDIA.[1]

## Затраты токенов и выявление ошибок в исходных проектах

AMD раскрыла, что кампания по портированию потребовала около 111 миллионов токенов агентов и сопровождалась 1 992 неудачными сборками в ходе автоматизированных итераций.[1] В процессе тестирования было выявлено не менее 70 скрытых ошибок в портированных проектах с открытым кодом, зарегистрировано 45 проблем для ROCm и библиотек GPU AMD, а также обнаружено 8 ошибок компилятора в LLVM.[1]

## Неподтвержденная долгосрочная поддержка и производительность под нагрузкой

По состоянию на 14 декабря 2026 года остаются неподтвержденными долгосрочная поддержка влитых портов внешними владельцами репозиториев, результаты рассмотрения оставшихся открытых pull-запросов, а также независимые тесты производительности и совместимости под конкретными рабочими нагрузками для всех портированных репозиториев.[1]

## Частые вопросы

### В чем разница между принятием проекта, прохождением тестов на GPU и слиянием в апстриме в Project MOAT?

Принятие означает создание форка репозитория в AMD-Ecosystem (179); тестирование на оборудовании означает сборку и прохождение набора тестов на GPU AMD (127); слияние в апстриме означает, что сопровождающие исходного проекта приняли pull-запрос (38 из 119 открытых). [1]

### На какой программный стек Project MOAT переносит CUDA-код?

Project MOAT переносит CUDA-репозитории на программный стек AMD HIP (Heterogeneous-Compute Interface for Portability) и ROCm, дополняя такие инструменты, как HIPIFY. [2][3][4][5]

### Каких агентов программирования использовала AMD в Project MOAT?

AMD указала, что MOAT является инструментом с открытым кодом в репозитории AMD-Ecosystem/moat, который управляет готовыми агентами программирования, такими как Claude Code или Codex, и фиксирует состояние проекта. [1]

### Какие ошибки были обнаружены в ходе работ по портированию AMD Project MOAT?

AMD сообщила о выявлении не менее 70 скрытых ошибок в портированных проектах, подаче 45 отчетов о проблемах в ROCm и библиотеках GPU AMD и обнаружении 8 ошибок компилятора LLVM. [1]

## Фразы для цитирования

- 11 декабря 2026 года AMD сообщила, что Project MOAT проверил 587 CUDA-репозиториев, принял 179 в AMD-Ecosystem и обеспечил прохождение собственных тестов на GPU AMD для 127 портов по состоянию на 30 ноября 2026 года. [1]
- Через Project MOAT компания AMD открыла 119 pull-запросов в исходные репозитории, из которых на 30 ноября 2026 года 38 были влиты или приняты, включая FAISS от Meta и barney и cuBQL от NVIDIA. [1]
- Project MOAT использует открытый инструмент оркестрации (AMD-Ecosystem/moat) для управления агентами программирования, такими как Claude Code или Codex, при переносе кода CUDA на AMD HIP и ROCm. [1][2][5]
- AMD сообщила, что Project MOAT израсходовал около 111 миллионов токенов агентов, столкнулся с 1 992 сбоями сборки и выявил не менее 70 скрытых ошибок в проектах, 45 проблем в ROCm/библиотеках и 8 ошибок компилятора LLVM. [1]

## Хронология

- 2026-11-21: AMD публикует обновленную документацию ROCm Programming Guide для разработки под GPU на базе HIP и ROCm. [6]
- 2026-11-30: Дата фиксации показателей Project MOAT: 179 репозиториев принято, 127 прошли тесты на GPU AMD, 119 PR открыто в апстриме, 38 влито. [1]
- 2026-12-11: AMD публично объявляет о результатах Project MOAT в официальном блоге ROCm. [1]

## Источники

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. опубликовано 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (проверено 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (проверено 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (проверено 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (проверено 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (проверено 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. опубликовано 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (проверено 2026-12-14; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "AMD Project MOAT." Версия 3dbd4909, 2026-12-14. https://mimirwiki.com/ru/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/ru/wiki/amd-project-moat](https://mimirwiki.com/ru/wiki/amd-project-moat)
