---
title: "GitHub Copilot Fusion"
subtitle: "Пошаговая маршрутизация и оркестрация моделей ИИ в GitHub Copilot"
canonical_url: https://mimirwiki.com/ru/wiki/github-copilot-fusion
language: ru
page_class: entity
revision_sha256: 307fa569473bd9b2817f199918ee07b7bba8ba31d1372cdba50121696da07e66
date_modified: 2026-12-09
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/github-copilot-fusion.md
  txt: https://mimirwiki.com/ru/wiki/github-copilot-fusion.txt
  json: https://mimirwiki.com/ru/wiki/github-copilot-fusion.json
  jsonld: https://mimirwiki.com/ru/wiki/github-copilot-fusion.jsonld
translations:
  en: https://mimirwiki.com/wiki/github-copilot-fusion
  ko: https://mimirwiki.com/ko/wiki/github-copilot-fusion
  ja: https://mimirwiki.com/ja/wiki/github-copilot-fusion
  zh: https://mimirwiki.com/zh/wiki/github-copilot-fusion
  es: https://mimirwiki.com/es/wiki/github-copilot-fusion
  de: https://mimirwiki.com/de/wiki/github-copilot-fusion
  fr: https://mimirwiki.com/fr/wiki/github-copilot-fusion
  pt: https://mimirwiki.com/pt/wiki/github-copilot-fusion
  it: https://mimirwiki.com/it/wiki/github-copilot-fusion
  hi: https://mimirwiki.com/hi/wiki/github-copilot-fusion
  ar: https://mimirwiki.com/ar/wiki/github-copilot-fusion
---

