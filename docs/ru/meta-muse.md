---
title: "Meta Muse"
subtitle: "Экосистема персональных ИИ-агентов Meta, включающая приложения Muse, Realtime Voice API и модели Glimmer 1.5"
canonical_url: https://mimirwiki.com/ru/wiki/meta-muse
language: ru
page_class: entity
revision_sha256: cac8c58463c5697184d28741e6053c851161873797e5b442ab8b7815a670690e
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 19
alternates:
  md: https://mimirwiki.com/ru/wiki/meta-muse.md
  txt: https://mimirwiki.com/ru/wiki/meta-muse.txt
  json: https://mimirwiki.com/ru/wiki/meta-muse.json
  jsonld: https://mimirwiki.com/ru/wiki/meta-muse.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse
  ko: https://mimirwiki.com/ko/wiki/meta-muse
  ja: https://mimirwiki.com/ja/wiki/meta-muse
  zh: https://mimirwiki.com/zh/wiki/meta-muse
  es: https://mimirwiki.com/es/wiki/meta-muse
  de: https://mimirwiki.com/de/wiki/meta-muse
  fr: https://mimirwiki.com/fr/wiki/meta-muse
  pt: https://mimirwiki.com/pt/wiki/meta-muse
  it: https://mimirwiki.com/it/wiki/meta-muse
  hi: https://mimirwiki.com/hi/wiki/meta-muse
  ar: https://mimirwiki.com/ar/wiki/meta-muse
---

