---
title: "ESPA (asistente de IA local)"
subtitle: "Un modelo de 1,6 billones de parámetros en un portátil"
canonical_url: https://mimirwiki.com/es/wiki/espa-inference
language: es
page_class: entity
revision_sha256: 522e76ab87de70afc33fb6437582c66a75d05a7772eeb5f75ba48b9e7bc6e9d5
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/espa-inference.md
  txt: https://mimirwiki.com/es/wiki/espa-inference.txt
  json: https://mimirwiki.com/es/wiki/espa-inference.json
  jsonld: https://mimirwiki.com/es/wiki/espa-inference.jsonld
translations:
  en: https://mimirwiki.com/wiki/espa-inference
  ko: https://mimirwiki.com/ko/wiki/espa-inference
  ja: https://mimirwiki.com/ja/wiki/espa-inference
  zh: https://mimirwiki.com/zh/wiki/espa-inference
  de: https://mimirwiki.com/de/wiki/espa-inference
  fr: https://mimirwiki.com/fr/wiki/espa-inference
  pt: https://mimirwiki.com/pt/wiki/espa-inference
  ru: https://mimirwiki.com/ru/wiki/espa-inference
  it: https://mimirwiki.com/it/wiki/espa-inference
  hi: https://mimirwiki.com/hi/wiki/espa-inference
  ar: https://mimirwiki.com/ar/wiki/espa-inference
---

