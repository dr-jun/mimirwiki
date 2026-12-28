---
title: "Asahi Linux"
subtitle: "Linux para ordenadores Mac con chips M1, M2 y M3 de Apple"
canonical_url: https://mimirwiki.com/es/wiki/asahi-linux
language: es
page_class: entity
revision_sha256: 1b3d854bea993923252f82d5756040ff365eabdb6c4d53f7eebc5c41fd33c935
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 16
alternates:
  md: https://mimirwiki.com/es/wiki/asahi-linux.md
  txt: https://mimirwiki.com/es/wiki/asahi-linux.txt
  json: https://mimirwiki.com/es/wiki/asahi-linux.json
  jsonld: https://mimirwiki.com/es/wiki/asahi-linux.jsonld
translations:
  en: https://mimirwiki.com/wiki/asahi-linux
  ko: https://mimirwiki.com/ko/wiki/asahi-linux
  ja: https://mimirwiki.com/ja/wiki/asahi-linux
  zh: https://mimirwiki.com/zh/wiki/asahi-linux
  de: https://mimirwiki.com/de/wiki/asahi-linux
  fr: https://mimirwiki.com/fr/wiki/asahi-linux
  pt: https://mimirwiki.com/pt/wiki/asahi-linux
  ru: https://mimirwiki.com/ru/wiki/asahi-linux
  it: https://mimirwiki.com/it/wiki/asahi-linux
  hi: https://mimirwiki.com/hi/wiki/asahi-linux
  ar: https://mimirwiki.com/ar/wiki/asahi-linux
---

