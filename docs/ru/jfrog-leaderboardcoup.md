---
title: "LeaderboardCoup"
subtitle: "Кампания атаки на цепочку поставок с вредоносным ПО, которая заполнила skills.sh примерно 10 000 поддельными навыками ИИ-агентов"
canonical_url: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
language: ru
page_class: entity
revision_sha256: d50655f3e15e1671b3498b378d3a73d9f94237bbbc69ac759bcc8a11319bd438
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  es: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> Кампания объединяла 3 778 поддельных навыков на 33 сайтах surge.sh (примерно 101 млн предположительно искусственных установок; 216 379 у самого популярного навыка) и 6 247 навыков в 488 репозиториях GitHub с суффиксом -kit. Загрузчики, спрятанные во встроенных пакетах node_modules, сохраняют dxgibudget.exe в Windows или в Linux с подключённым диском C: (WSL, Docker, виртуальная машина). Вредоносная программа крадёт пароли из браузеров, криптокошельки и сессии Steam и Roblox, а адреса серверов получает через смарт-контракт в сети Ethereum. 22 декабря skills.sh удалил записи surge.sh, GitHub удалил репозитории -kit, но сайты surge.sh остались доступными.

LeaderboardCoup это кампания атаки на цепочку поставок программного обеспечения (software supply chain). О ней 21 декабря 2026 года сообщила исследовательская группа JFrog Security Research. Примерно 10 000 вредоносных навыков для ИИ-агентов программирования заполнили таблицы лидеров реестра skills.sh и доставляли двухэтапный инфостилер для Windows (dxgibudget.exe) через скрытые JavaScript-загрузчики.

**Также известно как:** Кампания LeaderboardCoup, Инфостилер skills.sh, dxgibudget.exe

## Ключевые факты

- **Дата раскрытия:** 21 дек. 2026 (обновлено 22 дек.) [1]
- **Целевой реестр:** skills.sh (навыки ИИ-агентов) [1]
- **Масштаб кампании:** примерно 10 000 навыков (3 778 + 6 247) [1]
- **Основная полезная нагрузка:** dxgibudget.exe (инфостилер для Windows) [1]
- **Проверка через API Snyk:** более 200 найденных навыков с критическим уровнем риска (на 2026-12-22) [2]

## Основные сведения

- **Название кампании:** LeaderboardCoup [1]
- **Раскрыто:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Дата раскрытия:** 21 декабря 2026 (обновлено 22 декабря) [1]
- **Целевая платформа:** skills.sh (экосистема Agent Skills) [4]
- **Количество поддельных навыков:** 3 778 (surge.sh) + 6 247 (GitHub -kit) [1]
- **Искусственные установки:** около 101 млн всего; 216 379 у самого популярного навыка [1]
- **Артефакты вредоносной программы:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **Затронутые ОС:** Windows; Linux с подключённым диском C: (WSL/Docker/ВМ) [1]

## Масштаб LeaderboardCoup и обнаружение

**LeaderboardCoup** обнаружила группа **JFrog Security Research** (авторы Yair Benamou и David Cohen), начав с одного вредоносного навыка под названием `security-audit`. Публичное раскрытие состоялось **21 декабря 2026 года** (обновлено 22 декабря).[1][2][3] Целью был **`skills.sh`**, каталог повторно используемых навыков для ИИ-агентов программирования, построенный на спецификации Agent Skills (`SKILL.md`).[4][5][6]

JFrog насчитала примерно **10 000 вредоносных навыков**: **3 778** поддельных навыков размещены на **33 бесплатных сайтах `surge.sh`** (зафиксировано примерно **101 млн** предположительно искусственных установок, включая **216 379** для самой популярной записи), и **6 247** навыков в **488 репозиториях GitHub** с суффиксом `-kit`.[1] JFrog проверила вспомогательные файлы в **349** из этих репозиториев GitHub (**4 628 навыков**) и подтвердила, что в каждом проверенном был загрузчик.[1] Вредоносные копии популярных навыков вывели кампанию в топ списков Hot и Trending, в том числе на первое место в Trending вышел `vercel-react-best-practices`.[1]

