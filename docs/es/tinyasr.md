---
title: "TinyASR"
subtitle: "El modelo gratuito de voz a texto de Telegram que se ejecuta en el dispositivo"
canonical_url: https://mimirwiki.com/es/wiki/tinyasr
language: es
page_class: entity
revision_sha256: 895776775822718fe613ffad7c2472954fc00109ec960162b873ed355fc69dd4
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/tinyasr.md
  txt: https://mimirwiki.com/es/wiki/tinyasr.txt
  json: https://mimirwiki.com/es/wiki/tinyasr.json
  jsonld: https://mimirwiki.com/es/wiki/tinyasr.jsonld
translations:
  en: https://mimirwiki.com/wiki/tinyasr
  ko: https://mimirwiki.com/ko/wiki/tinyasr
  ja: https://mimirwiki.com/ja/wiki/tinyasr
  zh: https://mimirwiki.com/zh/wiki/tinyasr
  de: https://mimirwiki.com/de/wiki/tinyasr
  fr: https://mimirwiki.com/fr/wiki/tinyasr
  pt: https://mimirwiki.com/pt/wiki/tinyasr
  ru: https://mimirwiki.com/ru/wiki/tinyasr
  it: https://mimirwiki.com/it/wiki/tinyasr
  hi: https://mimirwiki.com/hi/wiki/tinyasr
  ar: https://mimirwiki.com/ar/wiki/tinyasr
---

