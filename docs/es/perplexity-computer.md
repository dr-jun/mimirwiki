---
title: "Perplexity Computer"
subtitle: "Suite de agentes de IA multipaso de Perplexity que abarca orquestación en la nube y ejecución local con Portable Computer"
canonical_url: https://mimirwiki.com/es/wiki/perplexity-computer
language: es
page_class: entity
revision_sha256: cf25d4f5c2cd8880c204f4642328badbd94cbb3d4cd3a3e058f1eeaac514967b
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/perplexity-computer.md
  txt: https://mimirwiki.com/es/wiki/perplexity-computer.txt
  json: https://mimirwiki.com/es/wiki/perplexity-computer.json
  jsonld: https://mimirwiki.com/es/wiki/perplexity-computer.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-computer
  ko: https://mimirwiki.com/ko/wiki/perplexity-computer
  ja: https://mimirwiki.com/ja/wiki/perplexity-computer
  zh: https://mimirwiki.com/zh/wiki/perplexity-computer
  de: https://mimirwiki.com/de/wiki/perplexity-computer
  fr: https://mimirwiki.com/fr/wiki/perplexity-computer
  pt: https://mimirwiki.com/pt/wiki/perplexity-computer
  ru: https://mimirwiki.com/ru/wiki/perplexity-computer
  it: https://mimirwiki.com/it/wiki/perplexity-computer
  hi: https://mimirwiki.com/hi/wiki/perplexity-computer
  ar: https://mimirwiki.com/ar/wiki/perplexity-computer
---

