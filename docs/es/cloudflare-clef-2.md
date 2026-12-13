---
title: "Clef 2 (Cloudflare)"
subtitle: "Modelo de decisión multimodal de segunda generación con pesos abiertos de Cloudflare en Workers AI"
canonical_url: https://mimirwiki.com/es/wiki/cloudflare-clef-2
language: es
page_class: entity
revision_sha256: 9f90687f0eed858e2ec71c8a71c6bc8bcf394f0a0bc9731484e11e55bead7ad9
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/cloudflare-clef-2.md
  txt: https://mimirwiki.com/es/wiki/cloudflare-clef-2.txt
  json: https://mimirwiki.com/es/wiki/cloudflare-clef-2.json
  jsonld: https://mimirwiki.com/es/wiki/cloudflare-clef-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-clef-2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-clef-2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-clef-2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-clef-2
  de: https://mimirwiki.com/de/wiki/cloudflare-clef-2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-clef-2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-clef-2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-clef-2
  it: https://mimirwiki.com/it/wiki/cloudflare-clef-2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-clef-2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-clef-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/cloudflare-clef-2](https://mimirwiki.com/es/wiki/cloudflare-clef-2)

# Clef 2 (Cloudflare)

> Lanzado por Cloudflare el 11 de diciembre de 2026, Clef 2 se basa en una arquitectura troncal Qwen4 de mezcla de expertos (MoE) con pesos abiertos bajo la licencia Apache 2.0 en Hugging Face. Utiliza la misma API System One y la misma tarifa de 0,24 dólares por millón de tokens de entrada (sin cargo por tokens de salida) que el modelo Clef de primera generación, amplía la entrada multimodal de 4 a un máximo de 32 imágenes por solicitud dentro de una ventana de contexto de 65.536 tokens y está orientado a cargas de trabajo de clasificación, enrutamiento, llamada a herramientas y razonamiento estructurado.

Clef 2 (@cf/cloudflare/clef-2) es el modelo de decisión multimodal de segunda generación con pesos abiertos de Cloudflare, publicado el 11 de diciembre de 2026 en Workers AI para evaluar texto, JSON y hasta 32 imágenes por solicitud y devolver probabilidades tipadas entre opciones predefinidas en una sola pasada.

**También conocido como:** Clef 2, @cf/cloudflare/clef-2, Cloudflare Clef 2

## Datos clave

- **Desarrollador:** Cloudflare [1]
- **Fecha de lanzamiento:** 11 de diciembre de 2026 [1]
- **ID del modelo en Workers AI:** @cf/cloudflare/clef-2 [2]
- **Arquitectura y licencia:** Qwen4 MoE; pesos abiertos Apache 2.0 [1]
- **Tarifa en Workers AI:** 0,24 $ / 1M tokens de entrada (0 $ salida) (al 2026-12-13) [2]

## Datos básicos

- **Desarrollador:** Cloudflare [1]
- **ID del modelo:** @cf/cloudflare/clef-2 [2]
- **Arquitectura base:** Qwen4 de mezcla de expertos (MoE) [1]
- **Licencia:** Apache 2.0 [3]
- **Ventana de contexto:** 65.536 tokens [2]
- **Límite de imágenes:** Hasta 32 imágenes por solicitud [1]

## Arquitectura del modelo y lanzamiento

Cloudflare presentó Clef 2 (`@cf/cloudflare/clef-2`) el 11 de diciembre de 2026, tras el lanzamiento el 1 de octubre de 2026 de los modelos de decisión de primera generación Clef y Clef-flash.[1][4] A diferencia de los modelos de chat abiertos que generan texto libre, un modelo de decisión recibe un estado (texto, JSON o imágenes) junto con un esquema de preguntas tipadas y devuelve distribuciones de probabilidad sobre cada opción permitida en una sola pasada.[2][5]

