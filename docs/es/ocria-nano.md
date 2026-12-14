---
title: "OCRia-nano"
subtitle: "Familia de modelos de pesos abiertos optimizados para CPU de OCR y análisis de diseño de documentos desarrollada por LlamaIndex para LiteParse"
canonical_url: https://mimirwiki.com/es/wiki/ocria-nano
language: es
page_class: entity
revision_sha256: 09a6b716051f918b23d74c26f30dae3e85fcfa26663dc9f458e5ccc0e91cdc4d
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/ocria-nano.md
  txt: https://mimirwiki.com/es/wiki/ocria-nano.txt
  json: https://mimirwiki.com/es/wiki/ocria-nano.json
  jsonld: https://mimirwiki.com/es/wiki/ocria-nano.jsonld
translations:
  en: https://mimirwiki.com/wiki/ocria-nano
  ko: https://mimirwiki.com/ko/wiki/ocria-nano
  ja: https://mimirwiki.com/ja/wiki/ocria-nano
  zh: https://mimirwiki.com/zh/wiki/ocria-nano
  de: https://mimirwiki.com/de/wiki/ocria-nano
  fr: https://mimirwiki.com/fr/wiki/ocria-nano
  pt: https://mimirwiki.com/pt/wiki/ocria-nano
  ru: https://mimirwiki.com/ru/wiki/ocria-nano
  it: https://mimirwiki.com/it/wiki/ocria-nano
  hi: https://mimirwiki.com/hi/wiki/ocria-nano
  ar: https://mimirwiki.com/ar/wiki/ocria-nano
---

