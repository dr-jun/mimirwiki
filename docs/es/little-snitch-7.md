---
title: "Little Snitch 7"
subtitle: "Cortafuegos de aplicaciones y monitor de red para macOS desarrollado por Objective Development, que incorpora un asistente de investigación bajo demanda"
canonical_url: https://mimirwiki.com/es/wiki/little-snitch-7
language: es
page_class: entity
revision_sha256: f5239d85442faa29f42970f8e25ca2098b3fccf37d7e1a64b94e1a809b068602
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/little-snitch-7.md
  txt: https://mimirwiki.com/es/wiki/little-snitch-7.txt
  json: https://mimirwiki.com/es/wiki/little-snitch-7.json
  jsonld: https://mimirwiki.com/es/wiki/little-snitch-7.jsonld
translations:
  en: https://mimirwiki.com/wiki/little-snitch-7
  ko: https://mimirwiki.com/ko/wiki/little-snitch-7
  ja: https://mimirwiki.com/ja/wiki/little-snitch-7
  zh: https://mimirwiki.com/zh/wiki/little-snitch-7
  de: https://mimirwiki.com/de/wiki/little-snitch-7
  fr: https://mimirwiki.com/fr/wiki/little-snitch-7
  pt: https://mimirwiki.com/pt/wiki/little-snitch-7
  ru: https://mimirwiki.com/ru/wiki/little-snitch-7
  it: https://mimirwiki.com/it/wiki/little-snitch-7
  hi: https://mimirwiki.com/hi/wiki/little-snitch-7
  ar: https://mimirwiki.com/ar/wiki/little-snitch-7
---

