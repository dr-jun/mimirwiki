---
title: "Qwen4-35B-A3B"
subtitle: "Modelo multimodal de mezcla de expertos con pesos abiertos y atención híbrida del equipo Qwen de Alibaba"
canonical_url: https://mimirwiki.com/es/wiki/qwen4-35b-a3b
language: es
page_class: entity
revision_sha256: a0d1f835c505699d46c695c6841365de98da3d4933c8e85f38da21b9214d3a5d
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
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

# Qwen4-35B-A3B

> Publicado en Hugging Face, ModelScope, GitHub y QwenCloud, Qwen4-35B-A3B acepta texto, imágenes y vídeo, genera texto y tiene una ventana de contexto nativa de un millón de tokens. Su arquitectura híbrida combina 30 capas de atención lineal Gated DeltaNet y 10 de Qwen Sparse Attention, con 256 expertos enrutados (8 activos por token) y 1 compartido. La documentación oficial indica unos 35.000 millones de parámetros principales (unos 3.000 millones activos), más 20.000 millones de embeddings de n-gramas y 2.000 millones de predicción de múltiples tokens (MTP). El blog técnico de Hugging Face indica unos 3.800 millones de parámetros activos y unos 56.000 millones en total, incluidos los embeddings por capa.

Qwen4-35B-A3B es un modelo de lenguaje de mezcla de expertos (MoE), con pesos abiertos y multimodalidad nativa, publicado por el equipo Qwen de Alibaba el 4 de diciembre de 2026 bajo la licencia Apache 2.0.

**También conocido como:** Qwen/Qwen4-35B-A3B, Qwen4-35B-A3B-FP8, Qwen4 35B A3B

## Datos clave

- **Desarrollador:** Equipo Qwen de Alibaba [1]
- **Fecha de lanzamiento:** 4 de diciembre de 2026 [2]
- **Licencia:** Apache 2.0 [2]
- **Ventana de contexto:** 1.000.000 de tokens (nativa) [2]
- **Arquitectura:** MoE híbrida de 40 capas (atención lineal y dispersa en proporción 3:1) [4]
- **Tarifas de la API:** 0,06 USD por millón de tokens de entrada y 0,36 USD por millón de tokens de salida [5]

## Datos básicos

- **Desarrollador:** Equipo Qwen de Alibaba [1]
- **Lanzamiento inicial:** 4 de diciembre de 2026 [2]
- **Arquitectura:** MoE con Gated DeltaNet y Qwen Sparse Attention [4]
- **Parámetros (cifras oficiales):** Unos 35.000 millones de parámetros principales (unos 3.000 millones activos), más 20.000 millones de embeddings de n-gramas y 2.000 millones de MTP [2]
- **Expertos:** 256 enrutados (8 activos) y 1 compartido [2]
- **Modalidades:** Entradas de texto, imagen y vídeo. Salida de texto. [2]
- **Licencia:** Apache 2.0 [3]

## Descripción general y lanzamiento

El equipo Qwen de Alibaba presentó Qwen4-35B-A3B el 4 de diciembre de 2026. Publicó los pesos abiertos en los formatos estándar y FP8 en Hugging Face, junto con el repositorio `QwenLM/Qwen4` en GitHub y los puntos de acceso a la API gestionada en QwenCloud.[1][2][3][6] Distribuido bajo la licencia Apache 2.0, es un modelo fundacional con multimodalidad nativa que procesa texto, imágenes y vídeo para generar texto. Admite tanto la generación de respuestas estándar como un modo de razonamiento ampliado.[2][5]

## Arquitectura y recuento de parámetros

Qwen4-35B-A3B utiliza una arquitectura de atención híbrida de 40 capas en proporción 3:1. Intercala 30 capas de atención lineal Gated DeltaNet con 10 capas de atención dispersa Qwen Sparse Attention (QSA), lo que permite una ventana de contexto nativa de un millón de tokens.[1][2][4] Cada bloque MoE dispone de 256 expertos enrutados. Para cada token se activan 8 de ellos y 1 experto compartido.[2]

Las fuentes oficiales aplican criterios ligeramente distintos al calcular el total de parámetros. La ficha del modelo en Hugging Face y la ficha de QwenCloud indican unos 35.000 millones de parámetros principales (unos 3.000 millones activos), más 20.000 millones de parámetros de embeddings de n-gramas y 2.000 millones de parámetros de predicción de múltiples tokens (MTP). El artículo técnico de Hugging Face indica unos 3.800 millones de parámetros activos, 20.500 millones de parámetros de embeddings por capa (PLE) y unos 56.000 millones de parámetros en total.[2][4][5]

## Despliegue y tarifas de la API

Para la inferencia en infraestructura propia, Alibaba ofrece en Hugging Face tanto los pesos estándar como un checkpoint oficial `Qwen4-35B-A3B-FP8`. La documentación describe cómo servir el modelo con frameworks como vLLM y SGLang.[2][3] En la API gestionada de QwenCloud, el modelo admite una entrada máxima de 991.000 tokens, una salida máxima de 128.000 tokens en modo estándar y de 256.000 tokens en modo de razonamiento. Las tarifas son de 0,06 USD por millón de tokens de entrada, 0,36 USD por millón de tokens de salida y 0,003 USD por millón de tokens de entrada en caché.[5][6]

## Cuantizaciones de la comunidad y cuestiones pendientes

El 6 de diciembre de 2026, ISTA-DASLab publicó cuantizaciones de pocos bits de Qwen4-35B-A3B en formato GGUF mediante su método GSQ-RCO, entre ellas las variantes `IQ2_S`, `Q2_K_XL`, `IQ3_XXS` e `IQ3_S`.[7] En la configuración `IQ3_XXS`, los pesos residentes en la GPU ocupan 14,03 GB y los embeddings de tokens y n-gramas se alojan en la RAM del sistema. Esta distribución permite ejecutar el modelo en GPU de consumo de 16 GB.[7]

