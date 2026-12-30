---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS запускает агентский цикл Codex от OpenAI (предварительная версия)"
canonical_url: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
language: ru
page_class: entity
revision_sha256: 8438a17d80044dd21d02c14d41a1b15e0d8f530754c87c665bae24f0eeeff87e
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  es: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) - это сервис AWS в предварительной версии, запущенный 28 декабря 2026 года. Он выполняет агентский цикл Codex от OpenAI без отдельной платы за сам сервис BMA на этапе предварительного доступа. Клиенты оплачивают только инференс моделей OpenAI в Bedrock и ресурсы AWS, потребляемые их агентами. Состояние диалога и вызовы моделей остаются внутри Amazon Bedrock, тогда как команды и инструменты выполняются в вычислительной среде, контролируемой клиентом. Для аутентификации разработчики используют учетные данные AWS IAM и подпись SigV4 вместо API-ключа OpenAI.

Amazon Bedrock Managed Agents for OpenAI (BMA) - это облачный сервис AWS, запущенный в предварительной версии (preview) 28 декабря 2026 года, который управляет ИИ-агентами на базе моделей OpenAI в Amazon Bedrock. ИИ-агент представляет собой программу, которая самостоятельно определяет следующий шаг и запускает инструменты в цикле до завершения задачи.

**Также известно как:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Ключевые факты

- **Запуск и статус:** Выпущен AWS в предварительной версии 28 декабря 2026 года [1]
- **Управляемый механизм:** Запускает агентский цикл OpenAI Codex по маршрутам OpenAI Agents API [1]
- **Цены в предварительной версии:** Без доплаты за BMA; оплата за использование моделей OpenAI и ресурсов AWS [2]
- **Аутентификация:** Роли AWS IAM и подпись SigV4; API-ключ OpenAI не требуется [2]
- **Поддерживаемые регионы:** us-east-1, us-east-2, us-west-2 и ap-south-1 (Мумбаи) [2]
- **Ограничение изоляции в предварительной версии:** Нет изоляции между пользователями внутри одного аккаунта и региона AWS [4]

## Основные сведения

- **Название сервиса:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Провайдер:** Amazon Web Services (AWS) со сторонними моделями и управляющей оболочкой (harness) от OpenAI [2]
- **Статус выпуска:** Предварительная версия (запущена 28 декабря 2026 года) [1]
- **Управляющая оболочка агента:** Агентский цикл OpenAI Codex [1]
- **Формат API:** OpenAI Agents API по пути /openai/v1/ [2]
- **Аутентификация:** Учетные данные AWS IAM и Signature Version 4 (SigV4) [2]
- **Регионы предварительной версии:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Оплата в предварительной версии:** Без дополнительной платы за BMA; стандартные тарифы на модели Bedrock и ресурсы AWS [2]
- **Передача данных в OpenAI:** Отсутствует; модели OpenAI работают внутри Amazon Bedrock [4]
- **Удаление сеансов:** Недоступны сразу после удаления; полное стирание в течение 31 дня [4]
- **Требование для собственного хостинга:** codex 0.154.0 или новее (сервер выполнения exec server) [3]
- **Справочный репозиторий:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Функции Amazon Bedrock Managed Agents for OpenAI

Amazon Bedrock Managed Agents for OpenAI (BMA) - это облачный сервис, представленный AWS в предварительной версии 28 декабря 2026 года.[1] Он запускает ИИ-агентов, созданных на основе моделей OpenAI, избавляя команды разработчиков от необходимости писать собственный агентский цикл (agent loop) или самостоятельно хранить историю диалогов.[1][2]

BMA выполняет управляющую оболочку Codex от OpenAI за конечными точками, спроектированными по образцу OpenAI Agents API по пути /openai/v1/.[1][2] В демонстрационном сценарии AWS финансовый агент сверяет счет поставщика на 18 400 долларов с заказом на закупку 400 кронштейнов для мониторов на сумму 16 000 долларов.[1] Обнаружив завышение суммы на 2 400 долларов, агент приостанавливает оплату и уведомляет сотрудников.[1] AWS также публикует рабочие справочные шаблоны и примеры в репозитории GitHub openai-on-aws/bedrock-managed-agents.[2][5]

Два других сервиса Bedrock носят похожие названия. Claude Managed Agents for Amazon Bedrock, находящийся в предварительной версии с 1 декабря 2026 года, работает с моделями Claude от компании Anthropic.[6][8] Сервис Amazon Bedrock AgentCore позволяет выполнять команды агента и подключать его инструменты.[1][2]

## Возможности, управляемые AWS внутри BMA

AWS берет на себя выполнение агентского цикла, вызовы моделей и хранение истории сеансов в Amazon Bedrock, благодаря чему клиентские приложения могут сосредоточиться на инструментах и бизнес-правилах.[1][2] В таблице ниже перечислены шесть основных функций, которыми AWS управляет внутри BMA.[1]

