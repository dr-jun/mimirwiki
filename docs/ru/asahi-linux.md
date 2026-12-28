---
title: "Asahi Linux"
subtitle: "Linux для компьютеров Mac с процессорами Apple M1, M2 и M3"
canonical_url: https://mimirwiki.com/ru/wiki/asahi-linux
language: ru
page_class: entity
revision_sha256: be058c1f664fed8d0a91b35fb2fb4ff5787a80a5ae1e9845e97fcd747bb2ace9
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/ru/wiki/asahi-linux.md
  txt: https://mimirwiki.com/ru/wiki/asahi-linux.txt
  json: https://mimirwiki.com/ru/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/ru/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  es: https://mimirwiki.com/es/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/ru/wiki/asahi-linux](https://mimirwiki.com/ru/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux можно установить на Mac с чипами M1, M2 и M3. Установка на модели с чипами M4, M5 и M6 невозможна; для них существуют проекты Gravity Linux (M4) и бета-версия Aurora Silicon (от M1 до M6). Рекомендуемая версия - Fedora Asahi Remix на базе Fedora Linux 45. Установка запускается одной командой в приложении Terminal в macOS, при этом macOS сохраняется на компьютере наряду с Linux. Apple разрешает запуск сторонних операционных систем на этих компьютерах, поэтому джейлбрейк не требуется. По состоянию на 28 декабря 2026 года не работают мониторы по USB-C, устройства Thunderbolt и датчик Touch ID, а поддержка 3D-графики на Mac с чипами M3 еще не завершена.

Asahi Linux - это волонтерский проект, адаптирующий операционную систему Linux для работы на компьютерах Mac с процессорами собственной разработки Apple. Готовый к установке дистрибутив называется Fedora Asahi Remix и выпускается совместно с проектом Fedora Project.

**Также известно как:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux на Apple Silicon

## Ключевые факты

- **Поддерживаемые модели:** Mac с чипами M1, M2 и M3 (кроме Mac Studio с M3 Ultra) (на 2026-12-28) [5]
- **Не устанавливается на:** Mac с чипами A18 Pro (MacBook Neo), M4, M5 и M6 (на 2026-12-28) [6]
- **Рекомендуемая версия:** Fedora Asahi Remix на базе Fedora Linux 45 (на 2026-12-28) [2]
- **macOS после установки:** Остается на Mac; пользователь выбирает систему при запуске (на 2026-12-28) [16]
- **Свободное место на диске:** Установщик оставляет 38 ГБ для обновлений macOS, поэтому требуется более 38 ГБ (на 2026-12-28) [16]
- **Поддержка M3:** С 6 сентября 2026 года; поддержка 3D-графики не завершена (на 2026-12-28) [9]

## Основные сведения

- **Тип:** Волонтерский проект; свободное и открытое программное обеспечение [1]
- **Основатель:** Гектор Мартин (Hector Martin, marcan) [1]
- **Поддерживаемые чипы:** M1, M2, M3 (кроме M3 Ultra) (на 2026-12-28) [5]
- **Рекомендуемая версия:** Fedora Asahi Remix (Fedora Linux 45) (на 2026-12-28) [2]
- **Рабочие окружения:** KDE Plasma 6.8 (по умолчанию), GNOME 51 (на 2026-12-28) [2]
- **Графические стандарты:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (на 2026-12-28) [2]
- **Последний отчет о разработке:** 27 декабря 2026 года (Linux 7.4) [10]
- **Код, созданный генеративным ИИ:** Не принимается [11]
- **Веб-сайт:** https://asahilinux.org/ [1]

## Что такое Asahi Linux

Проект Asahi Linux переносит операционную систему Linux на компьютеры Mac с собственными чипами Apple. Его основал **Гектор Мартин** (Hector Martin), а первыми целевыми устройствами стали модели Mac mini, MacBook Air и MacBook Pro 2020 года с чипом M1. Цель проекта - создать версию Linux, подходящую для повседневного использования. Слово Asahi в переводе с японского означает «восходящее солнце». Так же в Японии называют сорт яблок «Макинтош» (McIntosh), давший имя компьютерам Mac.[1]

