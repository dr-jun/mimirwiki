---
title: "Upstage Solar Mini 4.5"
subtitle: "Modelo de lenguaje MoE de Upstage con 34 mil millones de parámetros en total y 3 mil millones activos (disponibilidad general desde el 3 de diciembre de 2026)"
canonical_url: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
language: es
page_class: entity
revision_sha256: 66bfe49598273a1a72e83f2a2e2824c8405c5dd87ba1056fb39ee7462bac6cc9
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5.md
  txt: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5.txt
  json: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5.json
  jsonld: https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/upstage-solar-mini-4-5
  ko: https://mimirwiki.com/ko/wiki/upstage-solar-mini-4-5
  ja: https://mimirwiki.com/ja/wiki/upstage-solar-mini-4-5
  zh: https://mimirwiki.com/zh/wiki/upstage-solar-mini-4-5
  de: https://mimirwiki.com/de/wiki/upstage-solar-mini-4-5
  fr: https://mimirwiki.com/fr/wiki/upstage-solar-mini-4-5
  pt: https://mimirwiki.com/pt/wiki/upstage-solar-mini-4-5
  ru: https://mimirwiki.com/ru/wiki/upstage-solar-mini-4-5
  it: https://mimirwiki.com/it/wiki/upstage-solar-mini-4-5
  hi: https://mimirwiki.com/hi/wiki/upstage-solar-mini-4-5
  ar: https://mimirwiki.com/ar/wiki/upstage-solar-mini-4-5
---

> Canonical page: [https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5)

# Upstage Solar Mini 4.5

> Tras presentar la versión preliminar el 23 de noviembre de 2026 con 35 mil millones de parámetros totales y 3 mil millones activos, Upstage lanzó Solar Mini 4.5 con disponibilidad general el 3 de diciembre de 2026. Las especificaciones indican 34 mil millones de parámetros totales y 3 mil millones activos, una ventana de contexto de 512 mil tokens (524 mil en OpenRouter), una salida máxima de 128 mil tokens, una fecha de corte del conocimiento en agosto de 2026 y compatibilidad con inglés, coreano y japonés. Las solicitudes a solar-mini-4-5-preview y solar-mini-4 se dirigen automáticamente a solar-mini-4-5-261203. La versión fija solar-mini-4-260922 puede seguir utilizándose hasta el 30 de diciembre de 2026 (KST). El descuento de lanzamiento del 90 % se aplica hasta el 15 de diciembre de 2026 (UTC) y deja las tarifas en 0,01 USD por millón de tokens de entrada y 0,04 USD por millón de…

Upstage Solar Mini 4.5 (solar-mini-4-5-261203) es un modelo de lenguaje de mezcla de expertos (MoE) con 34 mil millones de parámetros en total y 3 mil millones activos, que Upstage lanzó con disponibilidad general el 3 de diciembre de 2026.

**También conocido como:** Solar Mini 4.5, solar-mini-4-5, solar-mini-4-5-261203, solar-mini-4-5-preview

## Datos clave

- **Desarrollador:** Upstage [1]
- **Inicio de la disponibilidad general:** 3 de diciembre de 2026 (versión preliminar del 23 de noviembre) [3]
- **Parámetros (disponibilidad general):** 34 mil millones en total y 3 mil millones activos (MoE) [2]
- **Contexto y salida:** 512 mil tokens de contexto (524 mil en OpenRouter) y 128 mil tokens de salida [2]
- **Tarifas promocionales:** 0,01 USD para entrada y 0,04 USD para salida (hasta el 15 de diciembre, UTC) [1]
- **Tarifas estándar:** 0,10 USD para entrada, 0,40 USD para salida y 0,01 USD para entrada en caché [2]

## Datos básicos

- **Desarrollador:** Upstage [1]
- **Lanzamiento de la versión preliminar:** 23 de noviembre de 2026 [3]
- **Inicio de la disponibilidad general:** 3 de diciembre de 2026 (solar-mini-4-5-261203) [3]
- **Parámetros:** 34 mil millones en total y 3 mil millones activos (la versión preliminar indicaba 35 mil millones en total) [2]
- **Ventana de contexto:** 512 mil tokens (524 mil en OpenRouter) [5]
- **Idiomas:** Inglés, coreano y japonés [2]
- **Fecha de corte del conocimiento:** Agosto de 2026 [2]

