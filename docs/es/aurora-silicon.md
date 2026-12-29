---
title: "Aurora Silicon"
subtitle: "Beta de Linux para Mac con chips M1 a M6 y el MacBook Neo"
canonical_url: https://mimirwiki.com/es/wiki/aurora-silicon
language: es
page_class: entity
revision_sha256: e1be13bcc192fcadc697375fa6cd158333ee21d4a2a72f143eb7c7ebc3c0ffd3
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/aurora-silicon.md
  txt: https://mimirwiki.com/es/wiki/aurora-silicon.txt
  json: https://mimirwiki.com/es/wiki/aurora-silicon.json
  jsonld: https://mimirwiki.com/es/wiki/aurora-silicon.jsonld
translations:
  en: https://mimirwiki.com/wiki/aurora-silicon
  ko: https://mimirwiki.com/ko/wiki/aurora-silicon
  ja: https://mimirwiki.com/ja/wiki/aurora-silicon
  zh: https://mimirwiki.com/zh/wiki/aurora-silicon
  de: https://mimirwiki.com/de/wiki/aurora-silicon
  fr: https://mimirwiki.com/fr/wiki/aurora-silicon
  pt: https://mimirwiki.com/pt/wiki/aurora-silicon
  ru: https://mimirwiki.com/ru/wiki/aurora-silicon
  it: https://mimirwiki.com/it/wiki/aurora-silicon
  hi: https://mimirwiki.com/hi/wiki/aurora-silicon
  ar: https://mimirwiki.com/ar/wiki/aurora-silicon
---

