---
title: "Gemini Decision 2"
subtitle: "Мультимодальная модель принятия решений от Google DeepMind, выдающая вероятности и оценки по рубрикаторам за один проход для текста, изображений, аудио, видео и PDF"
canonical_url: https://mimirwiki.com/ru/wiki/gemini-decision-2
language: ru
page_class: entity
revision_sha256: abbc5d4f6be768ae0f0aef63b38a9a8676eb70008010d4ed08a2921e3038a6e7
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ru/wiki/gemini-decision-2.md
  txt: https://mimirwiki.com/ru/wiki/gemini-decision-2.txt
  json: https://mimirwiki.com/ru/wiki/gemini-decision-2.json
  jsonld: https://mimirwiki.com/ru/wiki/gemini-decision-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-decision-2
  ko: https://mimirwiki.com/ko/wiki/gemini-decision-2
  ja: https://mimirwiki.com/ja/wiki/gemini-decision-2
  zh: https://mimirwiki.com/zh/wiki/gemini-decision-2
  es: https://mimirwiki.com/es/wiki/gemini-decision-2
  de: https://mimirwiki.com/de/wiki/gemini-decision-2
  fr: https://mimirwiki.com/fr/wiki/gemini-decision-2
  pt: https://mimirwiki.com/pt/wiki/gemini-decision-2
  it: https://mimirwiki.com/it/wiki/gemini-decision-2
  hi: https://mimirwiki.com/hi/wiki/gemini-decision-2
  ar: https://mimirwiki.com/ar/wiki/gemini-decision-2
---

