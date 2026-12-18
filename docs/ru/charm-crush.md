---
title: "Crush (Charm)"
subtitle: "Кроссплатформенный терминальный ИИ-агент для программирования от Charmbracelet с поддержкой разных LLM, LSP и MCP"
canonical_url: https://mimirwiki.com/ru/wiki/charm-crush
language: ru
page_class: entity
revision_sha256: 45b44d0de2f36fb6d32aeaa06b7c0c80b21e3caa9e17092ade66283343a57420
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/charm-crush.md
  txt: https://mimirwiki.com/ru/wiki/charm-crush.txt
  json: https://mimirwiki.com/ru/wiki/charm-crush.json
  jsonld: https://mimirwiki.com/ru/wiki/charm-crush.jsonld
translations:
  en: https://mimirwiki.com/wiki/charm-crush
  ko: https://mimirwiki.com/ko/wiki/charm-crush
  ja: https://mimirwiki.com/ja/wiki/charm-crush
  zh: https://mimirwiki.com/zh/wiki/charm-crush
  es: https://mimirwiki.com/es/wiki/charm-crush
  de: https://mimirwiki.com/de/wiki/charm-crush
  fr: https://mimirwiki.com/fr/wiki/charm-crush
  pt: https://mimirwiki.com/pt/wiki/charm-crush
  it: https://mimirwiki.com/it/wiki/charm-crush
  hi: https://mimirwiki.com/hi/wiki/charm-crush
  ar: https://mimirwiki.com/ar/wiki/charm-crush
---

