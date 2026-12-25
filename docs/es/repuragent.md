---
title: "RepurAgent"
subtitle: "Sistema multiagente de inteligencia artificial supervisado por humanos para la investigación computacional en reposicionamiento de fármacos"
canonical_url: https://mimirwiki.com/es/wiki/repuragent
language: es
page_class: entity
revision_sha256: 6a9a2e24662d1c1f51dd4d280a0976160efff6c957bc6863a28fb9b4c2f34215
date_modified: 2026-12-23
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

> RepurAgent es un marco multiagente de inteligencia artificial de código abierto con supervisión humana en el bucle, desarrollado por la Universidad de Upsala y colaboradores de REMEDi4ALL para la investigación en reposicionamiento de fármacos. Documentado en una prepublicación de bioRxiv (última versión 2, 13 de agosto de 2026) sin publicación confirmada en Nature, sus resultados comunicados sobre leucemia, COVID-19 y enfermedades raras constituyen evaluaciones computacionales y retrospectivas informadas por los investigadores, y no tratamientos clínicos confirmados.

RepurAgent (también estilizado como Repuragent en su repositorio de código fuente) es un sistema jerárquico de inteligencia artificial multiagente supervisado por humanos, diseñado para apoyar la investigación computacional sobre el reposicionamiento de fármacos, desde la generación de hipótesis hasta el análisis experimental. Desarrollado por investigadores del Grupo de Investigación en Bioinformática Farmacéutica de la Universidad de Uppsala e instituciones europeas colaboradoras dentro del consorcio REMEDi4ALL financiado por la Unión Europea, el sistema combina un agente de planificación y un agente supervisor con cuatro subagentes especializados en investigación, predicción, análisis de datos y elaboración de informes. Al 23 de diciembre de 2026, el proyecto está documentado en una preimpresión en bioRxiv (versión 1 publicada el 22 de abril de 2026; versión 2 publicada el 13 de agosto de 2026), sin ninguna publicación confirmada en revistas revisadas por pares. Su código base local para un solo usuario se distribuye en GitHub bajo la licencia MIT, mientras que su repositorio web complementario no incluye ningún archivo de licencia.

**También conocido como:** Repuragent, Sistema Agéntico para el Reposicionamiento de Fármacos (Drug Repurposing Agentic System), 레퍼에이전트

## Datos clave

- **DOI de la prepublicación:** 10.64898/2026.04.20.719538 (bioRxiv v1 y v2) [1]
- **Última versión de la prepublicación:** v2 (publicada el 2026-08-13) [1]
- **Licencia del repositorio local:** Licencia MIT (pharmbio/repuragent) [5]
- **Licencia del repositorio web:** Sin archivo de licencia (pharmbio/repuragent-web) (al 2026-12-23) [6]

## Datos básicos

- **Desarrolladores:** Grupo de Investigación en Bioinformática Farmacéutica (Universidad de Upsala) y colaboradores de REMEDi4ALL [2]
- **Estado de la prepublicación:** Prepublicación en bioRxiv (v1: 2026-04-22; v2: 2026-08-13); sin publicación revisada por pares confirmada [1]
- **Autor de correspondencia:** Ola Spjuth (Universidad de Upsala) [2]
- **Arquitectura:** Agente de planificación, supervisor y 4 subagentes (investigación, predicción, datos, informes) [1]
- **Licencia del código local:** Licencia MIT (Copyright 2026 pharmb.io) [5]
- **Licencia del código web:** Ninguna detectada [6]
- **Contexto del consorcio:** REMEDi4ALL (subvención de Horizonte Europa 101057442) [1]
- **Infraestructura alojada:** SciLifeLab Serve (requiere aprobación manual de cuenta) [4]

## Descripción general y contexto de investigación de RepurAgent

