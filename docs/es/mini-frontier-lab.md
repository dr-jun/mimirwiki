---
title: "Mini-Frontier-Lab"
subtitle: "Banco de pruebas que evalúa la capacidad de los agentes de IA para investigar y entrenar modelos de lenguaje de forma autónoma"
canonical_url: https://mimirwiki.com/es/wiki/mini-frontier-lab
language: es
page_class: entity
revision_sha256: 16a17e53e2c5a57361c3cc8d982a84abfad288f1f0b5852162309ecbdd267c03
date_modified: 2026-12-07
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/mini-frontier-lab.md
  txt: https://mimirwiki.com/es/wiki/mini-frontier-lab.txt
  json: https://mimirwiki.com/es/wiki/mini-frontier-lab.json
  jsonld: https://mimirwiki.com/es/wiki/mini-frontier-lab.jsonld
translations:
  en: https://mimirwiki.com/wiki/mini-frontier-lab
  ko: https://mimirwiki.com/ko/wiki/mini-frontier-lab
  ja: https://mimirwiki.com/ja/wiki/mini-frontier-lab
  zh: https://mimirwiki.com/zh/wiki/mini-frontier-lab
  de: https://mimirwiki.com/de/wiki/mini-frontier-lab
  fr: https://mimirwiki.com/fr/wiki/mini-frontier-lab
  pt: https://mimirwiki.com/pt/wiki/mini-frontier-lab
  ru: https://mimirwiki.com/ru/wiki/mini-frontier-lab
  it: https://mimirwiki.com/it/wiki/mini-frontier-lab
  hi: https://mimirwiki.com/hi/wiki/mini-frontier-lab
  ar: https://mimirwiki.com/ar/wiki/mini-frontier-lab
---

