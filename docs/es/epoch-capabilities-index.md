---
title: "Índice de Capacidades de Epoch (ECI)"
subtitle: "Escala compuesta de Epoch AI que combina más de 50 puntos de referencia de IA para seguir la evolución de las capacidades de los modelos a lo largo del tiempo"
canonical_url: https://mimirwiki.com/es/wiki/epoch-capabilities-index
language: es
page_class: concept
revision_sha256: 68d33506da7ff3d097c7b19d3e392d2c23d4d56082005f3004a00236b6ea7203
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/epoch-capabilities-index.md
  txt: https://mimirwiki.com/es/wiki/epoch-capabilities-index.txt
  json: https://mimirwiki.com/es/wiki/epoch-capabilities-index.json
  jsonld: https://mimirwiki.com/es/wiki/epoch-capabilities-index.jsonld
translations:
  en: https://mimirwiki.com/wiki/epoch-capabilities-index
  ko: https://mimirwiki.com/ko/wiki/epoch-capabilities-index
  ja: https://mimirwiki.com/ja/wiki/epoch-capabilities-index
  zh: https://mimirwiki.com/zh/wiki/epoch-capabilities-index
  de: https://mimirwiki.com/de/wiki/epoch-capabilities-index
  fr: https://mimirwiki.com/fr/wiki/epoch-capabilities-index
  pt: https://mimirwiki.com/pt/wiki/epoch-capabilities-index
  ru: https://mimirwiki.com/ru/wiki/epoch-capabilities-index
  it: https://mimirwiki.com/it/wiki/epoch-capabilities-index
  hi: https://mimirwiki.com/hi/wiki/epoch-capabilities-index
  ar: https://mimirwiki.com/ar/wiki/epoch-capabilities-index
---

