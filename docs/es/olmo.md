---
title: "Olmo (Open Language Model, OLMo)"
subtitle: "Familia de modelos lingüísticos abiertos del Allen Institute for AI que publica pesos, datos de entrenamiento y código"
canonical_url: https://mimirwiki.com/es/wiki/olmo
language: es
page_class: entity
revision_sha256: 28c7cec51e3ae8157d5e0e42776253bc7c022ef0053ca38f61a3ba435f6543c4
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/olmo.md
  txt: https://mimirwiki.com/es/wiki/olmo.txt
  json: https://mimirwiki.com/es/wiki/olmo.json
  jsonld: https://mimirwiki.com/es/wiki/olmo.jsonld
translations:
  en: https://mimirwiki.com/wiki/olmo
  ko: https://mimirwiki.com/ko/wiki/olmo
  ja: https://mimirwiki.com/ja/wiki/olmo
  zh: https://mimirwiki.com/zh/wiki/olmo
  de: https://mimirwiki.com/de/wiki/olmo
  fr: https://mimirwiki.com/fr/wiki/olmo
  pt: https://mimirwiki.com/pt/wiki/olmo
  ru: https://mimirwiki.com/ru/wiki/olmo
  it: https://mimirwiki.com/it/wiki/olmo
  hi: https://mimirwiki.com/hi/wiki/olmo
  ar: https://mimirwiki.com/ar/wiki/olmo
---

