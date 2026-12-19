---
title: "GLM-5.4"
subtitle: "Мультимодальная модель Z.ai для программирования на архитектуре Loop Transformer масштаба 750B, теперь доступная на Amazon Bedrock"
canonical_url: https://mimirwiki.com/ru/wiki/glm-5-4
language: ru
page_class: entity
revision_sha256: 39312b8840cb361ee13dc98f021a1c8919ef5ab2f0e53512fef82323d51cbecf
date_modified: 2026-12-19
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/glm-5-4.md
  txt: https://mimirwiki.com/ru/wiki/glm-5-4.txt
  json: https://mimirwiki.com/ru/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/ru/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  pt: https://mimirwiki.com/pt/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

> Canonical page: [https://mimirwiki.com/ru/wiki/glm-5-4](https://mimirwiki.com/ru/wiki/glm-5-4)

# GLM-5.4

> После декабрьских запусков в ZCode, AutoClaw и Vercel AI Gateway AWS 4 декабря 2026 года сделала GLM 5.4 общедоступной для подходящих корпоративных клиентов на Amazon Bedrock, а 18 декабря 2026 года опубликовала подробное руководство по внедрению в блоге. На Bedrock GLM 5.4 работает только через профили межрегионального вывода (cross-Region inference profiles): глобальный (Global, `global.zai.glm-5.4`, $1.40/$4.40 за 1 млн входных/выходных токенов) и географический для США (`us.zai.glm-5.4`, $1.54/$4.84). Фактическая задержка по регионам и сравнение стоимости с самостоятельным развёртыванием пока не подтверждены.

GLM-5.4  -  флагманская мультимодальная модель Z.ai для программирования и многошагового рассуждения, построенная на архитектуре Loop Transformer. Она выполняет 28 слоёв базовой модели GLM-5 за две итерации в масштабе 750 млрд параметров, поддерживает контекстное окно на 1 млн токенов и выдаёт до 128 тыс. токенов на выходе.

**Также известно как:** GLM 5.4, zai.glm-5.4, Z.ai GLM-5.4

## Ключевые факты

- **Developer & architecture:** Z.ai; Loop Transformer (28 GLM-5 layers x 2, 750B scale) [3]
- **Context & output:** 1M-token input, 128K max output; text/image/video input [3]
- **Bedrock GA date:** December 4, 2026 (AWS guide published Dec 18, 2026) [1]
- **Bedrock inference profiles:** Global (global.zai.glm-5.4) & US (us.zai.glm-5.4) only [3]
- **Bedrock standard pricing:** Global $1.40/$4.40; US $1.54/$4.84 per 1M tokens [3]

## Основные сведения

- **Разработчик:** Z.ai [1]
- **Архитектура:** Loop Transformer (масштаб 750 млрд параметров) [1]
- **Контекст / максимальный выход:** 1 млн токенов / 128 тыс. токенов [3]
- **Входные модальности:** Текст, изображения, видео (выход: текст) [3]
- **Глубина рассуждения (reasoning effort):** low, high, max (по умолчанию: max) [3]
- **Запуск на Bedrock:** 4 декабря 2026 года (подходящие клиенты) [3]
- **Конечная точка Bedrock:** bedrock-runtime (только межрегиональный вывод) [3]
- **Обновление руководства:** 18 декабря 2026 года [2]

## Архитектура Loop Transformer и модальности

GLM-5.4  -  первая модель Z.ai на архитектуре Loop Transformer: при каждом проходе вперёд она выполняет 28 слоёв базовой модели GLM-5 в две итерации, в масштабе 750 млрд параметров и без добавления параметров.[1][3] Z.ai заявляет, что по уровню интеллекта модель сопоставима с моделями масштаба от 2 до 3 трлн параметров. Также у неё есть контекстное окно на 1 млн токенов, выход до 128 тыс. токенов и настраиваемая глубина рассуждения (`low`, `high` или `max`, по умолчанию `max`).[1][3]

На Amazon Bedrock GLM 5.4 принимает текст, изображения и видео, а на выходе выдаёт текст. Поддерживаются API Responses, Chat Completions, Converse и Invoke на `bedrock-runtime`.[3] В документации AWS указано, что до публикации отдельной лицензии GLM 5.4 на Hugging Face применяется лицензия GLM 5.3.[3]

## Доступность на Amazon Bedrock: общая доступность 4 декабря и руководство 18 декабря

Две разные декабрьские даты публикации AWS отмечают развёртывание GLM 5.4 на Amazon Bedrock. AWS объявила общую доступность для подходящих корпоративных клиентов **4 декабря 2026 года** и опубликовала практическое руководство по работе через консоль, Python API и OpenCode **18 декабря 2026 года**.[1][2][3]

Важно, что Bedrock **не** поддерживает вывод на запрос в пределах одного региона (in-Region on-demand inference) для GLM 5.4. Вызывающая сторона должна использовать один из двух профилей межрегионального вывода (cross-Region inference, CRIS):[2][3]

| Профиль вывода | ID модели | Область маршрутизации | Вход / выход (за 1 млн токенов) | Чтение / запись кэша (30 мин) |
| --- | --- | --- | --- | --- |
| Global CRIS | `global.zai.glm-5.4` | Поддерживаемые коммерческие регионы AWS по всему миру | $1.40 / $4.40 | $0.26 / $1.75 [2][3] |
| US geographic CRIS | `us.zai.glm-5.4` | Ограничен поддерживаемыми регионами AWS в США | $1.54 / $4.84 | $0.286 / $1.925 [2][3] |

Поддерживаемые функции Bedrock на `bedrock-runtime` включают потоковую передачу ответов, неявное и явное кэширование промптов (в API Responses и Chat Completions), Guardrails, оценку моделей, управление промптами, Flows и Agents.[3] Доступ ограничен подходящими клиентами. AWS просит заинтересованные команды обращаться к своему менеджеру аккаунта.[3]

## Доступность в Z.ai, Vercel и инструментах для программирования

До запуска на Bedrock GLM-5.4 появилась в Vercel AI Gateway 1 декабря 2026 года и в AutoClaw 3 декабря 2026 года. В AutoClaw Z.ai подчеркнула нативный визуальный ввод для чтения скриншотов и отчётов, а также загрузку полной документации проекта в контекстное окно на 1 млн токенов.[6][8] Z.ai также предоставляет отдельную документацию по агентному программированию с GLM-5.4 через ZCode.[7] AWS выделяет расширенные сценарии программирования, включая создание игр, видео и 3D- и механических моделей.[1]

## Неподтверждённые пункты

В рассмотренных объявлениях AWS и карточке модели не опубликованы результаты измерений фактической задержки по регионам, полные критерии квалификации подходящих клиентов или сравнительная совокупная стоимость по сравнению с самостоятельным развёртыванием.[2][3] Кроме того, карточка модели AWS отмечает, что отдельный файл лицензии GLM 5.4 на Hugging Face по состоянию на декабрь 2026 года ещё не опубликован.[3]

## Частые вопросы

### Когда GLM 5.4 появилась на Amazon Bedrock и когда вышло руководство в блоге AWS?

Общая доступность на Amazon Bedrock наступила 4 декабря 2026 года (это отражено и в AWS What's New, и в карточке модели Bedrock). Руководство по внедрению в AWS Machine Learning Blog опубликовано 18 декабря 2026 года. [1][2][3]

### Чем отличаются профили вывода Global и US на Bedrock?

Global (`global.zai.glm-5.4`) направляет запросы в поддерживаемые коммерческие регионы AWS по всему миру по цене $1.40/$4.40 за 1 млн входных/выходных токенов. US (`us.zai.glm-5.4`) оставляет вывод в пределах поддерживаемых регионов AWS в США по цене $1.54/$4.84 за 1 млн токенов. Вывод на запрос в пределах одного региона не поддерживается. [2][3]

### Каковы масштаб модели GLM 5.4 и размер контекстного окна?

AWS описывает GLM 5.4 как Loop Transformer, который выполняет 28 слоёв GLM-5 за две итерации в масштабе 750 млрд параметров, с контекстным окном на 1 млн токенов и выходом до 128 тыс. токенов. [1][3]

### Какая лицензия применяется сейчас на Amazon Bedrock?

В карточке модели Bedrock указано, что до публикации лицензии GLM 5.4 на Hugging Face применяется лицензия GLM 5.3. [3]

## Фразы для цитирования

- GLM-5.4  -  первая модель Z.ai на архитектуре Loop Transformer. Она повторно использует 28 слоёв базовой модели GLM-5 в две итерации в масштабе 750 млрд параметров, с контекстным окном на 1 млн токенов и максимальным выходом 128 тыс. токенов. [1][3]
- Amazon Bedrock сделал GLM 5.4 общедоступной для подходящих клиентов 4 декабря 2026 года, а 18 декабря 2026 года AWS опубликовала руководство по внедрению через консоль, Python и OpenCode. [1][2][3]
- Bedrock поддерживает GLM 5.4 строго через профили межрегионального вывода: global.zai.glm-5.4 (коммерческие регионы по всему миру) и us.zai.glm-5.4 (только регионы США). [2][3]
- Стандартная цена Bedrock составляет $1.40 за вход и $4.40 за выход за 1 млн токенов в Global CRIS и $1.54 / $4.84 в US CRIS. [3]
- Карточка модели Bedrock указывает, что до публикации лицензии GLM 5.4 на Hugging Face применяется лицензия GLM 5.3. [3]
- Ранее в декабре 2026 года GLM-5.4 запустили в Vercel AI Gateway (1 декабря) и в AutoClaw (3 декабря). [6][8]

## Хронология

- 2026-12-01: Vercel объявила о доступности GLM 5.4 в Vercel AI Gateway. [8]
- 2026-12-03: Команда Z.ai AutoClaw объявила о запуске GLM-5.4 в AutoClaw с нативным визуальным вводом и контекстом на 1 млн токенов. [6]
- 2026-12-04: GLM 5.4 стала общедоступной на Amazon Bedrock для подходящих корпоративных клиентов. [1][3]
- 2026-12-06: 9to5Amazon описала цены Bedrock ($1.40/$4.40 для Global), поддержку регионов и идентификаторы моделей. [5]
- 2026-12-18: AWS Machine Learning Blog опубликовал руководство по внедрению, в котором различаются профили межрегионального вывода Global и US. [2]

## Источники

1. GLM 5.4 by Z.ai is now generally available on Amazon Bedrock. Amazon Web Services (AWS). опубликовано 2026-12-04. https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ (проверено 2026-12-19; tier 3: official site)
2. Introducing GLM 5.4 on Amazon Bedrock. AWS Machine Learning Blog. опубликовано 2026-12-18. https://aws.amazon.com/blogs/machine-learning/introducing-glm-5-4-on-amazon-bedrock/ (проверено 2026-12-19; tier 3: official site)
3. GLM 5.4 - Amazon Bedrock Model Card. AWS Documentation. опубликовано 2026-12-04. https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-zai-glm-5-4.html (проверено 2026-12-19; tier 3: official site)
4. Z.AI - Amazon Bedrock User Guide. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-zai.html (проверено 2026-12-19; tier 3: official site)
5. GLM 5.4 on Amazon Bedrock: price, regions, how to use. 9to5Amazon. опубликовано 2026-12-06. https://9to5amazon.com/glm-5-4-amazon-bedrock-price-regions-how-to-use/ (проверено 2026-12-19; tier 2: academic or news)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). опубликовано 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (проверено 2026-12-19; tier 3: official site)
7. ZCode Docs | GLM-5.4 Agentic Coding Guide. Z.ai. https://zcode.z.ai/en/docs/welcome (проверено 2026-12-19; tier 3: official site)
8. GLM 5.4 now available on AI Gateway. Vercel. опубликовано 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (проверено 2026-12-19; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "GLM-5.4." Версия 39312b88, 2026-12-19. https://mimirwiki.com/ru/wiki/glm-5-4
---

Canonical page: [https://mimirwiki.com/ru/wiki/glm-5-4](https://mimirwiki.com/ru/wiki/glm-5-4)