Apple не публикует техническую документацию о принципах работы своих чипов. Разработчики самостоятельно исследуют аппаратное обеспечение и пишут драйверы - программы, отвечающие за работу отдельных компонентов компьютера. Созданный код они отправляют в основной проект Linux, чтобы его могли использовать другие дистрибутивы.[1]

Apple позволяет владельцам запускать сторонние операционные системы на этих компьютерах Mac, поэтому джейлбрейк не требуется. Авторы проекта отмечают, что распространение и использование их программного обеспечения полностью законно, поскольку в нем не задействован код из macOS.[1] Проект не принимает код, сгенерированный с помощью систем искусственного интеллекта, объясняя это правовыми рисками и принципами свободного программного обеспечения.[11]

## Какие компьютеры Mac поддерживают Asahi Linux

По состоянию на 28 декабря 2026 года Asahi Linux можно установить на компьютеры Mac с чипами M1, M2 и M3. Исключением является Mac Studio с чипом M3 Ultra. Система не устанавливается на модели Mac с чипами A18 Pro, M4, M5 и M6.[3][4][5][6][7][8]

| Поколение чипов | Установщик | Ускорение GPU | Режим сна | Источник |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | Поддерживаются все модели | Поддерживается | Поддерживается | [3] |
| M2 (M2, Pro, Max, Ultra) | Поддерживается, кроме Mac Pro (в разработке) | Поддерживается | Поддерживается | [4] |
| M3 (M3, Pro, Max) | Поддерживаются iMac, MacBook Air, MacBook Pro | M3 - в разработке; Pro и Max - пока нет | Поддерживается | [5] |
| M3 Ultra (Mac Studio) | Не поддерживается | Пока нет | Поддерживается | [5] |
| A18 Pro (MacBook Neo) | Не поддерживается | Пока нет | Пока нет | [6] |
| M4 (M4, Pro, Max) | Не поддерживается | Пока нет | Пока нет | [6] |
| M5 (M5, Pro, Max, Ultra) | Не поддерживается | Пока нет | Пока нет | [7] |
| M6 | Не поддерживается | Пока нет | Пока нет | [8] |

В таблице статус **Поддерживается** означает, что функция работает либо в собственном ядре Linux проекта, либо в стандартном ядре. Ядро представляет собой центральную программу операционной системы.[3][4][5] Данные на страницах проекта расходятся относительно Mac Pro с чипом M2 Ultra: страница Fedora Asahi Remix указывает его как поддерживаемый, тогда как в таблице для серии M2 установщик для этой модели отмечен как находящийся в разработке.[2][4]

Установщик поддерживает компьютеры Mac с чипами M3 с 6 сентября 2026 года.[9] В отчете проекта от 27 декабря 2026 года перечислены другие нововведения за год:[10]

- Воспроизведение видео осуществляется через встроенный аппаратный видеодекодер чипа.
- Экраны MacBook Pro работают с частотой обновления 120 Гц.
- Работает датчик освещенности.
- На большинстве поддерживаемых Mac улучшено качество звука динамиков и микрофонов, а также увеличено время работы от аккумулятора.
- Трекпад распознает и игнорирует случайные касания ладонью.
- Виртуальные машины, позволяющие запускать вторую операционную систему внутри Linux, поддерживают аппаратное ускорение на компьютерах Mac с чипами M3.

## Как установить Asahi Linux

Проект Asahi Linux рекомендует **Fedora Asahi Remix** - специальную редакцию Fedora Linux 45, разрабатываемую совместно с Fedora Project. Рабочим окружением по умолчанию служит KDE Plasma 6.8. Также доступны вариант с GNOME 51, минимальная сборка и серверная версия.[2]

Для установки необходимо открыть приложение Terminal в macOS, выполнить следующую команду и ответить на запросы на экране:[2]

`curl https://alx.sh | sh`

Что важно знать перед установкой:[16]

- Операционная система macOS остается на компьютере, а владелец выбирает нужную систему при загрузке. Разработчики проекта не рекомендуют удалять macOS.
- Установщик всегда оставляет 38 ГБ свободного дискового пространства для обновлений macOS, поэтому на компьютере должно быть свободно больше этого объема.
- Эти компьютеры Mac не могут загружать Linux с USB-накопителя.
- Программы для автоматического удаления системы нет: Linux удаляется вручную путем стирания соответствующих разделов диска.
- Установить систему на iPad и iPhone невозможно.

