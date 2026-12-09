---
title: "Qwen4-35B-A3B"
subtitle: "Modelo multimodal de pesos abiertos del equipo Qwen de Alibaba, con atención híbrida y mezcla de expertos"
canonical_url: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
language: es
page_class: entity
revision_sha256: a9f33454ad1b829afcfce5d528d059af526cd582490c4b5817d11a60a4551762
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/qwen4-35b-a3b.md
  txt: https://mimirwiki.com/es/wiki/qwen4-35b-a3b.txt
  json: https://mimirwiki.com/es/wiki/qwen4-35b-a3b.json
  jsonld: https://mimirwiki.com/es/wiki/qwen4-35b-a3b.jsonld
translations:
  en: https://mimirwiki.com/wiki/qwen4-35b-a3b
  ko: https://mimirwiki.com/ko/wiki/qwen4-35b-a3b
  ja: https://mimirwiki.com/ja/wiki/qwen4-35b-a3b
  zh: https://mimirwiki.com/zh/wiki/qwen4-35b-a3b
  de: https://mimirwiki.com/de/wiki/qwen4-35b-a3b
  fr: https://mimirwiki.com/fr/wiki/qwen4-35b-a3b
  pt: https://mimirwiki.com/pt/wiki/qwen4-35b-a3b
  ru: https://mimirwiki.com/ru/wiki/qwen4-35b-a3b
  it: https://mimirwiki.com/it/wiki/qwen4-35b-a3b
  hi: https://mimirwiki.com/hi/wiki/qwen4-35b-a3b
  ar: https://mimirwiki.com/ar/wiki/qwen4-35b-a3b
---

