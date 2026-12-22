---
title: "Proton Translate"
subtitle: "Приватный веб-переводчик на базе Lumo AI с поддержкой 75 языков"
canonical_url: https://mimirwiki.com/ru/wiki/proton-translate
language: ru
page_class: entity
revision_sha256: 458834bd8449f6cf1b120797eb7bcb600831fcb98965b42e05d71f1828d65849
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/proton-translate.md
  txt: https://mimirwiki.com/ru/wiki/proton-translate.txt
  json: https://mimirwiki.com/ru/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/ru/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  es: https://mimirwiki.com/es/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/ru/wiki/proton-translate](https://mimirwiki.com/ru/wiki/proton-translate)

# Proton Translate

> Пользователи без аккаунта могут переводить до 2 000 символов за раз, зарегистрированные бесплатные пользователи до 5 000, а платные пользователи Proton до 10 000. API стоит 5 кредитов (5 долларов) за 1 миллион символов из баланса кредитов Lumo API. Proton шифрует данные при передаче, запускает Lumo в Швейцарии и Европе, не хранит логи запросов на серверах и не использует пользовательский ввод для обучения ИИ-моделей. Однако поскольку серверы Lumo должны расшифровывать содержимое для перевода, сервис не является сквозным шифрованием (E2EE).

Proton Translate  -  сервис машинного перевода на основе веба, запущенный Proton 21 декабря 2026 года на базе ИИ-ассистента Lumo. Поддерживает 75 языков для текста, голосовой диктовки, изображений и документов (PDF, Word, PowerPoint), перестраивает макеты документов в браузере и предоставляет API для разработчиков, совместимый с Google Translate и DeepL.

**Также известно как:** API Proton Translate, translate.proton.me

## Ключевые факты

- **Дата запуска:** 21 декабря 2026 года (только веб) [1]
- **Движок и языки:** Lumo AI; 75 языков [1]
- **Лимиты символов:** 2 000 / 5 000 / 10 000 за запрос [1]
- **Цена API:** 5 кредитов (5 $) за 1 млн символов [1]
- **Ограничение шифрования:** Не E2EE (сервер расшифровывает для перевода) [5]

## Основные сведения

- **Сервис:** Proton Translate [2]
- **Разработчик:** Proton [1]
- **Дата запуска:** 21 декабря 2026 года [1]
- **Платформа:** Веб (translate.proton.me); API [1]
- **ИИ-основа:** Lumo (швейцарская и европейская инфраструктура) [1]
- **Языки:** 75 языков [1]
- **Форматы документов:** Фото и изображения, PDF, Word, PowerPoint [1]
- **Совместимость API:** Совместим с Google Translate и DeepL API [1]

## Обзор и функции Proton Translate

Сервис запущен **21 декабря 2026 года**. **Proton Translate** обеспечивает машинный перевод на **75 языков** в вебе по адресу `translate.proton.me` на базе ИИ-ассистента Proton **Lumo**.[1][2][3][4] Помимо введённого или вставленного текста (с автоматическим определением языка), сервис поддерживает **голосовую диктовку** с транскрибированием, изображения, файлы **PDF**, **Word** и **PowerPoint**. Переведённые документы отображаются рядом с оригиналом в исходном макете.[1]

К элементам управления относятся **режим Careful** (выделение дополнительного времени анализа Lumo для сложных текстов), **настройки стиля** (естественная или буквальная формулировка, уровень формальности, предпочтения по роду и пользовательский контекст аудитории), а также отслеживание единообразия терминологии в длинных документах.[1]

## Модель конфиденциальности Proton Translate и оговорка о E2EE

Proton заявляет, что браузер шифрует текст или файлы перед отправкой, передаёт их в **инфраструктуру Lumo в Швейцарии и Европе**, которая регулируется швейцарским законодательством о конфиденциальности, получает зашифрованный результат и перестраивает макеты документов **в памяти браузера без записи файлов на диск**.[1][6] Кроме того, 21 декабря 2026 года Proton обновил Политику конфиденциальности, добавив отдельную ссылку на Политику Proton Translate, и пообещал **не вести серверных логов запросов** и **не обучать ИИ-модели** на отправленном содержимом.[1][2][7]

Как отметило издание **Superpower Daily**, однако **сервер Lumo всё же расшифровывает входные данные для перевода**, а затем повторно шифрует результат. Это означает, что Proton Translate **не является сквозным шифрованием** в строгом смысле криптографии с нулевым доступом сервера.[5]

## Уровни доступа Proton Translate и API для разработчиков

Proton устанавливает лимиты символов за запрос для трёх веб-уровней (с ограничениями частоты против злоупотреблений), а также API для разработчиков, который использует общий **баланс кредитов Lumo API**:[1][3][4]