> Canonical page: [https://mimirwiki.com/es/wiki/tinyasr](https://mimirwiki.com/es/wiki/tinyasr)

# TinyASR

> TinyASR es el programa gratuito de voz a texto en el dispositivo creado por Telegram que mantiene el audio de voz fuera de servidores remotos. Cada paquete ocupa entre 30 y 38 MiB (el de coreano mide 36,0 MiB) para 75 idiomas y utiliza unos 120 MiB de RAM. Funciona en teléfonos, computadoras y navegadores web. Licenciado bajo Apache License 2.0 (tras cambiar desde GPL-3.0 el 29 de diciembre de 2026), permite su uso en aplicaciones comerciales. Todas las cifras publicadas de precisión y velocidad provienen de pruebas realizadas por su propio creador.

TinyASR es un programa gratuito de reconocimiento de voz publicado por Telegram que convierte palabras habladas en texto directamente en un teléfono o computadora. Debido a que se ejecuta localmente en el dispositivo, no envía el audio de voz a un servidor remoto. Sus paquetes de idiomas comprimidos ocupan entre 30 y 38 MiB cada uno y abarcan 75 idiomas y variantes de escritura.

**También conocido como:** tinyasr, TelegramMessenger/TinyASR, dkaraush/tinyasr, tinylid

## Datos clave

- **Publicador:** Telegram (Hugging Face: TelegramMessenger/TinyASR) [1]
- **Tamaño del paquete de idioma:** Entre 30 y 38 MiB aprox. (coreano: 36,0 MiB) (al 2026-12-29) [2]
- **Idiomas compatibles:** 75 idiomas y variantes de escritura (al 2026-12-29) [2]
- **Uso de memoria:** Unos 120 MiB de RAM (al 2026-12-29) [2]
- **Licencia:** Apache License 2.0 (cambiada desde GPL-3.0 el 2026-12-29) (al 2026-12-29) [2]
- **Plataformas:** Móvil, escritorio y navegadores web (WebAssembly) [2]

## Datos básicos

- **Desarrollador / Publicador:** Telegram (GitHub: dkaraush/tinyasr) [1]
- **Tipo:** Biblioteca y modelos de reconocimiento automático de voz en el dispositivo [2]
- **Arquitectura del modelo:** Variante de Zipformer (cuantizada en INT4) [1]
- **Conjunto de datos de entrenamiento:** YODAS v3 (ESPnet, CC BY 3.0) [1]
- **Idiomas compatibles:** 75 idiomas y variantes de escritura (al 2026-12-29) [2]
- **Tamaño de descarga por paquete:** Entre 30 y 38 MiB aprox. comprimidos (38 paquetes en total) (al 2026-12-29) [1]
- **Tamaño del paquete de coreano:** 36,0 MiB (al 2026-12-29) [2]
- **Uso de memoria:** Unos 120 MiB de RAM (al 2026-12-29) [2]
- **Detector de idioma:** tinylid (78 idiomas, ~4 MiB, codificador Whisper-tiny) [2]
- **Lenguaje de ejecución:** Rust (con API en C y WebAssembly) [2]
- **Licencia:** Apache License 2.0 (cambiada desde GPL-3.0 el 2026-12-29) (al 2026-12-29) [2]
- **Demostración web:** dkaraush.github.io/tinyasr/web/ [4]

## Qué es TinyASR y qué funciones incluye

TinyASR es una biblioteca de código abierto y un conjunto de modelos de reconocimiento de voz publicados por Telegram en Hugging Face y mantenidos en GitHub bajo dkaraush/tinyasr.[1][2] Convierte el audio hablado en texto directamente en teléfonos, computadoras de escritorio y navegadores web sin subir el sonido a servidores en la nube.[2] La biblioteca está escrita en Rust con una interfaz de programación en C y se ejecuta en navegadores mediante WebAssembly (un formato que ejecuta código rápido dentro de páginas web).[2]

Sus modelos de voz emplean una versión compacta de Zipformer, un diseño de red neuronal creado para un reconocimiento de voz rápido y de bajo consumo de memoria.[1][5] Los modelos se almacenan en formato cuantizado de 4 bits (números comprimidos que reducen el tamaño del archivo manteniendo una precisión cercana a la de los modelos completos).[2] TinyASR incluye varias funciones de voz integradas:[2] - Dictado en vivo que actualiza el texto mientras el usuario habla, seguido de una segunda pasada sobre la grabación completa para lograr mayor precisión.[2] - Puntuación automática, uso de mayúsculas, marcas de tiempo por palabra y saltos de párrafo para textos de más de 300 caracteres.[2] - Detección de actividad de voz (Silero VAD) y detección de fin de turno (end-of-turn detection) para identificar cuándo empieza y termina el habla.[2] - Identificación del idioma hablado (tinylid), un módulo de 4 MiB que abarca 78 idiomas basado en un codificador Whisper-tiny cuantizado.[2][6]

## Cobertura de idiomas, tamaño y velocidad de TinyASR

TinyASR distribuye 38 paquetes de idiomas comprimidos que en conjunto abarcan 75 idiomas y variantes de escritura.[1][2] Cada paquete descargado mide aproximadamente entre 30 y 38 MiB, y algunos paquetes agrupan idiomas emparentados.[2] El paquete de coreano ocupa 36,0 MiB, el de inglés (compartido con ruso y ucraniano) mide 31,9 MiB y el de japonés ocupa 37,0 MiB.[2] Según la documentación en GitHub, ejecutar TinyASR consume unos 120 MiB de memoria (RAM).[2]

El proyecto también publica cifras de velocidad de procesamiento obtenidas en pruebas del propio creador en el modo de segunda pasada con contexto completo:[2] - Samsung Galaxy Z Fold7: unas 48 veces más rápido que el habla en tiempo real.[2] - Apple M5 Pro (4 hilos): unas 155 veces más rápido que el habla en tiempo real.[2] - Navegador web mediante WebAssembly (un solo hilo en M5 Pro): unas 65 veces más rápido que el habla en tiempo real, o más de 90 veces con cuatro hilos en Chrome.[2]

## Pruebas de precisión de TinyASR frente a Apple, Google y Whisper

Todas las cifras de precisión publicadas para TinyASR provienen de pruebas ejecutadas por el creador del proyecto y no por grupos externos.[2][3] La siguiente tabla muestra las tasas de error indicadas en el archivo README del creador sobre el conjunto de pruebas de voz FLEURS, donde un porcentaje menor significa menos errores.[2]

| Idioma (métrica) | Tamaño del paquete | TinyASR | Google ML Kit | Apple Speech |
| --- | --- | --- | --- | --- |
| Inglés (tasa de error de palabras) | 31,9 MiB | 7,8% | 11,6% | 7,4% |
| Alemán (tasa de error de palabras) | 30,8 MiB (compartido con francés) | 7,7% | 13,6% | 6,8% |
| Japonés (tasa de error de caracteres) | 37,0 MiB | 7,7% | 11,9% | 6,2% |
| Coreano (tasa de error de caracteres) | 36,0 MiB | 5,5% | 8,2% | 5,3% |
| Español (tasa de error de palabras) | 30,7 MiB | 5,7% | 7,4% | 4,9% |

En FLEURS, en esos cinco idiomas, Apple Speech mostró una tasa de error menor que TinyASR, mientras que TinyASR obtuvo una tasa de error menor que Google ML Kit.[2] Los resultados varían según el conjunto de datos de prueba.[2] En el conjunto de pruebas Common Voice 17 para coreano, la tabla del creador registra un 5,1% para TinyASR, un 6,4% para Apple Speech y un 11,9% para Google ML Kit.[2]

La página de comparativas más amplia del creador evalúa TinyASR frente a los modelos Whisper de OpenAI en 73 idiomas y 209 pruebas.[3][6] En FLEURS para coreano, TinyASR (tasa de error del 5,51%) obtuvo un porcentaje menor que Whisper Small (7,60%).[3] Los modelos de mayor tamaño Whisper Large v3 (4,91%) y Whisper Large v3 Turbo (5,14%) registraron tasas inferiores.[3] En Common Voice 17 para coreano, TinyASR (5,06%) logró un error menor tanto frente a Whisper Small (14,57%) como frente a Whisper Large v3 (6,17%).[3]

## Cómo probar o integrar TinyASR

Cualquier persona puede probar TinyASR directamente en un navegador web mediante la demostración interactiva enlazada desde la página del proyecto en dkaraush.github.io/tinyasr/web/.[2][4] Dado que la demostración en el navegador funciona a través de WebAssembly, el procesamiento de voz se realiza en el propio dispositivo del usuario una vez descargado el paquete de idioma.[2][4] La demostración permite probar el dictado por micrófono sin iniciar sesión ni instalar software nativo.[4]

Los desarrolladores pueden compilar la biblioteca nativa en Rust desde GitHub con sus archivos de cabecera en C para aplicaciones móviles o de escritorio.[1][2] Los paquetes de idiomas cuantizados individuales y los puntos de control de entrenamiento completos en float32 también están alojados en Hugging Face bajo TelegramMessenger/TinyASR.[1] La ficha del modelo en Hugging Face señala que Telegram-Android ofrece un ejemplo práctico de integración de TinyASR para dictado en vivo, subtítulos y detección de idioma.[1]

## Cambio de licencia, datos de entrenamiento y limitaciones de TinyASR

Desde el 29 de diciembre de 2026, tanto el repositorio de GitHub como la página del modelo en Hugging Face publican TinyASR y sus modelos bajo la licencia Apache License 2.0.[1][2] Inmediatamente después de su lanzamiento, el proyecto utilizó la licencia GPL-3.0 antes de pasar a Apache License 2.0 el 29 de diciembre de 2026 a las 12:33 UTC.[2] Bajo Apache License 2.0, los desarrolladores pueden utilizar TinyASR en aplicaciones gratuitas o comerciales siempre que conserven el aviso de derechos de autor y el texto de la licencia.[2]

Los modelos se entrenaron principalmente con YODAS v3, un conjunto de datos de voz de YouTube bajo licencia Creative Commons (CC BY 3.0) procedente de ESPnet, mientras que Silero VAD cuenta con licencia MIT.[1][2] Los usuarios deben tener en cuenta dos limitaciones.[2][3] Todas las cifras publicadas de velocidad y precisión provienen de las pruebas del propio creador, y las tasas de error varían considerablemente entre idiomas y conjuntos de datos.[2][3]

## Preguntas frecuentes

### ¿Funciona TinyASR sin conexión a internet?

Sí. Una vez descargado un paquete de idioma, TinyASR se ejecuta por completo en el teléfono, computadora o navegador sin enviar audio a un servidor remoto. [2][4]

### ¿Es TinyASR compatible con el idioma coreano?

Sí. TinyASR incluye un paquete de idioma coreano de 36,0 MiB entre sus 75 idiomas y variantes de escritura compatibles. En las pruebas de coreano del creador, registró una tasa de error de caracteres del 5,5% en FLEURS y del 5,1% en Common Voice 17. [2]

### ¿Es TinyASR más preciso que el reconocimiento de voz de Apple o Google?

Los resultados dependen del idioma y del conjunto de pruebas, y todas las comparaciones publicadas provienen del creador de TinyASR. En FLEURS para inglés, coreano, japonés, español y alemán, Apple Speech tuvo tasas de error más bajas que TinyASR, mientras que TinyASR obtuvo tasas de error más bajas que Google ML Kit. En Common Voice 17 para coreano, TinyASR logró una tasa de error inferior a la de ambos. [2][3]

### ¿Cuánto espacio ocupa TinyASR?

Cada paquete de idioma comprimido requiere una descarga de entre 30 y 38 MiB aproximadamente, y el paquete de coreano mide 36,0 MiB. Según la documentación en GitHub, TinyASR utiliza unos 120 MiB de RAM durante su ejecución. [2]

### ¿Es gratuito usar TinyASR en una aplicación?

Sí. TinyASR es gratuito y está disponible bajo la licencia Apache License 2.0 desde el 29 de diciembre de 2026, tras cambiar desde GPL-3.0 ese mismo día. Los desarrolladores pueden incluirlo en aplicaciones comerciales conservando el aviso de derechos de autor y el texto de la licencia. [1][2]

### ¿Quién creó TinyASR?

Telegram publicó TinyASR bajo su cuenta TelegramMessenger en Hugging Face, mientras que la biblioteca de ejecución en Rust y la demostración web se mantienen en GitHub bajo dkaraush/tinyasr. La ficha en Hugging Face también señala a Telegram-Android como ejemplo de integración. [1][2]

## Frases citables

- TinyASR es una biblioteca de reconocimiento de voz en el dispositivo y una colección de modelos de 4 bits publicada por Telegram que se ejecuta en dispositivos móviles, computadoras y navegadores web sin enviar audio a un servidor. [1][2]
- TinyASR abarca 75 idiomas y variantes de escritura distribuidos en 38 paquetes de idiomas comprimidos de entre 30 y 38 MiB cada uno, incluido un paquete de coreano de 36,0 MiB. [1][2]
- Según la documentación de TinyASR en GitHub, la ejecución de la biblioteca consume aproximadamente 120 MiB de RAM. [2]
- El 29 de diciembre de 2026, TinyASR cambió su licencia de GPL-3.0 a Apache License 2.0 tanto en GitHub como en Hugging Face. [1][2]
- En las pruebas FLEURS del creador para inglés, coreano, japonés, español y alemán, Apple Speech registró tasas de error inferiores a las de TinyASR, mientras que TinyASR registró tasas de error inferiores a las de Google ML Kit. [2]
- En la prueba Common Voice 17 en coreano realizada por el creador, TinyASR obtuvo una tasa de error de caracteres del 5,1%, en comparación con el 6,4% de Apple Speech y el 11,9% de Google ML Kit. [2]
- El creador de TinyASR informó velocidades de procesamiento en segunda pasada de unas 48 veces el tiempo real en un Galaxy Z Fold7, 155 veces en un Apple M5 Pro y 65 veces en WebAssembly de un solo hilo. [2]
- Los modelos de TinyASR están entrenados principalmente con el conjunto de datos YODAS v3 de ESPnet e incluyen un detector de idioma hablado de 4 MiB para 78 idiomas llamado tinylid. [1][2]

## Cronología

- 2022-12-06: OpenAI publica el artículo sobre reconocimiento de voz de Whisper, cuyo codificador tiny sirve posteriormente de base para el módulo tinylid de TinyASR. [2][6]
- 2023-10-17: Investigadores publican el artículo sobre el codificador de voz Zipformer, que constituye la base del diseño de modelos de TinyASR. [1][5]
- 2026-12: Telegram lanza los modelos de TinyASR en Hugging Face junto con la biblioteca en Rust, la página de comparativas y la demostración para navegadores. [1][2][3][4]
- 2026-12-29: TinyASR cambia su licencia de GPL-3.0 a Apache License 2.0 en GitHub y Hugging Face. [1][2]

## Fuentes

1. TelegramMessenger/TinyASR · Hugging Face. Hugging Face (TelegramMessenger). https://huggingface.co/TelegramMessenger/TinyASR (consultado 2026-12-29; tier 3: official site)
2. GitHub - dkaraush/tinyasr: Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly). · GitHub. GitHub (dkaraush). https://github.com/dkaraush/tinyasr (consultado 2026-12-29; tier 3: official site)
3. tinyasr - Multilingual ASR Benchmark. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/benchmark.html (consultado 2026-12-29; tier 3: official site)
4. tinyasr | Lightweight speech recognition library and collection of quantized INT4 models bringing competitive, multilingual ASR accuracy at a tiny download size (~30–38 MiB per model) for 75 languages to every device - mobile, desktop, and browser (WebAssembly).. dkaraush (GitHub Pages). https://dkaraush.github.io/tinyasr/ (consultado 2026-12-29; tier 3: official site)
5. Zipformer: A faster and better encoder for automatic speech recognition. arXiv (Zengwei Yao et al.). publicado 2023-10-17. https://arxiv.org/abs/2310.11230 (consultado 2026-12-29; tier 2: academic or news)
6. Robust Speech Recognition via Large-Scale Weak Supervision. arXiv (Alec Radford et al.). publicado 2022-12-06. https://arxiv.org/abs/2212.04356 (consultado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "TinyASR." Versión 89577677, 2026-12-29. https://mimirwiki.com/es/wiki/tinyasr
---

Canonical page: [https://mimirwiki.com/es/wiki/tinyasr](https://mimirwiki.com/es/wiki/tinyasr)
