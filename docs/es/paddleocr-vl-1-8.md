---
title: "PaddleOCR-VL-1.8"
subtitle: "Modelo compacto de visión y lenguaje de PaddlePaddle para el análisis de documentos en dos etapas"
canonical_url: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
language: es
page_class: entity
revision_sha256: ca18eb7954344c2e217b57473ea727c01c3adc8009c0bd7380fae4969fd98fef
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8.md
  txt: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8.txt
  json: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8.json
  jsonld: https://mimirwiki.com/es/wiki/paddleocr-vl-1-8.jsonld
translations:
  en: https://mimirwiki.com/wiki/paddleocr-vl-1-8
  ko: https://mimirwiki.com/ko/wiki/paddleocr-vl-1-8
  ja: https://mimirwiki.com/ja/wiki/paddleocr-vl-1-8
  zh: https://mimirwiki.com/zh/wiki/paddleocr-vl-1-8
  de: https://mimirwiki.com/de/wiki/paddleocr-vl-1-8
  fr: https://mimirwiki.com/fr/wiki/paddleocr-vl-1-8
  pt: https://mimirwiki.com/pt/wiki/paddleocr-vl-1-8
  ru: https://mimirwiki.com/ru/wiki/paddleocr-vl-1-8
  it: https://mimirwiki.com/it/wiki/paddleocr-vl-1-8
  hi: https://mimirwiki.com/hi/wiki/paddleocr-vl-1-8
  ar: https://mimirwiki.com/ar/wiki/paddleocr-vl-1-8
---