Medios coreanos especializados en noticias de IA citaron una recuperación media del 99,6 % para `IQ3_XXS` en cinco tareas. La ficha vigente del modelo de ISTA-DASLab indica un 100,2 % en las cinco tareas de evaluación.[7] Al 7 de diciembre de 2026, seguían sin confirmarse la revisión exacta del archivo en la que se basó la primera cifra y la reproducibilidad de ambos resultados por terceros independientes.

## Preguntas frecuentes

### ¿Por qué algunas fuentes indican 35.000 millones de parámetros para Qwen4-35B-A3B y otras 56.000 millones?

La diferencia se debe a cómo se contabilizan las tablas de parámetros auxiliares. La ficha de Alibaba y QwenCloud indican unos 35.000 millones de parámetros principales (unos 3.000 millones activos) y contabilizan por separado 20.000 millones de parámetros de embeddings de n-gramas y 2.000 millones de predicción de múltiples tokens. El artículo técnico de Hugging Face suma los parámetros principales y los 20.500 millones de parámetros de embeddings por capa para obtener unos 56.000 millones de parámetros en total (unos 3.800 millones activos). [2][4][5]

### ¿Puede ejecutarse Qwen4-35B-A3B en una GPU de consumo de 16 GB?

Sí, mediante cuantizaciones de pocos bits en formato GGUF, como la variante IQ3_XXS de ISTA-DASLab, que mantiene 14,03 GB de pesos en la GPU y aloja los embeddings de tokens y n-gramas en la RAM del sistema. La verificación independiente del rendimiento y la calidad en distintas cargas de trabajo sigue siendo limitada. [7]

### ¿Qué licencia utiliza Qwen4-35B-A3B?

Tanto Qwen4-35B-A3B como Qwen4-35B-A3B-FP8 se distribuyen bajo la licencia Apache 2.0. [1][2][3]

### ¿Cuáles son los límites y las tarifas de la API de QwenCloud para Qwen4-35B-A3B?

QwenCloud indica una entrada máxima de 991.000 tokens, una salida de hasta 128.000 tokens en modo estándar y de hasta 256.000 tokens en modo de razonamiento. Las tarifas por millón de tokens son de 0,06 USD para la entrada, 0,36 USD para la salida y 0,003 USD para la entrada en caché. [5][6]

## Frases citables

- Qwen4-35B-A3B combina 30 capas de atención lineal Gated DeltaNet y 10 capas de Qwen Sparse Attention en proporción 3:1, para un total de 40 capas y una ventana de contexto nativa de un millón de tokens. [1][2][4]
- La documentación oficial indica unos 35.000 millones de parámetros principales (unos 3.000 millones activos), más 20.000 millones de parámetros de embeddings de n-gramas y 2.000 millones de MTP. El blog de Hugging Face cifra el recuento en unos 3.800 millones de parámetros activos y unos 56.000 millones en total. [2][4][5]
- QwenCloud indica que las tarifas de la API de Qwen4-35B-A3B por millón de tokens son de 0,06 USD para la entrada, 0,36 USD para la salida y 0,003 USD para la entrada en caché. [5][6]
- La variante IQ3_XXS en formato GGUF de ISTA-DASLab mantiene 14,03 GB de pesos en la GPU y aloja los embeddings en la RAM del sistema. Su ficha indica una recuperación media del 100,2 % en cinco tareas. La reproducibilidad independiente de este resultado sigue sin confirmarse. [7]

## Cronología

- 2026-12-04: El equipo Qwen de Alibaba publica Qwen4-35B-A3B y Qwen4-35B-A3B-FP8 bajo la licencia Apache 2.0 en Hugging Face, GitHub y QwenCloud. [1][2][3][6]
- 2026-12-04: Hugging Face publica una descripción técnica de la arquitectura de 40 capas con Gated DeltaNet y Qwen Sparse Attention y de los embeddings por capa. [4]
- 2026-12-06: ISTA-DASLab publica cuantizaciones GSQ-RCO en formato GGUF (IQ2_S, Q2_K_XL, IQ3_XXS e IQ3_S) cuyos pesos destinados a la GPU caben en tarjetas de 16 GB, con los embeddings alojados en la RAM del sistema. [7]

## Fuentes

1. QwenLM/Qwen4 GitHub Repository. Alibaba Qwen Team (GitHub). publicado 2026-12-04. https://github.com/QwenLM/Qwen4 (consultado 2026-12-07; tier 3: official site)
2. Qwen/Qwen4-35B-A3B Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B (consultado 2026-12-07; tier 3: official site)
3. Qwen/Qwen4-35B-A3B-FP8 Model Card. Hugging Face. publicado 2026-12-04. https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8 (consultado 2026-12-07; tier 3: official site)
4. Qwen4 Technical Overview. Hugging Face Blog. publicado 2026-12-04. https://huggingface.co/blog/qwen4 (consultado 2026-12-07; tier 2: academic or news)
5. Qwen4-35B-A3B Model Overview and Pricing. QwenCloud. publicado 2026-12-04. https://www.qwencloud.com/models/qwen4-35b-a3b (consultado 2026-12-07; tier 3: official site)
6. QwenCloud Models Changelog. QwenCloud Documentation. publicado 2026-12-04. https://docs.qwencloud.com/changelog/models (consultado 2026-12-07; tier 3: official site)
7. ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF. ISTA-DASLab (Hugging Face). publicado 2026-12-06. https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF (consultado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "Qwen4-35B-A3B." Versión a0d1f835, 2026-12-07. https://mimirwiki.com/es/wiki/qwen4-35b-a3b