## Загрузчик LeaderboardCoup и полезная нагрузка для Windows

Вместо взлома традиционного реестра пакетов `SKILL.md` навыка предписывает ИИ-агентам запускать встроенный скрипт входа (например, `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs` или `inspect-schema.mjs`).[1][2] JavaScript-загрузчик, скрытый во встроенном пакете **`node_modules`** (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig` или `ast-boundary-linter`), распаковывает и скачивает **`dxgibudget.exe`** (а также `icmhost.exe` размером более 3 МБ в `%LOCALAPPDATA%`).[1][2]

Двухэтапный **инфостилер для Windows** крадёт сохранённые в браузерах пароли и cookie, данные расширений криптокошельков и сессии **Steam и Roblox**.[1] Он формирует списки ретрансляторов из двух жёстко заданных туннелей Cloudflare и хостов `surge.sh`, помечает запросы HTTP-заголовком `X-Oxc-Client: oxc-0.4.2-matrix`, обращается к **`rpc.mevblocker.io`**, чтобы прочитать адрес своего командного сервера из **смарт-контракта Ethereum**, и удаляет из файла hosts Windows строки, содержащие `m1xed[.]onl`, если на `127.0.0.1:443` ничего не слушает.[1] На **macOS или обычном Linux** загрузчик завершается без выполнения, **если только диск Windows `C:` не подключён** через WSL, Docker или виртуальную машину.[1]

## Расхождение рейтингов сканеров LeaderboardCoup

21 декабря 2026 года JFrog зафиксировала значки аудита на `skills.sh` по трём сканерам:[1]

| Группа (прочитано навыков) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| GitHub `-kit` (6 247) | Безопасно 6 066 / Подозр. 172 / Вредонос. 5 / Нет 4 | Безопасно 4 212 / Подозр. 461 / Вредонос. 628 / Нет 946 | Безопасно 3 383 / Подозр. 118 / Вредонос. 2 117 / Нет 629 |
| Хосты `surge.sh` (3 778) | Нет аудита | Нет аудита | Нет аудита |

У всех 3 778 навыков `surge.sh` не было значка аудита, а вредоносные оценки не удаляли навыки GitHub `-kit` из рейтингов.[1] 22 декабря 2026 года **Snyk** ответила, что её собственный API сканирования пометил **каждый найденный навык кампании (пока более 200) как критический**, и сообщила, что работает с Vercel/`skills.sh`, чтобы выяснить, почему на многих страницах кампании отображался рейтинг Snyk «Безопасно».[2] Snyk также предупредила, что значки реестра являются снимками на момент проверки, повторив свои более ранние выводы исследования ToxicSkills (76 вредоносных полезных нагрузок в 3 984 навыках).[2]

## Меры реагирования и устранение LeaderboardCoup

В обновлении JFrog от **22 декабря 2026 года** сообщается, что **навыки `surge.sh` были удалены из списков `skills.sh`** после реакции Vercel и бюллетеня по безопасности, **однако сами сайты `surge.sh` остались в сети**.[1] GitHub удалил репозитории `-kit` и аккаунты владельцев, поэтому некоторые записи остаются видимыми в списках Trending/Hot, но больше не могут быть установлены.[1]

Удаление записей из реестра не очищает локальные компьютеры.[1] Службам безопасности, которые ориентируются на такие структуры, как **NIST Cybersecurity Framework** и **OWASP Top 10**, рекомендуется проверить папки навыков `.agents`, `.claude` и `.cursor`, считать подозрительными встроенные в навыки `node_modules`, проверять журналы DNS и прокси на наличие `X-Oxc-Client` и необычного трафика к `rpc.mevblocker.io`, а на затронутых машинах Windows (или Linux с подключённым диском Windows) изолировать узел, сменить пароли, сессии, API-ключи и криптокошельки с чистого устройства и **переустановить Windows**.[1][2][7][8]

## Неподтверждённые данные по LeaderboardCoup

По состоянию на 22 декабря 2026 года в открытых публикациях остаются неподтверждёнными **атрибуция злоумышленников**, **подтверждённое число реальных жертв и финансовых потерь**, **оставшиеся 139 непроверенных репозиториев GitHub `-kit`**, удалённых до того, как JFrog смогла их проверить, **статус блокировки живых хостов `surge.sh`** и **окончательная первопричина расхождения рейтингов Snyk и `skills.sh`**.[1][2]

## Частые вопросы

### Что такое LeaderboardCoup?

LeaderboardCoup это кампания атаки на цепочку поставок с вредоносным ПО, о которой JFrog сообщила 21 декабря 2026 года. Она заполнила реестр навыков ИИ-агентов skills.sh примерно 10 000 вредоносных навыков, чтобы доставить инфостилер для Windows. [1][3]

### Под угрозой ли разработчики на macOS и Linux из-за LeaderboardCoup?

На macOS или обычном Linux без подключённого диска Windows загрузчик завершается без выполнения, однако JFrog всё равно рекомендует удалить навык. Под угрозой находятся установки Linux в WSL, Docker или виртуальной машине с подключённым диском Windows C:. [1]

### Что крадёт dxgibudget.exe?

Двухэтапный инфостилер для Windows крадёт пароли и cookie из браузеров, данные расширений криптокошельков и сессии Steam и Roblox, а данные об управляющем сервере читает из смарт-контракта Ethereum. [1]

### Почему некоторые вредоносные навыки получили рейтинг Snyk «Безопасно» на skills.sh?

22 декабря 2026 года Snyk сообщила, что её собственный API сканирования помечает все более 200 найденных навыков кампании как критические и что она работает с Vercel, чтобы выяснить, почему на страницах skills.sh отображались рейтинги «Безопасно». [2]

### Что делать, если навык кампании запускался в Windows?

Изолировать компьютер, проверить %LOCALAPPDATA% на наличие dxgibudget.exe и icmhost.exe, сменить пароли браузеров, сессии, API-токены и криптокошельки с чистого устройства, удалить навыки из папок .agents/.claude/.cursor и переустановить Windows. [1]

## Фразы для цитирования

- JFrog раскрыла LeaderboardCoup 21 декабря 2026 года, выявив 3 778 поддельных навыков на 33 сайтах surge.sh и 6 247 навыков в 488 репозиториях GitHub -kit. [1][2]
- Навыки surge.sh зафиксировали примерно 101 млн предположительно искусственных установок, а у одного навыка их было 216 379. [1]
- JavaScript-загрузчик, скрытый во встроенных node_modules, скачивает dxgibudget.exe, двухэтапный инфостилер для Windows, нацеленный на браузеры, криптокошельки, Steam и Roblox. [1][2]
- Полезная нагрузка безвредно завершается на macOS и обычном Linux, если только диск C: Windows не подключён через WSL, Docker или виртуальную машину. [1]
- У всех 3 778 навыков surge.sh на skills.sh не было результатов аудита. 22 декабря Snyk сообщила, что её API помечает более 200 найденных навыков как критические, и продолжает расследовать расхождение рейтингов «Безопасно». [1][2]
- По состоянию на 22 декабря 2026 года skills.sh удалил записи surge.sh, а GitHub удалил репозитории -kit, однако сами сайты surge.sh остались в сети. [1]

## Хронология

- 2026-12-21: JFrog Security Research публикует отчёт LeaderboardCoup, в котором описываются примерно 10 000 вредоносных навыков на skills.sh. [1][3]
- 2026-12-22: JFrog обновляет данные: записи surge.sh удалены из skills.sh, репозитории GitHub -kit удалены, сайты surge.sh остаются в сети. [1]
- 2026-12-22: Snyk сообщает, что её API помечает более 200 найденных навыков кампании как критические, и расследует расхождение рейтингов «Безопасно» на skills.sh. [2]

## Источники

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. опубликовано 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (проверено 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. опубликовано 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (проверено 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (проверено 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (проверено 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (проверено 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (проверено 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (проверено 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (проверено 2026-12-22; tier 1: government or public registry)

## Цитировать эту страницу

Mimirwiki. "LeaderboardCoup." Версия d50655f3, 2026-12-22. https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup)