| Функция | Что выполняет BMA |
| --- | --- |
| Агентский цикл | Вызывает модель, запускает запрошенные инструменты и возвращает результаты до завершения задачи |
| Хранение сеансов | Сохраняет историю диалога, позволяя приостановить работу и возобновить ее спустя часы или дни |
| Сжатие контекста (context compaction) | Сокращает растущие диалоги, чтобы не превышать контекстное окно модели |
| Оркестрация субагентов | При включении распределяет независимые задачи между параллельными субагентами |
| Координация инструментов | Направляет вызовы инструментов в вычислительную среду клиента, на серверы MCP или в AgentCore Gateway |
| Оперативное управление (steering) | Принимает новые инструкции пользователя прямо во время хода выполнения или отменяет активный запуск |

Команды могут сохранять многократно используемые конфигурации агентов в BMA или задавать параметры агента непосредственно при открытии сеанса.[2] К каждому агенту также можно подключить повторно используемые инструкции, называемые навыками (skills), и серверы инструментов Model Context Protocol (MCP).[1][2]

## Три варианта выполнения команд и инструментов

BMA отвечает за работу модели и агентского цикла.[2] Команды и локальные инструменты выполняются в собственном аккаунте AWS клиента или на машине под его контролем.[2] Клиентам доступны три варианта настройки.[1][2]

| Вариант | Что подготавливает клиент | Оптимальное применение |
| --- | --- | --- |
| Без среды (None) | Дополнительная вычислительная среда не требуется | Задачи только для диалога или работа исключительно с удаленными инструментами |
| Собственный хостинг (Self-hosted) | Машина, рабочая область, сеть и сервер выполнения Codex (exec server) | Команды, использующие существующие машины разработчиков или контейнеры |
| AgentCore Runtime | Контейнер AgentCore Runtime с запущенным сервером выполнения | Команды, которым нужны управляемые AWS вычислительные ресурсы в собственном аккаунте |

При использовании собственной машины или контейнера клиентам требуется пакет codex версии 0.154.0 или новее, содержащий коннектор codex exec-server.[3] Сервер выполнения открывает исходящее соединение к BMA и не принимает входящих подключений от сервиса.[2]

## Безопасность, хранение данных и ограничения доступа в предварительной версии

Приложения проходят аутентификацию в BMA с помощью учетных данных ролей AWS IAM и подписи Signature Version 4 (SigV4) вместо API-ключа OpenAI.[1][2] Поскольку AWS размещает модели OpenAI внутри инфраструктуры Amazon Bedrock, BMA не передает данные сеансов или промпты в компанию OpenAI.[4]

BMA хранит элементы и события диалога в зашифрованном виде в регионе AWS данного сеанса до тех пор, пока клиент не удалит сеанс.[4] По умолчанию AWS шифрует сохраненные записи ключом, принадлежащим AWS, но позволяет аккаунтам указать вместо него управляемый клиентом ключ AWS KMS.[1][4] Удаление сеанса мгновенно блокирует доступ к нему, при этом полное стирание данных начинается на 28-й день и завершается в течение 31 дня.[4] Сервис AWS CloudTrail автоматически регистрирует вызовы API управления BMA, тогда как для журналирования событий данных сеанса требуется расширенный селектор событий, что влечет отдельную плату за события данных CloudTrail.[1][4]

В предварительной версии действует одно важное ограничение: BMA не разделяет пользователей внутри одного аккаунта и региона.[4] Любой субъект с разрешениями IAM для сеансов и агентов BMA в этом аккаунте и регионе может просматривать, использовать и удалять все сеансы и всех сохраненных агентов, включая созданные другими пользователями.[4]

## Цены, поддерживаемые регионы и предварительные требования

На этапе предварительной версии AWS не взимает дополнительную плату за сам сервис BMA.[2] Клиенты оплачивают инференс моделей OpenAI по стандартным тарифам Amazon Bedrock.[2][7] С аккаунтов также списывается плата за ресурсы AWS, используемые агентами, включая AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs и сетевую передачу данных.[2] В AWS отмечают, что тарификация BMA может измениться при выходе общедоступной версии (general availability).[2]

Предварительная версия BMA доступна в четырех регионах AWS:[2]

- Восток США (Северная Вирджиния, us-east-1)[2]
- Восток США (Огайо, us-east-2)[2]
- Запад США (Орегон, us-west-2)[2]
- Азиатско-Тихоокеанский регион (Мумбаи, ap-south-1)[2]

Азиатско-Тихоокеанский регион (Сеул) не входит в список регионов предварительной версии.[2] Для начала работы необходимы аккаунт AWS в поддерживаемом регионе, доступ к моделям OpenAI в Bedrock и две роли IAM.[1][3] Клиенты указывают модели с помощью идентификатора профиля инференса с географическим префиксом, например us.openai.gpt-5.4 (только для США) или global.openai.gpt-5.6-luna (любой коммерческий регион).[1][3] В регионе Мумбаи сервис BMA принимает только префиксы профилей инференса global и in.[3]

## Частые вопросы

