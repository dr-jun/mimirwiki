---
title: "Consumo de energía y agua en la inferencia de IA"
subtitle: "Electricidad y agua consumidas al ejecutar un modelo de IA entrenado frente a las solicitudes de los usuarios"
canonical_url: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
language: es
page_class: concept
revision_sha256: 1a3e21d5fce3a7b97717cab4abaec706016408e69341df8d3ff27349ec08c946
date_modified: 2026-12-11
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use.md
  txt: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use.txt
  json: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use.json
  jsonld: https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-inference-energy-and-water-use
  ko: https://mimirwiki.com/ko/wiki/ai-inference-energy-and-water-use
  ja: https://mimirwiki.com/ja/wiki/ai-inference-energy-and-water-use
  zh: https://mimirwiki.com/zh/wiki/ai-inference-energy-and-water-use
  de: https://mimirwiki.com/de/wiki/ai-inference-energy-and-water-use
  fr: https://mimirwiki.com/fr/wiki/ai-inference-energy-and-water-use
  pt: https://mimirwiki.com/pt/wiki/ai-inference-energy-and-water-use
  ru: https://mimirwiki.com/ru/wiki/ai-inference-energy-and-water-use
  it: https://mimirwiki.com/it/wiki/ai-inference-energy-and-water-use
  hi: https://mimirwiki.com/hi/wiki/ai-inference-energy-and-water-use
  ar: https://mimirwiki.com/ar/wiki/ai-inference-energy-and-water-use
---

> Canonical page: [https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use)

# Consumo de energía y agua en la inferencia de IA

> El consumo de energía y agua en la inferencia de IA mide la electricidad y el agua necesarias para ejecutar un modelo de IA entrenado en solicitudes de usuarios. En un informe técnico fechado el 2026-12-09 que analizó una muestra del 0,1% de las solicitudes de ChatGPT y Codex de julio de 2026 con datos de instalaciones de tres proveedores de nube, OpenAI estimó la electricidad por solicitud en una mediana de 0,33 Wh (media de 2,9 Wh), el agua directa en instalaciones en una mediana de 0,002 mL (media de 0,97 mL) y el agua indirecta por generación eléctrica en una mediana de 0,91 mL (media de 11 mL). Dado que el uso se concentra en tareas exigentes, la mediana y la media responden a preguntas distintas, y las comparaciones entre empresas requieren alinear los límites de medición.

El consumo de energía y agua en la inferencia de IA se refiere a la electricidad y el agua utilizadas cuando un modelo de IA entrenado procesa una entrada de usuario y calcula una salida. La demanda de cómputo varía ampliamente según la tarea, de modo que una consulta breve y una sesión larga de programación consumen recursos distintos aunque cada una cuente como una sola solicitud.

**También conocido como:** Consumo energético de la inferencia de IA, Huella hídrica de la inferencia de IA

## Datos clave

- **Electricidad por solicitud:** 0,33 Wh mediana / 2,9 Wh media (est. OpenAI jul. 2026) (al 2026-12-09) [2]
- **Agua directa por solicitud:** 0,002 mL mediana / 0,97 mL media (instalación) (al 2026-12-09) [2]
- **Agua indirecta por solicitud:** 0,91 mL mediana / 11 mL media (est. eléctrica EE. UU.) (al 2026-12-09) [2]
- **Base muestral:** 0,1% de solicitudes de ChatGPT y Codex en julio de 2026 (al 2026-12-09) [2]

## Datos básicos

- **Categoría:** Métrica de infraestructura y sostenibilidad de IA [1]
- **Alcance:** Inferencia operativa del modelo (tiempo de ejecución) [2]
- **Fecha del informe de OpenAI:** 2026-12-09 [2]
- **Electricidad (mediana / media):** 0,33 Wh / 2,9 Wh por solicitud (al 2026-12-09) [2]
- **Agua directa (mediana / media):** 0,002 mL / 0,97 mL por solicitud (al 2026-12-09) [2]
- **Agua indirecta (mediana / media):** 0,91 mL / 11 mL por solicitud (al 2026-12-09) [2]
- **Cobertura de datos de instalaciones:** 3 proveedores de nube (>25% de la inferencia de OpenAI) (al 2026-12-09) [2]

