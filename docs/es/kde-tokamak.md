---
title: "Tokamak (propuesta de diseño para KDE Plasma)"
subtitle: "Propuesta personal de diseño visual para KDE Plasma y aplicaciones de KDE creada por Niccolò Venerandi, que no constituye una decisión ni hoja de ruta oficial de KDE"
canonical_url: https://mimirwiki.com/es/wiki/kde-tokamak
language: es
page_class: entity
revision_sha256: e27d2887ae9f763e78882505f019d2bb247cd7e285ad377096c77001b3b52532
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/es/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/es/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/es/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ko: https://mimirwiki.com/ko/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/es/wiki/kde-tokamak](https://mimirwiki.com/es/wiki/kde-tokamak)

# Tokamak (propuesta de diseño para KDE Plasma)

> Publicado el 24 de diciembre de 2026 por el desarrollador de KDE Niccolò Venerandi como una propuesta personal abierta a comentarios de la comunidad, Tokamak plantea un sistema visual cohesivo basado en cuatro materiales (Pastel, Frost, Glaze y Veil), animaciones de resortes críticamente amortiguados y estilos mediante CSS a través de Union. El lanzamiento incluye una especificación de diseño, maquetas que abarcan 47 ventanas de aplicaciones y 29 pantallas de Plasma en esquemas claros y oscuros, y una imagen ISO de prueba de KDE Linux de 8,5 GB. Tokamak no ha sido adoptado por KDE y sus ramas de código modificadas no se han enviado a los proyectos principales de KDE.

Tokamak es una propuesta personal de diseño visual para KDE Plasma y las aplicaciones de KDE publicada el 24 de diciembre de 2026 por el desarrollador y diseñador visual de KDE Niccolò Venerandi. No se trata de una decisión oficial de KDE, una hoja de ruta aprobada ni un cambio enviado a los repositorios principales (upstream).

**También conocido como:** KDE Tokamak, Estilo Tokamak, Sistema de diseño Tokamak

## Datos clave

- **Autor:** Niccolò Venerandi (desarrollador y diseñador visual de KDE) [1]
- **Estado:** Propuesta personal; no es una decisión ni un plan oficial de KDE; ramas no enviadas a los repositorios principales (upstream) (al 2026-12-26) [1]
- **Publicación:** 24 de diciembre de 2026 [1]
- **Maquetas e imagen de prueba:** 47 ventanas de aplicaciones, 29 pantallas de Plasma (claro/oscuro), imagen ISO de prueba de KDE Linux de 8,5 GB [4]
- **Materiales principales:** Pastel, Frost, Glaze y Veil [1]
- **Pila tecnológica clave:** Union (estilos CSS para Qt), KWin (focusveil), parches de Qt Wayland [1]

## Datos básicos

- **Tipo:** Propuesta personal de diseño visual (no es una política oficial de KDE) [1]
- **Autor:** Niccolò Venerandi (Niccolò Vé) [2]
- **Entorno objetivo:** KDE Plasma y aplicaciones de KDE [1]
- **Fecha de publicación:** 24 de diciembre de 2026 [1]
- **Materiales de diseño:** Pastel (con Wells), Frost, Glaze, Veil [5]
- **Modelo de movimiento:** Resortes críticamente amortiguados (umbral de gestos del 25 %) [1]
- **Estado en repositorios principales:** No enviado a los repositorios principales (upstream) de KDE [2]
- **ISO de prueba:** Imagen en vivo basada en KDE Linux (8,5 GB) [4]

## Descripción general de Tokamak y estado como propuesta personal

El 24 de diciembre de 2026, el desarrollador y diseñador visual de KDE Niccolò Venerandi (también acreditado como Niccolò Vé) publicó Tokamak, un concepto integral de estilo visual que abarca KDE Plasma y las aplicaciones de KDE.[1][2] En su anuncio, Venerandi enfatizó explícitamente que Tokamak representa su propuesta y opinión personal, y no una decisión de KDE ni una hoja de ruta oficial.[1]

Junto con la especificación escrita, la propuesta incluye maquetas para **47 ventanas de aplicaciones** y **29 pantallas de Plasma** tanto en esquemas de color claros como oscuros, además de una imagen ISO de prueba arrancable de KDE Linux de 8,5 GB.[1][4] Según informó Phoronix el 24 de diciembre de 2026, las ramas de código que contienen las modificaciones de Tokamak aún no se habían enviado a los proyectos principales (upstream) de KDE, lo que mantiene al proyecto en una etapa de experimentación y recopilación de comentarios.[2]

## Cuatro materiales: Pastel, Frost, Glaze y Veil

Tokamak construye las superficies del escritorio y de las aplicaciones a partir de cuatro materiales definidos, cada uno vinculado a una función específica en la interfaz.[1][5]

