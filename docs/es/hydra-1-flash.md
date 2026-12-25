---
title: "Hydra 1 Flash (Perplexity)"
subtitle: "Modelo de investigación multiagente MoE de 321B y pesos abiertos posentrenado a partir de GLM-5.3-Flash"
canonical_url: https://mimirwiki.com/es/wiki/hydra-1-flash
language: es
page_class: entity
revision_sha256: 1e61edc6b4e5e7baf6396e13cc53aa26cd150cc167d9192acd2def5839657c7c
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/hydra-1-flash.md
  txt: https://mimirwiki.com/es/wiki/hydra-1-flash.txt
  json: https://mimirwiki.com/es/wiki/hydra-1-flash.json
  jsonld: https://mimirwiki.com/es/wiki/hydra-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/hydra-1-flash
  ko: https://mimirwiki.com/ko/wiki/hydra-1-flash
  ja: https://mimirwiki.com/ja/wiki/hydra-1-flash
  zh: https://mimirwiki.com/zh/wiki/hydra-1-flash
  de: https://mimirwiki.com/de/wiki/hydra-1-flash
  fr: https://mimirwiki.com/fr/wiki/hydra-1-flash
  pt: https://mimirwiki.com/pt/wiki/hydra-1-flash
  ru: https://mimirwiki.com/ru/wiki/hydra-1-flash
  it: https://mimirwiki.com/it/wiki/hydra-1-flash
  hi: https://mimirwiki.com/hi/wiki/hydra-1-flash
  ar: https://mimirwiki.com/ar/wiki/hydra-1-flash
---