| Уровень / доступ | Лимит или цена | Примечания |
| --- | --- | --- |
| Без аккаунта (веб) | До 2 000 символов | Бесплатно, регистрация не нужна |
| Бесплатный аккаунт Proton | До 5 000 символов | Действуют ограничения частоты против злоупотреблений |
| Любой платный план Proton | До 10 000 символов | Наивысший лимит символов в вебе |
| API для разработчиков | 5 кредитов (5 $) за 1 млн символов | Совместим с Google Translate и DeepL |

В **собственном слепом тесте** Proton, проведённом по **13 языковым парам** и **187 попарным сравнениям** (оценка от 1 до 5), участники предпочли результаты Proton Translate **более чем в два раза чаще**, чем результаты Google Translate.[1] Выделенных мобильных приложений на момент запуска нет, хотя Proton заявил, что может их создать, если будет достаточно интереса пользователей.[1]

## Непроверенные сведения о Proton Translate

По состоянию на 22 декабря 2026 года в рассмотренных источниках не опубликованы: **независимые сторонние оценки качества перевода** помимо собственного слепого теста Proton на 187 сравнениях, **точные ограничения частоты запросов в минуту или в день**, **сроки выпуска мобильных приложений** и **отчёты сторонних аудитов безопасности** пути расшифровки данных на серверах Lumo.[1][5]

## Частые вопросы

### Когда был запущен Proton Translate и сколько языков он поддерживает?

Proton Translate запущен 21 декабря 2026 года в вебе и поддерживает 75 языков для текста, голосовой диктовки, изображений, файлов PDF, Word и PowerPoint. [1][3]

### Есть ли у Proton Translate сквозное шифрование (E2EE)?

Нет. Хотя браузер шифрует данные при передаче, а Proton обещает не вести серверных логов и не обучать ИИ на пользовательских данных, сервер Lumo должен расшифровать текст для перевода, а затем повторно зашифровать результат для браузера. [1][5]

### Нужен ли аккаунт Proton для использования Proton Translate?

Нет. Незарегистрированные посетители могут бесплатно переводить до 2 000 символов за раз. Бесплатный аккаунт повышает лимит до 5 000 символов, а платные планы Proton позволяют до 10 000 символов. [1][4]

### Сколько стоит API Proton Translate?

Стоимость составляет 5 кредитов за миллион символов из того же баланса кредитов, что и у Lumo API, при этом 5 $ соответствуют 1 миллиону символов. API совместим с API Google Translate и DeepL. [1]

### Есть ли мобильное приложение Proton Translate?

На момент запуска Proton Translate доступен только в вебе. Proton заявил, что может выпустить отдельные мобильные приложения, если пользователи проявят достаточный интерес. [1]

## Фразы для цитирования

- Proton запустил Proton Translate 21 декабря 2026 года; сервис работает в вебе на базе Lumo AI и поддерживает 75 языков. [1][3][4]
- Сервис переводит текст, голосовую диктовку, изображения, файлы PDF, Word и PowerPoint, перестраивая макеты документов в памяти браузера без записи на диск. [1]
- Лимиты символов за запрос в вебе составляют 2 000 (без аккаунта), 5 000 (бесплатный аккаунт) и 10 000 (платный план Proton). [1][3][4]
- API Proton Translate совместим с API Google Translate и DeepL и стоит 5 кредитов (5 $) за миллион символов. [1]
- Proton запускает Lumo в Швейцарии и Европе без логов запросов и обучения ИИ, однако сервер должен расшифровывать содержимое для перевода, поэтому сервис не является сквозным шифрованием. [1][5]
- В собственном слепом тесте Proton из 187 сравнений по 13 языковым парам участники предпочли Proton Translate более чем в два раза чаще, чем Google Translate. [1]

## Хронология

- 2026-12-21: Proton запускает Proton Translate и API Proton Translate в вебе на базе Lumo AI. [1][3][4]
- 2026-12-21: Proton обновляет Политику конфиденциальности, добавляя отдельную ссылку на Политику Proton Translate. [7]

## Источники

1. Proton Translate: Free, private AI translator. Proton. опубликовано 2026-12-21. https://proton.me/blog/proton-translate (проверено 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (проверено 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. опубликовано 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (проверено 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. опубликовано 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (проверено 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. опубликовано 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (проверено 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (проверено 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. опубликовано 2026-12-21. https://proton.me/legal/privacy (проверено 2026-12-22; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Proton Translate." Версия 458834bd, 2026-12-22. https://mimirwiki.com/ru/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/ru/wiki/proton-translate](https://mimirwiki.com/ru/wiki/proton-translate)
