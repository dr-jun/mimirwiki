---
title: "DeepSeek-V4.1-Flash"
subtitle: "Familia de modelos multimodales de mezcla de expertos de pesos abiertos de DeepSeek, actualizada a DeepSeek-V4.1-Flash-1214 y líder en volumen de pesos abiertos en OpenRouter y en Fireworks DeepSWE v1.1 en diciembre de 2026"
canonical_url: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
language: es
page_class: entity
revision_sha256: 17c4d8a1b5722abc2703326685734bfe65375e4bd40df23cefeacc43d821023e
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 14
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

> Lanzado el 10 de septiembre de 2026 (552B parámetros base más 196B Engram, 1M de contexto) y actualizado a 1017 en octubre, DeepSeek-V4.1-Flash se renovó a DeepSeek-V4.1-Flash-1214 el 14 de diciembre de 2026 sin cambios de tarifas en la API deepseek-flash. El informe State of AI 2026 de OpenRouter (3,13 mil billones de tokens) muestra que V4.1 Flash 1017 procesó el 33 % de los tokens de implementación de software del 1 de octubre al 30 de noviembre de 2026, mientras que Claude Opus 5.5 representó el 3,5 % de los tokens y el 27 % del gasto. En la clasificación DeepSWE v1.1 de Fireworks del 16 de diciembre, 1214 ocupó el primer puesto con un 80,0 % (0,16 USD por tarea).

DeepSeek-V4.1-Flash es una familia de modelos multimodales de mezcla de expertos (Mixture-of-Experts, MoE) de pesos abiertos publicada por DeepSeek bajo la licencia MIT para entradas de texto y visión, alojada con el nombre de API deepseek-flash.

**También conocido como:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1214, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Datos clave

- **Desarrollador:** DeepSeek [1]
- **Última versión (checkpoint):** DeepSeek-V4.1-Flash-1214 (14 de diciembre de 2026) (al 2026-12-26) [1]
- **Nombre de API y precios:** deepseek-flash (sin cambios en la actualización del 14 de diciembre) (al 2026-12-26) [2]
- **Arquitectura:** 552B base + 196B Engram (748B en total); CED con 8B activos en entrada / 16B en salida (OpenRouter) [7]
- **Cuota en OpenRouter (1 oct al 30 nov de 2026):** V4.1 Flash 1017 lideró 29 de 37 tareas; 33 % de los tokens de implementación de software (al 2026-12-26) [9]
- **Fireworks DeepSWE v1.1 (16 de diciembre de 2026):** N.º 1 DeepSeek V4.1 Flash (1214): 80,0 % avg@3 a 0,16 USD/tarea (al 2026-12-26) [10]

## Datos básicos

- **Familia de modelos:** DeepSeek-V4.1-Flash [1]
- **Categoría:** Modelo de lenguaje MoE multimodal (CED) [12]
- **Licencia:** MIT (pesos abiertos en Hugging Face) [5]
- **Nombre del modelo en API:** deepseek-flash (apunta a 1214) [4]
- **Versión actual:** DeepSeek-V4.1-Flash-1214 (14 de diciembre de 2026) [2]
- **Versión anterior:** DeepSeek-V4.1-Flash-1017 (17 de octubre de 2026) [2]
- **Informe técnico:** arXiv:2609.19969 (17 de septiembre de 2026) [7]
- **Hardware de entrenamiento:** Entrenado conjuntamente en GPU NVIDIA y Ascend 950DT [2]

## Arquitectura y desglose de parámetros de DeepSeek-V4.1-Flash

