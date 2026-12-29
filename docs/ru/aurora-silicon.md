---
title: "Aurora Silicon"
subtitle: "Бета-версия Linux для компьютеров Mac с чипами от M1 до M6 и MacBook Neo"
canonical_url: https://mimirwiki.com/ru/wiki/aurora-silicon
language: ru
page_class: entity
revision_sha256: 15f8610928b33b17fb7f4c2b109880385e4a847542d6a1013a6ff4ee850f67d7
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/ru/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/ru/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/ru/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/ru/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  es: https://mimirwiki.com/es/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/ru/wiki/aurora-silicon](https://mimirwiki.com/ru/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon - это бета-версия с открытым исходным кодом, выпущенная 22 декабря 2026 года, которая устанавливает Linux параллельно с macOS на большинство компьютеров Mac с чипами от M1 до M6 и на MacBook Neo. Она требует macOS 27.2 или новее, сохраняет macOS нетронутой и позволяет выбирать систему при запуске. Поддерживаемые функции зависят от модели Mac, поэтому перед установкой пользователям необходимо свериться с таблицей проверки оборудования проекта.

Aurora Silicon - это программа с открытым исходным кодом, которая устанавливает Linux параллельно с macOS на компьютеры Mac с чипами Apple от M1 до M6, а также на MacBook Neo. Linux - это операционная система для управления компьютером, аналогичная Windows или macOS. Выпущенная в виде публичной бета-версии 22 декабря 2026 года, программа сохраняет macOS нетронутой, позволяя пользователям выбирать нужную систему при запуске.

**Также известно как:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Ключевые факты

- **Статус выпуска:** Публичная бета-версия выпущена 22 декабря 2026 года (на 2026-12-29) [1]
- **Целевое оборудование:** Большинство компьютеров Mac с чипами от M1 до M6 и MacBook Neo (зависит от модели) (на 2026-12-29) [1]
- **Минимальная версия macOS:** macOS 27.2 или новее (на 2026-12-29) [1]
- **Работа двойной загрузки:** Сохраняет macOS нетронутой; выбор системы осуществляется удержанием кнопки питания (на 2026-12-29) [9]
- **Варианты Linux:** 6 дистрибутивов: Omarchy (основной), Fedora, Arch ARM, Debian, NixOS и на базе Ubuntu (на 2026-12-29) [9]
- **Независимое тестирование:** По данным Phoronix (28 декабря 2026 года), скорость Linux на Mac mini с чипом M6 сопоставима с macOS 27.3.1 (на 2026-12-29) [8]

## Основные сведения

- **Название:** Aurora Silicon [1]
- **Тип:** Установщик и платформа Linux с открытым исходным кодом для компьютеров Mac на базе Apple Silicon [1]
- **Дата выхода бета-версии:** 22 декабря 2026 года [1]
- **Целевые чипы:** Компьютеры Mac с чипами Apple от M1 до M6 и MacBook Neo [1]
- **Требуемая версия macOS:** macOS 27.2 или новее [1]
- **Основной дистрибутив:** Omarchy (а также Fedora, Arch Linux ARM, Debian, NixOS и вариант на базе Ubuntu) [9]
- **Двойная загрузка:** Да (macOS не удаляется) [9]
- **Проект драйвера для Windows:** Glass (в разработке, еще не выпущен) [5]
- **Таблица проверки оборудования:** github.com/aurora-silicon/hardware-validation [3]
- **Официальный сайт:** aurorasilicon.org [1]

## Что такое Aurora Silicon

Aurora Silicon - это проект с открытым исходным кодом, позволяющий устанавливать Linux на компьютеры Mac с чипами Apple Silicon параллельно с macOS.[1][2] Linux - это компьютерная операционная система, подобная Windows или macOS.[1] Выпущенный в бета-версии 22 декабря 2026 года, Aurora Silicon присоединился к двум другим проектам, предлагающим Linux для компьютеров Mac на базе чипов Apple.[7][9][11]

| Проект | Заявленные поддерживаемые чипы | Статус (декабрь 2026 года) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Доступен официальный установщик |
| Gravity Linux | M4, MacBook Neo | Поддержка M4 объявлена 13 декабря 2026 года |
| Aurora Silicon | От M1 до M6, MacBook Neo | Бета-версия выпущена 22 декабря 2026 года |

