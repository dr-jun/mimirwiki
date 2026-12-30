---
title: "MAGI-2"
subtitle: "Modelo de pesos abiertos de Sand AI para video con sonido"
canonical_url: https://mimirwiki.com/es/wiki/sand-ai-magi-2
language: es
page_class: entity
revision_sha256: 9e33d041cc1598c65d4b52c9c448497b85d363c0da585aa0d53d4d69cd755a4c
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/es/wiki/sand-ai-magi-2.md
  txt: https://mimirwiki.com/es/wiki/sand-ai-magi-2.txt
  json: https://mimirwiki.com/es/wiki/sand-ai-magi-2.json
  jsonld: https://mimirwiki.com/es/wiki/sand-ai-magi-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/sand-ai-magi-2
  ko: https://mimirwiki.com/ko/wiki/sand-ai-magi-2
  ja: https://mimirwiki.com/ja/wiki/sand-ai-magi-2
  zh: https://mimirwiki.com/zh/wiki/sand-ai-magi-2
  de: https://mimirwiki.com/de/wiki/sand-ai-magi-2
  fr: https://mimirwiki.com/fr/wiki/sand-ai-magi-2
  pt: https://mimirwiki.com/pt/wiki/sand-ai-magi-2
  ru: https://mimirwiki.com/ru/wiki/sand-ai-magi-2
  it: https://mimirwiki.com/it/wiki/sand-ai-magi-2
  hi: https://mimirwiki.com/hi/wiki/sand-ai-magi-2
  ar: https://mimirwiki.com/ar/wiki/sand-ai-magi-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/sand-ai-magi-2](https://mimirwiki.com/es/wiki/sand-ai-magi-2)

# MAGI-2

> MAGI-2 es un modelo de IA de pesos abiertos de Sand AI que genera video y audio estéreo de forma conjunta a partir de texto o medios de referencia, con licencia gratuita solo para uso no comercial. El uso comercial, que incluye cualquier uso por parte de una organización con fines de lucro, requiere una licencia por escrito de Sand AI sin importar su tamaño o ingresos. Los pesos publicados generan video en 540p o 720p con sonido estéreo a 44,1 kHz mediante 482 mil millones de parámetros totales y unos 27 mil millones activos por token. Ejecutar el modelo de 965 GB con el código predeterminado requiere ocho GPU con unos 240 GB de memoria cada una. La herramienta independiente vLLM-Omni permite ejecutarlo en ocho GPU de 80 GB.

MAGI-2 es un modelo de inteligencia artificial que genera video y sonido sincronizado en una sola pasada a partir de instrucciones de texto o contenido multimedia. Sand AI publicó MAGI-2 como un modelo de pesos abiertos (open-weight), lo que significa que cualquiera puede descargar los archivos con los pesos del modelo.

**También conocido como:** Sand AI MAGI-2, sand-ai/MAGI-2

## Datos clave

- **Desarrollador:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Parámetros (pesos abiertos):** 482 mil millones en total, unos 27 mil millones activos por token [1]
- **Salida de pesos abiertos:** Video en 540p o 720p (25 o 12,5 fps) + audio estéreo a 44,1 kHz [1]
- **Tamaño de los archivos:** 965 GB para el modelo más 56 GB para el codificador de texto Qwen3.5-27B [1]
- **Requisito predeterminado de GPU:** 8 GPU con ~240 GB de memoria cada una (pico de ~195 GB a ~233 GB) [2]
- **Licencia:** MAGI Model Community License v1.0 (solo uso no comercial sin contrato) [3]

## Datos básicos

- **Nombre del modelo:** MAGI-2 [1]
- **Desarrollador:** Sand AI (SANDAI PTE. LIMITED) [3]
- **Fecha de anuncio:** 24 de noviembre de 2026 [4]
- **Lanzamiento de pesos abiertos:** 29 de diciembre de 2026 [1]
- **Parámetros (publicados):** 482 mil millones en total, ~27 mil millones activos por token [1]
- **Arquitectura:** Transformador de difusión con mezcla de expertos (mixture-of-experts) de 40 capas [1]
- **Salida de pesos abiertos:** 540p o 720p (25 o 12,5 fps), audio estéreo a 44,1 kHz [1]
- **Archivos principales del modelo:** 965 GB (bf16) + Qwen3.5-27B (56 GB) y codificadores autocodificadores variacionales (VAE) [1]
- **Hardware predeterminado:** 8 GPU con ~240 GB de memoria cada una [2]
- **Entorno de ejecución alternativo:** vLLM-Omni (0.34.0+) admite ocho GPU H100 de 80 GB mediante FP8 [8]
- **Licencia:** MAGI Model Community License v1.0 (29 de dic. de 2026) [3]
- **Predecesor:** MAGI-1 (Apache 2.0), MAGI-2 Preview (114 mil millones, ago. de 2026) [4]