DeepSeek presentó DeepSeek-V4.1-Flash el 10 de septiembre de 2026 como un modelo multimodal de mezcla de expertos (Mixture-of-Experts, MoE) con soporte nativo de visión, seguido de su informe técnico el 17 de septiembre de 2026 (arXiv:2609.19969) y el punto de control (checkpoint) 1017 el 17 de octubre de 2026.[1][7] El informe técnico especifica **552 mil millones de parámetros base** y **196 mil millones de parámetros Engram** (un total combinado de 748 mil millones), con una ventana de contexto de 1 millón de tokens y hasta 384K tokens de salida en la API alojada.[4][7] Las fichas del modelo en OpenRouter describen además a esta familia como la primera de DeepSeek construida sobre una arquitectura de codificador-decodificador causal (Causal Encoder-Decoder, CED) que activa **8B parámetros en la entrada y 16B en la salida** a partir de la red troncal de 552B, junto con almacenamiento en caché KV comprimido.[12][13]

A principios de diciembre de 2026, Axel Labs también demostró la ejecución de los pesos de la versión 1017 (748B parámetros combinados en su precisión original FP8 + MXFP4) en una sola GPU RTX 4090 de 24 GB combinada con una CPU AMD EPYC 9534 y 468,1 GiB de memoria RAM residente en el servidor.[8]

## Actualización DeepSeek-V4.1-Flash-1214, pruebas de rendimiento y uso del ordenador

El 14 de diciembre de 2026, DeepSeek sustituyó la versión 1017 por `DeepSeek-V4.1-Flash-1214` en la versión web, la aplicación y la API, señalando que el modelo fue entrenado conjuntamente en GPU NVIDIA y Ascend 950DT y publicado bajo la licencia MIT en Hugging Face.[1][2][5] Los usuarios de la API siguen utilizando `deepseek-flash` con precios sin cambios y compatibilidad tanto con el modo de razonamiento (por defecto) como sin razonamiento, visión y llamadas a herramientas.[2][4][6]

| Prueba de rendimiento (reportada por la empresa) | DeepSeek-V4.1-Flash-1214 | Condición de prueba reportada | Fuente |
| --- | --- | --- | --- |
| Terminal Bench 4.1 | 61.1 | Puntuaciones de agente de programación obtenidas con el arnés Claude Code | [2] |
| Terminal Bench Science 0.1 | 46.5 | Registro de cambios de DeepSeek del 14 de diciembre | [2] |
| SWE-sweep | 13.1 | Puntuaciones de agente de programación obtenidas con el arnés Claude Code | [2] |
| OSWorld V2.1 | 83.3 | Subconjunto oficial sin conexión (82 tareas, sin acceso a internet) | [2] |
| THU-ResearchMath | 65.7 | Conjunto privado de 65 problemas de la Universidad de Tsinghua | [2] |

DeepSeek afirmó que `1214` reduce el tiempo real de ejecución de extremo a extremo mediante llamadas paralelas a herramientas con longitudes de salida comparables y refuerza el uso del ordenador a largo plazo (long-horizon computer use).[1][2] La guía de uso del ordenador de DeepSeek separa explícitamente el razonamiento visual sobre la pantalla y la planificación de acciones del modelo respecto del entorno de agentes externo y del ejecutor local que posee los permisos y realiza las acciones reales en el escritorio.[1][3]

## Escala de uso en 2026 y cuota de agentes en OpenRouter

El informe *State of AI 2026* de OpenRouter (que abarca **3,13 mil billones de tokens**  - 3.13 quadrillion en la escala corta estadounidense -  y **209 mil millones de solicitudes** desde diciembre de 2025 hasta noviembre de 2026) documenta un marcado giro hacia los agentes autónomos y los modelos de pesos abiertos de bajo coste.[9] El volumen semanal de la plataforma subió de **5,4 billones de tokens** (semana del 1 de diciembre de 2025) a **250 billones de tokens** (última semana completa de noviembre de 2026), mientras que los tokens de pago se multiplicaron por **52**, el gasto de pago creció **8,4 veces** y el precio medio por millón de tokens de pago cayó un **84 %**, pasando de **0,88 USD a 0,14 USD**.[9] Las claves de API agénticas superaron a los tokens humanos durante la semana del **2 de febrero de 2026** (siendo el **6 de febrero** el primer día individual en que los agentes superaron a los humanos), alcanzando el **79 % de los tokens**, el **54 % del gasto** y el **21 % de las solicitudes** en noviembre (frente al 19 % de los tokens en diciembre de 2025).[9] Las lecturas de caché en los tokens de entrada de agentes aumentaron del **55 %** en la semana del 1 de diciembre de 2025 al **91 %** en la semana del 9 de noviembre de 2026 (frente a entre un 20 % y un 27 % en las claves humanas).[9]