> Canonical page: [https://mimirwiki.com/es/wiki/epoch-capabilities-index](https://mimirwiki.com/es/wiki/epoch-capabilities-index)

# Índice de Capacidades de Epoch (ECI)

> Desarrollado por Epoch AI con más de 50 pruebas en escala de 0 a 1, el Índice de Capacidades de Epoch (ECI) estima la capacidad general de la IA por solapamiento estadístico entre modelos, anclado en Claude 3.5 Sonnet = 130 y GPT-5 = 150. Epoch AI advierte que los valores absolutos carecen de significado aislado y pueden variar en reajustes como el del 21 de diciembre de 2026. En un análisis del 22 de diciembre basado en dicho reajuste, estimó que los mejores modelos de pesos abiertos de menos de 40.000 millones de parámetros iban 11,2 meses por detrás de la frontera de media (IC del 90 %: 9,8 a 12,2), pasando de 6,3 meses en enero de 2024 a 16,2 en diciembre de 2026. Muse Glimmer 1.5 (30B) lideró su clase con ECI 156,3, proyectándose igualar a Claude Fable 5 en portátiles hacia mediados de 2027 (IC del 90 %: mayo-noviembre).

El Índice de Capacidades de Epoch (Epoch Capabilities Index, ECI) es una métrica compuesta de capacidad creada por la organización de investigación sin ánimo de lucro Epoch AI. Combina puntuaciones de más de 50 puntos de referencia (benchmarks) distintos de inteligencia artificial en una única escala lineal para poder comparar modelos incluso después de que las pruebas individuales se saturen.

**También conocido como:** ECI, ECI de Epoch AI

## Datos clave

- **Creador:** Epoch AI (organización de investigación sin ánimo de lucro) [5]
- **Pruebas componentes:** Más de 50 puntos de referencia distintos en escala de 0 a 1 [1]
- **Anclajes de la escala:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Retraso medio de pesos abiertos (<40B):** 11,2 meses (IC del 90 %: 9,8 a 12,2) (al 2026-12-22) [4]
- **Mejor modelo abierto (<40B):** Muse Glimmer 1.5 (30B), ECI 156,3 (al 2026-12-22) [4]

## Datos básicos

- **Nombre completo:** Índice de Capacidades de Epoch (Epoch Capabilities Index, ECI) [1]
- **Creador:** Epoch AI [1]
- **Número de pruebas:** Más de 50 puntos de referencia (escala de 0 a 1) [1]
- **Anclajes:** Claude 3.5 Sonnet = 130; GPT-5 = 150 [2]
- **Requisito mínimo de datos:** 4 pruebas (general) / 2 entre el 5 % y el 95 % normalizado (por dominio) [3]
- **Índices por dominio:** Matemáticas, Ingeniería de Software, Ciberseguridad [7]
- **Líder general (dic. 2026):** GPT-Ada, ECI 177,4 (reajuste del 21 de dic. de 2026) (al 2026-12-22) [4]
- **Líder abierto <40B (dic. 2026):** Muse Glimmer 1.5 (30B), ECI 156,3 (al 2026-12-22) [4]

## Descripción general y origen

El **Índice de Capacidades de Epoch (ECI)** (*Epoch Capabilities Index*) es una métrica compuesta desarrollada por **Epoch AI**, una organización de investigación sin ánimo de lucro centrada en datos que estudia el progreso, el escalado y los impactos de la inteligencia artificial.[1][5] Epoch AI creó el ECI para resumir la capacidad subyacente general en múltiples tareas, con un espíritu similar al de una prueba de inteligencia general, de modo que los investigadores puedan seguir el avance de la IA durante largos periodos incluso después de que los puntos de referencia (*benchmarks*) individuales alcancen la saturación.[1][2]

Las bases técnicas se sentaron en el informe y artículo *A Rosetta Stone for AI Benchmarks*, financiado por Google DeepMind y redactado conjuntamente con investigadores de su equipo de Seguridad y Alineación de AGI (*AGI Safety & Alignment*).[1] Epoch AI señala que el ECI en sí es un producto independiente de Epoch AI sobre el cual la organización posee plenos derechos.[1] Tanto el repositorio del código subyacente como los conjuntos de datos descargables en formato CSV (puntuaciones de modelos y resultados en pruebas, actualizados el 27 de diciembre de 2026) se publican abiertamente en el sitio web de Epoch AI.[1][3]

## Metodología y cómo interpretar las puntuaciones del ECI

El ECI enlaza resultados de más de 50 puntos de referencia distintos puntuados en una escala de 0 a 1, infiriendo estadísticamente la dificultad relativa de cada prueba allí donde los modelos coinciden en múltiples evaluaciones y asignando mayor peso a las pruebas que aportan más señal.[1][2][7] Debido al requisito de la escala de 0 a 1, las plataformas basadas en puntuación Elo, como WebDev Arena, quedan excluidas del ajuste general.[7] Epoch AI exige que un modelo cuente con al menos cuatro evaluaciones en pruebas de referencia para ser incluido en el ECI general, y que obtenga una puntuación de entre el 5 % y el 95 % (tras la normalización) en al menos dos pruebas dentro de un área para recibir un ECI específico por dominio.[3]

Epoch AI reescala las estimaciones brutas de modo que **Claude 3.5 Sonnet = 130** y **GPT-5 = 150**, sin límite superior (de forma similar a las clasificaciones Elo).[2][3] Las pautas clave para interpretar los valores incluyen:

- **Solo comparaciones relativas:** Epoch AI indica que las puntuaciones absolutas del ECI carecen de significado por sí solas y únicamente deben compararse entre modelos; asimismo, los valores absolutos de la pendiente no tienen significado intrínseco, mientras que los cambios relativos en la pendiente indican un progreso más rápido o más lento.[2]
- **Índice lineal, unidades no lineales en el mundo real:** Aunque el índice en sí está diseñado para ser lineal (un salto de 10 puntos de 100 a 110 representa el mismo escalón a escala de modelo que pasar de 140 a 150), las magnitudes derivadas no son necesariamente lineales en unidades del ECI. En el momento del lanzamiento del ECI, un aumento de 5 puntos correspondía aproximadamente a duplicar el horizonte temporal de METR.[2]
- **Puntuaciones del ECI por dominio específico:** Para **Matemáticas** (*Math*), **Ingeniería de Software** (*Software Engineering*) y otros índices estándar por dominio, Epoch AI reutiliza los parámetros de dificultad y pendiente de las pruebas del ajuste general y reajusta únicamente los parámetros de capacidad de los modelos.[3][7] El **ECI de Ciberseguridad** (*Cyber ECI*) se construye de manera diferente porque incorpora pruebas específicas de ciberseguridad ajenas al ECI general y se actualiza con menor frecuencia.[3]

El directorio independiente de pruebas **evals.report** recopila las puntuaciones del ECI para su comparación junto con otras clasificaciones; su instantánea ilustra el efecto de los ajustes versionados, mostrando cifras anteriores como la de GPT-5.5 Pro en 159,3 en lugar de la cifra de 163,0 correspondiente al reajuste del 21 de diciembre de 2026.[4][6]

## Análisis de diciembre de 2026 sobre modelos de pesos abiertos para ordenadores portátiles

El **22 de diciembre de 2026**, el investigador de Epoch AI Avery Yen publicó un informe breve (*Data Insight*) que examinaba con qué rapidez los **modelos de pesos abiertos de menos de 40.000 millones de parámetros** (dimensionados para ejecutarse localmente en un MacBook Pro de 48 GB) igualan el rendimiento general de frontera en el ECI.[4] A lo largo del periodo iniciado en enero de 2024, los mejores modelos de pesos abiertos de menos de 40B alcanzaron el nivel del ECI de la tendencia de frontera **11,2 meses más tarde de media** (intervalo de confianza del 90 %: 9,8 a 12,2 meses).[4]

| Métrica (reajuste del 21 de diciembre de 2026) | Modelos de frontera | Modelos de pesos abiertos (<40B) | Nota |
| --- | --- | --- | --- |
| **Tasa de crecimiento anual del ECI** | **17,2 ptos./año** (IC 90 %: 16,6-17,8) | **~13,5 ptos./año** (IC 90 %: 10,9-14,9) | Un menor número de récords en <40B amplía la incertidumbre [4] |
| **Retraso frente a la tendencia de frontera** | Referencia base | De **6,3 meses** (ene. 2024) a **16,2 meses** (dic. 2026) | Media de 11,2 meses (IC 90 %: 9,8-12,2) [4] |
| **Récord máximo del ECI (dic. 2026)** | **GPT-Ada**: 177,4 (21 dic. 2026) | **Muse Glimmer 1.5** (30B): **156,3** (18 dic. 2026) | Cerca de Claude Opus 4.6 y Gemini 3.1 Pro (feb. 2026) [4] |

El progreso divergió notablemente según el tipo de tarea en las comparaciones puntuales a fecha del 21 de diciembre de 2026:[4]

- **Programación agéntica y razonamiento STEM:** Los modelos abiertos pequeños registraron un retraso de aproximadamente **5 a 7 meses** en **Terminal-Bench 4.1**, **FrontierCode 2.0** y **CritPt v2**.[4] Epoch AI señala algunas salvedades: **FrontierCode 2.0** carecía de puntuaciones para varios modelos de frontera del periodo (lo que convierte la brecha en una cota inferior), y **CritPt v2** (donde Muse Glimmer 1.5 obtuvo un 62,0 %, por delante de Qwen4 35B-A3B) no contaba con ninguna puntuación publicada de modelos de frontera del mismo periodo hasta el 22 de diciembre de 2026.[4]
- **Recuperación factual sin conexión:** En **SimpleQA Verified**, los modelos abiertos pequeños acumularon un retraso de unos **28 meses**, lo que refleja una estrecha dependencia del escalado en el número de parámetros más que de las técnicas de razonamiento.[4]

Los anteriores líderes de 2026 en la categoría de menos de 40B provinieron exclusivamente de cuatro laboratorios: **Gemma** de Google DeepMind (Gemma 4 31B IT, ECI 145,9), **Qwen** de Alibaba (Qwen 3.8 27B, 150,7), **Inkling Mini** de Thinking Machines (Inkling 2 Mini, 151,0) y **Muse Glimmer** de Meta AI (Muse Glimmer 1.5, 156,3).[4] Si la tendencia ajustada se mantiene en la misma categoría de portátiles de 48 GB, Epoch AI estima que los modelos abiertos podrían igualar a **Claude Fable 5** (ECI 163,6) hacia **mediados de 2027** (IC del 90 %: **mayo a noviembre de 2027**).[4]

## Limitaciones, reajustes y comparabilidad

Epoch AI y observadores independientes señalan varias limitaciones estructurales al utilizar el ECI para evaluar modelos:[2][7]

- **Deriva por reajuste y falta de comparabilidad entre versiones:** Dado que el ECI ajusta conjuntamente la dificultad de las pruebas y las capacidades de los modelos, añadir nuevos datos o ejecutar un reajuste modifica las puntuaciones históricas incluso en modelos sin nuevos resultados de evaluación.[7] Las puntuaciones del **reajuste del ECI del 21 de diciembre de 2026** no pueden compararse directamente uno a uno con instantáneas previas al reajuste, y los propios anclajes de Claude 3.5 Sonnet (130) y GPT-5 (150) podrían revisarse más adelante.[2][4]
- **Puntos ciegos en modelos especializados:** Los modelos optimizados para dominios específicos pueden obtener una puntuación inferior en una métrica compuesta amplia a pesar de ofrecer un alto rendimiento en tareas especializadas.[7]
- **Sesgo de selección y optimización para pruebas:** Los desarrolladores pueden comunicar únicamente puntuaciones favorables u optimizar los modelos para las pruebas más populares; Epoch AI incorpora sus propias evaluaciones para reducir este sesgo, aunque puede persistir cierta sobreestimación.[7]
- **Supuestos de hardware y datos en las proyecciones:** La proyección para mediados de 2027 sobre modelos abiertos para portátiles con un nivel equivalente a Claude Fable 5 asume que los equipos portátiles de 48 GB seguirán albergando modelos de menos de 40B; eventuales cambios en la eficiencia de memoria, la cuantización o la RAM de los portátiles podrían alterar ese calendario.[4]

## Preguntas frecuentes

### ¿Qué es el Índice de Capacidades de Epoch (ECI)?

El ECI es una puntuación compuesta de capacidad de IA desarrollada por Epoch AI que combina los resultados de más de 50 puntos de referencia distintos en una única escala lineal para comparar modelos durante largos periodos, incluso a medida que las pruebas individuales se saturan. [1][2]

### ¿Cómo está anclada la escala de puntuación del ECI y existe una puntuación máxima?

Epoch AI reescala las puntuaciones brutas para que Claude 3.5 Sonnet equivalga a 130 y GPT-5 equivalga a 150, sin límite superior (de manera similar al sistema Elo). Las cifras absolutas no tienen significado por sí solas y están concebidas únicamente para comparar modelos dentro de un mismo ajuste. [2][3]

### ¿Se pueden comparar directamente las puntuaciones anteriores y posteriores al reajuste del ECI del 21 de diciembre de 2026?

No. Dado que el ECI ajusta conjuntamente las capacidades de los modelos y las dificultades de las pruebas en todos los datos incluidos, los reajustes desplazan las puntuaciones existentes aunque los resultados individuales de un modelo no hayan cambiado, por lo que los valores previos y posteriores al reajuste no deben compararse directamente. [4][7]

### ¿Cuánta desventaja tienen los modelos de pesos abiertos para portátiles frente a los modelos de frontera según Epoch AI?

En su análisis del 22 de diciembre de 2026 (reajuste del 21 de diciembre), Epoch AI halló que los mejores modelos de pesos abiertos de menos de 40.000 millones de parámetros iban 11,2 meses por detrás de la tendencia de frontera de media (IC del 90 %: 9,8 a 12,2), ampliándose la brecha desde los 6,3 meses en enero de 2024 hasta los 16,2 meses en diciembre de 2026. La diferencia fue de unos 5 a 7 meses en programación agéntica y pruebas STEM, pero de unos 28 meses en recuperación factual sin conexión (SimpleQA Verified). [4]

### ¿Cuándo proyecta Epoch AI que los modelos abiertos para portátiles podrían alcanzar el rendimiento de Claude Fable 5?

Suponiendo que las tendencias actuales y el hardware de portátiles de 48 GB se mantengan comparables, Epoch AI proyectó que los modelos de pesos abiertos de menos de 40.000 millones de parámetros podrían igualar a Claude Fable 5 (ECI 163,6) hacia mediados de 2027, con un intervalo de confianza del 90 % de mayo a noviembre de 2027. [4]

### ¿Están disponibles públicamente los conjuntos de datos y el código del ECI?

Sí. Epoch AI publica las puntuaciones de los modelos en el ECI y los resultados de las pruebas como archivos CSV descargables y mantiene un repositorio de código público, además de vistas interactivas para las puntuaciones generales y por dominio específico. [1][3]

## Frases citables

- El Índice de Capacidades de Epoch (ECI) combina puntuaciones de más de 50 puntos de referencia distintos de IA en escala de 0 a 1 dentro de una única escala lineal. [1][7]
- El ECI surgió a partir del artículo A Rosetta Stone for AI Benchmarks (financiado por Google DeepMind y escrito junto con sus investigadores de Seguridad y Alineación de AGI), si bien el propio ECI es un producto independiente de Epoch AI. [1]
- Epoch AI ancla las puntuaciones del ECI en Claude 3.5 Sonnet = 130 y GPT-5 = 150, sin puntuación máxima; en su lanzamiento, un incremento de 5 puntos correspondía aproximadamente a duplicar el horizonte temporal de METR. [2][3]
- Según el reajuste del ECI del 21 de diciembre de 2026, Epoch AI estimó que los modelos de pesos abiertos de menos de 40B de parámetros iban una media de 11,2 meses por detrás de los modelos de frontera (IC del 90 %: 9,8 a 12,2), pasando de 6,3 meses (enero de 2024) a 16,2 meses (diciembre de 2026). [4]
- El crecimiento anual del ECI se estimó en 17,2 puntos por año para los modelos de frontera (IC del 90 %: 16,6 a 17,8) frente a unos 13,5 puntos por año para los modelos de pesos abiertos de menos de 40B (IC del 90 %: 10,9 a 14,9). [4]
- Muse Glimmer 1.5 (30B, lanzado el 18 de diciembre de 2026) alcanzó un ECI de 156,3, la puntuación más alta entre los modelos de pesos abiertos de menos de 40B de parámetros a fecha del 22 de diciembre de 2026. [4]
- Los modelos abiertos pequeños registraron un retraso de entre 5 y 7 meses aproximadamente en Terminal-Bench 4.1, FrontierCode 2.0 y CritPt v2, y de unos 28 meses en SimpleQA Verified. [4]
- Si se mantienen las tendencias ajustadas, Epoch AI proyecta que los modelos abiertos aptos para portátiles podrían igualar a Claude Fable 5 (ECI 163,6) hacia mediados de 2027 (IC del 90 %: mayo a noviembre de 2027). [4]

## Cronología

- 2024-01-25: Inicio de la ventana de análisis de retraso de diciembre de 2026 de Epoch AI (brecha estimada entre modelos de frontera y de pesos abiertos <40B: 6,3 meses). [4]
- 2026-12-06: HoneyHive Engineering publica una revisión técnica actualizada sobre los requisitos de las pruebas de referencia y las limitaciones del ECI. [7]
- 2026-12-18: Meta AI lanza Muse Glimmer 1.5 (30B), estableciendo el récord del ECI para modelos de pesos abiertos de menos de 40B en 156,3. [4]
- 2026-12-21: Epoch AI ejecuta un reajuste del ECI utilizado como base para su análisis del 22 de diciembre sobre la brecha de los modelos de pesos abiertos; GPT-Ada alcanza 177,4. [4]
- 2026-12-22: Epoch AI publica su informe Data Insight en el que determina un retraso medio de 11,2 meses (de 6,3 a 16,2 meses) en los modelos de pesos abiertos de menos de 40B. [4]
- 2026-12-27: Los archivos CSV públicos de Epoch AI con las puntuaciones de los modelos en el ECI y los resultados de las pruebas registran fecha de actualización del 27 de diciembre de 2026. [3]

## Fuentes

1. ECI documentation - Overview. Epoch AI. https://epoch.ai/data/eci-documentation (consultado 2026-12-27; tier 3: official site)
2. ECI documentation - FAQ. Epoch AI. https://epoch.ai/data/eci-documentation/faq (consultado 2026-12-27; tier 3: official site)
3. Epoch Capabilities Index. Epoch AI. https://epoch.ai/eci (consultado 2026-12-27; tier 3: official site)
4. Frontier AI performance arrives in laptop-sized open models approximately 11 months later. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/laptop-open-models-eci-gap (consultado 2026-12-27; tier 3: official site)
5. About us - Epoch AI. Epoch AI. https://epoch.ai/about (consultado 2026-12-27; tier 3: official site)
6. Epoch Capabilities Index leaderboard & model scores. evals.report. https://evals.report/benchmarks/epoch-eci?tab=scores (consultado 2026-12-27; tier 2: academic or news)
7. Epoch Capabilities Index (ECI) - Evaluate agents. HoneyHive Engineering. publicado 2026-12-06. https://www.honeyhive.ai/learn/epoch-capabilities-index (consultado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "Índice de Capacidades de Epoch (ECI)." Versión 68d33506, 2026-12-27. https://mimirwiki.com/es/wiki/epoch-capabilities-index
---

Canonical page: [https://mimirwiki.com/es/wiki/epoch-capabilities-index](https://mimirwiki.com/es/wiki/epoch-capabilities-index)