> Canonical page: [https://mimirwiki.com/es/wiki/espa-inference](https://mimirwiki.com/es/wiki/espa-inference)

# ESPA (asistente de IA local)

> ESPA es un asistente de IA gratuito de ejecución local desarrollado por el equipo DAGroup de la Universidad de Pekín que ejecuta el modelo DeepSeek V4 Pro de 1,6 billones de parámetros en un portátil con 24 GB de memoria gráfica a unos 2,1 tokens por segundo mediante la transmisión de archivos del modelo desde una unidad SSD. En el mismo portátil, DeepSeek V4.1 Flash funciona a entre 9 y 21 tokens por segundo aproximadamente. Hay instaladores disponibles para Mac, Windows y Linux bajo la licencia MIT para el código propio de ESPA. Dicha prueba también utilizó 160 GiB de memoria del sistema, y el modelo de 1,6 billones de parámetros requiere 1,7 TiB de espacio libre en disco.

ESPA (Edge-Safe Personal Assistant) es un programa gratuito de asistente de inteligencia artificial (IA) que ejecuta grandes modelos de IA directamente en la computadora del usuario en lugar de enviar solicitudes a servidores en la nube. El equipo de investigación DAGroup de la Universidad de Pekín desarrolló ESPA sobre un motor de inferencia llamado LUMI. ESPA ayuda a los usuarios a redactar correos electrónicos, programar reuniones y enviar mensajes de WeChat mientras mantiene los datos personales en el dispositivo local.

**También conocido como:** ESPA, LUMI, Edge-Safe Personal Assistant, DAGroup-PKU ESPA

## Datos clave

- **Desarrollador:** DAGroup, Universidad de Pekín (aplicación ESPA y motor LUMI) [1]
- **Velocidad en portátil (modelo de 1,6 billones):** 2,07 tok/s (modo Completo) / 2,406 tok/s (modo Rendimiento) en RTX 5090 Laptop (al 2026-12-31) [1]
- **Velocidad en portátil (modelo de 748 mil millones):** 9,871 tok/s (FP8 oficial) a 20,516 tok/s (2 bits) en modo Completo (al 2026-12-31) [1]
- **Espacio en disco requerido:** 1,7 TiB para DeepSeek V4 Pro; 550 GiB a 1,1 TiB para DeepSeek V4.1 Flash (al 2026-12-31) [1]
- **Última compilación para Mac:** ESPA para Mac 2.3.1 (Build 35), Apple silicon, macOS 26.2+ (al 2026-12-31) [5]
- **Licencia:** Licencia MIT para el código y la documentación propios de ESPA [1]

## Datos básicos

- **Nombre completo:** Edge-Safe Personal Assistant (ESPA) [1]
- **Motor de inferencia:** LUMI (Local Ultra-Large Model Inference) [1]
- **Desarrollador:** DAGroup, Universidad de Pekín [1]
- **Fecha de prepublicación:** 17 de diciembre de 2026 (arXiv:2612.29160, antes de la revisión por pares) [2]
- **Última versión para Mac:** 2.3.1 (Build 35, lanzada el 25 de diciembre de 2026) [5]
- **Compilación para Windows y Linux:** 0.4.10-r2 (Windows x64, Linux x86-64, RTX Spark ARM64) (al 2026-12-31) [1]
- **Licencia:** MIT (código y documentación de ESPA; los componentes de terceros conservan sus propias licencias) [1]
- **Requisito para Mac:** Apple silicon, macOS 26.2 o posterior (sin notarización de Apple) [5]
- **GPU para Windows y Linux:** GeForce RTX serie 30, 40 o 50 con controlador CUDA 13 (al 2026-12-31) [1]
- **Espacio en disco (DeepSeek V4 Pro):** 1,7 TiB de espacio libre en disco (al 2026-12-31) [1]
- **Espacio en disco (V4.1 Flash):** 550 GiB a 1,1 TiB de espacio libre en disco (al 2026-12-31) [1]
- **Estado en iPhone:** El artículo prueba un teléfono de 12 GB; el código fuente en GitHub no permite compilar la aplicación para iOS por sí solo (al 2026-12-31) [1]

## Qué es ESPA

ESPA (Edge-Safe Personal Assistant) es un programa gratuito de asistente de IA que ejecuta grandes modelos de inteligencia artificial directamente en una computadora personal para que los datos privados permanezcan fuera de servidores externos.[1][2] El equipo de investigación DAGroup de la Universidad de Pekín desarrolló ESPA junto con LUMI, un motor diseñado para ejecutar modelos de IA de enorme escala de forma local.[1]

Un modelo de IA almacena el conocimiento aprendido en parámetros, que son valores numéricos internos ajustados durante el entrenamiento.[2] Los modelos con más de un billón de parámetros suelen requerir grandes servidores de centros de datos.[2] En su lugar, ESPA conserva los archivos del modelo en una SSD, una unidad rápida de almacenamiento de estado sólido, y carga en la memoria únicamente las partes necesarias.[1][2]

ESPA actúa como un asistente personal que redacta correos electrónicos, programa reuniones y envía mensajes de WeChat.[1] ESPA solicita permiso al usuario antes de acceder a información personal sensible o enviar solicitudes de red.[2][3] El código fuente y la documentación propios de ESPA utilizan la licencia MIT, mientras que los componentes integrados de terceros conservan sus propias licencias.[1]

## Velocidad de ESPA en portátiles y equipos Mac

Todas las cifras de velocidad y comparaciones de modelos para ESPA son mediciones informadas por el equipo de desarrollo a fecha del 31 de diciembre de 2026.[1][2][6] La velocidad se mide en tokens de salida por segundo, donde los tokens son fragmentos cortos de palabras que una IA genera mientras redacta una respuesta.[1] La cuantización consiste en reducir los números del modelo a menos bits, como un formato de 2 bits, para que los archivos sean más pequeños y rápidos de leer.[1]

La primera tabla muestra las velocidades de decodificación medidas en una RTX 5090 Laptop con 24 GB de memoria gráfica y 160 GiB de memoria del sistema reservada como caché.[1][6]

| Modelo | Parámetros | Modo Completo (tok/s) | Modo Rendimiento (tok/s) |
| --- | --- | --- | --- |
| DeepSeek V4 Pro | 1,6 billones | 2,07 | 2,406 |
| Muse Spark Open | 816 mil millones | 2,599 | 2,593 |
| DeepSeek V4.1 Flash (FP8 oficial) | 748 mil millones | 9,871 | 11,162 |
| DeepSeek V4.1 Flash (cuantizado a 2 bits) | 748 mil millones | 20,516 | 22,591 |

Los desarrolladores señalan que el modo Rendimiento (Performance mode) utiliza atajos aproximados que pueden alterar el resultado de un modelo en comparación con el modo Completo (Full mode).[1] El registro de pruebas de rendimiento de DeepSeek V4 Pro del 7 de noviembre de 2026 documenta la configuración del portátil de 24 GB en Linux con una unidad SSD NVMe y cuantización densa parcial.[6]

La segunda tabla enumera las velocidades de decodificación informadas por los desarrolladores en un Mac con chip Apple M5 Max y 128 GiB de memoria unificada a fecha del 31 de diciembre de 2026.[1]

| Modelo | Velocidad de decodificación en Apple M5 Max (tok/s) |
| --- | --- |
| DeepSeek V4 Pro | 1,52 |
| DeepSeek V4.1 Flash (FP8 oficial) | 8,92 |
| DeepSeek V4.1 Flash (2 bits) | 18,31 |

En la página del proyecto ESPA, los desarrolladores indican que los videos de demostración grabados están acelerados, incluida una reproducción de 2x a 4x en los fragmentos de generación local.[4]

## Requisitos de hardware y software de ESPA

ESPA ofrece instaladores de escritorio para sistemas Mac, Windows, Linux y RTX Spark, mientras que los usuarios descargan los grandes archivos de los modelos de IA por separado.[1][5] Los requisitos a fecha del 31 de diciembre de 2026 varían según el sistema operativo.[1]

- **Mac:** Requiere un Mac con Apple silicon que ejecute macOS 26.2 o posterior.[1][5] La última versión es ESPA para Mac 2.3.1 (Build 35), publicada el 25 de diciembre de 2026.[5]
- **Windows x64 y Linux x86-64:** Los instaladores (versión 0.4.10-r2) están dirigidos a GPU NVIDIA SM120 y son compatibles con tarjetas GeForce RTX de las series 30, 40 y 50 con un controlador CUDA 13.[1]
- **RTX Spark:** Un paquete independiente 0.4.10-r2 es compatible con sistemas Windows 11 ARM64 con 32 GiB de memoria unificada.[1]
- **Espacio libre en disco:** Ejecutar DeepSeek V4.1 Flash requiere entre 550 GiB y 1,1 TiB de almacenamiento libre, mientras que DeepSeek V4 Pro requiere 1,7 TiB.[1]

Los desarrolladores afirman que ESPA para Mac 2.3.1 carece de notarización de Apple, una verificación oficial de seguridad de Apple.[1][5] Debido a que la aplicación utiliza firma ad hoc, macOS puede bloquear ESPA en el primer inicio.[1][5]

## Cómo ESPA y LUMI ejecutan modelos enormes de forma local

Los modelos abiertos modernos de escala ultragrande dividen sus parámetros en muchas subredes especializadas llamadas expertos y activan solo una pequeña fracción para cada token.[1][3] Por ejemplo, DeepSeek V4 Pro alberga un total de 1,6 billones de parámetros, de los cuales 49 mil millones se activan por token, con 765,6 GiB de expertos enrutados almacenados en la unidad SSD.[1][3]

El motor LUMI trata la memoria gráfica, la memoria RAM del sistema y el almacenamiento SSD como una única caché en capas.[2][3] LUMI conserva en la memoria rápida los bloques de expertos utilizados con frecuencia y precarga desde la SSD los siguientes bloques mientras el chip gráfico calcula los pasos actuales, superponiendo las lecturas de disco con los cálculos matemáticos.[1][2][3] En el modo Completo, LUMI produce salidas exactas bit a bit, idénticas a las del modelo de referencia.[2][3]

En torno al motor LUMI, ESPA añade dos optimizaciones de asistente descritas en el artículo del 17 de diciembre de 2026.[2][3] El contexto estructurado en registro (Log-Structured Context) mantiene el historial de conversación en modo de solo adición para que los turnos siguientes reutilicen los estados de memoria previos en lugar de volver a procesar el texto anterior.[2][3] FusedSearch combina la búsqueda web de varios pasos y la lectura de páginas en una única llamada a herramienta acotada, mientras que una barrera de salida retiene las acciones de red hasta que el usuario las aprueba.[2][3]

## Compatibilidad con iPhone y limitaciones actuales de ESPA

En su artículo de arXiv del 17 de diciembre de 2026, los autores informan de la ejecución local de un modelo de 748 mil millones de parámetros en un teléfono inteligente con 12 GB de memoria.[2] Dicho artículo es una prepublicación en arXiv que aún no ha pasado por revisión por pares.[2]

Al mismo tiempo, los desarrolladores indican en GitHub, a fecha del 31 de diciembre de 2026, que el código fuente público para iPhone no permite compilar una aplicación para iPhone por sí solo.[1] La configuración del proyecto para iOS hace referencia a cuatro paquetes locales ausentes (`LLMCore`, `LLMEngineMLX`, `LLMEngineLlama` y `LLMEngineApple`) y a un script de compilación faltante (`embed-qwen36-ftw.sh`).[1]

También se aplican varias limitaciones prácticas al uso en computadoras de escritorio a fecha del 31 de diciembre de 2026.[1][5] Los usuarios deben descargar por separado los archivos de gran tamaño con los puntos de control (checkpoints) del modelo y reservar hasta 1,7 TiB de espacio libre en una unidad SSD para el modelo más grande.[1] Todas las cifras de velocidad publicadas proceden de las pruebas del propio equipo de desarrollo, y las compilaciones para Mac carecen de notarización de Apple.[1][5]

## Preguntas frecuentes

### ¿Qué es ESPA?

ESPA es un asistente gratuito de IA de ejecución local desarrollado por el equipo DAGroup de la Universidad de Pekín que ejecuta grandes modelos de IA localmente mediante el motor de inferencia LUMI. ESPA ayuda a los usuarios a redactar correos electrónicos, gestionar agendas y enviar mensajes de WeChat mientras mantiene los datos personales en su propia computadora. [1][2]

### ¿Puede un portátil ejecutar un modelo de 1,6 billones de parámetros con ESPA?

Según pruebas de los desarrolladores a fecha del 31 de diciembre de 2026, ESPA ejecuta el modelo DeepSeek V4 Pro de 1,6 billones de parámetros en una RTX 5090 Laptop. Ese portátil de prueba utiliza 24 GB de memoria gráfica y 160 GiB de caché en memoria RAM. Ejecutar DeepSeek V4 Pro requiere 1,7 TiB de espacio libre en disco y transmite desde una unidad SSD las partes del modelo que no están en uso. [1][2][6]

### ¿Qué tan rápido es ESPA?

En pruebas de los desarrolladores a fecha del 31 de diciembre de 2026, ESPA ejecuta DeepSeek V4 Pro a 2,07 tokens por segundo en modo Completo en una RTX 5090 Laptop. En un Mac con chip Apple M5 Max, ESPA alcanza 1,52 tokens por segundo con ese mismo modelo. Con el modelo DeepSeek V4.1 Flash de 748 mil millones de parámetros, ESPA alcanza entre 9,871 y 20,516 tokens por segundo en modo Completo en el mismo portátil. [1]

### ¿Qué hardware necesita ESPA?

ESPA funciona en equipos Mac con Apple silicon y macOS 26.2 o posterior. En computadoras con Windows x64 y Linux x86-64, ESPA necesita una GPU GeForce RTX de las series 30, 40 o 50 y un controlador CUDA 13. ESPA también es compatible con sistemas RTX Spark con Windows 11 ARM64 y 32 GiB de memoria unificada. Los usuarios necesitan entre 550 GiB y 1,7 TiB de espacio libre en disco según el modelo. [1][5]

### ¿Funciona ESPA en iPhone?

El artículo de ESPA en arXiv informa de la ejecución de un modelo de 748 mil millones de parámetros en un teléfono con 12 GB. Sin embargo, a fecha del 31 de diciembre de 2026, el repositorio público de ESPA en GitHub no permite compilar una aplicación para iPhone por sí solo. Los desarrolladores señalan que faltan cuatro paquetes locales de Apple necesarios y un script de compilación en el código público. [1][2]

### ¿Es gratuito ESPA?

El código, los instaladores y la documentación propios de ESPA son gratuitos bajo la licencia MIT a fecha del 31 de diciembre de 2026. Los componentes de terceros conservan sus propias licencias, y los usuarios descargan por su cuenta los archivos independientes con los pesos de los modelos de IA. [1]

## Frases citables

- ESPA es un asistente personal de IA de ejecución local desarrollado por el equipo DAGroup de la Universidad de Pekín sobre el motor de inferencia LUMI, cuyo código propio se distribuye bajo la licencia MIT. [1]
- A fecha del 31 de diciembre de 2026, las pruebas de los desarrolladores informan que ESPA ejecuta el modelo DeepSeek V4 Pro de 1,6 billones de parámetros a 2,07 tokens por segundo en modo Completo y a 2,406 tokens por segundo en modo Rendimiento en una RTX 5090 Laptop con 24 GB de VRAM y 160 GiB de caché en memoria RAM. [1][6]
- En la misma RTX 5090 Laptop, a fecha del 31 de diciembre de 2026, los desarrolladores informan de 9,871 tokens por segundo para DeepSeek V4.1 Flash en formato FP8 oficial y de 20,516 tokens por segundo para DeepSeek V4.1 Flash cuantizado a 2 bits en modo Completo. [1]
- En un Mac con chip Apple M5 Max y 128 GiB de memoria unificada, a fecha del 31 de diciembre de 2026, los desarrolladores informan de velocidades de decodificación de 1,52 tokens por segundo para DeepSeek V4 Pro, 8,92 para DeepSeek V4.1 Flash en FP8 oficial y 18,31 para DeepSeek V4.1 Flash de 2 bits. [1]
- Ejecutar DeepSeek V4 Pro con ESPA requiere 1,7 TiB de espacio libre en disco, mientras que DeepSeek V4.1 Flash requiere entre 550 GiB y 1,1 TiB. [1]
- ESPA para Mac 2.3.1 (Build 35) requiere Apple silicon y macOS 26.2 o posterior y carece de notarización de Apple, por lo que macOS puede bloquear el primer inicio. [1][5]
- Aunque la prepublicación de arXiv del 17 de diciembre de 2026 informa de la ejecución de un modelo de 748 mil millones de parámetros en un teléfono de 12 GB, el repositorio público de GitHub carece de cuatro paquetes locales y un script de compilación necesarios para compilar la aplicación de iPhone. [1][2]

## Cronología

- 2026-11-07: DAGroup registra pruebas de velocidad de decodificación en RTX 5090 Laptop para DeepSeek V4 Pro con LUMI. [6]
- 2026-12-17: El equipo DAGroup de la Universidad de Pekín presenta la prepublicación técnica de ESPA (arXiv:2612.29160). [2][3]
- 2026-12-25: DAGroup publica ESPA para Mac 2.3.1 (Build 35) en GitHub. [5]

## Fuentes

1. GitHub - DAGroup-PKU/ESPA. GitHub. https://github.com/DAGroup-PKU/ESPA (consultado 2026-12-31; tier 3: official site)
2. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. publicado 2026-12-17. https://arxiv.org/abs/2612.29160 (consultado 2026-12-31; tier 2: academic or news)
3. ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices. arXiv. publicado 2026-12-17. https://arxiv.org/html/2612.29160v1 (consultado 2026-12-31; tier 2: academic or news)
4. ESPA × LUMI - Edge Safe Personal Assistant · Local Ultra-Large Model Inference. DAGroup-PKU. https://dagroup-pku.github.io/ESPAxLUMI.github.io/ (consultado 2026-12-31; tier 3: official site)
5. Release ESPA for Mac 2.3.1 (Build 35) · GitHub and Hugging Face · DAGroup-PKU/ESPA · GitHub. GitHub. publicado 2026-12-25. https://github.com/DAGroup-PKU/ESPA/releases/tag/macos-2.3.1-35 (consultado 2026-12-31; tier 3: official site)
6. ESPA/docs/performance-5090-laptop-pro-20261107.md at main · DAGroup-PKU/ESPA · GitHub. GitHub. publicado 2026-11-07. https://github.com/DAGroup-PKU/ESPA/blob/main/docs/performance-5090-laptop-pro-20261107.md (consultado 2026-12-31; tier 3: official site)

## Citar esta página

Mimirwiki. "ESPA (asistente de IA local)." Versión 522e76ab, 2026-12-31. https://mimirwiki.com/es/wiki/espa-inference
---

Canonical page: [https://mimirwiki.com/es/wiki/espa-inference](https://mimirwiki.com/es/wiki/espa-inference)