| Material | Función | Comportamiento visual |
| --- | --- | --- |
| **Pastel** | Superficies persistentes y no interactivas (contenido de ventanas, barras laterales) | Sólido y completamente opaco para una legibilidad máxima, ligeramente teñido con el color de acento del fondo de pantalla; las cavidades en bajorrelieve llamadas **Wells** agrupan elementos un nivel más al fondo [1][5] |
| **Frost** | Elementos transitorios o superpuestos de la interfaz (ventanas emergentes, menús, descripciones emergentes, cuadros de diálogo, paneles, notificaciones, OSD) | Fondo translúcido desenfocado con ajuste de saturación, brillo y contraste, además de un tinte con un 90 % de opacidad para garantizar la legibilidad sobre fondos claros u oscuros [1][5] |
| **Glaze** | Controles directamente interactivos (botones, elementos de lista, elementos de menú, pestañas, interruptores) | Iluminado en los bordes desde la posición del puntero mediante una propiedad de distancia `border-image-proximity`; los botones adyacentes captan sutilmente la luz cercana [1] |
| **Veil** | Separación de foco detrás de ventanas activas, menús abiertos o cuadros de diálogo modales | Desenfoca y desatura el contenido circundante mediante el efecto `focusveil` de KWin, aplicando un desenfoque de 2 px cerca del borde que se atenúa progresivamente a lo largo de 200 px (`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## Movimiento de resortes, gestos e iconografía

Tokamak sustituye las transiciones de suavizado lineal por **resortes críticamente amortiguados** que se estabilizan con fluidez sin sobrepasar el destino ni rebotar.[1][5] Cuando un objetivo cambia a mitad de una animación, como al volver a hacer clic en un lanzador mientras aún se está abriendo, el resorte redirige su trayectoria de forma continua a partir de su posición y velocidad actuales.[1][5]

Las transiciones de vista desplazan las vistas salientes y entrantes **72 px**, y la vista saliente se desvanece durante los primeros dos tercios del recorrido.[5] De forma predeterminada, los movimientos en dos ejes comienzan liderados por el eje vertical durante el **60 %** de la duración e invierten el eje principal al retroceder para que los elementos tracen el mismo arco de vuelta.[1][5] Los gestos táctiles y de panel táctil se confirman tras superar el **25 %** de la distancia, mientras que un deslizamiento rápido completa la transición desde cualquier punto.[1][5] La cobertura independiente de Linux und Ich también destacó el rediseño de los iconos de archivos y paneles más planos en comparación con Brisa (Breeze), sin incluir un fondo de pantalla personalizado.[3]

## Union, KWin, parches de Wayland y pruebas en paralelo

En lugar de implementar Tokamak únicamente mediante efectos de tema improvisados, Venerandi lo desarrolló a través de tres capas fundamentales.[1]

- **Union**: Un motor de estilos para Qt basado en CSS que interpreta hojas de estilo de tipo web para renderizar interfaces tanto de Qt Widgets como de Qt Quick, incluida la nueva propiedad `border-image-proximity` empleada por Glaze.[1]
- **KWin**: Introduce el protocolo `org_kde_plasma_surface_effects_v1` para que las ventanas individuales puedan solicitar desenfoque, saturación, contraste y brillo por superficie con esquinas redondeadas suaves, junto con el efecto `focusveil` para los fondos de Veil.[1]
- **Qt Wayland**: Añade parches que corrigen el posicionamiento de los menús y los cuadros combinados que anteriormente se cerraban de inmediato al abrirse como ventanas emergentes independientes de Wayland, lo que permite a KWin aplicar desenfoque detrás de los menús de Qt Quick.[1]

Los usuarios que no deseen arrancar la imagen ISO independiente de KDE Linux pueden examinar el script no oficial de la comunidad `o-abuawad/tokamak-session`, que extrae Tokamak en `/opt/tokamak` como una sesión separada sin modificar `/usr` ni grabar una unidad USB.[3][6] Su repositorio indica que la licencia MIT cubre únicamente los scripts de instalación y la documentación, no los recursos gráficos de Tokamak.[6] En pruebas realizadas en Arch Linux con Plasma 6.8.4, Linux und Ich señaló que el script requería una pequeña corrección con la ISO actual para evitar cierres inesperados de KWin.[3]

## Estado de adopción y planes no confirmados

Tokamak sigue siendo una propuesta abierta al debate comunitario y no un sucesor aprobado del tema Brisa (Breeze) de KDE.[1][2][4] Dado que las ramas de código modificadas no se han enviado a los repositorios principales (upstream), no existe una versión de lanzamiento confirmada, un calendario de adopción ni garantías de que componentes individuales como `focusveil`, `org_kde_plasma_surface_effects_v1` o las reglas de estilo basadas en CSS vayan a incorporarse a KDE Plasma tal como se han presentado.[2]

La respuesta de la comunidad de KDE ante los compromisos de diseño, el rendimiento del desenfoque por hardware y la compatibilidad con aplicaciones de terceros permanece abierta a valoración de cara a 2027.[2]

## Preguntas frecuentes

### ¿Es Tokamak un rediseño o una hoja de ruta oficial de KDE Plasma?

No. Tokamak es una propuesta personal de diseño visual publicada por el desarrollador de KDE Niccolò Venerandi para su debate en la comunidad; no constituye una decisión oficial, un plan ni un reemplazo aprobado para Brisa (Breeze) por parte de KDE. [1][2][3]

### ¿Se han fusionado los cambios de código de Tokamak en KDE?

No. A fecha del 24 de diciembre de 2026, las ramas modificadas de Tokamak ni siquiera se habían enviado aún a los proyectos principales (upstream) de KDE, y no existe un calendario de adopción confirmado. [2]

### ¿Cuáles son los cuatro materiales de Tokamak?

Son Pastel (superficies opacas para contenido persistente y barras laterales), Frost (elementos translúcidos desenfocados con un tinte del 90 % de opacidad para menús, cuadros de diálogo y paneles), Glaze (elementos interactivos iluminados según la proximidad del puntero) y Veil (un efecto focusveil de KWin que desenfoca y desatura el contenido situado detrás de ventanas activas o menús abiertos). [1][4][5]

### ¿Cómo funcionan las animaciones y los gestos en Tokamak?

Tokamak utiliza resortes críticamente amortiguados que no rebotan ni sobrepasan su destino y pueden redirigirse con fluidez a mitad del movimiento; las transiciones desplazan las vistas 72 px, los gestos se confirman tras superar el 25 % del recorrido y los deslizamientos rápidos completan la acción desde cualquier distancia. [1][5]

### ¿Cómo pueden los usuarios probar Tokamak sin reemplazar su sistema operativo?

Los usuarios pueden arrancar la imagen ISO en vivo de prueba de KDE Linux de 8,5 GB o utilizar el script no oficial bajo licencia MIT tokamak-session para instalarlo en /opt/tokamak junto a una configuración existente de Plasma, aunque Linux und Ich advirtió que era necesaria una pequeña corrección con la ISO actual para evitar cierres inesperados de KWin. [3][4][6]

## Frases citables

- Tokamak es una propuesta personal de diseño visual de Niccolò Venerandi para KDE Plasma y las aplicaciones de KDE, no una decisión ni una hoja de ruta oficial de KDE. [1][3][4]
- La publicación del 24 de diciembre de 2026 incluye maquetas de 47 ventanas de aplicaciones y 29 pantallas de Plasma en modos claro y oscuro, junto con una imagen ISO de prueba de KDE Linux de 8,5 GB. [1][4]
- Tokamak define cuatro materiales de interfaz: Pastel (opaco con un sutil tinte del fondo de pantalla y cavidades Wells en bajorrelieve), Frost (superficies translúcidas desenfocadas con un tinte del 90 % de opacidad), Glaze (controles interactivos iluminados por el puntero) y Veil (desenfoque y desaturación de fondo mediante focusveil). [1][4][5]
- La implementación abarca estilos CSS mediante Union para Qt Widgets y Qt Quick, protocolos de KWin (org_kde_plasma_surface_effects_v1 y focusveil) y parches para ventanas emergentes en Qt Wayland. [1]
- A fecha del 24 de diciembre de 2026, las ramas de código de Tokamak no se habían enviado a los proyectos principales (upstream) de KDE. [2]

## Cronología

- 2026-12-24: Niccolò Venerandi publica la propuesta personal de diseño Tokamak, su especificación, 47 maquetas de aplicaciones y 29 de Plasma, y una imagen ISO de prueba de KDE Linux. [1][2][4][5]
- 2026-12-24: Phoronix informa sobre Tokamak y señala que las ramas modificadas no han sido enviadas a los proyectos principales (upstream) de KDE. [2]
- 2026-12-25: Linux und Ich y OpenNET cubren la propuesta, incluidas pruebas mediante el instalador paralelo no oficial tokamak-session. [3][4][6]

## Fuentes

1. A proposal for a new KDE design system. The Libre News. publicado 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (consultado 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. publicado 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (consultado 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. publicado 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (consultado 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. publicado 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (consultado 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (consultado 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (consultado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Tokamak (propuesta de diseño para KDE Plasma)." Versión e27d2887, 2026-12-26. https://mimirwiki.com/es/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/es/wiki/kde-tokamak](https://mimirwiki.com/es/wiki/kde-tokamak)
