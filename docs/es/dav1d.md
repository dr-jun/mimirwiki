---
title: "dav1d (decodificador AV1)"
subtitle: "Decodificador por CPU multiplataforma y de código abierto para el formato de video AV1 mantenido por VideoLAN"
canonical_url: https://mimirwiki.com/es/wiki/dav1d
language: es
page_class: entity
revision_sha256: 200e0303ea6fd67b6523c632b90125c04bb38417adbf4168ce4b013111c87b46
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 17
alternates:
  md: https://mimirwiki.com/es/wiki/dav1d.md
  txt: https://mimirwiki.com/es/wiki/dav1d.txt
  json: https://mimirwiki.com/es/wiki/dav1d.json
  jsonld: https://mimirwiki.com/es/wiki/dav1d.jsonld
translations:
  en: https://mimirwiki.com/wiki/dav1d
  ko: https://mimirwiki.com/ko/wiki/dav1d
  ja: https://mimirwiki.com/ja/wiki/dav1d
  zh: https://mimirwiki.com/zh/wiki/dav1d
  de: https://mimirwiki.com/de/wiki/dav1d
  fr: https://mimirwiki.com/fr/wiki/dav1d
  pt: https://mimirwiki.com/pt/wiki/dav1d
  ru: https://mimirwiki.com/ru/wiki/dav1d
  it: https://mimirwiki.com/it/wiki/dav1d
  hi: https://mimirwiki.com/hi/wiki/dav1d
  ar: https://mimirwiki.com/ar/wiki/dav1d
---

