---
title: "Mistral 5"
subtitle: "Семейство мультимодальных MoE-моделей с открытыми весами NemoChonk от Mistral AI, представленное в предварительной версии с Nano и Flash"
canonical_url: https://mimirwiki.com/ru/wiki/mistral-5
language: ru
page_class: entity
revision_sha256: bcac7928470230122a18b8f20c7517779d0d39d525d193d75ad1720eed83f702
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/mistral-5.md
  txt: https://mimirwiki.com/ru/wiki/mistral-5.txt
  json: https://mimirwiki.com/ru/wiki/mistral-5.json
  jsonld: https://mimirwiki.com/ru/wiki/mistral-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-5
  ko: https://mimirwiki.com/ko/wiki/mistral-5
  ja: https://mimirwiki.com/ja/wiki/mistral-5
  zh: https://mimirwiki.com/zh/wiki/mistral-5
  es: https://mimirwiki.com/es/wiki/mistral-5
  de: https://mimirwiki.com/de/wiki/mistral-5
  fr: https://mimirwiki.com/fr/wiki/mistral-5
  pt: https://mimirwiki.com/pt/wiki/mistral-5
  it: https://mimirwiki.com/it/wiki/mistral-5
  hi: https://mimirwiki.com/hi/wiki/mistral-5
  ar: https://mimirwiki.com/ar/wiki/mistral-5
---