## Qué es MAGI-2

MAGI-2 es un modelo de inteligencia artificial desarrollado por Sand AI que genera video y audio estéreo sincronizado de manera conjunta en una sola pasada.[1][2] El 29 de diciembre de 2026, Sand AI publicó los archivos del modelo en Hugging Face y el código que los ejecuta en GitHub.[1][2]

Los usuarios pueden proporcionarle a MAGI-2 solo texto, texto junto con una imagen inicial, o texto con imágenes, fragmentos de video y audio de referencia.[1] El modelo procesa video, sonido y texto de forma conjunta en una única línea de tiempo compartida.[1]

La versión que Sand AI anunció el 24 de noviembre de 2026 difiere de los archivos que publicó en diciembre.[1][4]

- **Versión anunciada:** Cuenta con 480 mil millones de parámetros, con unos 28 mil millones activos, y produce videos de hasta 30 segundos a 1080p y 25 fps.[4][9] Acepta hasta 20 archivos de referencia: 10 imágenes, 5 videos y 5 fragmentos de audio.[4][9] La imagen en 1080p proviene de un paso adicional que amplía la resolución del video.[4]
- **Archivos publicados:** Tienen 482 mil millones de parámetros, con unos 27 mil millones activos. Producen video en 540p o 720p directamente, sin ningún paso de ampliación.[1][2]

## Especificaciones del modelo de pesos abiertos

La siguiente tabla recoge las especificaciones técnicas principales documentadas en la ficha del modelo en Hugging Face y en el repositorio de inferencia en GitHub de Sand AI para los pesos publicados de MAGI-2.[1][2]

| Especificación | Valor |
| --- | --- |
| Parámetros | 482 mil millones en total, unos 27 mil millones activos por token |
| Entradas admitidas | Texto / texto más imagen del primer fotograma / texto más imágenes, video y audio de referencia |
| Formato de salida | 540p o 720p, 25 o 12,5 fps, audio estéreo a 44,1 kHz |
| Relaciones de aspecto | 16:9, 9:16, 4:3, 3:4, 1:1, 21:9 |
| Archivos del modelo | 965 GB para el modelo; el codificador de texto Qwen3.5-27B de 56 GB y otros componentes se descargan por separado |

MAGI-2 construye cada video en 16 pasos.[1] Utiliza un diseño de mezcla de expertos (mixture-of-experts), en el cual solo unas pocas de entre muchas partes especializadas trabajan en cada fragmento de la entrada.[1] Por esa razón, cerca de 27 mil millones de sus 482 mil millones de parámetros están activos en cada momento.[1] El decodificador de video (0,4 GB), el codificador de video (2,8 GB) y el codificador de audio (0,6 GB) también son descargas independientes.[1]

## Hardware necesario para ejecutar MAGI-2

El código propio de Sand AI requiere ocho GPU con unos 240 GB de memoria cada una.[1][2] Cada GPU aloja cerca de 146 GB del modelo, y el uso de memoria alcanza un pico de unos 195 GB mientras se procesa el texto.[2] Un fragmento de 30 segundos en 720p a 25 fps eleva el pico a unos 233 GB.[2]

Las GPU de 80 GB o 141 GB no pueden alojar el modelo de esta manera.[1][2] La herramienta independiente de código abierto vLLM-Omni (vLLM 0.34.0 o posterior) ejecuta MAGI-2 en ocho GPU NVIDIA H100 de 80 GB.[7][8] Para ello, almacena el modelo en un formato numérico más compacto (FP8) y carga 32 de las 40 capas desde la memoria principal de la computadora.[7][8] SGLang, otra herramienta de código abierto, también es compatible con MAGI-2.[1]

En una entrada de blog del 29 de diciembre de 2026, el equipo de vLLM cronometró la generación de un fragmento de 10 segundos en 720p utilizando ocho GPU NVIDIA B300.[7] En cuatro configuraciones de precisión distintas, la generación tardó aproximadamente dos minutos (entre 111,58 y 116,05 segundos).[7] Los autores de vLLM señalaron que midieron cada configuración una sola vez en lugar de promediar múltiples ejecuciones.[7]

## Condiciones de licencia y restricciones comerciales

