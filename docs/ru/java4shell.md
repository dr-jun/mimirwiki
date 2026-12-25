---
title: "Java4Shell (CVE-2026-114938)"
subtitle: "Критическое переполнение буфера в куче при декодировании Base64 с помощью интринсика C2 JIT в OpenJDK HotSpot на x86-64 с AVX-512 VBMI"
canonical_url: https://mimirwiki.com/ru/wiki/java4shell
language: ru
page_class: concept
revision_sha256: f83f4bd1ad44fce6e2e3afa3b44572a2396b2beeed11d6cb43a39a28783ec61b
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/ru/wiki/java4shell.md
  txt: https://mimirwiki.com/ru/wiki/java4shell.txt
  json: https://mimirwiki.com/ru/wiki/java4shell.json
  jsonld: https://mimirwiki.com/ru/wiki/java4shell.jsonld
translations:
  en: https://mimirwiki.com/wiki/java4shell
  ko: https://mimirwiki.com/ko/wiki/java4shell
  ja: https://mimirwiki.com/ja/wiki/java4shell
  zh: https://mimirwiki.com/zh/wiki/java4shell
  es: https://mimirwiki.com/es/wiki/java4shell
  de: https://mimirwiki.com/de/wiki/java4shell
  fr: https://mimirwiki.com/fr/wiki/java4shell
  pt: https://mimirwiki.com/pt/wiki/java4shell
  it: https://mimirwiki.com/it/wiki/java4shell
  hi: https://mimirwiki.com/hi/wiki/java4shell
  ar: https://mimirwiki.com/ar/wiki/java4shell
---