На поддерживаемых компьютерах Mac работают экран, клавиатура, трекпад, динамики, микрофон, камера, Wi-Fi, Bluetooth и интерфейс USB 3.0 через разъем USB-C. Графические драйверы прошли официальные тесты на совместимость со стандартами OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0 и Vulkan 1.4, которые используются в играх и программах для работы с 3D-графикой.[2]

## Что пока не работает в Asahi Linux

По состоянию на 28 декабря 2026 года некоторые компоненты поддерживаемых компьютеров Mac не работают под управлением Asahi Linux.

- **Мониторы с подключением по USB-C**: не поддерживаются. На моделях Mac с разъемом HDMI внешний монитор можно подключить через него.[2]
- **Устройства Thunderbolt и USB4**: не поддерживаются в стабильной версии. У разработчиков имеется экспериментальный код.[2][10]
- **Touch ID**: сканер отпечатков пальцев не работает.[2]
- **ProMotion и HDR**: экран не может автоматически менять частоту обновления, а расширенный динамический диапазон недоступен.[2]
- **Видеокарты в Mac Pro**: не поддерживаются.[2]
- **3D-графика на Mac с чипами M3**: работа над графическим драйвером еще не завершена, поэтому трехмерные программы и игры работают медленно.[5][9]

## Linux на компьютерах Mac с чипами M4, M5 и M6

Asahi Linux нельзя установить на компьютеры Mac с чипами M4, M5 и M6.[6][7][8] В декабре 2026 года разработчики проекта представили первый код для моделей с чипом M5, который пока позволяет дойти лишь до начального экрана загрузки.[10][12]

Выпуском Linux для более новых моделей Mac занимаются два других проекта. Новостной портал о Linux Phoronix сообщил об обоих в декабре 2026 года.[13][14]

| Проект | Заявленные чипы | Последние новости | Источник |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Отчет о разработке от 27 декабря 2026 года | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | 13 декабря 2026 года | [13] |
| Aurora Silicon (бета) | От M1 до M6, MacBook Neo | 22 декабря 2026 года | [14][15] |

Авторы Gravity Linux заявляют о полноценной работе всех моделей Mac на базе M4, а также ноутбука MacBook Neo. Среди известных проблем называются сканер отпечатков пальцев, некоторые USB-устройства и режим HDR.[13] Проект Aurora Silicon определяет свой выпуск как бета-версию, то есть тестовую сборку, в которой уровень поддержки различается в зависимости от конкретного чипа. Дистрибутив доступен в вариантах на базе Fedora, Ubuntu, Debian, Arch Linux, NixOS и Omarchy.[14]

По данным Phoronix, оба проекта активно применяют искусственный интеллект для ускорения разработки. В свою очередь, Asahi Linux не принимает наработки, созданные при помощи генеративного ИИ.[11][15]

## Частые вопросы

### Что такое Asahi Linux?

Asahi Linux - это волонтерский проект, обеспечивающий работу Linux на компьютерах Mac с чипами собственной разработки Apple. Его основал Гектор Мартин (Hector Martin), начав с моделей Mac на базе M1 2020 года. Готовый к установке дистрибутив проекта называется Fedora Asahi Remix и выпускается совместно с Fedora Project. [1][2]

### На какие компьютеры Mac можно установить Asahi Linux?

Asahi Linux можно установить на Mac с чипами M1, M2 и M3: MacBook Air, MacBook Pro, iMac, Mac mini, а также Mac Studio с чипами M1 или M2. Модель Mac Studio с чипом M3 Ultra не поддерживается. Относительно Mac Pro на базе M2 данные на страницах самого проекта расходятся: на одной странице указана полная поддержка, а на другой сообщается, что установщик все еще находится в разработке. Эти сведения актуальны на 28 декабря 2026 года. [2][3][4][5]

### Можно ли запустить Linux на Mac с чипами M4, M5 или M6?

