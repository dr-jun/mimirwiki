---
title: "Amazon Shopping MCP"
subtitle: "Протокол межагентной коммерции, который связывает поиск товаров в Instinct с оформлением покупки в Alexa for Shopping"
canonical_url: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
language: ru
page_class: entity
revision_sha256: 2df9163be9f3ae0e1a79440c06b351acc1de7ae54ffca0c1211d8b95db3b4fa8
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  es: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/ru/wiki/amazon-shopping-mcp](https://mimirwiki.com/ru/wiki/amazon-shopping-mcp)

# Amazon Shopping MCP

> Интеграция доступна всем пользователям Instinct в США через iMessage и RCS без привязки аккаунта Amazon. Она объединяет персональный контекст Instinct с каталогом Amazon, насчитывающим сотни миллионов товаров. Однако Instinct не может завершить покупку: пользователь переходит по ссылке в Alexa for Shopping на сайте или в приложении Amazon, где изучает детали и оформляет заказ. TechCrunch отметила, что этот шаг контрастирует с блокировкой агента Muse от Meta в сентябре 2026 года.

Shopping Model Context Protocol (MCP) от Amazon  -  интеграция межагентной коммерции, представленная 21 декабря 2026 года. Она позволяет внешнему ИИ-ассистенту (первым стал Instinct) получать персонализированные рекомендации товаров от Alexa for Shopping, при этом вход в аккаунт и оформление покупки остаются внутри Amazon.

**Также известно как:** Amazon Shopping Model Context Protocol, Партнёрство Amazon и Instinct, MCP Alexa for Shopping

## Ключевые факты

- **Дата запуска:** 21 декабря 2026 года (только США) [1]
- **Первый партнёр:** Instinct (iMessage и RCS) [1]
- **Основа протокола:** Shopping MCP (Model Context Protocol) [1]
- **Нужен ли аккаунт:** Для поиска нет, для оформления покупки да [1]
- **Обработчик покупки:** Alexa for Shopping (приложение и веб-сайт Amazon) [2]

## Основные сведения

- **Название интеграции:** Amazon Shopping MCP [1]
- **Оператор:** Amazon (AI Commerce) [1]
- **Первый внешний агент:** Instinct (основатель: Ноа Шинн) [1]
- **Дата запуска:** 21 декабря 2026 года [1]
- **Каналы:** iMessage и RCS (пользователи в США) [1]
- **Охват каталога:** Сотни миллионов товаров [1]
- **Целевой переход:** Alexa for Shopping (приложение / веб-сайт) [2]
- **Базовый стандарт:** Model Context Protocol (MCP) [6]

## Обзор Amazon Shopping MCP и запуск с Instinct

21 декабря 2026 года **Amazon** объявила о партнёрстве с персональным ИИ-ассистентом **Instinct** (основатель  -  **Ноа Шинн**). Это первое публично объявленное соглашение, которое подключает внешнего ИИ-агента к магазину Amazon через **Shopping Model Context Protocol (MCP)** от Amazon.[1][2][3] **MCP**  -  открытый стандарт (поддерживается в репозитории `modelcontextprotocol`, с ревизиями спецификации, например `2025-11-25`), предназначенный для подключения ИИ-моделей к внешним инструментам и источникам данных.[6][7][8]

Эд Банти, вице-президент Amazon по AI Commerce, сообщил, что интеграция позволяет **пользователям Instinct в США** в **iMessage и RCS** получать персонализированные рекомендации от **Alexa for Shopping** по каталогу Amazon, насчитывающему сотни миллионов товаров.[1][5]

## Рабочий процесс Amazon Shopping MCP и модель передачи пользователя

Интеграция разделяет **поиск товаров** и **оформление покупки**:[1][2]

| Этап | Платформа | Нужен аккаунт? |
| --- | --- | --- |
| Поиск и фильтрация | Instinct (iMessage / RCS) | Не нужна настройка и вход в Amazon |
| Детальное изучение и корзина | Alexa for Shopping (приложение / веб-сайт Amazon) | Необязательно до покупки |
| Финальное оформление | Приложение / веб-сайт Amazon | Да (вход в аккаунт Amazon) |

Amazon привела примеры, такие как беговые кроссовки для марафона или ингредиенты для яблочного пирога с подбором по почтовому индексу. Компания пояснила, что Instinct запоминает указанные пользователем предпочтения между разговорами, уточняет варианты и передаёт пользователю **ссылку-переход**, по которой тот продолжает работу в **Alexa for Shopping** на сайте или в приложении Amazon: может просмотреть сопутствующие товары и цены и безопасно оформить покупку.[1][3]

## Стратегический контекст Amazon Shopping MCP

TechCrunch и The Next Web описали модель Instinct как подход генерации лидов, который позволяет Amazon участвовать в агентной коммерции **на собственных условиях**, не уступая контроль над оплатой и комиссию с транзакций.[2][3] TechCrunch отметила, что в **сентябре 2026 года** Amazon **заблокировала агента покупок Muse от Meta** на своей платформе после того, как Meta заявила, что Muse может получать процент от транзакций, совершённых через этого агента.[2][3]

Коммерческие условия между Amazon и Instinct **не раскрыты**.[2]

## Неподтверждённые детали Amazon Shopping MCP

По состоянию на 22 декабря 2026 года в проанализированных источниках не раскрыты **финансовые условия и условия разделения выручки** по сделке с Instinct, **технические спецификации API и схем** собственной конечной точки Shopping MCP от Amazon, **сроки международного запуска** за пределами США, а также **сроки подключения других внешних ИИ-агентов**.[1][2]

## Частые вопросы

### Что такое Amazon Shopping MCP?

Это интеграция межагентной коммерции Amazon, построенная на концепции Model Context Protocol (MCP). Она позволяет внешним ИИ-ассистентам, таким как Instinct, запрашивать персонализированные рекомендации товаров Amazon у Alexa for Shopping. [1][3]

### Можно ли купить товары прямо внутри Instinct?

Нет. Instinct занимается поиском и рекомендациями, а затем предоставляет ссылку для продолжения в Alexa for Shopping в приложении или на сайте Amazon, где и оформляется покупка. [1][2]

### Нужно ли пользователям Instinct привязывать аккаунт Amazon?

Нет, для поиска рекомендаций Amazon в Instinct через iMessage или RCS не нужны аккаунт и настройка. Однако для оформления покупки требуется вход в аккаунт Amazon. [1][2]

### Чем это отличается от позиции Amazon по Muse от Meta?

TechCrunch сообщила, что в сентябре 2026 года Amazon заблокировала Muse от Meta из-за опасений, что агенты будут получать часть транзакций. Instinct же возвращает покупателей в приложение или на сайт Amazon для оформления покупки. [2][3]

### Где доступна интеграция Amazon и Instinct?

На момент запуска 21 декабря 2026 года она доступна всем пользователям Instinct в США через iMessage и RCS. [1][5]

## Фразы для цитирования

- 21 декабря 2026 года Amazon заключила партнёрство с Instinct через Shopping Model Context Protocol (MCP) Amazon для межагентных рекомендаций товаров. [1][3]
- Функция доступна всем пользователям Instinct в США через iMessage и RCS, при этом для поиска товаров не требуется привязка аккаунта Amazon. [1][5]
- Instinct не может завершить покупку: пользователь переходит по ссылке-переходу в Alexa for Shopping в приложении или на сайте Amazon для оформления заказа. [1][2]
- Коммерческие условия партнёрства Amazon и Instinct не раскрыты. [2]
- Ранее, в сентябре 2026 года, Amazon заблокировала агента покупок Muse от Meta на своей платформе электронной коммерции. [2][3]

## Хронология

- 2026-09: Amazon блокирует агента покупок Muse от Meta на своей платформе электронной коммерции. [2]
- 2026-12-21: Amazon и Instinct запускают рекомендации товаров в iMessage и RCS для пользователей в США на базе Shopping MCP и Alexa for Shopping. [1][2]

## Источники

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. опубликовано 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (проверено 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. опубликовано 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (проверено 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). опубликовано 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (проверено 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (проверено 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). опубликовано 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (проверено 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (проверено 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (проверено 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (проверено 2026-12-22; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Amazon Shopping MCP." Версия 2df9163b, 2026-12-22. https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/ru/wiki/amazon-shopping-mcp](https://mimirwiki.com/ru/wiki/amazon-shopping-mcp)
