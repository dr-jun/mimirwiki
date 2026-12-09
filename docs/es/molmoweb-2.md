---
title: "MolmoWeb 2"
subtitle: "Familia de agentes web visuales con un proceso de entrenamiento abierto, entrenados por Ai2 mediante aprendizaje por refuerzo"
canonical_url: https://mimirwiki.com/es/wiki/molmoweb-2
language: es
page_class: entity
revision_sha256: fb186ecebf67717726b866cb103210c2d03adc4dbae03ce5e0dd2e83c8a5ac6f
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/molmoweb-2.md
  txt: https://mimirwiki.com/es/wiki/molmoweb-2.txt
  json: https://mimirwiki.com/es/wiki/molmoweb-2.json
  jsonld: https://mimirwiki.com/es/wiki/molmoweb-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmoweb-2
  ko: https://mimirwiki.com/ko/wiki/molmoweb-2
  ja: https://mimirwiki.com/ja/wiki/molmoweb-2
  zh: https://mimirwiki.com/zh/wiki/molmoweb-2
  de: https://mimirwiki.com/de/wiki/molmoweb-2
  fr: https://mimirwiki.com/fr/wiki/molmoweb-2
  pt: https://mimirwiki.com/pt/wiki/molmoweb-2
  ru: https://mimirwiki.com/ru/wiki/molmoweb-2
  it: https://mimirwiki.com/it/wiki/molmoweb-2
  hi: https://mimirwiki.com/hi/wiki/molmoweb-2
  ar: https://mimirwiki.com/ar/wiki/molmoweb-2
---

