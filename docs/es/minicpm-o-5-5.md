---
title: "MiniCPM-o 5.5"
subtitle: "Modelo de IA abierto que escucha, mira y habla al mismo tiempo"
canonical_url: https://mimirwiki.com/es/wiki/minicpm-o-5-5
language: es
page_class: entity
revision_sha256: 1657189ef72aadc4a54823e47ecbbe08329d155b56b1b9e6e06105707e8ea3f4
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/minicpm-o-5-5.md
  txt: https://mimirwiki.com/es/wiki/minicpm-o-5-5.txt
  json: https://mimirwiki.com/es/wiki/minicpm-o-5-5.json
  jsonld: https://mimirwiki.com/es/wiki/minicpm-o-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/minicpm-o-5-5
  ko: https://mimirwiki.com/ko/wiki/minicpm-o-5-5
  ja: https://mimirwiki.com/ja/wiki/minicpm-o-5-5
  zh: https://mimirwiki.com/zh/wiki/minicpm-o-5-5
  de: https://mimirwiki.com/de/wiki/minicpm-o-5-5
  fr: https://mimirwiki.com/fr/wiki/minicpm-o-5-5
  pt: https://mimirwiki.com/pt/wiki/minicpm-o-5-5
  ru: https://mimirwiki.com/ru/wiki/minicpm-o-5-5
  it: https://mimirwiki.com/it/wiki/minicpm-o-5-5
  hi: https://mimirwiki.com/hi/wiki/minicpm-o-5-5
  ar: https://mimirwiki.com/ar/wiki/minicpm-o-5-5
---