> Canonical page: [https://mimirwiki.com/es/wiki/ocria-nano](https://mimirwiki.com/es/wiki/ocria-nano)

# OCRia-nano

> Tras el artículo de OCRia-nano-1 de 8,1 millones de parámetros publicado el 23 de noviembre de 2026, LlamaIndex lanzó OCRia-nano-1.5 el 10 de diciembre de 2026. El flujo de trabajo de la versión 1.5 suma 32 millones de parámetros con modelos reconstruidos de detección de texto, reconocimiento y diseño, logrando 26 páginas por segundo en la prueba de referencia de CPU de 16 núcleos de LlamaIndex, con pesos abiertos distribuidos en Hugging Face bajo una licencia OpenRAIL modificada.

OCRia-nano es una familia de modelos de reconocimiento y análisis de documentos basada en CPU desarrollada por LlamaIndex para su analizador local de código abierto LiteParse, que extrae texto, tablas y orden de lectura de documentos escaneados y nativos sin requerir GPU de servidor.

**También conocido como:** OCRia-nano-1.5, OCRia-nano-1

## Datos clave

- **Desarrollador:** LlamaIndex [1]
- **Última versión:** OCRia-nano-1.5 (10 de diciembre de 2026) [1]
- **Tamaño del pipeline (1.5):** 32 millones de parámetros (frente a 8,1M en v1) [1]
- **Velocidad CPU reportada:** 26 páginas/seg en CPU de 16 núcleos (prueba del desarrollador) [1]
- **Licencia:** Licencia OpenRAIL modificada [4]

## Datos básicos

- **Familia de modelos:** OCRia-nano [3]
- **Desarrollador:** LlamaIndex [1]
- **Entorno de ejecución:** CPU local (LiteParse) [5]
- **Fecha de lanzamiento v1.5:** 10 de diciembre de 2026 [1]
- **Parámetros v1.5:** 32 millones en total [1]
- **Licencia de pesos:** OpenRAIL modificada [4]

## Propósito y función dentro de LiteParse

OCRia-nano es la familia de modelos ligeros de análisis de documentos orientada a CPU de LlamaIndex, diseñada para ejecutarse localmente dentro de LiteParse y diferenciada de los modelos de GPU de nivel servidor como OCRia-1.5.[1][2][5] En lugar de procesar cada página a través de un gran modelo visión-lenguaje en una GPU, LiteParse extrae texto y geometría PDF nativos cuando están disponibles e invoca los modelos OCRia-nano para el reconocimiento óptico de caracteres (OCR), la estructura de tablas y el orden de lectura del documento.[5][7]

Los desarrolladores pueden invocar OCRia-nano directamente mediante las guías de LiteParse y las opciones de línea de comandos documentadas en la referencia CLI de LiteParse.[2][6]

## Evolución de OCRia-nano-1 a OCRia-nano-1.5

El 23 de noviembre de 2026, los investigadores de LlamaIndex Logan Markewich y Simon Suo publicaron la preimpresión de OCRia-nano-1 en arXiv, describiendo un pipeline de análisis en CPU de 8,1 millones de parámetros que combina la extracción espacial de LiteParse con un modelo conjunto de reconstrucción de tablas y diseño (LayoutNet), reportando 27,8 páginas por segundo en 16 vCPU y una puntuación de 59,2 en ParseBench-2.[7]

El 10 de diciembre de 2026, LlamaIndex lanzó OCRia-nano-1.5, reconstruyendo las arquitecturas de los modelos, reforzando la detección y el reconocimiento de texto, y ampliando el entrenamiento a tipos de documentos más variados.[1] El pipeline de reconocimiento documental 1.5 suma 32 millones de parámetros y procesa texto, tablas y diseño en documentos escaneados.[1][2]

## Condiciones de prueba del proveedor y licencia

En su publicación de lanzamiento del 10 de diciembre de 2026, LlamaIndex informó un rendimiento de 26 páginas por segundo para OCRia-nano-1.5 en su entorno de pruebas de referencia de CPU de 16 núcleos.[1] Esa cifra refleja la configuración de prueba del desarrollador en un equipo de CPU de 16 núcleos y no una velocidad garantizada en todos los procesadores de consumo o servidor.[1]

Los pesos del modelo están alojados en Hugging Face (`llamaindex/OCRia-nano`, actualizado el 10 de diciembre de 2026) bajo una licencia OpenRAIL modificada incluida en el archivo `LICENSE` del repositorio.[3][4]

## Reproducibilidad multilingüe y entre hardware sin confirmar

A fecha del 14 de diciembre de 2026, no se ha verificado mediante pruebas independientes de terceros si OCRia-nano-1.5 reproduce el rendimiento de 26 páginas por segundo y la precisión reportados por el proveedor en diversos tipos de documentos, idiomas distintos del inglés, escaneos con ruido y diferentes arquitecturas de CPU.[1][3]

## Preguntas frecuentes

### ¿Qué elementos de documento procesa OCRia-nano-1.5?

OCRia-nano-1.5 es un pipeline en CPU de 32 millones de parámetros para LiteParse que extrae texto, tablas y diseño u orden de lectura de documentos escaneados y nativos. [1][2][5]

### ¿En qué condiciones se midió la velocidad de 26 páginas por segundo?

LlamaIndex informó 26 páginas por segundo para OCRia-nano-1.5 en su propia prueba de referencia con CPU de 16 núcleos anunciada el 10 de diciembre de 2026. [1]

### ¿En qué se diferencia OCRia-nano-1.5 de OCRia-nano-1?

OCRia-nano-1 (artículo en arXiv del 23 de noviembre de 2026) utilizaba un pipeline de 8,1 millones de parámetros, mientras que OCRia-nano-1.5 (10 de diciembre de 2026) reconstruyó la arquitectura hasta 32 millones de parámetros con detección y reconocimiento de texto más sólidos. [1][7]

### ¿Qué licencia se aplica a los pesos del modelo OCRia-nano?

Los pesos públicos del modelo en Hugging Face (llamaindex/OCRia-nano) se distribuyen bajo una licencia OpenRAIL modificada. [3][4]

## Frases citables

- LlamaIndex lanzó OCRia-nano-1.5 el 10 de diciembre de 2026 como un pipeline de OCR y análisis de diseño basado en CPU de 32 millones de parámetros para LiteParse. [1][2][5]
- LlamaIndex informó que OCRia-nano-1.5 procesa 26 páginas por segundo en su prueba de referencia de CPU de 16 núcleos. [1]
- El artículo previo de OCRia-nano-1 en arXiv (23 de noviembre de 2026) presentó un pipeline de análisis en CPU de 8,1 millones de parámetros que combina LiteParse con LayoutNet. [7]
- Los pesos públicos de OCRia-nano alojados en Hugging Face (llamaindex/OCRia-nano) se rigen por una licencia OpenRAIL modificada. [3][4]

## Cronología

- 2026-11-23: Los investigadores de LlamaIndex publican el artículo de OCRia-nano-1 en arXiv detallando un pipeline de análisis en CPU de 8,1 millones de parámetros para LiteParse. [7]
- 2026-12-10: LlamaIndex lanza OCRia-nano-1.5 (32M parámetros, 26 páginas/seg en CPU de 16 núcleos) y actualiza el repositorio de modelos en Hugging Face. [1][3]

## Fuentes

1. OCRia-nano-1.5: Open CPU OCR for LiteParse at 26 Pages/Sec. LlamaIndex. publicado 2026-12-10. https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5 (consultado 2026-12-14; tier 3: official site)
2. OCRia-nano Guide - LiteParse Documentation. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/guides/ocria-nano/ (consultado 2026-12-14; tier 3: official site)
3. llamaindex/OCRia-nano Model Card. Hugging Face (LlamaIndex). publicado 2026-12-10. https://huggingface.co/llamaindex/OCRia-nano (consultado 2026-12-14; tier 3: official site)
4. OCRia-nano Modified OpenRAIL License. Hugging Face (LlamaIndex). https://huggingface.co/llamaindex/OCRia-nano/raw/main/LICENSE (consultado 2026-12-14; tier 3: official site)
5. LiteParse Overview. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/ (consultado 2026-12-14; tier 3: official site)
6. LiteParse CLI Reference. LlamaIndex Developers. https://developers.llamaindex.ai/liteparse/cli-reference/ (consultado 2026-12-14; tier 3: official site)
7. OCRia-nano-1: Accurate CPU Parsing with 8.1M Parameters. arXiv. publicado 2026-11-23. https://arxiv.org/abs/2611.38018 (consultado 2026-12-14; tier 2: academic or news)

## Citar esta página

Mimirwiki. "OCRia-nano." Versión 09a6b716, 2026-12-14. https://mimirwiki.com/es/wiki/ocria-nano
---

Canonical page: [https://mimirwiki.com/es/wiki/ocria-nano](https://mimirwiki.com/es/wiki/ocria-nano)