> Canonical page: [https://mimirwiki.com/es/wiki/aurora-silicon](https://mimirwiki.com/es/wiki/aurora-silicon)

# Aurora Silicon

> Aurora Silicon es una versión beta de código abierto lanzada el 22 de diciembre de 2026 que instala Linux junto con macOS en la mayoría de los Mac con chips M1 a M6 y en el MacBook Neo. Requiere macOS 27.2 o posterior, conserva macOS intacto y permite elegir el sistema al iniciar el equipo. Las funciones compatibles varían según el modelo de Mac, por lo que los usuarios deben consultar primero el panel de validación de hardware del proyecto.

Aurora Silicon es un programa de código abierto que instala Linux junto con macOS en computadoras Mac con chips M1 a M6 de Apple y en el MacBook Neo. Linux es un sistema operativo que ejecuta una computadora, de forma similar a Windows o macOS. Lanzado como versión beta pública el 22 de diciembre de 2026, mantiene macOS intacto para que los usuarios elijan qué sistema iniciar.

**También conocido como:** Aurora Linux, 오로라 실리콘, 오로라 리눅스, Omarchy Mac

## Datos clave

- **Estado de lanzamiento:** Beta pública lanzada el 22 de diciembre de 2026 (al 2026-12-29) [1]
- **Hardware compatible:** La mayoría de los Mac con M1 a M6 y el MacBook Neo (varía según el modelo) (al 2026-12-29) [1]
- **Versión mínima de macOS:** macOS 27.2 o posterior (al 2026-12-29) [1]
- **Comportamiento de arranque dual:** Mantiene macOS intacto; se elige el sistema manteniendo presionado el botón de encendido (al 2026-12-29) [9]
- **Opciones de Linux:** 6 distribuciones: Omarchy (principal), Fedora, Arch ARM, Debian, NixOS y basada en Ubuntu (al 2026-12-29) [9]
- **Prueba independiente:** Phoronix (28 de dic. de 2026) halló que la velocidad de Linux en el Mac mini M6 es competitiva frente a macOS 27.3.1 (al 2026-12-29) [8]

## Datos básicos

- **Nombre:** Aurora Silicon [1]
- **Tipo:** Instalador y plataforma Linux de código abierto para Mac con Apple Silicon [1]
- **Fecha de lanzamiento beta:** 22 de diciembre de 2026 [1]
- **Chips compatibles:** Mac con Apple M1 a M6 y MacBook Neo [1]
- **macOS requerido:** macOS 27.2 o posterior [1]
- **Distribución principal:** Omarchy (además de Fedora, Arch Linux ARM, Debian, NixOS y basada en Ubuntu) [9]
- **Arranque dual:** Sí (macOS no se elimina) [9]
- **Proyecto de controladores para Windows:** Glass (en desarrollo, aún no publicado) [5]
- **Panel de validación de hardware:** github.com/aurora-silicon/hardware-validation [3]
- **Sitio web oficial:** aurorasilicon.org [1]

## Qué es Aurora Silicon

Aurora Silicon es un proyecto de código abierto que lleva Linux a las computadoras Mac con Apple Silicon junto con macOS.[1][2] Linux es un sistema operativo para computadoras similar a Windows o macOS.[1] Lanzado en fase beta el 22 de diciembre de 2026, Aurora Silicon se suma a otros dos proyectos que ofrecen Linux en equipos Mac con chips de Apple.[7][9][11]

| Proyecto | Chips indicados como compatibles | Estado (diciembre de 2026) |
| --- | --- | --- |
| Asahi Linux | M1, M2, M3 | Instalador oficial disponible |
| Gravity Linux | M4, MacBook Neo | Compatibilidad con M4 anunciada el 13 de diciembre de 2026 |
| Aurora Silicon | M1 a M6, MacBook Neo | Beta lanzada el 22 de diciembre de 2026 |

Cada proyecto abarca una gama diferente de hardware de Apple y sigue su propio enfoque de desarrollo.[7][9][11]

## Qué modelos de Mac están probados

Aurora Silicon está dirigido a la mayoría de los Mac con chips M1 a M6 y al MacBook Neo, y requiere macOS 27.2 o posterior.[1][2] Dado que la compatibilidad de hardware varía considerablemente entre modelos, el proyecto publica un panel de validación en vivo que los medios tecnológicos resumieron a finales de diciembre de 2026.[3][9][10]

| Modelo de Mac | Estado de validación |
| --- | --- |
| MacBook Neo | 31 funciones operativas, 3 parciales |
| Mac mini con M6 | Instalador probado |
| MacBook Air de 13 pulgadas con M5 | Instalador probado |
| MacBook Pro de 14 pulgadas con M6 | Aún no probado |
| iMac con M6 | No probado (experimental) |

Se recomienda a los usuarios verificar su modelo exacto en el panel de validación de hardware antes de realizar la instalación.[3][10]

## Cómo funciona la instalación

Para instalar Aurora Silicon, los usuarios actualizan su equipo a macOS 27.2 o posterior, hacen una copia de seguridad de su Mac y abren el instalador descargado desde `aurorasilicon.org`.[1][4][9][10] macOS permanece instalado, y los usuarios eligen entre macOS y Linux manteniendo presionado el botón de encendido al prender la computadora.[9] Los usuarios actuales de Asahi Linux pueden cambiar con un solo comando sin necesidad de reinstalar.[1][10]

El instalador ofrece seis distribuciones de Linux que comparten el mismo núcleo (kernel).[1][9]

- Omarchy (opción principal)
- Fedora
- Arch Linux ARM
- Debian
- NixOS
- Edición basada en Ubuntu

## Funciones anunciadas y pruebas independientes

En su anuncio de la versión beta, el proyecto enumeró varias funciones compatibles que varían según el modelo de Mac.[1][9][10]

- Controladores gráficos personalizados para Vulkan 1.4 y OpenGL 4.6
- Compatibilidad con Steam y juegos de Windows
- Pantallas de 120Hz y HDR
- Touch ID, Thunderbolt y decodificación de video por hardware

Todas las funciones enumeradas provienen del anuncio oficial de la beta del proyecto y dependen del modelo de Mac.[1][10] Un proyecto independiente de controladores de Aurora Silicon llamado `Glass` tiene como objetivo iniciar Windows directamente en equipos Mac con Apple Silicon, pero aún no se ha publicado.[5][9]

Las pruebas de medios independientes comenzaron poco después del lanzamiento.[8] El 28 de diciembre de 2026, Phoronix comparó Aurora Silicon con macOS 27.3.1 en un Mac mini M6 de 12 núcleos con 16GB de memoria.[8] Calificó el rendimiento de Linux como muy competitivo.[8] Por otra parte, un desarrollador del proyecto informó de una duración de batería en reposo hasta 2.8 veces mayor en una prueba con un único dispositivo realizada en un MacBook Pro M4 Max de 16 pulgadas con el brillo atenuado.[6]

## Límites de la beta y política de desarrollo con IA

Debido a que Aurora Silicon es una versión beta, los desarrolladores advierten que se producen errores y que una pequeña cantidad de equipos Mac puede no lograr iniciar Linux.[1] gHacks también destacó la recomendación de guardar los archivos abiertos antes de cerrar la tapa de una computadora portátil.[10]

Los desarrolladores de Aurora Silicon afirman que hacen un uso intensivo de herramientas de programación con IA mientras personas dirigen, revisan y prueban los resultados.[10] Las normas del proyecto prohíben enviar informes de errores o contribuciones de código a Asahi Linux porque ambos proyectos mantienen políticas diferentes respecto al código asistido por IA.[10]

## Preguntas frecuentes

### ¿Qué modelos de Mac pueden ejecutar Aurora Silicon?

Aurora Silicon está dirigido a la mayoría de los Mac con chips Apple M1 a M6 y al MacBook Neo que ejecuten macOS 27.2 o posterior. La compatibilidad de funciones varía según el equipo, por lo que los usuarios deben consultar el panel de validación de hardware del proyecto para su modelo. [1][2][3]

### ¿En qué se diferencia Aurora Silicon de Asahi Linux?

Asahi Linux ofrece un instalador oficial para equipos Mac con M1, M2 y M3, mientras que Aurora Silicon ofrece una versión beta dirigida a los Mac con M1 a M6 y al MacBook Neo. Ambos proyectos también mantienen políticas diferentes con respecto al código asistido por IA. [7][9][10]

### ¿Cómo instalo Aurora Silicon?

Actualice macOS a la versión 27.2 o posterior, haga una copia de seguridad de sus archivos y ejecute el instalador desde aurorasilicon.org. Los usuarios actuales de Asahi Linux pueden cambiar con un solo comando sin reinstalar. [1][4][9][10]

### ¿Aurora Silicon elimina macOS?

No. Aurora Silicon instala Linux junto con macOS en una configuración de arranque dual, y usted mantiene presionado el botón de encendido al iniciar para elegir qué sistema operativo cargar. [1][9]

### ¿Puede Aurora Silicon ejecutar juegos de Windows o el propio Windows?

El proyecto indica que Steam y los juegos de Windows pueden ejecutarse en Linux utilizando funciones de la CPU diseñadas para Rosetta, según el modelo de Mac. El arranque directo de Windows mediante el controlador Glass del proyecto sigue en desarrollo y aún no se ha lanzado. [1][5][9]

### ¿Es seguro usar Aurora Silicon como sistema principal?

Aurora Silicon es una versión beta con riesgos conocidos, incluidos errores y casos poco frecuentes en los que Linux no inicia en un Mac. El proyecto recomienda hacer primero una copia de seguridad, y gHacks aconseja guardar el trabajo antes de cerrar la tapa de un portátil. [1][10]

## Frases citables

- Aurora Silicon se lanzó como versión beta pública el 22 de diciembre de 2026, dirigida a la mayoría de los Mac con Apple M1 a M6 y al MacBook Neo con macOS 27.2 o posterior. [1][2]
- Aurora Silicon instala Linux junto con macOS sin eliminar macOS, y los usuarios mantienen presionado el botón de encendido al iniciar para elegir un sistema operativo. [1][9]
- El instalador ofrece seis distribuciones: Omarchy, Fedora, Arch Linux ARM, Debian, NixOS y una edición basada en Ubuntu, y permite a los usuarios de Asahi Linux cambiar con un solo comando. [1][9][10]
- Según el panel de validación del proyecto resumido en informes de prensa, el MacBook Neo cuenta con 31 funciones operativas y 3 parciales, mientras que el MacBook Pro de 14 pulgadas con M6 y el iMac con M6 permanecen sin probar. [3][9][10]
- El 28 de diciembre de 2026, Phoronix probó Aurora Silicon en un Mac mini M6 de 12 núcleos con 16GB de RAM frente a macOS 27.3.1 y calificó su rendimiento en Linux como muy competitivo. [8]
- Un desarrollador del proyecto midió una duración de batería en reposo hasta 2.8 veces mayor en un MacBook Pro M4 Max de 16 pulgadas con el brillo atenuado. [6]
- El controlador Glass de Aurora Silicon para iniciar Windows directamente en equipos Mac con Apple Silicon sigue en desarrollo, y las reglas del proyecto prohíben enviar errores o código a Asahi Linux debido a sus diferentes políticas sobre IA. [5][9][10]

## Cronología

- 2026-12-13: El proyecto independiente Gravity Linux anuncia compatibilidad con equipos Mac con M4 y el MacBook Neo. [11]
- 2026-12-22: Aurora Silicon lanza su beta pública para equipos Mac con M1 a M6 y el MacBook Neo. [1][2][7]
- 2026-12-28: Phoronix publica un análisis independiente en un Mac mini con M6 que compara Aurora Silicon con macOS 27.3.1. [8]

## Fuentes

1. The Aurora Beta is here. Aurora Silicon. publicado 2026-12-22. https://aurorasilicon.org/blog/aurora-beta/ (consultado 2026-12-29; tier 3: official site)
2. Hello World, Hello Neo ft. Linux. Aurora Silicon. publicado 2026-12-22. https://aurorasilicon.org/blog/hello-neo/ (consultado 2026-12-29; tier 3: official site)
3. aurora-silicon/hardware-validation. Aurora Silicon. https://github.com/aurora-silicon/hardware-validation (consultado 2026-12-29; tier 3: official site)
4. aurora-silicon/aurora-installer. Aurora Silicon. https://github.com/aurora-silicon/aurora-installer (consultado 2026-12-29; tier 3: official site)
5. aurora-silicon/Glass. Aurora Silicon. https://github.com/aurora-silicon/Glass (consultado 2026-12-29; tier 3: official site)
6. M4 Max on Linux: up to 2.8x the battery life. Aurora Silicon contributor (aurora-feed). publicado 2026-12. https://axxzywastaken.github.io/aurora-feed/ (consultado 2026-12-29; tier 3: official site)
7. Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs. Phoronix. publicado 2026-12-22. https://www.phoronix.com/news/Aurora-Silicon-Beta (consultado 2026-12-29; tier 2: academic or news)
8. Linux Performance Very Competitive To macOS On Apple M6 With Aurora Silicon. Phoronix. publicado 2026-12-28. https://www.phoronix.com/review/apple-m6-macos-linux (consultado 2026-12-29; tier 2: academic or news)
9. New open-source beta brings Linux to M6 Macs and the MacBook Neo, with Steam gaming in tow. Notebookcheck. publicado 2026-12-23. https://www.notebookcheck.net/New-open-source-beta-brings-Linux-to-M6-Macs-and-the-MacBook-Neo-with-Steam-gaming-in-tow.1486892.0.html (consultado 2026-12-29; tier 2: academic or news)
10. Aurora Silicon Beta Puts Linux on Apple's M1 to M6 Macs and the MacBook Neo. gHacks. publicado 2026-12-24. https://www.ghacks.net/2026/12/24/aurora-silicon-linux-apple-silicon-macs-beta/ (consultado 2026-12-29; tier 2: academic or news)
11. Gravity Linux Ready With Its Apple M4 Mac Support & MacBook Neo. Phoronix. publicado 2026-12-13. https://www.phoronix.com/news/Gravity-Linux-Apple-M4 (consultado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Aurora Silicon." Versión e1be13bc, 2026-12-29. https://mimirwiki.com/es/wiki/aurora-silicon
---

Canonical page: [https://mimirwiki.com/es/wiki/aurora-silicon](https://mimirwiki.com/es/wiki/aurora-silicon)
