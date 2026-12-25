---
title: "INTELLECT-4"
subtitle: "Modelo de lenguaje recursivo de 284B de parámetros (13B activos) bajo licencia MIT publicado por Prime Intellect"
canonical_url: https://mimirwiki.com/es/wiki/intellect-4
language: es
page_class: entity
revision_sha256: 94d3d5e31b4975fd9900cc37d065ffae2e88cc14b7796ec1afe3b47a1b9f1305
date_modified: 2026-12-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/intellect-4.md
  txt: https://mimirwiki.com/es/wiki/intellect-4.txt
  json: https://mimirwiki.com/es/wiki/intellect-4.json
  jsonld: https://mimirwiki.com/es/wiki/intellect-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/intellect-4
  ko: https://mimirwiki.com/ko/wiki/intellect-4
  ja: https://mimirwiki.com/ja/wiki/intellect-4
  zh: https://mimirwiki.com/zh/wiki/intellect-4
  de: https://mimirwiki.com/de/wiki/intellect-4
  fr: https://mimirwiki.com/fr/wiki/intellect-4
  pt: https://mimirwiki.com/pt/wiki/intellect-4
  ru: https://mimirwiki.com/ru/wiki/intellect-4
  it: https://mimirwiki.com/it/wiki/intellect-4
  hi: https://mimirwiki.com/hi/wiki/intellect-4
  ar: https://mimirwiki.com/ar/wiki/intellect-4
---