> Canonical page: [https://mimirwiki.com/ru/wiki/mistral-5](https://mimirwiki.com/ru/wiki/mistral-5)

# Mistral 5

> Предварительно обученные совместно с NVIDIA через коалицию Nemotron, обе предварительные модели принимают текстовые и визуальные входные данные, выводят текст, поддерживают окно контекста в 1 миллион токенов и предлагают настраиваемое усилие рассуждения (низкое, высокое, максимальное). Mistral 5 Nano содержит 95,2 млрд общих и 6,7 млрд активных параметров для работы на одном GPU H100 или H200, в то время как Mistral 5 Flash масштабируется до 422,1 млрд общих и 24,1 млрд активных параметров. Обе используют лицензию Mistral 5 Ecosystem Open-Weight License, требующую отдельного коммерческого соглашения для провайдеров Model-as-a-Service или организаций с выручкой более 1 миллиарда долларов за последовательные 12 месяцев.

Mistral 5 (также известная как NemoChonks) - это семейство мультимодальных ИИ-моделей смешения экспертов (MoE) с открытыми весами, представленное в предварительной версии французской ИИ-компанией Mistral AI 17 декабря 2026 года, начиная с Mistral 5 Nano и Mistral 5 Flash.

**Также известно как:** Mistral 5, NemoChonks, Mistral 5 Nano, Mistral 5 Flash, Мистраль 5

## Ключевые факты

- **Разработчик:** Mistral AI (совместно предварительно обучено с NVIDIA через коалицию Nemotron) [2]
- **Дата предварительного релиза:** 17 декабря 2026 г. (предварительные версии Nano и Flash) [1]
- **Размер Mistral 5 Nano:** 95,2B общих / 6,7B активных параметров (1x H100 или H200) [2]
- **Размер Mistral 5 Flash:** 422,1B общих / 24,1B активных параметров (8x H100 / 4x H200 / 2x B200 или B300) [3]
- **Контекст и модальности:** Окно контекста 1M токенов; ввод текста и изображений, вывод текста [2]

## Основные сведения

- **Разработчик:** Mistral AI (с NVIDIA) [1]
- **Дата предварительной версии:** 17 декабря 2026 г. [1]
- **Представленные модели:** Mistral 5 Nano (95.2B/6.7B), Mistral 5 Flash (422.1B/24.1B) [2]
- **Архитектура:** Смешение экспертов (MoE), токенизатор n4-v6 (~262k словарь) [2]
- **Окно контекста:** 1 000 000 токенов [2]
- **Лицензия:** Mistral 5 Ecosystem Open-Weight License (модифицированная MIT) [4]

## Обзор и предварительный просмотр в декабре 2026 г.

17 декабря 2026 года французская ИИ-лаборатория Mistral AI анонсировала предварительную версию своего семейство моделей Mistral 5, официально получившего прозвище NemoChonks, выпустив открытые веса для Mistral 5 Nano и Mistral 5 Flash[1][6]. Обе модели были предварительно обучены совместно с NVIDIA через коалицию Nemotron и разработаны для обеспечения возможностей рассуждения и программирования пограничного класса при меньшем объеме активных параметров по сравнению с конкурирующими пограничными моделями с открытыми весами[1][2][3]. Независимые репортажи TechCrunch цитируют вице-президента Mistral по науке Пьера Стока, заявившего, что релиз появляется через четыре месяца после Mistral Flash 4 и нацелен на конкуренцию с открытыми весами против ведущих китайских ИИ-лабораторий, включая DeepSeek[6].

## Архитектура модели и спецификации

Обе предварительные версии Mistral 5 используют разреженную архитектуру смешения экспертов (MoE) с токенизатором n4-v6 (около 262 000 словарный запас), принимают текстовые и визуальные входные данные для вывода текста, поддерживают окно контекста в 1 миллион токенов и предоставляют элементы управления усилием рассуждения для каждого запроса (низкое, высокое и максимальное, по умолчанию высокое)[2][3]. Mistral 5 Nano Preview (NemoChonk-Nano-95B-A7B-Preview) содержит 95,2 миллиарда общих параметров с 6,7 миллиарда активных параметров в точности MXFP4 и имеет размер для обслуживания на одном графическом процессоре NVIDIA H100 или H200[2]. Mistral 5 Flash Preview (NemoChonk-Flash-422B-A24B-Preview) масштабируется до 422,1 миллиарда общих параметров с 24,1 миллиарда активных параметров, ориентируясь на агентские и многоэтапные рабочие нагрузки кодирования на оборудовании 8x H100, 4x H200, 2x B200 или 2x B300[3]. Mistral также опубликовала специализированный репозиторий GitHub, поддерживающий самостоятельное развертывание обеих контрольных точек предварительной версии[5].

## Mistral 5 Ecosystem Open-Weight License

В отличие от либеральных релизов Apache 2.0, предварительные версии Mistral 5 распространяются по лицензии Mistral 5 Ecosystem Open-Weight License, представляющей собой модифицированную версию лицензии MIT[4]. Лицензия разрешает бесплатное использование, модификацию, тонкую настройку и распространение для большинства разработчиков, но требует отдельной коммерческой лицензии от Mistral перед любым использованием, если лицензиат или его аффилированные лица управляют бизнесом Model-as-a-Service (предоставляя модель через API или размещенные конечные точки, где третьи стороны контролируют входные данные, параметры или данные обучения) или генерируют более 1 миллиарда долларов совокупной выручки за любой последовательный 12-месячный период[4]. Лицензия исключает из определения Model-as-a-Service продукты для конечных пользователей, возможности которых встроены исключительно в определенные функции, и разрешает использование через собственные размещенные службы Mistral в соответствии с их отдельными условиями[4].

## Неподтвержденные детали и открытые вопросы

По состоянию на 18 декабря 2026 года Mistral AI не объявила дату выпуска общей доступности для окончательных контрольных точек Mistral 5 после предварительной версии[1][2][3]. Независимые сторонние бенчмарк-измерения на различных конфигурациях оборудования и организационно-специфические юридические заключения в рамках модифицированной лицензии на открытые веса остаются неподтвержденными[4][6].

## Частые вопросы

### В чем разница между Mistral 5 Nano и Mistral 5 Flash?

Mistral 5 Nano имеет 95,2B общих и 6,7B активных параметров и помещается на одном GPU H100 или H200, в то время как Mistral 5 Flash имеет 422,1B общих и 24,1B активных параметров, предназначенных для более тяжелых агентских и кодирующих задач на системах из нескольких GPU. [2][3]

### Какие входы и длину контекста поддерживают предварительные модели Mistral 5?

И Mistral 5 Nano, и Mistral 5 Flash принимают ввод текста и изображений, генерируют текст на выходе, поддерживают окно контекста в 1 миллион токенов и позволяют устанавливать низкое, высокое или максимальное усилие рассуждения на запрос. [2][3]

### Кто сотрудничал с Mistral AI при предварительном обучении Mistral 5?

Mistral AI совместно предварительно обучила как Mistral 5 Nano Preview, так и Mistral 5 Flash Preview с NVIDIA через коалицию Nemotron. [1][2][3]

### Может ли любая компания бесплатно разместить Mistral 5 самостоятельно?

Большинство разработчиков могут свободно использовать и модифицировать веса по лицензии Mistral 5 Ecosystem Open-Weight License, однако провайдеры Model-as-a-Service и организации с совокупной выручкой более 1 миллиарда долларов за последовательные 12 месяцев должны получить отдельную коммерческую лицензию от Mistral. [4]

## Фразы для цитирования

- Mistral AI представила семейство предварительной версии Mistral 5 (NemoChonk) 17 декабря 2026 года с открытыми весами для Mistral 5 Nano и Mistral 5 Flash, предварительно обученными совместно с NVIDIA через коалицию Nemotron. [1][2][3]
- Mistral 5 Nano Preview имеет 95,2B общих и 6,7B активных параметров и работает на одном GPU H100 или H200, а Mistral 5 Flash Preview имеет 422,1B общих и 24,1B активных параметров. [2][3]
- Обе предварительные модели поддерживают окно контекста 1M токенов, ввод текста и изображений с выводом текста, токенизатор n4-v6 (~262k словарь) и настраиваемое низкое/высокое/максимальное усилие рассуждения. [2][3]
- Лицензия Mistral 5 Ecosystem Open-Weight License является модифицированной лицензией MIT, требующей отдельного коммерческого соглашения для провайдеров Model-as-a-Service или лицензиатов с совокупной выручкой более 1 миллиарда долларов за последовательные 12 месяцев. [4]

## Хронология

- 2026-12-17: Mistral AI анонсирует предварительные версии Mistral 5 Nano и Mistral 5 Flash (NemoChonks) в своем блоге, на Hugging Face и GitHub. [1][2][3][5][6]

## Источники

1. Mistral 5. Nano and Flash. Mistral AI. опубликовано 2026-12-17. https://mistral.ai/news/mistral-5/ (проверено 2026-12-18; tier 3: official site)
2. Карточка модели Mistral 5 Nano - NemoChonk 95B (Предварительная версия). Mistral AI (Hugging Face). опубликовано 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md (проверено 2026-12-18; tier 3: official site)
3. Карточка модели Mistral 5 Flash Preview (NemoChonk 422B). Mistral AI (Hugging Face). опубликовано 2026-12-17. https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview/raw/main/README.md (проверено 2026-12-18; tier 3: official site)
4. Mistral 5 Ecosystem Open-Weight License. Mistral AI (Hugging Face). https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/LICENSE.md (проверено 2026-12-18; tier 3: official site)
5. Официальный репозиторий Mistral5-NemoChonk-Preview. Mistral AI (GitHub). https://github.com/mistral/Mistral5-NemoChonk-Preview (проверено 2026-12-18; tier 3: official site)
6. Mistral takes aim at China's open AI dominance with two new models. TechCrunch. опубликовано 2026-12-17. https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/ (проверено 2026-12-18; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Mistral 5." Версия bcac7928, 2026-12-18. https://mimirwiki.com/ru/wiki/mistral-5
---

Canonical page: [https://mimirwiki.com/ru/wiki/mistral-5](https://mimirwiki.com/ru/wiki/mistral-5)
