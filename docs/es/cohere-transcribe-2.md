---
title: "Cohere Transcribe 2"
subtitle: "Familia de modelos de reconocimiento automático del habla de Cohere con pesos abiertos bajo la licencia Apache 2.0 y marcas de tiempo por palabra"
canonical_url: https://mimirwiki.com/es/wiki/cohere-transcribe-2
language: es
page_class: entity
revision_sha256: 1361f23c1e0864fbb27560101c17df6c769973c599ce865e3b0dc2d6f001dec6
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/cohere-transcribe-2.md
  txt: https://mimirwiki.com/es/wiki/cohere-transcribe-2.txt
  json: https://mimirwiki.com/es/wiki/cohere-transcribe-2.json
  jsonld: https://mimirwiki.com/es/wiki/cohere-transcribe-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cohere-transcribe-2
  ko: https://mimirwiki.com/ko/wiki/cohere-transcribe-2
  ja: https://mimirwiki.com/ja/wiki/cohere-transcribe-2
  zh: https://mimirwiki.com/zh/wiki/cohere-transcribe-2
  de: https://mimirwiki.com/de/wiki/cohere-transcribe-2
  fr: https://mimirwiki.com/fr/wiki/cohere-transcribe-2
  pt: https://mimirwiki.com/pt/wiki/cohere-transcribe-2
  ru: https://mimirwiki.com/ru/wiki/cohere-transcribe-2
  it: https://mimirwiki.com/it/wiki/cohere-transcribe-2
  hi: https://mimirwiki.com/hi/wiki/cohere-transcribe-2
  ar: https://mimirwiki.com/ar/wiki/cohere-transcribe-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/cohere-transcribe-2](https://mimirwiki.com/es/wiki/cohere-transcribe-2)

# Cohere Transcribe 2

> Cohere Transcribe 2 es una familia de modelos de reconocimiento del habla publicada el 7 de diciembre de 2026 bajo la licencia Apache 2.0. Incluye una versión de 2.000 millones de parámetros (cohere-transcribe-2.0) y una versión Nano de 450 millones (cohere-transcribe-2.0-nano). Ambas transcriben 14 idiomas, incluido el coreano, generan marcas de tiempo por palabra con una resolución de 10 ms en la misma pasada del codificador y ofrecen modos de transcripción literal y depurada. Cohere informa de una tasa de error de palabras (WER) en inglés del 4,39 % para el modelo base y del 5,22 % para Nano.

Cohere Transcribe 2 es una familia de modelos de reconocimiento automático del habla (ASR) con pesos abiertos que Cohere publicó el 7 de diciembre de 2026 bajo la licencia Apache 2.0. Incluye un modelo base de 2.000 millones de parámetros (cohere-transcribe-2.0) y un modelo compacto de 450 millones (cohere-transcribe-2.0-nano). Ambos admiten 14 idiomas, incluido el coreano, y ofrecen detección automática del idioma y marcas de tiempo por palabra.

**También conocido como:** cohere-transcribe-2.0, Cohere Transcribe 2 Nano, cohere-transcribe-2.0-nano

## Datos clave

- **Fecha de lanzamiento:** 2026-12-07 [1]
- **Tamaños de los modelos:** 2.000 millones de parámetros (base) y 450 millones (Nano) [3]
- **Licencia:** Apache 2.0 [3]
- **Idiomas admitidos:** 14 idiomas (incluido el coreano) [3]
- **WER publicada para el inglés:** 4,39 % (modelo base) / 5,22 % (Nano) [1]

## Datos básicos

- **Desarrollador:** Cohere / Cohere Labs [5]
- **Fecha de lanzamiento:** 2026-12-07 [1]
- **Identificadores de los modelos:** cohere-transcribe-2.0, cohere-transcribe-2.0-nano [3]
- **Número de parámetros:** 2.000 millones (base) y 450 millones (Nano, aproximadamente 500 millones en el resumen del artículo) [3]
- **Licencia:** Apache 2.0 (pesos abiertos y acceso por API) [3]
- **Idiomas:** 14 idiomas (inglés, coreano, japonés, chino mandarín, árabe y otros nueve idiomas europeos o vietnamita) [3]
- **Precisión de las marcas de tiempo:** 10 ms por palabra, sin un alineador independiente [7]
- **Tamaño máximo de archivo en la API:** 25 MB (FLAC, MP3, MPEG, MPGA, OGG, WAV) [3]

## Modelos y licencia de Cohere Transcribe 2