RepurAgent fue creado por un equipo de investigación multiinstitucional dirigido desde el Departamento de Biociencias Farmacéuticas y el Science for Life Laboratory (SciLifeLab) de la Universidad de Upsala, junto con colaboradores del Instituto Karolinska (Karolinska Institutet), Chemical Biology Consortium Sweden, Fraunhofer ITMP, la Universidad de Helsinki (FIMM), el Centro Médico Universitario de Gotinga (University Medical Centre Göttingen) y Pixl Bio AB.[1][2] SciLifeLab es una infraestructura nacional sueca de investigación en ciencias de la vida fundada en 2010 por el Instituto Karolinska, el Real Instituto de Tecnología KTH (KTH Royal Institute of Technology), la Universidad de Estocolmo y la Universidad de Upsala.[8] El proyecto se fundamenta en herramientas, datos y procedimientos normalizados de trabajo (PNT; SOPs en inglés) desarrollados dentro de REMEDi4ALL, una plataforma de reposicionamiento de fármacos financiada por la Unión Europea mediante la subvención 101057442 de Horizonte Europa.[1][7]

En la declaración de conflictos de intereses de ambas prepublicaciones en bioRxiv, dos autores (Jordi Carreras Puigvert y Ola Spjuth) declaran participación en la propiedad de Pixl Bio AB.[1][2] La documentación del proyecto describe a RepurAgent como un marco de prueba de concepto diseñado para orquestar flujos de trabajo computacionales de múltiples pasos bajo supervisión humana en el bucle (human-in-the-loop), en lugar de sustituir a los científicos humanos o actuar como un modelo autónomo de descubrimiento de fármacos.[1][4]

## Arquitectura multiagente de RepurAgent y actualizaciones de la versión 2

Según las prepublicaciones de bioRxiv y el archivo README del repositorio en GitHub, RepurAgent utiliza un diseño multiagente jerárquico compuesto por un agente de planificación, un agente supervisor y cuatro subagentes especializados.[1][4]

| Componente | Función documentada |
| --- | --- |
| Agente de planificación | Desglosa las solicitudes en flujos de trabajo ejecutables utilizando PNT, bibliografía y episodios previos |
| Agente supervisor | Redacta instrucciones por paso, delega tareas a los subagentes, verifica los resultados y realiza el seguimiento de `plan.md` |
| Agente de investigación | Ejecuta búsquedas bibliográficas, recuperación de PNT, resolución de identificadores de enfermedades y minería de grafos de conocimiento (OpenTargets, ChEMBL, UniProt, Reactome, KEGG, GWAS) |
| Agente de predicción | Ejecuta modelos ADMET preentrenados de CPSign (inhibición de CYP, hERG, Ames, P-gp, PAMPA, BHE/BBB, solubilidad, lipofilicidad) |
| Agente de datos | Inspecciona tablas cargadas, puntúa y clasifica candidatos, ejecuta análisis estadísticos y genera gráficos |
| Agente de informes | Compila los resultados de ejecución en un resumen final vinculado a las evidencias |

El archivo README señala que la versión 2 introdujo seguimiento de planes respaldado por archivos (`plan.md`), un monitor persistente de tareas en la interfaz de usuario, aislamiento de contexto entre el supervisor y los subagentes, y un recuperador combinado de PNT que integra búsqueda BM25 y búsqueda densa ParentDocument a través de 11 documentos de PNT de REMEDi4ALL (ampliados desde 4).[4] La memoria episódica almacena planes exitosos únicamente cuando el usuario selecciona de forma explícita «Remember this plan» («Recordar este plan»), y el estado de la conversación se guarda mediante puntos de control en SQLite.[4] La instancia web multiusuario alojada se ejecuta en SciLifeLab Serve y requiere aprobación manual de cuenta, mientras que la aplicación local para un solo usuario funciona mediante Docker o Python 3.12+ con una clave de API de OpenAI y Java Runtime Environment (para CPSign).[4]

## Estudios de caso informados por los investigadores de RepurAgent (versiones 1 y 2 de la prepublicación)

Ambas prepublicaciones en bioRxiv presentan evaluaciones en tres escenarios de enfermedad, con afirmaciones revisadas y métricas actualizadas entre la versión 1 (publicada el 22 de abril de 2026) y la versión 2 (publicada el 13 de agosto de 2026).[1][2] Todas las cifras que figuran a continuación corresponden a resultados computacionales, retrospectivos o de evaluación por expertos comunicados por los investigadores en las prepublicaciones, y no a eficacia clínica confirmada ni a tratamientos aprobados.[1][2]