> Canonical page: [https://mimirwiki.com/es/wiki/olmo](https://mimirwiki.com/es/wiki/olmo)

# Olmo (Open Language Model, OLMo)

> Presentada inicialmente en un artículo de investigación de febrero de 2024, la familia Olmo es desarrollada por Ai2 con pesos abiertos, datos de entrenamiento Dolma y código de entrenamiento. El 10 de diciembre de 2026, en NeurIPS, Ai2 y Google Cloud ofrecieron un adelanto de la próxima generación de Olmo, un modelo de mezcla de expertos con 72,6 mil millones de parámetros totales y 4,1 mil millones de parámetros activos, preentrenado con 14 billones de tokens en 17,8 días mediante 3.072 chips Google Cloud TPU v4, con el posentrenamiento en curso y un lanzamiento previsto para principios de 2027.

Olmo (Open Language Model, estilizado originalmente como OLMo) es una familia de modelos lingüísticos abiertos desarrollada por el Allen Institute for AI (Ai2) que publica los pesos del modelo junto con los datos de entrenamiento, el código de entrenamiento y los protocolos de evaluación para respaldar la investigación reproducible de modelos de lenguaje.

**También conocido como:** Olmo, OLMo, Open Language Model

## Datos clave

- **Desarrollador:** Allen Institute for AI (Ai2) [1]
- **Primer artículo:** 1 de febrero de 2024 (arXiv:2402.00838) [4]
- **Arquitectura nueva:** MoE de 72,6B totales / 4,1B activos (al 2026-12-10) [1]
- **Preentrenamiento TPU:** 14T de tokens en 17,8 días (3.072 TPU v4) [1]
- **Lanzamiento previsto:** Principios de 2027 (posentrenamiento en curso) (al 2026-12-13) [1]

## Datos básicos

- **Desarrollador:** Allen Institute for AI (Ai2) [1]
- **Lanzamiento inicial:** Febrero de 2024 (artículo OLMo) [4]
- **Artefactos abiertos:** Pesos, datos Dolma, código de entrenamiento [1]
- **Parámetros nuevos:** 72,6B totales / 4,1B activos por token [1]
- **Hardware de entreno:** 3.072 chips Google Cloud TPU v4 [1]
- **Etapa actual:** Posentrenamiento (meta inicios de 2027) (al 2026-12-13) [1]

## Misión de ciencia abierta y linaje del modelo

El Allen Institute for AI (Ai2) presentó OLMo (Open Language Model) en un artículo del 1 de febrero de 2024 (`arXiv:2402.00838`) para contrarrestar el creciente cierre de los modelos lingüísticos comerciales, publicando los pesos junto con los datos de entrenamiento (Dolma), el código de entrenamiento y los conjuntos de evaluación.[1][3][4] Cada publicación de Olmo desde febrero de 2024 ha incluido esos artefactos para que investigadores externos puedan auditar los datos, reproducir las ejecuciones y estudiar directamente el comportamiento del modelo.[1][3]

Antes de entrenar una nueva generación en TPU, Google Cloud demostró en septiembre de 2026 que podía reproducir el preentrenamiento y el entrenamiento intermedio de Olmo 3 7B en Cloud TPU usando MaxText, igualando los resultados originales de Ai2 en PyTorch y validando la portabilidad de la receta de Olmo.[1][7]

## Arquitectura MoE de próxima generación de diciembre de 2026

El 10 de diciembre de 2026, en NeurIPS en Atlanta, Ai2 y Google Cloud compartieron detalles preliminares de la próxima versión de Olmo.[1][2][6] El modelo emplea una arquitectura de mezcla de expertos (MoE) con 72,6 mil millones de parámetros totales y 4,1 mil millones de parámetros activos por token: cada capa MoE dirige cada token a 8 de 256 expertos enrutados, más un experto compartido que procesa todos los tokens.[1]

Basada en Olmo Hybrid, la arquitectura combina dos mecanismos de atención en una proporción de atención híbrida de 7:1, en la que cada octava capa aplica atención completa sobre los tokens anteriores.[1] En evaluaciones preliminares de Ai2, el modelo preentrenado rindió igual o mejor que Olmo 3 32B utilizando aproximadamente un 70% menos de cómputo de entrenamiento.[1]

## Ejecución de preentrenamiento en Google Cloud TPU v4

Ai2 diseñó la arquitectura del modelo, los datos de entrenamiento Dolma, la receta y las evaluaciones, mientras que Google Cloud suministró el hardware TPU v4 y colaboró en el codiseño consciente del hardware entre JAX, MaxText, Cloud Pathways (controlador único en 768 hosts), kernels personalizados de Pallas y Google Kubernetes Engine (GKE).[1][5]

Mediante un único slice de 3.072 chips Google Cloud TPU v4, el equipo preentrenó el modelo con 14 billones de tokens en 17,8 días (422 horas de reloj).[1] De esas 422 horas, 406,5 horas (96,3%) se destinaron a pasos de entrenamiento, 7,0 horas (1,7%) a guardado de puntos de control y evaluación, y 8,4 horas (2,0%) a la recuperación tras reinicios no planificados, con una utilización máxima de FLOPs del modelo (MFU) cercana al 30%.[1]

## Calendario de lanzamiento y detalles sin confirmar

Ai2 completó el preentrenamiento en noviembre de 2026 e informó el 10 de diciembre de 2026 que el posentrenamiento seguía en curso, con una ventana de lanzamiento prevista para principios de 2027.[1][6]

A fecha de 13 de diciembre de 2026, no se han confirmado el nombre definitivo del modelo de próxima generación, la fecha exacta de publicación ni las puntuaciones de referencia tras finalizar el posentrenamiento, y la cifra de reducción aproximada del 70% en cómputo de entrenamiento refleja la comparación interna preliminar de Ai2 frente a Olmo 3 32B.[1][6]

## Preguntas frecuentes

### ¿Qué distingue a Olmo de los modelos que solo publican pesos abiertos?

Desde su primer lanzamiento en febrero de 2024, la familia Olmo de Ai2 publica no solo los pesos del modelo, sino también los datos de entrenamiento (Dolma), el código de entrenamiento y los protocolos de evaluación, para que los investigadores puedan reproducir y auditar todo el proceso. [1][3][4]

### ¿Cuáles son los recuentos de parámetros del Olmo de próxima generación anunciado en diciembre de 2026?

Es un modelo de mezcla de expertos con 72,6 mil millones de parámetros totales y 4,1 mil millones de parámetros activos por token, que dirige cada token a 8 de 256 expertos enrutados más un experto compartido. [1]

### ¿Cómo se preentrenó el Olmo de próxima generación?

Ai2 y Google Cloud lo preentrenaron con 14 billones de tokens en 17,8 días (422 horas) usando un único slice de 3.072 chips Google Cloud TPU v4 con JAX, MaxText, Cloud Pathways, Pallas y GKE. [1][5]

### ¿Ya se ha publicado el modelo Olmo de próxima generación?

No. A 13 de diciembre de 2026, el posentrenamiento continúa en curso; principios de 2027 es la ventana objetivo de lanzamiento de Ai2, y aún no se han confirmado el nombre definitivo del modelo ni las puntuaciones completas de evaluación. [1][6]

## Frases citables

- Ai2 presentó OLMo por primera vez en un artículo del 1 de febrero de 2024 (arXiv:2402.00838) y ha publicado pesos, datos de entrenamiento Dolma y código de entrenamiento en toda la familia Olmo. [1][3][4]
- El 10 de diciembre de 2026, Ai2 dio a conocer los primeros resultados de preentrenamiento de su modelo de mezcla de expertos Olmo de próxima generación, con 72,6 mil millones de parámetros totales y 4,1 mil millones de parámetros activos por token. [1][2][6]
- El Olmo de próxima generación se preentrenó con 14 billones de tokens en 17,8 días usando 3.072 chips Google Cloud TPU v4 con JAX, MaxText y Cloud Pathways. [1][5]
- En evaluaciones preliminares, Ai2 informó de un rendimiento igual o superior al de Olmo 3 32B usando aproximadamente un 70% menos de cómputo de entrenamiento, mientras el posentrenamiento prosigue hacia una meta de principios de 2027. [1][6]

## Cronología

- 2024-02-01: Ai2 publica el artículo original de OLMo (arXiv:2402.00838), inaugurando su familia de modelos lingüísticos abiertos con pesos, datos y código. [4]
- 2026-09-24: Google Cloud publica un estudio de caso que reproduce el preentrenamiento y el entrenamiento intermedio de Olmo 3 7B en TPU mediante MaxText. [7]
- 2026-12-10: Ai2 y Google Cloud comparten en NeurIPS los primeros resultados del Olmo MoE de próxima generación (72,6B/4,1B) preentrenado con 14 billones de tokens en 3.072 chips TPU v4. [1][2][6]

## Fuentes

1. Training the next Olmo with Google Cloud TPUs. Allen Institute for AI (Ai2). publicado 2026-12-10. https://allenai.org/blog/google-cloud-neurips (consultado 2026-12-13; tier 2: academic or news)
2. Google at NeurIPS 2026 Atlanta. Google Research. https://research.google/conferences-and-events/google-at-neurips-2026-atlanta/ (consultado 2026-12-13; tier 3: official site)
3. Olmo Open Language Models. Allen Institute for AI (Ai2). https://allenai.org/olmo (consultado 2026-12-13; tier 2: academic or news)
4. OLMo: Accelerating the Science of Language Models (arXiv:2402.00838). arXiv (Allen Institute for AI et al.). publicado 2024-02-01. https://arxiv.org/abs/2402.00838 (consultado 2026-12-13; tier 2: academic or news)
5. TPU v4 Architecture Documentation. Google Cloud Documentation. publicado 2026-12-03. https://docs.cloud.google.com/tpu/docs/v4 (consultado 2026-12-13; tier 3: official site)
6. Ai2 discloses next-generation Olmo training on Google Cloud TPUs. Data Phoenix. publicado 2026-12-10. https://dataphoenix.info/news/ai2-olmo-google-cloud-tpu-training-disclosure (consultado 2026-12-13; tier 2: academic or news)
7. Reproducing Olmo 3 7B pre-training in MaxText: Case study of large-scale training on TPUs. Google Developers Blog. publicado 2026-09-24. https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/ (consultado 2026-12-13; tier 3: official site)

## Citar esta página

Mimirwiki. "Olmo (Open Language Model, OLMo)." Versión 28c7cec5, 2026-12-13. https://mimirwiki.com/es/wiki/olmo
---

Canonical page: [https://mimirwiki.com/es/wiki/olmo](https://mimirwiki.com/es/wiki/olmo)