Cohere lanzó Cohere Transcribe 2 el 7 de diciembre de 2026. Publicó los pesos abiertos en Hugging Face bajo la licencia Apache 2.0 y ofreció acceso a través del endpoint Audio Transcriptions de su API alojada, así como despliegues dedicados en Model Vault.[1][3][4][5][6] La familia consta de dos modelos que reciben audio y devuelven texto con el mismo esquema de API. `cohere-transcribe-2.0` (2.000 millones de parámetros) está orientado a la transcripción de alta precisión de reuniones y contenidos multimedia, así como de grabaciones con ruido o captadas a distancia. `cohere-transcribe-2.0-nano` (450 millones de parámetros, redondeados a 500 millones en el resumen del artículo técnico) está pensado para portátiles, teléfonos, dispositivos periféricos y cargas de trabajo de gran volumen.[2][3][7]

## Funciones, idiomas y limitaciones de Cohere Transcribe 2

Cohere Transcribe 2 y Transcribe 2 Nano admiten 14 idiomas: inglés, francés, alemán, italiano, español, portugués, griego, neerlandés, polaco, chino mandarín, japonés, coreano, vietnamita y árabe.[3] La API acepta archivos de audio de hasta 25 MB en los formatos FLAC, MP3, MPEG, MPGA, OGG y WAV.[3]

Con respecto al modelo de primera generación `cohere-transcribe-03-2026`, las novedades incluyen marcas de inicio y fin de cada palabra con una resolución de 10 ms, generadas directamente en la misma pasada del codificador sin un alineador independiente, y detección automática del idioma (`language=auto`). También se puede elegir entre el modo de transcripción literal (`verbatim`), que conserva las disfluencias del habla, y el modo depurado (`clean`), que elimina las muletillas.[2][7] Las cabezas del codificador que generan las marcas de tiempo también permiten realizar el alineamiento forzado de forma independiente.[7] La documentación oficial de Cohere indica que los modelos Cohere Transcribe se centran en la transcripción de voz a texto y carecen de funciones de diarización de hablantes y traducción del habla.[3]

## Resultados de evaluación y rendimiento publicados para Cohere Transcribe 2

Según la entrada de lanzamiento y el informe técnico de Cohere del 7 de diciembre de 2026, `cohere-transcribe-2.0` obtuvo una tasa media de error de palabras (WER) del 4,39 % en siete conjuntos públicos de datos en inglés del Hugging Face Open ASR Leaderboard. Esto supuso una reducción de 1,87 puntos porcentuales (un 30 % menos de errores) respecto a `cohere-transcribe-03-2026`, que obtuvo una WER del 6,26 %.[1][2] Cohere informó de una WER en inglés del 5,22 % para `cohere-transcribe-2.0-nano`, con aproximadamente una cuarta parte de los parámetros.[1][2]

En seis idiomas europeos del Open ASR Leaderboard, Cohere informó de una WER media del 2,55 % para el modelo de 2.000 millones de parámetros y del 3,77 % para Nano. En los 14 idiomas evaluados en FLEURS, el modelo base obtuvo una WER media del 2,99 %.[1] El artículo técnico de Cohere indica que, al procesar tramas de audio empaquetadas en el codificador con vLLM, los modelos alcanzaron un rendimiento de procesamiento entre cuatro y siete veces superior al de otros modelos ASR abiertos que admiten marcas de tiempo por palabra.[7] Como las métricas de evaluación varían entre idiomas, las cifras de WER en inglés no se pueden aplicar directamente a la precisión de las transcripciones en coreano.[1][3]

## Aspectos de Cohere Transcribe 2 pendientes de verificación en diciembre de 2026

Al 8 de diciembre de 2026, todas las métricas publicadas sobre precisión, alineamiento forzado (FA-Bench) y rendimiento de procesamiento en vLLM proceden de los materiales de lanzamiento y del informe técnico de Cohere.[1][7] Sigue pendiente que terceros reproduzcan los resultados de forma independiente, que se confirme la precisión de la transcripción en coreano en condiciones reales de producción con distintos micrófonos y ámbitos de uso, y que se mida la latencia de Transcribe 2 Nano al ejecutarse en modelos concretos de dispositivos de consumo.[1][7]

## Preguntas frecuentes

### ¿En qué se diferencian Cohere Transcribe 2 y Transcribe 2 Nano?

Cohere Transcribe 2 (cohere-transcribe-2.0) tiene 2.000 millones de parámetros y prioriza la máxima precisión, con una WER en inglés del 4,39 % según Cohere. Transcribe 2 Nano (cohere-transcribe-2.0-nano) tiene 450 millones de parámetros y una WER en inglés del 5,22 % según Cohere. Está pensado para portátiles, teléfonos, dispositivos periféricos y cargas de trabajo de gran volumen. Ambos admiten los mismos 14 idiomas y ofrecen las mismas funciones de marcas de tiempo. [1][2][3]