- **Leucemia mieloide aguda (LMA; AML en inglés):** En la versión 1 (también reflejada en la página de publicaciones del grupo de Upsala), los investigadores informaron haber recuperado en un plazo de 60 minutos hasta el 97 % de las vías relevantes para la enfermedad identificadas por Google Co-Scientist.[2][3] En la versión 2, el resumen sustituyó esa síntesis por una evaluación ciega realizada por expertos según la cual RepurAgent produjo candidatos más novedosos y mecanísticamente creíbles que un modelo de lenguaje grande (LLM) estándar de referencia.[1]
- **Cribado antiviral para COVID-19 (retrospectivo):** Los investigadores informaron de una colaboración experimental adaptativa que priorizó compuestos sin umbrales predefinidos y detectó factores de confusión omitidos en la revisión manual, con un AUC-ROC reportado de hasta 0,98 en la versión 1 y de hasta 0,99 en la versión 2.[1][2]
- **Deficiencia múltiple de sulfatasas (DMS; MSD en inglés):** A partir de un conjunto de 5000 compuestos, los investigadores informaron haber priorizado 82 candidatos de alta confianza en la versión 1 y 81 en la versión 2, descritos como corroborados por expertos en el dominio.[1][2]

En las notas de revisión de la versión 2, los autores acotaron explícitamente sus afirmaciones, eliminando formulaciones que sugerían un descubrimiento autónomo de extremo a extremo y aclarando que varios criterios de evaluación sirven como indicadores indirectos (proxies) y no como prueba de traslación clínica.[1]

## Estado de publicación, licencias y cuestiones abiertas de RepurAgent

A fecha del 23 de diciembre de 2026, el registro científico principal de RepurAgent confirmado mediante acceso directo es la prepublicación en bioRxiv `10.64898/2026.04.20.719538` (versión 1 publicada el 22 de abril de 2026; versión 2 publicada el 13 de agosto de 2026), que bioRxiv cataloga bajo una licencia CC-BY 4.0 Internacional.[1][2] Durante las verificaciones de fuentes realizadas el 23 de diciembre de 2026 no se confirmó ningún artículo revisado por pares en una revista del grupo Nature ni ningún DOI de Nature; por consiguiente, esta entrada se basa únicamente en las prepublicaciones de bioRxiv y en los registros de los repositorios.[1][2][3]

La inspección directa de los repositorios de GitHub muestra diferencias de licencia a fecha del 23 de diciembre de 2026: el repositorio local para un solo usuario `pharmbio/repuragent` incluye un archivo `LICENSE` que lo sitúa bajo la **Licencia MIT** (`Copyright (c) 2026 pharmb.io`), mientras que el repositorio web complementario `pharmbio/repuragent-web` no contiene ningún archivo `LICENSE`.[4][5][6] La replicación independiente de pruebas comparativas por terceros, la validación prospectiva en laboratorio húmedo o clínica de los candidatos priorizados y el estado de revisión por pares siguen sin confirmarse en las fuentes revisadas.[1][2]

## Preguntas frecuentes

### ¿Se ha publicado RepurAgent en Nature?

En las fuentes consultadas el 23 de diciembre de 2026 no se confirmó ninguna publicación revisada por pares en Nature ni ningún DOI de Nature. El registro científico verificado consiste en la prepublicación de bioRxiv 10.64898/2026.04.20.719538 (versión 1 publicada el 22 de abril de 2026; versión 2 publicada el 13 de agosto de 2026). [1][2][3]

### ¿Demuestran tratamientos clínicos los hallazgos de RepurAgent sobre LMA, COVID-19 o DMS?

No. Los resultados comunicados sobre leucemia mieloide aguda, el cribado retrospectivo de COVID-19 y la deficiencia múltiple de sulfatasas son evaluaciones de prepublicación computacionales, retrospectivas o corroboradas por expertos e informadas por los autores, no ensayos clínicos ni tratamientos médicos confirmados. [1][2]

### ¿Qué licencia de software cubre a RepurAgent en GitHub?

El repositorio local para un solo usuario pharmbio/repuragent se distribuye bajo la Licencia MIT (Copyright 2026 pharmb.io). A fecha del 23 de diciembre de 2026, el repositorio web complementario pharmbio/repuragent-web no incluye un archivo de licencia. [5][6]

