---
title: "Google Antigravity"
subtitle: "Агентная платформа разработки ПО от Google с настольным приложением, веб-версией, CLI и облачными удалёнными агентами (Remote Agents)"
canonical_url: https://mimirwiki.com/ru/wiki/google-antigravity
language: ru
page_class: entity
revision_sha256: dc08990dd4e4e3808a0d6f2eaf0344162cd6d49413ce73839f4277b7cfca9246
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/ru/wiki/google-antigravity.md
  txt: https://mimirwiki.com/ru/wiki/google-antigravity.txt
  json: https://mimirwiki.com/ru/wiki/google-antigravity.json
  jsonld: https://mimirwiki.com/ru/wiki/google-antigravity.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity
  ko: https://mimirwiki.com/ko/wiki/google-antigravity
  ja: https://mimirwiki.com/ja/wiki/google-antigravity
  zh: https://mimirwiki.com/zh/wiki/google-antigravity
  es: https://mimirwiki.com/es/wiki/google-antigravity
  de: https://mimirwiki.com/de/wiki/google-antigravity
  fr: https://mimirwiki.com/fr/wiki/google-antigravity
  pt: https://mimirwiki.com/pt/wiki/google-antigravity
  it: https://mimirwiki.com/it/wiki/google-antigravity
  hi: https://mimirwiki.com/hi/wiki/google-antigravity
  ar: https://mimirwiki.com/ar/wiki/google-antigravity
---