> Canonical page: [https://mimirwiki.com/ru/wiki/meta-muse](https://mimirwiki.com/ru/wiki/meta-muse)

# Meta Muse

> Meta Muse стартовал в сентябре 2026 года как персональный ИИ-агент на базе Muse Spark. Затем сервис вышел в Великобританию (23 ноября) и ЕС (7 декабря, для лиц от 18 лет). 17 декабря 2026 года Meta выпустила API речи в речь (speech-to-speech) Muse Realtime Voice с поддержкой 11 языков, включая корейский, более 200 готовых голосов и тарификацией $0,02 в минуту сессии. В том же месяце Meta опубликовала веса Muse Glimmer 1.5 30B по лицензии Apache 2.0, а Magnitude выпустила квантизации GGUF в 2 и 3 бита.

Meta Muse это экосистема персональных ИИ-агентов и семейство моделей, представленные Meta 8 сентября 2026 года. Агенты выполняют задачи, одобренные пользователем, в изолированных облачных виртуальных компьютерах. В декабре 2026 года Meta расширила Muse на ЕС, запустила API Muse Realtime Voice и выпустила модель с открытыми весами Muse Glimmer 1.5 30B.

**Также известно как:** Muse, Muse Realtime Voice, 메타 뮤즈

## Ключевые факты

- **Первый запуск:** 2026-09-08 (США); Великобритания 2026-11-23; ЕС 2026-12-07 [6]
- **API Realtime Voice:** Запущен 2026-12-17 ($0,02 за минуту сессии) (на 2026-12-21) [12]
- **Языки голоса / пресеты:** 11 языков, включая корейский; более 200 голосов [13]
- **Модель с открытыми весами:** Muse Glimmer 1.5 30B (Apache 2.0, декабрь 2026) [17]
- **Локальный GGUF (Magnitude):** IQ3_XXS 11,29 ГБ / IQ2_XXS 8,63 ГБ [19]

## Основные сведения

- **Разработчик:** Meta (Meta Superintelligence Labs) [6]
- **Первый запуск:** 8 сентября 2026 года (США) [1]
- **Выход на рынки:** Великобритания (23 ноября 2026), ЕС (7 декабря 2026, 18+) [6]
- **API Realtime Voice:** 17 декабря 2026 года (WebSocket, речь в речь) [12]
- **Стоимость голоса:** $0,02 за минуту (по реальному времени, тарификация посекундная) [14]
- **Языки голоса:** 11 (EN, FR, DE, ES, PT, IT, ZH, JA, KO, HI, MS) [13]
- **Релиз с открытыми весами:** Muse Glimmer 1.5 30B (29,6 млрд плотных параметров, контекст более 1 млн токенов) [17]
- **Интеграция в рознице:** Walmart Agent Gateway (24 ноября 2026), Gopuff [5]

## Запуск персонального агента Meta Muse и глобальное расширение

Meta представила **Muse** 8 сентября 2026 года как персонального ИИ-агента. Для каждого пользователя он работает в изолированном облачном виртуальном компьютере и выполняет одобренные задачи в подключенных приложениях и на веб-сайтах, не раскрывая исходных паролей и данных банковских карт.[1][7][9] 23 ноября сервис вышел в Великобританию, 24 ноября интегрировал покупки в чёрную пятницу через Walmart Agent Gateway и Gopuff, а 7 декабря 2026 года был запущен в **Европейском союзе** для взрослых старше 18 лет на iOS, Android, `muse.ai` и WhatsApp. Meta заявляет, что переписки в Muse и данные виртуальных машин не передаются рекламным системам Meta.[2][3][5][6][10][11]

## Muse Realtime Voice API (17 декабря 2026)

17 декабря 2026 года Meta представила **Muse Realtime Voice**, модель речи в речь через WebSocket в составе Meta Model API. Она поддерживает асинхронную передачу задач серверным агентам со стороны клиента или сервера, пока разговор продолжается.[12][13] Поддерживаются **11 проверенных языков** (английский, французский, немецкий, испанский, португальский, итальянский, мандаринский китайский, японский, **корейский**, хинди и малайский), **более 200 готовых голосов**, настраиваемые персона и паузы, а также официальные руководства (cookbooks) для LiveKit и Pipecat.[12][13][15]

В стандартном режиме Meta Model API (без обучения на пользовательском контенте) время сессии стоит **$0,02 за минуту** (тарификация поминутная по секундам, включая паузы). Токены делегированных текстовых моделей на стороне сервера и веб-поиски оплачиваются отдельно.[13][14] Для сравнения: в документации по ценам Muse Image 2 стоит $0,01 за изображение, а **режим Contributor** (позволяющий Meta обучаться на промптах, коде и контексте) доступен только с подпиской Muse Code.[14]

## Muse Glimmer 1.5 30B и квантизации GGUF от Magnitude

Meta Superintelligence Labs выпустила **[Muse Glimmer 1.5 30B](https://mimirwiki.com/ru/wiki/muse-glimmer-1-5)** в декабре 2026 года по лицензии Apache 2.0. Это плотный каузальный трансформер на 29,6 млрд параметров с 52 слоями, повторяющимся чередованием локального и глобального gated-внимания в соотношении 3:1, GQA 16:1 (32 головы Q и 2 головы KV), контекстом более 1 млн токенов и нативной поддержкой изображений и видео.[17] Модель входит в семейство мультимодальных релизов, например [Muse Video 2](https://mimirwiki.com/ru/wiki/muse-video-2).

Независимый разработчик **Magnitude** опубликовал квантизации GGUF на основе Block-GPTQ с масштабированием только по BF16-учителю (scale-only QAD) для весов Meta BF16 объёмом 59,2 ГБ. Также были опубликованы спекулятивный драфтер Meta DFlash-2 (`1.88 GB`) и визуальный проектор ViT-G/14 (`1.66 GB`). Модели работают через локальные эндпоинты, совместимые с OpenAI и Anthropic, на порту `10100`:[19]

| Вариант | Размер | Forward KL относительно BF16 | Совпадение Top-1 | EAR |
| --- | --- | --- | --- | --- |
| Оригинал BF16 | 59,2 ГБ | 0 | 100% | 100% |
| Meta `Q4_K` (референс QAT) | 15,69 ГБ | 0,09468 | 90,26% | 90,78% |
| Magnitude `IQ3_XXS` (3 бита) | 11,29 ГБ | 0,06468 | 92,48% | 92,71% |
| Magnitude `IQ2_XXS` (2 бита) | 8,63 ГБ | 0,13810 | 88,45% | 88,51% |

## Неподтвержденные пункты Meta Muse на 21 декабря 2026 года

По состоянию на 21 декабря 2026 года отсутствуют независимые сторонние оценки качества корейского разговорного режима и задержки Muse Realtime Voice, а также независимые бенчмарки, подтверждающие заявленные Magnitude метрики совпадения GGUF.[12][19] Не подтверждены объёмы коммерческих транзакций по интеграции с Walmart, точные квоты платной подписки в ЕС и график возможного запуска потребительского агента Muse в Южной Корее.[3][6][10]

## Частые вопросы

### Что такое Muse Realtime Voice и сколько он стоит?

Запущенный 17 декабря 2026 года, Muse Realtime Voice это WebSocket API Meta для речи в речь с поддержкой 11 языков (включая корейский), более 200 готовых голосов и асинхронной передачи задач. В стандартном режиме стоимость составляет $0,02 за минуту подключенной сессии (включая паузы), тарификация посекундная. Вызовы делегированных моделей оплачиваются отдельно. [12][13][14]

### Поддерживается ли корейский язык в Muse Realtime Voice?

Да. Официальная публикация Meta о запуске и документация Model API указывают корейский среди 11 проверенных языков наряду с английским, французским, немецким, испанским, португальским, итальянским, мандаринским китайским, японским, хинди и малайским. [12][13]

### Где на платформе Meta доступен режим Contributor?

В документации Meta по ценам указано, что режим Contributor (позволяющий обучать будущие модели Meta на пользовательском контенте) доступен только с подпиской Muse Code. [14]

### Как сборки GGUF Muse Glimmer 1.5 от Magnitude соотносятся с Q4_K от Meta?

Согласно карточке модели Magnitude, IQ3_XXS (11,29 ГБ) на 28% меньше, чем Q4_K от Meta (15,69 ГБ). Его Forward KL составляет 0,06468, а совпадение Top-1 с BF16 равно 92,48% (против 0,09468 и 90,26% у Q4_K от Meta). IQ2_XXS весит 8,63 ГБ и имеет совпадение Top-1 88,45%. Это самостоятельно заявленные метрики. [19]

## Фразы для цитирования

- Meta запустила Muse в США 8 сентября 2026 года, в Великобритании 23 ноября и в ЕС (для лиц от 18 лет) 7 декабря 2026 года. [1][2][6][10]
- 17 декабря 2026 года Meta выпустила API речи в речь Muse Realtime Voice с 11 языками, включая корейский, и более чем 200 готовыми голосами. [12][13]
- Muse Realtime Voice стоит $0,02 за минуту подключенной сессии (включая паузы), вызовы делегированных моделей оплачиваются отдельно. [13][14]
- Согласно документации Meta по ценам, режим Contributor доступен только с подпиской Muse Code. [14]
- Muse Glimmer 1.5 30B это модель по лицензии Apache 2.0: плотный каузальный трансформер на 29,6 млрд параметров с 52 слоями, GQA 16:1, контекстом более 1 млн токенов и нативной поддержкой изображений и видео. [17]
- В README Magnitude указаны IQ3_XXS (11,29 ГБ, Top-1 92,48%) и IQ2_XXS (8,63 ГБ, Top-1 88,45%), а также файлы DFlash-2 объёмом 1,88 ГБ и ViT-G/14 объёмом 1,66 ГБ. [19]
- По состоянию на 21 декабря 2026 года независимые оценки качества корейского голоса Muse и независимые проверки метрик GGUF от Magnitude отсутствуют. [12][19]

## Хронология

- 2026-09-08: Meta представляет Muse как персонального ИИ-агента в США. [1][7]
- 2026-11-23: Meta выводит Muse в Великобританию. [2]
- 2026-11-24: Walmart объявляет об интеграции покупок в чёрную пятницу через Walmart Agent Gateway. [3][4]
- 2026-12-07: Meta запускает Muse в Европейском союзе для взрослых от 18 лет. [6][10]
- 2026-12-17: Meta представляет API речи в речь Muse Realtime Voice ($0,02 в минуту, 11 языков, включая корейский). [12][13][14]

## Источники

1. Introducing Muse: The World's First Personal AI Agent Built for Everyone. Meta Newsroom. опубликовано 2026-09-08. https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/ (проверено 2026-12-08; tier 3: official site)
2. Introducing Muse in the UK: A Personal AI Agent You Control. Meta Newsroom. опубликовано 2026-11-23. https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/ (проверено 2026-12-08; tier 3: official site)
3. Walmart's Black Friday Deals Continue. Meta's Muse Can Now Shop Them, Too.. Walmart Corporate News. опубликовано 2026-11-24. https://corporate.walmart.com/news/2026/11/black-friday-deals-with-meta-muse (проверено 2026-12-08; tier 3: official site)
4. Walmart teams up with Meta to bring Black Friday deals to AI agent Muse. TechCrunch. опубликовано 2026-11-24. https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/ (проверено 2026-12-08; tier 2: academic or news)
5. Gopuff Joins Walmart In Letting Meta's Muse AI Agent Shop For Customers. The Shelby Report. опубликовано 2026-11-24. https://theshelbyreport.com/2026/11/24/gopuff-joins-walmart-in-letting-metas-muse-ai-agent-shop-for-customers/ (проверено 2026-12-08; tier 2: academic or news)
6. Meet Muse: Your Personal AI Agent, Now in the EU. Meta Newsroom. опубликовано 2026-12-07. https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/ (проверено 2026-12-08; tier 3: official site)
7. How We Designed Muse. Meta (Muse Blog). опубликовано 2026-09-08. https://muse.ai/blog/how-we-designed-muse (проверено 2026-12-08; tier 3: official site)
8. Muse Is Rolling Out to More People Around the World: Muse Does the Work. You Stay in Control.. Meta Newsroom. опубликовано 2026-11-24. https://about.fb.com/news/2026/11/muse-is-rolling-out-to-more-people-around-the-world-muse-does-the-work-you-stay-in-control/ (проверено 2026-12-08; tier 3: official site)
9. How We Built Safety Into Muse. Meta (Muse Blog). опубликовано 2026-09-08. https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse (проверено 2026-12-08; tier 3: official site)
10. Meta launches Muse AI agent in EU. Reuters (via Euronext). опубликовано 2026-12-07. https://live.euronext.com/en/financial-news/meta-launches-muse-ai-agent-eu (проверено 2026-12-08; tier 2: academic or news)
11. Llega a Espana Muse: el agente personal de IA que tu controlas. Meta Newsroom Spain. опубликовано 2026-12-07. https://about.fb.com/es/news/2026/12/llega-a-espana-muse-el-agente-personal-de-ia-que-tu-controlas/ (проверено 2026-12-08; tier 3: official site)
12. Introducing Muse Realtime Voice. Meta AI Research. опубликовано 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (проверено 2026-12-21; tier 3: official site)
13. Speech to speech with Muse Realtime Voice - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/muse-realtime-voice (проверено 2026-12-21; tier 3: official site)
14. Pricing and rate limits - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/pricing-rate-limits (проверено 2026-12-21; tier 3: official site)
15. Build voice agents with LiveKit and Pipecat - Meta Model API Docs. Meta Model API. https://dev.meta.ai/docs/cookbook/livekit-and-pipecat (проверено 2026-12-21; tier 3: official site)
16. meta-models/Muse-Glimmer-1.5-30B Model Card. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B (проверено 2026-12-21; tier 3: official site)
17. meta-models/Muse-Glimmer-1.5-30B README. Hugging Face (Meta). https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/README.md (проверено 2026-12-21; tier 3: official site)
18. magnitudedev/Muse-Glimmer-1.5-30B-GGUF Model Card. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF (проверено 2026-12-21; tier 2: academic or news)
19. magnitudedev/Muse-Glimmer-1.5-30B-GGUF README. Hugging Face (Magnitude). https://huggingface.co/magnitudedev/Muse-Glimmer-1.5-30B-GGUF/raw/main/README.md (проверено 2026-12-21; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Meta Muse." Версия cac8c584, 2026-12-21. https://mimirwiki.com/ru/wiki/meta-muse
---

Canonical page: [https://mimirwiki.com/ru/wiki/meta-muse](https://mimirwiki.com/ru/wiki/meta-muse)