Clef 2 adopta una arquitectura troncal Qwen4 de mezcla de expertos (`qwen4_moe`) y se publica con pesos abiertos en Hugging Face (`Cloudflare/clef-2`) bajo la licencia Apache 2.0, además de estar disponible de forma alojada en Cloudflare Workers AI (con retención cero de datos) y mediante enrutamiento de terceros en OpenRouter.[1][2][3][7]

## Entradas multimodales, límites de API y facturación

Clef 2 emplea la misma API de modelos de decisión System One que el modelo Clef de primera generación y admite una ventana de contexto de 65.536 tokens.[1][2][5] Su capacidad multimodal aumenta de 4 imágenes en el Clef original hasta 32 imágenes por solicitud al evaluar un conjunto compartido de fotografías, páginas de documentos o capturas de pantalla, aunque la nota de lanzamiento de Cloudflare recomienda un límite de 12 imágenes cuando se requieren respuestas independientes por cada imagen.[1][2] La API de modelos de decisión admite hasta 64 preguntas en una sola solicitud.[5]

En Workers AI, Clef 2 tiene un precio de 0,24 dólares por millón de tokens de entrada sin cargo por los tokens de salida.[1][2][6] Las imágenes se redimensionan a múltiplos de 32 píxeles (escaladas entre aproximadamente 65.000 píxeles y 1 megapíxel) y se facturan como parches de 32x32 píxeles más 3 tokens de límite, con un tope de 1.024 tokens por imagen.[2]

## Pruebas de referencia y afirmaciones de velocidad

En su registro de cambios de lanzamiento del 11 de diciembre de 2026, Cloudflare informó que Clef 2 responde habitualmente en unos 100 milisegundos y funciona hasta 2,7 veces más rápido que el Clef de primera generación en entradas largas.[1] En la lista de pruebas de referencia publicada por Cloudflare, Clef 2 registró mejoras frente a la primera generación en clasificación, razonamiento y llamada a herramientas, incluidos 99,4 en BFCL case exact, 96,7 de precisión en When2Call (frente a 72,5), 99,8 de precisión en PhishNChips (frente a 79,4), 91,0 de precisión en MMLU-Pro (frente a 66,0) y 94,9 de precisión en MuSR (frente a 83,8).[1]

Cloudflare también comparó Clef 2 frente a modelos de decisión competidores como Jev 1.14, Perplexity Decider v1.3, Liquid d1.3-ultra, Baseten Bison 1, OpenAI GPT-6 Luna (Decisions), Microsoft-Decision-1.1 y Google Gemini Decision 1 en evaluaciones seleccionadas.[1]

## Alcance de la verificación independiente

Todas las cifras de latencia (respuesta típica de ~100 ms y aceleración de hasta 2,7x en entradas largas) y las puntuaciones de referencia publicadas en el lanzamiento proceden del propio conjunto de evaluación de Cloudflare.[1] A fecha de 13 de diciembre de 2026, no se han confirmado pruebas independientes de terceros en cargas de trabajo de producción, distintos recuentos de imágenes y cargas de tráfico reales, y la precisión y latencia en entornos reales dependen del diseño de la tarea y del tamaño de la solicitud.[1][2]

## Preguntas frecuentes

### ¿Qué es Cloudflare Clef 2?

Clef 2 (@cf/cloudflare/clef-2) es el modelo de decisión multimodal de segunda generación con pesos abiertos de Cloudflare en Workers AI, que lee texto, JSON y hasta 32 imágenes y devuelve probabilidades por opción para preguntas tipadas en una sola pasada. [1][2]

### ¿Qué arquitectura y licencia utiliza Clef 2?

Clef 2 se construye sobre una arquitectura troncal Qwen4 de mezcla de expertos (MoE) y sus pesos están publicados en Hugging Face bajo la licencia Apache 2.0. [1][3]

### ¿Cuánto cuesta Clef 2 en Cloudflare Workers AI?

A fecha de 13 de diciembre de 2026, Workers AI cobra por Clef 2 un precio de 0,24 dólares por millón de tokens de entrada sin cargo por tokens de salida; las imágenes de entrada se convierten en tokens de entrada con un límite de 1.024 tokens por imagen. [2][6]