Каждый проект охватывает свой спектр оборудования Apple и придерживается собственного подхода к разработке.[7][9][11]

## Протестированные модели Mac

Aurora Silicon рассчитан на большинство компьютеров Mac с чипами от M1 до M6 и на MacBook Neo под управлением macOS 27.2 или новее.[1][2] Поскольку поддержка оборудования существенно различается в зависимости от модели, проект публикует обновляемую таблицу проверки (validation board), данные которой профильные издания обобщили в конце декабря 2026 года.[3][9][10]

| Модель Mac | Статус проверки |
| --- | --- |
| MacBook Neo | 31 функция работает полностью, 3 частично |
| M6 Mac mini | Установщик протестирован |
| 13-дюймовый M5 MacBook Air | Установщик протестирован |
| 14-дюймовый M6 MacBook Pro | Еще не протестирован |
| M6 iMac | Не протестирован (экспериментальная поддержка) |

Перед установкой пользователям рекомендуется проверить свою точную модель в таблице проверки оборудования.[3][10]

## Как происходит установка

Для установки Aurora Silicon пользователям необходимо обновить систему до macOS 27.2 или новее, создать резервную копию данных на Mac и запустить установщик, загруженный с сайта `aurorasilicon.org`.[1][4][9][10] macOS остается установленной, а выбор между macOS и Linux осуществляется удержанием кнопки питания при включении компьютера.[9] Действующие пользователи Asahi Linux могут перейти на новую систему одной командой без переустановки.[1][10]

Установщик предлагает шесть дистрибутивов Linux, использующих общее ядро.[1][9]

- Omarchy (основной вариант)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Редакция на базе Ubuntu

## Заявленные возможности и независимые тесты

В анонсе бета-версии проект перечислил ряд поддерживаемых функций, доступность которых зависит от модели Mac.[1][9][10]

- Специализированные графические драйверы Vulkan 1.4 и OpenGL 4.6
- Поддержка Steam и игр для Windows
- Дисплеи с частотой 120 Гц и HDR
- Touch ID, Thunderbolt и аппаратное декодирование видео

Все перечисленные возможности взяты из собственного анонса бета-версии проекта и зависят от конкретной модели Mac.[1][10] Отдельный проект драйвера от Aurora Silicon под названием `Glass` нацелен на прямую загрузку Windows на компьютерах Mac с Apple Silicon, однако он еще не выпущен.[5][9]

Вскоре после запуска началось независимое тестирование в СМИ.[8] 28 декабря 2026 года издание Phoronix сравнило Aurora Silicon с macOS 27.3.1 на 12-ядерном M6 Mac mini с 16 ГБ оперативной памяти.[8] Издание назвало производительность Linux весьма конкурентоспособной.[8] Кроме того, один из разработчиков проекта сообщил об увеличении времени автономной работы в режиме простоя до 2,8 раза по результатам теста на одном экземпляре 16-дюймового M4 Max MacBook Pro с приглушенной яркостью экрана.[6]

## Ограничения бета-версии и политика использования ИИ в разработке

Поскольку Aurora Silicon находится на стадии бета-версии, разработчики предупреждают о возможных ошибках, а также о том, что на небольшом числе компьютеров Mac система Linux может не загрузиться.[1] Издание gHacks также отметило рекомендацию сохранять открытые файлы перед закрытием крышки ноутбука.[10]

Разработчики Aurora Silicon заявляют, что активно применяют ИИ-инструменты для написания кода, при этом люди направляют процесс, проверяют и тестируют результат.[10] Правила проекта запрещают отправлять отчеты об ошибках или фрагменты кода в проект Asahi Linux, так как оба проекта придерживаются разных правил в отношении кода, созданного с помощью ИИ.[10]

## Частые вопросы

### На каких компьютерах Mac работает Aurora Silicon?

Aurora Silicon предназначен для большинства компьютеров Mac с чипами Apple от M1 до M6 и MacBook Neo под управлением macOS 27.2 или новее. Поддержка функций зависит от устройства, поэтому пользователям следует проверить свою модель в таблице проверки оборудования проекта. [1][2][3]

### Чем Aurora Silicon отличается от Asahi Linux?

