---
title: "AMD Project MOAT"
subtitle: "Iniciativa de código abierto de AMD que utiliza agentes de programación para portar repositorios CUDA a HIP y ROCm"
canonical_url: https://mimirwiki.com/es/wiki/amd-project-moat
language: es
page_class: entity
revision_sha256: 1fedc8898705ee435cc41f3d68c999a859390109adcbe4df6cb53d947c7cafd6
date_modified: 2026-12-14
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/amd-project-moat.md
  txt: https://mimirwiki.com/es/wiki/amd-project-moat.txt
  json: https://mimirwiki.com/es/wiki/amd-project-moat.json
  jsonld: https://mimirwiki.com/es/wiki/amd-project-moat.jsonld
translations:
  en: https://mimirwiki.com/wiki/amd-project-moat
  ko: https://mimirwiki.com/ko/wiki/amd-project-moat
  ja: https://mimirwiki.com/ja/wiki/amd-project-moat
  zh: https://mimirwiki.com/zh/wiki/amd-project-moat
  de: https://mimirwiki.com/de/wiki/amd-project-moat
  fr: https://mimirwiki.com/fr/wiki/amd-project-moat
  pt: https://mimirwiki.com/pt/wiki/amd-project-moat
  ru: https://mimirwiki.com/ru/wiki/amd-project-moat
  it: https://mimirwiki.com/it/wiki/amd-project-moat
  hi: https://mimirwiki.com/hi/wiki/amd-project-moat
  ar: https://mimirwiki.com/ar/wiki/amd-project-moat
---