> Canonical page: [https://mimirwiki.com/ru/wiki/java4shell](https://mimirwiki.com/ru/wiki/java4shell)

# Java4Shell (CVE-2026-114938)

> Об уязвимости сообщили Oracle Куанг Луонг (Quang Luong) из Calif.io и Альберт Ян (Albert Yang). Луонг исследовал её с помощью ИИ. Уязвимость получила 9,2 балла по CVSS v4.0 (критическая) и 8,1 по CVSS v3.1 (высокая). Ошибка расчёта длины при декодировании Base64 приводит к записи за пределами буфера. Затронуты OpenJDK и Oracle Java SE 17 начиная с 17.0.6, а также ветки 21, 25 и 27 и Oracle GraalVM 8u511b33-perf на процессорах Intel Ice Lake, AMD Zen 4 и более новых. Исправление вошло в OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 и 27.0.1.0.3.

Java4Shell (отслеживаемая как CVE-2026-114938) - это критическая уязвимость переполнения буфера в куче во встроенной функции (intrinsic) Just-In-Time (JIT) компилятора C2 виртуальной машины OpenJDK HotSpot для java.util.Base64.Decoder на процессорах архитектуры x86-64 с поддержкой набора инструкций AVX-512 VBMI. Раскрытая 17 ноября 2026 года через внеплановое уведомление об уязвимости OpenJDK Vulnerability Advisory и критическое обновление безопасности Oracle Critical Security Patch Update, эта уязвимость позволяет неаутентифицированным удаленным злоумышленникам повреждать соседние объекты в куче Java - что приводит к отказу в обслуживании (DoS), обходу аутентификации или удаленному выполнению кода (RCE) до аутентификации - путем отправки специально сформированной полезной нагрузки Base64, содержащей неверно расположенный символ заполнения ('=').

**Также известно как:** CVE-2026-114938, Java4Shell, Переполнение буфера в куче при декодировании Base64 с AVX-512 в OpenJDK, RHSB-2026-018

## Ключевые факты

- **Идентификатор CVE и оценки:** CVE-2026-114938 (CVSS v4.0: 9,2, критическая / CVSS v3.1: 8,1, высокая) (на 2026-11-17) [3]
- **Затронутый компонент:** Интринсик Base64.Decoder в JIT-компиляторе C2 виртуальной машины OpenJDK HotSpot на x86-64 с AVX-512 VBMI [1]
- **Аппаратные условия:** Процессоры x86-64 с AVX-512 VBMI (Intel Ice Lake, AMD Zen 4 и более новые). ARM64 не затронута. [4]
- **Выпуски OpenJDK с исправлением:** 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 и 27.0.1.0.3 (выпущены 17 ноября 2026 года) (на 2026-11-17) [1]

## Основные сведения

- **Идентификатор CVE:** CVE-2026-114938 [3]
- **Распространённое название:** Java4Shell [4]
- **Дата раскрытия:** 17 ноября 2026 года [1]
- **Кто обнаружил:** Куанг Луонг (Quang Luong, Calif.io) и Альберт Ян (Albert Yang), по данным Oracle [2]
- **Степень опасности по CVSS:** CVSS v4.0: 9,2 (критическая) / CVSS v3.1: 8,1 (высокая) [3]
- **Тип уязвимости:** CWE-122 (переполнение буфера в куче) / целочисленное переполнение при вычислении маски записи SIMD [3]
- **Затронутые выпуски Java:** OpenJDK и Oracle JDK 17 (начиная с 17.0.6), 21, 25 и 27, а также Oracle JDK 8u511b33-perf [2]
- **Обходное решение с помощью параметров JVM:** -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics (или -XX:UseAVX=2) [5]

## Обзор и обнаружение с помощью метода «centaur hacking»

**Java4Shell** (`CVE-2026-114938`) представляет собой критическое нарушение безопасности памяти в процедуре аппаратно ускоренного декодирования Base64 в виртуальной машине Java [1][3][4]. Java обеспечивает безопасность памяти и автоматически освобождает её с помощью сборщика мусора. Разработчики приложений часто передают полученные извне значения заголовков HTTP, например `Authorization: Basic` или JWT-токены `Bearer`, а также файлы cookie, утверждения SAML и поля JSON напрямую в `java.util.Base64.getDecoder().decode()` до аутентификации или проверки по схеме [4][5]. Когда JIT-компилятор HotSpot C2 компилирует часто вызываемый метод Java, JVM заменяет байткод реализации `Base64.Decoder.decodeBlock` написанным вручную ассемблерным интринсиком, адаптированным к архитектуре процессора [1][4].

В бюллетене Critical Security Patch Update (CSPU) за ноябрь 2026 года Oracle указала **Куанга Луонга (Quang Luong) из Calif.io** и **Альберта Яна (Albert Yang)** как авторов сообщения о `CVE-2026-114938`. Публичное раскрытие состоялось **17 ноября 2026 года** по согласованию с Oracle и группой OpenJDK по работе с уязвимостями [1][2][4][7]. В технической публикации Calif.io Луонг описал метод **«centaur hacking»**, при котором исследователь выдвигает гипотезы на основе обратного проектирования, а агенты на базе больших языковых моделей помогают проверять сложные генераторы ассемблерных SIMD-подпрограмм для x86-64 в файле `stubGenerator_x86_64.cpp` проекта OpenJDK [4].

## Технический механизм: ошибка расчёта маски AVX-512 VBMI

Причина `CVE-2026-114938` находится в оптимизированной ветви интринсика декодирования Base64 (`decodeBlock`) в JIT-компиляторе C2 OpenJDK. Эта ветвь использует **AVX-512 VBMI** (Vector Byte Manipulation Instructions, векторные инструкции для работы с байтами) на x86-64 [1][4]. В стандартном Base64 каждые четыре байта ASCII декодируются в три байта, поэтому 64-байтовый регистр AVX-512 (`ZMM`) вмещает входные данные, из которых можно получить до 48 выходных байтов [4]. При встрече с символом вне алфавита Base64 или символом заполнения `=` (`0x3d`) внутри блока SIMD декодер должен завершить векторный цикл и передать обработку оставшихся байтов скалярному циклу Java [4].

Ошибка при вычислении оставшейся длины `output_len` с использованием знаковых и беззнаковых значений приводит к формированию неверной маски для заключительной операции записи SIMD [4]. В результате инструкция `evmovdqub` (`VMOVDQU8`) может записать данные за пределами массива `byte[]` [4].

Calif.io показала, что условия проявления ошибки зависят от порога срабатывания интринсика в конкретном выпуске JDK [4]: - **OpenJDK 21, 25 и 27**: выход за границы массива может повредить заголовок и поля соседнего объекта в куче Java [4]. - **OpenJDK 17 (с 17.0.6 по 17.0.21)**: перед входом в цикл AVX-512 проверяется более высокий порог минимального размера буфера [4].

## Затронутые версии Java, архитектуры процессоров и последствия для корпоративных систем

Для эксплуатации `CVE-2026-114938` одновременно необходимы уязвимая сборка JVM и процессор x86-64 с поддержкой **AVX-512 VBMI** [1][2][4]:

| Категория | Уязвимые конфигурации | Незатронутые конфигурации |
| --- | --- | --- |
| **Версии Java и OpenJDK** | OpenJDK и Oracle Java SE **17.0.6–17.0.21**, **21.0.0–21.0.13**, **25.0.0–25.0.5**, **27.0.0–27.0.1**, а также Oracle GraalVM / JDK **8u511b33-perf** [1][2] | Стандартные сборки OpenJDK 8 и 11, в которых отсутствует интринсик Base64 с AVX-512 VBMI, и OpenJDK 17.0.1–17.0.5 [1][4][5] |
| **Архитектуры процессоров** | **x86-64 с AVX-512 VBMI**: Intel Ice Lake, Tiger Lake, Sapphire Rapids, Emerald Rapids и Granite Rapids, а также AMD Zen 4 (EPYC Genoa и Bergamo) и Zen 5 (EPYC Turin) [4][5] | **ARM64 / AArch64** (AWS Graviton, Apple Silicon, Ampere) и более старые процессоры x86-64 без AVX-512 VBMI, например Intel Skylake-SP и AMD Zen 2 и Zen 3 [4][5] |

Запись за границами буфера может повредить соседний объект в локальном буфере выделения памяти потока (Thread-Local Allocation Buffer, TLAB). Возможные последствия включают повреждение токенов безопасности и произвольное чтение или запись памяти внутри процесса JVM [4]. Calif.io и поставщики корпоративного ПО продемонстрировали или подтвердили возможность воздействия до аутентификации в ряде распространённых приложений и систем на Java, включая **Keycloak**, **Atlassian Jira и Confluence**, **JFrog Artifactory**, **Jenkins** и **PingFederate** [4][7].

## Выпуски с исправлениями, параметры JVM и рекомендации CISA

17 ноября 2026 года проект OpenJDK, Oracle, Red Hat (`RHSB-2026-018`), Amazon Corretto, Eclipse Temurin и Azul выпустили внеплановые сборки. В них ошибочный механизм формирования маски AVX-512 VBMI был отключён или дополнен проверкой границ [1][2][5]: - **OpenJDK 17.0.21.0.3** - **OpenJDK 21.0.13.0.3** - **OpenJDK 25.0.5.0.3** - **OpenJDK 27.0.1.0.3**

**Обходные решения с помощью параметров JVM.** Если JDK в рабочей системе нельзя обновить сразу, администратор может отключить интринсик Base64 компилятора C2 или ограничить уровень AVX. Для этого нужно добавить один из следующих вариантов в `JAVA_OPTS` и перезапустить JVM [4][5]: ```text -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics ``` Чтобы ограничить уровень AVX значением ниже AVX-512, используется параметр: ```text -XX:UseAVX=2 ```

**Предупреждение CISA и меры защиты на границе приложения.** 17 ноября 2026 года Агентство США по кибербезопасности и защите инфраструктуры (CISA) при участии Канадского центра кибербезопасности выпустило предупреждение. В нём организациям рекомендовали провести инвентаризацию JDK и сред выполнения Java, включая поставляемые со сторонними приложениями, контейнерными образами и специализированными устройствами, и в первую очередь обновить системы, доступные из интернета [6]. Если немедленное обновление невозможно, CISA рекомендует временно ограничивать и проверять входные данные Base64 на границе приложения, устанавливать предельный размер входных данных, сокращать объём доступа без аутентификации и отслеживать неучтённые среды выполнения, неожиданные сбои JVM и подозрительные процессы Java [6].

## Частые вопросы

### Что такое Java4Shell (CVE-2026-114938)?

Java4Shell (CVE-2026-114938) представляет собой критическую уязвимость типа переполнения буфера в куче (CVSS v4.0: 9,2 / CVSS v3.1: 8,1). Она затрагивает интринсик java.util.Base64.Decoder в JIT-компиляторе C2 OpenJDK HotSpot на x86-64 с AVX-512 VBMI. Уязвимость была раскрыта 17 ноября 2026 года. С помощью некорректных строк Base64 удалённый атакующий может повредить соседние объекты в куче Java. [1][3][4]

### Какие версии Java и процессоры уязвимы для CVE-2026-114938?

Уязвимость затрагивает OpenJDK и Oracle Java SE 17 (с 17.0.6 по 17.0.21), 21 (по 21.0.13), 25 (по 25.0.5) и 27 (по 27.0.1), а также Oracle JDK 8u511b33-perf при работе на процессорах x86-64 с AVX-512 VBMI, таких как Intel Ice Lake, AMD Zen 4 и более новые. Серверы ARM64 и стандартные сборки OpenJDK 8 и 11 не затронуты. [1][2][4][5]

### Почему некорректные данные Base64 могут вызвать переполнение буфера в куче Java?

В интринсике Base64 decodeBlock для AVX-512 VBMI ошибка вычисления оставшейся длины приводит к неверной маске записи SIMD. В результате запись может выйти за границы массива и повредить соседний объект в куче Java. [4]

### В каких версиях OpenJDK исправлена Java4Shell?

Уязвимость исправлена во внеплановых выпусках OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 и 27.0.1.0.3 от 17 ноября 2026 года, а также в соответствующем обновлении Oracle Critical Security Patch Update за ноябрь 2026 года и сборках OpenJDK от Red Hat. [1][2][5]

### Как снизить риск CVE-2026-114938 с помощью параметров JVM без обновления Java?

Чтобы отключить уязвимый ассемблерный интринсик, добавьте к параметрам запуска JVM `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics`. Параметр `-XX:UseAVX=2` исключает использование AVX-512. После изменения параметров перезапустите процесс Java. [4][5]

## Фразы для цитирования

- Сведения о CVE-2026-114938 (Java4Shell) были опубликованы 17 ноября 2026 года. Уязвимость получила 9,2 балла по CVSS v4.0 (критическая) и 8,1 по CVSS v3.1 (высокая). [1][2][3]
- Причина CVE-2026-114938 заключается в целочисленной ошибке при расчёте маски записи AVX-512 VBMI для инструкции evmovdqub в интринсике Base64.Decoder компилятора C2 JIT OpenJDK. Из-за этой ошибки запись выходит за пределы буфера в куче. [4]
- В бюллетене Oracle Critical Security Patch Update за ноябрь 2026 года авторами сообщения о CVE-2026-114938 названы Куанг Луонг из Calif.io и Альберт Ян. Уязвимость затрагивает OpenJDK 17 начиная с 17.0.6 и ветки 21, 25 и 27 на процессорах x86-64 с AVX-512 VBMI. ARM64 и стандартные сборки OpenJDK 8 и 11 не затронуты. [1][2][4][5][7]
- CVE-2026-114938 исправлена во внеплановых выпусках OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 и 27.0.1.0.3. В качестве временной меры можно использовать параметры -XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics. [1][5]

## Хронология

- 2023-01: В OpenJDK 17.0.6 из более новой ветки перенесён интринсик декодирования Base64 с AVX-512 VBMI для JIT-компилятора C2, содержащий ещё не обнаруженную ошибку вычисления маски. [1][4]
- 2026-11-17: OpenJDK публикует бюллетень безопасности от 17 ноября 2026 года, Oracle выпускает внеплановое обновление Critical Security Patch Update, а CISA призывает немедленно установить исправления для CVE-2026-114938. Выходят OpenJDK 17.0.21.0.3, 21.0.13.0.3, 25.0.5.0.3 и 27.0.1.0.3. [1][2][6]
- 2026-11-18: Куанг Луонг из Calif.io публикует технический разбор причины уязвимости под названием «Java4Shell», а Red Hat выпускает бюллетень безопасности RHSB-2026-018. [4][5]

## Источники

1. OpenJDK Vulnerability Advisory: 2026/11/17 (CVE-2026-114938 in Hotspot Base64 Intrinsic). OpenJDK Vulnerability Group. опубликовано 2026-11-17. https://openjdk.org/groups/vulnerability/advisories/2026-11-17 (проверено 2026-11-23; tier 3: official site)
2. Oracle Critical Security Patch Update Advisory - November 2026. Oracle Corporation. опубликовано 2026-11-17. https://www.oracle.com/security-alerts/cspunov2026.html (проверено 2026-11-23; tier 3: official site)
3. NVD Detail for CVE-2026-114938: OpenJDK HotSpot VM AVX-512 Base64 Decoder Heap-Based Buffer Overflow. National Vulnerability Database (NIST). опубликовано 2026-11-17. https://nvd.nist.gov/vuln/detail/CVE-2026-114938 (проверено 2026-11-23; tier 1: government or public registry)
4. Java4Shell: Write once, RCE everywhere. Calif.io (Quang Luong). опубликовано 2026-11-18. https://calif.io/java4shell (проверено 2026-11-23; tier 3: official site)
5. Red Hat Security Bulletin RHSB-2026-018: OpenJDK AVX-512 Base64 Heap Overflow (CVE-2026-114938). Red Hat, Inc.. опубликовано 2026-11-18. https://access.redhat.com/security/vulnerabilities/RHSB-2026-018 (проверено 2026-11-23; tier 3: official site)
6. Critical Java Vulnerability Requires Immediate Patching | CISA. Cybersecurity and Infrastructure Security Agency (CISA). опубликовано 2026-11-17. https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching (проверено 2026-11-24; tier 1: government or public registry)
7. Java4Shell (CVE-2026-114938): OpenJDK RCE Vulnerability FAQ. Tenable Research. опубликовано 2026-11-17. https://www.tenable.com/blog/java4shell-cve-2026-114938-frequently-asked-questions-about-openjdk-rce-vulnerability (проверено 2026-11-23; tier 3: official site)

## Цитировать эту страницу

Mimirwiki. "Java4Shell (CVE-2026-114938)." Версия f83f4bd1, 2026-11-24. https://mimirwiki.com/ru/wiki/java4shell
---

Canonical page: [https://mimirwiki.com/ru/wiki/java4shell](https://mimirwiki.com/ru/wiki/java4shell)