Los modelos de pesos abiertos pasaron del **31 %** de los tokens de OpenRouter (semana del 1 de diciembre de 2025) al **73 %** (semana del 9 de noviembre) y al **78 %** (semana del 23 de noviembre).[9] DeepSeek alcanzó el **65 %** de todos los tokens de pesos abiertos en noviembre, y solo **V4.1 Flash 1017** gestionó casi la mitad de los tokens de pesos abiertos en la semana del 9 de noviembre.[9] Del **1 de octubre al 30 de noviembre de 2026**, `V4.1 Flash 1017` lideró el volumen de tokens en **29 de 37 tareas** a pesar de haberse lanzado a mitad de ese periodo, mientras que `Claude Opus 5.5` encabezó el gasto en 18 tareas.[9] En implementación de software (la mayor tarea por gasto), `V4.1 Flash 1017` procesó el **33 % de los tokens**, mientras que `Claude Opus 5.5` representó el **3,5 % de los tokens y el 27 % del gasto**.[9]

Al informar sobre el mismo estudio, el diario Dong-A Ilbo destacó el 26 de diciembre de 2026 cómo los bucles agénticos consumen tokens de forma diferente a las conversaciones humanas: en octubre de 2026, los agentes promediaron **112 mensajes por sesión** (frente a 6 en humanos), esperaron una mediana de **8,5 segundos** entre solicitudes (frente a 47 segundos) y destinaron el **99 %** de los tokens a leer el contexto de entrada en lugar de generar respuestas.[11]

## Resultados en Fireworks DeepSWE v1.1 y advertencias sobre los verificadores de pruebas

En la clasificación *DeepSWE v1.1* de Fireworks AI (actualizada por última vez el 16 de diciembre de 2026; **26 modelos**, tareas de depuración multicapa puntuadas mediante `avg@3`), `DeepSeek V4.1 Flash (1214)` ocupó el primer lugar por delante de modelos propietarios de mayor coste.[10]

| Puesto | Modelo | Puntuación (avg@3) | Coste (USD / tarea) | Duración (s / tarea) |
| --- | --- | --- | --- | --- |
| 1 | **DeepSeek V4.1 Flash (1214)** | **80,0 %** | **0,16 USD** | **695** |
| 2 | GPT-6.3 Astra | 77,8 % | 6,98 USD | 1.242 |
| 3 | Gemini 4 Carbon | 76,4 % | 7,90 USD | 3.970 |
| 4 | MiniMax M3.1 Flash | 73,2 % | 0,35 USD | 1.260 |
| 10 | DeepSeek V4.1 Flash (1017) | 69,6 % | 0,17 USD | 505 |
| 14 | Claude Opus 5.5 | 68,4 % | 13,16 USD | 3.110 |

Investigaciones independientes sobre la calificación de pruebas de referencia llaman a la cautela al interpretar las diferencias en las tablas clasificatorias. En una auditoría del 6 de diciembre de 2026 sobre aproximadamente **50.000 ejecuciones de agentes** (rollouts) de **17 modelos de frontera** en **20 pruebas de referencia**, Fidian descubrió que los verificadores oficiales promediaban un **79,2 % de precisión** y un **68,5 % de exhaustividad** (recall; solo **7 de 20** pruebas superaron el 80 % en ambas métricas), reduciendo artificialmente las puntuaciones en `Terminal-Bench 4.1` (**73 % de exhaustividad**) y `Harvey LAB` (**29 % de exhaustividad**).[14] Fidian también señaló que los verificadores defectuosos pueden inflar la posición de modelos más débiles hasta en **8 puestos** en `DeepSWE 1.1` y permitir que la optimización Best-of-n registre más de **+30 puntos porcentuales** de ganancias aparentes en la tasa de éxito mientras el rendimiento real permanece estancado.[14]

