---
title: "Claude Managed Agents для Amazon Bedrock"
subtitle: "Сервис предварительного просмотра Amazon Bedrock для управления циклами агентов Claude, сеансами и выполнением инструментов в учетной записи клиента"
canonical_url: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
language: ru
page_class: entity
revision_sha256: 829fbb6f3ae1ec37ff3e66de38246afaa5272aaf9bca89c95117b2d61bd24c48
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  es: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents для Amazon Bedrock

> Представленный в рамках предварительного просмотра 1 декабря 2026 года и подробно описанный AWS 11 декабря сервис Claude Managed Agents для Amazon Bedrock запускает среду выполнения агентов и жизненный цикл сеансов, настроенные для Claude, в 14 регионах AWS в Северной Америке, Южной Америке, Европе и Азиатско-Тихоокеанском регионе. В то время как Amazon Bedrock координирует итерации, повторные попытки, хранилища памяти и потоки событий, встроенные инструменты (такие как bash и файловые утилиты) выполняются внутри средства запуска в учетной записи AWS клиента (через AgentCore Runtime или на собственной инфраструктуре) с использованием ролей IAM, Amazon S3 и шлюзов AgentCore Gateways.

Claude Managed Agents для Amazon Bedrock  -  это служба в публичном предварительном просмотре (public preview) от Amazon Web Services (AWS) и Anthropic, которая управляет циклом агента, сеансами, событиями и вызовами моделей для автономных агентов на базе Claude внутри Amazon Bedrock, одновременно выполняя встроенные инструменты в контролируемом клиентом средстве запуска инструментов.

**Также известно как:** Claude Managed Agents на Bedrock, Bedrock Claude Managed Agents

## Ключевые факты

- **Поставщики:** Amazon Web Services (AWS) и Anthropic [1]
- **Запуск предварительного просмотра:** 1 декабря 2026 года (публичный предварительный просмотр) [1]
- **Поддерживаемые регионы:** 14 регионов AWS на 4 континентах (на 2026-12-12) [5]
- **Выполнение инструментов:** AgentCore Runtime или собственный инструмент запуска [7]
- **Стадия релиза:** Публичный предварительный просмотр (дата общего доступа не объявлена) (на 2026-12-12) [5]

## Основные сведения

- **Имя службы:** Claude Managed Agents для Amazon Bedrock [1]
- **Платформа:** Amazon Bedrock (AWS) [1]
- **Партнер по моделям:** Anthropic (Claude) [3]
- **Анонс предварительного просмотра:** 1 декабря 2026 года [1]
- **Региональный охват:** 14 регионов AWS (предварительный просмотр) [5]
- **Состояния сеанса:** idle (простаивает), running (выполняется), terminated (завершен) [6]

## Архитектура и модель выполнения

Компания AWS анонсировала Claude Managed Agents для Amazon Bedrock в режиме публичного предварительного просмотра 1 декабря 2026 года, за чем последовал обзор продукта от Anthropic 2 декабря и запись в блоге AWS по технической архитектуре 11 декабря.[1][2][3] Сервис предоставляет компонуемые API и среду выполнения агентов, настроенную специально для моделей Claude, управляя вызовами инструментов, обработкой контекста, повторными попытками, вызовами координаторов-субагентов и постоянными хранилищами памяти внутри инфраструктуры AWS.[3][4][5]

В модели развертывания Bedrock компания Amazon Bedrock управляет циклом агента и вызовами моделей, в то время как встроенные инструменты, такие как bash и файловые утилиты, выполняются внутри среды запуска инструментов в собственной учетной записи AWS клиента.[7] Клиенты могут развернуть среду запуска инструментов в виде контейнера для каждого сеанса на базе Amazon Bedrock AgentCore Runtime (при поддержке репозитория Amazon ECR с именем cma-tool-runner) или подключить автономную среду запуска на своих собственных машинах.[5][7] Требуемые ресурсы IAM включают роль ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (или CmaSelfHostedToolRunnerRole), а также политику ClaudeManagedAgentsCaller.[7]

## Сеансы, события и региональная доступность

Каждый сеанс представляет собой один разговор с одним агентом, который сохраняет состояние между итерациями до тех пор, пока не будет заархивирован или удален.[6] Сеанс переключается между тремя состояниями: idle (ожидание ввода пользователя, одобрения вызова инструмента или результатов пользовательского инструмента), running (активное выполнение итерации или встроенного инструмента) и terminated (завершен путем архивации или сбоя, дальнейшие события не принимаются).[6] Когда итерация завершается, событие session.status_idle сообщает stop_reason.type как end_turn, requires_action или retries_exhausted, а отказы моделей отображаются в stop_details.[6]

Во время предварительного просмотра Claude Managed Agents для Amazon Bedrock доступен в 14 регионах AWS: Восток США (Сев. Вирджиния), Восток США (Огайо), Запад США (Орегон), Канада (Центральный), Южная Америка (Сан-Паулу), Европа (Франкфурт), Европа (Ирландия), Европа (Лондон), Европа (Стокгольм), Азиатско-Тихоокеанский регион (Мумбаи), Азиатско-Тихоокеанский регион (Сеул), Азиатско-Тихоокеанский регион (Сингапур), Азиатско-Тихоокеанский регион (Сидней) и Азиатско-Тихоокеанский регион (Токио).[5]

## Ограничения предварительного просмотра и неподтвержденные элементы