### ¿Cuántas imágenes puede procesar Clef 2 en una sola solicitud?

Clef 2 acepta hasta 32 imágenes por solicitud (frente a 4 en el Clef de primera generación), y la nota de lanzamiento de Cloudflare orienta a usar hasta 12 imágenes por solicitud cuando se requieren respuestas separadas por imagen. [1][2]

## Frases citables

- Cloudflare publicó Clef 2 (@cf/cloudflare/clef-2) el 11 de diciembre de 2026 en Workers AI con pesos abiertos bajo licencia Apache 2.0 en Hugging Face y basado en una arquitectura troncal Qwen4 de mezcla de expertos. [1][2][3]
- Clef 2 admite una ventana de contexto de 65.536 tokens y hasta 32 imágenes por solicitud (con 12 imágenes indicadas para respuestas separadas por imagen), mientras que la API de modelos de decisión gestiona hasta 64 preguntas por solicitud. [1][2][5]
- Workers AI factura Clef 2 a 0,24 dólares por millón de tokens de entrada sin cargo por tokens de salida, limitando cada imagen tokenizada a un máximo de 1.024 tokens de entrada. [1][2][6]
- Las pruebas de referencia de lanzamiento de Cloudflare señalan una latencia típica de unos 100 ms y amplias mejoras de precisión frente a Clef de primera generación en tareas como When2Call, PhishNChips, MMLU-Pro y MuSR. [1]

## Cronología

- 2026-10-01: Cloudflare presenta sus modelos de decisión de primera generación con pesos abiertos, Clef y Clef-flash, en Workers AI. [4]
- 2026-12-08: Cloudflare crea el repositorio del modelo de pesos abiertos Cloudflare/clef-2 en Hugging Face bajo la licencia Apache 2.0. [3]
- 2026-12-11: Cloudflare lanza Clef 2 (@cf/cloudflare/clef-2) en Workers AI con arquitectura base Qwen4 MoE, soporte para 32 imágenes y listado en OpenRouter. [1][2][7]

## Fuentes

1. Introducing Clef 2: our most accurate decision model, now on Workers AI. Cloudflare Developers Changelog. publicado 2026-12-11. https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai/ (consultado 2026-12-13; tier 3: official site)
2. Workers AI Model: @cf/cloudflare/clef-2. Cloudflare Developers Documentation. https://developers.cloudflare.com/ai/models/%40cf/cloudflare/clef-2/ (consultado 2026-12-13; tier 3: official site)
3. Cloudflare/clef-2 Model Card. Hugging Face (Cloudflare). publicado 2026-12-11. https://huggingface.co/Cloudflare/clef-2 (consultado 2026-12-13; tier 3: official site)
4. Introducing Clef: open-weight decision models on Workers AI. Cloudflare Blog. publicado 2026-10-01. https://blog.cloudflare.com/clef-decision-models/ (consultado 2026-12-13; tier 3: official site)
5. Decision models on Workers AI. Cloudflare Developers Documentation. publicado 2026-12-11. https://developers.cloudflare.com/workers-ai/concepts/decision-models/ (consultado 2026-12-13; tier 3: official site)
6. Workers AI Pricing. Cloudflare Developers Documentation. publicado 2026-12-11. https://developers.cloudflare.com/workers-ai/platform/pricing/ (consultado 2026-12-13; tier 3: official site)
7. Cloudflare: Clef 2 Model Listing. OpenRouter. publicado 2026-12-11. https://openrouter.ai/cloudflare/clef-2 (consultado 2026-12-13; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Clef 2 (Cloudflare)." Versión 9f90687f, 2026-12-13. https://mimirwiki.com/es/wiki/cloudflare-clef-2
---

Canonical page: [https://mimirwiki.com/es/wiki/cloudflare-clef-2](https://mimirwiki.com/es/wiki/cloudflare-clef-2)