> Canonical page: [https://mimirwiki.com/ru/wiki/gemini-decision-2](https://mimirwiki.com/ru/wiki/gemini-decision-2)

# Gemini Decision 2

> Представленная 15 декабря 2026 года в качестве преемника Gemini Decision 1 (выпущенной 11 ноября 2026 года), модель Gemini Decision 2 поддерживает три типа вопросов (да/нет, множественный выбор и оценка по рубрикатору) по цене $0.10 за 1 млн входных токенов при нулевой стоимости выходных токенов. Доступная через API Gemini Decisions в Google AI Studio, Gemini для бизнеса (публичное превью) и шлюзы, такие как Vercel AI Gateway, она требует от разработчиков перекалибровки пороговых значений вероятности при обновлении.

Gemini Decision 2  -  это мультимодальная модель принятия решений на основе искусственного интеллекта от Google DeepMind, которая оценивает общие входные данные (текст, изображения, аудио, видео или PDF) по пользовательским вопросам классификации или рубрикаторам и возвращает структурированные оценки вероятности за один проход без генерации текста в свободном формате.

**Также известно как:** Google Gemini Decision 2, google/gemini-decision-2

## Ключевые факты

- **Разработчик:** Google DeepMind [1]
- **Дата выпуска:** 15 декабря 2026 г. (на 2026-12-17) [1]
- **Поддерживаемые входные данные:** Нативные текст, изображения, аудио, видео и PDF [1]
- **Цены на API:** $0.10 за 1M входных токенов; плата за выходные токены отсутствует ($0) (на 2026-12-16) [1]
- **Типы вопросов:** Да/нет (логические), множественный выбор и оценка по рубрикатору [6]

## Основные сведения

- **Название модели:** Gemini Decision 2 [1]
- **Разработчик:** Google DeepMind [1]
- **Дата выпуска:** 15 декабря 2026 г. [1]
- **Предшественник:** Gemini Decision 1 (11 ноября 2026 г.) [6]
- **Тип вывода:** Вероятности и рубрикационные оценки за один проход (без прозы) [6]
- **Ценообразование:** $0.10 / 1M входных токенов; выходные токены бесплатно ($0, бесплатный уровень в AI Studio) [6]
- **Доступность:** Google AI Studio, Gemini для бизнеса (превью), Vercel AI Gateway [1]

## Однопроходный вероятностный скоринг против генеративных чат-ботов

В отличие от разговорных чат-ботов, генерирующих ответы токен за токеном, Gemini Decision 2 считывает общие входные данные (текст, изображение, аудио, видео или PDF) вместе с фиксированным набором вопросов пользователя и выдает структурированные оценки вероятности для каждого варианта за один проход.[1][4][6] API Decisions поддерживает три формата вопросов: бинарные оценки да/нет, маршрутизацию с множественным выбором (`choice`) и числовую оценку по рубрикатору (`score`).[4][5][6]

В своем анонсе от 15 декабря 2026 года Google DeepMind сообщила, что Gemini Decision 2 превзошла Gemini Decision 1 на 13 пунктов по индексу Artificial Analysis Decision Index при более высокой скорости работы, а также отметила, что с момента запуска Decision 1 11 ноября 2026 года через API Gemini Decisions было обработано более 30 миллиардов решений.[1][6]

## Ценовая модель, доступность платформ и рекалибровка пороговых значений

Gemini Decision 2 сохраняет ценовую политику Gemini Decision 1 на уровне $0.10 за 1 миллион входных токенов при нулевой стоимости выходных токенов (плюс бесплатный уровень в Google AI Studio). Входные токены общих данных тарифицируются один раз за запрос независимо от количества привязанных вопросов; пакетная обработка и кэширование контекста не поддерживаются.[1][6]

| Интеграция / Аспект | Задокументированное поведение | Источник |
| --- | --- | --- |
| Платформы Google | Доступно в Google AI Studio и в публичном превью через Gemini для бизнеса / Google Cloud | [1][2][3] |
| Сторонние шлюзы | Поддерживается через Vercel AI Gateway (`google/gemini-decision-2`), OpenRouter, LangChain, LiteLLM, Pydantic AI и другие | [5][6] |
| Калибровка порога | Vercel отмечает, что логические вероятности теперь охватывают весь диапазон от 0 до 1, а уверенность Score отражает кластеризацию предсказаний, поэтому обновляющимся командам необходимо перепроверить существующие пороговые значения | [5] |

## Примечания независимой технической оценки

Технический обзор Службы ИТ-исследований Шанхайского университета Нью-Йорка (NYU Shanghai) от 16 декабря 2026 года показал, что Gemini Decision 2 разделила высший балл в индексе Decision Index при задержке в 123 мс, отметив при этом, что при цене $0.10 за миллион входных токенов она стоит примерно в 2.4 раза дороже конкурирующей модели, показавшей аналогичный результат на том же бенчмарке.[6] Как документация Google, так и сторонние анализы подчеркивают, что калибровка вероятностей и пороговые значения принятия решений зависят от допустимой погрешности каждого конкретного внедрения.[4][5]

## Область применения Gemini Decision 2 и неподтвержденные элементы

Эта статья основана на анонсе Google DeepMind от 15 декабря 2026 года, документации и примечаниях к выпуску Google Cloud Gemini Decision 2 и Decisions API, чеджлоге Vercel от 15 декабря, а также техническом анализе RITS NYU Shanghai от 16 декабря.[1][2][3][4][5][6]

По состоянию на 17 декабря 2026 года показатели доменно-специфичных реальных частот ошибок в критически важных производственных средах, независимые долгосрочные аудиты бенчмарков, а также различия в ценах или модальностях на сторонних API-шлюзах остаются неподтвержденными.[5][6]

## Частые вопросы

### Чем Gemini Decision 2 отличается от стандартного чат-бота Gemini?

Вместо генерации текстовых ответов по словам, Gemini Decision 2 оценивает общие входные данные по фиксированным вопросам да/нет, с множественным выбором или рубрикаторам и возвращает оценки вероятности за один проход без платы за выходные токены. [1][6]

### Какие входные данные и цены применимы к Gemini Decision 2?

Модель нативно поддерживает ввод текста, изображений, аудио, видео и PDF по цене $0.10 за 1 миллион входных токенов при нулевой стоимости выходных токенов (с бесплатным уровнем в Google AI Studio); токены общих входных данных оплачиваются один раз за запрос. [1][6]

### Что следует проверить разработчикам при обновлении с Gemini Decision 1?

В чеджлоге Vercel отмечается, что, хотя формат запроса остался прежним, логические вероятности теперь охватывают весь диапазон от 0 до 1, а уверенность Score отражает кластеризацию предсказаний, поэтому существующие пороговые значения вероятности и уверенности необходимо перепроверить. [5]

### Где доступна Gemini Decision 2?

Она доступна через API Gemini Decisions в Google AI Studio, в публичном превью на платформе Gemini для бизнеса / Google Cloud, а также через сторонние интеграции, включая Vercel AI Gateway, LangChain и OpenRouter. [1][3][5][6]

## Фразы для цитирования

- 15 декабря 2026 года Google DeepMind выпустила Gemini Decision 2, мультимодальную модель принятия решений с поддержкой нативных входных данных в виде текста, изображений, аудио, видео и PDF. [1][2]
- Gemini Decision 2 оценивает общие входные данные по фиксированным вопросам да/нет, множественного выбора или с оценкой по рубрикаторам за один проход по цене $0.10 за 1 млн входных токенов и с нулевой комиссией за выходные токены. [1][4][6]
- Google DeepMind сообщила о росте на 13 пунктов по сравнению с Gemini Decision 1 в индексе Artificial Analysis Decision Index и заявила, что с момента запуска API Decisions 11 ноября 2026 года было обработано более 30 миллиардов решений. [1][6]
- Vercel добавила google/gemini-decision-2 в AI Gateway 15 декабря 2026 года и рекомендовала разработчикам перепроверить существующие пороговые значения вероятности и уверенности при миграции с Decision 1. [5]
- По состоянию на 17 декабря 2026 года показатели производственных ошибок в специализированных доменах и независимая верификация через сторонние шлюзы развертывания остаются неподтвержденными. [5][6]

## Хронология

- 2026-11-11: Google запускает API Gemini Decisions с моделью Gemini Decision 1. [6]
- 2026-12-15: Google DeepMind выпускает Gemini Decision 2 в Google AI Studio и Gemini для бизнеса (публичное превью) с одновременной доступностью на Vercel AI Gateway. [1][3][5]

## Источники

1. Gemini Decision 2: A frontier decision model. Google DeepMind (The Keyword). опубликовано 2026-12-15. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ (проверено 2026-12-17; tier 3: official site)
2. Gemini Decision 2 Model Documentation. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/gemini/decision (проверено 2026-12-17; tier 3: official site)
3. Gemini Platform Release Notes. Google Cloud. опубликовано 2026-12-15. https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes (проверено 2026-12-17; tier 3: official site)
4. Decisions API Overview. Google Cloud. https://docs.cloud.google.com/gemini/platform/models/capabilities/decisions (проверено 2026-12-17; tier 3: official site)
5. Gemini Decision 2 now available on AI Gateway. Vercel. опубликовано 2026-12-15. https://vercel.com/changelog/gemini-decision-2-now-available-on-ai-gateway (проверено 2026-12-17; tier 3: official site)
6. Gemini Decision 2 Ties the Top of the Decision Index at 123 ms. NYU Shanghai Research IT Services. опубликовано 2026-12-16. https://rits.shanghai.nyu.edu/ai/gemini-decision-2-ties-the-top-of-the-decision-index-at-123-ms/ (проверено 2026-12-17; tier 2: academic or news)

## Цитировать эту страницу

Mimirwiki. "Gemini Decision 2." Версия abbc5d4f, 2026-12-17. https://mimirwiki.com/ru/wiki/gemini-decision-2
---

Canonical page: [https://mimirwiki.com/ru/wiki/gemini-decision-2](https://mimirwiki.com/ru/wiki/gemini-decision-2)