Документация AWS определяет несколько ограничений предварительного просмотра по сравнению с автономным API Anthropic.[5] Модели должны указываться по идентификатору профиля вывода Amazon Bedrock (например, us.anthropic.claude-sonnet-5-5), обычные имена моделей Claude отклоняются, а inference_geo нельзя установить напрямую.[5] Встроенные инструменты web_fetch и web_search недоступны (веб-поиск вместо этого маршрутизируется через шлюз AgentCore Gateway), серверы MCP должны подключаться через шлюзы AgentCore Gateways, а API сред, API навыков Anthropic, API файлов или API хранилищ отсутствуют; клиенты монтируют папки или файлы Amazon S3 в среде выполнения и получают временные учетные данные из AWS Secrets Manager.[5]

В рамках проекта отсутствует встроенная изоляция для каждого пользователя, выходящая за рамки разрешений IAM для проекта, а идентификация конечного пользователя через JWT/on-behalf-of ограничена частным предварительным просмотром.[5] По состоянию на 12 декабря 2026 года дата общей доступности (GA), изменения ценообразования или SLA после предварительного просмотра, а также независимые бенчмарки производственного масштаба остаются неподтвержденными.[1][5]

## Предварительные требования к учетной записи и роли IAM

AWS предоставляет рабочие процессы консоли и шаблон AWS CloudFormation для подготовки предварительных требований IAM и среды выполнения в учетной записи клиента.[7] Управляемое выполнение инструментов использует ClaudeManagedAgentsSessionRole (принимаемую сервисом в качестве execution_identity агента), CmaToolRunnerRuntimeRole для контейнера AgentCore, репозиторий Amazon ECR с именем cma-tool-runner, среду выполнения AgentCore Runtime с именем cma_tool_runner, а также политику ClaudeManagedAgentsCaller.[7]

Клиенты, запускающие инструменты исключительно на собственных машинах, могут опустить репозиторий ECR и среду выполнения AgentCore Runtime, вместо этого настроив CmaSelfHostedToolRunnerRole вместе с ролью сеанса и политикой вызывающего абонента, в то время как политика вызывающего абонента явно запрещает bedrock:CreateAnthropicSessionConnection, чтобы вызывающие приложения не могли напрямую подключать средство запуска инструментов.[7]

## Частые вопросы

### Чем управляет сервис Claude Managed Agents для Amazon Bedrock?

Amazon Bedrock управляет настроенным для Claude циклом агента, сеансами, событиями, повторными попытками, хранилищами памяти и вызовами моделей, в то время как встроенные инструменты (такие как bash и файловые утилиты) работают в среде запуска инструментов внутри учетной записи AWS клиента или на собственной машине. [3][4][7]

### Какие регионы AWS поддерживают предварительный просмотр?

Предварительный просмотр доступен в 14 регионах AWS: Сев. Вирджиния, Огайо, Орегон, Канада (Центральный), Сан-Паулу, Франкфурт, Ирландия, Лондон, Стокгольм, Мумбаи, Сеул, Сингапур, Сидней и Токио. [5]

### Каковы основные ограничения предварительного просмотра по сравнению с автономными API Anthropic?

Модели должны использовать идентификаторы профилей вывода Bedrock, встроенные web_fetch и web_search недоступны (вместо этого используется шлюз AgentCore Gateway), серверы MCP требуют шлюзы AgentCore Gateways, а для файлов и учетных данных используются Amazon S3 и AWS Secrets Manager вместо API файлов или хранилищ Anthropic. [5]

### Как сеанс сообщает о своем статусе выполнения?

Сеансы переходят через состояния idle, running и terminated; когда итерация останавливается, событие session.status_idle сообщает stop_reason.type как end_turn, requires_action или retries_exhausted. [6]

## Фразы для цитирования

- AWS анонсировала Claude Managed Agents для Amazon Bedrock в рамках публичного предварительного просмотра 1 декабря 2026 года и опубликовала руководство по технической архитектуре 11 декабря 2026 года. [1][2][3]
- Предварительный просмотр доступен в 14 регионах AWS в Северной Америке, Южной Америке, Европе и Азиатско-Тихоокеанском регионе, включая Азиатско-Тихоокеанский регион (Сеул). [5]
- Amazon Bedrock запускает цикл агента и вызовы моделей, в то время как встроенные инструменты работают в средстве запуска инструментов в учетной записи клиента на базе AgentCore Runtime или на собственных машинах под управлением ролей IAM. [4][5][7]
- Ограничения предварительного просмотра требуют использования идентификаторов профилей вывода Bedrock, маршрутизируют MCP и веб-поиск через шлюзы AgentCore Gateways, заменяют API файлов и хранилищ Anthropic на Amazon S3 и AWS Secrets Manager, а также ограничивают JWT-идентификацию рамками частного предварительного просмотра. [5]

## Хронология

- 2026-12-01: AWS объявляет о публичном предварительном просмотре сервиса Claude Managed Agents для Amazon Bedrock. [1]
- 2026-12-02: Anthropic публикует общие сведения о продукте Claude Managed Agents для Amazon Bedrock наряду с Claude Platform на AWS. [3]
- 2026-12-11: AWS публикует подробный материал в блоге Machine Learning Blog, описывающий архитектуру предварительного просмотра, сеансы и средство запуска инструментов в учетной записи клиента. [2]

## Источники

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (проверено 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). опубликовано 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (проверено 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). опубликовано 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (проверено 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (проверено 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (проверено 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (проверено 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (проверено 2026-12-12; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Claude Managed Agents для Amazon Bedrock." Версия 829fbb6f, 2026-12-12. https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock)
