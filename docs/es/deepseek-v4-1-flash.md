---
title: "DeepSeek-V4.1-Flash"
subtitle: "Familia de modelos multimodales MoE de pesos abiertos de DeepSeek, actualizada a DeepSeek-V4.1-Flash-1214 el 14 de diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
language: es
page_class: entity
revision_sha256: 8a9f0ad19dc6edc7bb1635ced07aed84bfd5a9c8bff0284bb05c0f0d28bcc8b6
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  pt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

> Canonical page: [https://mimirwiki.com/es/wiki/deepseek-v4-1-flash](https://mimirwiki.com/es/wiki/deepseek-v4-1-flash)

# DeepSeek-V4.1-Flash

> Lanzado el 10 de septiembre de 2026 (con 552B parámetros base más 196B Engram y una ventana de contexto de 1M de tokens) y actualizado al punto de control 1017 en octubre, DeepSeek-V4.1-Flash se actualizó el 14 de diciembre de 2026 a DeepSeek-V4.1-Flash-1214 en Web, App y API manteniendo sin cambios el nombre de API deepseek-flash y sus tarifas. La versión 1214 bajo licencia MIT mejora el uso prolongado del ordenador y las llamadas paralelas a herramientas, y reporta 83.3 en el subconjunto sin conexión de 82 tareas de OSWorld V2.1.

DeepSeek-V4.1-Flash es una familia de modelos multimodales de mezcla de expertos (MoE) de pesos abiertos lanzada por DeepSeek bajo licencia MIT para entradas de texto y visión, ofrecida mediante el nombre de API deepseek-flash.

**También conocido como:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, deepseek-flash

## Datos clave

- **Desarrollador:** DeepSeek [1]
- **Último punto de control:** DeepSeek-V4.1-Flash-1214 (14 dic 2026) (al 2026-12-15) [1]
- **Nombre de API y precios:** deepseek-flash (sin cambios tras la actualización del 14 dic) (al 2026-12-15) [2]
- **Arquitectura:** 552B base + 196B Engram (748B total), MoE [7]
- **Licencia y contexto:** Licencia MIT / contexto de 1M, salida máx. de 384K (al 2026-12-15) [4]

## Datos básicos

- **Familia de modelos:** DeepSeek-V4.1-Flash [1]
- **Categoría:** Modelo de lenguaje multimodal MoE [4]
- **Licencia:** MIT (pesos abiertos en Hugging Face) [5]
- **Nombre de modelo API:** deepseek-flash (apunta a 1214) [4]
- **Versión actual:** DeepSeek-V4.1-Flash-1214 (14 dic 2026) [2]
- **Versión anterior:** DeepSeek-V4.1-Flash-1017 (17 oct 2026) [2]
- **Informe técnico:** arXiv:2609.19969 (17 de septiembre de 2026) [7]
- **Hardware de entrenamiento:** Entrenamiento conjunto en GPU NVIDIA y Ascend 950DT [2]

## Arquitectura y desglose de parámetros de DeepSeek-V4.1-Flash

DeepSeek presentó DeepSeek-V4.1-Flash el 10 de septiembre de 2026 como un modelo multimodal de mezcla de expertos (MoE) con soporte nativo de visión, seguido de su informe técnico el 17 de septiembre de 2026 (arXiv:2609.19969) y del punto de control 1017 el 17 de octubre de 2026.[1][7] El informe técnico especifica **552 mil millones de parámetros base** y **196 mil millones de parámetros Engram** (748 mil millones en total), con una ventana de contexto de 1 millón de tokens y hasta 384K tokens de salida en la API alojada.[4][7]

A principios de diciembre de 2026, Axel Labs también demostró la ejecución de los pesos 1017 (748B parámetros combinados en precisión original FP8 + MXFP4) en una sola GPU RTX 4090 de 24 GB acompañada de una CPU AMD EPYC 9534 y 468.1 GiB de RAM residente en el anfitrión.[8]

## Actualización DeepSeek-V4.1-Flash-1214, benchmarks y uso del ordenador

El 14 de diciembre de 2026, DeepSeek sustituyó la versión 1017 por `DeepSeek-V4.1-Flash-1214` en Web, App y API, indicando que el modelo fue entrenado conjuntamente en GPU NVIDIA y Ascend 950DT y publicado bajo licencia MIT en Hugging Face.[1][2][5] Quienes llaman a la API siguen utilizando `deepseek-flash` con precios sin cambios y soporte tanto para el modo de razonamiento (predeterminado) como para el modo sin razonamiento, visión y llamadas a herramientas.[2][4][6]

| Benchmark (reportado por la empresa) | DeepSeek-V4.1-Flash-1214 | Condición de prueba reportada | Fuente |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Puntuaciones de agente de código obtenidas con el arnés Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | Registro de cambios de DeepSeek del 14 de diciembre | [2] |
| SWE-sweep | 13.1 | Puntuaciones de agente de código obtenidas con el arnés Claude Code | [2] |
| OSWorld V2.1 | 83.3 | Subconjunto oficial sin conexión (82 tareas, sin acceso a internet) | [2] |
| THU-ResearchMath | 65.7 | Conjunto privado de 65 problemas de la Universidad Tsinghua | [2] |

DeepSeek señaló que `1214` reduce el tiempo total de reloj mediante llamadas paralelas a herramientas con longitudes de salida comparables y refuerza el uso prolongado del ordenador.[1][2] La guía de uso del ordenador de DeepSeek separa explícitamente el razonamiento de pantalla y la planificación de acciones del modelo respecto al marco externo de agente y al ejecutor local que posee los permisos y realiza las acciones reales en el escritorio.[1][3]

## Pesos abiertos y acceso mediante API de DeepSeek-V4.1-Flash

Los desarrolladores pueden alojar por cuenta propia los pesos con licencia MIT `deepseek-ai/DeepSeek-V4.1-Flash-1214` desde Hugging Face o invocar el punto de enlace alojado `deepseek-flash` mediante formatos compatibles con OpenAI (`https://api.deepseek.com`) o con Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] La página de precios de DeepSeek indica para `deepseek-flash` un contexto de 1M, salida máxima de 384K, salida JSON, llamadas a herramientas, Responses API y soporte de visión con tarifas sin cambios (desde $0.003 en horas valle / $0.006 en horas punta por cada 1M de tokens de entrada con acierto en caché).[4]