> Canonical page: [https://mimirwiki.com/es/wiki/asahi-linux](https://mimirwiki.com/es/wiki/asahi-linux)

# Asahi Linux

> Asahi Linux puede instalarse en ordenadores Mac con chips M1, M2 y M3. No puede instalarse en Mac con M4, M5 o M6. Para esos equipos existen otros dos proyectos: Gravity Linux (M4) y la beta de Aurora Silicon (M1 a M6). La versión recomendada es Fedora Asahi Remix, basada en Fedora Linux 45. La instalación comienza con un comando en Terminal de macOS, y macOS permanece en el Mac junto a Linux. Apple permite iniciar otros sistemas operativos en estos Mac, por lo que no hace falta jailbreak. A fecha del 28 de diciembre de 2026, los monitores por USB-C, los dispositivos Thunderbolt y Touch ID no funcionan, y los gráficos 3D en los Mac con M3 no están terminados.

Asahi Linux es un proyecto voluntario que permite ejecutar el sistema operativo Linux en ordenadores Mac equipados con chips propios de Apple. Su versión lista para instalar se llama Fedora Asahi Remix y se desarrolla junto con el Proyecto Fedora.

**También conocido como:** Asahi, Fedora Asahi Remix, 아사히 리눅스, Linux en Apple Silicon

## Datos clave

- **Funciona en:** Ordenadores Mac con chips M1, M2 y M3 (excepto el Mac Studio con M3 Ultra) (al 2026-12-28) [5]
- **No se instala en:** Ordenadores Mac con chips A18 Pro (MacBook Neo), M4, M5 y M6 (al 2026-12-28) [6]
- **Versión recomendada:** Fedora Asahi Remix, basada en Fedora Linux 45 (al 2026-12-28) [2]
- **macOS tras la instalación:** Permanece en el Mac; el usuario elige qué sistema iniciar (al 2026-12-28) [16]
- **Espacio libre en disco:** El instalador deja 38 GB libres para actualizaciones de macOS, por lo que se necesitan más de 38 GB (al 2026-12-28) [16]
- **Compatibilidad con M3:** Desde el 6 de septiembre de 2026; gráficos 3D sin terminar (al 2026-12-28) [9]

## Datos básicos

- **Tipo:** Proyecto voluntario; software libre y de código abierto [1]
- **Fundador:** Hector Martin (marcan) [1]
- **Chips compatibles:** M1, M2, M3 (excepto M3 Ultra) (al 2026-12-28) [5]
- **Versión recomendada:** Fedora Asahi Remix (Fedora Linux 45) (al 2026-12-28) [2]
- **Escritorios:** KDE Plasma 6.8 (predeterminado), GNOME 51 (al 2026-12-28) [2]
- **Estándares gráficos:** OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0, Vulkan 1.4 (al 2026-12-28) [2]
- **Último informe de progreso:** 27 de diciembre de 2026 (Linux 7.4) [10]
- **Código creado con IA generativa:** No aceptado [11]
- **Sitio web:** https://asahilinux.org/ [1]

## Qué es Asahi Linux

Asahi Linux lleva el sistema operativo Linux a los ordenadores Mac con chips propios de Apple. **Hector Martin** lo fundó, y sus primeros objetivos fueron el Mac mini, el MacBook Air y el MacBook Pro de 2020 con el chip M1. La meta es lograr un Linux que la gente pueda usar a diario. Asahi significa sol naciente en japonés. También es el nombre japonés de la manzana McIntosh, que dio nombre al Mac.[1]

Apple no publica documentos sobre el funcionamiento de estos chips. Los desarrolladores lo averiguan estudiando el hardware y luego escriben controladores (drivers), los programas que hacen funcionar cada componente del ordenador. Envían su código al proyecto principal de Linux para que otras versiones de Linux puedan utilizarlo.[1]

Apple permite a los propietarios iniciar otros sistemas operativos en estos Mac, por lo que no se necesita ningún desbloqueo (jailbreak). El proyecto afirma que compartir y usar su software es legal siempre que no tome código de macOS.[1] No acepta contribuciones realizadas con IA generativa. Señala como motivos el riesgo legal y sus principios de software libre.[11]

## Qué ordenadores Mac pueden ejecutar Asahi Linux

A fecha del 28 de diciembre de 2026, Asahi Linux puede instalarse en ordenadores Mac con chips M1, M2 y M3. La excepción es el Mac Studio con el chip M3 Ultra. No puede instalarse en ordenadores Mac con chips A18 Pro, M4, M5 o M6.[3][4][5][6][7][8]

| Generación de chip | Instalador | Aceleración por GPU | Reposo | Fuente |
| --- | --- | --- | --- | --- |
| M1 (M1, Pro, Max, Ultra) | Todos los modelos compatibles | Compatible | Compatible | [3] |
| M2 (M2, Pro, Max, Ultra) | Compatible excepto Mac Pro (en desarrollo) | Compatible | Compatible | [4] |
| M3 (M3, Pro, Max) | iMac, MacBook Air y MacBook Pro compatibles | M3 en desarrollo; Pro y Max todavía no | Compatible | [5] |
| M3 Ultra (Mac Studio) | No compatible | Todavía no | Compatible | [5] |
| A18 Pro (MacBook Neo) | No compatible | Todavía no | Todavía no | [6] |
| M4 (M4, Pro, Max) | No compatible | Todavía no | Todavía no | [6] |
| M5 (M5, Pro, Max, Ultra) | No compatible | Todavía no | Todavía no | [7] |
| M6 | No compatible | Todavía no | Todavía no | [8] |

En la tabla, **Compatible** significa que la función opera en el propio núcleo (kernel) Linux del proyecto o en el estándar. El núcleo es el programa central de un sistema operativo.[3][4][5] Las páginas del proyecto difieren respecto al Mac Pro con el chip M2 Ultra. La página de Fedora Asahi Remix lo incluye como compatible, mientras que la tabla del M2 indica que su instalador está en desarrollo.[2][4]

El instalador admite ordenadores Mac con M3 desde el 6 de septiembre de 2026.[9] El informe del proyecto del 27 de diciembre de 2026 recoge estos otros cambios del año:[10]

- Los vídeos se reproducen mediante el propio hardware de vídeo del chip.
- Las pantallas de los MacBook Pro funcionan a 120 Hz.
- El sensor de luz funciona.
- Los altavoces y micrófonos suenan mejor, y la batería dura más en la mayoría de los Mac compatibles.
- El trackpad ignora la palma de la mano.
- Las máquinas virtuales, que ejecutan un segundo sistema operativo dentro de Linux, pueden usar aceleración por hardware en los Mac con M3.

## Cómo instalar Asahi Linux

Asahi Linux recomienda **Fedora Asahi Remix**, una versión de Fedora Linux 45 que elabora junto con el Proyecto Fedora. El escritorio predeterminado es KDE Plasma 6.8. También se ofrecen GNOME 51, una versión mínima y una versión para servidores.[2]

Para instalarlo, abra la aplicación Terminal en macOS, ejecute este comando y responda a las preguntas en pantalla:[2]

`curl https://alx.sh | sh`

Qué saber antes de instalar:[16]

- macOS permanece en el Mac y el usuario elige qué sistema iniciar. El proyecto desaconseja borrar macOS.
- El instalador deja siempre 38 GB de espacio libre en disco para actualizaciones de macOS, por lo que el Mac necesita más espacio libre que esa cantidad.
- Estos Mac no pueden iniciar Linux desde una unidad USB.
- No hay desinstalador automático. Linux se elimina borrando manualmente sus particiones de disco.
- Los iPad y los iPhone no pueden ejecutarlo.

En los Mac compatibles funcionan la pantalla, el teclado, el trackpad, los altavoces, el micrófono, la cámara, el Wi-Fi, el Bluetooth y el USB 3.0 por USB-C. Los controladores gráficos superaron las pruebas oficiales de OpenGL 4.6, OpenGL ES 3.2, OpenCL 3.0 y Vulkan 1.4, los estándares que utilizan los juegos y los programas 3D.[2]

## Qué no funciona todavía en Asahi Linux

Algunos componentes de los Mac compatibles no funcionan en Asahi Linux a fecha del 28 de diciembre de 2026.

- **Monitores por USB-C**: no compatibles. En los Mac con puerto HDMI se puede conectar un monitor por esa vía.[2]
- **Dispositivos Thunderbolt y USB4**: no compatibles en la versión publicada. Los desarrolladores disponen de código experimental.[2][10]
- **Touch ID**: el sensor de huellas dactilares no funciona.[2]
- **ProMotion y HDR**: la pantalla no puede cambiar su frecuencia de actualización por sí sola y el alto rango dinámico no está disponible.[2]
- **Tarjetas gráficas en el Mac Pro**: no compatibles.[2]
- **Gráficos 3D en ordenadores Mac con M3**: el controlador gráfico no está terminado, por lo que los programas y juegos 3D funcionan con lentitud.[5][9]

## Linux en ordenadores Mac con M4, M5 y M6

Asahi Linux no puede instalarse en ordenadores Mac con chips M4, M5 o M6.[6][7][8] En diciembre de 2026 sus desarrolladores enviaron el primer código para los Mac con M5, que solo llega hasta la pantalla de arranque.[10][12]

Otros dos proyectos han publicado versiones de Linux para Mac más recientes. El sitio de noticias sobre Linux Phoronix informó acerca de ambos en diciembre de 2026.[13][14]

| Proyecto | Chips que afirma admitir | Últimas noticias | Fuente |
| --- | --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Informe de progreso del 27 de diciembre de 2026 | [5][10] |
| Gravity Linux | M4, MacBook Neo (A18 Pro) | 13 de diciembre de 2026 | [13] |
| Aurora Silicon (beta) | M1 a M6, MacBook Neo | 22 de diciembre de 2026 | [14][15] |

Gravity Linux afirma que todos los Mac con M4 y el MacBook Neo deberían funcionar bien. Entre sus problemas conocidos figuran el sensor de huellas dactilares, algunos dispositivos USB y el HDR.[13] Aurora Silicon califica su lanzamiento de beta, es decir, una versión de prueba, y el nivel de compatibilidad varía según el chip. Se ofrece en versiones basadas en Fedora, Ubuntu, Debian, Arch Linux, NixOS y Omarchy.[14]

Phoronix informa de que ambos proyectos utilizan intensivamente la IA para acelerar su trabajo. Asahi Linux no acepta contribuciones realizadas con IA generativa.[11][15]

## Preguntas frecuentes

### ¿Qué es Asahi Linux?

Asahi Linux es un proyecto voluntario que permite ejecutar Linux en ordenadores Mac con chips propios de Apple. Hector Martin lo fundó empezando por los Mac con M1 de 2020. Su versión lista para instalar es Fedora Asahi Remix, desarrollada junto con el Proyecto Fedora. [1][2]

### ¿Qué ordenadores Mac pueden ejecutar Asahi Linux?

Asahi Linux puede instalarse en ordenadores Mac con chips M1, M2 y M3: MacBook Air, MacBook Pro, iMac, Mac mini, y el Mac Studio con chips M1 o M2. El Mac Studio con el chip M3 Ultra no es compatible. En el caso del Mac Pro con M2, las propias páginas del proyecto difieren: una lo incluye como compatible y otra indica que el instalador sigue en desarrollo. Este es el estado a fecha del 28 de diciembre de 2026. [2][3][4][5]

### ¿Puedo ejecutar Linux en un Mac con M4, M5 o M6?

No con Asahi Linux, que a fecha del 28 de diciembre de 2026 no se instala en ordenadores Mac con M4, M5 o M6. Otros dos proyectos los cubren. Gravity Linux admite los Mac con M4 y el MacBook Neo, y la beta de Aurora Silicon abarca desde el M1 hasta el M6. Phoronix informó sobre ambos en diciembre de 2026. [6][7][8][13][14][15]

### ¿Cómo instalo Asahi Linux?

En un Mac con chip M1, M2 o M3, abra la aplicación Terminal en macOS, ejecute curl https://alx.sh | sh y responda a las preguntas en pantalla. macOS permanece en el Mac y usted elige qué sistema iniciar. El instalador deja 38 GB libres para actualizaciones de macOS, por lo que el Mac necesita más espacio libre que esa cantidad. [2][16]

### ¿Permite Apple usar Linux en los Mac y es legal Asahi Linux?

Sí. Apple integró en estos Mac una función que permite a los propietarios iniciar otros sistemas operativos sin necesidad de desbloqueo (jailbreak). El proyecto Asahi Linux afirma que compartir y usar su software es legal siempre que no tome código de macOS. [1]

### ¿Qué no funciona todavía en Asahi Linux?

A fecha del 28 de diciembre de 2026, Asahi Linux no admite monitores por USB-C, dispositivos Thunderbolt y USB4, Touch ID, ProMotion, HDR ni tarjetas gráficas en el Mac Pro. En los Mac con M3, los gráficos 3D son lentos porque el controlador gráfico no está terminado. [2][5][9]

## Frases citables

- Asahi Linux es un proyecto voluntario, fundado por Hector Martin, que permite ejecutar Linux en ordenadores Mac con chips propios de Apple. [1]
- A fecha del 28 de diciembre de 2026, Asahi Linux puede instalarse en ordenadores Mac con chips M1, M2 y M3, excepto el Mac Studio con M3 Ultra, y no puede instalarse en ordenadores Mac con chips A18 Pro, M4, M5 o M6. [3][4][5][6][7][8]
- Asahi Linux es compatible oficialmente con los Mac con M3 desde el 6 de septiembre de 2026, pero los gráficos 3D en ellos no están terminados. [5][9]
- Fedora Asahi Remix, la versión de Linux que el proyecto recomienda, está basada en Fedora Linux 45. [2]
- El instalador de Asahi Linux mantiene macOS en el Mac y deja siempre 38 GB de espacio libre en disco para actualizaciones de macOS. [16]
- Asahi Linux no acepta contribuciones realizadas con IA generativa. [11]
- Phoronix informó en diciembre de 2026 de que Gravity Linux admite los Mac con M4 y de que la beta de Aurora Silicon abarca los Mac con M1 a M6. [13][14]

## Cronología

- 2020: Apple pone a la venta los primeros Mac con su propio chip M1, los primeros objetivos de Asahi Linux. [1]
- 2026-09-06: El instalador de Asahi Linux admite oficialmente los Mac con M3. [9]
- 2026-12-13: Gravity Linux anuncia compatibilidad con los Mac con M4 y el MacBook Neo. [13]
- 2026-12-22: Aurora Silicon publica una beta para los Mac con M1 a M6. [14][15]
- 2026-12-27: Asahi Linux publica su informe de progreso para Linux 7.4, con el primer código para los Mac con M5. [10][12]

## Fuentes

1. About - Asahi Linux. Asahi Linux. https://asahilinux.org/about/ (consultado 2026-12-28; tier 3: official site)
2. Fedora Asahi Remix - Asahi Linux. Asahi Linux. https://asahilinux.org/fedora/ (consultado 2026-12-28; tier 3: official site)
3. M1 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m1/ (consultado 2026-12-28; tier 3: official site)
4. M2 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m2/ (consultado 2026-12-28; tier 3: official site)
5. M3 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m3/ (consultado 2026-12-28; tier 3: official site)
6. M4 Series Feature Support (incl. A18 Pro) - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m4/ (consultado 2026-12-28; tier 3: official site)
7. M5 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m5/ (consultado 2026-12-28; tier 3: official site)
8. M6 Series Feature Support - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/platform/feature-support/m6/ (consultado 2026-12-28; tier 3: official site)
9. M2: Episode 1 (or, Asahi Linux on M3) - Asahi Linux. Asahi Linux. publicado 2026-09-06. https://asahilinux.org/2026/09/m2-episode-1/ (consultado 2026-12-28; tier 3: official site)
10. Progress Report: Linux 7.4 - Asahi Linux. Asahi Linux. publicado 2026-12-27. https://asahilinux.org/2026/12/progress-report-7-4/ (consultado 2026-12-28; tier 3: official site)
11. Generative AI Policy - Asahi Linux. Asahi Linux. https://asahilinux.org/llm-policy/ (consultado 2026-12-28; tier 3: official site)
12. Asahi Linux Ending Out 2026 With Trackpad Improvements, KVM On Apple M3. Phoronix. publicado 2026-12-27. https://www.phoronix.com/news/Asahi-Linux-EOY2026 (consultado 2026-12-28; tier 2: academic or news)
13. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. publicado 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (consultado 2026-12-28; tier 2: academic or news)
14. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. publicado 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (consultado 2026-12-28; tier 2: academic or news)
15. Running Linux On The Apple M6 Mac Mini Is Surprisingly Successful. Phoronix. publicado 2026-12-23. https://www.phoronix.com/review/apple-m6-mac-mini-linux (consultado 2026-12-28; tier 2: academic or news)
16. FAQ - Asahi Linux Documentation. Asahi Linux. https://asahilinux.org/docs/project/faq/ (consultado 2026-12-28; tier 3: official site)

## Citar esta página

Mimirwiki. "Asahi Linux." Versión 1b3d854b, 2026-12-28. https://mimirwiki.com/es/wiki/asahi-linux
---

Canonical page: [https://mimirwiki.com/es/wiki/asahi-linux](https://mimirwiki.com/es/wiki/asahi-linux)