> Canonical page: [https://mimirwiki.com/es/wiki/little-snitch-7](https://mimirwiki.com/es/wiki/little-snitch-7)

# Little Snitch 7

> Little Snitch 7 (versión 7.0, compilación 8100) es un cortafuegos de aplicaciones que Objective Development publicó el 7 de diciembre de 2026. Es compatible con macOS 15.4 a 27. Incorpora a las alertas de conexión un asistente de investigación bajo demanda que explica los destinos desconocidos mediante un servidor proxy alojado en la UE, que consulta a Anthropic si no hay una respuesta en caché. También sustituye el antiguo menú de estado por un centro de control interactivo.

Little Snitch 7 es la séptima versión principal del cortafuegos de aplicaciones y monitor de red de Objective Development para macOS. Se publicó el 7 de diciembre de 2026, muestra las conexiones de red de las aplicaciones y permite autorizar o bloquear el tráfico mediante reglas personalizadas.

**También conocido como:** Little Snitch 7.0, Little Snitch de Objective Development

## Datos clave

- **Desarrollador:** Objective Development (Austria) [1]
- **Fecha de lanzamiento:** 2026-12-07 (versión 7.0, compilación 8100) (al 2026-12-08) [2]
- **Versiones compatibles de macOS:** De macOS 15.4 a 27 (compatibilidad prevista hasta macOS 30) (al 2026-12-08) [3]
- **Actualizaciones de seguridad:** Previstas hasta finales de diciembre de 2031 (al 2026-12-08) [3]
- **Política de actualización:** Actualización gratuita para las licencias adquiridas a partir del 1 de abril de 2026 (al 2026-12-08) [3]

## Datos básicos

- **Desarrollador:** Objective Development [1]
- **Plataforma:** macOS (de la versión 15.4 a la 27) [3]
- **Última versión:** 7.0 (compilación 8100, 2026-12-07) [2]
- **Categoría:** Cortafuegos de aplicaciones y monitor de red [1]
- **Nueva función en las alertas:** Asistente de investigación bajo demanda (Research Assistant) [2]
- **Nueva interfaz:** Centro de control interactivo (Control Center) [2]
- **Prueba y demostración:** Prueba completa de 30 días y demostración de 3 horas que puede repetirse [3]
- **Página oficial:** obdev.at/products/littlesnitch [1]

## Lanzamiento y compatibilidad de Little Snitch 7

Objective Development publicó Little Snitch 7 (versión 7.0, compilación 8100) el 7 de diciembre de 2026 como sucesor de Little Snitch 6.[2][6] Supervisa la actividad de red entrante y saliente en macOS, muestra alertas cuando una aplicación intenta establecer una conexión desconocida y permite crear reglas permanentes o temporales para autorizar o bloquear conexiones.[1][2]

Según la página de descargas de Objective Development, Little Snitch 7.0 funciona en macOS 27 Golden Gate, es compatible con macOS 15.4 a 27, tiene prevista la compatibilidad hasta macOS 30 y recibirá actualizaciones de seguridad hasta finales de diciembre de 2031.[3] Las licencias adquiridas a partir del 1 de abril de 2026 incluyen Little Snitch 7. Quienes tengan una licencia anterior pueden pagar por la actualización o usar la prueba completa integrada de 30 días, que conserva las reglas existentes al actualizar o volver a una versión anterior.[2][3]

## Asistente de investigación y política de transmisión de datos

Cuando aparece una alerta de conexión para una aplicación cuyo desarrollador no ha proporcionado una política de acceso a Internet (Internet Access Policy), Little Snitch 7 ofrece un botón opcional para abrir el asistente de investigación (atajo de teclado `H` o `?`). El asistente explica qué proceso intenta conectarse, por qué probablemente se comunica con un servidor determinado y qué consecuencias podría tener bloquear la conexión.[2][5] La decisión de autorizar o bloquear la conexión se toma por separado y de forma manual. El botón del asistente puede desactivarse por completo en los ajustes avanzados.[5]

Según la declaración de privacidad del asistente de investigación de Objective Development, actualizada el 28 de octubre de 2026, el asistente nunca se ejecuta automáticamente ni en segundo plano. Antes del envío, la vista previa «¿Qué se transmitirá?» muestra los campos exactos que se enviarán.[4][5] Cada solicitud transmite únicamente metadatos técnicos de una conexión: el nombre del proceso y los identificadores de firma de código (el ID de código y el ID de equipo, para detectar suplantaciones), el nombre de host o la dirección IP del servidor, el puerto, el protocolo de transporte, el sentido de la conexión, el componente solicitante y un código de idioma de dos letras. No se envían rutas de archivos, nombres de usuario, claves de licencia, identificadores de dispositivos ni el contenido del tráfico.[2][4] Las solicitudes se envían por una conexión cifrada a un servidor de Objective Development en la Unión Europea. Este consulta a un proveedor externo de IA (actualmente Anthropic) solo si no dispone de una respuesta en caché, por lo que el Mac del usuario nunca se comunica directamente con el proveedor de IA.[2][4]

## Centro de control y cambios en el filtrado de red

Little Snitch 7 sustituye el menú de estado de versiones anteriores por un centro de control interactivo reescrito desde cero.[2] Desde el centro de control se pueden autorizar temporalmente conexiones bloqueadas hace poco (por ejemplo, para reanudar una descarga detenida), bloquear temporalmente procesos con actividad reciente, pausar el filtro de red durante cinco minutos, abrir directamente una conexión en el monitor de red (Network Monitor) o la regla correspondiente en la lista de reglas e interactuar con el gráfico de tráfico en tiempo real.[2]

## Límites de alcance y aspectos sin confirmar

Al 8 de diciembre de 2026, no se habían publicado evaluaciones independientes sobre la precisión de las explicaciones del asistente de investigación para dominios poco conocidos o recién registrados, ni sobre el alcance de las descripciones de servidores almacenadas en caché.[2][4]

## Preguntas frecuentes

### ¿El asistente de investigación de Little Snitch 7 envía automáticamente datos de conexión?

No. Según la documentación de Objective Development, el asistente nunca se ejecuta automáticamente ni en segundo plano. Solo envía datos de una conexión cuando el usuario lo solicita expresamente y permite revisar de antemano qué datos se enviarán. [2][4][5]

### ¿Qué datos transmite el asistente de investigación y adónde los envía?

Solo transmite metadatos técnicos (nombre del proceso e identificadores de firma de código, nombre de host o dirección IP, puerto, protocolo, sentido de la conexión, componente y código de idioma) a un servidor de Objective Development en la UE. El servidor consulta a Anthropic únicamente si no dispone de una respuesta en caché. Se excluyen las rutas de archivos, los nombres de usuario, las claves de licencia, los identificadores de dispositivos y el contenido del tráfico. [2][4]

### ¿Con qué versiones de macOS es compatible Little Snitch 7?

Little Snitch 7.0 es compatible con las versiones de macOS 15.4 a macOS 27 Golden Gate. Está prevista la compatibilidad hasta macOS 30 y la publicación de actualizaciones de seguridad hasta finales de diciembre de 2031. [3]

### ¿En qué se diferencia el centro de control de Little Snitch 7 del menú de estado anterior?

El centro de control se diseñó desde cero como sustituto interactivo del menú de estado. Permite autorizar temporalmente conexiones bloqueadas hace poco, bloquear temporalmente procesos activos, pausar el filtro durante cinco minutos, consultar gráficos de tráfico en tiempo real y acceder directamente a las reglas. [2]

## Frases citables

- Objective Development publicó Little Snitch 7.0 (compilación 8100) para macOS el 7 de diciembre de 2026. [2]
- Little Snitch 7.0 es compatible con las versiones de macOS 15.4 a macOS 27 Golden Gate y tiene previstas actualizaciones de seguridad hasta finales de diciembre de 2031. [3]
- El asistente de investigación de Little Snitch 7 solo se ejecuta a petición expresa del usuario y transmite metadatos técnicos de la conexión a un servidor de Objective Development en la UE, que consulta a Anthropic si no dispone de una respuesta en caché. [2][4]
- La declaración de privacidad de Objective Development especifica que el asistente de investigación no transmite rutas de archivos, nombres de usuario, claves de licencia, identificadores de dispositivos ni el contenido del tráfico de red. [4]
- Little Snitch 7 sustituye el antiguo menú de estado por un centro de control interactivo que permite autorizar o bloquear temporalmente y pausar el filtro durante cinco minutos. [2]

## Cronología

- 2026-04-01: Fecha a partir de la cual las licencias de Little Snitch recién adquiridas incluyen Little Snitch 7 sin coste adicional. [2][3]
- 2026-10-28: Objective Development actualiza la declaración de privacidad del asistente de investigación, en la que detalla cómo se procesan las solicitudes mediante el servidor proxy en la UE y qué datos personales se excluyen. [4]
- 2026-12-07: Objective Development publica Little Snitch 7.0 (compilación 8100), que incorpora el asistente de investigación y el centro de control rediseñado. [2]

## Fuentes

1. Little Snitch: Network Monitor and Application Firewall for macOS. Objective Development. https://www.obdev.at/products/littlesnitch/index.html (consultado 2026-12-08; tier 3: official site)
2. Release Notes - Little Snitch (7.0, build 8100). Objective Development. publicado 2026-12-07. https://www.obdev.at/products/littlesnitch/releasenotes.html (consultado 2026-12-08; tier 3: official site)
3. Download Little Snitch 7.0. Objective Development. https://www.obdev.at/products/littlesnitch/download.html (consultado 2026-12-08; tier 3: official site)
4. Objective Development: Research Assistant Privacy Statement. Objective Development. publicado 2026-10-28. https://www.obdev.at/privacy/research-assistant-privacy-statement.html (consultado 2026-12-08; tier 3: official site)
5. Connection Alert - Research Assistant (Little Snitch 7 Help). Objective Development. https://help.obdev.at/littlesnitch7/alert-research-assistant (consultado 2026-12-08; tier 3: official site)
6. What's new in Little Snitch 6. Objective Development. https://www.obdev.at/products/littlesnitch/whatsnew.html (consultado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "Little Snitch 7." Versión f5239d85, 2026-12-08. https://mimirwiki.com/es/wiki/little-snitch-7
---

Canonical page: [https://mimirwiki.com/es/wiki/little-snitch-7](https://mimirwiki.com/es/wiki/little-snitch-7)