> Canonical page: [https://mimirwiki.com/es/wiki/dav1d](https://mimirwiki.com/es/wiki/dav1d)

# dav1d (decodificador AV1)

> dav1d es un decodificador por software libre y de código abierto para AV1 creado por colaboradores de VideoLAN, VLC y FFmpeg con el apoyo de AOMedia. Permite una reproducción rápida de AV1 basada en CPU en navegadores como Firefox y Chrome, herramientas multimedia como VLC y FFmpeg, dispositivos con Android 12 o superior y aplicaciones de Meta y Netflix. La versión 1.6.0 ('Concorde', 2026-12-26) introdujo un planificador mayoritariamente libre de bloqueos, logrando una decodificación a 1080p con 64 hilos aproximadamente un 40 % más rápida en pruebas de los desarrolladores.

dav1d es un decodificador por software multiplataforma y de código abierto para el formato de video AV1 desarrollado por las comunidades de VideoLAN, VLC y FFmpeg con el patrocinio de la Alliance for Open Media (AOMedia). El nombre es un acrónimo recursivo del inglés 'dav1d is an AV1 decoder' (dav1d es un decodificador AV1). Escrito en C99 y lenguaje ensamblador optimizado manualmente, dav1d decodifica video AV1 en CPU de propósito general en equipos de escritorio, dispositivos móviles y sistemas integrados cuando no se dispone de decodificación por hardware dedicado. La versión 1.6.0 ('Concorde'), publicada el 2026-12-26, renovó el planificador de tareas para reducir la contención de hilos en procesadores con un elevado número de núcleos.

**También conocido como:** libdav1d, decodificador dav1d

## Datos clave

- **Última versión:** 1.6.0 ('Concorde'), 2026-12-26 (al 2026-12-27) [1]
- **Licencia:** BSD de 2 cláusulas (BSD 2-Clause) [4]
- **Lenguaje y compilación:** C99 y ensamblador; Meson y Ninja [4]
- **Decodificación 1080p con 64 hilos en 1.6.0:** Aproximadamente un 40 % más rápida con el nuevo planificador (medido por los desarrolladores) (al 2026-12-26) [1]
- **Proyecto sucesor:** dav2d (decodificador AV2, anunciado el 2026-05-31) [12]

## Datos básicos

- **Nombre completo:** dav1d is an AV1 decoder [3]
- **Desarrolladores:** Comunidades de VideoLAN, VLC y FFmpeg (patrocinado por AOMedia) [3]
- **Anuncio inicial:** 2018-10-01 [3]
- **Primera versión oficial:** 0.1.0 ('Gazelle'), 2018-12-11 [16]
- **Última versión:** 1.6.0 ('Concorde'), 2026-12-26 (al 2026-12-27) [1]
- **Versión anterior:** 1.5.5 ('Sonic'), 2026-11-27 [2]
- **Licencia:** BSD de 2 cláusulas (BSD 2-Clause) [4]
- **Escrito en:** C99 y ensamblador SIMD [4]
- **Sistema de compilación:** Meson y Ninja [4]
- **Cobertura del formato:** Todas las funciones de AV1; 8, 10 y 12 bits; 4:2:0, 4:2:2, 4:4:4, monocromo [16]
- **Vulnerabilidad corregida:** CVE-2024-1580 (corregida en 1.4.0) [2]

## Función de dav1d en la reproducción de video AV1

dav1d decodifica AV1, un códec de video libre de regalías publicado por la Alliance for Open Media, directamente en la CPU de un dispositivo.[3][5] El presidente de VideoLAN, Jean-Baptiste Kempf, presentó el proyecto el 2018-10-01 señalando que el decodificador de referencia de AV1 era una base de código de investigación con mucho margen de mejora.[3] Las comunidades detrás de VideoLAN, VLC y FFmpeg construyeron dav1d para que fuera compacto, rápido, con un manejo adecuado de hilos y portable entre sistemas operativos y arquitecturas de procesadores.[3][4]

Muchos dispositivos no contaban con un decodificador AV1 por hardware cuando apareció el formato y, en particular, los teléfonos de menor precio a menudo siguen careciendo de uno, por lo que los navegadores y las aplicaciones de video decodifican AV1 por software en la CPU.[5][8] dav1d es compatible con toda la especificación AV1, incluidas profundidades de color de 8, 10 y 12 bits, así como perfiles 4:2:0, 4:2:2, 4:4:4 y monocromo.[16] Está escrito en C99 con optimizaciones en ensamblador específicas para cada arquitectura, se compila con Meson y Ninja, y se distribuye bajo la licencia permisiva BSD de 2 cláusulas (BSD 2-Clause) para que tanto el software de código abierto como el propietario puedan integrarlo.[3][4]

## Dónde se utiliza dav1d

dav1d funciona como el decodificador AV1 por software predeterminado o integrado en los principales navegadores web, sistemas operativos móviles, entornos multimedia y aplicaciones de transmisión en continuo.[5][8][9] En una publicación de lanzamiento del 2026-07-17 para la versión 1.5.4, el desarrollador Jean-Baptiste Kempf estimó que dav1d estaba "probablemente ejecutándose en miles de millones de dispositivos".[15] De manera similar, AOMedia incluye a Google Chrome, Safari, Mozilla Firefox, Microsoft Edge, Android, iOS, Windows, macOS, Linux, FFmpeg y VLC entre las plataformas y herramientas que utilizan la biblioteca.[5]

| Software o plataforma | Función de dav1d | Fecha de inicio o informe |
| --- | --- | --- |
| Mozilla Firefox | Decodificador AV1 predeterminado en escritorio (Windows, macOS, Linux) a partir de Firefox 67 | Mayo de 2019[9] |
| Aplicación de Netflix para Android | Reproducción de AV1 por software compatible con flujos de 10 bits | 2020-02-05[11] |
| Meta (Facebook e Instagram Reels) | Decodificador AV1 en el reproductor de video de iOS y Android, elegido tras pruebas de rendimiento | 2023-02-21[10] |
| Android 12 y posteriores | Distribuido mediante la actualización del sistema de Google Play de marzo de 2024; al principio las aplicaciones debían habilitarlo de forma explícita | Informe del 2024-04-19[8] |
| Chrome, Safari, Firefox, Edge | Reproducción de AV1 en navegadores web (resumen de AOMedia) | Resumen del 2026-04-29[5] |
| VLC | Reproducción de AV1 (resumen de AOMedia) | Resumen del 2026-04-29[5] |
| FFmpeg | Decodificador `libdav1d`, habilitado en tiempo de compilación con `--enable-libdav1d` | Documentación de FFmpeg, consultada el 2026-12-27[17] |

## Cambios y rendimiento en dav1d 1.6.0 Concorde

dav1d 1.6.0, con nombre en clave 'Concorde', se publicó el 2026-12-26 como la primera versión de la serie Concorde.[1][2] El lanzamiento comprende 137 confirmaciones de cambios (commits) de 8 colaboradores, de las cuales más de 100 fueron realizadas por Henrik Gramner.[1] Su cambio de ingeniería central sustituye el planificador de tareas anterior por un diseño mayoritariamente libre de bloqueos que emplea un ordenamiento explícito de memoria para el seguimiento del progreso, una pila de tareas pendientes libre de bloqueos, ausencia de exclusión mutua (mutex) por fotograma y activaciones de hilos enviadas únicamente cuando hay trabajo listo.[1][2] Según el anuncio de lanzamiento, estos cambios redujeron los cambios de contexto de hilos a una vigésima parte del nivel anterior con 64 hilos.[1]

La actualización también construye las máscaras del filtro de bucle en la pasada de reconstrucción en lugar de en la pasada de decodificación entrópica, de modo que el siguiente fotograma puede comenzar antes.[1][2] La información de bloques conservada entre las dos pasadas ahora se empaqueta en 8, 16 o 24 bytes por bloque, lo que reduce cuatro veces el tamaño de ese búfer.[1] Junto con paletas, niveles de filtro de bucle y tablas de probabilidad más pequeños, esto redujo el uso máximo de memoria a 1080p entre un 6 % y un 17 % cuando el multihilo por fotogramas (decodificación de varios fotogramas a la vez) está activado, e hizo que la decodificación fuera entre un 2 % y un 3 % más rápida en un AMD Ryzen 7950X en las pruebas de los desarrolladores.[1] Otras optimizaciones abarcan el grano cinematográfico AVX2 en x86, el grano cinematográfico y el código de predicción/movimiento de alta profundidad de bits en AArch64, la omisión del filtro de bucle con máscara vacía, la omisión de CDEF y el manejo de argumentos de la interfaz de línea de comandos (CLI).[2]

Las mejoras de velocidad que figuran a continuación provienen de los desarrolladores de dav1d, quienes decodificaron un fragmento de video a 1080p antes y después del nuevo planificador; Phoronix y Linuxiac informaron las mismas cifras.[1][6][7] Con el planificador antiguo, la velocidad de decodificación casi dejaba de aumentar después de los 12 hilos y disminuía a partir de los 32.[1] La publicación de lanzamiento advierte que otros equipos arrojarán cifras diferentes.[1]

| Número de hilos | Mejora de velocidad con el nuevo planificador (video a 1080p) | Medido por |
| --- | --- | --- |
| 4 u 8 hilos | Aproximadamente entre un 2 % y un 3 % más rápido | Desarrolladores de dav1d[1] |
| 32 hilos | Aproximadamente un 12 % más rápido | Desarrolladores de dav1d[1] |
| 64 hilos | Aproximadamente un 40 % más rápido, con 20 veces menos cambios de contexto | Desarrolladores de dav1d[1] |

## Historial de versiones de dav1d

Tras su anuncio el 2018-10-01, dav1d alcanzó su primera versión oficial, 0.1.0 ('Gazelle'), el 2018-12-11 con soporte completo para la especificación AV1 hasta 12 bits.[3][16] Durante la rama 1.5.x 'Sonic', el trabajo se centró en gran medida en la portabilidad y en conjuntos de instrucciones más recientes como RISC-V, además del mantenimiento continuo en ARM y x86.[15] La versión 1.5.4 llegó el 2026-07-17 y la 1.5.5 el 2026-11-27, precediendo inmediatamente a la 1.6.0 del 2026-12-26.[1][2][15]

A fecha de 2026-12-27, la página del proyecto en VideoLAN todavía indicaba la versión 1.5.4 como la más reciente, mientras que el registro de cambios `NEWS` en el repositorio de código fuente ya incluía las versiones 1.5.5 y 1.6.0.[2][4] Las correcciones de errores en la versión 1.6.0 también abordan la salida de capas espaciales, la notificación de errores de decodificación, los accesos fuera de límites con pasos (strides) negativos, un cierre inesperado por pila desalineada en x86-32 y el rechazo de dimensiones de fotograma excesivas y grupos de mosaicos (tile groups) no válidos.[2]

## Actualizaciones de seguridad, rav1d y el sucesor dav2d

Los decodificadores de video complejos procesan flujos multimedia no confiables y son objeto de un seguimiento exhaustivo para detectar errores de seguridad de memoria.[14] CVE-2024-1580 describió un desbordamiento de enteros en dav1d provocado por videos con tamaños de fotograma muy grandes, lo que podía corromper la memoria.[13] El registro de cambios de dav1d incluye la corrección en la versión 1.4.0, y la entrada en la Base de Datos Nacional de Vulnerabilidades de EE. UU. (U.S. National Vulnerability Database, NVD) recomienda actualizar a una versión posterior a la 1.4.0.[2][13] Las puntuaciones base CVSS 3.1 en la NVD difieren según el evaluador: el NIST califica el fallo con un 8.8 (Alto), y Google, que lo notificó, lo califica con un 5.9 (Medio).[13]

De dav1d surgieron dos proyectos relacionados.[12][14] En primer lugar, la iniciativa Prossimo de ISRG e Immunant crearon **rav1d**, una adaptación a Rust con seguridad de memoria que traduce el código en C de dav1d mientras reutiliza sus rutinas existentes en ensamblador optimizado manualmente.[14] En segundo lugar, el 2026-05-31, VideoLAN anunció **dav2d**, un decodificador independiente de código abierto bajo la misma licencia de estilo BSD para el códec de video sucesor AV2.[12] Kempf escribió en la publicación de lanzamiento de la versión 1.6.0 que la mayor parte del trabajo se destina ahora a dav2d, y que dav1d permanecerá porque AV1 "estará ahí durante mucho tiempo".[1]

## Preguntas frecuentes

### ¿Qué es dav1d?

dav1d es un decodificador por software libre y de código abierto para el formato de video AV1 escrito en C99 y ensamblador por las comunidades de VideoLAN, VLC y FFmpeg con el patrocinio de la Alliance for Open Media. Se ejecuta en CPU bajo la licencia BSD de 2 cláusulas (BSD 2-Clause) para permitir una reproducción rápida de AV1 en equipos de escritorio, teléfonos y aplicaciones. [3][4]

### ¿Qué programas y sistemas operativos utilizan dav1d?

dav1d se utiliza en VLC, FFmpeg (a través de su decodificador `libdav1d`), Firefox de escritorio (predeterminado desde Firefox 67 en mayo de 2019), dispositivos con Android 12 y posteriores (desde la actualización del sistema de Google Play de marzo de 2024), las aplicaciones de Facebook e Instagram Reels de Meta y la aplicación de Netflix para Android. AOMedia también enumera Chrome, Safari, Edge, iOS, Windows, macOS y Linux. [5][8][9][10][11][17]

### ¿Cuánto más rápido es dav1d 1.6.0?

En la propia prueba de los desarrolladores con un fragmento de video a 1080p, el nuevo planificador de dav1d 1.6.0 hizo que la decodificación fuera aproximadamente un 40 % más rápida con 64 hilos, cerca de un 12 % más rápida con 32 hilos y entre un 2 % y un 3 % más rápida con 4 u 8 hilos. El uso máximo de memoria con multihilo por fotogramas se redujo entre un 6 % y un 17 % a 1080p. Los desarrolladores señalan que otros equipos arrojarán cifras diferentes. [1]

### ¿Pueden los teléfonos sin decodificador AV1 por hardware reproducir igualmente video AV1?

Sí. Un teléfono sin decodificador AV1 por hardware puede decodificar AV1 en su CPU mediante un decodificador por software como dav1d. Los dispositivos con Android 12 y versiones posteriores recibieron dav1d a través de la actualización del sistema de Google Play de marzo de 2024, y 9to5Google informó que la mayoría de ellos pueden reproducir al menos video a 720p a 30 fotogramas por segundo de esta manera, aunque al principio las aplicaciones debían habilitarlo de forma explícita. [5][8]

### ¿En qué se diferencia dav1d de dav2d?

dav1d decodifica el formato de video AV1 finalizado en 2018, mientras que dav2d es un proyecto más reciente de VideoLAN anunciado el 2026-05-31 para decodificar AV2, el códec sucesor desarrollado por la Alliance for Open Media. Ambos utilizan una licencia de código abierto de estilo BSD, y dav1d sigue recibiendo mantenimiento de forma paralela al desarrollo de dav2d. [1][12]

## Frases citables

- dav1d es un decodificador por software de código abierto para AV1 escrito en C99 y ensamblador bajo la licencia BSD de 2 cláusulas (BSD 2-Clause). [4]
- dav1d 1.6.0 ('Concorde') se anunció el 2026-12-26 con 137 confirmaciones de cambios de 8 colaboradores, más de 100 de ellas realizadas por Henrik Gramner. [1]
- En la prueba de los desarrolladores con un video a 1080p, el planificador introducido en dav1d 1.6.0 fue aproximadamente un 40 % más rápido con 64 hilos y provocó 20 veces menos cambios de contexto. [1]
- dav1d 1.6.0 redujo el uso máximo de memoria con multihilo por fotogramas entre un 6 % y un 17 % a 1080p e hizo que su búfer de información de bloques fuera cuatro veces más pequeño. [1]
- Firefox 67 habilitó dav1d de forma predeterminada en equipos de escritorio con Windows, macOS y Linux en mayo de 2019. [9]
- Los dispositivos con Android 12 y posteriores recibieron dav1d mediante la actualización del sistema de Google Play de marzo de 2024, lo que permitió la decodificación por software a 720p30 en la mayoría de los dispositivos. [8]
- CVE-2024-1580, un desbordamiento de enteros en tamaños de fotograma AV1 muy grandes que dav1d corrigió en la versión 1.4.0, tiene puntuaciones CVSS 3.1 de 8.8 según el NIST y de 5.9 según Google. [2][13]
- VideoLAN anunció dav2d el 2026-05-31 como un decodificador AV2 de código abierto que continúa la labor iniciada con dav1d. [12]

## Cronología

- 2018-10-01: Jean-Baptiste Kempf presenta públicamente dav1d en nombre de las comunidades de VideoLAN, VLC y FFmpeg. [3]
- 2018-12-11: Se publica la primera versión oficial, dav1d 0.1.0 ('Gazelle'), con soporte completo para la especificación AV1 incluidos los 12 bits. [16]
- 2019-05: Firefox 67 habilita dav1d como su decodificador AV1 predeterminado en plataformas de escritorio. [9]
- 2020-02-05: Netflix comienza a transmitir AV1 de 10 bits en Android utilizando dav1d. [11]
- 2023-02-21: Meta detalla la implementación de dav1d como decodificador AV1 a nivel de aplicación para Facebook e Instagram Reels. [10]
- 2024-02-19: Se publica en la NVD la vulnerabilidad CVE-2024-1580, un desbordamiento de enteros corregido en dav1d 1.4.0. [2][13]
- 2024-04-19: 9to5Google informa del despliegue de dav1d en dispositivos con Android 12 o superior mediante la actualización del sistema de Google Play de marzo de 2024. [8]
- 2024-09-09: ISRG Prossimo publica el primer artículo técnico sobre rav1d, una adaptación a Rust del código en C de dav1d. [14]
- 2026-05-31: VideoLAN anuncia dav2d, un decodificador de código abierto para AV2. [12]
- 2026-07-17: Se lanza dav1d 1.5.4 con optimizaciones para RISC-V y ARM. [15]
- 2026-11-27: Se lanza dav1d 1.5.5 ('Sonic') con optimizaciones de CDEF y vectores de movimiento. [2]
- 2026-12-26: Se lanza dav1d 1.6.0 ('Concorde') con un planificador de tareas mayoritariamente libre de bloqueos. [1]

## Fuentes

1. dav1d 1.6.0 Concorde. Jean-Baptiste Kempf Blog. publicado 2026-12-26. https://jbkempf.com/blog/2026/dav1d-1.6.0/ (consultado 2026-12-27; tier 3: official site)
2. NEWS. VideoLAN (GitHub mirror of dav1d). https://github.com/videolan/dav1d/blob/master/NEWS (consultado 2026-12-27; tier 3: official site)
3. Introducing dav1d: a new AV1 decoder. Jean-Baptiste Kempf Blog. publicado 2018-10-01. https://jbkempf.com/blog/Introducing-dav1d/ (consultado 2026-12-27; tier 3: official site)
4. dav1d is an AV1 decoder. VideoLAN. https://www.videolan.org/projects/dav1d.html (consultado 2026-12-27; tier 3: official site)
5. What is dav1d - and Why it Matters. Alliance for Open Media. publicado 2026-04-29. https://aomedia.org/blog%20posts/What-is-dav1d-and-Why-it-Matters/ (consultado 2026-12-27; tier 3: official site)
6. Dav1d 1.6 Released With Much Greater Scalability For Today's High Core Count CPUs. Phoronix. publicado 2026-12-27. https://www.phoronix.com/news/dav1d-1.6-Released (consultado 2026-12-27; tier 2: academic or news)
7. VideoLAN Releases dav1d 1.6 With Faster AV1 Decoding. Linuxiac. publicado 2026-12-27. https://linuxiac.com/videolan-releases-dav1d-1-6-with-faster-av1-decoding/ (consultado 2026-12-27; tier 2: academic or news)
8. Android adds new software-based AV1 decoder to most devices, YouTube uses it. 9to5Google. publicado 2024-04-19. https://9to5google.com/2024/04/19/android-av1-software-decoder/ (consultado 2026-12-27; tier 2: academic or news)
9. Firefox brings you smooth video playback with the world's fastest AV1 decoder. Mozilla Hacks. publicado 2019-05-23. https://hacks.mozilla.org/2019/05/firefox-brings-you-smooth-video-playback-with-the-worlds-fastest-av1-decoder/ (consultado 2026-12-27; tier 3: official site)
10. How Meta brought AV1 to Reels. Engineering at Meta. publicado 2023-02-21. https://engineering.fb.com/2023/02/21/video-engineering/av1-codec-facebook-instagram-reels/ (consultado 2026-12-27; tier 3: official site)
11. Netflix Now Streaming AV1 on Android. Netflix TechBlog. publicado 2020-02-05. https://netflixtechblog.com/netflix-now-streaming-av1-on-android-d5264a515202 (consultado 2026-12-27; tier 3: official site)
12. Let dav2d be. Jean-Baptiste Kempf Blog. publicado 2026-05-31. https://jbkempf.com/blog/2026/dav2d/ (consultado 2026-12-27; tier 3: official site)
13. CVE-2024-1580 Detail. NIST National Vulnerability Database. publicado 2024-02-19. https://nvd.nist.gov/vuln/detail/CVE-2024-1580 (consultado 2026-12-27; tier 1: government or public registry)
14. Porting C to Rust for a Fast and Safe AV1 Media Decoder. ISRG Prossimo. publicado 2024-09-09. https://www.memorysafety.org/blog/porting-c-to-rust-for-av1/ (consultado 2026-12-27; tier 3: official site)
15. dav1d 1.5.4. Jean-Baptiste Kempf Blog. publicado 2026-07-17. https://jbkempf.com/blog/2026/dav1d-1.5.4/ (consultado 2026-12-27; tier 3: official site)
16. First release of dav1d, the AV1 decoder. Jean-Baptiste Kempf Blog. publicado 2018-12-11. https://jbkempf.com/blog/First-release-of-dav1d/ (consultado 2026-12-27; tier 3: official site)
17. FFmpeg Codecs Documentation (libdav1d). FFmpeg. https://ffmpeg.org/ffmpeg-codecs.html (consultado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "dav1d (decodificador AV1)." Versión 200e0303, 2026-12-27. https://mimirwiki.com/es/wiki/dav1d
---

Canonical page: [https://mimirwiki.com/es/wiki/dav1d](https://mimirwiki.com/es/wiki/dav1d)