> Canonical page: [https://mimirwiki.com/es/wiki/qwen4-35b-a3b](https://mimirwiki.com/es/wiki/qwen4-35b-a3b)

# Qwen4-35B-A3B

> Publicado en Hugging Face, GitHub y QwenCloud, Qwen4-35B-A3B admite texto, imágenes y vídeo con una ventana de contexto nativa de un millón de tokens. Su arquitectura híbrida de 40 capas combina 30 capas Gated DeltaNet y 10 capas Qwen Sparse Attention, con 256 expertos sujetos a enrutamiento (8 activos) y 1 compartido. ISTA-DASLab publicó versiones GGUF para GPU de 16 GB, y Atomic Chat mostró una demostración en la que afirmó ejecutar localmente una versión de 2 bits en un iPhone 16 Pro mediante el uso de almacenamiento flash.

Qwen4-35B-A3B es un modelo de lenguaje con pesos abiertos, multimodal de forma nativa y basado en una mezcla de expertos (MoE). El equipo Qwen de Alibaba lo publicó el 4 de diciembre de 2026 bajo la licencia Apache 2.0.

**También conocido como:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Datos clave

- **Desarrollador:** Equipo Qwen de Alibaba [1]
- **Fecha de lanzamiento:** 2026-12-04 [2]
- **Licencia:** Apache 2.0 [2]
- **Ventana de contexto:** 1 000 000 de tokens (nativa) [2]
- **Tarifas de la API:** 0,06 USD de entrada y 0,36 USD de salida por millón de tokens (al 2026-12-08) [5]

## Datos básicos

- **Desarrollador:** Equipo Qwen de Alibaba [1]
- **Lanzamiento inicial:** 2026-12-04 [2]
- **Arquitectura:** MoE con Gated DeltaNet y Qwen Sparse Attention [4]
- **Parámetros (cifras oficiales):** Aprox. 35 000 millones de parámetros principales (unos 3 000 millones activos), más 20 000 millones de n-gramas y 2 000 millones de MTP [2]
- **Expertos:** 256 sujetos a enrutamiento (8 activos) y 1 compartido [2]
- **Modalidades:** Entrada de texto, imágenes y vídeo, y salida de texto [2]
- **Licencia:** Apache 2.0 [3]
- **Demostraciones en dispositivos:** GGUF de ISTA-DASLab para GPU de 16 GB y demostración de Atomic Chat en iPhone [7]

## Descripción general y lanzamiento de Qwen4-35B-A3B

El equipo Qwen de Alibaba presentó Qwen4-35B-A3B el 4 de diciembre de 2026. Publicó los pesos abiertos en formato estándar y FP8 en Hugging Face, junto con el repositorio `QwenLM/Qwen4` en GitHub y los puntos de acceso de la API gestionada en QwenCloud.[1][2][3][6] Qwen4-35B-A3B se distribuye bajo la licencia Apache 2.0. Es un modelo fundacional multimodal de forma nativa que procesa texto, imágenes y vídeo para generar texto. Admite tanto la generación estándar como el modo de razonamiento extendido.[2][5]

## Arquitectura y recuento de parámetros de Qwen4-35B-A3B

Qwen4-35B-A3B utiliza una arquitectura de atención híbrida de 40 capas en proporción 3:1. Intercala 30 capas de atención lineal Gated DeltaNet con 10 capas de atención dispersa Qwen Sparse Attention (QSA), lo que permite una ventana de contexto nativa de un millón de tokens.[1][2][4] Cada bloque MoE selecciona para cada token 8 expertos activos de entre 256 mediante enrutamiento y emplea además 1 experto compartido.[2]

Los canales oficiales aplican distintos criterios al contabilizar los parámetros. La ficha del modelo en Hugging Face y la descripción en QwenCloud indican aproximadamente 35 000 millones de parámetros principales (unos 3 000 millones activos), más 20 000 millones de parámetros de representaciones vectoriales de n-gramas y 2 000 millones de parámetros de predicción de múltiples tokens (MTP). El blog técnico de Hugging Face cifra el recuento en unos 3 800 millones de parámetros activos, 20 500 millones de parámetros de representaciones vectoriales por capa (PLE) y aproximadamente 56 000 millones de parámetros en total.[2][4][5]

## Despliegue de Qwen4-35B-A3B y tarifas de la API

Para ejecutar la inferencia de Qwen4-35B-A3B en infraestructura propia, Alibaba ofrece en Hugging Face los pesos estándar y una versión oficial de los pesos en FP8, `Qwen4-35B-A3B-FP8`. La documentación describe cómo servir el modelo con vLLM y SGLang.[2][3] A fecha del 8 de diciembre de 2026, la API gestionada de QwenCloud admite un máximo de 991 000 tokens de entrada, 128 000 tokens de salida estándar y 256 000 tokens de salida de razonamiento. Las tarifas por millón de tokens son de 0,06 USD para la entrada, 0,36 USD para la salida y 0,003 USD para la entrada en caché.[5][6]

## Cuantizaciones de la comunidad y demostraciones de Qwen4-35B-A3B en dispositivos

El 6 de diciembre de 2026, ISTA-DASLab publicó cuantizaciones de pocos bits de Qwen4-35B-A3B en formato GGUF mediante su método GSQ-RCO, incluidas las variantes `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` e `IQ3_S`.[7] En la configuración `IQ3_XXS`, los pesos que residen en la GPU ocupan 14,03 GB, y las representaciones vectoriales de tokens y n-gramas se guardan en la RAM del sistema para permitir la ejecución en GPU de consumo de 16 GB. La ficha vigente del modelo indica una recuperación media del rendimiento del 100,2 % en cinco tareas, aunque aún no se ha confirmado su reproducibilidad por terceros independientes.[7]

Por su parte, el 6 de diciembre de 2026 a las 18:41 UTC, el equipo de Atomic Chat publicó un vídeo en el que afirmó ejecutar Qwen4-35B-A3B localmente en un iPhone 16 Pro.[8][9] Según la publicación de Atomic Chat, sus desarrolladores cuantizaron el modelo a 2 bits en una versión GGUF de 24 GB que, según afirmaron, conservaba el 80 % de la precisión original. Indicaron que lo ejecutaron dentro de un límite de 8 GB de RAM al trasladar al almacenamiento flash los pesos de los expertos y una tabla Engram de 12 GB.[8] No hay pruebas de que el archivo de la demostración de Atomic Chat corresponda a la misma versión de los pesos que la publicada por ISTA-DASLab en GGUF. A fecha del 8 de diciembre de 2026, no se han verificado de forma independiente el método utilizado para obtener el 80 % de precisión declarado, la disponibilidad del archivo de demostración para descarga pública, la velocidad de procesamiento de tokens, el comportamiento térmico y de la batería ni la compatibilidad con otros dispositivos.[7][8]

## Preguntas frecuentes

### ¿Por qué algunas fuentes indican que Qwen4-35B-A3B tiene 35 000 millones de parámetros y otras, 56 000 millones?

La ficha del modelo de Alibaba y QwenCloud indican unos 35 000 millones de parámetros principales (unos 3 000 millones activos) y contabilizan aparte los 20 000 millones de parámetros de representaciones vectoriales de n-gramas y los 2 000 millones de parámetros de predicción de múltiples tokens. El blog de Hugging Face suma a los parámetros principales los 20 500 millones de parámetros de representaciones vectoriales por capa y da un total aproximado de 56 000 millones de parámetros (unos 3 800 millones activos). [2][4][5]

### ¿Se puede ejecutar Qwen4-35B-A3B en una GPU de consumo de 16 GB?

Sí, mediante cuantizaciones GGUF de pocos bits como la versión IQ3_XXS de ISTA-DASLab, que mantiene 14,03 GB de pesos en la GPU y coloca las representaciones vectoriales de tokens y n-gramas en la RAM del sistema. La verificación independiente de la calidad con distintas cargas de trabajo sigue siendo limitada. [7]

### ¿Cómo afirmó Atomic Chat que había ejecutado Qwen4-35B-A3B localmente en un iPhone 16 Pro?

En una publicación en X del 6 de diciembre de 2026, los desarrolladores de Atomic Chat indicaron que habían utilizado una versión GGUF de 24 GB cuantizada a 2 bits. Para ajustarse al límite de 8 GB de RAM, trasladaron los pesos de los expertos y una tabla Engram de 12 GB al almacenamiento flash. Ni el 80 % de precisión declarado ni la velocidad ni la disponibilidad del archivo se han verificado de forma independiente. [8][9]

### ¿Qué licencia se aplica a Qwen4-35B-A3B y cuáles son las tarifas de la API de QwenCloud?

Tanto Qwen4-35B-A3B como Qwen4-35B-A3B-FP8 se distribuyen bajo la licencia Apache 2.0. QwenCloud indica tarifas por millón de tokens de 0,06 USD para la entrada, 0,36 USD para la salida y 0,003 USD para la entrada en caché. [2][3][5][6]

## Frases citables

- Qwen4-35B-A3B utiliza 40 capas que combinan 30 capas de atención lineal Gated DeltaNet y 10 capas Qwen Sparse Attention en proporción 3:1, con una ventana de contexto nativa de un millón de tokens. [1][2][4]
- La documentación oficial indica unos 35 000 millones de parámetros principales (unos 3 000 millones activos), más 20 000 millones de parámetros de representaciones vectoriales de n-gramas y 2 000 millones de parámetros de MTP. El blog de Hugging Face contabiliza unos 3 800 millones de parámetros activos y unos 56 000 millones en total. [2][4][5]
- QwenCloud fija las tarifas de la API de Qwen4-35B-A3B en 0,06 USD para la entrada, 0,36 USD para la salida y 0,003 USD para la entrada en caché por millón de tokens. [5][6]
- La versión GGUF IQ3_XXS de ISTA-DASLab coloca 14,03 GB de pesos en la GPU y las representaciones vectoriales en la RAM del sistema. Su ficha indica una recuperación media del rendimiento del 100,2 % en cinco tareas. [7]
- El 6 de diciembre de 2026, Atomic Chat afirmó haber ejecutado una versión GGUF de Qwen4-35B-A3B de 24 GB cuantizada a 2 bits en un iPhone 16 Pro, con un límite de 8 GB de RAM, al trasladar los pesos de los expertos y una tabla Engram de 12 GB a la memoria flash. Las cifras de precisión y rendimiento proceden de los desarrolladores. [8][9]

## Cronología

- 2026-12-04: El equipo Qwen de Alibaba publica Qwen4-35B-A3B y Qwen4-35B-A3B-FP8 bajo la licencia Apache 2.0 en Hugging Face, GitHub y QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face publica una descripción técnica de la arquitectura de 40 capas que combina Gated DeltaNet y Qwen Sparse Attention. [4]
- 2026-12-06: ISTA-DASLab publica cuantizaciones GGUF realizadas con GSQ-RCO que alojan 14,03 GB de pesos en GPU de 16 GB y mantienen las representaciones vectoriales en la RAM del sistema. [7]
- 2026-12-06: Atomic Chat publica una demostración en la que afirma ejecutar localmente una versión GGUF de Qwen4-35B-A3B de 24 GB cuantizada a 2 bits en un iPhone 16 Pro mediante el uso de almacenamiento flash. [8]

## Fuentes

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). publicado 2026-12-04. https://github.com/QwenLM/Qwen4 (consultado 2026-12-08; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (consultado 2026-12-08; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (consultado 2026-12-08; tier 3: official site)
4. Welcome Qwen 4: Cutting-edge intelligence on-device. Hugging Face Blog. publicado 2026-12-04. https://huggingface.co/blog/qwen4 (consultado 2026-12-08; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. publicado 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (consultado 2026-12-08; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. publicado 2026-12-04. https://docs.qwencloud.com/changelog/models (consultado 2026-12-08; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). publicado 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (consultado 2026-12-08; tier 3: official site)
8. Atomic Chat X Post: Qwen 4 35B-A3B running locally on iPhone 16 Pro. Atomic Chat (X). publicado 2026-12-06. https://x.com/atomic_chat_hq/status/2129647464882098436 (consultado 2026-12-08; tier 3: official site)
9. Atomic Chat: Free Local AI Chat for Mac, Windows & iPhone. Atomic Chat. publicado 2026-12-08. https://atomic.chat/ (consultado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "Qwen4-35B-A3B." Versión a9f33454, 2026-12-08. https://mimirwiki.com/es/wiki/qwen4-35b-a3b
---

Canonical page: [https://mimirwiki.com/es/wiki/qwen4-35b-a3b](https://mimirwiki.com/es/wiki/qwen4-35b-a3b)
