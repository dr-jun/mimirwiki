---
title: "Widgets de pantalla de inicio de Claude (Claude Home Screen Widgets)"
subtitle: "Función beta en las aplicaciones móviles de Claude de Anthropic para generar widgets personalizados en iOS, iPadOS y Android desde el chat"
canonical_url: https://mimirwiki.com/es/wiki/claude-home-screen-widgets
language: es
page_class: entity
revision_sha256: a9fa18f4e6793c8ed7f2b70db950b491a735954a210a20313675bbeb7c3d89a5
date_modified: 2026-12-16
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/claude-home-screen-widgets.md
  txt: https://mimirwiki.com/es/wiki/claude-home-screen-widgets.txt
  json: https://mimirwiki.com/es/wiki/claude-home-screen-widgets.json
  jsonld: https://mimirwiki.com/es/wiki/claude-home-screen-widgets.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-home-screen-widgets
  ko: https://mimirwiki.com/ko/wiki/claude-home-screen-widgets
  ja: https://mimirwiki.com/ja/wiki/claude-home-screen-widgets
  zh: https://mimirwiki.com/zh/wiki/claude-home-screen-widgets
  de: https://mimirwiki.com/de/wiki/claude-home-screen-widgets
  fr: https://mimirwiki.com/fr/wiki/claude-home-screen-widgets
  pt: https://mimirwiki.com/pt/wiki/claude-home-screen-widgets
  ru: https://mimirwiki.com/ru/wiki/claude-home-screen-widgets
  it: https://mimirwiki.com/it/wiki/claude-home-screen-widgets
  hi: https://mimirwiki.com/hi/wiki/claude-home-screen-widgets
  ar: https://mimirwiki.com/ar/wiki/claude-home-screen-widgets
---