> Canonical page: [https://mimirwiki.com/es/wiki/amd-project-moat](https://mimirwiki.com/es/wiki/amd-project-moat)

# AMD Project MOAT

> En una entrada de blog técnico del 11 de diciembre de 2026 con resultados al 30 de noviembre de 2026, AMD informó que Project MOAT evaluó 587 repositorios candidatos, adoptó 179 en la organización AMD-Ecosystem de GitHub, compiló y superó las pruebas en GPU AMD para 127 adaptaciones, abrió 119 solicitudes de extracción (PR) en origen y logró 38 fusiones o integraciones (incluidos FAISS de Meta y barney y cuBQL de NVIDIA).

AMD Project MOAT es una iniciativa y un marco de herramientas de código abierto (`AMD-Ecosystem/moat`) creado por AMD que orquesta agentes de programación para portar repositorios de software GPU CUDA de código abierto a la pila HIP y ROCm de AMD.

**También conocido como:** Project MOAT, AMD-Ecosystem/moat

## Datos clave

- **Desarrollador:** AMD (ROCm / AMD-Ecosystem) [1]
- **Fecha de anuncio:** 11 de diciembre de 2026 (datos al 30 de noviembre) [1]
- **Repositorios adoptados y portados:** 179 adoptados; 127 superan pruebas en GPU [1]
- **PR en repositorios originales:** 119 abiertas; 38 fusionadas o integradas [1]
- **Pila de software objetivo:** HIP y AMD ROCm [2]

## Datos básicos

- **Nombre del proyecto:** AMD Project MOAT [1]
- **Organización:** AMD (AMD-Ecosystem) [1]
- **Pila objetivo:** HIP / ROCm [2]
- **Agentes utilizados:** Agentes de programación comerciales (Claude Code, Codex) [1]
- **Adaptaciones probadas en GPU:** 127 de 179 repositorios adoptados (al 30 de noviembre de 2026) [1]
- **PR fusionadas en origen:** 38 de 119 abiertas (al 30 de noviembre de 2026) [1]

## Cómo Project MOAT utiliza HIP, HIPIFY y agentes de programación

AMD Project MOAT (`AMD-Ecosystem/moat`) es una herramienta de orquestación de código abierto diseñada para dirigir agentes de programación estándar como Claude Code o Codex mientras registra el estado de adaptación de cada repositorio, de modo que el trabajo pueda reanudarse entre distintas máquinas.[1] Se apoya en la interfaz de cómputo heterogéneo para portabilidad de AMD (HIP), las utilidades de traducción HIPIFY y la pila de programación ROCm, que permiten que el código GPU en C++ escrito para CUDA apunte a GPU de AMD junto con hardware de NVIDIA.[2][3][4][5][6]

Más allá de la traducción de código, AMD informó haber documentado 93 patrones de fallos en tiempo de ejecución (entre más de 330 entradas) en una habilidad abierta de IA de AMD para orientar a futuros desarrolladores humanos y agentes.[1]

## Diferencia entre finalización de portación, pruebas en hardware y fusiones en origen

El informe de AMD del 11 de diciembre de 2026 (con cifras al 30 de noviembre de 2026) separa los distintos hitos de la adaptación de software GPU en lugar de tratarlos como equivalentes.[1] De 587 repositorios candidatos evaluados, AMD adoptó y bifurcó 179 en la organización AMD-Ecosystem de GitHub.[1]

De esos 179 proyectos, 127 adaptaciones se compilaron y superaron sus propias suites de pruebas en GPU de AMD (incluidas 105 que aprobaron en ambos anchos de wavefront de AMD y en Windows).[1] A continuación, AMD abrió 119 solicitudes de extracción ante los responsables originales, de las cuales 38 se habían fusionado o integrado hasta la fecha del informe, incluidos FAISS de Meta y barney y cuBQL de NVIDIA.[1]

## Consumo de tokens y detección de errores en proyectos originales

AMD reveló que la campaña de adaptación consumió aproximadamente 111 millones de tokens de agentes y registró 1.992 compilaciones fallidas durante las iteraciones automatizadas.[1] El proceso de pruebas permitió descubrir al menos 70 errores latentes en proyectos de código abierto adaptados, presentar 45 incidencias contra ROCm y las bibliotecas de GPU de AMD, e identificar 8 errores de compilación en LLVM.[1]

## Mantenimiento a largo plazo y rendimiento sin confirmar

Al 14 de diciembre de 2026, siguen sin verificarse el mantenimiento continuo de las adaptaciones fusionadas por parte de los propietarios externos de los repositorios, el resultado de aceptación de las solicitudes de extracción aún abiertas y las pruebas independientes de rendimiento y compatibilidad por carga de trabajo en todos los repositorios portados.[1]

## Preguntas frecuentes

### ¿Cuál es la diferencia entre una adaptación completada, superar las pruebas en GPU y una fusión en origen en Project MOAT?

La adopción consiste en bifurcar un repositorio en AMD-Ecosystem (179); la prueba en hardware significa compilarlo y superar su suite de pruebas en GPU de AMD (127); la fusión en origen indica que los mantenedores del proyecto original aceptaron la solicitud de extracción (38 de 119 abiertas). [1]

### ¿A qué pila de software porta Project MOAT el código CUDA?

Project MOAT porta repositorios CUDA a la pila de software HIP (Heterogeneous-Compute Interface for Portability) y ROCm de AMD, complementando herramientas como HIPIFY. [2][3][4][5]

### ¿Qué agentes de programación utilizó AMD en Project MOAT?

AMD señaló que MOAT es una herramienta de código abierto en AMD-Ecosystem/moat que dirige agentes de programación estándar como Claude Code o Codex mientras registra el estado del proyecto. [1]

### ¿Qué errores se descubrieron durante el esfuerzo de portación de Project MOAT de AMD?

AMD informó haber encontrado al menos 70 errores latentes en los proyectos portados, presentado 45 incidencias contra ROCm y bibliotecas de GPU de AMD, e identificado 8 errores en el compilador LLVM. [1]

## Frases citables

- El 11 de diciembre de 2026, AMD informó que Project MOAT evaluó 587 repositorios CUDA, adoptó 179 en AMD-Ecosystem y logró 127 adaptaciones que superaron sus propias suites de pruebas en GPU de AMD al 30 de noviembre de 2026. [1]
- AMD abrió 119 solicitudes de extracción en origen mediante Project MOAT, con 38 fusionadas o integradas al 30 de noviembre de 2026, incluidos FAISS de Meta y barney y cuBQL de NVIDIA. [1]
- Project MOAT utiliza herramientas de orquestación de código abierto (AMD-Ecosystem/moat) para dirigir agentes de programación como Claude Code o Codex al portar código CUDA a AMD HIP y ROCm. [1][2][5]
- AMD informó que Project MOAT utilizó alrededor de 111 millones de tokens de agentes, registró 1.992 compilaciones fallidas y descubrió al menos 70 errores latentes en proyectos, 45 incidencias en ROCm y bibliotecas y 8 errores del compilador LLVM. [1]

## Cronología

- 2026-11-21: AMD publica la documentación actualizada de la Guía de Programación de ROCm para el desarrollo de GPU con HIP y ROCm. [6]
- 2026-11-30: Fecha de corte de las métricas de Project MOAT: 179 repositorios adoptados, 127 aprobados en pruebas de GPU AMD, 119 PR abiertas y 38 fusionadas. [1]
- 2026-12-11: AMD anuncia públicamente los resultados de Project MOAT en el blog oficial de ROCm. [1]

## Fuentes

1. Project MOAT: Porting CUDA Repositories to HIP with Coding Agents. AMD ROCm Blog. publicado 2026-12-11. https://rocm.blogs.amd.com/software-tools-optimization/moat-agent-ports/README.html (consultado 2026-12-14; tier 3: official site)
2. HIP Porting Guide. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/how-to/hip_porting_guide.html (consultado 2026-12-14; tier 3: official site)
3. HIP Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/latest/ (consultado 2026-12-14; tier 3: official site)
4. HIPIFY Documentation. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIPIFY/en/latest/index.html (consultado 2026-12-14; tier 3: official site)
5. What is HIP?. AMD ROCm Documentation. https://rocm.docs.amd.com/projects/HIP/en/develop/what_is_hip.html (consultado 2026-12-14; tier 3: official site)
6. AMD ROCm Programming Guide. AMD. publicado 2026-11-21. https://rocm-handbook.amd.com/_/downloads/amd-rocm-programming-guide/en/latest/pdf/ (consultado 2026-12-14; tier 3: official site)

## Citar esta página

Mimirwiki. "AMD Project MOAT." Versión 1fedc889, 2026-12-14. https://mimirwiki.com/es/wiki/amd-project-moat
---

Canonical page: [https://mimirwiki.com/es/wiki/amd-project-moat](https://mimirwiki.com/es/wiki/amd-project-moat)
