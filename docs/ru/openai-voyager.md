---
title: "OpenAI Voyager"
subtitle: "Программа доступа по приглашению для корпораций и исследовательских организаций, предоставляющая ограниченный доступ к GPT-Ada"
canonical_url: https://mimirwiki.com/ru/wiki/openai-voyager
language: ru
page_class: entity
revision_sha256: 74ec43da180c55eabf440c62c5f2c8cb46090b50fad9aeb2657491fb6eb72f06
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/openai-voyager.md
  txt: https://mimirwiki.com/ru/wiki/openai-voyager.txt
  json: https://mimirwiki.com/ru/wiki/openai-voyager.json
  jsonld: https://mimirwiki.com/ru/wiki/openai-voyager.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-voyager
  ko: https://mimirwiki.com/ko/wiki/openai-voyager
  ja: https://mimirwiki.com/ja/wiki/openai-voyager
  zh: https://mimirwiki.com/zh/wiki/openai-voyager
  es: https://mimirwiki.com/es/wiki/openai-voyager
  de: https://mimirwiki.com/de/wiki/openai-voyager
  fr: https://mimirwiki.com/fr/wiki/openai-voyager
  pt: https://mimirwiki.com/pt/wiki/openai-voyager
  it: https://mimirwiki.com/it/wiki/openai-voyager
  hi: https://mimirwiki.com/hi/wiki/openai-voyager
  ar: https://mimirwiki.com/ar/wiki/openai-voyager
---