## Definición del consumo de energía y agua en la inferencia de IA

El consumo de energía y agua en la inferencia de IA describe la electricidad y el agua requeridas durante la etapa de inferencia, cuando un modelo de IA ya entrenado recibe una indicación del usuario y calcula una respuesta.[1][2] Aunque dos interacciones cuenten cada una como una sola solicitud, una consulta de texto breve y un flujo de programación prolongado requieren cantidades muy distintas de cómputo.[1][3]

El consumo de agua en centros de datos suele dividirse en agua directa utilizada in situ para la refrigeración de las instalaciones y agua indirecta asociada a la generación de la electricidad que alimenta los servidores.[1][6] Según la guía del Departamento de Energía de Estados Unidos sobre centros de datos federales, la arquitectura de refrigeración elegida modifica de forma significativa la cantidad de agua directa que consume una instalación.[6]

## Estimaciones por solicitud de OpenAI para julio de 2026

En un informe técnico y una nota explicativa fechados el 2026-12-09, OpenAI publicó estimaciones por solicitud de energía y agua correspondientes al uso de ChatGPT y Codex en julio de 2026.[1][2] Según la Tabla 1 en la página 11 del informe, el consumo eléctrico se estimó en una mediana de 0,33 Wh y una media de 2,9 Wh por solicitud, mientras que el consumo directo de agua en instalaciones se estimó en una mediana de 0,002 mL y una media de 0,97 mL por solicitud.[2]

El consumo indirecto de agua derivado de la generación eléctrica se estimó por separado con datos del sector eléctrico estadounidense, arrojando una mediana de 0,91 mL y una media de 11 mL por solicitud.[2] Debido a que la distribución del cómputo entre solicitudes está fuertemente sesgada por cargas intensivas, la mediana refleja una solicitud ligera habitual, mientras que la media recoge el efecto al alza de las solicitudes pesadas, por lo que ambas estadísticas responden a preguntas diferentes.[1][3]

## Metodología de medición y límites de comparación

Los investigadores de OpenAI analizaron una muestra del 0,1% de las solicitudes de ChatGPT y Codex de julio de 2026 y combinaron esos registros de telemetría con datos de instalaciones de tres proveedores de nube que representan más de una cuarta parte de la capacidad de inferencia de OpenAI.[2] Las cifras se centran en la inferencia operativa y no incluyen el tráfico de API ni impactos del ciclo de vida completo, como la fabricación de hardware o la construcción de centros de datos, mientras que las estimaciones de preentrenamiento se tratan por separado en el informe.[2]

Los comentarios metodológicos externos de Watershed y la investigación previa sobre medición de inferencia publicada por investigadores de Google (arXiv:2508.15734, agosto de 2025) señalan que las estadísticas de distintos proveedores no pueden compararse directamente sin alinear los límites del sistema.[4][5] Entre las principales diferencias de límite figuran los tipos de solicitudes muestreadas, cómo se asigna la capacidad inactiva de los servidores, los sistemas de refrigeración empleados y si se contabiliza el agua indirecta de la generación eléctrica.[4][5][6]

## Alcance no verificado y cuestiones abiertas

A fecha de 2026-12-11, varias cuestiones agregadas y de verificación permanecen fuera de la divulgación pública. El informe de OpenAI no divulga el consumo total de electricidad o agua de toda la empresa, un punto señalado también en la cobertura independiente de WIRED.[2][3]

Además, sigue sin verificarse hasta qué punto la muestra de julio de 2026 de ChatGPT y Codex es representativa de otros periodos u otros productos de IA, así como si investigadores independientes pueden reproducir las cifras a partir de datos operativos sin procesar.[2][4]

## Preguntas frecuentes

### ¿Por qué difieren tanto la mediana y la media en el consumo de energía y agua de la inferencia de IA?

Las cargas de trabajo por solicitud están muy sesgadas: la mayoría de las indicaciones son breves y ligeras, mientras que las tareas complejas de programación o razonamiento exigen mucho más cómputo. La mediana representa una solicitud típica, mientras que la media se eleva por las solicitudes de alto consumo computacional. [1][2][3]