> Canonical page: [https://mimirwiki.com/es/wiki/paddleocr-vl-1-8](https://mimirwiki.com/es/wiki/paddleocr-vl-1-8)

# PaddleOCR-VL-1.8

> PaddleOCR-VL-1.8 es un modelo de código abierto para el análisis de documentos que el equipo de PaddlePaddle publicó en diciembre de 2026 con licencia Apache-2.0 como flujo predeterminado de PaddleOCR 3.8.0. Combina el análisis de la disposición de la página con PP-DocLayoutV4 y un reconocedor de visión y lenguaje de 900 millones de parámetros. Está diseñado para procesar páginas fotografiadas o deformadas y reconocer caracteres poco frecuentes y sistemas de escritura de minorías étnicas de China.

PaddleOCR-VL-1.8 es un sistema compacto de análisis de documentos de visión y lenguaje lanzado por el equipo de PaddlePaddle en diciembre de 2026 que extrae texto estructurado, tablas, fórmulas y orden de lectura a partir de imágenes y archivos PDF. Combina un nuevo modelo de análisis de diseño, PP-DocLayoutV4, con un modelo de reconocimiento de regiones de visión y lenguaje de 0,9 mil millones de parámetros y sirve como la canalización predeterminada de análisis de documentos en PaddleOCR 3.8.0.

**También conocido como:** PaddleOCR-VL 1.8, 패들OCR-VL 1.8

## Datos clave

- **Desarrollador:** Equipo de PaddlePaddle [1]
- **Fecha de lanzamiento:** 2026-12-03 (v3.8.0) [6]
- **Tamaño del reconocedor:** 900 millones de parámetros [1]
- **Licencia:** Apache-2.0 (al 2026-12-07) [3]

## Datos básicos

- **Desarrollador:** Equipo de PaddlePaddle (Cheng Cui et al.) [2]
- **Informe técnico:** arXiv:2612.04209 (2026-12-02) [2]
- **Versión del software:** PaddleOCR v3.8.0 (2026-12-03) [6]
- **Modelo de análisis de la disposición de la página:** PP-DocLayoutV4 [2]
- **Modelo de reconocimiento:** Modelo de visión y lenguaje de 900 millones de parámetros [1]
- **Licencia:** Apache-2.0 (al 2026-12-07) [3]
- **Velocidad de procesamiento (A100):** 4,34 páginas/s (según el desarrollador) (al 2026-12-04) [1]
- **Requisitos de Python:** Python 3.9 o posterior y PaddleX 3.8.x (al 2026-12-03) [6]

## Arquitectura de dos etapas de PaddleOCR-VL-1.8 y PP-DocLayoutV4

PaddleOCR-VL-1.8 conserva la arquitectura de dos etapas de la serie PaddleOCR-VL, que separa el análisis de la disposición de la página del reconocimiento de regiones.[1][2] La primera etapa localiza las regiones y determina el orden de lectura. Así, el reconocedor de visión y lenguaje de 900 millones de parámetros procesa un elemento recortado a la vez y evita introducir una página densa completa en un modelo multimodal de gran tamaño que la procese de extremo a extremo.[1]

En la primera etapa, PaddleOCR-VL-1.8 incorpora PP-DocLayoutV4, que predice recuadros delimitadores cuadriláteros, estima la geometría de la página para corregir deformaciones de forma opcional y ordena sus elementos al modelar conjuntamente las relaciones de sucesión y precedencia en una sola pasada hacia adelante.[2][6] En documentos de varias páginas, el flujo permite unir tablas que abarcan varias páginas, reconstruir la jerarquía de los encabezados y volver a unir párrafos divididos.[6]

## Reconocimiento de casos poco frecuentes y sistemas de escritura compatibles con PaddleOCR-VL-1.8

PaddleOCR-VL-1.8 aborda errores que persisten en escaneos y fotografías de documentos reales, como los asociados a caracteres chinos poco frecuentes, sistemas de escritura de minorías étnicas, libros antiguos, tablas complejas y fórmulas matemáticas.[1][2] Según el informe técnico (arXiv:2612.04209), el equipo de desarrollo reconstruyó los datos de entrenamiento del reconocedor mediante la extracción de datos con descontaminación, el etiquetado por consenso, la síntesis dirigida y el refinamiento iterativo guiado por los errores.[2]

En las notas de la versión 3.8.0 de PaddleOCR, el equipo indica que la precisión en el reconocimiento de caracteres chinos poco frecuentes pasó del 47,92 % al 98,91 %.[6] En CMLOCRBench, que abarca ocho sistemas de escritura de minorías étnicas de China, PaddleOCR-VL-1.8 alcanza un valor de 0,868 (1-CER, equivalente a una precisión media del 86,8 %) e incorpora compatibilidad nativa con la escritura mongola tradicional y la escritura yi estándar de Liangshan.[2][6]

## Evaluaciones del desarrollador y velocidad de inferencia de PaddleOCR-VL-1.8

El equipo de PaddlePaddle evaluó PaddleOCR-VL-1.8 en cuatro pruebas públicas de análisis de documentos. El modelo obtuvo una puntuación media de 93,58, la más alta entre los modelos especializados en reconocimiento óptico de caracteres (OCR) y los modelos multimodales de propósito general que probaron los autores.[1][2]

| Prueba | Puntuación comunicada por el desarrollador |
| --- | --- |
| OmniDocBench v1.6 | 97,44 |
| Real5-OmniDocBench | 94,67 |
| Wild-OmniDocBench | 91,18 |
| MDPBench (17 idiomas) | 91,02 |

Para el servicio de inferencia, el equipo de PaddlePaddle comunica una velocidad de análisis de 4,34 páginas por segundo con una sola GPU NVIDIA A100 en condiciones de alta concurrencia.[1] Todas las puntuaciones y mediciones de velocidad proceden del desarrollador. La documentación de lanzamiento no cubre la reproducción independiente por terceros ni el rendimiento con escaneos de distinta calidad, diferentes idiomas y diversas configuraciones de hardware.[1][2]

## Despliegue de PaddleOCR-VL-1.8 e integración con PaddleOCR 3.8.0

PaddleOCR-VL-1.8 pasó a ser el flujo de análisis de documentos predeterminado de PaddleOCR v3.8.0, versión publicada el 3 de diciembre de 2026 con licencia Apache-2.0.[3][5][6] Para ejecutar el flujo se requiere Python 3.9 o posterior y PaddleX 3.8.x.[6]

Según las notas de lanzamiento y la documentación, las opciones de despliegue incluyen la inferencia local, el reconocimiento de regiones con Transformers, imágenes de Docker para uso con y sin conexión en GPU NVIDIA estándar y SM120 que comparten las imágenes de servidor de vLLM 0.19.0, y un servicio de inferencia de alta estabilidad (HPS) que utiliza las imágenes y el SDK correspondientes de PaddleX 3.8.[4][5][6]

## Preguntas frecuentes

### ¿Qué es PaddleOCR-VL-1.8?

PaddleOCR-VL-1.8 es un sistema de visión y lenguaje para el análisis de documentos en dos etapas, publicado por el equipo de PaddlePaddle en diciembre de 2026. Combina PP-DocLayoutV4, que analiza la disposición de la página, con un modelo de reconocimiento de visión y lenguaje de 900 millones de parámetros. Es el flujo de análisis de documentos predeterminado de PaddleOCR 3.8.0. [1][2][6]

### ¿Por qué PaddleOCR-VL-1.8 separa el análisis de la disposición de la página del reconocimiento de texto?

Separar ambas tareas permite que PP-DocLayoutV4 delimite las regiones mediante cuadriláteros, determine el orden de lectura y, de forma opcional, corrija la geometría de la página en una sola pasada. El reconocedor compacto de visión y lenguaje de 900 millones de parámetros procesa una región recortada a la vez. [1][2][6]

### ¿Qué puntuaciones comunicaron los desarrolladores para PaddleOCR-VL-1.8?

El equipo de PaddlePaddle comunicó puntuaciones de 97,44 en OmniDocBench v1.6, 94,67 en Real5-OmniDocBench, 91,18 en Wild-OmniDocBench y 91,02 en MDPBench, que abarca 17 idiomas. La media fue de 93,58. El equipo también comunicó una velocidad de 4,34 páginas/s con una sola GPU A100. [1][2]

### ¿Qué sistemas de escritura y mejoras en el reconocimiento de casos poco frecuentes incorpora PaddleOCR-VL-1.8?

Los desarrolladores indican que la precisión en el reconocimiento de caracteres chinos poco frecuentes pasó del 47,92 % al 98,91 %. También comunican una precisión media del 86,8 % (0,868 en la métrica 1-CER) en ocho sistemas de escritura de minorías étnicas de China en CMLOCRBench, así como compatibilidad nativa con la escritura mongola tradicional y la escritura yi estándar de Liangshan. [2][6]

## Frases citables

- PaddleOCR-VL-1.8 combina el modelo de análisis de la disposición de la página PP-DocLayoutV4 con un modelo de reconocimiento de visión y lenguaje de 900 millones de parámetros en un flujo de análisis de documentos de dos etapas. [1][2]
- PaddleOCR-VL-1.8 pasó a ser el flujo de análisis de documentos predeterminado de PaddleOCR v3.8.0, versión publicada el 3 de diciembre de 2026. [5][6]
- En las evaluaciones del desarrollador, PaddleOCR-VL-1.8 obtuvo 97,44 en OmniDocBench v1.6, 94,67 en Real5-OmniDocBench, 91,18 en Wild-OmniDocBench y 91,02 en MDPBench. [1][2]
- El equipo de PaddlePaddle comunica que PaddleOCR-VL-1.8 analiza 4,34 páginas por segundo con una sola GPU NVIDIA A100. [1]
- PaddleOCR-VL-1.8 alcanza un valor de 0,868 (1-CER) en CMLOCRBench para ocho sistemas de escritura de minorías étnicas de China y admite de forma nativa la escritura mongola tradicional y la escritura yi estándar de Liangshan. [2][6]

## Cronología

- 2026-12-02: El equipo de PaddlePaddle publica el informe técnico de PaddleOCR-VL-1.8 en arXiv (arXiv:2612.04209). [2]
- 2026-12-03: PaddleOCR v3.8.0 se publica en GitHub con PaddleOCR-VL-1.8 y PP-DocLayoutV4 como flujo de análisis de documentos predeterminado. [6][5]
- 2026-12-04: El equipo de PaddlePaddle publica el artículo de lanzamiento de PaddleOCR-VL-1.8 en Hugging Face. [1]
- 2026-12-06: Se actualiza en Hugging Face la ficha del modelo PaddlePaddle/PaddleOCR-VL-1.8 con licencia Apache-2.0. [3]

## Fuentes

1. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference & Broader Language Coverage for Document Parsing. PaddlePaddle (via Hugging Face Blog). publicado 2026-12-04. https://huggingface.co/blog/PaddlePaddle/paddleocr-vl-18-higher-accuracy-faster-inference-b (consultado 2026-12-07; tier 3: official site)
2. PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing. arXiv (Cheng Cui et al.). publicado 2026-12-02. https://arxiv.org/abs/2612.04209 (consultado 2026-12-07; tier 2: academic or news)
3. PaddlePaddle/PaddleOCR-VL-1.8 model card. PaddlePaddle (via Hugging Face). publicado 2026-12-06. https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8 (consultado 2026-12-07; tier 3: official site)
4. PaddleOCR-VL-1.8 Introduction. PaddleOCR Documentation. https://www.paddleocr.ai/main/en/version3.x/algorithm/PaddleOCR-VL/PaddleOCR-VL-1.8.html (consultado 2026-12-07; tier 3: official site)
5. PaddleOCR release update log. PaddlePaddle (via GitHub). https://github.com/PaddlePaddle/PaddleOCR/blob/main/docs/update/update.en.md (consultado 2026-12-07; tier 3: official site)
6. PaddleOCR Releases (v3.8.0). PaddlePaddle (via GitHub). publicado 2026-12-03. https://github.com/PaddlePaddle/PaddleOCR/releases (consultado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "PaddleOCR-VL-1.8." Versión ca18eb79, 2026-12-07. https://mimirwiki.com/es/wiki/paddleocr-vl-1-8
---

Canonical page: [https://mimirwiki.com/es/wiki/paddleocr-vl-1-8](https://mimirwiki.com/es/wiki/paddleocr-vl-1-8)
