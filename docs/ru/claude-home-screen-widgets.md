---
title: "Виджеты главного экрана Claude (Claude Home Screen Widgets)"
subtitle: "Бета-функция мобильных приложений Claude от Anthropic для создания пользовательских виджетов iOS, iPadOS и Android из чата"
canonical_url: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
language: ru
page_class: entity
revision_sha256: 02ec54de803af5baff6123faa3a80248f1dceb59c21c46c08af1b1fd0ea5f65c
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  es: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/ru/wiki/claude-home-screen-widgets](https://mimirwiki.com/ru/wiki/claude-home-screen-widgets)

# Виджеты главного экрана Claude (Claude Home Screen Widgets)

> Анонсированная 14 декабря 2026 года функция Claude Home Screen Widgets доступна в бета-версии для индивидуальных подписчиков тарифов Pro, Max и Ultra на iOS 26.4 и выше, iPadOS 26.4 и выше, а также Android 12 и выше (с Android System WebView 140 и выше). Созданные виджеты сохраняются в Artifacts, могут подключаться к одному одобренному приложению или веб-сайтам с явного разрешения и автоматически обновляются в фоновом режиме (обычно каждые 15–60 минут).

Claude Home Screen Widgets представляет собой бета-функцию в мобильных приложениях Claude компании Anthropic, позволяющую пользователям описать персонализированную информационную панель на естественном языке в чате и разместить её на главном экране iPhone, iPad или устройства Android. Она отличается от стандартного виджета быстрого доступа Claude, открывающего новый чат.

**Также известно как:** Виджеты Claude, Claude Phone Widgets, Claude Home Screen Widgets

## Ключевые факты

- **Разработчик:** Anthropic (мобильные приложения Claude) [1]
- **Анонс бета-версии:** 14 декабря 2026 года (на 2026-12-16) [1]
- **Подходящие тарифы:** Индивидуальные тарифы Pro, Max и Ultra (бета) (на 2026-12-16) [2]
- **Требования Apple:** iOS 26.4+ или iPadOS 26.4+ (очень большой: iOS 27) (на 2026-12-16) [3]
- **Требования Android:** Android 12+ и Android System WebView 140+ (на 2026-12-16) [4]

## Основные сведения

- **Название функции:** Claude Home Screen Widgets [2]
- **Разработчик:** Anthropic [1]
- **Основной продукт:** Claude (приложения для iOS, iPadOS, Android) [2]
- **Этап выпуска:** Бета (анонсирована 14 декабря 2026 года) [1]
- **Доступность аккаунтов:** Индивидуальные тарифы Pro, Max и Ultra [2]
- **Хранение и изменение:** Сохраняются в Artifacts; редактируются в чате [3]
- **Фоновое обновление:** Обычно каждые 15–60 минут (пауза через 7 дней неактивности) [1]

## Создание Claude Home Screen Widgets и работа с Artifacts

Представленная Anthropic 14 декабря 2026 года функция Claude Home Screen Widgets позволяет пользователям мобильных устройств создавать персональные мини-панели, описывая желаемое содержимое и внешний вид в чате Claude или начиная с шаблонов в разделе Settings > Widgets.[1][2][3][4] Anthropic отмечает, что виджеты нельзя создавать в чатах инкогнито (incognito chats), а наилучшие результаты дают новейшие модели Opus или Sonnet.[3][4]

После создания виджеты сохраняются в Artifacts, чтобы пользователи могли открывать их повторно, изменять или устранять неполадки в чате (включая опцию 'Fix with Claude', если виджет не загружается) без распространения программ через магазин приложений.[3][5] На устройствах Apple небольшие виджеты также могут отображаться в StandBy, CarPlay и на экране блокировки iPad, тогда как iOS скрывает виджеты, если в приложении Claude включена блокировка по Face ID или Touch ID.[3][6]

## Требования платформ, разрешения и режим обновления

Справочный центр Anthropic задаёт отдельные требования к операционной системе для устройств Apple и Android, а также правила доступа для каждого виджета.[1][3][4]

| Платформа | Минимальная ОС / Среда | Ключевые примечания | Источник |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 или iPadOS 26.4 и выше | Для очень большого размера нужен iPhone с iOS 27; маленькие виджеты работают в StandBy и CarPlay | [3][6] |
| Android | Android 12 и выше, Android System WebView 140+ | Отличается от стандартного виджета запуска нового чата Claude | [4] |

Каждый виджет может подключаться к одному приложению, связанному с Claude, или к одобренным пользователем веб-сайтам, причём Claude запрашивает разрешение до предоставления доступа.[1][3][4] Виджеты продолжают обновляться при закрытом приложении Claude, обычно каждые 15–60 минут, однако фоновые обновления приостанавливаются, если пользователь не открывает приложение Claude в течение семи дней.[1] Anthropic также указывает, что виджеты, поручающие Claude выполнение задач, могут расходовать лимиты использования тарифного плана.[1][3]

## Опубликованные сценарии использования и независимые обзоры

Anthropic привела примеры запросов, включая панели подготовки к встречам с кнопками подключения, контрольные списки с обратным отсчётом до запуска, просмотрщики заказов магазина для Android, подключённые к электронным таблицам, и таблицы счёта.[1][6] Независимые публикации в TechCrunch и MacRumors охарактеризовали функцию как локальные мини-приложения, создаваемые на естественном языке и позволяющие размещать динамические представления на базе Claude непосредственно рядом со стандартными мобильными приложениями.[5][6]

## Охват статьи и неподтверждённые сведения о Claude Home Screen Widgets

Эта статья основана на анонсе функции от Anthropic от 14 декабря 2026 года, официальном журнале изменений, документации Справочного центра для iOS и Android, а также независимых публикациях TechCrunch и MacRumors.[1][2][3][4][5][6]

По состоянию на 16 декабря 2026 года дата общего выпуска после бета-тестирования, статус развёртывания по отдельным учётным записям и фактические интервалы обновления в конкретных подключённых сторонних приложениях остаются неподтверждёнными.[1][3][4]

## Частые вопросы

### Кто может использовать Claude Home Screen Widgets?

По состоянию на 14 декабря 2026 года функция доступна в бета-режиме для индивидуальных подписчиков Claude Pro, Max и Ultra, использующих обновлённое мобильное приложение Claude на поддерживаемых устройствах iOS, iPadOS и Android. [1][2][3][4]

### Какие версии операционной системы требуются?

Для устройств Apple требуются iOS 26.4 или iPadOS 26.4 и выше (для очень большого размера на iPhone требуется iOS 27), а для устройств Android требуются Android 12 и выше и Android System WebView 140 и выше. [3][4]

### Как виджеты Claude получают доступ к данным и обновляются?

Каждый виджет может использовать одно подключённое приложение или одобренные веб-сайты с разрешения пользователя, обычно обновляется каждые 15–60 минут при закрытом приложении Claude и приостанавливает обновления, если приложение не открывалось семь дней. [1][3]

### Учитываются ли Claude Home Screen Widgets в лимитах использования?

Anthropic сообщает, что виджеты могут обращаться к Claude для обобщения или обработки информации, и задачи, порученные Claude, могут учитываться в лимитах использования подписчика. [1][3]

## Фразы для цитирования

- 14 декабря 2026 года Anthropic запустила Claude Home Screen Widgets в бета-версии для индивидуальных тарифов Pro, Max и Ultra на iOS, iPadOS и Android. [1][2]
- Официальная документация Справочного центра Claude указывает минимальные требования: iOS 26.4 или iPadOS 26.4 на устройствах Apple (iOS 27 для очень больших виджетов на iPhone) и Android 12 с Android System WebView 140 и выше на Android. [3][4]
- Пользовательские виджеты создаются через чат Claude или шаблоны в Settings > Widgets, сохраняются в Artifacts и не могут быть созданы в чатах инкогнито. [3][4]
- Каждый виджет может подключаться к одному связанному пользователем приложению или одобренным веб-сайтам с явного разрешения и обычно обновляется каждые 15–60 минут, приостанавливаясь, если приложение Claude не открывается семь дней. [1][3]
- Независимые обзоры TechCrunch и MacRumors описали Claude Home Screen Widgets как мини-приложения на естественном языке, размещаемые прямо на главных экранах мобильных устройств без публикации в магазинах приложений. [5][6]

## Хронология

- 2026-12-14: Anthropic анонсирует бета-версию Claude Home Screen Widgets для подписчиков Pro, Max и Ultra и публикует руководства Справочного центра для iOS и Android. [1][2][3][4][6]
- 2026-12-15: TechCrunch сообщает о запуске компанией Anthropic пользовательских виджетов Claude на iOS и Android. [5]

## Источники

1. Make your own phone widgets with Claude. Anthropic (Claude). опубликовано 2026-12-14. https://claude.com/resources/articles/make-widgets (проверено 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). опубликовано 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (проверено 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. опубликовано 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (проверено 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. опубликовано 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (проверено 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. опубликовано 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (проверено 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. опубликовано 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (проверено 2026-12-16; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Виджеты главного экрана Claude (Claude Home Screen Widgets)." Версия 02ec54de, 2026-12-16. https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/ru/wiki/claude-home-screen-widgets](https://mimirwiki.com/ru/wiki/claude-home-screen-widgets)