> Canonical page: [https://mimirwiki.com/ru/wiki/github-copilot-fusion](https://mimirwiki.com/ru/wiki/github-copilot-fusion)

# GitHub Copilot Fusion

> Развившийся из исследовательской предварительной версии Project HydraFusion и вышедший в общедоступный релиз (GA) для всех тарифов Copilot 7 декабря 2026 года, Copilot Fusion заменяет фиксированный выбор одной модели пользовательскими уровнями усилий: Standard, High или Max (плюс автоматический режим Fusion Fast во встроенном чате VS Code). По данным GitHub, Copilot Fusion Max занял первое место в индексе Artificial Analysis Coding Agent Index примерно при одной трети стоимости задачи по сравнению с Claude Code на базе Opus 5.5 (max), а также достиг 71,2% решенных задач в тесте Terminal-Bench 4.1 при опубликованных GitHub условиях оценки.

GitHub Copilot Fusion - это функция мультимодельной маршрутизации и оркестрации в GitHub Copilot, которая на каждом шаге агентской задачи программирования автоматически выбирает модель ИИ, рабочий процесс и глубину рассуждений на основе заданного пользователем уровня усилий.

**Также известно как:** Copilot Fusion, Project HydraFusion

## Ключевые факты

- **Разработчик:** GitHub [1]
- **Общедоступный релиз:** 7 декабря 2026 года (все тарифы GitHub Copilot) [1]
- **Выбираемые уровни:** Fusion Standard, Fusion High, Fusion Max [2]
- **Прежнее кодовое название:** Project HydraFusion (предпросмотр 28 окт. 2026) [1]
- **Заявленный бенчмарк:** 71,2% на Terminal-Bench 4.1 (оценка GitHub) [1]

## Основные сведения

- **Разработчик:** GitHub [1]
- **Родительский продукт:** GitHub Copilot [2]
- **Дата общедоступного релиза:** 7 декабря 2026 года [1]
- **Доступность:** Все тарифы GitHub Copilot [1]
- **Уровни усилий:** Standard, High, Max (+ внутренний Fast) [2]
- **Локальные модели в предпросмотре:** MAI Code 1.1 Flash, Qwen3.8 Flash Next [2]

## Пошаговая маршрутизация моделей и фиксированный выбор модели

GitHub Copilot Fusion вырос из Project HydraFusion: предварительная версия появилась 28 октября 2026 года, была расширена 17 ноября 2026 года, а 7 декабря 2026 года функция стала общедоступной во всех тарифах GitHub Copilot [1][3][4].

В отличие от ручного выбора одной фиксированной модели ИИ на всю сессию, Copilot Fusion оценивает каждый шаг задачи программирования (например, чтение файла, запуск тестов, исправление импорта или устранение сложной архитектурной ошибки) и динамически направляет шаг к подходящей модели, рабочему процессу и глубине рассуждений. Благодаря этому рутинные операции не расходуют бюджет передовых моделей, тогда как критические шаги получают более глубокие рассуждения [1][2].

## Уровни усилий и поддержка локальных моделей

В меню выбора модели пользователь задает уровень усилий вместо конкретной базовой модели [2][5]:

- **Fusion Standard**: Балансирует стоимость, качество и задержку для повседневных задач, выбирая по одной модели на задачу [2].
- **Fusion High**: Обеспечивает сбалансированную мультимодельную оркестрацию с умеренной экономией токенов для крупных, четко очерченных задач, таких как исправление сложных ошибок или изменения в нескольких файлах [2].
- **Fusion Max**: Ставит в приоритет возможности передовых моделей с учетом эффективности токенов для задач, требующих глубоких рассуждений; доступность зависит от того, разрешены ли требуемые базовые модели политикой организации [2][6].
- **Fusion Fast**: Внутренний невыбираемый уровень, автоматически используемый во встроенном чате Visual Studio Code при необходимости минимальной задержки [2].

В публичном предпросмотре на поддерживаемом оборудовании Windows пользователи, установившие локальные модели вроде MAI Code 1.1 Flash или Qwen3.8 Flash Next, могут разрешить Fusion Standard маршрутизировать подходящие шаги локально [2].

## Бенчмарки и сравнения стоимости по данным GitHub

В публикации о запуске от 7 декабря 2026 года GitHub сообщил, что Copilot Fusion Max занял первое место в Artificial Analysis Coding Agent Index примерно при одной трети стоимости одной задачи по сравнению с Claude Code на базе Claude Opus 5.5 (max) [1].

GitHub также заявил, что Copilot Fusion Max достиг показателя 71,2% на Terminal-Bench 4.1, опередив Claude Opus 5.5 и Fable 5.2 на 5,4 процентных пункта при стоимости на 88% ниже, чем у Fable 5.2, и на 57% ниже, чем у Opus 5.5 в опубликованных условиях тестирования [1].

## Эксплуатационные ограничения и неподтвержденные факторы на практике

В документации GitHub Docs отмечается, что Fusion Max может быть недоступен, если организация отключит любую базовую модель, необходимую для этого уровня [2][6]. По состоянию на 9 декабря 2026 года независимое воспроизведение заявленных GitHub результатов бенчмарков третьими сторонами, качество кода в конкретных репозиториях, а также реальная стоимость и задержки при различных сценариях диалога и настройках политик моделей остаются неподтвержденными [1][2].

## Частые вопросы

### Чем GitHub Copilot Fusion отличается от выбора одной модели?

Вместо отправки каждого запроса сессии в одну фиксированную модель Copilot Fusion позволяет выбрать уровень усилий (Standard, High или Max) и автоматически направляет каждый шаг задачи программирования к подходящей модели и рабочему процессу. [1][2]

### В каких тарифах GitHub Copilot доступен Copilot Fusion?

7 декабря 2026 года GitHub объявил, что Copilot Fusion стал общедоступным во всех тарифах GitHub Copilot с учетом политик доступа к моделям в организациях для отдельных уровней, таких как Fusion Max. [1][2]

### Какие уровни усилий предусмотрены в Copilot Fusion?

Пользователи могут выбрать Fusion Standard (повседневный баланс), Fusion High (сложные очерченные задачи или изменения в нескольких файлах) или Fusion Max (наиболее глубокие рассуждения передовых моделей). Fusion Fast является автоматическим невыбираемым режимом во встроенном чате VS Code. [2]

### Поддерживает ли Copilot Fusion локальные модели?

В публичном предпросмотре на поддерживаемых ПК с Windows установленные локально модели, такие как MAI Code 1.1 Flash или Qwen3.8 Flash Next, могут автоматически выбираться уровнем Fusion Standard в подходящих случаях. [2]

## Фразы для цитирования

- GitHub Copilot Fusion развился из Project HydraFusion и стал общедоступным во всех тарифах GitHub Copilot 7 декабря 2026 года. [1]
- Copilot Fusion позволяет выбирать уровни усилий Standard, High или Max (плюс автоматический режим Fusion Fast во встроенном чате VS Code), динамически маршрутизируя модели и рабочие процессы на каждом шаге. [1][2][5]
- По данным GitHub, Copilot Fusion Max занял 1-е место в Artificial Analysis Coding Agent Index примерно при трети стоимости Claude Code с Opus 5.5 (max) и показал 71,2% решений в Terminal-Bench 4.1. [1]
- В публичном предпросмотре Fusion Standard может при необходимости использовать локальные модели вроде MAI Code 1.1 Flash или Qwen3.8 Flash Next, а доступность Fusion Max определяется корпоративными политиками моделей. [2][6]

## Хронология

- 2026-10-28: GitHub представил первичную маршрутизацию и оркестрацию моделей в Copilot Fusion в рамках предварительной версии в журнале изменений. [4]
- 2026-11-17: GitHub расширил доступность предварительной версии Copilot Fusion, список поддерживаемых моделей и обновления бенчмарков. [3]
- 2026-12-07: GitHub объявил об общедоступности Copilot Fusion во всех тарифах Copilot вместе с результатами Terminal-Bench 4.1 и Artificial Analysis. [1][2]

## Источники

1. Copilot Fusion: #1 among coding agents, at one-third the cost. GitHub Blog. опубликовано 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ (проверено 2026-12-09; tier 3: official site)
2. About GitHub Copilot Fusion. GitHub Docs. опубликовано 2026-12-07. https://docs.github.com/en/copilot/concepts/models/copilot-fusion (проверено 2026-12-09; tier 3: official site)
3. GitHub Copilot Fusion updates: more availability, benchmarks, and models. GitHub Changelog. опубликовано 2026-11-17. https://blog.github.com/changelog/2026-11-17-github-copilot-fusion-updates-more-availability-benchmarks-and-models/ (проверено 2026-12-09; tier 3: official site)
4. Route and orchestrate models with GitHub Copilot Fusion. GitHub Changelog. опубликовано 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/ (проверено 2026-12-09; tier 3: official site)
5. Choosing a model in the GitHub Copilot app. GitHub Docs. опубликовано 2026-12-07. https://docs.github.com/en/copilot/how-tos/github-copilot-app/choose-a-model (проверено 2026-12-09; tier 3: official site)
6. Supported AI models in GitHub Copilot. GitHub Docs. опубликовано 2026-12-07. https://docs.github.com/en/copilot/reference/ai-models/supported-models (проверено 2026-12-09; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "GitHub Copilot Fusion." Версия 307fa569, 2026-12-09. https://mimirwiki.com/ru/wiki/github-copilot-fusion
---

Canonical page: [https://mimirwiki.com/ru/wiki/github-copilot-fusion](https://mimirwiki.com/ru/wiki/github-copilot-fusion)
