---
title: "MiniMax M4"
subtitle: "Modelo fundacional de mezcla de expertos y multimodalidad nativa lanzado por MiniMax en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/minimax-m4
language: es
page_class: entity
revision_sha256: ee6f2b76fb5c4918f315e4af4a915e10d3d231fa6ac24c29d412addc5c005a57
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/minimax-m4.md
  txt: https://mimirwiki.com/es/wiki/minimax-m4.txt
  json: https://mimirwiki.com/es/wiki/minimax-m4.json
  jsonld: https://mimirwiki.com/es/wiki/minimax-m4.jsonld
translations:
  en: https://mimirwiki.com/wiki/minimax-m4
  ko: https://mimirwiki.com/ko/wiki/minimax-m4
  ja: https://mimirwiki.com/ja/wiki/minimax-m4
  zh: https://mimirwiki.com/zh/wiki/minimax-m4
  de: https://mimirwiki.com/de/wiki/minimax-m4
  fr: https://mimirwiki.com/fr/wiki/minimax-m4
  pt: https://mimirwiki.com/pt/wiki/minimax-m4
  ru: https://mimirwiki.com/ru/wiki/minimax-m4
  it: https://mimirwiki.com/it/wiki/minimax-m4
  hi: https://mimirwiki.com/hi/wiki/minimax-m4
  ar: https://mimirwiki.com/ar/wiki/minimax-m4
---