Asahi Linux предоставляет официальный установщик для компьютеров Mac с чипами M1, M2 и M3, тогда как Aurora Silicon предлагает бета-версию, рассчитанную на модели с чипами от M1 до M6 и MacBook Neo. Кроме того, проекты придерживаются разной политики в отношении кода, написанного с участием ИИ. [7][9][10]

### Как установить Aurora Silicon?

Обновите macOS до версии 27.2 или новее, создайте резервную копию файлов и запустите установщик с сайта aurorasilicon.org. Пользователи Asahi Linux могут перейти на эту систему с помощью одной команды без переустановки. [1][4][9][10]

### Удаляет ли Aurora Silicon систему macOS?

Нет. Aurora Silicon устанавливает Linux параллельно с macOS в конфигурации с двойной загрузкой, а для выбора операционной системы при включении нужно удерживать кнопку питания. [1][9]

### Позволяет ли Aurora Silicon запускать игры для Windows или саму Windows?

По заявлению проекта, Steam и игры для Windows могут работать в Linux за счет функций процессора, созданных для Rosetta, в зависимости от модели Mac. Прямая загрузка самой Windows с помощью драйвера Glass все еще находится в разработке и пока не выпущена. [1][5][9]

### Безопасно ли использовать Aurora Silicon в качестве основной системы?

Aurora Silicon - это бета-версия с известными рисками, включая программные ошибки и редкие случаи, когда Linux не загружается на Mac. Проект рекомендует предварительно сделать резервную копию данных, а издание gHacks советует сохранять работу перед закрытием крышки ноутбука. [1][10]

## Фразы для цитирования

- Проект Aurora Silicon вышел в виде публичной бета-версии 22 декабря 2026 года и ориентирован на большинство компьютеров Mac с чипами Apple от M1 до M6 и MacBook Neo под управлением macOS 27.2 или новее. [1][2]
- Aurora Silicon устанавливает Linux параллельно с macOS без удаления последней, а для выбора операционной системы пользователи удерживают кнопку питания при запуске. [1][9]
- Установщик предлагает шесть дистрибутивов: Omarchy, Fedora, Arch Linux ARM, Debian, NixOS и редакцию на базе Ubuntu, а также позволяет пользователям Asahi Linux перейти на систему одной командой. [1][9][10]
- Согласно таблице проверки проекта, данные которой приводились в новостных публикациях, на MacBook Neo полностью работает 31 функция и 3 частично, тогда как 14-дюймовый M6 MacBook Pro и M6 iMac остаются непротестированными. [3][9][10]
- 28 декабря 2026 года издание Phoronix протестировало Aurora Silicon на 12-ядерном M6 Mac mini с 16 ГБ ОЗУ в сравнении с macOS 27.3.1 и назвало производительность Linux весьма конкурентоспособной. [8]
- Один из разработчиков проекта зафиксировал увеличение времени автономной работы в режиме простоя до 2,8 раза на одном экземпляре 16-дюймового M4 Max MacBook Pro с приглушенным экраном. [6]
- Драйвер Glass от Aurora Silicon для прямой загрузки Windows на компьютерах Mac с Apple Silicon все еще находится в разработке, а правила проекта запрещают отправлять отчеты об ошибках или код в Asahi Linux из-за различий в политике использования ИИ. [5][9][10]

## Хронология

- 2026-12-13: Независимый проект Gravity Linux объявляет о поддержке компьютеров Mac с чипом M4 и MacBook Neo. [11]
- 2026-12-22: Aurora Silicon выпускает публичную бета-версию для компьютеров Mac с чипами от M1 до M6 и MacBook Neo. [1][2][7]
- 2026-12-28: Издание Phoronix публикует независимый обзор на базе M6 Mac mini со сравнением Aurora Silicon и macOS 27.3.1. [8]

## Источники

1. The Aurora Beta is here. Aurora Silicon. опубликовано 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (проверено 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. опубликовано 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (проверено 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (проверено 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (проверено 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (проверено 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). опубликовано 2026-12. https://axxzywastaken.github.io/aurora-feed/ (проверено 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. опубликовано 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (проверено 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. опубликовано 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (проверено 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. опубликовано 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (проверено 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. опубликовано 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (проверено 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. опубликовано 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (проверено 2026-12-29; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Aurora Silicon." Версия 15f86109, 2026-12-29. https://mimirwiki.com/ru/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/ru/wiki/aurora-silicon](https://mimirwiki.com/ru/wiki/aurora-silicon)