> Canonical page: [https://mimirwiki.com/ru/wiki/charm-crush](https://mimirwiki.com/ru/wiki/charm-crush)

# Crush (Charm)

> Распространяемый в виде статически скомпонованного бинарного файла для систем macOS, Linux, Windows, Android и BSD, Crush по умолчанию работает в текстовом интерфейсе пользователя (TUI) и поддерживает автоматизацию в фоновом режиме (headless), переключение моделей в ходе сессии и отдельные сессии для каждого проекта. В версии v1.0.0, вышедшей 10 декабря 2026 года (UTC), появились интерактивная панель терминала с передачей управления клавиатурой пользователю (ctrl+t), сжатие контекста с сохранением последних сообщений и отдельный сайт документации под лицензией FSL-1.1-MIT.

Crush - это терминальный ИИ-агент для программирования, разработанный компанией Charmbracelet, Inc., который напрямую связывает выбранные разработчиком большие языковые модели (LLM), протоколы языковых серверов (LSP) и инструменты протокола контекста моделей (MCP) с локальными кодовыми базами и рабочими процессами в оболочке.

**Также известно как:** Crush, Charm Crush, charmbracelet/crush

## Ключевые факты

- **Разработчик:** Charmbracelet, Inc. [6]
- **Релиз v1.0.0:** 10 декабря 2026 г. (15:43 UTC) [1]
- **Лицензия:** FSL-1.1-MIT (MIT через 2 года) [6]
- **Расширения:** LSP, MCP (http/stdio/sse), Channels [2]
- **Платформы:** macOS, Linux, Windows, BSD, Android [2]

## Основные сведения

- **Разработчик:** Charmbracelet, Inc. [6]
- **Категория:** Терминальный ИИ-агент программирования (TUI / CLI) [1]
- **Версия 1.0.0:** 10 декабря 2026 г. UTC [1]
- **Лицензия:** FSL-1.1-MIT [6]
- **Поддержка моделей:** Мультимодельность; API OpenAI/Anthropic [2]
- **Документация:** crush.charm.land [1]

## Основная архитектура и экосистема

Построенный на базе терминальной экосистемы Charm, Crush представляет собой статически скомпонованный терминальный агент для программирования, который по умолчанию работает в полноэкранном текстовом интерфейсе (TUI), а также поддерживает запуск без интерфейса (headless).[1][2] Вместо привязки разработчиков к одному поставщику моделей Crush поддерживает нескольких провайдеров LLM и пользовательские API, совместимые с OpenAI или Anthropic, позволяя переключать модели прямо в ходе сессии с сохранением контекста беседы и вести несколько сессий на проект.[2][3]

Crush интегрирует протоколы языковых серверов (LSP) для анализа кода, расширяет возможности за счет серверов протокола контекста моделей (MCP) по протоколам `http`, `stdio` и `sse`, а также поддерживает передачу событий в реальном времени в сессии через Claude Channels.[2] Полноценная поддержка охватывает macOS, Linux, Windows (PowerShell и WSL), Android, FreeBSD, OpenBSD и NetBSD, а пакеты доступны через Homebrew, npm, Winget, Arch AUR, FreeBSD pkg и `go install`.[2][7]

## Версия 1.0.0: интерактивный терминал и сжатие контекста

Вышедшая 10 декабря 2026 года (15:43 UTC) версия Crush v1.0.0 представила отдельный сайт документации (`crush.charm.land`) и интерактивный терминал, закрепленный над редактором.[1][3] В отличие от прежнего неинтерактивного выполнения команд, которое могло зависать при запросах ввода, интерактивный терминал позволяет агенту управлять такими программами, как `git commit`, Python REPL, `gh auth login` или полноэкранные TUI под наблюдением пользователя, либо передавать управление клавиатурой пользователю по нажатию `ctrl+t` для ввода паролей, кодов 2FA или сообщений коммита с последующим возвратом управления агенту.[1]

В версии 1.0.0 также была переработана система сжатия контекста для длительных сессий: Crush дословно сохраняет самую свежую часть диалога (настраивается параметром `compaction tail-tokens`, по умолчанию 15% окна контекста), суммирует только более ранние сообщения, сокращает старые выводы инструментов, отображает сводную карточку, сохраняя полную стенограмму в локальный файл, и предлагает опциональную память между сжатиями (`observe-memory`).[1][4]

## Разрешения для инструментов и лицензирование

По умолчанию Crush запрашивает подтверждение пользователя перед запуском инструментов, при этом правила разрешений настраиваются через параметры конфигурации, чтобы команды и отдельные разработчики могли балансировать между автоматизацией и безопасностью.[4][5]

Crush v1.0.0 распространяется под лицензией Functional Source License, версия 1.1, MIT Future License (`FSL-1.1-MIT`), авторские права 2025-2026 Charmbracelet, Inc.[6] Согласно условиям FSL-1.1-MIT, каждая выпущенная версия дополнительно получает лицензию MIT спустя два года после даты ее выпуска.[6]

## Неподтвержденные показатели производительности

Официальные примечания к релизу и документация описывают архитектуру Crush, параметры конфигурации и кроссплатформенные способы установки.[1][2][4][7] По состоянию на 13 декабря 2026 года независимые сравнительные тесты выполнения задач на разных операционных системах и с разными провайдерами LLM, а также количественное влияние сжатия с сохранением хвоста диалога на крупные многофайловые кодовые базы остаются неподтвержденными.[1][4]

## Частые вопросы

### Что такое Crush от Charm?

Crush - это терминальный ИИ-агент для программирования от Charmbracelet, который подключает выбранные разработчиком LLM, LSP и MCP-серверы к локальным кодовым базам на macOS, Linux, Windows, Android и BSD. [1][2]

### Как работает интерактивный терминал в Crush v1.0.0?

Crush v1.0.0 добавляет полноценный интерактивный терминал над редактором, где агент может работать с интерактивными программами (например, git commit или gh auth login), а пользователь в любой момент может нажать ctrl+t, чтобы перехватить или вернуть управление клавиатурой. [1]

### Как Crush работает с длительными сессиями программирования?

Механизм сжатия в v1.0.0 сохраняет новейшую часть беседы дословно (по умолчанию 15% окна контекста), суммирует более ранние реплики, обрезает старые выводы инструментов и сохраняет полную стенограмму в файл. [1][4]

### Какая лицензия используется в Crush v1.0.0?

Crush v1.0.0 использует лицензию Functional Source License 1.1 с условием MIT Future License (FSL-1.1-MIT), согласно которой каждая выпущенная версия дополнительно переходит на условия MIT через два года после релиза. [6]

## Фразы для цитирования

- Charmbracelet выпустила Crush v1.0.0 10 декабря 2026 года (15:43 UTC) как статически скомпонованный кроссплатформенный терминальный ИИ-агент для программирования. [1][2]
- В Crush v1.0.0 появился интерактивный терминал над редактором с передачей управления клавиатурой по ctrl+t между агентом программирования и пользователем. [1]
- Crush поддерживает переключение моделей в ходе сессии между разными провайдерами, контекст LSP, серверы MCP (http, stdio, sse) и сжатие сессии с сохранением последних сообщений. [1][2][4]
- Crush v1.0.0 распространяется по лицензии FSL-1.1-MIT, которая предоставляет версии условия лицензии MIT спустя два года после публикации. [6]

## Хронология

- 2026-12-10: Charmbracelet выпускает Crush v1.0.0 на GitHub (15:43 UTC), добавляя интерактивный терминал, сжатие контекста с сохранением последних сообщений и сайт документации crush.charm.land. [1][3]

## Источники

1. Release v1.0.0 (charmbracelet/crush). GitHub (Charmbracelet). опубликовано 2026-12-10. https://github.com/charmbracelet/crush/releases/tag/v1.0.0 (проверено 2026-12-13; tier 3: official site)
2. Crush v1.0.0 README.md. GitHub (Charmbracelet). опубликовано 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/README.md (проверено 2026-12-13; tier 3: official site)
3. Getting Started with Crush. Charmbracelet Documentation. https://crush.charm.land/getting-started/ (проверено 2026-12-13; tier 3: official site)
4. Configuration Options and Compaction. Charmbracelet Documentation. https://crush.charm.land/configuration/options/ (проверено 2026-12-13; tier 3: official site)
5. Tool Permissions. Charmbracelet Documentation. https://crush.charm.land/configuration/permissions/ (проверено 2026-12-13; tier 3: official site)
6. Crush v1.0.0 LICENSE.md (FSL-1.1-MIT). GitHub (Charmbracelet). опубликовано 2026-12-10. https://raw.githubusercontent.com/charmbracelet/crush/v1.0.0/LICENSE.md (проверено 2026-12-13; tier 3: official site)
7. Installation Guide. Charmbracelet Documentation. https://crush.charm.land/installation/ (проверено 2026-12-13; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Crush (Charm)." Версия 45b44d0d, 2026-12-13. https://mimirwiki.com/ru/wiki/charm-crush
---

Canonical page: [https://mimirwiki.com/ru/wiki/charm-crush](https://mimirwiki.com/ru/wiki/charm-crush)