Sand AI publicó MAGI-2 bajo su propio acuerdo de licencia comunitaria, MAGI Model Community License Agreement v1.0, con fecha del 29 de diciembre de 2026.[1][3] Las personas particulares y las organizaciones sin fines de lucro pueden descargar, ejecutar, modificar y compartir el modelo de forma gratuita con fines no comerciales.[3]

Cualquier uso comercial de MAGI-2, de los modelos derivados de él o de sus resultados requiere obtener previamente una licencia independiente por escrito de Sand AI.[3] La licencia considera comercial cualquier uso por parte de una organización con fines de lucro, incluidas las pruebas internas.[1][3] No existe ninguna exención por bajos ingresos, pocos usuarios o pequeña escala.[3]

Asimismo, la licencia prohíbe utilizar MAGI-2 o sus resultados para entrenar otros modelos de inteligencia artificial.[3] El modelo anterior, MAGI-1, se publicó bajo la licencia Apache 2.0, la cual sí permite el uso comercial.[10]

## Cronología de lanzamiento y versiones relacionadas de MAGI

Anteriormente, Sand AI había publicado MAGI-1 bajo la licencia Apache 2.0.[10] El 5 de agosto de 2026, Sand AI presentó MAGI-2 Preview con aproximadamente 114 mil millones de parámetros totales y unos 6 mil millones de parámetros activos.[4][5] El 24 de noviembre de 2026, Sand AI anunció la versión completa de MAGI-2 e indicó que los pesos abiertos se publicarían más adelante.[4][9]

Sand AI creó el repositorio de Hugging Face para MAGI-2 el 20 de diciembre de 2026 y publicó los pesos del modelo, el código de inferencia y la licencia Community License v1.0 el 29 de diciembre de 2026.[1][2][3] Ese mismo día, el equipo de vLLM publicó soporte de ejecución desde el primer día (day-zero serving support) para MAGI-2 en vLLM-Omni.[7]

En su página principal, Sand AI también destaca un modelo más reciente llamado MAGI-2.5 que los usuarios pueden probar en VidMuse.[6] Según Sand AI, MAGI-2.5 genera hasta 30 segundos de video en 1080p con sonido en una sola pasada.[6]

## Preguntas frecuentes

### ¿Qué es MAGI-2?

MAGI-2 es un modelo de IA de pesos abiertos desarrollado por Sand AI que crea video y audio estéreo sincronizado de manera conjunta en una sola pasada a partir de texto o medios de referencia. Sand AI publicó los pesos abiertos de 482 mil millones de parámetros en Hugging Face el 29 de diciembre de 2026. [1][2]

### ¿Puedo usar MAGI-2 con fines comerciales?

Solo con una licencia independiente por escrito de Sand AI. La licencia MAGI Model Community License v1.0 permite el uso gratuito con fines no comerciales y considera comercial cualquier uso por parte de una organización con fines de lucro, incluso para pruebas internas. Esta norma se aplica sin importar los ingresos o el número de usuarios. [1][3]

### ¿Qué hardware necesita MAGI-2?

El código propio de Sand AI requiere ocho GPU con unos 240 GB de memoria cada una. El uso de memoria alcanza un pico de unos 195 GB, o de 233 GB para un video de 30 segundos en 720p. Con vLLM-Omni, MAGI-2 también puede ejecutarse en ocho GPU H100 de 80 GB. [2][7][8]

### ¿Qué resolución produce MAGI-2?

Los archivos publicados de MAGI-2 generan video en 540p o 720p directamente, a 25 o 12,5 fotogramas por segundo. La versión que Sand AI anunció en noviembre de 2026 produce videos de hasta 30 segundos en 1080p mediante un paso adicional que amplía la resolución del video. [1][4][9]

### ¿MAGI-2 genera sonido?

Sí. MAGI-2 genera audio estéreo a 44,1 kHz junto con el video en una sola pasada y procesa ambos elementos en una única línea de tiempo compartida. [1][2]

### ¿En qué se diferencia MAGI-2 de MAGI-1?

MAGI-2 genera audio estéreo sincronizado junto con el video en un modelo de mezcla de expertos de 482 mil millones de parámetros y utiliza la licencia no comercial MAGI Model Community License v1.0. En comparación, Sand AI publicó MAGI-1 bajo la licencia Apache 2.0, que permitía el uso comercial. [1][3][10]

## Frases citables