> Canonical page: [https://mimirwiki.com/es/wiki/perplexity-computer](https://mimirwiki.com/es/wiki/perplexity-computer)

# Perplexity Computer

> En diciembre de 2026, NVIDIA publicó una entrada en su blog corporativo detallando el despliegue interno de Perplexity Computer sobre computación acelerada de NVIDIA y modelos abiertos Nemotron, informando miles de registros de empleados en cuatro días. Mientras que Perplexity Computer en la nube enruta consultas complejas entre múltiples modelos en centros de datos, Portable Computer (lanzado para Windows el 14 de septiembre de 2026) se ejecuta localmente con escalado sujeto a aprobación hacia más de 15 modelos en la nube o búsqueda web.

Perplexity Computer es una línea de productos de agentes de tareas con IA multipaso desarrollada por Perplexity que combina investigación web, manejo de archivos y flujos de trabajo con aplicaciones conectadas. Incluye la versión alojada en la nube Perplexity Computer y Portable Computer, un agente de escritorio de enfoque local primero que ejecuta modelos y orquestación en equipos compatibles con Windows y Linux.

**También conocido como:** Perplexity Portable Computer, Portable Computer

## Datos clave

- **Desarrollador:** Perplexity [1]
- **Ediciones del producto:** Perplexity Computer (nube); Portable Computer (local) [1]
- **Soporte de SO local:** Windows y Linux (Windows lanzado el 14 de sep de 2026) [2]
- **Infraestructura de hardware:** GPU en la nube de NVIDIA; DGX Spark, RTX Spark, GPU RTX (al 2026-12-15) [5]
- **Modelos locales:** PPLX 27B y Qwen 27B en local; integración con Nemotron (al 2026-12-15) [2]

## Datos básicos

- **Suite de producto:** Perplexity Computer [1]
- **Desarrollador:** Perplexity [1]
- **Categoría:** Agente de tareas de IA multipaso [1]
- **Edición local:** Portable Computer (Windows, Linux) [2]
- **Lanzamiento en Windows:** 14 de septiembre de 2026 [3]
- **Escalado en la nube:** Enrutamiento sujeto a aprobación hacia más de 15 modelos en la nube [2]
- **Socio de cómputo:** NVIDIA (Dynamo, FlashInfer, CuTeDSL, Nemotron) [5]

## Modo en la nube de Perplexity Computer frente al diseño local primero de Portable Computer

Perplexity Computer amplía [Perplexity](https://mimirwiki.com/es/wiki/perplexity) desde la búsqueda de un solo turno hacia agentes de tareas multipaso capaces de coordinar investigación web, archivos locales, aplicaciones conectadas y flujos programados.[1][2] Su arquitectura divide el procesamiento de datos entre la ejecución alojada en la nube y la edición local primero **Portable Computer** (lanzada para Windows el 14 de septiembre de 2026 junto con soporte para Linux).[2][3][6]

| Dimensión | Perplexity Computer (Nube) | Portable Computer (Local primero) | Fuente |
| --- | --- | --- | --- |
| Entorno de ejecución | Nube de Perplexity sobre GPU de NVIDIA (Dynamo, FlashInfer, CuTeDSL) | Equipo compatible con Windows o Linux (p. ej., DGX Spark, RTX Spark, GPU RTX) | [2][5][6] |
| Ejecución de modelos | Enrutamiento multimodelo entre modelos en la nube | Ejecuta localmente el entorno de agente, orquestador, planificador y PPLX 27B o Qwen 27B | [2][5] |
| Privacidad de datos y escalado | Controles de acceso empresarial gestionados en la nube | Mantiene archivos y pasos en local por defecto; solicita aprobación del usuario antes de buscar en la web o enrutar a más de 15 modelos en la nube | [2][5] |
| Automatización recurrente | Orquestación de tareas en la nube | Admite tareas locales recurrentes programadas en el equipo del usuario | [2] |

## Despliegue interno en NVIDIA y pila de computación acelerada

En una publicación de blog corporativo de diciembre de 2026, NVIDIA detalló cómo Perplexity Computer se ejecuta sobre computación acelerada de NVIDIA y modelos abiertos NVIDIA Nemotron tanto en la nube como en el escritorio, y reveló que NVIDIA adoptó la plataforma internamente en operaciones de campo, estrategia ejecutiva, cumplimiento normativo y flujos de automatización.[5] NVIDIA informó que un lanzamiento interno global generó miles de registros de empleados en cuatro días.[5]

Para equipos de enfoque local que manejan cargas sensibles en sus propias instalaciones, NVIDIA señaló que ejecutar Portable Computer en hardware DGX Spark y RTX Spark ofrece inferencia local con coste marginal cero y escalado híbrido opcional hacia modelos en la nube cuando se requiere una investigación más amplia.[5][6]

## Enrutamiento de modelos en Perplexity Computer y actualizaciones de Skills Marketplace

El registro de cambios de Perplexity del 21 de septiembre de 2026 introdujo Effort Mode, compatibilidad con GPT-6 Astra y un Skills Marketplace junto con actualizaciones continuas del agente.[4] Dentro de Portable Computer, el orquestador local solicita aprobación explícita del usuario (`Allow` o `Deny`) cada vez que un paso individual debe salir del dispositivo, como publicar un resumen en Slack o realizar una búsqueda web en directo, devolviendo el resultado con comprobantes a la ejecución local.[2]

## Alcance de la cobertura de Perplexity Computer y elementos no verificados

Este artículo se basa en la documentación oficial del producto y el registro de cambios de Perplexity, junto con las publicaciones de blog corporativo de NVIDIA de septiembre y diciembre de 2026.[1][2][3][4][5][6]

Al 15 de diciembre de 2026, siguen sin confirmarse de forma independiente por terceros la reproducción de las cifras internas de productividad de NVIDIA, la elegibilidad por nivel de cuenta y tarifas por región, así como pruebas comparativas independientes de inferencia local en distintas configuraciones de GPU de consumo.[2][5]

## Preguntas frecuentes

### ¿En qué se diferencia el procesamiento de datos entre Perplexity Computer y Portable Computer?

Perplexity Computer en la nube ejecuta inferencia multimodelo en la infraestructura en la nube de Perplexity respaldada por NVIDIA, mientras que Portable Computer ejecuta el entorno de agente, el orquestador y modelos de clase 27B localmente en Windows o Linux y solicita aprobación del usuario antes de recurrir a la búsqueda web externa o a modelos en la nube. [2][5]

### ¿Qué modelos locales y sistemas operativos admite Portable Computer?

La página del producto de Perplexity enumera soporte para Windows (lanzado el 14 de septiembre de 2026) y Linux, ejecutando localmente los modelos PPLX 27B o Qwen 27B con integración de Nemotron y escalado opcional a más de 15 modelos en la nube. [2][3][6]

### ¿Cómo utiliza NVIDIA internamente Perplexity Computer?

En diciembre de 2026, NVIDIA informó que desplegó Perplexity Computer internamente en equipos de operaciones, estrategia, cumplimiento y automatización sobre GPU en la nube de NVIDIA y sistemas locales DGX Spark y RTX Spark, registrando miles de altas de empleados en cuatro días. [5]

### ¿Puede Portable Computer acceder a la web o a aplicaciones externas como Slack?

Sí, mediante aprobación previa: el orquestador local se detiene y pide al usuario permitir o denegar cualquier paso individual que envíe datos a aplicaciones externas o realice una búsqueda web en directo, manteniendo el resto de los pasos en el dispositivo local. [2]

## Frases citables

- Perplexity Computer es la línea de productos de agentes de tareas con IA multipaso de Perplexity, integrada por ejecución alojada en la nube y el agente de escritorio local primero Portable Computer. [1][2]
- Portable Computer se lanzó en Windows el 14 de septiembre de 2026 junto con soporte para Linux, ejecutando modelos locales de 27B y orquestación con escalado sujeto a aprobación hacia más de 15 modelos en la nube. [2][3][6]
- NVIDIA informó en diciembre de 2026 que Perplexity Computer funciona sobre computación acelerada de NVIDIA y modelos abiertos Nemotron, y atrajo miles de registros internos de empleados de NVIDIA en cuatro días. [5]
- El registro de cambios de Perplexity del 21 de septiembre de 2026 incorporó Effort Mode, compatibilidad con GPT-6 Astra y un Skills Marketplace. [4]

## Cronología

- 2026-09-14: Perplexity y NVIDIA anuncian la disponibilidad de Portable Computer para equipos Windows con tecnología NVIDIA RTX. [3][6]
- 2026-09-21: Perplexity lanza Effort Mode, la integración con GPT-6 Astra y Skills Marketplace en su registro de cambios. [4]
- 2026-12-08: NVIDIA publica una entrada de blog detallando la pila de computación acelerada de NVIDIA para Perplexity Computer y su despliegue interno en NVIDIA. [5]

## Fuentes

1. Perplexity Computer: The AI agent that handles any task. Perplexity. https://www.perplexity.ai/hub/products/computer (consultado 2026-12-15; tier 3: official site)
2. Portable Computer: Local-First AI. Perplexity. https://www.perplexity.ai/en-GB/hub/products/portable-computer (consultado 2026-12-15; tier 3: official site)
3. Portable Computer for Windows is here. Perplexity. publicado 2026-09-14. https://www.perplexity.ai/en-GB/hub/blog/portable-computer-for-windows-is-here (consultado 2026-12-15; tier 3: official site)
4. Effort Mode, GPT-6 Astra & Skills Marketplace. Perplexity. publicado 2026-09-21. https://www.perplexity.ai/changelog/effort-mode-gpt-6-astra-and-skills-marketplace (consultado 2026-12-15; tier 3: official site)
5. Perplexity Computer Runs on NVIDIA Accelerated Computing, Speeding Productivity at NVIDIA. NVIDIA Blog. publicado 2026-12-08. https://blogs.nvidia.com/blog/perplexity-computer-accelerated-computing-productivity/ (consultado 2026-12-15; tier 3: official site)
6. Perplexity Portable Computer Is Now Available on Windows, Powered by NVIDIA RTX. NVIDIA Blog. publicado 2026-09-14. https://blogs.nvidia.com/blog/local-ai-perplexity-windows-pcs/ (consultado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "Perplexity Computer." Versión cf25d4f5, 2026-12-15. https://mimirwiki.com/es/wiki/perplexity-computer
---

Canonical page: [https://mimirwiki.com/es/wiki/perplexity-computer](https://mimirwiki.com/es/wiki/perplexity-computer)