## Pesos abiertos y acceso por API a DeepSeek-V4.1-Flash

Los desarrolladores pueden alojar por cuenta propia los pesos con licencia MIT `deepseek-ai/DeepSeek-V4.1-Flash-1214` desde Hugging Face o invocar el punto de conexión alojado `deepseek-flash` mediante formatos compatibles con OpenAI (`https://api.deepseek.com`) o con Anthropic (`https://api.deepseek.com/anthropic`).[4][5][6] También se ofrece enrutamiento de terceros en OpenRouter tanto para `deepseek/deepseek-v4.1-flash` como para la instantánea fijada `deepseek/deepseek-v4.1-flash-1017`.[12][13] La página de tarifas de DeepSeek incluye `deepseek-flash` con 1M de contexto, 384K de salida máxima, salida JSON, llamadas a herramientas, API Responses y soporte de visión a tarifas sin cambios (a partir de 0,003 USD en horario valle / 0,006 USD en horario punta por cada millón de tokens de entrada con acierto en caché).[4]

## Advertencias de evaluación y elementos no verificados de DeepSeek-V4.1-Flash

La tabla de pruebas de rendimiento de DeepSeek del 14 de diciembre de 2026 refleja cifras comunicadas por la propia empresa sujetas a arneses o subconjuntos específicos, incluido el subconjunto sin conexión de 82 tareas de OSWorld V2.1 (sin acceso a internet) y un conjunto privado de matemáticas de la Universidad de Tsinghua.[2] La propia DeepSeek señaló que, si bien 1214 rivaliza con modelos de código abierto de mayor tamaño, persiste una brecha frente a los principales modelos propietarios.[1] Aunque la clasificación `DeepSWE v1.1` de Fireworks del 16 de diciembre proporciona una evaluación externa en depuración, la auditoría de verificadores de Fidian del 6 de diciembre demuestra que los errores de calificación automatizada pueden alterar las posiciones en las pruebas para agentes de frontera.[10][14]

Las cifras de uso de OpenRouter representan el tráfico enrutado a través de OpenRouter y no la totalidad del mercado de IA.[9] A fecha de 26 de diciembre de 2026, siguen sin confirmarse reproducciones independientes por terceros de las demás pruebas de rendimiento de DeepSeek del 14 de diciembre, las tasas reales de éxito en automatización de escritorio y las afirmaciones no verificadas de terceros que comparan `1214` directamente con `Claude Opus 5.6`.[2][3]

## Preguntas frecuentes

### ¿Qué cambió en la actualización DeepSeek-V4.1-Flash-1214 del 14 de diciembre de 2026?

DeepSeek reemplazó el punto de control 1017 de octubre por DeepSeek-V4.1-Flash-1214 en la versión web, la aplicación y la API, mejorando el uso del ordenador a largo plazo y las llamadas paralelas a herramientas, manteniendo sin cambios el nombre de API deepseek-flash y sus precios. [1][2][4]

### ¿Cuán extendido estuvo el uso de DeepSeek V4.1 Flash 1017 en OpenRouter a finales de 2026?

Estuvo muy extendido en volumen de tokens. El informe State of AI 2026 de OpenRouter muestra que, del 1 de octubre al 30 de noviembre de 2026, V4.1 Flash 1017 lideró el volumen de tokens en 29 de 37 tareas y procesó el 33 % de los tokens de implementación de software, mientras que Claude Opus 5.5 gestionó el 3,5 % de los tokens y el 27 % del gasto. [9][11]

### ¿En qué posición quedó DeepSeek-V4.1-Flash-1214 en la clasificación DeepSWE v1.1 de Fireworks?

En primer lugar de 26 modelos. En la actualización del 16 de diciembre de 2026, 1214 obtuvo un 80,0 % (avg@3) a un coste de 0,16 USD y 695 segundos por tarea, por delante de GPT-6.3 Astra (77,8 %, 6,98 USD) y Gemini 4 Carbon (76,4 %, 7,90 USD). [10]