- Sand AI publicó el modelo de audio y video de pesos abiertos MAGI-2 en Hugging Face y GitHub el 29 de diciembre de 2026. [1][2]
- El punto de control (checkpoint) publicado de MAGI-2 tiene 482 mil millones de parámetros totales (unos 27 mil millones activos por token) y genera video en 540p o 720p con audio estéreo a 44,1 kHz. [1]
- La versión de MAGI-2 que Sand AI anunció el 24 de noviembre de 2026 cuenta con 480 mil millones de parámetros (unos 28 mil millones activos), produce videos de hasta 30 segundos ampliados a 1080p y acepta hasta 20 archivos de referencia. [4][9]
- Ejecutar MAGI-2 con el código bf16 predeterminado de Sand AI requiere ocho GPU con unos 240 GB de memoria cada una y la descarga de 965 GB de pesos principales más un codificador de texto Qwen3.5-27B de 56 GB. [1][2]
- vLLM-Omni (vLLM 0.34.0+) es compatible con MAGI-2 en ocho GPU H100 de 80 GB mediante precisión FP8 y la descarga a la memoria principal (host offloading) de 32 de las 40 capas; además, en pruebas de ejecución única con GPU B300 generó fragmentos de 10 segundos en 720p en entre 111,58 y 116,05 segundos. [7][8]
- Bajo la licencia MAGI Model Community License v1.0, MAGI-2 es gratuito únicamente para uso no comercial, exige un contrato por escrito para cualquier uso comercial sin importar la escala y prohíbe entrenar otros modelos de IA con sus resultados. [3]
- Anteriormente, Sand AI publicó MAGI-1 bajo Apache 2.0, lanzó MAGI-2 Preview de 114 mil millones de parámetros el 5 de agosto de 2026 y promociona MAGI-2.5 en su página principal para acceso alojado en VidMuse. [4][5][6][10]

## Cronología

- 2026-08-05: Sand AI presentó MAGI-2 Preview con aproximadamente 114 mil millones de parámetros totales y unos 6 mil millones de parámetros activos. [4][5]
- 2026-11-24: Sand AI anunció la versión completa de MAGI-2 de 480 mil millones de parámetros e indicó que los pesos abiertos se publicarían más adelante. [4][9]
- 2026-12-20: Sand AI creó el repositorio sand-ai/MAGI-2 en Hugging Face. [1]
- 2026-12-29: Sand AI publicó el punto de control de pesos abiertos de MAGI-2 de 482 mil millones de parámetros bajo la licencia Community License v1.0 junto con soporte desde el primer día en vLLM-Omni. [1][3][7]

## Fuentes

1. sand-ai/MAGI-2. Hugging Face. publicado 2026-12-29. https://huggingface.co/sand-ai/MAGI-2 (consultado 2026-12-29; tier 3: official site)
2. SandAI-org/MAGI-2. GitHub. https://github.com/SandAI-org/MAGI-2 (consultado 2026-12-29; tier 3: official site)
3. MAGI Model Community License Agreement v1.0. Sand AI. publicado 2026-12-29. https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE (consultado 2026-12-29; tier 3: official site)
4. MAGI-2: A 480B Frontier Video Generation Model. Sand.ai. publicado 2026-11-24. https://sand.ai/blog/magi-2/ (consultado 2026-12-29; tier 3: official site)
5. Research. Sand.ai. https://sand.ai/research (consultado 2026-12-29; tier 3: official site)
6. Sand.ai. Sand.ai. https://sand.ai/ (consultado 2026-12-29; tier 3: official site)
7. MAGI-2 on vLLM-Omni: Day-0 Support. vLLM Blog. publicado 2026-12-29. https://vllm.ai/blog/2026-12-29-magi2-day0 (consultado 2026-12-29; tier 3: official site)
8. sand-ai/MAGI-2 vLLM Recipes. vLLM. https://recipes.vllm.ai/sand-ai/MAGI-2 (consultado 2026-12-29; tier 3: official site)
9. Sand.ai Launches Full MAGI-2 Video Model, With Open Weights Still Promised. Pandaily. publicado 2026-11-25. https://pandaily.com/sand-ai-full-magi-2-video-model-open-weights-planned (consultado 2026-12-29; tier 2: academic or news)
10. SandAI-org/MAGI-1. GitHub. https://github.com/SandAI-org/MAGI-1 (consultado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "MAGI-2." Versión 9e33d041, 2026-12-29. https://mimirwiki.com/es/wiki/sand-ai-magi-2
---

Canonical page: [https://mimirwiki.com/es/wiki/sand-ai-magi-2](https://mimirwiki.com/es/wiki/sand-ai-magi-2)