### ¿En qué se diferencian las versiones 1 y 2 de bioRxiv?

La versión 2 (13 de agosto de 2026) acotó las afirmaciones relativas al descubrimiento autónomo, aclaró que algunos criterios de valoración son indicadores indirectos, añadió líneas base no agénticas y una evaluación ciega por expertos para LMA, y actualizó las cifras reportadas de un AUC-ROC de hasta 0,98 a 0,99 para COVID-19 y de 82 a 81 candidatos para DMS. [1][2]

## Frases citables

- RepurAgent está documentado en la prepublicación de bioRxiv 10.64898/2026.04.20.719538 (v1 publicada el 22 de abril de 2026; v2 publicada el 13 de agosto de 2026), sin publicación revisada por pares en Nature confirmada a fecha del 23 de diciembre de 2026. [1][2]
- RepurAgent utiliza un agente de planificación, un agente supervisor y cuatro subagentes especializados (investigación, predicción, datos e informes) bajo supervisión humana en el bucle. [1][4]
- El repositorio local pharmbio/repuragent está licenciado bajo la Licencia MIT, mientras que pharmbio/repuragent-web carece de archivo de licencia a fecha del 23 de diciembre de 2026. [5][6]
- RepurAgent se apoya en datos, herramientas y 11 procedimientos normalizados de trabajo del consorcio REMEDi4ALL financiado por la UE (subvención de Horizonte Europa 101057442). [1][4][7]
- En la prepublicación v2 de bioRxiv, los investigadores informaron un AUC-ROC de hasta 0,99 en el cribado retrospectivo de COVID-19 y 81 candidatos priorizados para DMS de un total de 5000 compuestos (frente a 0,98 y 82 en la v1). [1][2]
- Todos los resultados comunicados sobre estudios de caso de enfermedades corresponden a evaluaciones de prepublicación informadas por los autores y no a tratamientos clínicos confirmados. [1][2]

## Cronología

- 2026-04-22: Se publica la versión 1 de la prepublicación en bioRxiv (10.64898/2026.04.20.719538v1). [2]
- 2026-08-13: Se publica la versión 2 de la prepublicación en bioRxiv (10.64898/2026.04.20.719538v2) con afirmaciones acotadas y métricas de validación revisadas. [1]

## Fuentes

1. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v2). bioRxiv. publicado 2026-08-13. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v2 (consultado 2026-12-23; tier 2: academic or news)
2. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing (v1). bioRxiv. publicado 2026-04-22. https://www.biorxiv.org/content/10.64898/2026.04.20.719538v1 (consultado 2026-12-23; tier 2: academic or news)
3. Human-supervised Agentic AI for Hypothesis Generation and Experimental Assistance in Drug Repurposing. Pharmaceutical Bioinformatics Research Group (Uppsala University). publicado 2026-04-20. https://pharmb.io/publication/2026-repuragent/ (consultado 2026-12-23; tier 3: official site)
4. GitHub - pharmbio/repuragent: Multi-agentic AI system for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent (consultado 2026-12-23; tier 3: official site)
5. LICENSE - pharmbio/repuragent. GitHub (pharmbio). https://raw.githubusercontent.com/pharmbio/repuragent/main/LICENSE (consultado 2026-12-23; tier 3: official site)
6. GitHub - pharmbio/repuragent-web: AI Agent for Drug Repurposing. GitHub (pharmbio). https://github.com/pharmbio/repuragent-web (consultado 2026-12-23; tier 3: official site)
7. The European platform for drug repurposing - REMEDi4ALL. REMEDi4ALL. https://remedi4all.org/ (consultado 2026-12-23; tier 2: academic or news)
8. SciLifeLab. Science for Life Laboratory (SciLifeLab). https://www.scilifelab.se/ (consultado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "RepurAgent." Versión 6a9a2e24, 2026-12-23. https://mimirwiki.com/es/wiki/repuragent
---

Canonical page: [https://mimirwiki.com/es/wiki/repuragent](https://mimirwiki.com/es/wiki/repuragent)