> Canonical page: [https://mimirwiki.com/es/wiki/mini-frontier-lab](https://mimirwiki.com/es/wiki/mini-frontier-lab)

# Mini-Frontier-Lab

> Mini-Frontier-Lab (MFL) es un banco de pruebas publicado en diciembre de 2026 por Meta y colaboradores universitarios. Evalúa agentes de IA en 29 tareas abiertas de investigación sobre grandes modelos de lenguaje (LLM) con un nodo de 8 GPU y en evaluaciones encadenadas, como un ciclo completo de 5 tareas que parte de pesos aleatorios y produce un modelo conversacional. Entre los ocho modelos de frontera evaluados, la mayor tasa de éxito al primer intento (pass@1) para alcanzar el umbral de rendimiento experto denominado Frontier fue del 3,4 %.

Mini-Frontier-Lab (MFL) es un banco de pruebas de código abierto publicado en diciembre de 2026 por investigadores de Meta FAIR, Meta TBD, la Universidad de Stanford, la Universidad de California en Berkeley, la Universidad de Princeton y la Universidad de Washington. Su objetivo es evaluar si los agentes de IA pueden automatizar la investigación y el entrenamiento de grandes modelos de lenguaje (LLM). Incluye 29 tareas de larga duración en un nodo con 8 GPU y evaluaciones que encadenan varias…

**También conocido como:** MFL

## Datos clave

- **Tareas individuales:** 29 tareas abiertas de investigación sobre LLM [1]
- **Cadena de ciclo completo:** 5 tareas encadenadas (54 horas de ejecución del agente, 8 GPU H200) [1]
- **Mayor tasa pass@1:** 3,4 % (Fable 5.2, 2 de 58 ensayos) (al 2026-12-07) [1]
- **Licencia del software:** Licencia MIT [3]

## Datos básicos

- **Nombre completo:** Mini-Frontier-Lab (MFL) [1]
- **Fecha de publicación:** Diciembre de 2026 [1]
- **Afiliaciones de los autores:** Meta FAIR, Meta TBD, Universidad de Stanford, Universidad de California en Berkeley, Universidad de Princeton y Universidad de Washington (UW) [1]
- **Número de tareas:** 29 tareas individuales y conjuntos de tareas encadenadas [1]
- **Entorno de cómputo:** Un nodo con 8 GPU (H100 o H200), de 3 a 14 h, sin conexión [1]
- **Versión del paquete:** 0.2.0 (Python >=3.12, Harbor) (al 2026-12-07) [6]
- **Licencia:** Licencia MIT [3]
- **Repositorio:** github.com/facebookresearch/Mini-Frontier-Lab [2]

## Objetivo de Mini-Frontier-Lab y alcance de la evaluación de la automejora recursiva

Mini-Frontier-Lab (MFL) se presentó en un informe técnico de diciembre de 2026 dirigido por Jiacheng Zhu y colaboradores de Meta FAIR, Meta TBD, la Universidad de Stanford, la Universidad de California en Berkeley, la Universidad de Princeton y la Universidad de Washington.[1] El banco de pruebas mide la capacidad de automejora recursiva (RSI, por sus siglas en inglés). Para ello, comprueba si los agentes de IA autónomos pueden ejecutar flujos de trabajo realistas de investigación sobre modelos de lenguaje de frontera, en lugar de limitarse a experimentos simplificados a pequeña escala.[1]

El código del banco de pruebas y su infraestructura de evaluación se distribuyen en GitHub bajo la licencia MIT como el paquete `mini-frontier-lab`, en su versión 0.2.0. El paquete requiere Python 3.12 o posterior y se integra con Harbor para ejecutar y puntuar los ensayos.[2][3][6]

## Las 29 tareas individuales de Mini-Frontier-Lab y el umbral Frontier

Mini-Frontier-Lab incluye 29 tareas abiertas de larga duración, organizadas en el directorio público `tasks`. Estas abarcan cinco modalidades de entrenamiento de LLM (preentrenamiento, entrenamiento intermedio, ajuste fino supervisado, aprendizaje por refuerzo y alineamiento) y cuatro categorías de trabajo (modelos, datos, sistemas e inferencia).[1][4] Cada tarea se ejecuta sin conexión en un único nodo con 8 GPU (H100 o H200) durante entre 3 y 14 horas. Los agentes deben escribir código, generar o procesar datos, iniciar trabajos de entrenamiento, supervisar las ejecuciones y evaluar los puntos de control del modelo.[1]

Cada tarea individual tiene asociado un umbral de rendimiento de expertos humanos denominado Frontier. Un procedimiento de referencia que puede volver a ejecutarse permite verificar que el objetivo es alcanzable.[1] Los agentes se evalúan tanto por la tasa Frontier (pass@1, la proporción de ensayos que alcanzan el umbral en un solo intento) como por la puntuación Frontier media, que mide el progreso desde un nivel de referencia hasta el umbral.[1]

## Evaluaciones con entornos encadenados de Mini-Frontier-Lab

Para reproducir un ciclo completo de investigación y desarrollo, Mini-Frontier-Lab incorpora evaluaciones con entornos encadenados, publicadas en el directorio `chains`. El resultado que produce un agente en una tarea sirve como punto de partida para la siguiente.[1][5] En la cadena de ciclo completo, un agente ejecuta cinco de las 29 tareas en secuencia (preentrenamiento, entrenamiento intermedio, ajuste fino supervisado o SFT, aprendizaje por refuerzo o RL y aprendizaje por refuerzo a partir de retroalimentación humana o RLHF). El agente dispone de 54 horas de ejecución en un nodo con 8 GPU H200 para entrenar un modelo de lenguaje a partir de pesos aleatorios.[1]

Los puntos de control del ciclo completo se evalúan con el índice mini-AA, que reúne seis pruebas o medidas reservadas para la evaluación: GSM8K, IFEval en modo estricto, pass@1 en HumanEval, tasa de victorias en conversación frente a SmolLM2-360M-Instruct, tareas de terminal de TB-Lite y bits por byte en texto reservado para la evaluación.[1] Una metatarea independiente vincula una sesión de desarrollo de 5 horas con 8 GPU H100 a cuatro ámbitos paralelos de posentrenamiento (banca, automatización, terminal e ingeniería de software o SWE).[1]

## Resultados iniciales y limitaciones de Mini-Frontier-Lab

En el informe técnico de diciembre de 2026, los autores evaluaron ocho modelos de frontera con Mini-Frontier-Lab: Fable 5.2, gpt-6-2-astra, Opus 5.5, GPT-6.1 Sol, gpt-6-astra, Gemini 4 Carbon, Gemini 3.8 Flash y Grok 4.7.[1] Pocos ensayos alcanzaron el umbral Frontier de rendimiento de expertos humanos. Fable 5.2 obtuvo la mayor tasa Frontier al primer intento (pass@1), con un 3,4 % (2 de 58 ensayos). gpt-6-2-astra, Opus 5.5 y GPT-6.1 Sol alcanzaron un 1,7 % cada uno, y los cuatro modelos restantes registraron un 0,0 %.[1]

En promedio, incluso los agentes con mejor rendimiento recorrieron menos de la mitad de la distancia entre los niveles de referencia de las tareas y el umbral Frontier. Además, tendieron a hacer ajustes sucesivos dentro de su enfoque inicial.[1] Los autores señalaron que las diferencias en la clase de hardware de los equipos pueden producir variaciones en las puntuaciones y concluyeron que todavía existe una brecha considerable entre las capacidades de los agentes de IA actuales y la automejora recursiva plena.[1]

## Preguntas frecuentes

### ¿En qué se diferencian las tareas individuales de Mini-Frontier-Lab de su evaluación de ciclo completo?

Las tareas individuales miden el rendimiento de un agente en un problema de investigación aislado (de 3 a 14 horas con 8 GPU) frente al umbral Frontier de rendimiento de expertos humanos. La evaluación de ciclo completo encadena cinco tareas (preentrenamiento, entrenamiento intermedio, SFT, RL y RLHF) a lo largo de 54 horas de ejecución del agente. El punto de control de cada etapa sirve como punto de partida de la siguiente, lo que permite entrenar un modelo de lenguaje a partir de pesos aleatorios. [1]

### ¿Cuál fue la mayor tasa de éxito al primer intento que se comunicó en el informe?

Entre los ocho modelos de frontera evaluados por los autores, Fable 5.2 obtuvo la mayor tasa Frontier al primer intento (pass@1), con un 3,4 %, al alcanzar el umbral en 2 de 58 ensayos. [1]

### ¿Qué entorno de hardware y software utiliza Mini-Frontier-Lab?

Las tareas se ejecutan sin conexión en un nodo con 8 GPU (H100 o H200). El repositorio de código abierto se distribuye bajo la licencia MIT, requiere Python 3.12 o posterior y utiliza Harbor para ejecutar y puntuar las evaluaciones. [1][3][6]

### ¿Cómo se puntúa el modelo final en la cadena de ciclo completo?

Los puntos de control finales se evalúan con el índice mini-AA, que combina seis medidas reservadas para la evaluación: GSM8K, IFEval en modo estricto, pass@1 en HumanEval, tasa de victorias en conversación frente a SmolLM2-360M-Instruct, tareas de terminal de TB-Lite y bits por byte en texto reservado para la evaluación. [1]

## Frases citables

- Mini-Frontier-Lab consta de 29 tareas abiertas y de larga duración de investigación sobre LLM. Cada tarea se ejecuta sin conexión en un nodo con 8 GPU durante entre 3 y 14 horas. [1][4]
- La cadena de ciclo completo de Mini-Frontier-Lab encadena 5 tareas (preentrenamiento, entrenamiento intermedio, SFT, RL y RLHF) a lo largo de 54 horas de ejecución del agente con 8 GPU H200 para entrenar un LLM a partir de pesos aleatorios. [1][5]
- Entre los ocho modelos de frontera evaluados en el informe de diciembre de 2026, Fable 5.2 obtuvo la mayor tasa de éxito al primer intento (pass@1) para alcanzar el umbral Frontier de rendimiento de expertos humanos, con un 3,4 % (2 de 58 ensayos). [1]
- El repositorio oficial de Mini-Frontier-Lab se distribuye bajo la licencia MIT y utiliza Python 3.12 o posterior junto con Harbor (versión 0.2.0 del paquete). [2][3][6]

## Cronología

- 2026-12: Meta FAIR, Meta TBD e investigadores universitarios publican el informe técnico de Mini-Frontier-Lab y su repositorio en GitHub bajo la licencia MIT (versión 0.2.0). [1][2][3][6]

## Fuentes

1. Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?. Meta FAIR, Meta TBD, Stanford, UC Berkeley, Princeton, and University of Washington authors. publicado 2026-12. https://mini-frontier-lab.ai/paper/mini-frontier-lab.pdf (consultado 2026-12-07; tier 2: academic or news)
2. facebookresearch/Mini-Frontier-Lab GitHub Repository. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab (consultado 2026-12-07; tier 3: official site)
3. Mini-Frontier-Lab LICENSE (MIT License). Meta Platforms, Inc. (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/LICENSE (consultado 2026-12-07; tier 3: official site)
4. Mini-Frontier-Lab Individual Tasks Directory. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/tasks (consultado 2026-12-07; tier 3: official site)
5. Mini-Frontier-Lab Chain-of-Environments Directory. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/tree/main/chains (consultado 2026-12-07; tier 3: official site)
6. Mini-Frontier-Lab pyproject.toml Package Specification. Meta Research (GitHub). publicado 2026-12. https://github.com/facebookresearch/Mini-Frontier-Lab/blob/main/pyproject.toml (consultado 2026-12-07; tier 3: official site)

## Citar esta página

Mimirwiki. "Mini-Frontier-Lab." Versión 16a17e53, 2026-12-07. https://mimirwiki.com/es/wiki/mini-frontier-lab
---

Canonical page: [https://mimirwiki.com/es/wiki/mini-frontier-lab](https://mimirwiki.com/es/wiki/mini-frontier-lab)
