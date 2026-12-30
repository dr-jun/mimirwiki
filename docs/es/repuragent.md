---
title: "RepurAgent"
subtitle: "Agentes de IA que buscan nuevos usos para fármacos existentes"
canonical_url: https://mimirwiki.com/es/wiki/repuragent
language: es
page_class: entity
revision_sha256: bce076f5aa157e3be61a0d197ed820867a4ebc261ad5267b0d4943cc8050e1d9
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/repuragent.md
  txt: https://mimirwiki.com/es/wiki/repuragent.txt
  json: https://mimirwiki.com/es/wiki/repuragent.json
  jsonld: https://mimirwiki.com/es/wiki/repuragent.jsonld
translations:
  en: https://mimirwiki.com/wiki/repuragent
  ko: https://mimirwiki.com/ko/wiki/repuragent
  ja: https://mimirwiki.com/ja/wiki/repuragent
  zh: https://mimirwiki.com/zh/wiki/repuragent
  de: https://mimirwiki.com/de/wiki/repuragent
  fr: https://mimirwiki.com/fr/wiki/repuragent
  pt: https://mimirwiki.com/pt/wiki/repuragent
  ru: https://mimirwiki.com/ru/wiki/repuragent
  it: https://mimirwiki.com/it/wiki/repuragent
  hi: https://mimirwiki.com/hi/wiki/repuragent
  ar: https://mimirwiki.com/ar/wiki/repuragent
---