> Canonical page: [https://mimirwiki.com/es/wiki/minimax-m4](https://mimirwiki.com/es/wiki/minimax-m4)

# MiniMax M4

> MiniMax M4 es el modelo insignia de MiniMax con multimodalidad nativa y arquitectura de mezcla de expertos (MoE), presentado el 3 de diciembre de 2026. Tiene 2,74 billones de parámetros en total, 66 mil millones activos por token y una ventana de contexto de un millón de tokens. Está diseñado para funcionar con distintos ecosistemas de chips y recursos de cómputo limitados. Al 6 de diciembre de 2026, está disponible a través de la API de MiniMax (0,80 USD por millón de tokens de entrada y 3,10 USD por millón de tokens de salida), M Plan y MiniMax Code. MiniMax anunció que publicaría los pesos abiertos más adelante.

MiniMax M4 (identificador del modelo: MiniMax-M4) es un modelo de inteligencia artificial de mezcla de expertos (MoE, por sus siglas en inglés) con multimodalidad nativa, desarrollado por MiniMax, empresa con sede en Shanghái. Tiene 2,74 billones de parámetros en total, 66 mil millones de parámetros activos por token y una ventana de contexto de un millón de tokens.

**También conocido como:** MiniMax-M4

## Datos clave

- **Desarrollador:** MiniMax (Shanghái, China) [7]
- **Fecha de lanzamiento:** 2026-12-03 (API y plataforma) [3]
- **Número de parámetros:** 2,74 billones en total y 66 mil millones activos por token (MoE) [1]
- **Ventana de contexto:** 1 000 000 de tokens [5]
- **Precios de la API:** 0,80 USD por millón de tokens de entrada y 3,10 USD por millón de tokens de salida (al 2026-12-03) [4]

## Datos básicos

- **Desarrollador:** MiniMax [1]
- **Identificador del modelo:** MiniMax-M4 [5]
- **Arquitectura:** Mezcla de expertos (MoE) con multimodalidad nativa [1]
- **Parámetros totales:** 2,74 billones [1]
- **Parámetros activos:** 66 mil millones por token [1]
- **Ventana de contexto:** 1 000 000 de tokens [5]
- **Compatibilidad de la API:** Compatible con las API de Anthropic y OpenAI [5]
- **Estado de los pesos:** Publicación de los pesos abiertos anunciada y pendiente (al 2026-12-06) [5]

## Arquitectura de MiniMax M4 y diseño con recursos de cómputo limitados

MiniMax M4 es un modelo de mezcla de expertos (MoE) con multimodalidad nativa que cuenta con 2,74 billones de parámetros en total y activa 66 mil millones por token. Esto le permite mantener una gran capacidad sin incurrir en el coste de la inferencia densa para cada token.[1][5][7] Admite una ventana de contexto de 1 000 000 de tokens y permite ajustar la profundidad del razonamiento mediante el parámetro `effort`.[5]

En su publicación de investigación del 4 de diciembre de 2026, MiniMax indicó que desarrolló M4 mediante el diseño conjunto de hardware y software para distintas familias de chips. Introdujo componentes de arquitectura como MSA2 y MFlashKV para reducir la dependencia de la capacidad de la memoria de alto ancho de banda (HBM) y equilibrar la eficiencia del entrenamiento y de la inferencia, dado que el aprendizaje por refuerzo y la evaluación representaron entre el 30 % y el 40 % del cómputo total de I+D.[1]

## Acceso a la API de MiniMax M4, precios y estado de los pesos

MiniMax lanzó MiniMax M4 el 3 de diciembre de 2026 a través de la API de MiniMax, las suscripciones a M Plan y MiniMax Code. La API ofrece un punto de acceso compatible con Anthropic (`https://api.minimax.io/anthropic`) y otro compatible con OpenAI (`https://api.minimax.io/v1`).[3][5]

Según la documentación de precios de MiniMax del 3 de diciembre de 2026, MiniMax-M4 cuesta 0,80 USD por millón de tokens de entrada, 3,10 USD por millón de tokens de salida y 0,05 USD por millón de tokens leídos de la caché de instrucciones, frente a los 0,15 USD por millón de tokens de entrada y los 0,60 USD por millón de tokens de salida de MiniMax-M3.1-Flash.[4] MiniMax describe M4 como su modelo insignia de pesos abiertos y mantiene un repositorio público en GitHub con el informe técnico. La documentación oficial indica que la publicación de los pesos descargables del modelo sigue pendiente.[2][5][6]

## Evaluaciones publicadas por el desarrollador y ámbitos de aplicación

MiniMax afirma que M4 está orientado a flujos de trabajo de varios pasos que utilizan herramientas en ámbitos como la programación, la automejora recursiva (RSI), el diseño de chips y circuitos analógicos, las finanzas y los negocios, el uso de ordenadores, el modelado 3D, los videojuegos y la producción de vídeo.[1][5][7] VentureBeat señaló que, de las 30 evaluaciones incluidas en el informe técnico de 78 páginas de MiniMax, la empresa declaró haber obtenido los mejores resultados entre los modelos de pesos abiertos en 27 pruebas de referencia, con puntuaciones de 33,0 en FrontierCode-AA 2.0, 44,0 en SWE-Marathon v1.2 y 80,0 en OSWorld v2.1.[7] Estas cifras proceden de evaluaciones publicadas por el desarrollador y están pendientes de reproducción independiente por terceros.[1][7]

## Detalles del lanzamiento pendientes de confirmación al 6 de diciembre de 2026

Al 6 de diciembre de 2026, siguen pendientes de confirmación la fecha exacta de publicación de los pesos descargables de MiniMax M4, las condiciones definitivas de la licencia de pesos abiertos y la reproducción independiente por terceros de los resultados de las pruebas de referencia.[2][5][7]

## Preguntas frecuentes

### ¿Por qué difieren las cifras de parámetros totales y activos de MiniMax M4?

MiniMax M4 utiliza una arquitectura de mezcla de expertos (MoE) con 2,74 billones de parámetros en total y activa solo 66 mil millones por token para equilibrar la capacidad del modelo y la eficiencia de la inferencia. [1][7]

### ¿Cómo pueden acceder a MiniMax M4 los desarrolladores?

Al 6 de diciembre de 2026, MiniMax M4 está disponible a través de la API de pago de MiniMax, con puntos de acceso compatibles con Anthropic y OpenAI, así como a través de M Plan y MiniMax Code. La publicación de los pesos abiertos descargables sigue pendiente. [5][7]

### ¿Cuánto cuesta usar MiniMax-M4 a través de la API?

Al 3 de diciembre de 2026, la API de MiniMax fija para MiniMax-M4 un precio de 0,80 USD por millón de tokens de entrada, 3,10 USD por millón de tokens de salida y 0,05 USD por millón de tokens leídos de la caché de instrucciones. [4]

### ¿Se han verificado de forma independiente las puntuaciones de MiniMax M4 en las pruebas de referencia?

No. Las puntuaciones de las 30 evaluaciones proceden del informe técnico y de la publicación en el blog de MiniMax. Al 6 de diciembre de 2026, sigue pendiente de confirmación la reproducción independiente de los resultados por terceros. [1][7]

## Frases citables

- MiniMax M4 es un modelo de mezcla de expertos con multimodalidad nativa, 2,74 billones de parámetros en total, 66 mil millones de parámetros activos por token y una ventana de contexto de un millón de tokens. [1][5]
- MiniMax lanzó MiniMax M4 el 3 de diciembre de 2026 a través de la API de MiniMax, M Plan y MiniMax Code, y anunció que publicaría los pesos descargables más adelante. [3][5]
- Al 3 de diciembre de 2026, el precio de MiniMax-M4 en la API es de 0,80 USD por millón de tokens de entrada, 3,10 USD por millón de tokens de salida y 0,05 USD por millón de tokens leídos de la caché. [4]
- MiniMax afirmó que el aprendizaje por refuerzo y la evaluación representaron entre el 30 % y el 40 % del cómputo total de I+D durante el desarrollo de M4. [1]
- El informe técnico de MiniMax evalúa M4 en 30 pruebas de referencia e incluye puntuaciones de 80,0 en OSWorld v2.1 y 44,0 en SWE-Marathon v1.2, publicadas por el desarrollador. [7]

## Cronología

- 2026-06-01: MiniMax lanza MiniMax M3 para el razonamiento de agentes, la programación y los flujos de trabajo con contextos largos. [3]
- 2026-10-19: MiniMax lanza MiniMax M3.1 Flash como modelo multimodal de pesos abiertos para programación. [3]
- 2026-12-03: MiniMax lanza MiniMax M4 en su plataforma de API, M Plan y MiniMax Code, con precios de 0,80 USD por millón de tokens de entrada y 3,10 USD por millón de tokens de salida. [3][4][5]
- 2026-12-04: MiniMax Research publica en su blog un artículo técnico sobre MiniMax M4 que detalla el diseño conjunto de hardware y software para distintas familias de chips. [1]

## Fuentes

1. MiniMax M4: The Intelligence Frontier Under Compute Constraints. MiniMax Research. publicado 2026-12-04. https://www.minimax.io/blog/m4 (consultado 2026-12-06; tier 3: official site)
2. MiniMax-AI/MiniMax-M4 Official Repository. MiniMax (GitHub). https://github.com/MiniMax-AI/MiniMax-M4 (consultado 2026-12-06; tier 3: official site)
3. Models Release Notes - MiniMax API Docs. MiniMax. publicado 2026-12-03. https://platform.minimax.io/docs/release-notes/models (consultado 2026-12-06; tier 3: official site)
4. Pricing Overview - MiniMax API Docs. MiniMax. publicado 2026-12-03. https://platform.minimax.io/docs/pricing/overview (consultado 2026-12-06; tier 3: official site)
5. Model Invocation - MiniMax API Docs. MiniMax. publicado 2026-12-03. https://platform.minimax.io/docs/guides/text-generation (consultado 2026-12-06; tier 3: official site)
6. MiniMax M4 Technical Report (PDF). MiniMax Research. https://github.com/MiniMax-AI/MiniMax-M4/raw/refs/heads/main/docs/MiniMax_M4_Technical_Report.pdf (consultado 2026-12-06; tier 3: official site)
7. MiniMax M4 is here: a new frontier model optimized for non-Nvidia chips with open weights to come. VentureBeat. publicado 2026-12-03. https://venturebeat.com/ai/minimax-m4-is-here-a-new-frontier-model-optimized-for-non-nvidia-chips-with-open-weights-to-come (consultado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "MiniMax M4." Versión ee6f2b76, 2026-12-06. https://mimirwiki.com/es/wiki/minimax-m4
---

Canonical page: [https://mimirwiki.com/es/wiki/minimax-m4](https://mimirwiki.com/es/wiki/minimax-m4)