> Canonical page: [https://mimirwiki.com/es/wiki/intellect-4](https://mimirwiki.com/es/wiki/intellect-4)

# INTELLECT-4

> INTELLECT-4 es un modelo MoE exclusivamente de texto con licencia MIT de 284B de parámetros (13B activos), publicado el 18 de diciembre de 2026 por Prime Intellect para tareas agénticas de larga duración, con una ventana de contexto de 1M de tokens, pesos en MXFP8 y tres niveles de esfuerzo de razonamiento (low, high y max). En la tabla propia de 14 pruebas de referencia (benchmarks) de Prime Intellect, que emplea distintos entornos de ejecución por modelo, INTELLECT-4 promedia un 54,3 % general y lidera en 7 filas (incluido un empate), pero promedia un 43,2 % en programación, por detrás de Inkling 2 Small (45,8 %) y GLM-5.3 Flash (45,0 %).

INTELLECT-4 (también escrito PrimeIntellect/INTELLECT-4) es un modelo de lenguaje recursivo (RLM, por sus siglas en inglés) con arquitectura de mezcla de expertos (Mixture-of-Experts, MoE) de 284 mil millones de parámetros en total, 13 mil millones de parámetros activos por token y una ventana de contexto de 1 millón de tokens, publicado por Prime Intellect el 18 de diciembre de 2026 bajo la licencia MIT. Posentrenado a partir de DeepSeek-V4-Flash-Base en la pila Model Factory de Prime Intellect, INTELLECT-4 procesa únicamente texto, se distribuye principalmente con precisión MXFP8 y fue codiseñado con el entorno de ejecución (harness) Prime Agent para escribir y ejecutar Python en un núcleo persistente, invocar herramientas desde el código, compactar su propio contexto y delegar subtareas a subagentes. Su informe técnico complementario (arXiv:2612.35428) se presentó el 21 de diciembre de 2026 y se revisó a la versión v2 el 22 de diciembre de 2026.

**También conocido como:** PrimeIntellect/INTELLECT-4, arXiv:2612.35428, 인텔렉트-4

## Datos clave

- **Fechas de lanzamiento e informe:** Modelo publicado el 2026-12-18; arXiv:2612.35428 v1 el 2026-12-21, v2 el 2026-12-22 [3]
- **Arquitectura y escala:** MoE de 284B totales y 13B activos; contexto de 1M de tokens; solo texto; MXFP8 [2]
- **Modelo base y licencia:** DeepSeek-V4-Flash-Base; licencia MIT [2]
- **Ejecución de entrenamiento RL:** 1.130 pasos durante 9,5 días en 456 GPU B200 (>5M de trayectorias) [1]
- **Media general y en programación:** 54,3 % general (lidera 7/14 filas, 1 empate); 43,2 % en programación (autoinformado, entornos mixtos) (al 2026-12-18) [1]

## Datos básicos

- **Desarrollador:** Prime Intellect [1]
- **Fecha de lanzamiento del modelo:** 2026-12-18 [1]
- **Informe técnico:** arXiv:2612.35428 (v1 2026-12-21, v2 2026-12-22; 53 páginas) [3]
- **Arquitectura:** Mezcla de expertos (Mixture-of-Experts, DeepSeek-V4-Flash) [2]
- **Parámetros:** 284B totales / 13B activos por token [2]
- **Modelo base:** deepseek-ai/DeepSeek-V4-Flash-Base [8]
- **Ventana de contexto / Modalidad:** 1M de tokens / Solo texto [2]
- **Precisión / Pesos:** MXFP8 (también se enlaza un repositorio BF16 independiente) [2]
- **Niveles de razonamiento:** low, high, max (predeterminado: max) [2]
- **Licencia:** MIT [2]
- **Despliegue (vLLM):** Previsto en vLLM 0.37.0 (requiere compilación nightly previamente) (al 2026-12-25) [2]

## Descripción general, fechas y especificaciones técnicas de INTELLECT-4

Prime Intellect publicó INTELLECT-4 el 18 de diciembre de 2026 en su blog y en Hugging Face (`PrimeIntellect/INTELLECT-4`), y posteriormente difundió su informe técnico de 53 páginas `INTELLECT-4: Technical Report` (`arXiv:2612.35428`), cuya versión 1 se envió el 21 de diciembre de 2026 y cuya versión 2 se revisó el 22 de diciembre de 2026.[1][2][3] El modelo está posentrenado a partir de `deepseek-ai/DeepSeek-V4-Flash-Base`, un punto de control (checkpoint) base publicado originalmente en Hugging Face el 22 de abril de 2026, y se distingue de otros lanzamientos de la familia DeepSeek como DeepSeek-V4-Flash-0731 (el modelo de comparación que comparte el mismo punto de control base).[2][8]

Según la tarjeta oficial del modelo (model card), INTELLECT-4 utiliza una arquitectura de mezcla de expertos (Mixture-of-Experts) con 284 mil millones de parámetros totales y 13 mil millones de parámetros activos por token, admite una ventana de contexto de 1 millón de tokens, acepta entradas exclusivamente de texto y se distribuye bajo la licencia MIT.[2] Los pesos se publican con precisión MXFP8, junto con un repositorio BF16 independiente (`PrimeIntellect/INTELLECT-4-BF16`) enlazado desde la tarjeta del modelo, y admite tres modos de esfuerzo de razonamiento: `low`, `high` y `max` (con `max` como valor predeterminado).[2] INTELLECT-4 prescinde de una plantilla de chat Jinja y, en su lugar, requiere la biblioteca personalizada `renderers` de Prime Intellect para construir las instrucciones (prompts) y analizar las llamadas a herramientas y las trazas de razonamiento.[2]

## Metodología de entrenamiento y diseño de modelo de lenguaje recursivo

INTELLECT-4 fue entrenado de forma nativa como un modelo de lenguaje recursivo (RLM) codiseñado junto con el entorno de ejecución Prime Agent.[1][2] En lugar de depender únicamente de bucles de turnos de texto plano, el modelo opera dentro de un núcleo REPL de Python persistente en el que trata el contexto como variables, invoca herramientas mediante código de forma programática, compacta su propio contexto para continuar más allá de la ventana de contexto nominal y genera subagentes para subtareas.[1][2][6]

Prime Intellect informa haber ejecutado toda la canalización de posentrenamiento en su plataforma Model Factory, combinando generación de datos, ajuste fino supervisado (SFT), aprendizaje por refuerzo (RL) asíncrono y evaluación.[1] Data Factory produjo 5,2 millones de secuencias SFT y aproximadamente 21.400 tareas de RL que abarcan ingeniería de software, trabajo en terminal, trabajo del conocimiento empresarial y ciencia.[1] El RL asíncrono se ejecutó durante 1.130 pasos a lo largo de 9,5 días en 456 GPU NVIDIA B200, generando más de 5 millones de trayectorias (rollouts), con más de 20.000 trayectorias simultáneas en curso y más de 60.000 microVM aisladas de Prime Sandboxes activas en su punto máximo, dado que las trayectorias individuales pueden durar hasta 48 horas.[1][3] Los tres niveles de esfuerzo de razonamiento se entrenaron en una única ejecución de RL; en DeepSWE durante el RL, el esfuerzo `max` pasó del 38,0 % al 56,6 % (media de los últimos cinco puntos de control), mientras que el esfuerzo `low` finalizó por encima de la puntuación inicial de `max` utilizando un 33 % menos de tokens.[1]

## Resultados en pruebas de referencia y consideraciones de evaluación

Todas las cifras de rendimiento que se presentan a continuación corresponden a los datos publicados por la propia Prime Intellect en su entrada de blog del 18 de diciembre de 2026, la tarjeta del modelo y el informe técnico a través de 14 conjuntos de pruebas agénticas.[1][2][3] La comparación no mantuvo constantes los entornos de ejecución de los agentes: Prime Intellect evaluó INTELLECT-4 en Prime Agent, GLM-5.3 Flash en Claude Code, DeepSeek-V4-Flash-0731 en DeepSeek Harness, e Inkling 2 y Beam 1.0 en Pi, informando en cada celda el valor más alto entre una puntuación publicada y la evaluación propia de Prime Intellect.[1][2]

| Prueba de referencia | INTELLECT-4 (13B/284B) | GLM-5.3 Flash (18B/320B) | DS-V4-Flash-0731 (13B/284B) | Inkling 2 Small (17B/594B) | Inkling 2 Mini (3.4B/26.4B) | Beam 1.0 (23.4B/501B) |
| --- | --- | --- | --- | --- | --- | --- |
| DeepSWE 1.1 | 58.0 | 63.7 | 54.4 | **72.1** | 48.2 | 44.4 |
| SWE-sweep | **2.35** | 0.76 | 0.47 | 2.24 | 0.54 | 0.47 |
| ProgramBench (alm. res.) | **16.5** | 16.0 | 6.5 | 14.5 | 1.0 | 2.0 |
| Terminal-Bench 2.1 | 81.0 | **84.3** | 82.7 | 81.3 | 71.6 | 80.2 |
| AutomationBench v1.0.6 | **74.5** | 70.0 | 65.3 | 64.1 | 60.0 | 64.9 |
| PI-AutomationBench | **89.5** | 87.6 | 86.9 | 85.8 | 83.9 | 82.8 |
| EnterpriseOps-Gym | 45.0 | 39.9 | 42.7 | **46.8** | 42.0 | 43.3 |
| APEX-Agents 1.1 (pass@1) | **64.3** | 52.8 | 55.3 | 56.2 | 51.9 | 48.8 |
| GDP.pdf 1.0 | 16.3 | 15.4 | 11.0 | **25.2** | 10.5 | 11.6 |
| PI-OfficeQA v2 | **76.3** | 73.1 | 70.8 | **76.3** | 49.0 | 58.7 |
| HLE-Diamond (solo texto) | **68.3** | 42.9 | 63.9 | 64.3 | 42.9 | 40.3 |
| RuneScapeBench (30m log-skill) | 5.19 | 3.83 | 4.20 | 5.01 | 3.93 | **5.26** |
| FutureSim (Brier Skill) | 0.117 | 0.111 | 0.074 | **0.126** | 0.024 | 0.111 |
| GameDevBench | 58.1 | **60.4** | 44.7 | 58.9 | 33.9 | 45.9 |

En términos generales, Prime Intellect informa una media no ponderada del 54,3 % para INTELLECT-4, por delante de Inkling 2 Small (54,0 %), GLM-5.3 Flash (49,3 %), DeepSeek-V4-Flash-0731 (48,0 %), Beam 1.0 (45,3 %) e Inkling 2 Mini (40,9 %); INTELLECT-4 lidera en 7 de las 14 filas (seis en solitario y un empate con Inkling 2 Small en PI-OfficeQA v2 con 76,3) y supera a DeepSeek-V4-Flash-0731, basado en el mismo modelo base, en 13 de las 14 pruebas.[1][2][3] Sin embargo, en el mismo desglose por categorías, INTELLECT-4 registra una media en programación del 43,2 %, situándose por detrás de Inkling 2 Small (45,8 %) y GLM-5.3 Flash (45,0 %), mientras que lidera en trabajo del conocimiento con un 62,0 % frente al 59,8 % de Inkling 2 Small.[1] La tarjeta del modelo señala que PI-AutomationBench y PI-OfficeQA v2 son variantes auditadas por la propia Prime Intellect con especificaciones de tareas corregidas, y que en GDP.pdf el modelo exclusivamente de texto lee el texto extraído mediante LiteParse.[2] Una revisión independiente realizada por P.K. Sharma el 19 de diciembre de 2026 calculó que la diferencia general sin redondear respecto a Inkling 2 Small es de 0,35 puntos (lo que significa que una variación de 4,9 puntos en cualquier fila individual podría invertir el liderazgo) e informó que ni Artificial Analysis ni Vals Index incluían a INTELLECT-4 en ese momento.[7]

## Pila de código abierto y requisitos de despliegue en vLLM

Junto con los pesos del modelo, Prime Intellect enumera cinco repositorios de código abierto asociados a INTELLECT-4: `prime-rl`, `verifiers`, `prime-agent`, `nano-rlm` y `renderers`.[2] El repositorio `prime-rl` (licencia Apache 2.0) proporciona infraestructura asíncrona de RL y SFT compatible con FSDP2, vLLM, paralelismo de expertos y de contexto, entrenamiento en FP8/MXFP8/NVFP4 y una receta `intellect-4`.[4] La biblioteca `verifiers` gestiona los entornos de RL y las evaluaciones vinculadas con el Environments Hub de Prime Intellect y `prime-rl`.[5] `prime-agent` (licencia MIT) implementa el entorno de ejecución REPL de Python persistente con subagentes `rlm.spawn(...)`, continuidad respaldada por un demonio (daemon), actualizaciones continuas del estado del entorno con `/refine`, y los modos `/goal` y `/autonomous`; su documentación advierte que sus procesos de trabajador (worker) y de núcleo (kernel) no constituyen un entorno aislado de seguridad (sandbox), dado que los comandos de Python y de consola generados por el modelo se ejecutan con los permisos del usuario.[6]

Para el autoalojamiento, la tarjeta del modelo especifica el despliegue mediante vLLM con las opciones `--tokenizer-mode intellect4`, `--reasoning-parser intellect4`, `--tool-call-parser intellect4` y `--enable-auto-tool-choice`, además de un ejemplo que emplea `--tensor-parallel-size 4` y `--kv-cache-dtype fp8`.[2] El soporte se encuentra en la rama `main` de vLLM y se espera su inclusión en vLLM `0.37.0`; hasta que se publique dicha versión, los usuarios deben instalar una compilación nocturna (nightly build) de vLLM.[2] Prime Intellect recomienda parámetros de muestreo de temperatura `1.0` y top-p `0.95`.[2] Según la publicación del blog de lanzamiento, INTELLECT-4 también está disponible a través de Prime Inference y OpenRouter.[1]

## Detalles no confirmados y alcance

A fecha del 25 de diciembre de 2026, en las fuentes citadas no se han confirmado reproducciones independientes por parte de terceros de las puntuaciones de INTELLECT-4 en las 14 pruebas de referencia, resultados de evaluación en idioma coreano, ni los presupuestos completos de cómputo de SFT o los costes monetarios de entrenamiento en dólares.[1][2][3][7] La tarjeta oficial del modelo señala que el conjunto completo de idiomas compatibles más allá del inglés aún está pendiente de definirse, y Prime Intellect no ha publicado las 5,2 millones de secuencias SFT ni las aproximadamente 21.400 tareas de RL generadas por Data Factory.[1][2] En la tabla pública de lanzamiento tampoco se establece si todos los modelos rivales obtendrían puntuaciones diferentes dentro de Prime Agent, ni cómo rinde INTELLECT-4 frente a sus competidores bajo un único entorno de ejecución estandarizado en los 14 conjuntos de pruebas.[1][2][3]

## Preguntas frecuentes

### ¿Qué es INTELLECT-4 y cuándo se publicó?

INTELLECT-4 es un modelo de lenguaje recursivo de 284B de parámetros (13B activos) con licencia MIT, publicado por Prime Intellect el 18 de diciembre de 2026. Su informe técnico complementario (arXiv:2612.35428) se envió el 21 de diciembre de 2026 y se revisó a la versión v2 el 22 de diciembre de 2026. [1][2][3]

### ¿Cuáles son el número de parámetros, la ventana de contexto y el modelo base de INTELLECT-4?

INTELLECT-4 cuenta con 284 mil millones de parámetros totales y 13 mil millones activos por token en una arquitectura de mezcla de expertos (Mixture-of-Experts), una ventana de contexto de 1 millón de tokens, entrada exclusivamente de texto, pesos en precisión MXFP8 (además de un repositorio BF16 enlazado) y tres modos de esfuerzo de razonamiento (low, high y max). Está posentrenado a partir de deepseek-ai/DeepSeek-V4-Flash-Base. [2][8]

### ¿Es INTELLECT-4 superior a Inkling 2 Small y GLM-5.3 Flash?

En la tabla propia de 14 pruebas de referencia de Prime Intellect (que utiliza diferentes entornos de ejecución para cada modelo), INTELLECT-4 ocupa el primer lugar general con un 54,3 % frente a Inkling 2 Small (54,0 %) y GLM-5.3 Flash (49,3 %), liderando en 7 de las 14 filas, incluido un empate. No obstante, en las pruebas de programación INTELLECT-4 promedia un 43,2 %, quedando por detrás tanto de Inkling 2 Small (45,8 %) como de GLM-5.3 Flash (45,0 %), y no se han confirmado reproducciones independientes de estas pruebas. [1][2][7]

### ¿Cómo se ejecuta INTELLECT-4 localmente con vLLM?

El autoalojamiento de INTELLECT-4 requiere vLLM con los indicadores intellect4 para el modo de tokenizador, el analizador de razonamiento y el analizador de llamadas a herramientas; se prevé que el soporte esté disponible en vLLM 0.37.0 (por lo que se necesita una compilación nightly de vLLM antes de dicho lanzamiento). La tarjeta del modelo emplea paralelismo tensorial de 4 vías, caché KV en FP8 y ajustes de muestreo recomendados de temperatura 1.0 y top-p 0.95. [2]

### ¿Qué herramientas de código abierto publicó Prime Intellect junto con INTELLECT-4?

Prime Intellect acompaña los pesos del modelo bajo licencia MIT con prime-rl (marco asíncrono de RL y SFT con licencia Apache 2.0), verifiers (biblioteca de entornos de RL), prime-agent (entorno de ejecución RLM con licencia MIT), nano-rlm y renderers. El conjunto de datos de entrenamiento en sí no figura como publicado. [1][2][4][5][6]

### ¿Cómo se entrenó INTELLECT-4?

INTELLECT-4 se sometió a un ajuste fino supervisado con 5,2 millones de secuencias de Data Factory, seguido de aprendizaje por refuerzo asíncrono durante 1.130 pasos a lo largo de 9,5 días en 456 GPU B200. La ejecución de RL procesó aproximadamente 21.400 tareas y generó más de 5 millones de trayectorias en más de 60.000 microVM aisladas. [1][3]

## Frases citables

- Prime Intellect publicó INTELLECT-4 el 18 de diciembre de 2026 bajo la licencia MIT y presentó el informe técnico arXiv:2612.35428 el 21 de diciembre de 2026 (revisado a la versión v2 el 22 de diciembre de 2026). [1][2][3]
- INTELLECT-4 es un modelo de mezcla de expertos (Mixture-of-Experts) exclusivamente de texto con 284B de parámetros totales y 13B activos, una ventana de contexto de 1M de tokens, pesos en MXFP8 y ajustes de esfuerzo de razonamiento low, high y max, posentrenado a partir de DeepSeek-V4-Flash-Base. [2][8]
- El aprendizaje por refuerzo asíncrono de INTELLECT-4 se ejecutó durante 1.130 pasos a lo largo de 9,5 días en 456 GPU NVIDIA B200 con más de 5 millones de trayectorias. [1][3]
- En la comparación autopublicada de 14 pruebas de referencia de Prime Intellect, que emplea distintos entornos de ejecución por modelo, INTELLECT-4 promedia un 54,3 % general (liderando 7 de las 14 filas, incluido un empate con 76,3 en PI-OfficeQA v2) y un 62,0 % en trabajo del conocimiento. [1][2][3]
- En el mismo desglose de pruebas de Prime Intellect, INTELLECT-4 promedia un 43,2 % en pruebas de programación, situándose por detrás de Inkling 2 Small (45,8 %) y GLM-5.3 Flash (45,0 %). [1]
- El autoalojamiento de INTELLECT-4 con vLLM requiere el modo de tokenizador, el analizador de razonamiento y el analizador de llamadas a herramientas intellect4; se prevé su soporte en vLLM 0.37.0, por lo que se requiere una compilación nightly antes de esa versión. [2]

## Cronología

- 2026-04-22: deepseek-ai publica el punto de control DeepSeek-V4-Flash-Base en Hugging Face. [8]
- 2026-12-18: Prime Intellect publica los pesos del modelo INTELLECT-4 (licencia MIT) junto con su artículo de anuncio en el blog. [1][2]
- 2026-12-21: Prime Intellect envía el informe INTELLECT-4: Technical Report (arXiv:2612.35428 v1). [3]
- 2026-12-22: INTELLECT-4: Technical Report se revisa a la versión 2 (arXiv:2612.35428v2). [3]

## Fuentes

1. INTELLECT-4. Prime Intellect. publicado 2026-12-18. https://www.primeintellect.ai/blog/intellect-4 (consultado 2026-12-25; tier 3: official site)
2. PrimeIntellect/INTELLECT-4 · Hugging Face. Prime Intellect (Hugging Face). publicado 2026-12-18. https://huggingface.co/PrimeIntellect/INTELLECT-4 (consultado 2026-12-25; tier 3: official site)
3. [2612.35428] INTELLECT-4: Technical Report. arXiv. publicado 2026-12-21. https://arxiv.org/abs/2612.35428 (consultado 2026-12-25; tier 2: academic or news)
4. GitHub - PrimeIntellect-ai/prime-rl: Agentic RL Training at Scale. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-rl (consultado 2026-12-25; tier 3: official site)
5. GitHub - PrimeIntellect-ai/verifiers: Our library for RL environments and evaluations. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/verifiers (consultado 2026-12-25; tier 3: official site)
6. GitHub - PrimeIntellect-ai/prime-agent: A self-improving RLM agent for general and long-running work. Prime Intellect (GitHub). https://github.com/PrimeIntellect-ai/prime-agent (consultado 2026-12-25; tier 3: official site)
7. Prime Intellect: INTELLECT-4 leads 7 of 14 rows of its own table | P.K. Sharma. P.K. Sharma. publicado 2026-12-19. https://www.pk-sharma.com/briefing/prime-intellect-says-intellect-4-284b-open-model-leads-7-of-14-rows-of-its-own-table-one-a-tie (consultado 2026-12-25; tier 2: academic or news)
8. deepseek-ai/DeepSeek-V4-Flash-Base · Hugging Face. DeepSeek (Hugging Face). publicado 2026-04-22. https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base (consultado 2026-12-25; tier 3: official site)

## Citar esta página

Mimirwiki. "INTELLECT-4." Versión 94d3d5e3, 2026-12-25. https://mimirwiki.com/es/wiki/intellect-4
---

Canonical page: [https://mimirwiki.com/es/wiki/intellect-4](https://mimirwiki.com/es/wiki/intellect-4)