### Что такое Amazon Bedrock Managed Agents for OpenAI?

Amazon Bedrock Managed Agents for OpenAI (BMA) - это сервис AWS в предварительной версии, запущенный 28 декабря 2026 года, который выполняет агентский цикл Codex от OpenAI на платформе Amazon Bedrock. AWS управляет хранением диалогов, маршрутизацией инструментов и вызовами моделей, а команды выполняются в вычислительной среде под контролем клиента. [1][2]

### Сколько стоит Amazon Bedrock Managed Agents for OpenAI?

В период действия предварительной версии AWS не взимает отдельную плату за BMA. Клиенты оплачивают использование моделей OpenAI по тарифам Amazon Bedrock, а также сопутствующие ресурсы AWS, такие как AgentCore Runtime, S3, CloudWatch Logs и передачу данных по сети. В AWS уточняют, что при переходе к общедоступной версии расценки на BMA могут измениться. [2][7]

### Нужен ли API-ключ OpenAI для использования Amazon Bedrock Managed Agents?

Нет, разработчикам не нужен API-ключ OpenAI для работы с BMA. Приложения подписывают запросы с помощью учетных данных ролей AWS IAM и протокола SigV4, а AWS запускает модели OpenAI внутри Amazon Bedrock без передачи данных сеансов в OpenAI. [2][4]

### Где Amazon Bedrock Managed Agents выполняет команды и инструменты?

Команды и локальные инструменты запускаются за пределами управляемого цикла Bedrock в среде выполнения, контролируемой клиентом. Команды могут обойтись без локальной среды для полностью удаленных задач, использовать собственную машину с установленным пакетом codex версии 0.154.0 или новее либо запустить контейнер Amazon Bedrock AgentCore Runtime. [1][2][3]

### Вышел ли сервис Amazon Bedrock Managed Agents for OpenAI в общедоступную версию?

Нет, по состоянию на декабрь 2026 года BMA находится на стадии предварительной версии, а не в статусе общедоступного релиза. AWS предоставляет предварительный доступ в четырех регионах: Восток США (Северная Вирджиния, us-east-1), Восток США (Огайо, us-east-2), Запад США (Орегон, us-west-2) и Азиатско-Тихоокеанский регион (Мумбаи, ap-south-1), тогда как Сеул в этот список не включен. [1][2]

### Чем Bedrock Managed Agents for OpenAI отличается от Claude Managed Agents в Bedrock?

Amazon Bedrock Managed Agents for OpenAI работает с моделями OpenAI и использует агентский цикл Codex от OpenAI. Сервис Claude Managed Agents for Amazon Bedrock, находящийся в предварительной версии с 1 декабря 2026 года, предназначен для запуска моделей Claude от Anthropic. [1][6][8]

## Фразы для цитирования

- 28 декабря 2026 года AWS запустила предварительную версию сервиса Amazon Bedrock Managed Agents for OpenAI (BMA), выполняющего агентский цикл Codex от OpenAI на платформе Amazon Bedrock. [1]
- BMA предоставляет конечные точки, соответствующие формату OpenAI Agents API по пути /openai/v1/, и аутентифицирует вызовы с помощью AWS IAM и SigV4 вместо API-ключа OpenAI. [2]
- На этапе предварительной версии AWS не берет отдельную плату за BMA, выставляя клиентам счета только за инференс моделей OpenAI в Bedrock и ресурсы AWS, такие как AgentCore Runtime, ECR, S3, CloudWatch Logs и сеть. [2][7]
- Предварительная версия BMA доступна в четырех регионах AWS: us-east-1, us-east-2, us-west-2 и ap-south-1 (Мумбаи). [2]
- BMA хранит данные диалогов в зашифрованном виде в регионе AWS сеанса без отправки в OpenAI, немедленно закрывает доступ к удаленным сеансам и полностью стирает их в течение 31 дня. [4]
- В предварительной версии BMA отсутствует изоляция на уровне отдельных пользователей, поэтому любой обладатель доступа IAM к сеансам и агентам BMA в том же аккаунте и регионе может просматривать, использовать и удалять их все. [4]
- Для работы BMA требуются идентификаторы профилей инференса с географическими префиксами (в регионе Мумбаи поддерживаются только префиксы global. и in.), а для сред выполнения на собственном хостинге необходим пакет codex версии 0.154.0 или новее. [3]

## Хронология

- 2026-12-01: AWS анонсировала предварительную версию Claude Managed Agents for Amazon Bedrock, аналогичного сервиса для моделей Claude от Anthropic. [8]
- 2026-12-28: AWS запустила предварительную версию Amazon Bedrock Managed Agents for OpenAI (BMA) в четырех регионах AWS. [1][2]

## Источники

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. опубликовано 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (проверено 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (проверено 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (проверено 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (проверено 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (проверено 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. опубликовано 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (проверено 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (проверено 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). опубликовано 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (проверено 2026-12-29; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Версия 8438a17d, 2026-12-29. https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai)