> Canonical page: [https://mimirwiki.com/ru/wiki/google-antigravity](https://mimirwiki.com/ru/wiki/google-antigravity)

# Google Antigravity

> Впервые представленная 20 ноября 2025 года, Google Antigravity объединяет агент-ориентированное настольное приложение, редактор, CLI и встроенный браузер. В декабре 2026 года Google выпустила v2.42.0 (17 декабря), опубликовала материал об интеграции Gemini Helium (18 декабря) и подтвердила доступность удалённых агентов (Remote Agents) на всех личных тарифах (Free, Google AI Plus, Pro и Ultra), а также на подходящих организационных тарифах Gemini Team и Google Workspace с оплатой по мере использования (PAYG).

Google Antigravity: агентная платформа разработки ПО от Google, которая позволяет разработчикам делегировать задачи по написанию кода автономным ИИ-агентам через настольное приложение, веб-интерфейс, CLI (agy) и встроенный браузер. По состоянию на декабрь 2026 года работает версия v2.42.0, интегрирована модель Gemini Helium, а облачные удалённые агенты (Remote Agents) открыты для всех личных тарифных планов Google.

**Также известно как:** Приложение Antigravity, Удалённые агенты Antigravity, 구글 앤티그래비티

## Ключевые факты

- **Разработчик:** Google [7]
- **Первый анонс:** 2025-11-20 [7]
- **Последнее обновление журнала изменений:** v2.42.0 (2026-12-17) (на 2026-12-21) [3]
- **Доступ к Remote Agents:** Все личные тарифы (Free, Plus, Pro, Ultra) [8]
- **Недавняя интеграция модели:** Gemini Helium (запись в блоге от 2026-12-18) [10]

## Основные сведения

- **Название платформы:** Google Antigravity [1]
- **Разработчик:** Google [7]
- **Запуск:** 20 ноября 2025 года [7]
- **Версия журнала изменений:** v2.42.0 (17 декабря 2026 года) [3]
- **Remote Agents (личные тарифы):** Free, Google AI Plus, Pro, Ultra [8]
- **Минимальная версия локальных клиентов:** Приложение 2.40.0+ / CLI 1.5.28+ (веб: без ограничений) [8]
- **Запланированные автоматизации в облаке:** Pro, Ultra, Gemini Team, Workspace PAYG [8]
- **Связанный инструмент:** Google Antigravity CLI (agy) [2]

## Область Google Antigravity и различие между Remote Agents и Remote Control

Представленный 20 ноября 2025 года, **Google Antigravity** является агентной платформой разработки ПО от Google. Она охватывает настольное приложение, веб-интерфейс, рабочие процессы в редакторе, встроенный браузер и сопутствующий [Google Antigravity CLI](https://mimirwiki.com/ru/wiki/google-antigravity-cli) (`agy`).[1][2][5][7]

Google различает два удалённых сценария работы. **Remote Control** (анонсирован в блоге 21 августа 2026 года) управляет локальными сеансами в настольном приложении или CLI из любого браузера. **Remote Agents** запускает сеансы агентов и инструменты в изолированных облачных средах, которыми управляет Google, поэтому задачи продолжают выполняться, даже когда ноутбук спит или браузер закрыт.[8][11]

## Доступность Remote Agents и тарифные планы (декабрь 2026)

Официальная документация Antigravity указывает доступность **Remote Agents** для личных и рабочих аккаунтов следующим образом:[8][9]

| Тариф / тип аккаунта | Remote Agents | Облачные запланированные автоматизации | Примечательные ограничения / модели |
| --- | --- | --- | --- |
| Личные Free и Google AI Plus | Доступно | Не входит | Квота с еженедельным обновлением; [Gemini Helium](https://mimirwiki.com/ru/wiki/gemini-helium) и Hydrogen [8][9] |
| Личные Google AI Pro и Ultra | Доступно | Входит | Увеличенная квота на 5 часов и неделю; передовые модели Gemini и партнёрские модели [8][9] |
| Подходящие Gemini Team / Workspace PAYG | Подключение администратором (`Hosted remote agents`) | Входит | Выключено по умолчанию в Gemini Admin Console; исключены отдельные пробные версии и Enterprise [8][12] |

Для подключения из локальных клиентов требуется **Antigravity App 2.40.0+** или **Antigravity CLI 1.5.28+** (в веб-версии минимальная версия не требуется).[8]

## Релиз v2.42.0 (17 декабря) и интеграция Gemini Helium

17 декабря 2026 года журнал изменений Antigravity опубликовал **v2.42.0**. В этой версии настройки разделены на Preferences, Agent и System, добавлена функция **Add to Chat** для передачи контекста из выбора во встроенном браузере, масштабирование щипком на трекпаде для изображений, интерактивные карточки автоматизации в чате и 16 новых плагинов партнёров Marketplace. Одновременно усилена защита браузера и корпоративные политики (17 улучшений и 21 исправление).[3]

18 декабря 2026 года Google опубликовала запись в блоге *Gemini Helium in Google Antigravity*, отражающую доступность [Gemini Helium](https://mimirwiki.com/ru/wiki/gemini-helium) и Hydrogen на странице тарифов для пользователей Free и Google AI Plus.[9][10] Отдельно официальный ИИ-бенчмарк Ruby on Rails (`rubyonrails.org/ai`) показал средний результат 69.6% для связки Gemini 4 Neon и Antigravity по состоянию на 14 декабря 2026 года.[6]

## Неподтверждённые пункты Google Antigravity

По состоянию на 21 декабря 2026 года сторонний бенчмарк исправления ошибок (`bughuntbench.com`), упомянутый в корейских новостных обзорах, не разрешился по DNS при проверке, поэтому здесь не цитируется. Точные квоты пробных тарифов относительно платного Google AI Pro, сроки выпуска мобильного приложения и официальные условия, регулирующие вызовы сторонних агентов (cross-calling), в первичной документации не подтверждены.[9][6]

## Частые вопросы

### Кто может пользоваться Remote Agents в Antigravity?

Все личные аккаунты Google (Free, Google AI Plus, Pro и Ultra) могут использовать Remote Agents. Подходящие организации Gemini Team и Google Workspace с оплатой по мере использования могут включить эту функцию в Gemini Admin Console (по умолчанию выключена). Отдельные пробные версии Gemini Team и Gemini Enterprise исключены. [8]

### Чем Remote Agents отличается от Remote Control?

Remote Control управляет локальным сеансом в настольном приложении или CLI из браузера, тогда как Remote Agents выполняет сеанс в изолированной облачной среде, управляемой Google, которая продолжает работать, даже когда ваш компьютер спит. [8][11]

### Что изменилось в Antigravity v2.42.0 (17 декабря 2026 года)?

В v2.42.0 добавлены разделённые настройки (Preferences, Agent, System), функция Add to Chat в выборе браузера, масштабирование щипком на трекпаде для изображений, интерактивные карточки автоматизации, 16 плагинов партнёров Marketplace и усиление безопасности браузера и корпоративных политик (17 улучшений и 21 исправление). [3]

### Какие модели включены в тарифы Free и Google AI Plus?

Документация Google по тарифам указывает Gemini Helium и Gemini Hydrogen с квотой, которая обновляется еженедельно, на тарифах Free и Google AI Plus. Это соответствует записи в блоге о Gemini Helium от 18 декабря. [9][10]

## Фразы для цитирования

- Google представила Google Antigravity 20 ноября 2025 года: настольное приложение, редактор, терминал и встроенный браузер. [1][5][7]
- Remote Agents доступны на всех личных тарифах (Free, Plus, Pro, Ultra), а также на подходящих аккаунтах Team и Workspace PAYG после подключения администратором. [8]
- Облачные запланированные автоматизации требуют тарифов Pro, Ultra, подходящих Gemini Team или Workspace PAYG. Для локальных клиентов Remote Agents нужны приложение 2.40.0+ или CLI 1.5.28+. [8][12]
- Antigravity v2.42.0 (17 декабря 2026 года) добавила разделённые настройки, функцию Add to Chat в браузере, 16 плагинов партнёров, 17 улучшений и 21 исправление. [3]
- 18 декабря 2026 года Google опубликовала материал Gemini Helium in Google Antigravity. Документация по тарифам указывает Gemini Helium и Hydrogen для пользователей Free и Plus. [9][10]
- По состоянию на 21 декабря 2026 года публичные условия пересылки вызовов сторонним агентам и сроки запуска запланированных задач в мобильном приложении не подтверждены. [9]

## Хронология

- 2025-11-20: Google представляет Google Antigravity в Google Developers Blog. [7]
- 2026-08-21: Google анонсирует Remote Control для управления локальными сеансами из браузера. [11]
- 2026-12-11: Журнал изменений достигает версии v2.40.0 (минимальная версия настольного приложения для Remote Agents). [3][8]
- 2026-12-14: Ruby on Rails AI-бенчмарк показывает средний результат 69.6% для Gemini 4 Neon и Antigravity. [6]
- 2026-12-17: Antigravity v2.42.0 выходит с разделёнными настройками, функцией Add to Chat в браузере и 16 плагинами партнёров. [3]
- 2026-12-18: Google публикует материал Gemini Helium in Google Antigravity. [10]

## Источники

1. Google Antigravity Official Overview. Google. https://antigravity.google/ (проверено 2026-12-21; tier 3: official site)
2. Getting Started - Google Antigravity Documentation. Google. https://antigravity.google/docs/getting-started/ (проверено 2026-12-14; tier 3: official site)
3. Changelog (v2.42.0) - Google Antigravity Documentation. Google. опубликовано 2026-12-17. https://antigravity.google/docs/changelog/ (проверено 2026-12-21; tier 3: official site)
4. Getting Started with Google Antigravity. Google Codelabs. https://codelabs.developers.google.com/getting-started-google-antigravity (проверено 2026-12-14; tier 3: official site)
5. Browser - Google Antigravity Documentation. Google. https://antigravity.google/docs/browser/ (проверено 2026-12-14; tier 3: official site)
6. Rails and AI - Official Coding Agent Benchmark. Ruby on Rails. https://rubyonrails.org/ai (проверено 2026-12-14; tier 2: academic or news)
7. Build with Google Antigravity, our new agentic development platform. Google Developers Blog. опубликовано 2025-11-20. https://developers.googleblog.com/en/build-with-google-antigravity-our-new-agentic-development-platform/ (проверено 2026-12-14; tier 3: official site)
8. Remote Agents - Google Antigravity Docs. Google. https://antigravity.google/docs/remote-agents/ (проверено 2026-12-21; tier 3: official site)
9. Plans and pricing - Google Antigravity Docs. Google. https://antigravity.google/docs/plans/ (проверено 2026-12-21; tier 3: official site)
10. Gemini Helium in Google Antigravity. Google Antigravity Blog. опубликовано 2026-12-18. https://antigravity.google/blog/gemini-helium-in-google-antigravity/ (проверено 2026-12-21; tier 3: official site)
11. Antigravity anywhere with Remote Control. Google Antigravity Blog. опубликовано 2026-08-21. https://antigravity.google/blog/remote-control-for-antigravity/ (проверено 2026-12-21; tier 3: official site)
12. Cloud scheduled Automations - Google Antigravity Docs. Google. https://antigravity.google/docs/commands/automation/ (проверено 2026-12-21; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Google Antigravity." Версия dc08990d, 2026-12-21. https://mimirwiki.com/ru/wiki/google-antigravity
---

Canonical page: [https://mimirwiki.com/ru/wiki/google-antigravity](https://mimirwiki.com/ru/wiki/google-antigravity)