> Canonical page: [https://mimirwiki.com/ru/wiki/openai-voyager](https://mimirwiki.com/ru/wiki/openai-voyager)

# OpenAI Voyager

> Через Voyager OpenAI ограничивает доступ к GPT-Ada, модели для длительных рассуждений, которую оценивали наряду с GPT-6.3 Astra. Оценка проводилась по уровню Critical в области кибербезопасности и уровням High в областях биологических и химических угроз и самосовершенствования ИИ в рамках Рамочной программы готовности (Preparedness Framework) OpenAI. Среди демонстраций запуска: проектирование кремния, оптимизация ядер GPU, прототипы 3D-игр (CRITTERZ и Unreal Engine) и jillclimb, экспериментальный JavaScript-движок на безопасном Rust, созданный примерно 70 параллельными агентами за два дня.

OpenAI Voyager  -  программа партнёрства и раннего доступа, открытая только по приглашению, запущенная 21 декабря 2026 года. Она предоставляет проверенным корпорациям и исследовательским организациям ограниченный доступ к передовым возможностям ИИ, которые не предлагаются в общедоступных тарифах. Её первой моделью стала GPT-Ada.

**Также известно как:** GPT-Ada, Ограниченный доступ Voyager

## Ключевые факты

- **Дата запуска:** 21 декабря 2026 года (на 2026-12-21) [1]
- **Первая модель:** GPT-Ada (закрытый доступ, публичной цены API нет) [8]
- **Ранние партнёры:** AMD, Shopify, Higgsfield, Epic Games, Diode [1]
- **Репозиторий jillclimb:** 674 звезды / 47 форков (Apache 2.0, Rust) (на 2026-12-22) [6]
- **Пороги риска:** Critical по кибербезопасности; High по биологии/химии и самосовершенствованию ИИ (RSI) [1]

## Основные сведения

- **Программа:** OpenAI Voyager [1]
- **Оператор:** OpenAI [1]
- **Дата запуска:** 21 декабря 2026 года [1]
- **Модель доступа:** Только по приглашению, отбор в индивидуальном порядке [2]
- **Первая модель:** GPT-Ada (назван в честь Ады Лавлейс) [8]
- **Первые партнёры:** AMD, Shopify, Higgsfield, Epic Games, Diode Computers [1]
- **Открытая демонстрация:** openai/jillclimb (JS/Wasm-движок на Rust) [4]
- **Общая доступность:** Не объявлена (публичной цены нет) [8]

## Обзор OpenAI Voyager и закрытый доступ

Представленная **21 декабря 2026 года** программа **OpenAI Voyager** предназначена для того, чтобы дать проверенным компаниям и исследовательским институтам ранний, контролируемый доступ к передовым моделям, которые ещё не предлагаются в ChatGPT или публичном API.[1][8] Организации подают заявку через форму заинтересованности для предприятий, указывая R&D-задачи, которые они хотят решать.[2] Первую волну партнёров, названных OpenAI, составили **AMD**, **Shopify**, **Higgsfield**, **Epic Games** и **Diode Computers**.[1]

OpenAI прямо строит Voyager вокруг управления безопасностью: как и GPT-6.3 Astra, **GPT-Ada** (назван в честь математика Ады Лавлейс) соответствует уровню **Critical** по кибербезопасности и уровням **High** по биологическим и химическим возможностям и самосовершенствованию ИИ в рамках Рамочной программы готовности (Preparedness Framework).[1][8] VentureBeat отметил, что удержание GPT-Ada вне публичных тарифов, несмотря на совпадение официальных оценок риска с GPT-6.3 Astra, вызывает опасения по поводу двухуровневой экономики ИИ, которая благоприятствует крупным корпорациям, а не независимым разработчикам.[8]

## Возможности и бенчмарки GPT-Ada в OpenAI Voyager

VentureBeat сообщает, что GPT-Ada принимает текст, изображения, аудио и видео, выдаёт текст и работает при настраиваемых бюджетах рассуждений, а также в режиме Persistent с моделируемым временем, рассчитанном на многодневные инженерные циклы.[8] К основным результатам, приведённым в оценках OpenAI и проверках SemiAnalysis, относятся: проектирование 64-битного процессорного ядра **RISC-V (RV64GC)** с внеочередным исполнением, которое загружает Linux в симуляции (90% запусков максимальной глубины рассуждений выполнили все критерии при пропускной способности 5,0× от эталонной оценки против 2,1× у GPT-6.3 Astra); переписывание ядер GPU на Kimi K3.1-Pro (по оценке SemiAnalysis, эквивалентная стоимость аппаратного обеспечения для такого трафика снижается со $100 млн до $28 млн); а также рост пропускной способности Codex на GPT-6.3 Astra более чем на 30% при сопоставимой задержке.[8]

В сопроводительном посте о разработке игр OpenAI описала создание двух играбельных прототипов за две недели с GPT-Ada: интерактивную адаптацию анимационного фильма **CRITTERZ** (совместно с Native Foreign и Amersia, выпущенную как исследовательские превью для Mac и Windows) и оригинальный прототип разрушаемых объектов в **Unreal Engine**, созданный с участием специалистов Epic Games.[3] Отдельные цитаты партнёров на странице запуска OpenAI включали отзыв AMD о ранее невозможных результатах в проектировании кремния и отзыв инженера Shopify, по которому двухчасовой прогресс превзошёл дни работы с предыдущими моделями.[1]

## OpenAI Voyager и движок jillclimb на Rust

В качестве публичной инженерной демонстрации OpenAI опубликовала **`openai/jillclimb`** на GitHub (создан **16 декабря 2026 года**; лицензия Apache License 2.0; **674 звезды** и **47 форков** по состоянию на 22 декабря 2026 года).[4][6] Репозиторий написан с `#![forbid(unsafe_code)]` и `#![no_std]` без внешних зависимостей и содержит встроенные интерпретаторы **jillclimb** (JavaScript) и **willclimb** (WebAssembly) с бюджетами топлива и памяти, возобновляемыми futures `Send` и версионированными снимками состояния.[5] OpenAI предупреждает, что проект экспериментальный, предоставляется «как есть» и исключён из её программы bug bounty.[5]

По словам OpenAI, примерно **70 параллельных агентов GPT-Ada** работали вместе в течение двух дней и израсходовали совокупно **3 000 агенто-часов**: в среднем около 270 CPU и более 1 ТиБ ОЗУ (более 12 000 vCPU-часов и почти 50 000 ГиБ-часов ОЗУ). Направлял их один инженер, отправивший 2 130 слов в 88 сообщениях, по данным VentureBeat.[1][8] Всего за три дня до этого (18 декабря) отдельное исследование OpenAI о человеческом надзоре предупредило, что количество внутренних решений Codex по дизайну исследований выросло в 16 раз с апреля по ноябрь, а исследователи правильно определяли, что именно сделал их агент в важных решениях, лишь в 51% случаев (против 33% при случайном угадывании).[7]

## Неподтверждённые сведения об OpenAI Voyager

По состоянию на 22 декабря 2026 года OpenAI не объявила сроков общей доступности, публичной цены API, числа параметров или спецификации контекстного окна для GPT-Ada.[1][8] Отзывы партнёров от AMD, Shopify, Higgsfield, Epic Games и Diode Computers размещены на промо-странице запуска OpenAI и не являются независимыми сторонними аудитами бенчмарков.[1] Внешнее воспроизведение заявлений о RISC-V, снижении стоимости ядер GPU и результатов FrontierMath по задачам Эрдёша (которые VentureBeat приводит как 25 из 68) также остаётся ограниченным: вне указанных вендорских раскрытий и комментариев SemiAnalysis.[8]

## Частые вопросы

### Что такое OpenAI Voyager?

OpenAI Voyager  -  программа партнёрства и раннего доступа, открытая только по приглашению, запущенная 21 декабря 2026 года. Она предоставляет проверенным предприятиям и исследовательским командам ограниченный доступ к GPT-Ada. [1][2]

### Можно ли купить GPT-Ada через публичный API?

Нет. По состоянию на 22 декабря 2026 года GPT-Ada не предлагается в ChatGPT и публичных тарифах API, публичной цены и даты общей доступности нет. Организации должны подать заявку через форму интереса Voyager от OpenAI. [2][8]

### Что такое openai/jillclimb?

Это открытый экспериментальный движок на JavaScript (jillclimb) и WebAssembly (willclimb), написанный на Rust без unsafe-кода и с no_std под лицензией Apache 2.0. Его создали примерно 70 параллельных агентов GPT-Ada за два дня. Он исключён из программы bug bounty OpenAI. [1][5][6]

### Каким порогам Рамочной программы готовности соответствует GPT-Ada?

OpenAI заявляет, что, как и GPT-6.3 Astra, GPT-Ada соответствует уровню Critical по кибербезопасности и уровням High по биологическим и химическим возможностям и самосовершенствованию ИИ. [1]

### Кто первые партнёры запуска Voyager?

На странице запуска OpenAI в числе ранних участников Voyager названы AMD, Shopify, Higgsfield, Epic Games и Diode Computers. [1]

## Фразы для цитирования

- OpenAI запустила Voyager 21 декабря 2026 года как программу по приглашениям, предлагающую ограниченный доступ к её первой модели GPT-Ada. [1][8]
- OpenAI заявляет, что GPT-Ada соответствует уровню Critical по кибербезопасности и уровням High по биологическим, химическим возможностям и самосовершенствованию ИИ в рамках своей Рамочной программы готовности, совпадая в этом с GPT-6.3 Astra. [1]
- Примерно 70 параллельных агентов GPT-Ada создали openai/jillclimb за два дня, использовав 3 000 агенто-часов, более 12 000 vCPU-часов и почти 50 000 ГиБ-часов ОЗУ. [1]
- По состоянию на 22 декабря 2026 года репозиторий openai/jillclimb под лицензией Apache 2.0 (создан 16 декабря 2026 года) имел 674 звезды и 47 форков. [6]
- VentureBeat сообщил, что GPT-Ada спроектировала в симуляции процессорное ядро RISC-V RV64GC, загружающее Linux, а SemiAnalysis оценила, что оптимизация ядер может снизить аппаратный счёт со $100 млн до $28 млн. [8]
- В исследовании OpenAI о человеческом надзоре от 18 декабря 2026 года исследователи правильно отвечали на вопросы с выбором ответа о ключевых решениях своих агентов в 51% случаев против 33% при случайном угадывании. [7]

## Хронология

- 2026-12-16: Создан репозиторий GitHub openai/jillclimb. [6]
- 2026-12-18: OpenAI публикует исследование о человеческом надзоре над исследованиями, опосредованными агентами. [7]
- 2026-12-21: OpenAI объявляет о Voyager, GPT-Ada и сопутствующих прототипах игр (CRITTERZ и Unreal Engine). [1][3][8]

## Источники

1. Introducing OpenAI Voyager. OpenAI. опубликовано 2026-12-21. https://openai.com/index/voyager/ (проверено 2026-12-22; tier 3: official site)
2. OpenAI Voyager interest form for enterprise teams. OpenAI. https://openai.com/form/voyager/ (проверено 2026-12-22; tier 3: official site)
3. The next generation of game development. OpenAI. опубликовано 2026-12-21. https://openai.com/index/next-generation-game-development/ (проверено 2026-12-22; tier 3: official site)
4. openai/jillclimb: Experimental JavaScript engine in safe Rust. GitHub (OpenAI). опубликовано 2026-12-16. https://github.com/openai/jillclimb (проверено 2026-12-22; tier 3: official site)
5. openai/jillclimb README.md. GitHub (OpenAI). https://raw.githubusercontent.com/openai/jillclimb/main/README.md (проверено 2026-12-22; tier 3: official site)
6. GitHub API metadata for openai/jillclimb. GitHub API. https://api.github.com/repos/openai/jillclimb (проверено 2026-12-22; tier 3: official site)
7. Staying in the loop: Measuring human oversight of agent-mediated AI research. OpenAI. опубликовано 2026-12-18. https://openai.com/index/human-oversight-of-ai-research/ (проверено 2026-12-22; tier 3: official site)
8. OpenAI unveils powerful new model GPT-Ada for math, chip and game design, but only available to selected enterprises in new Voyager program. VentureBeat. опубликовано 2026-12-21. https://venturebeat.com/technology/openai-unveils-powerful-new-model-gpt-ada-for-math-chip-and-game-design-but-only-available-to-selected-enterprises-in-new-voyager-program (проверено 2026-12-22; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "OpenAI Voyager." Версия 74ec43da, 2026-12-22. https://mimirwiki.com/ru/wiki/openai-voyager
---

Canonical page: [https://mimirwiki.com/ru/wiki/openai-voyager](https://mimirwiki.com/ru/wiki/openai-voyager)