### ¿Cuál es la diferencia entre el uso directo e indirecto de agua en la inferencia de IA?

El agua directa se consume in situ en el centro de datos, principalmente para sistemas de refrigeración. El agua indirecta se consume fuera de las instalaciones durante la generación de la electricidad que abastece al centro de datos. [1][2][6]

### ¿Qué excluye el informe de inferencia de OpenAI de diciembre de 2026?

Las estimaciones por solicitud cubren la inferencia operativa de una muestra del 0,1% de las solicitudes de ChatGPT y Codex de julio de 2026. Excluyen el tráfico de API, la fabricación de hardware y la construcción de instalaciones, y el preentrenamiento se aborda por separado. [2]

### ¿Pueden compararse directamente las cifras por solicitud de distintas empresas de IA?

No sin comprobar los límites de medición. Las comparaciones dependen de los tipos de solicitudes, de si se incluye la capacidad inactiva, de la tecnología de refrigeración local y de si se contabiliza el agua indirecta de la generación eléctrica. [4][5][6]

## Frases citables

- El informe de OpenAI del 2026-12-09 (p. 11, Tabla 1) estimó la electricidad por solicitud de ChatGPT y Codex en julio de 2026 en una mediana de 0,33 Wh y una media de 2,9 Wh. [1][2]
- El mismo informe estimó el agua directa en instalaciones en una mediana de 0,002 mL y una media de 0,97 mL por solicitud, y el agua indirecta por generación eléctrica (con datos de EE. UU.) en una mediana de 0,91 mL y una media de 11 mL. [1][2]
- OpenAI basó su análisis en una muestra del 0,1% de las solicitudes de julio de 2026 combinada con datos de instalaciones de tres proveedores de nube que representan más de una cuarta parte de su capacidad de inferencia. [2]
- Las estimaciones por solicitud de OpenAI cubren únicamente la inferencia operativa y excluyen el tráfico de API, la fabricación de hardware y la construcción de instalaciones, mientras que el preentrenamiento se trata por separado. [2]
- Las comparaciones entre empresas de métricas de energía y agua en la inferencia de IA requieren alinear límites como la mezcla de solicitudes, la capacidad inactiva, los sistemas de refrigeración y el agua indirecta de generación eléctrica. [4][5][6]

## Cronología

- 2025-08-21: Investigadores de Google publican arXiv:2508.15734, donde detallan una metodología de medición y un alcance para el consumo de energía y agua en la inferencia de IA en producción. [5]
- 2026-12-09: OpenAI publica su nota explicativa y el informe técnico 'Inference Water and Energy Use' con estimaciones por solicitud para ChatGPT y Codex en julio de 2026; WIRED y Watershed publican cobertura independiente y análisis metodológico. [1][2][3][4]

## Fuentes

1. How much water and electricity does AI use?. OpenAI. publicado 2026-12-09. https://openai.com/index/how-much-water-and-electricity-does-ai-use/ (consultado 2026-12-11; tier 3: official site)
2. Inference Water and Energy Use. OpenAI. publicado 2026-12-09. https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf (consultado 2026-12-11; tier 3: official site)
3. OpenAI power users water and energy use report. WIRED. publicado 2026-12-09. https://www.wired.com/story/openai-power-users-water-and-energy-use/ (consultado 2026-12-11; tier 2: academic or news)
4. Methodology analysis of OpenAI emissions and inference metrics. Watershed. publicado 2026-12-09. https://watershed.com/blog/openai-emissions (consultado 2026-12-11; tier 2: academic or news)
5. Measuring the environmental impact of delivering AI at Google scale (arXiv:2508.15734). Google Researchers / arXiv. publicado 2025-08-21. https://arxiv.org/abs/2508.15734 (consultado 2026-12-11; tier 2: academic or news)
6. Cooling Water Efficiency Opportunities for Federal Data Centers. U.S. Department of Energy. https://www.energy.gov/cmei/femp/cooling-water-efficiency-opportunities-federal-data-centers (consultado 2026-12-11; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "Consumo de energía y agua en la inferencia de IA." Versión 1a3e21d5, 2026-12-11. https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use
---

Canonical page: [https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use](https://mimirwiki.com/es/wiki/ai-inference-energy-and-water-use)