> Canonical page: [https://mimirwiki.com/es/wiki/repuragent](https://mimirwiki.com/es/wiki/repuragent)

# RepurAgent

> RepurAgent es un sistema de IA de la Universidad de Uppsala para el reposicionamiento de fármacos que redujo 5.159 compuestos a 81 candidatos de alta confianza para una enfermedad rara en un artículo de npj Digital Medicine del 23 de diciembre de 2026. Seis agentes de IA especializados se dividen las tareas mientras un científico humano aprueba cada plan antes de su ejecución. En una prueba a ciegas sobre leucemia mieloide aguda, el 18 % de sus candidatos resultaron novedosos y plausibles, frente al 3 % de un modelo lingüístico estándar. En datos publicados de cribado de COVID-19, su clasificación coincidió estrechamente con la de los expertos (AUC-ROC de 0,987, donde 1 es exacto). Los fármacos propuestos aún requieren pruebas de laboratorio. El código local es gratuito bajo la licencia MIT.

RepurAgent es un sistema de inteligencia artificial (IA) de código abierto que ayuda a los científicos a buscar nuevos usos médicos para fármacos ya aprobados (reposicionamiento de fármacos). Investigadores de la Universidad de Uppsala (Uppsala University), en Suecia, desarrollaron RepurAgent junto con el consorcio europeo REMEDi4ALL.

**También conocido como:** Repuragent, Sistema agéntico de reposicionamiento de fármacos (Drug Repurposing Agentic System)

## Datos clave

- **Desarrolladores:** Universidad de Uppsala junto con el consorcio europeo REMEDi4ALL [1]
- **Artículo revisado por pares:** Publicado el 23 de diciembre de 2026 en npj Digital Medicine [1]
- **Arquitectura de agentes:** 6 agentes de IA coordinados con aprobación humana obligatoria del plan [1]
- **Resultado en prueba de leucemia:** 18 % de candidatos novedosos y plausibles frente al 3 % de GPT-5.2 [1]
- **Cribado en enfermedad rara:** 81 selecciones de alta confianza entre 5.159 compuestos para la DMS (MSD) [1]
- **Licencia y acceso:** Código local gratuito bajo licencia MIT; aplicación web sujeta a aprobación [6]

## Datos básicos

- **Nombre del sistema:** RepurAgent (Drug Repurposing Agentic System) [5]
- **Desarrolladores:** Universidad de Uppsala (Bioinformática Farmacéutica) y REMEDi4ALL [1]
- **Publicación en revista:** npj Digital Medicine (23 de diciembre de 2026) [1]
- **DOI:** 10.1038/s41746-026-03749-1 [1]
- **Arquitectura:** 6 agentes (Planificación, Supervisor, Investigación, Predicción, Datos, Informes) [1]
- **Supervisión humana:** Un científico debe aprobar un plan explícito antes de la ejecución [1]
- **Prueba de LMA (novedosos + plausibles):** RepurAgent 18 %, GPT-5.2 3 %, Google Co-Scientist 12,5 % [1]
- **Clasificación en COVID-19 (AUC-ROC):** 0,987 sin reglas preestablecidas; 1,00 con reglas preestablecidas [1]
- **Priorización en DMS (MSD):** 81 candidatos de alta confianza entre 5.159 compuestos [1]
- **Licencia:** Licencia MIT (código local en GitHub) [6]
- **Aplicación web alojada:** repuragent.serve.scilifelab.se (aprobación manual de cuentas) [5]

## Qué es RepurAgent

RepurAgent es un sistema de IA multiagente de código abierto creado para respaldar el reposicionamiento de fármacos (drug repurposing), es decir, la búsqueda de nuevos usos médicos para medicamentos ya aprobados.[1][5] Investigadores de la Universidad de Uppsala, en Suecia, desarrollaron RepurAgent con herramientas, conjuntos de datos y procedimientos normalizados de trabajo del consorcio europeo REMEDi4ALL.[1][8]

Muchas herramientas computacionales se detienen tras generar una lista inicial de fármacos candidatos.[2] La Universidad de Uppsala diseñó RepurAgent para brindar asistencia a lo largo de todo el ciclo de investigación, lo que incluye búsquedas bibliográficas, predicción de seguridad, análisis de datos de ensayos y elaboración de informes respaldados por evidencia.[1][2]

Los autores publicaron la versión 1 de la preimpresión (preprint) en bioRxiv el 22 de abril de 2026 y la actualizaron el 13 de agosto de 2026.[3][4] Posteriormente, Dinh Long Huynh presentó RepurAgent en un taller de NeurIPS 2026 en París el 13 de diciembre de 2026.[2] La revista revisada por pares npj Digital Medicine aceptó el artículo el 17 de diciembre de 2026 y lo publicó el 23 de diciembre de 2026.[1]

## Cómo funcionan los seis agentes de IA y la revisión humana

RepurAgent divide una consulta de investigación entre seis agentes de IA, que son programas capaces de decidir su siguiente paso y utilizar herramientas para completar una tarea.[1][5] Un científico humano revisa, edita y aprueba un plan explícito antes de que los agentes ejecuten cualquier análisis.[1]

| Agente | Función principal |
| --- | --- |
| Planificación (Planning) | Desglosa la solicitud del usuario en pasos ejecutables mediante protocolos y ejecuciones previas |
| Supervisor (Supervisor) | Asigna cada paso a un agente especialista, verifica los resultados y supervisa el progreso |
| Investigación (Research) | Busca artículos científicos y construye grafos que vinculan genes, proteínas, vías biológicas y fármacos |
| Predicción (Prediction) | Ejecuta modelos preentrenados para estimar cómo se desplazan los fármacos en el organismo y su posible toxicidad |
| Análisis de datos (Data analysis) | Fusiona tablas experimentales, puntúa compuestos y clasifica los fármacos candidatos |
| Informes (Report) | Compila el resumen final vinculado directamente con la evidencia recopilada |

En la versión 2 del código fuente local, el supervisor guarda el flujo de trabajo activo dentro de un archivo de plan y aísla el contexto de cada especialista.[5] Asimismo, el sistema almacena memoria episódica de ejecuciones exitosas anteriores y realiza búsquedas en 11 documentos de procedimientos normalizados de trabajo de REMEDi4ALL.[5]

## Resultados de evaluación publicados en tres enfermedades

El artículo publicado el 23 de diciembre de 2026 en npj Digital Medicine evaluó RepurAgent en escenarios de tres enfermedades que abarcaban desde la generación de hipótesis hasta el análisis de datos experimentales.[1]

| Enfermedad | Tarea | Resultado reportado |
| --- | --- | --- |
| Leucemia mieloide aguda, LMA (cáncer de la sangre) | Expertos puntuaron a ciegas los candidatos sin conocer el sistema de origen | Selecciones novedosas y plausibles: RepurAgent 18 %, GPT-5.2 3 %, Google Co-Scientist 12,5 % |
| COVID-19 | Reanalizó un conjunto de datos publicado sobre cribado antiviral | Coincidió estrechamente con las elecciones de los expertos sin reglas preestablecidas (AUC-ROC de 0,987) y de forma exacta con reglas preestablecidas (1,00) |
| Deficiencia múltiple de sulfatasas, DMS (trastorno genético ultrarraro) | Clasificó 5.159 compuestos según su potencial de reposicionamiento | Identificó 81 candidatos de alta confianza; expertos externos corroboraron por separado 1 candidato prometedor |

En la evaluación de la leucemia, el modelo lingüístico estándar (GPT-5.2) obtuvo una puntuación superior a la de RepurAgent en plausibilidad (0,79 frente a 0,57) y viabilidad de desarrollo o desarrollabilidad (developability, 0,58 frente a 0,40).[1] Los autores explican que el 37 % de las principales sugerencias del modelo estándar eran fármacos ya utilizados para la leucemia mieloide aguda, en comparación con el 7 % en el caso de RepurAgent.[1]

Los investigadores no pudieron volver a ejecutar Google Co-Scientist de forma externa y compararon RepurAgent con el único conjunto de candidatos publicado de Co-Scientist.[1] El artículo señala que esta comparación no permite determinar la superioridad general de un sistema sobre otro.[1] La métrica AUC-ROC mide la precisión de una clasificación en una escala de 0 a 1. El estudio informa que RepurAgent reprodujo las clasificaciones de los expertos en cuestión de minutos, frente a varias semanas de análisis manual.[1]

## Limitaciones del estudio y conflictos de intereses

El artículo califica las pruebas de laboratorio de los fármacos propuestos como el siguiente paso más importante.[1] Los candidatos para la leucemia no han sido probados en experimentos, y el caso de la COVID-19 reanalizó datos que ya habían sido publicados.[1]

Para la deficiencia múltiple de sulfatasas, expertos externos destacaron como prometedor uno de los 81 candidatos. El artículo no menciona su nombre debido a restricciones de propiedad intelectual.[1] Las sugerencias de RepurAgent constituyen hipótesis que aún deben ponerse a prueba.[1]

En las declaraciones éticas del artículo, dos autores (Jordi Carreras Puigvert y Ola Spjuth) declaran participaciones accionarias en la empresa sueca Pixl Bio AB.[1]

## Cómo acceden los investigadores a RepurAgent y cómo lo ejecutan

La Universidad de Uppsala distribuye la versión local monousuario de RepurAgent en GitHub bajo la licencia MIT, lo que permite su descarga y ejecución local de forma gratuita.[5][6] Para ejecutar RepurAgent localmente se requiere Docker Desktop o bien Python 3.12 o superior con un entorno de ejecución de Java para los modelos de predicción CPSign, además de una clave de API de OpenAI.[5]

Las ejecuciones locales almacenan las conversaciones, los archivos cargados y las bases de datos directamente en el ordenador del usuario y sirven el espacio de trabajo únicamente en la máquina local.[5] La Universidad de Uppsala también aloja una versión accesible desde el navegador en repuragent.serve.scilifelab.se que no requiere instalación local, aunque el personal verifica y aprueba manualmente las solicitudes de cuentas nuevas.[1][5] Los desarrolladores pueden inspeccionar el código fuente de la versión web alojada en el repositorio independiente pharmbio/repuragent-web en GitHub.[1][5][7]

## Preguntas frecuentes

### ¿Qué es RepurAgent?

RepurAgent es un sistema de IA multiagente de código abierto creado por la Universidad de Uppsala y el consorcio REMEDi4ALL para ayudar a los científicos a encontrar nuevos usos médicos para fármacos existentes. Seis agentes especializados se encargan de la planificación, la investigación bibliográfica, la predicción de seguridad, el análisis de datos y la elaboración de informes bajo supervisión humana. [1][5][8]

### ¿Ha descubierto RepurAgent algún fármaco nuevo?

No. RepurAgent ha clasificado fármacos candidatos, pero ninguno de ellos se ha convertido todavía en un tratamiento. Redujo 5.159 compuestos a 81 candidatos para la deficiencia múltiple de sulfatasas, y el artículo indica que aún se necesitan experimentos de laboratorio. [1]

### ¿Está publicado RepurAgent en una revista revisada por pares?

Sí, la revista revisada por pares npj Digital Medicine aceptó el estudio sobre RepurAgent el 17 de diciembre de 2026 y lo publicó el 23 de diciembre de 2026. Previamente, los autores habían publicado dos versiones preliminares (preprints) en bioRxiv en abril y agosto de 2026. [1][3][4]

### ¿Cómo se compara RepurAgent con Google Co-Scientist?

En la evaluación sobre leucemia mieloide aguda, expertos evaluaron a ciegas el 18 % de los candidatos de RepurAgent como novedosos y plausibles a la vez, frente al 12,5 % de Google Co-Scientist y el 3 % de GPT-5.2. Los autores advierten que evaluaron Co-Scientist a partir de una única lista publicada de candidatos, por lo que la comparación no determina la superioridad general de ninguno de los sistemas. [1]

### ¿Es gratuito el uso de RepurAgent?

La Universidad de Uppsala ofrece de forma gratuita el código fuente local de RepurAgent bajo la licencia MIT, aunque los usuarios locales deben aportar su propia clave de API de OpenAI. Los investigadores también pueden solicitar acceso a la versión web alojada en SciLifeLab, donde el personal aprueba las cuentas manualmente. [5][6][7]

### ¿Necesita RepurAgent intervención humana?

Sí, RepurAgent requiere supervisión humana al inicio de cada tarea. Un científico debe revisar y aprobar un plan de ejecución explícito antes de que los seis agentes de IA realicen búsquedas, predicciones o análisis de datos. [1][5]

## Frases citables

- Investigadores de la Universidad de Uppsala publicaron el estudio revisado por pares sobre RepurAgent en npj Digital Medicine el 23 de diciembre de 2026, tras su aceptación el 17 de diciembre de 2026. [1]
- RepurAgent utiliza seis agentes de IA especializados y exige que un científico humano apruebe un plan explícito antes de ejecutar las tareas. [1][5]
- En una prueba a ciegas sobre leucemia mieloide aguda, el 18 % de los candidatos de RepurAgent fueron calificados como novedosos y plausibles, en comparación con el 3 % de GPT-5.2 y el 12,5 % de Google Co-Scientist. [1]
- GPT-5.2 obtuvo una puntuación superior a la de RepurAgent en plausibilidad general (0,79 frente a 0,57) y viabilidad de desarrollo (0,58 frente a 0,40), debido en gran medida a que el 37 % de las selecciones de GPT-5.2 eran fármacos conocidos contra la leucemia, frente al 7 % en RepurAgent. [1]
- En datos retrospectivos de cribado de COVID-19, RepurAgent coincidió con las clasificaciones de compuestos realizadas por expertos con un AUC-ROC de 0,987 sin reglas preestablecidas y de 1,00 con reglas preestablecidas. [1]
- Para la deficiencia múltiple de sulfatasas, RepurAgent redujo 5.159 compuestos a 81 candidatos de alta confianza, y expertos externos corroboraron un candidato prometedor cuyo nombre no se ha revelado por motivos de propiedad intelectual. [1]
- La Universidad de Uppsala distribuye el código local de RepurAgent bajo la licencia MIT y aloja una versión web de aprobación manual cuyo código fuente está publicado en GitHub. [5][6][7]

## Cronología

- 2026-04-22: Investigadores de la Universidad de Uppsala publicaron la versión 1 de la preimpresión de RepurAgent en bioRxiv. [4]
- 2026-08-13: Los autores publicaron la versión 2 de la preimpresión de RepurAgent en bioRxiv. [3]
- 2026-12-13: Dinh Long Huynh presentó RepurAgent en el taller ML4Molecules de NeurIPS 2026 en París. [2]
- 2026-12-17: La revista revisada por pares npj Digital Medicine aceptó el manuscrito de RepurAgent. [1]
- 2026-12-23: npj Digital Medicine publicó en línea el artículo revisado por pares de RepurAgent con el DOI 10.1038/s41746-026-03749-1. [1]

## Fuentes

1. Human-supervised agentic AI for hypothesis generation and experimental assistance in drug repurposing. npj Digital Medicine. publicado 2026-12-23. https://www.nature.com/articles/s41746-026-03749-1 (consultado 2026-12-29; tier 2: academic or news)
2. RepurAgent presented at NeurIPS 2026 in Paris. Uppsala University. publicado 2026-12-13. https://pharmb.io/news/2026-12-13-repuragent-neurips-2026/ (consultado 2026-12-29; tier 3: official site)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. publicado 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (consultado 2026-12-29; tier 2: academic or news)
4. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. publicado 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (consultado 2026-12-29; tier 2: academic or news)
5. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (consultado 2026-12-29; tier 3: official site)
6. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (consultado 2026-12-29; tier 3: official site)
7. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (consultado 2026-12-29; tier 3: official site)
8. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (consultado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "RepurAgent." Versión bce076f5, 2026-12-29. https://mimirwiki.com/es/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/es/wiki/repuragent](https://mimirwiki.com/es/wiki/repuragent)