### ¿Cohere Transcribe 2 admite el coreano y las marcas de tiempo por palabra?

Sí. Tanto el modelo de 2.000 millones de parámetros como Nano admiten 14 idiomas, incluido el coreano. Ambos detectan el idioma automáticamente y generan marcas de inicio y fin de cada palabra con una resolución de 10 ms en la misma pasada del codificador. [2][3][7]

### ¿Cohere Transcribe 2 admite la diarización de hablantes o la traducción del habla?

No. Según la documentación oficial de Cohere, sus modelos Transcribe se dedican al reconocimiento automático del habla y carecen de funciones de diarización de hablantes y traducción del habla. [3]

### ¿Se puede alojar Cohere Transcribe 2 en infraestructura propia con una licencia abierta?

Sí. Los pesos de cohere-transcribe-2.0 y cohere-transcribe-2.0-nano se publican en Hugging Face bajo la licencia Apache 2.0. Ambos modelos se pueden servir mediante vLLM y también están disponibles a través de la API alojada de Cohere. [3][5][6][7]

## Frases citables

- El 7 de diciembre de 2026, Cohere publicó cohere-transcribe-2.0 (2.000 millones de parámetros) y cohere-transcribe-2.0-nano (450 millones de parámetros) bajo la licencia Apache 2.0. [1][3][5][6]
- Los dos modelos de Cohere Transcribe 2 admiten 14 idiomas, incluido el coreano, y ofrecen detección automática del idioma, modos de transcripción literal y depurada y marcas de tiempo por palabra con una resolución de 10 ms. [2][3][7]
- Cohere informó de una WER media en siete conjuntos de datos en inglés del 4,39 % para Transcribe 2 y del 5,22 % para Transcribe 2 Nano, frente al 6,26 % de cohere-transcribe-03-2026. [1][2]
- El artículo técnico de Cohere informa de un rendimiento de procesamiento con vLLM entre cuatro y siete veces superior al de otros modelos ASR abiertos con marcas de tiempo por palabra, así como de la capacidad de realizar alineamiento forzado de forma independiente. [7]
- La API Audio Transcriptions de Cohere acepta archivos de hasta 25 MB en los formatos FLAC, MP3, MPEG, MPGA, OGG y WAV. [3]

## Cronología

- 2026-03-01: Cohere publica cohere-transcribe-03-2026, su modelo de reconocimiento del habla de primera generación con 2.000 millones de parámetros. [3]
- 2026-07-01: Cohere publica cohere-transcribe-arabic-07-2026, una versión del modelo de primera generación ajustada para el árabe. [3]
- 2026-12-07: Cohere publica Cohere Transcribe 2 (2.000 millones de parámetros) y Transcribe 2 Nano (450 millones) bajo la licencia Apache 2.0, con marcas de tiempo por palabra y detección automática del idioma, junto con un informe técnico. [1][2][7]

## Fuentes

1. Cohere Transcribe 2: Open-Weight Speech Recognition. Cohere. publicado 2026-12-07. https://cohere.com/blog/transcribe-2 (consultado 2026-12-08; tier 3: official site)
2. Announcing Cohere Transcribe 2 and Transcribe 2 Nano. Cohere Documentation. publicado 2026-12-07. https://docs.cohere.com/v1/changelog/transcribe-2 (consultado 2026-12-08; tier 3: official site)
3. Cohere Transcribe Speech Recognition Models. Cohere Documentation. publicado 2026-12-07. https://docs.cohere.com/v2/docs/transcribe (consultado 2026-12-08; tier 3: official site)
4. An Overview of Cohere's Models. Cohere Documentation. publicado 2026-12-07. https://docs.cohere.com/v2/docs/models (consultado 2026-12-08; tier 3: official site)
5. CohereLabs/cohere-transcribe-2.0 Model Card. Cohere Labs (Hugging Face). publicado 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0 (consultado 2026-12-08; tier 3: official site)
6. CohereLabs/cohere-transcribe-2.0-nano Model Card. Cohere Labs (Hugging Face). publicado 2026-12-07. https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano (consultado 2026-12-08; tier 3: official site)
7. Cohere Transcribe 2.0: robust speech recognition with timestamps. Cohere Research. publicado 2026-12-07. https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07 (consultado 2026-12-08; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Cohere Transcribe 2." Versión 1361f23c, 2026-12-08. https://mimirwiki.com/es/wiki/cohere-transcribe-2
---

Canonical page: [https://mimirwiki.com/es/wiki/cohere-transcribe-2](https://mimirwiki.com/es/wiki/cohere-transcribe-2)