> Canonical page: [https://mimirwiki.com/es/wiki/molmoweb-2](https://mimirwiki.com/es/wiki/molmoweb-2)

# MolmoWeb 2

> MolmoWeb 2 es una familia abierta de agentes web visuales de 4.000, 9.000 y 27.000 millones de parámetros, publicada por el Allen Institute for AI (Ai2) el 2 de diciembre de 2026 con licencia Apache-2.0. Se basa en los modelos multimodales Qwen3.5 y Qwen3.6 y combina dos etapas de ajuste fino supervisado con aprendizaje por refuerzo en sitios web en funcionamiento. Ai2 publicó los pesos, los conjuntos de datos, el código de entrenamiento y las herramientas de evaluación.

MolmoWeb 2 es una familia de agentes web visuales con un proceso de entrenamiento abierto que el Allen Institute for AI (Ai2) publicó el 2 de diciembre de 2026 en versiones de 4.000, 9.000 y 27.000 millones de parámetros. Ante una tarea formulada en lenguaje natural, un agente MolmoWeb 2 observa capturas de pantalla del navegador y genera llamadas estructuradas a herramientas para hacer clic, escribir, desplazarse o navegar.

**También conocido como:** MolmoWeb2, 몰모웹 2

## Datos clave

- **Desarrollador:** Allen Institute for AI (Ai2) [1]
- **Fecha de lanzamiento:** 2026-12-02 [1]
- **Tamaños de los modelos:** 4.000, 9.000 y 27.000 millones de parámetros [2]
- **Licencia:** Apache-2.0 (al 2026-12-07) [3]

## Datos básicos

- **Desarrollador:** Allen Institute for AI (Ai2), con coautores de UW y CMU [2]
- **Fecha de lanzamiento:** 2026-12-02 [1]
- **Predecesor:** MolmoWeb (publicado el 24 de marzo de 2026) [6]
- **Tamaños de los modelos:** 4.000 millones (Qwen3.5-4B), 9.000 millones (Qwen3.5-9B) y 27.000 millones (Qwen3.6-27B) [5]
- **Modalidad de entrada:** Texto de la tarea, últimos 30 pasos en formato de texto y captura de pantalla actual [5]
- **Formato de salida:** Un pensamiento y una llamada a la herramienta computer_use (coordenadas de 0 a 1000) [5]
- **Licencia:** Apache-2.0 (al 2026-12-07) [3]
- **Repositorio:** github.com/allenai/molmoweb [5]

## Descripción general y antecedentes de MolmoWeb 2

El Allen Institute for AI (Ai2) anunció MolmoWeb 2 el 2 de diciembre de 2026 como sucesor de MolmoWeb, el agente web visual abierto presentado el 24 de marzo de 2026, cuyo código completo se publicó el 10 de abril de 2026.[1][6] La primera versión de MolmoWeb se centró en aprender a automatizar el navegador a partir de demostraciones. MolmoWeb 2 incorpora aprendizaje por refuerzo (RL) en sitios web en funcionamiento y amplía el entrenamiento de seguridad, con un proceso de entrenamiento íntegramente abierto.[1][2]

Ai2 publicó con la licencia Apache-2.0 los pesos de los tres tamaños de modelo (4.000, 9.000 y 27.000 millones de parámetros), los puntos de control intermedios de las etapas 1 y 2 en Hugging Face, y los conjuntos de datos de entrenamiento, los procesos de generación de datos, los scripts de entrenamiento y el entorno de evaluación en el repositorio `allenai/molmoweb` de GitHub.[1][3][4][5] El código de MolmoWeb 1 se conserva sin cambios en la etiqueta `v1.0` y en la rama `molmoweb1`.[5]

## Arquitectura, datos y aprendizaje por refuerzo de MolmoWeb 2

Los modelos de MolmoWeb 2 se basan en los modelos multimodales Qwen: MolmoWeb2-4B utiliza Qwen3.5-4B, MolmoWeb2-9B utiliza Qwen3.5-9B y MolmoWeb2-27B utiliza Qwen3.6-27B.[5] En cada paso de la ejecución, el agente recibe la tarea en lenguaje natural, los 30 pasos anteriores en formato de texto y la captura de pantalla actual del navegador. A continuación, genera un pensamiento seguido de una llamada a la herramienta `computer_use`, con coordenadas de clic normalizadas en una escala de 0 a 1000.[5]

El entrenamiento consta de tres etapas: dos de ajuste fino supervisado (SFT), denominadas etapa 1 y etapa 2, y una de aprendizaje por refuerzo asíncrono en sitios web en funcionamiento.[2][5] Los conjuntos de datos publicados para el SFT incluyen MolmoWebMix2 (62.000 trayectorias de navegación que abarcan sitios web poco comunes, tareas que requieren varios sitios y ejemplos de rechazo por motivos de seguridad), MolmoWebMix2-Grounding (71.000 ejemplos de señalamiento y localización de elementos en páginas web) y MolmoWebMix2-VQA (71.000 ejemplos de preguntas y respuestas sobre capturas de pantalla).[5] En el informe técnico, los autores indican que el ciclo asíncrono de RL, combinado con una recompensa que un modelo de lenguaje de gran tamaño (LLM) asigna mediante una sola llamada, se ejecuta aproximadamente tres veces más rápido por paso y explica las mayores mejoras en las pruebas comparativas.[2]

## Pruebas comparativas y condiciones de evaluación de MolmoWeb 2

Las evaluaciones de MolmoWeb 2 publicadas por Ai2 utilizan el entorno Browser Use con un área visible del navegador de 1280 × 720, un máximo de 100 pasos por tarea, una temperatura de muestreo de 0,7 y un valor `top_p` de 0,8. Cada prueba se ejecutó una vez y se calificó tres veces para calcular el promedio.[5] Los autores de Online-Mind2Web y Odysseys calificaron los resultados de MolmoWeb2-27B (RL) en sus respectivas pruebas para las clasificaciones oficiales.[5]

| Modelo (RL) | WebVoyager | Online-Mind2Web | DeepShop | WebTailBench2 (proceso / resultado) | Odysseys (promedio / finalización perfecta) |
| --- | --- | --- | --- | --- | --- |
| MolmoWeb2-4B | 89,1 % | 60,3 % | 62,4 % | 55,3 % / 34,2 % | 55,3 % / 30,5 % |
| MolmoWeb2-9B | 88,5 % | 66,8 % | 65,8 % | 52,7 % / 34,5 % | 63,2 % / 38,5 % |
| MolmoWeb2-27B | 94,2 % | 75,3 % | 68,4 % | 67,2 % / 41,6 % | 73,3 % / 46,0 % |

En el modelo de 27.000 millones de parámetros, el RL elevó la tasa de éxito en Online-Mind2Web del 64,8 % (etapa 2 de SFT) al 75,3 % y la tasa de tareas completadas a la perfección en Odysseys del 37,8 % al 46,0 %.[2][5] Ai2 indica que MolmoWeb2-27B supera en estas pruebas a agentes web anteriores con procesos de entrenamiento abiertos y que sus resultados son competitivos frente a GLM-5.3-Flash, Gemini 2.5 Computer Use, GPT-5.4 y el 44,5 % comunicado para Claude Opus 4.6 en Odysseys. Los documentos del lanzamiento no incluyen una reproducción independiente por terceros en otros sitios web en funcionamiento.[1][2]

## Entrenamiento de seguridad y requisitos de software de MolmoWeb 2

Durante el SFT, MolmoWeb 2 incorpora ejemplos de rechazo para que el agente decline solicitudes perjudiciales, como las que buscan facilitar el fraude o difundir desinformación.[1][2] Según el informe técnico, la incorporación de datos de rechazo elevó la tasa de rechazo de MolmoWeb2-27B en WebTailBench-Refusals del 61,9 % al 95,5 % y su puntuación de seguridad en SafeArena de 38,3 a 55,8.[2]

Para ejecutar localmente el código de `allenai/molmoweb`, se requieren Python 3.10 a 3.12 (`>=3.10,<3.13`), `uv` y Playwright con Chromium para controlar el navegador.[5] Ai2 señala que el modelo se sirve con vLLM en un equipo con GPU. Según la documentación del repositorio, se probó con vLLM 0.19.1 y `transformers` 5.18.0.[5]

## Preguntas frecuentes

### ¿Qué es MolmoWeb 2?

MolmoWeb 2 es una familia de agentes web visuales con un proceso de entrenamiento abierto, publicada por el Allen Institute for AI (Ai2) el 2 de diciembre de 2026 en versiones de 4.000, 9.000 y 27.000 millones de parámetros. Automatiza la navegación web de varios pasos mediante la lectura de capturas de pantalla y la emisión de llamadas estructuradas a herramientas del navegador. [1][3]

### ¿Cómo interactúa MolmoWeb 2 con las páginas web?

En cada paso, MolmoWeb 2 recibe el objetivo en lenguaje natural, los últimos 30 pasos en formato de texto y la captura de pantalla actual del navegador. Luego genera un pensamiento y una llamada a la herramienta computer_use, con coordenadas de pantalla normalizadas de 0 a 1000, para realizar acciones como hacer clic, escribir, desplazarse o visitar direcciones URL. [3][5]

### ¿Qué papel desempeñó el aprendizaje por refuerzo en MolmoWeb 2?

Según el informe técnico de Ai2, el aprendizaje por refuerzo asíncrono en sitios web en funcionamiento, con una recompensa que un LLM asigna mediante una sola llamada, permitió que cada paso del entrenamiento se ejecutara aproximadamente tres veces más rápido. También elevó el resultado de MolmoWeb2-27B del 64,8 % al 75,3 % en Online-Mind2Web y la tasa de finalización perfecta del 37,8 % al 46,0 % en Odysseys. [2]

### ¿Se publicaron con una licencia abierta los pesos y los conjuntos de datos de entrenamiento de MolmoWeb 2?

Sí. Ai2 publicó en Hugging Face y GitHub, con la licencia Apache-2.0, los pesos de los modelos de 4.000, 9.000 y 27.000 millones de parámetros, los puntos de control intermedios del SFT, los conjuntos de datos de entrenamiento (MolmoWebMix2, Grounding y VQA), el código de entrenamiento y el entorno de evaluación. [1][3][4][5]

## Frases citables

- Ai2 publicó MolmoWeb 2 el 2 de diciembre de 2026 en versiones de 4.000, 9.000 y 27.000 millones de parámetros con la licencia Apache-2.0. [1][3]
- MolmoWeb2-4B, MolmoWeb2-9B y MolmoWeb2-27B se basan en Qwen3.5-4B, Qwen3.5-9B y Qwen3.6-27B, respectivamente. [5]
- Ai2 indica que MolmoWeb2-27B (RL) obtiene un 94,2 % en WebVoyager, un 75,3 % en Online-Mind2Web, un 68,4 % en DeepShop y un 46,0 % de tareas completadas a la perfección en Odysseys. [2][5]
- El aprendizaje por refuerzo asíncrono en sitios web en funcionamiento elevó el resultado de MolmoWeb2-27B del 64,8 % al 75,3 % en Online-Mind2Web y la tasa de finalización perfecta del 37,8 % al 46,0 % en Odysseys. [2]
- La incorporación de datos de rechazo durante el SFT elevó la tasa de rechazo de MolmoWeb2-27B en WebTailBench-Refusals del 61,9 % al 95,5 % y su puntuación en SafeArena de 38,3 a 55,8. [2]

## Cronología

- 2026-03-24: Ai2 publica la primera generación de MolmoWeb, un agente web visual abierto. [6]
- 2026-04-10: Ai2 publica el código completo de MolmoWeb 1, la herramienta de anotación y el entorno de evaluación. [6]
- 2026-12-02: Ai2 anuncia MolmoWeb 2 en versiones de 4.000, 9.000 y 27.000 millones de parámetros, junto con el informe técnico, los conjuntos de datos y el código. [1][2][4]
- 2026-12-05: Ai2 actualiza la ficha de MolmoWeb2-4B en Hugging Face con los detalles completos del entrenamiento y la evaluación. [3]

## Fuentes

1. Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. Allen Institute for AI (Ai2). publicado 2026-12-02. https://allenai.org/blog/molmoweb2 (consultado 2026-12-07; tier 3: official site)
2. MolmoWeb2: Advancing Open Visual Web Agents with Reinforcement Learning. Allen Institute for AI (Ai2), University of Washington, Carnegie Mellon University. publicado 2026-12. https://allenai.org/papers/molmoweb2 (consultado 2026-12-07; tier 2: academic or news)
3. allenai/molmoweb2_4B model card. Allen Institute for AI (via Hugging Face). publicado 2026-12-05. https://huggingface.co/allenai/molmoweb2_4B (consultado 2026-12-07; tier 3: official site)
4. MolmoWeb2 Hugging Face model collection. Allen Institute for AI (via Hugging Face). publicado 2026-12-02. https://huggingface.co/collections/allenai/molmoweb2 (consultado 2026-12-07; tier 3: official site)
5. allenai/molmoweb GitHub repository. Allen Institute for AI (via GitHub). https://github.com/allenai/molmoweb (consultado 2026-12-07; tier 3: official site)
6. MolmoWeb: An open agent for automating web tasks. Allen Institute for AI (Ai2). publicado 2026-03-24. https://allenai.org/blog/MolmoWeb (consultado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "MolmoWeb 2." Versión fb186ece, 2026-12-07. https://mimirwiki.com/es/wiki/molmoweb-2
---

Canonical page: [https://mimirwiki.com/es/wiki/molmoweb-2](https://mimirwiki.com/es/wiki/molmoweb-2)