Не с помощью Asahi Linux: по состоянию на 28 декабря 2026 года он не устанавливается на компьютеры Mac с чипами M4, M5 и M6. Поддержку этих устройств развивают два других проекта: Gravity Linux работает на Mac с чипом M4 и на MacBook Neo, а бета-версия Aurora Silicon охватывает модели от M1 до M6. Издание Phoronix написало об обоих проектах в декабре 2026 года. [6][7][8][13][14][15]

### Как установить Asahi Linux?

На компьютере Mac с чипом M1, M2 или M3 откройте приложение Terminal в macOS, выполните команду curl https://alx.sh | sh и следуйте инструкциям на экране. Система macOS сохранится на компьютере, и вы сможете выбирать нужную ОС при запуске. Установщик оставляет 38 ГБ свободного места для обновлений macOS, поэтому на диске должно быть свободно больше этого объема. [2][16]

### Разрешает ли Apple запуск Linux на Mac и законен ли проект Asahi Linux?

Да. Apple предусмотрела в этих компьютерах Mac штатную возможность запуска сторонних операционных систем без джейлбрейка. Разработчики Asahi Linux отмечают, что их программное обеспечение законно для распространения и использования, поскольку оно не заимствует код из macOS. [1]

### Что пока не работает в Asahi Linux?

По состоянию на 28 декабря 2026 года Asahi Linux не поддерживает внешние мониторы по USB-C, устройства Thunderbolt и USB4, сканер Touch ID, технологии ProMotion и HDR, а также видеокарты в компьютерах Mac Pro. На моделях с чипами M3 трехмерная графика работает медленно, так как разработка графического драйвера еще не завершена. [2][5][9]

## Фразы для цитирования

- Asahi Linux - основанный Гектором Мартином (Hector Martin) волонтерский проект по адаптации Linux для компьютеров Mac с чипами собственной разработки Apple. [1]
- По состоянию на 28 декабря 2026 года Asahi Linux можно установить на Mac с чипами M1, M2 и M3 (за исключением Mac Studio с M3 Ultra), но нельзя установить на Mac с чипами A18 Pro, M4, M5 и M6. [3][4][5][6][7][8]
- Официальная поддержка компьютеров Mac с чипами M3 в Asahi Linux появилась 6 сентября 2026 года, однако работа над 3D-графикой для них еще не завершена. [5][9]
- Рекомендуемый проектом дистрибутив Fedora Asahi Remix основан на Fedora Linux 45. [2]
- Установщик Asahi Linux сохраняет macOS на компьютере и всегда оставляет 38 ГБ свободного дискового пространства для обновлений macOS. [16]
- Проект Asahi Linux не принимает код, созданный с использованием генеративного искусственного интеллекта. [11]
- В декабре 2026 года издание Phoronix сообщило, что проект Gravity Linux поддерживает компьютеры Mac с чипом M4, а бета-версия Aurora Silicon охватывает модели Mac с чипами от M1 до M6. [13][14]

## Хронология

- 2020: Apple начинает продажи первых компьютеров Mac с собственным чипом M1, ставших первыми целевыми устройствами для Asahi Linux. [1]
- 2026-09-06: В установщике Asahi Linux появляется официальная поддержка компьютеров Mac с чипами M3. [9]
- 2026-12-13: Проект Gravity Linux объявляет о поддержке компьютеров Mac с чипом M4 и ноутбука MacBook Neo. [13]
- 2026-12-22: Проект Aurora Silicon выпускает бета-версию для компьютеров Mac с чипами от M1 до M6. [14][15]
- 2026-12-27: Asahi Linux публикует отчет о разработке для ядра Linux 7.4, включающий первый код для компьютеров Mac с чипом M5. [10][12]

## Источники

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (проверено 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (проверено 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (проверено 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (проверено 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (проверено 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (проверено 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (проверено 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (проверено 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. опубликовано 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (проверено 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. опубликовано 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (проверено 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (проверено 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. опубликовано 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (проверено 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. опубликовано 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (проверено 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. опубликовано 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (проверено 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. опубликовано 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (проверено 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (проверено 2026-12-28; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Asahi Linux." Версия be058c1f, 2026-12-28. https://mimirwiki.com/ru/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/ru/wiki/asahi-linux](https://mimirwiki.com/ru/wiki/asahi-linux)