## De la versión preliminar a la disponibilidad general

Upstage presentó por primera vez Solar Mini 4.5 el 23 de noviembre de 2026 como `solar-mini-4-5-preview`. Los materiales de la versión preliminar lo describían como un modelo MoE con 35 mil millones de parámetros en total y 3 mil millones activos.[1][3] El 3 de diciembre de 2026, Upstage lanzó el modelo con disponibilidad general bajo el identificador de versión `solar-mini-4-5-261203` y el alias `solar-mini-4-5`.[2][3]

La documentación oficial del lanzamiento especifica 34 mil millones de parámetros en total, de los cuales 3 mil millones se activan por token, una ventana de contexto de 512 mil tokens (524 mil según OpenRouter), una salida máxima de 128 mil tokens, una fecha de corte del conocimiento en agosto de 2026 y compatibilidad con inglés, coreano y japonés.[2][5] Upstage afirma que el modelo cabe en una sola GPU NVIDIA A100 de 80 GB con precisión FP8.[1]

## Enrutamiento de la API, controles de razonamiento y retirada de versiones

Con el lanzamiento general, Upstage declaró obsoleto `solar-mini-4-5-preview` y configuró tanto este identificador como el alias anterior `solar-mini-4` para dirigir automáticamente las solicitudes a `solar-mini-4-5-261203`.[3] Los clientes que necesiten la versión anterior aún pueden llamar directamente al identificador fijo `solar-mini-4-260922` hasta su retirada definitiva el 30 de diciembre de 2026 (KST).[3] En las API de chat y razonamiento, Upstage restableció la compatibilidad con `reasoning_effort='minimal'` junto con la opción `'none'` para desactivar el razonamiento extendido, y documentó la compatibilidad con las llamadas estructuradas a herramientas.[4][6][7]

## Tarifas y promoción de lanzamiento

Las tarifas estándar de Solar Mini 4.5 son de 0,10 USD por millón de tokens de entrada, 0,40 USD por millón de tokens de salida y 0,01 USD por millón de tokens de entrada en caché.[2] Con motivo del lanzamiento general, Upstage y OpenRouter ofrecen un descuento promocional del 90 % hasta el 15 de diciembre de 2026 (UTC). Las tarifas se reducen a 0,01 USD por millón de tokens de entrada, 0,04 USD por millón de tokens de salida y 0,001 USD por millón de tokens de entrada en caché.[1][2][5]

## Resultados de evaluación anunciados y datos pendientes de publicación

En la entrada de blog del lanzamiento general, publicada el 3 de diciembre de 2026, Upstage comunicó una puntuación de 82,4 en Terminal-Bench 2.1 y señaló que la versión preliminar había ocupado el primer puesto entre los modelos con 100 mil millones de parámetros o menos en el Artificial Analysis Intelligence Index v5.0.1.[1] Upstage indicó que la publicación de las puntuaciones finales de la versión de disponibilidad general y de un desglose detallado de su arquitectura estaba prevista para el 8 de diciembre de 2026.[1] Al 7 de diciembre de 2026, ni las tablas finales de resultados de esa versión ni los detalles completos de la arquitectura se habían publicado o confirmado.

## Preguntas frecuentes

### ¿Por qué la documentación del lanzamiento general indica 34 mil millones de parámetros si la versión preliminar indicaba 35 mil millones?

Los materiales de la versión preliminar que Upstage presentó el 23 de noviembre indicaban 35 mil millones de parámetros en total y 3 mil millones activos. La documentación del lanzamiento general del 3 de diciembre especifica 34 mil millones de parámetros en total y 3 mil millones activos para solar-mini-4-5-261203. [1][2]

### ¿Qué ocurre con las llamadas a la API que ya usan solar-mini-4 o solar-mini-4-5-preview?

Ambos alias dirigen automáticamente las solicitudes a solar-mini-4-5-261203. Las aplicaciones que aún necesiten el modelo anterior deben llamar explícitamente a solar-mini-4-260922, que sigue disponible hasta el 30 de diciembre de 2026 (KST). [3]