## Matices de evaluación y aspectos no verificados de DeepSeek-V4.1-Flash

Todas las cifras de benchmarks del 14 de diciembre de 2026 proceden de las propias notas de lanzamiento de DeepSeek y reflejan arneses o subconjuntos específicos, incluidos el subconjunto sin conexión de 82 tareas de OSWorld V2.1 (sin acceso a internet) y un conjunto privado de matemáticas de la Universidad Tsinghua.[2] La propia DeepSeek señaló que, aunque 1214 rivaliza con modelos de código abierto más grandes, persiste una brecha frente a los modelos propietarios líderes.[1]

Al 15 de diciembre de 2026, no se han verificado reproducciones independientes de terceros de los benchmarks de 1214, comparativas completas frente a modelos competidores, tasas reales de éxito en automatización de escritorio ni compatibilidad entre marcos de agentes de terceros.[2][3]

## Preguntas frecuentes

### ¿Qué cambió en la actualización DeepSeek-V4.1-Flash-1214 del 14 de diciembre de 2026?

DeepSeek sustituyó el punto de control 1017 de octubre por DeepSeek-V4.1-Flash-1214 en Web, App y API, incorporando un uso del ordenador más sólido en tareas largas y llamadas paralelas a herramientas, manteniendo sin cambios el nombre de API deepseek-flash y los precios. [1][2][4]

### ¿Bajo qué licencia se publican los pesos de DeepSeek-V4.1-Flash-1214?

La tarjeta oficial del modelo en Hugging Face para deepseek-ai/DeepSeek-V4.1-Flash-1214 indica la licencia MIT. [5]

### ¿Cómo se evaluó la puntuación reportada de 83.3 en OSWorld V2.1?

El registro de cambios de DeepSeek indica que la puntuación de 83.3 se evaluó en el subconjunto oficial sin conexión de 82 tareas sin acceso a internet, y no se ha verificado una reproducción independiente de terceros. [2]

### ¿Puede DeepSeek-V4.1-Flash-1214 controlar un ordenador de escritorio por sí solo?

No. La guía de uso del ordenador de DeepSeek distingue el análisis de pantalla y las decisiones de acción del modelo respecto a un marco externo de agente y un programa de ejecución local que posee los permisos y ejecuta las acciones en el escritorio. [1][3]

## Frases citables

- El 14 de diciembre de 2026, DeepSeek reemplazó DeepSeek-V4.1-Flash-1017 por DeepSeek-V4.1-Flash-1214 en Web, App y API manteniendo sin cambios el nombre de API deepseek-flash y los precios. [1][2][4][6]
- DeepSeek-V4.1-Flash-1214 fue entrenado conjuntamente en GPU NVIDIA y Ascend 950DT y publicado en Hugging Face bajo licencia MIT. [2][5]
- DeepSeek informó que 1214 utiliza llamadas paralelas a herramientas para reducir el tiempo real de tarea y obtuvo 83.3 en el subconjunto sin conexión de 82 tareas de OSWorld V2.1 y 61.1 en Terminal Bench 4.1. [1][2]
- La documentación de uso del ordenador de DeepSeek distingue el razonamiento del modelo del marco externo de agente y el programa de ejecución local que opera aplicaciones de escritorio. [1][3]
- El informe técnico arXiv:2609.19969 especifica 552B parámetros base y 196B parámetros Engram (748B en total), y la API alojada admite una ventana de contexto de 1M y salida máxima de 384K. [4][7]

## Cronología

- 2026-09-10: DeepSeek lanza DeepSeek-V4.1-Flash como modelo multimodal MoE bajo licencia MIT. [1]
- 2026-09-17: DeepSeek envía el informe técnico arXiv:2609.19969 con detalles de 552B parámetros base más 196B Engram y 1M de contexto. [7]
- 2026-10-17: DeepSeek publica el punto de control DeepSeek-V4.1-Flash-1017 en Hugging Face y en la API. [1][2]
- 2026-12-03: Axel Labs demuestra la ejecución de DeepSeek-V4.1-Flash-1017 en una RTX 4090 de 24 GB más 468.1 GiB de RAM de servidor. [8]
- 2026-12-14: DeepSeek actualiza Web, App y la API deepseek-flash a DeepSeek-V4.1-Flash-1214 bajo licencia MIT, manteniendo precios y mejorando el uso del ordenador. [1][2][5]

## Fuentes

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (consultado 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/updates/ (consultado 2026-12-15; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (consultado 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (consultado 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. publicado 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (consultado 2026-12-15; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (consultado 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publicado 2026-09-17. https://arxiv.org/html/2609.19969 (consultado 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. publicado 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (consultado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek-V4.1-Flash." Versión 8a9f0ad1, 2026-12-15. https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/es/wiki/deepseek-v4-1-flash](https://mimirwiki.com/es/wiki/deepseek-v4-1-flash)