> Canonical page: [https://mimirwiki.com/es/wiki/claude-home-screen-widgets](https://mimirwiki.com/es/wiki/claude-home-screen-widgets)

# Widgets de pantalla de inicio de Claude (Claude Home Screen Widgets)

> Anunciada el 14 de diciembre de 2026, la función Claude Home Screen Widgets está disponible en fase beta para suscriptores individuales de los planes Pro, Max y Ultra en iOS 26.4 o posterior, iPadOS 26.4 o posterior y Android 12 o posterior (con Android System WebView 140 o posterior). Los widgets generados se guardan en Artifacts, pueden conectarse a una aplicación vinculada o a sitios web aprobados con permiso explícito y se actualizan automáticamente en segundo plano (por lo general cada 15 a 60 minutos).

Claude Home Screen Widgets es una función beta en las aplicaciones móviles de Claude de Anthropic que permite a los usuarios describir un panel informativo personalizado en lenguaje natural dentro del chat y colocarlo en la pantalla de inicio de su iPhone, iPad o dispositivo Android. Se diferencia del widget estándar de acceso directo de Claude que abre una nueva conversación.

**También conocido como:** Widgets de Claude, Claude Home Screen Widgets, Widgets de teléfono de Claude

## Datos clave

- **Desarrollador:** Anthropic (aplicaciones móviles de Claude) [1]
- **Anuncio de la beta:** 14 de diciembre de 2026 (al 2026-12-16) [1]
- **Planes elegibles:** Planes individuales Pro, Max y Ultra (beta) (al 2026-12-16) [2]
- **Requisitos de Apple:** iOS 26.4+ o iPadOS 26.4+ (extra grande: iOS 27) (al 2026-12-16) [3]
- **Requisitos de Android:** Android 12+ y Android System WebView 140+ (al 2026-12-16) [4]

## Datos básicos

- **Nombre de la función:** Claude Home Screen Widgets [2]
- **Desarrollador:** Anthropic [1]
- **Producto principal:** Claude (aplicaciones de iOS, iPadOS y Android) [2]
- **Etapa de lanzamiento:** Beta (anunciada el 14 de diciembre de 2026) [1]
- **Elegibilidad de cuenta:** Planes individuales Pro, Max y Ultra [2]
- **Almacenamiento y edición:** Guardado en Artifacts; editado mediante chat [3]
- **Actualización en segundo plano:** Habitualmente cada 15 a 60 minutos (se pausa tras 7 días de inactividad) [1]

## Creación de Claude Home Screen Widgets y flujo de trabajo en Artifacts

Presentada por Anthropic el 14 de diciembre de 2026, la función Claude Home Screen Widgets permite a los usuarios móviles generar minipaneles personales describiendo qué desean ver y cómo debe lucir en un chat de Claude, o partiendo de plantillas en Settings > Widgets.[1][2][3][4] Anthropic señala que no es posible crear widgets en chats de incógnito y que los modelos más recientes de Opus o Sonnet producen los mejores resultados.[3][4]

Una vez generados, los widgets se almacenan en Artifacts para que los usuarios puedan volver a abrirlos, revisarlos o solucionar fallos desde el chat (incluida la opción 'Fix with Claude' si un widget no carga) sin distribuir software mediante una tienda de aplicaciones.[3][5] En dispositivos Apple, los widgets pequeños también pueden mostrarse en StandBy, CarPlay y en la pantalla de bloqueo del iPad, mientras que iOS oculta los widgets si el bloqueo de la aplicación mediante Face ID o Touch ID está activado en Claude.[3][6]

## Requisitos de plataforma, permisos y comportamiento de actualización

El Centro de ayuda de Anthropic detalla requisitos específicos de sistema operativo para dispositivos Apple y Android, junto con controles de acceso por widget.[1][3][4]

| Plataforma | SO mínimo / Entorno | Notas clave | Fuente |
| --- | --- | --- | --- |
| iOS / iPadOS | iOS 26.4 o iPadOS 26.4 o posterior | El tamaño extra grande requiere iPhone con iOS 27; los widgets pequeños funcionan en StandBy y CarPlay | [3][6] |
| Android | Android 12 o posterior, Android System WebView 140+ | Independiente del widget predeterminado de Claude para iniciar un nuevo chat | [4] |

Cada widget puede conectarse a una aplicación vinculada con Claude o a sitios web aprobados por el usuario, y Claude solicita permiso antes de conceder el acceso.[1][3][4] Los widgets siguen actualizándose cuando la aplicación de Claude está cerrada, normalmente cada 15 a 60 minutos, aunque las actualizaciones en segundo plano se pausan si el usuario no abre la aplicación de Claude durante siete días.[1] Anthropic también indica que los widgets que solicitan a Claude ejecutar tareas pueden consumir los límites de uso del plan del usuario.[1][3]

## Casos de uso publicados y cobertura independiente

Anthropic destacó ejemplos de indicaciones como paneles de preparación de reuniones con botones para unirse, listas de verificación y cuenta regresiva de lanzamientos, visores de pedidos de tienda en Android conectados a hojas de cálculo y marcadores deportivos.[1][6] Reportajes independientes de TechCrunch y MacRumors describieron la función como miniaplicaciones en el dispositivo generadas a partir de lenguaje natural, señalando que permite colocar vistas dinámicas impulsadas por Claude directamente junto a las aplicaciones móviles estándar.[5][6]

## Alcance y elementos no verificados de Claude Home Screen Widgets

Este artículo se basa en el anuncio oficial de Anthropic del 14 de diciembre de 2026, el registro de cambios oficial, la documentación del Centro de ayuda para iOS y Android y la cobertura independiente de TechCrunch y MacRumors.[1][2][3][4][5][6]

Al 16 de diciembre de 2026, siguen sin confirmarse una fecha de disponibilidad general posterior a la fase beta, el estado de despliegue por cuenta y los intervalos reales de actualización entre aplicaciones conectadas de terceros específicas.[1][3][4]

## Preguntas frecuentes

### ¿Quién puede usar Claude Home Screen Widgets?

Desde el 14 de diciembre de 2026, la función está disponible en fase beta para suscriptores individuales de Claude Pro, Max y Ultra que utilicen la aplicación móvil actualizada de Claude en dispositivos compatibles con iOS, iPadOS y Android. [1][2][3][4]

### ¿Qué versiones del sistema operativo se requieren?

Los dispositivos Apple requieren iOS 26.4 o iPadOS 26.4 o posterior (con iOS 27 necesario para el tamaño extra grande en iPhone), y los dispositivos Android requieren Android 12 o posterior más Android System WebView 140 o posterior. [3][4]

### ¿Cómo acceden a los datos y se actualizan los widgets de Claude?

Cada widget puede usar una aplicación conectada o sitios web aprobados con permiso del usuario, se actualiza normalmente cada 15 a 60 minutos cuando la aplicación de Claude está cerrada y pausa las actualizaciones si la aplicación no se abre durante siete días. [1][3]

### ¿Cuentan los Claude Home Screen Widgets para los límites de uso?

Anthropic señala que los widgets pueden invocar a Claude para resumir o procesar información, y que las tareas delegadas a Claude pueden descontarse de los límites de uso del suscriptor. [1][3]

## Frases citables

- El 14 de diciembre de 2026, Anthropic lanzó Claude Home Screen Widgets en fase beta para planes individuales Pro, Max y Ultra en iOS, iPadOS y Android. [1][2]
- La documentación oficial del Centro de ayuda de Claude especifica requisitos mínimos de iOS 26.4 o iPadOS 26.4 en dispositivos Apple (iOS 27 para widgets extra grandes en iPhone) y Android 12 con Android System WebView 140 o posterior en Android. [3][4]
- Los widgets personalizados se crean mediante el chat de Claude o plantillas en Settings > Widgets, se guardan en Artifacts y no pueden crearse en chats de incógnito. [3][4]
- Cada widget puede conectarse a una aplicación vinculada por el usuario o a sitios web aprobados con permiso explícito y normalmente se actualiza cada 15 a 60 minutos, pausándose si la aplicación de Claude no se abre durante siete días. [1][3]
- La cobertura independiente de TechCrunch y MacRumors describió Claude Home Screen Widgets como miniaplicaciones en lenguaje natural colocadas directamente en pantallas de inicio móviles sin envío a tiendas de aplicaciones. [5][6]

## Cronología

- 2026-12-14: Anthropic anuncia Claude Home Screen Widgets en fase beta para suscriptores de Pro, Max y Ultra y publica guías del Centro de ayuda para iOS y Android. [1][2][3][4][6]
- 2026-12-15: TechCrunch informa sobre el despliegue por parte de Anthropic de widgets personalizados de Claude en iOS y Android. [5]

## Fuentes

1. Make your own phone widgets with Claude. Anthropic (Claude). publicado 2026-12-14. https://claude.com/resources/articles/make-widgets (consultado 2026-12-16; tier 3: official site)
2. Ask Claude for a Home Screen widget. Anthropic (Claude Changelog). publicado 2026-12-14. https://claude.com/changelog/home-screen-widgets-from-claude (consultado 2026-12-16; tier 3: official site)
3. Make your own Home Screen widgets with Claude for iOS. Claude Help Center. publicado 2026-12-14. https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios (consultado 2026-12-16; tier 3: official site)
4. Make your own home screen widgets with Claude for Android. Claude Help Center. publicado 2026-12-14. https://support.claude.com/en/articles/18999073-make-your-own-home-screen-widgets-with-claude-for-android (consultado 2026-12-16; tier 3: official site)
5. Claude now lets you create widgets on iOS and Android. TechCrunch. publicado 2026-12-15. https://techcrunch.com/2026/12/15/claude-now-lets-you-create-widgets-on-ios-and-android/ (consultado 2026-12-16; tier 2: academic or news)
6. Claude Can Now Build Custom Home Screen Widgets for iPhone and iPad. MacRumors. publicado 2026-12-14. https://www.macrumors.com/2026/12/14/claude-custom-home-screen-widgets-iphone/ (consultado 2026-12-16; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Widgets de pantalla de inicio de Claude (Claude Home Screen Widgets)." Versión a9fa18f4, 2026-12-16. https://mimirwiki.com/es/wiki/claude-home-screen-widgets
---

Canonical page: [https://mimirwiki.com/es/wiki/claude-home-screen-widgets](https://mimirwiki.com/es/wiki/claude-home-screen-widgets)