> Canonical page: [https://mimirwiki.com/es/wiki/hydra-1-flash](https://mimirwiki.com/es/wiki/hydra-1-flash)

# Hydra 1 Flash (Perplexity)

> Hydra 1 Flash (Perplexity Hydra 1 Flash) es un modelo MoE de investigación de pesos abiertos de 321B de parámetros lanzado por Perplexity el 16 de diciembre de 2026 (licencia MIT), posentrenado desde zai-org/GLM-5.3-Flash con RL multiagente asíncrono. El 21 de diciembre de 2026, Perplexity publicó una prepublicación (arXiv:2612.35149, sin revisión por pares). En pruebas independientes de Vals AI (al 25 de diciembre de 2026), obtuvo 55,77 % (#13 de 54, $0,09/prueba) en Legal Research Bench v2 y 63,52 % (#26 de 60, $0,06/prueba) en Finance Agent v2.1, con contexto de 1M, salida máxima de 33k, $0,15/$0,50 por 1M de tokens de entrada/salida y entrada de solo texto. Sus pesos FP8 suman 328,34 GB en 62 fragmentos safetensors. Las cifras de GB300 y WANDR/DSQA-300/BrowseComp-300 de Perplexity se atribuyen por separado.

Hydra 1 Flash (perplexity-ai/hydra-1-flash) es un modelo de IA de investigación web multiagente de pesos abiertos lanzado por Perplexity el 16 de diciembre de 2026 bajo la licencia MIT. Construido sobre el modelo base de mezcla de expertos (MoE) de 321 mil millones de parámetros zai-org/GLM-5.3-Flash, está posentrenado mediante aprendizaje por refuerzo (RL) asíncrono a gran escala para que los agentes pares puedan buscar en la web en tiempo real, ejecutar código en entornos aislados (sandboxes) y coordinarse mediante mensajería directa entre pares. Perplexity acompañó el lanzamiento con un entorno de ejecución (harness) de código abierto (github.com/perplexityai/hydra) y una prepublicación en arXiv el 21 de diciembre de 2026 (arXiv:2612.35149, previa a la revisión por pares).

**También conocido como:** Perplexity Hydra 1 Flash, hydra-1-flash, perplexity-ai/hydra-1-flash, arXiv:2612.35149

## Datos clave

- **Desarrollador / Lanzamiento:** Perplexity (EE. UU.); lanzado el 16 de diciembre de 2026 [2]
- **Modelo base / Arquitectura:** zai-org/GLM-5.3-Flash (MoE de 321B, 45 capas, 288 expertos enrutados, 8 activos/token) [7]
- **Licencia / Prepublicación:** Licencia MIT (pesos); prepublicación arXiv:2612.35149 (2026-12-21, sin revisión por pares) [1]
- **Puntuaciones independientes (Vals AI):** Legal Research Bench v2: 55,77 % (#13/54); Finance Agent v2.1: 63,52 % (#26/60) (al 2026-12-25) [2]
- **Contexto / Precios / Pesos:** Contexto de 1M, salida máxima de 33k, $0,15/$0,50 por 1M de tokens; 328,34 GB en safetensors FP8 [2]

## Datos básicos

- **Nombre del modelo:** Hydra 1 Flash (perplexity-ai/hydra-1-flash) [5]
- **Desarrollador:** Perplexity [2]
- **Fecha de lanzamiento:** 16 de diciembre de 2026 [2]
- **Modelo base:** zai-org/GLM-5.3-Flash (MoE de 321B) [5]
- **Arquitectura (config.json):** Glm5NextForConditionalGeneration (45 capas, dimensión oculta de 4096, 288 expertos enrutados / 1 compartido, 8 activos) [7]
- **Formato / Tamaño de pesos:** safetensors FP8 (62 fragmentos, 328,34 GB / 305,79 GiB; total del repositorio: 328,37 GB) [7]
- **Licencia:** Licencia MIT (pesos en Hugging Face) [6]
- **Contexto / Salida máxima:** Contexto de 1M (1.048.576 incrustaciones posicionales) / salida de 33k (32.768 en configuración de evaluación) [2]
- **Costo de tokens (Vals AI):** $0,15 de entrada / $0,50 de salida por 1M de tokens [2]
- **Modalidades de entrada (Vals AI):** Solo texto (imagen, video y archivo marcados como no admitidos) [2]
- **Artículo de investigación:** arXiv:2612.35149 (prepublicación, enviado el 2026-12-21) [1]

## Lanzamiento, licencia y estado de la prepublicación

Perplexity lanzó **Hydra 1 Flash** (`perplexity-ai/hydra-1-flash`) el **16 de diciembre de 2026** como un modelo de investigación de pesos abiertos bajo la **Licencia MIT**, verificado en la tarjeta del modelo de Hugging Face y en el archivo `LICENSE`.[2][5][6] El entorno de ejecución de agentes (harness) complementario y la CLI interactiva están publicados en `github.com/perplexityai/hydra`.[4][9] La publicación especializada independiente TMC Insight cubrió el lanzamiento el 17 de diciembre de 2026, destacando el impulso de Perplexity para reducir los costos de investigación multiagente mediante un modelo de pesos abiertos con licencia MIT.[3]

Su artículo técnico complementario, *Hydra: Scaling Multi-Agent Reinforcement Learning for Research* (`arXiv:2612.35149`, escrito por Arnav Gudibande y nueve coautores), fue enviado el **21 de diciembre de 2026**.[1] El documento es una **prepublicación previa a la revisión por pares**, por lo que sus afirmaciones metodológicas internas y hallazgos de investigación se atribuyen a los autores de Perplexity y no a un consenso revisado por pares.[1]

## Modelo base, arquitectura y archivos de pesos en Hugging Face

Las etiquetas de metadatos de Hugging Face confirman que Hydra 1 Flash se deriva de **`zai-org/GLM-5.3-Flash`** (`base_model:quantized:zai-org/GLM-5.3-Flash`, `glm5_next`, `fp8`, `safetensors`).[5][8] Su archivo `config.json` especifica `Glm5NextForConditionalGeneration` con cuantización FP8 (`weight_block_size: [128, 128]`, activaciones dinámicas) y una arquitectura troncal de texto que contiene **45 capas**, dimensión oculta de **4.096**, **288 expertos enrutados** (**8 expertos activos por token** más **1 experto compartido**), `max_position_embeddings: 1,048,576` y un tamaño de vocabulario de `154,880`.[7]

El repositorio de Hugging Face (`74` archivos en total) distribuye **62 archivos de fragmentos `.safetensors` que suman 328.337.455.904 bytes (328,34 GB / 305,79 GiB)** en disco; el tamaño total del repositorio en todos los archivos es de **328.366.460.197 bytes (328,37 GB / 305,82 GiB)**.[7] Los requisitos de VRAM en tiempo de ejecución dependen del marco de servicio, la longitud de la caché KV y el tamaño del lote, y no figuran en los metadatos de los archivos de Hugging Face.

## Escala de entrenamiento y afirmaciones declaradas por Perplexity

Según la entrada del blog de Perplexity y `arXiv:2612.35149`, Hydra entrena equipos de agentes que comparten los mismos pesos de política dentro de entornos aislados (sandboxes) de ejecución de código donde cada agente realiza búsquedas web, analiza las páginas recuperadas y se coordina con sus pares mediante mensajería directa y un espacio de trabajo compartido.[1][4] Para las tareas basadas en tablas, Perplexity afirma que los solucionadores y los evaluadores comparten la misma tabla y que los solucionadores pueden enviar un veredicto explícito de no verificado (`unverified`) para desalentar las conjeturas.[4]

Todas las cifras de cómputo de entrenamiento y pruebas de rendimiento internas a continuación provienen **del propio blog y de la prepublicación de Perplexity**:[1][4]

- **Cómputo y tokens:** Perplexity informa haber entrenado el modelo MoE de 321B en su ejecución final de RL asíncrono en **1.000 GPU NVIDIA GB300 durante aproximadamente cinco días**, utilizando más de **200 mil millones de tokens** en hasta **12.000 entornos aislados concurrentes con acceso a la web en vivo**, **más de 70.000 tareas** y **más de 300.000 despliegues (rollouts) de horizonte largo**; la experimentación total a lo largo de un mes consumió aproximadamente **43 billones de tokens**.[1][4]
- **Pruebas de rendimiento internas:** La prepublicación afirma que Hydra hace avanzar la frontera de Pareto de calidad-costo en **`WANDR`**, **`DSQA-300`** y **`BrowseComp-300`** (señalando que BrowseComp-300 y DSQA-300 quedaron fuera de la mezcla de entrenamiento).[1][4]
- **Afirmación sobre comparación de costos:** El blog de Perplexity (también citado por TMC Insight) afirma que en `WANDR` con un esfuerzo de razonamiento alto, Hydra 1 Flash iguala a Claude Opus 5.5 a menos de una quinta parte del costo total por tarea (contabilizando tokens, búsqueda y recuperación).[3][4]

## Evaluación independiente de Vals AI y especificaciones de la API

A diferencia de los conjuntos de pruebas internos de Perplexity, **Vals AI** registra evaluaciones independientes y especificaciones de precios estandarizadas para Perplexity Hydra 1 Flash (proveedor: Perplexity; `temperature: 1`, `top_p: 1`, `max_output_tokens: 32,768`, `reasoning_effort: high`).[2]

| Métrica / Prueba de rendimiento (Vals AI) | Puntuación / Valor | Posición | Costo por prueba | Latencia |
| --- | --- | --- | --- | --- |
| **Legal Research Bench v2** | 55,77 % (±3,45) | **#13 / 54** | $0,09 | 4m 41s |
| **Finance Agent v2.1** | 63,52 % (±2,05) | **#26 / 60** | $0,06 | 94,47s |
| **Precisión general mostrada** | 59,64 % | N/D | N/D | 3m 8s prom. |
| **Contexto / Salida máxima** | 1M / 33k tokens | N/D | $0,15 ent. / $0,50 sal. (por 1M) | N/D |
| **Modalidades de entrada** | Solo texto | N/D | Imagen, video y archivo no admitidos | N/D |

La prepublicación de Perplexity y TMC Insight señalan que su puntuación en Legal Research Bench v2 lo situó en **primer lugar entre los modelos de pesos abiertos** en dicha prueba sin entrenamiento jurídico especializado.[1][3] Su clasificación general más baja en Finance Agent v2.1 (#26 de 60) indica que el rendimiento varía sustancialmente según el dominio.[2]

## Elementos no confirmados y limitaciones

Al 25 de diciembre de 2026, varios aspectos permanecen sin confirmar en las fuentes citadas:

- **Revisión por pares:** `arXiv:2612.35149` es una prepublicación y no ha pasado por una revisión formal por pares en revistas científicas o conferencias.[1]
- **Reproducción independiente de conjuntos internos:** `WANDR`, `DSQA-300`, `BrowseComp-300` y las cifras de costos de entrenamiento en GB300 no han sido reproducidos de forma independiente por evaluadores externos.[1][4]
- **Requisitos exactos de VRAM local:** Solo se indica directamente el espacio ocupado en disco en Hugging Face (`328,34 GB` distribuidos en 62 fragmentos safetensors FP8); la VRAM de GPU exacta necesaria bajo longitudes específicas de caché KV y concurrencia multiagente no está confirmada.[7]
- **Entradas que no sean de texto:** Vals AI registra la carga de imágenes, videos y archivos como no admitida en el punto de acceso (endpoint) evaluado de Perplexity.[2]

## Preguntas frecuentes

### ¿Qué modelo base y licencia utiliza Perplexity Hydra 1 Flash?

Hydra 1 Flash está posentrenado a partir de zai-org/GLM-5.3-Flash (un modelo MoE de 321B de parámetros) y los pesos del modelo se publican en Hugging Face bajo la licencia MIT, junto con un entorno de ejecución (harness) de investigación de código abierto en GitHub. [5][6][8][9]

### ¿Cuál es el rendimiento de Hydra 1 Flash en pruebas de referencia independientes?

En las evaluaciones independientes de Vals AI, Hydra 1 Flash obtuvo 55,77 % ± 3,45 (#13 de 54, $0,09 por prueba) en Legal Research Bench v2 y 63,52 % ± 2,05 (#26 de 60, $0,06 por prueba) en Finance Agent v2.1. Perplexity y TMC Insight señalan que ocupó el primer puesto entre los modelos de pesos abiertos en Legal Research Bench v2, mientras que su clasificación general en Finance Agent v2.1 fue inferior. [1][2][3]

### ¿Cuánto espacio en disco ocupan los pesos de Hydra 1 Flash?

El punto de control (checkpoint) FP8 en Hugging Face contiene 62 fragmentos safetensors que suman 328,34 GB (305,79 GiB) en disco, o 328,37 GB (305,82 GiB) contando los 74 archivos del repositorio. Los requisitos exactos de VRAM de GPU en tiempo de ejecución dependen de la configuración de servicio y la longitud del contexto, y no se especifican en los metadatos de los archivos. [7]

### ¿Cuáles son la longitud de contexto, los precios y las entradas admitidas de Hydra 1 Flash?

Vals AI indica una ventana de contexto de 1M de tokens, un máximo de 33k tokens de salida (32.768 en la configuración de evaluación), precios de API de $0,15 por cada 1M de tokens de entrada y $0,50 por cada 1M de tokens de salida, y entrada de solo texto (las entradas de imagen, video y archivo figuran como no admitidas). [2]

### ¿El artículo de investigación de Hydra 1 Flash está revisado por pares?

No. arXiv:2612.35149 (enviado el 21 de diciembre de 2026) es una prepublicación previa a la revisión por pares, y las cifras de costos de entrenamiento en GB300 de Perplexity, así como los resultados en WANDR, DSQA-300 y BrowseComp-300, son afirmaciones declaradas por la empresa y no evaluaciones reproducidas de manera independiente. [1][4]

## Frases citables

- Perplexity lanzó Hydra 1 Flash (perplexity-ai/hydra-1-flash) el 16 de diciembre de 2026 bajo la licencia MIT, posentrenado a partir del modelo base MoE de 321B zai-org/GLM-5.3-Flash. [2][5][6][8]
- arXiv:2612.35149 (enviado el 21 de diciembre de 2026) es una prepublicación previa a la revisión por pares. [1]
- Los metadatos de Hugging Face registran 62 fragmentos safetensors FP8 que suman 328,34 GB (305,79 GiB) en disco, con 45 capas, 288 expertos enrutados (8 activos/token) y un valor de max_position_embeddings de 1.048.576. [7]
- Perplexity declara haber entrenado el modelo en 1.000 GPU NVIDIA GB300 durante aproximadamente cinco días (>200 mil millones de tokens de RL; ~43 billones de tokens a lo largo de un mes de experimentos) y haber avanzado la frontera de Pareto en WANDR, DSQA-300 y BrowseComp-300. [1][4]
- En pruebas independientes de Vals AI (al 25 de diciembre de 2026), Hydra 1 Flash obtuvo 55,77 % ± 3,45 (#13/54, $0,09/prueba) en Legal Research Bench v2 y 63,52 % ± 2,05 (#26/60, $0,06/prueba) en Finance Agent v2.1, con contexto de 1M, salida máxima de 33k, $0,15/$0,50 por 1M de tokens y entrada de solo texto. [2]

## Cronología

- 2026-12-16: Perplexity lanzó Hydra 1 Flash (licencia MIT) en Hugging Face junto con el entorno de ejecución (harness) Hydra de código abierto en GitHub. [2][5][9]
- 2026-12-17: TMC Insight publicó una cobertura independiente del sector sobre las afirmaciones de eficiencia de costos de Hydra 1 Flash y su resultado en Legal Research Bench v2. [3]
- 2026-12-21: Investigadores de Perplexity enviaron la prepublicación arXiv:2612.35149 ('Hydra: Scaling Multi-Agent Reinforcement Learning for Research'). [1]

## Fuentes

1. Hydra: Scaling Multi-Agent Reinforcement Learning for Research (arXiv:2612.35149). arXiv. publicado 2026-12-21. https://arxiv.org/abs/2612.35149 (consultado 2026-12-25; tier 2: academic or news)
2. Perplexity Hydra 1 Flash Benchmarks and Cost. Vals AI. publicado 2026-12-16. https://www.vals.ai/models/perplexity_hydra-1-flash (consultado 2026-12-25; tier 2: academic or news)
3. Perplexity Releases Hydra 1 Flash to Cut AI Research Costs. TMC Insight (TMCnet). publicado 2026-12-17. https://insight.tmcnet.com/insight/perplexity-releases-hydra-1-flash-to-cut-ai-research-costs-ba0e05 (consultado 2026-12-25; tier 2: academic or news)
4. Hydra: Multi-agent reinforcement learning for research. Perplexity AI. publicado 2026-12-16. https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research (consultado 2026-12-25; tier 3: official site)
5. perplexity-ai/hydra-1-flash (Model Card). Hugging Face. publicado 2026-12-16. https://huggingface.co/perplexity-ai/hydra-1-flash (consultado 2026-12-25; tier 3: official site)
6. perplexity-ai/hydra-1-flash LICENSE. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/LICENSE (consultado 2026-12-25; tier 3: official site)
7. perplexity-ai/hydra-1-flash config.json. Hugging Face. https://huggingface.co/perplexity-ai/hydra-1-flash/blob/main/config.json (consultado 2026-12-25; tier 3: official site)
8. zai-org/GLM-5.3-Flash (Base Model Card). Hugging Face. https://huggingface.co/zai-org/GLM-5.3-Flash (consultado 2026-12-25; tier 3: official site)
9. perplexityai/hydra (GitHub Repository). GitHub / Perplexity AI. https://github.com/perplexityai/hydra (consultado 2026-12-25; tier 3: official site)

## Citar esta página

Mimirwiki. "Hydra 1 Flash (Perplexity)." Versión 1e61edc6, 2026-12-25. https://mimirwiki.com/es/wiki/hydra-1-flash
---

Canonical page: [https://mimirwiki.com/es/wiki/hydra-1-flash](https://mimirwiki.com/es/wiki/hydra-1-flash)