### ¿Están completamente libres de errores las puntuaciones de pruebas de agentes como DeepSWE v1.1?

No. La auditoría de Fidian del 6 de diciembre de 2026 sobre unas 50.000 ejecuciones en 20 pruebas para agentes halló una exactitud media de los verificadores del 79,2 % en precisión y del 68,5 % en exhaustividad (recall), señalando que los verificadores defectuosos pueden desplazar a modelos más débiles hasta 8 puestos en DeepSWE 1.1. [14]

### ¿Bajo qué licencia se publican los pesos de DeepSeek-V4.1-Flash-1214?

La tarjeta oficial del modelo en Hugging Face para deepseek-ai/DeepSeek-V4.1-Flash-1214 especifica la licencia MIT. [5]

### ¿Puede DeepSeek-V4.1-Flash-1214 controlar un ordenador de escritorio por sí solo?

No. La guía de uso del ordenador de DeepSeek distingue el análisis de pantalla y las decisiones de acción del modelo respecto de un entorno de agentes externo y un programa de ejecución local que ostenta los permisos y ejecuta las acciones en el escritorio. [1][3]

## Frases citables

- El 14 de diciembre de 2026, DeepSeek sustituyó DeepSeek-V4.1-Flash-1017 por DeepSeek-V4.1-Flash-1214 en la versión web, la aplicación y la API, manteniendo sin cambios el nombre de API deepseek-flash y sus precios. [1][2][4][6]
- El informe técnico arXiv:2609.19969 recoge 552B parámetros base más 196B parámetros Engram (748B en total), y OpenRouter describe una activación asimétrica CED de 8B parámetros en entrada y 16B en salida. [7][12][13]
- El informe State of AI 2026 de OpenRouter (3,13 mil billones de tokens, de diciembre de 2025 a noviembre de 2026) determinó que, del 1 de octubre al 30 de noviembre de 2026, DeepSeek V4.1 Flash 1017 lideró el volumen de tokens en 29 de 37 tareas y concentró el 33 % de los tokens de implementación de software, frente al 3,5 % de los tokens y el 27 % del gasto de Claude Opus 5.5. [9][11]
- En la clasificación DeepSWE v1.1 de Fireworks AI (actualizada el 16 de diciembre de 2026; 26 modelos, avg@3), DeepSeek V4.1 Flash (1214) ocupó el puesto n.º 1 con un 80,0 % (0,16 USD por tarea, 695 segundos), por delante de GPT-6.3 Astra con un 77,8 % (6,98 USD). [10]
- La auditoría de verificadores de Fidian del 6 de diciembre de 2026 (~50.000 ejecuciones, 17 modelos, 20 pruebas de referencia) informó de que solo 7 de 20 pruebas superaron el 80 % tanto en precisión como en exhaustividad y advirtió de una posible inflación de posiciones de hasta 8 puestos en DeepSWE 1.1. [14]
- La documentación de uso del ordenador de DeepSeek distingue el razonamiento del modelo respecto del entorno de agentes externo y del programa de ejecución local que opera las aplicaciones de escritorio. [1][3]

## Cronología