### ¿Hasta cuándo se aplica el descuento de lanzamiento del 90 % de Solar Mini 4.5?

El descuento del 90 % se aplica en Upstage Console y OpenRouter hasta el 15 de diciembre de 2026 (UTC). Las tarifas promocionales son de 0,01 USD por millón de tokens de entrada, 0,04 USD por millón de tokens de salida y 0,001 USD por millón de tokens de entrada en caché. Después se aplican las tarifas estándar. [1][2][5]

### ¿Ya se publicaron los resultados finales de evaluación de la versión de disponibilidad general de Solar Mini 4.5?

En el lanzamiento, Upstage comunicó una puntuación de 82,4 en Terminal-Bench 2.1. La publicación de los resultados completos de la versión de disponibilidad general y de un desglose detallado de su arquitectura está prevista para el 8 de diciembre de 2026. [1]

## Frases citables

- Upstage lanzó Solar Mini 4.5 con disponibilidad general el 3 de diciembre de 2026 bajo el identificador solar-mini-4-5-261203, con 34 mil millones de parámetros en total y 3 mil millones activos. La cifra total se actualizó respecto de los 35 mil millones indicados para la versión preliminar. [1][2][3]
- Tanto solar-mini-4-5-preview como el alias solar-mini-4 dirigen automáticamente las solicitudes a solar-mini-4-5-261203. La versión fija solar-mini-4-260922 puede seguir utilizándose hasta el 30 de diciembre de 2026 (KST). [3]
- Upstage Console y OpenRouter ofrecen un descuento promocional del 90 % hasta el 15 de diciembre de 2026 (UTC), con tarifas de 0,01 USD por millón de tokens de entrada, 0,04 USD por millón de tokens de salida y 0,001 USD por millón de tokens de entrada en caché. [1][2][5]
- Al 7 de diciembre de 2026, seguían sin confirmarse los resultados finales de evaluación de la versión de disponibilidad general ni los detalles completos de su arquitectura, cuya publicación Upstage había previsto para el 8 de diciembre de 2026. [1]

## Cronología

- 2026-11-23: Upstage lanza solar-mini-4-5-preview, descrito entonces como un modelo MoE con 35 mil millones de parámetros en total y 3 mil millones activos. [1][3]
- 2026-12-03: Upstage lanza Solar Mini 4.5 con disponibilidad general (solar-mini-4-5-261203), con 34 mil millones de parámetros en total, 3 mil millones activos y una ventana de contexto de 512 mil tokens. Las solicitudes a los alias de la versión preliminar y de solar-mini-4 se dirigen automáticamente a la nueva versión y se aplica un descuento del 90 % hasta el 15 de diciembre (UTC). [1][2][3][5]
- 2026-12-30: Fecha prevista de retirada definitiva de la versión fija anterior solar-mini-4-260922 (KST). [3]

## Fuentes

1. Solar Mini 4.5 Official Release Blog. Upstage. publicado 2026-12-03. https://www.upstage.ai/blog/en/solar-mini-4-5 (consultado 2026-12-07; tier 3: official site)
2. Solar Mini 4.5 Model Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/models/solar-mini-4-5 (consultado 2026-12-07; tier 3: official site)
3. Upstage Console Changelog. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/resources/changelog (consultado 2026-12-07; tier 3: official site)
4. Upstage Chat Generation API Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/chat (consultado 2026-12-07; tier 3: official site)
5. Upstage: Solar Mini 4.5 on OpenRouter. OpenRouter. publicado 2026-12-03. https://openrouter.ai/upstage/solar-mini-4-5 (consultado 2026-12-07; tier 2: academic or news)
6. Upstage Reasoning Capabilities Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/reasoning (consultado 2026-12-07; tier 3: official site)
7. Upstage Tool Calling Documentation. Upstage Console Docs. publicado 2026-12-03. https://console.upstage.ai/docs/capabilities/generate/tool-calling (consultado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "Upstage Solar Mini 4.5." Versión 66bfe495, 2026-12-07. https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5
---

Canonical page: [https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5](https://mimirwiki.com/es/wiki/upstage-solar-mini-4-5)