> Canonical page: [https://mimirwiki.com/es/wiki/minicpm-o-5-5](https://mimirwiki.com/es/wiki/minicpm-o-5-5)

# MiniCPM-o 5.5

> MiniCPM-o 5.5 es un modelo abierto de IA que escucha y habla al mismo tiempo, cuyos pesos gratuitos bajo Licencia Apache 2.0 se publicaron el 29 de diciembre de 2026. Reacciona de inmediato cuando el usuario interrumpe o cambia una petición, e invoca herramientas como la búsqueda sin dejar de hablar. El modelo cuenta con 35 000 millones de parámetros (valores numéricos internos aprendidos) y activa unos 3000 millones a la vez. Sus desarrolladores afirman que MiniCPM-o 5.5 puede ejecutarse localmente en un iPad M4. Sus etiquetas oficiales de idioma incluyen únicamente inglés y chino.

MiniCPM-o 5.5 es un modelo abierto de inteligencia artificial (IA) que procesa de forma continua vídeo de cámara y audio en tiempo real mientras habla y utiliza herramientas externas. Investigadores del grupo THUNLP de la Universidad de Tsinghua y de la empresa china de IA ModelBest desarrollaron MiniCPM-o 5.5 como una nueva entrega de la serie MiniCPM-o. ModelBest abrió primero el acceso mediante API el 23 de diciembre de 2026, y OpenBMB publicó los pesos descargables del modelo bajo la Licencia Apache 2.0 el 29 de diciembre de 2026.

**También conocido como:** MiniCPM-o-5_5, OpenBMB MiniCPM-o, ModelBest MiniCPM-o 5.5, 미니CPM-o 5.5

## Datos clave

- **Lanzamiento de la API:** 23 de diciembre de 2026 [1]
- **Publicación de los pesos del modelo:** 29 de diciembre de 2026 (Hugging Face y ModelScope) [1]
- **Licencia:** Licencia Apache 2.0 (código y pesos del modelo gratuitos) [2]
- **Tamaño del modelo:** 35 000 millones de parámetros totales, unos 3000 millones activos por paso (35B-A3B MoE) [6]
- **Etiquetas oficiales de idioma:** Solo inglés y chino (al 2026-12-30) [2]
- **Formatos de pesos:** BF16, GGUF, GPTQ, AWQ e INT4 [2]

## Datos básicos

- **Desarrollador:** Universidad de Tsinghua THUNLP y ModelBest (OpenBMB) [6]
- **Fecha de lanzamiento de la API:** 2026-12-23 [1]
- **Fecha de publicación de los pesos:** 2026-12-29 [1]
- **Licencia:** Licencia Apache 2.0 [2]
- **Arquitectura:** Mezcla de expertos (Mixture-of-Experts, MoE) 35B-A3B [1]
- **Parámetros totales:** 35 000 millones [6]
- **Parámetros activos:** Unos 3000 millones por paso de inferencia [6]
- **Ventana de contexto:** 256K tokens (según informó Sina) [7]
- **Etiquetas oficiales de idioma:** Inglés, chino [2]
- **Formatos publicados:** BF16, GGUF, GPTQ, AWQ, INT4 [2]
- **Objetivo de memoria en dispositivo:** 7,58 GiB tras la optimización (reducido desde 42,4 GiB, cifra de los desarrolladores) [1]
- **Aplicación de escritorio complementaria:** CPM-o Desktop (Apache 2.0) [5]

## Qué es MiniCPM-o 5.5

MiniCPM-o 5.5 es un modelo multimodal abierto de IA que observa vídeo en directo, escucha audio, habla e invoca herramientas externas al mismo tiempo.[1][2] El laboratorio de procesamiento del lenguaje natural de la Universidad de Tsinghua (THUNLP) y la empresa china de IA ModelBest crearon el modelo dentro del proyecto OpenBMB.[1][6] Los desarrolladores describen MiniCPM-o 5.5 como lo que denominan el primer modelo agente omnimodal nativo de dúplex completo (full-duplex) del mundo.[1][6]

ModelBest presentó MiniCPM-o 5.5 en su evento TechDay el 23 de diciembre de 2026, habilitando una demostración en línea y una API para desarrolladores.[1][6] Seis días después, el 29 de diciembre de 2026, OpenBMB liberó como código abierto los pesos descargables del modelo, la documentación y las guías de despliegue.[1] Informes previos de Pandaily y Sina del 24 de diciembre cubrieron el lanzamiento de la API antes de que los archivos descargables se hicieran públicos.[6][7] La siguiente tabla resume las especificaciones principales publicadas en el GitHub y el Hugging Face de OpenBMB, así como en notas de prensa, a fecha de 30 de diciembre de 2026.[1][2][6]

| Elemento | Detalles |
| --- | --- |
| Lanzamiento de la API | 23 de diciembre de 2026 |
| Publicación de los pesos del modelo | 29 de diciembre de 2026 |
| Licencia | Apache 2.0 |
| Tamaño | 35 000 millones de parámetros totales, unos 3000 millones activos a la vez |
| Idiomas indicados | Inglés, chino |
| Formatos de archivo | BF16, GGUF, GPTQ, AWQ, INT4 |

Los parámetros son los valores numéricos internos aprendidos que un modelo de IA emplea para comprender las entradas y generar respuestas.[6] MiniCPM-o 5.5 utiliza un diseño de mezcla de expertos (Mixture-of-Experts, MoE) que almacena 35 000 millones de parámetros en total, pero activa únicamente unos 3000 millones en cada paso.[6][7] Sina informó de que MiniCPM-o 5.5 admite una ventana de contexto de 256K tokens, la cual determina cuánto historial de conversación puede mantener activo el modelo.[7]

## Cómo escucha, habla y actúa MiniCPM-o 5.5

MiniCPM-o 5.5 emplea interacción de dúplex completo (full-duplex), un modo de comunicación bidireccional similar a una llamada telefónica en el que ambas partes pueden hablar y escuchar a la vez.[1][2] Los sistemas de voz anteriores suelen esperar a que el usuario deje de hablar antes de procesar una respuesta.[2][7] MiniCPM-o 5.5 sigue leyendo fotogramas de cámara en vivo y audio del micrófono incluso mientras habla o ejecuta herramientas externas.[1][2]

OpenBMB explica que MiniCPM-o 5.5 funciona sobre un entorno de trabajo llamado OmniAgent-Flow.[1][2] OmniAgent-Flow utiliza multiplexación por división de tiempo (TDM, por sus siglas en inglés), una técnica de planificación que divide cada segundo en ranuras rápidas para vídeo, audio, habla, razonamiento y llamadas a herramientas.[1][2] Como todos los flujos comparten una única línea temporal, el modelo se ajusta de inmediato cuando el usuario interrumpe o cambia las instrucciones.[1][2] Pandaily señaló que el modelo anterior MiniCPM-o 4.5 podía observar, escuchar y hablar a la vez, mientras que MiniCPM-o 5.5 añade razonamiento en tiempo real y uso de herramientas a mitad de la conversación.[6]

Los desarrolladores también pueden personalizar MiniCPM-o 5.5 mediante una capa denominada DuFlex.[1][2] DuFlex permite configurar qué supervisa el modelo en las señales de vídeo o de pantalla, cuándo guarda silencio y si las respuestas se presentan como voz o como tarjetas visuales.[2][6] Para tareas más prolongadas, OpenBMB publicó una aplicación de código abierto llamada CPM-o Desktop.[5] CPM-o Desktop mantiene a MiniCPM-o 5.5 gestionando la conversación en directo en primer plano mientras envía las tareas largas a segundo plano.[1][5] A través de un bus de mensajes denominado AgentBus, la aplicación coordina herramientas de programación en segundo plano como Codex y Claude Code.[1][5]

## Ejecución de MiniCPM-o 5.5 en un dispositivo o servidor

OpenBMB diseñó MiniCPM-o 5.5 para ejecutarse tanto en dispositivos locales como en motores de inferencia en servidores.[1][2] La cuantización es un método de compresión que almacena los números de un modelo con menor precisión para que ocupe menos memoria y funcione con mayor rapidez.[2][3] OpenBMB afirma que su software de planificación anticipada de expertos (Lookahead Expert Scheduling 2.0, LES 2.0) y las optimizaciones de cuantización reducen el uso de memoria en el dispositivo en un 82 por ciento, pasando de 42,4 GiB a 7,58 GiB.[1][2]

OpenBMB informa de que dichas optimizaciones reducen la latencia de decisión P95, es decir, el tiempo necesario para el 5 por ciento más lento de las decisiones por fotograma, de 2,28 segundos a 0,88 segundos.[1][2] A partir de estos cambios, OpenBMB sostiene que MiniCPM-o 5.5 puede ejecutar interacción de dúplex completo en tiempo real de forma local en un iPad M4.[1][2] Para ordenadores Mac con Apple Silicon, el repositorio de CPM-o Desktop indica una configuración local Q4_K_M en un clic para la que se recomiendan 32 GB de memoria unificada y unos 23 GiB de descarga.[5] El repositorio GGUF en Hugging Face incluye archivos comprimidos como el de 21,2 GB para Q4_K_M de 4 bits y el de 36,9 GB para Q8_0 de 8 bits.[3] El archivo F16 de 16 bits sin comprimir ocupa 69,4 GB.[3]

Para desarrolladores que operan servidores locales o en la nube, OpenBMB indica compatibilidad con vLLM, vLLM-Omni, SGLang-Omni, llama.cpp, llama.cpp-omni y Hugging Face Transformers.[1][2] En la página oficial de modelos compatibles de vLLM (Supported Models), openbmb/MiniCPM-o-5_5 figura bajo la arquitectura MiniCPMO con una nota de salida de texto.[4] OpenBMB también señala que el modelo se ha ejecutado desde el día de su lanzamiento en chips de Huawei Ascend, Intel, AMD, MetaX, Houmo AI y Calculet, con compatibilidad para más chips mediante FlagOS.[1]

## Puntuaciones en pruebas de MiniCPM-o 5.5 comunicadas por los desarrolladores

OpenBMB publicó las puntuaciones de referencia (benchmarks) de MiniCPM-o 5.5 en sus páginas de GitHub y Hugging Face.[1][2] Cada puntuación de la tabla siguiente fue medida y comunicada directamente por los desarrolladores, y OpenBMB describe los resultados como los más avanzados (state-of-the-art) entre los modelos omnimodales de menos de 100 000 millones de parámetros.[1][2]

| Prueba | MiniCPM-o 5.5 | Modelo de comparación |
| --- | --- | --- |
| Omni-StreamingEval | 76,6 | Doubao-Seed-Realtime-1.0 61,5 |
| FDB v1.5 | 86,4 | GPT-Live-1 80,1 |
| FDB v3 | 60,0 | Gemini 4 Live 59,0 |

Las puntuaciones presentadas anteriormente en el evento TechDay de ModelBest el 23 de diciembre diferían ligeramente en dos pruebas de referencia.[6][7] Pandaily y Sina informaron de unas cifras en la presentación del TechDay de 75,1 en Omni-StreamingEval y 88,3 en FDB v1.5, junto con un 60 por ciento en FDB v3.[6][7] Pandaily también recogió puntuaciones de los desarrolladores de 37 en OmniLiveAct, la prueba propia de ModelBest sobre el uso de herramientas durante transmisiones en vivo, y de 87,7 en la prueba de agentes de voz tau-Voice.[6]

Sina informó de cifras adicionales de evaluación de ModelBest en las que se comparaba MiniCPM-o 5.5 con el modelo de visión y lenguaje MiniCPM-V 4.7 35B-A3B.[7] En esas pruebas de los desarrolladores, MiniCPM-o 5.5 obtuvo una media de 70,8 en comprensión visual y de 79,4 en tareas lingüísticas.[7] ModelBest presentó estos resultados como prueba de que incorporar voz en tiempo real conservaba las capacidades fundamentales de texto e imagen.[7]

## Licencia, descargas y compatibilidad de idiomas de MiniCPM-o 5.5

OpenBMB distribuye el código y los pesos del modelo MiniCPM-o 5.5 bajo la Licencia Apache 2.0.[1][2] Una licencia de software establece las condiciones legales para utilizar el código o los archivos de un modelo, y Apache 2.0 permite el uso gratuito con fines personales, de investigación y comerciales siempre que se atribuya la autoría.[1][2] La aplicación complementaria CPM-o Desktop de OpenBMB también se publica bajo la Licencia Apache 2.0.[5]

Los usuarios pueden descargar los archivos de MiniCPM-o 5.5 desde Hugging Face y ModelScope, mientras que la documentación y el código de instalación se alojan en GitHub.[1][2] OpenBMB ofrece cinco formatos de pesos en Hugging Face y ModelScope: BF16 para precisión completa, además de versiones cuantizadas en GGUF, GPTQ, AWQ e INT4.[2][3] OpenBMB publica asimismo un modelo borrador (draft model) opcional llamado DSpark en formato BF16 para acelerar la decodificación de texto y visión, advirtiendo que DSpark no admite el modo de dúplex completo.[2]

En la ficha oficial del modelo (model card) de Hugging Face para openbmb/MiniCPM-o-5_5, los metadatos de idiomas listados incluyen únicamente inglés y chino.[2] El coreano no figura en las etiquetas oficiales de idioma del modelo.[2] Por separado, la interfaz de usuario de CPM-o Desktop incorpora de serie seis idiomas de menú: chino simplificado, inglés, francés, ruso, japonés y coreano.[5]

## Preguntas frecuentes

### ¿Qué es MiniCPM-o 5.5?

MiniCPM-o 5.5 es un modelo abierto de IA desarrollado por el grupo THUNLP de la Universidad de Tsinghua y ModelBest que observa, escucha, habla e invoca herramientas al mismo tiempo. Utiliza una arquitectura de mezcla de expertos (Mixture-of-Experts) de 35 000 millones de parámetros que activa unos 3000 millones de parámetros por paso. [1][6]

### ¿Es gratuito el uso de MiniCPM-o 5.5?

Los pesos del modelo y el código de MiniCPM-o 5.5 se pueden descargar y utilizar de forma gratuita bajo la Licencia Apache 2.0, que cubre tanto el uso personal como el comercial. OpenBMB liberó como código abierto los archivos del modelo el 29 de diciembre de 2026, tras el lanzamiento de la API por parte de ModelBest el 23 de diciembre. [1][2]

### ¿Dónde se puede descargar MiniCPM-o 5.5?

Los pesos del modelo MiniCPM-o 5.5 se pueden descargar desde Hugging Face en openbmb/MiniCPM-o-5_5 y openbmb/MiniCPM-o-5_5-gguf, o bien desde ModelScope. El código fuente, las guías de configuración y los enlaces a la API están publicados en el repositorio de GitHub OpenBMB/MiniCPM-o, y la aplicación de escritorio está alojada en OpenBMB/CPM-o-Desktop. [1][2][3][5]

### ¿Puede ejecutarse MiniCPM-o 5.5 en un iPad o en un ordenador portátil?

OpenBMB afirma que MiniCPM-o 5.5 se ejecuta localmente en tiempo real en un iPad M4 empleando LES 2.0 y cuantización, lo que reduce la memoria a 7,58 GiB. Para ordenadores Mac con Apple Silicon, el repositorio de CPM-o Desktop recomienda 32 GB de memoria unificada para su configuración local Q4_K_M. [1][2][5]

### ¿Cómo se compara MiniCPM-o 5.5 con GPT-Live-1 y Gemini 4 Live?

En las pruebas de los desarrolladores publicadas por OpenBMB, MiniCPM-o 5.5 obtuvo 86,4 en FDB v1.5 frente a 80,1 de GPT-Live-1. En esas mismas pruebas de OpenBMB, MiniCPM-o 5.5 logró 60,0 en FDB v3 frente a 59,0 de Gemini 4 Live, y 76,6 en Omni-StreamingEval frente a 61,5 de Doubao-Seed-Realtime-1.0. [1][2]

### ¿Es MiniCPM-o 5.5 compatible con el coreano?

La ficha oficial del modelo en Hugging Face para MiniCPM-o 5.5 incluye únicamente inglés y chino en sus etiquetas de idioma, sin mencionar el coreano. Por separado, la aplicación complementaria CPM-o Desktop sí incluye el coreano entre los seis idiomas integrados en su interfaz. [2][5]

## Frases citables

- ModelBest lanzó la API de MiniCPM-o 5.5 el 23 de diciembre de 2026, y OpenBMB liberó como código abierto los pesos descargables del modelo el 29 de diciembre de 2026. [1][6]
- MiniCPM-o 5.5 fue desarrollado por el grupo THUNLP de la Universidad de Tsinghua y ModelBest, y se distribuye bajo la Licencia Apache 2.0. [1][2][6]
- MiniCPM-o 5.5 emplea una arquitectura de mezcla de expertos (Mixture-of-Experts) 35B-A3B con 35 000 millones de parámetros totales y unos 3000 millones activos durante la inferencia. [1][6]
- OpenBMB afirma que las optimizaciones en dispositivo con LES 2.0 reducen el uso de memoria de MiniCPM-o 5.5 de 42,4 GiB a 7,58 GiB y la latencia de decisión P95 de 2,28 segundos a 0,88 segundos, lo que permite la ejecución local en un iPad M4. [1][2]
- En pruebas de referencia comunicadas por los propios desarrolladores en GitHub y Hugging Face, MiniCPM-o 5.5 obtuvo 76,6 en Omni-StreamingEval, 86,4 en FDB v1.5 y 60,0 en FDB v3. [1][2]
- OpenBMB publica los pesos de MiniCPM-o 5.5 en los formatos BF16, GGUF, GPTQ, AWQ e INT4 en Hugging Face y ModelScope. [2][3]
- La página oficial de modelos compatibles de vLLM (Supported Models) incluye openbmb/MiniCPM-o-5_5 bajo la arquitectura MiniCPMO con compatibilidad para salida de texto. [4]
- La ficha del modelo en Hugging Face para openbmb/MiniCPM-o-5_5 incluye únicamente inglés y chino en sus metadatos oficiales de idioma. [2]

## Cronología

- 2026-12-23: ModelBest presenta MiniCPM-o 5.5 en su evento TechDay y habilita el acceso a la API y a la demostración en línea. [1][6][7]
- 2026-12-24: Pandaily y Sina publican cobertura sobre el lanzamiento de MiniCPM-o 5.5 en el TechDay y las puntuaciones en pruebas comunicadas por los desarrolladores. [6][7]
- 2026-12-29: OpenBMB libera como código abierto los pesos del modelo MiniCPM-o 5.5 bajo la Licencia Apache 2.0 en Hugging Face y ModelScope. [1][2][5]
- 2026-12-30: CPM-o Desktop incorpora la configuración local Q4_K_M en un clic para Mac con Apple Silicon y el control del ordenador en macOS con LivePilot. [5]

## Fuentes

1. GitHub - OpenBMB/MiniCPM-o: See, listen, and speak while thinking and acting.. OpenBMB. https://github.com/OpenBMB/MiniCPM-o (consultado 2026-12-30; tier 3: official site)
2. openbmb/MiniCPM-o-5_5. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5 (consultado 2026-12-30; tier 3: official site)
3. openbmb/MiniCPM-o-5_5-gguf. OpenBMB. https://huggingface.co/openbmb/MiniCPM-o-5_5-gguf (consultado 2026-12-30; tier 3: official site)
4. Supported Models. vLLM. https://docs.vllm.ai/en/latest/models/supported_models/ (consultado 2026-12-30; tier 3: official site)
5. GitHub - OpenBMB/CPM-o-Desktop: CPM-o Desktop: an open-source full-duplex omni agent harness for MiniCPM-o 5.5 and other omni models.. OpenBMB. https://github.com/OpenBMB/CPM-o-Desktop (consultado 2026-12-30; tier 3: official site)
6. ModelBest Unveils MiniCPM-o 5.5, a Native Full-Duplex Omnimodal Agent With Mid-Conversation Tool Use. Pandaily. publicado 2026-12-24. https://pandaily.com/modelbest-minicpm-o-5-5-native-full-duplex-omnimodal-agent (consultado 2026-12-30; tier 2: academic or news)
7. 面壁智能MiniCPM-o 5.5亮相，全双工AI迈入原生智能体时代. Sina. publicado 2026-12-24. https://cj.sina.com.cn/articles/view/3996876140/ee3b7d6c001018dck (consultado 2026-12-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "MiniCPM-o 5.5." Versión 1657189e, 2026-12-30. https://mimirwiki.com/es/wiki/minicpm-o-5-5
---

Canonical page: [https://mimirwiki.com/es/wiki/minicpm-o-5-5](https://mimirwiki.com/es/wiki/minicpm-o-5-5)