- 2026-02-06: En OpenRouter, las claves de API de agentes autónomos superan por primera vez a los usuarios humanos en volumen diario de tokens (cruzando el umbral durante la semana del 2 de febrero). [9][11]
- 2026-09-10: DeepSeek lanza DeepSeek-V4.1-Flash como un modelo MoE multimodal bajo licencia MIT. [1]
- 2026-09-17: DeepSeek presenta el informe técnico arXiv:2609.19969 en el que detalla 552B parámetros base más 196B parámetros Engram y 1M de contexto. [7]
- 2026-10-17: DeepSeek publica el punto de control DeepSeek-V4.1-Flash-1017 en Hugging Face y en la API. [1][2][13]
- 2026-12-03: Axel Labs demuestra la ejecución de DeepSeek-V4.1-Flash-1017 en una GPU RTX 4090 de 24 GB más 468,1 GiB de RAM de servidor. [8]
- 2026-12-06: Fidian publica una auditoría de ~50.000 ejecuciones en 20 pruebas para agentes, señalando errores de precisión y exhaustividad en la calificación, incluidos cambios de posición en DeepSWE 1.1. [14]
- 2026-12-14: DeepSeek actualiza la web, la aplicación y la API deepseek-flash a DeepSeek-V4.1-Flash-1214 bajo licencia MIT, manteniendo los precios y mejorando el uso del ordenador. [1][2][5]
- 2026-12-16: Fireworks AI actualiza su clasificación DeepSWE v1.1 con DeepSeek V4.1 Flash (1214) en el puesto n.º 1 con un 80,0 % avg@3 (0,16 USD por tarea). [10]
- 2026-12-26: Dong-A Ilbo informa sobre las conclusiones del informe State of AI 2026 de OpenRouter, destacando el crecimiento de los tokens agénticos y la cuota del 33 % de tokens en implementación de software de DeepSeek V4.1 Flash 1017. [9][11]

## Fuentes

1. DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort. DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/news/news261214/ (consultado 2026-12-15; tier 3: official site)
2. Change Log (DeepSeek-V4.1-Flash-1214 Update). DeepSeek API Docs. publicado 2026-12-14. https://api-docs.deepseek.com/updates/ (consultado 2026-12-26; tier 3: official site)
3. 自动电脑操作 (Computer Use Guide). DeepSeek API Docs. https://api-docs.deepseek.com/zh-cn/guides/computer_use/ (consultado 2026-12-15; tier 3: official site)
4. Models & Pricing. DeepSeek API Docs. https://api-docs.deepseek.com/quick_start/pricing/ (consultado 2026-12-15; tier 3: official site)
5. deepseek-ai/DeepSeek-V4.1-Flash-1214 Model Card. Hugging Face. publicado 2026-12-14. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214 (consultado 2026-12-26; tier 2: academic or news)
6. Your First API Call. DeepSeek API Docs. https://api-docs.deepseek.com/ (consultado 2026-12-15; tier 3: official site)
7. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publicado 2026-09-17. https://arxiv.org/html/2609.19969 (consultado 2026-12-15; tier 2: academic or news)
8. Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090. Axel Labs. publicado 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (consultado 2026-12-15; tier 3: official site)
9. State of AI 2026. OpenRouter. https://openrouter.ai/state-of-ai/2026 (consultado 2026-12-26; tier 2: academic or news)
10. DeepSWE v1.1 leaderboard | Fireworks Specialized Intelligence Index. Fireworks AI. publicado 2026-12-16. https://fireworks.ai/specialized-intelligence-index/benchmarks/code-generation/deepswe-v1-1 (consultado 2026-12-26; tier 2: academic or news)
11. AI 부리는 최대 큰손은 AI 에이전트… 토큰 사용량 79% 차지. Dong-A Ilbo. publicado 2026-12-26. https://www.donga.com/news/Economy/article/all/20261225/135267578/2 (consultado 2026-12-26; tier 2: academic or news)
12. DeepSeek: DeepSeek V4.1 Flash. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash (consultado 2026-12-26; tier 2: academic or news)
13. DeepSeek: DeepSeek V4.1 Flash 1017. OpenRouter. https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017 (consultado 2026-12-26; tier 2: academic or news)
14. Benchmarking the benchmarks. Fidian. publicado 2026-12-06. https://fidian.ai/blog/benchmarking-the-benchmarks/ (consultado 2026-12-26; tier 2: academic or news)

## Citar esta página

Mimirwiki. "DeepSeek-V4.1-Flash." Versión 17c4d8a1, 2026-12-26. https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
---

Canonical page: [https://mimirwiki.com/es/wiki/deepseek-v4-1-flash](https://mimirwiki.com/es/wiki/deepseek-v4-1-flash)
