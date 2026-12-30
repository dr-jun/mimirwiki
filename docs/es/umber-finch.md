---
title: "Umber Finch"
subtitle: "Comprobación del dispositivo que Anthropic retiró de Claude Desktop"
canonical_url: https://mimirwiki.com/es/wiki/umber-finch
language: es
page_class: entity
revision_sha256: e167ada8f67cc086cb41fb6ae7330ddbcbca4cc7f878ca98dd8c4dde83f5104f
date_modified: 2026-12-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/umber-finch.md
  txt: https://mimirwiki.com/es/wiki/umber-finch.txt
  json: https://mimirwiki.com/es/wiki/umber-finch.json
  jsonld: https://mimirwiki.com/es/wiki/umber-finch.jsonld
translations:
  en: https://mimirwiki.com/wiki/umber-finch
  ko: https://mimirwiki.com/ko/wiki/umber-finch
  ja: https://mimirwiki.com/ja/wiki/umber-finch
  zh: https://mimirwiki.com/zh/wiki/umber-finch
  de: https://mimirwiki.com/de/wiki/umber-finch
  fr: https://mimirwiki.com/fr/wiki/umber-finch
  pt: https://mimirwiki.com/pt/wiki/umber-finch
  ru: https://mimirwiki.com/ru/wiki/umber-finch
  it: https://mimirwiki.com/it/wiki/umber-finch
  hi: https://mimirwiki.com/hi/wiki/umber-finch
  ar: https://mimirwiki.com/ar/wiki/umber-finch
---

> Canonical page: [https://mimirwiki.com/es/wiki/umber-finch](https://mimirwiki.com/es/wiki/umber-finch)

# Umber Finch

> Umber Finch fue una comprobación de dispositivo no divulgada en Claude Desktop, la aplicación de Anthropic para ordenadores. Anthropic la probó del 15 al 27 de diciembre de 2026 en menos del 10 % de las cuentas Free, Pro, Max y Ultra que usaban la aplicación. Según Anthropic, no leyó conversaciones, documentos ni texto escrito. La versión 20.3155.2 del canal predeterminado Stable ya no incluye el código. Su fin era detectar cuentas creadas en masa o revendidas. Recopiló identificadores de dispositivo cifrados con hash, detalles de hardware y ajustes de seguridad, red y región, datos que Anthropic afirma estar eliminando. La empresa añade que sus aplicaciones para iOS y Android incluían código para una prueba similar que ya está desactivado.

Umber Finch fue una comprobación de dispositivo no divulgada integrada en Claude Desktop, la aplicación para ordenadores del asistente de IA Claude de Anthropic. Leía detalles técnicos del equipo para detectar cuentas creadas de forma masiva o revendidas. Anthropic la probó en algunas cuentas personales del 15 al 27 de diciembre de 2026. Desarrolladores externos la descubrieron a finales de diciembre y, posteriormente, Anthropic la desactivó y eliminó el código.

**También conocido como:** Comprobación de dispositivo de Claude Desktop, Prueba de prevención de fraude de Claude, umber-finch.bin

## Datos clave

- **Periodo de prueba:** Del 15 al 27 de diciembre de 2026 (Anthropic) (al 2026-12-29) [1]
- **Cuentas incluidas:** Menos del 10 % de las cuentas Free, Pro, Max y Ultra en Claude Desktop (Anthropic) (al 2026-12-29) [1]
- **Planes excluidos:** Team, Enterprise, API y Claude Code en la terminal (Anthropic) (al 2026-12-29) [1]
- **Primeras versiones sin el código:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (al 2026-12-29) [1]
- **Datos recopilados:** Identificadores de dispositivo cifrados con hash, hardware y ajustes de seguridad, red y región (Anthropic) (al 2026-12-29) [1]
- **Tratamiento de los datos:** Anthropic afirma que los datos recopilados se están eliminando, salvo cuando la ley exija conservarlos (al 2026-12-29) [1]

## Datos básicos

- **Nombre:** Umber Finch (umber-finch.bin) [2]
- **Desarrollador:** Anthropic [1]
- **Aplicación anfitriona:** Claude Desktop (código de prueba similar también desactivado en iOS y Android) [1]
- **Propósito declarado:** Detectar cuentas falsas creadas en masa y la reventa no autorizada (Anthropic) [1]
- **Periodo de prueba:** Del 15 al 27 de diciembre de 2026 [1]
- **Alcance:** Menos del 10 % de las cuentas Free, Pro, Max y Ultra en Claude Desktop [1]
- **Primeras versiones sin el código:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versiones afectadas:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Estado (30 dic 2026):** Desactivado para todos los usuarios; eliminado de las versiones de escritorio actualizadas (al 2026-12-30) [1]

## Qué era Umber Finch y cómo funcionaba

Umber Finch era un componente de la aplicación Claude Desktop que inspeccionaba el ordenador en el que se ejecutaba. Se distribuía dentro de la aplicación como un archivo cifrado llamado `umber-finch.bin`.[2] El archivo permanecía bloqueado hasta que el usuario iniciaba sesión y el servidor de Anthropic enviaba una clave y una lista de comprobaciones.[2] BleepingComputer lo describió como un componente no documentado que los servidores de Anthropic podían controlar de forma remota.[5]

Anthropic afirma haber detectado un aumento de cuentas falsas creadas de forma masiva y revendidas a usuarios vetados o a personas en regiones donde no presta servicio.[1] La prueba tenía como objetivo ayudar a identificar esas cuentas. Se ejecutó del 15 al 27 de diciembre de 2026 en menos del 10 % de las cuentas Free, Pro, Max y Ultra que utilizaban Claude Desktop.[1]

Según Anthropic, la prueba no se ejecutó en cuentas Team, Enterprise o de API, ni en Claude Code en la terminal.[1] No obstante, una cuenta personal utilizada en un ordenador de trabajo sí pudo quedar incluida.[1]

## Qué recopiló Umber Finch y qué podía leer su código

Anthropic sostiene que la prueba no leyó conversaciones, documentos ni nada de lo que escribieron los usuarios.[1] La columna central muestra lo que Anthropic afirma haber recopilado.[1] La columna de la derecha indica lo que el código podía solicitar cuando el proyecto externo LiteLoaderCC lo ejecutó en un ordenador con Windows.[2]

| Categoría | Recopilado en la prueba, según Anthropic | Lo que el código podía solicitar, según LiteLoaderCC |
| --- | --- | --- |
| Identificadores de dispositivo | ID de máquina, número de serie de hardware, clave pública de TPM (cifrados con hash antes del envío) | ID de máquina de Windows, ID de producto, clave pública de TPM |
| Hardware | Procesador, memoria, tarjeta gráfica, modelo de disco | Añade placa base, BIOS, monitor, dispositivos de audio |
| Ajustes de seguridad | Versión del sistema operativo, cifrado de disco, estado del antivirus | Añade Secure Boot y estado de activación |
| Red | Tipo de conexión, uso de VPN o proxy | Añade puertos abiertos, direcciones de red, modificaciones del archivo hosts |
| Región | Zona horaria, idioma, país | Zona horaria e idioma |
| Gestión de dispositivos | Acceso remoto, gestión por centro educativo o empresa | Acceso remoto, unión a dominio, permisos de administrador |
| Herramientas | Presencia de ciertas herramientas, como las que camuflan un dispositivo | Depuradores, máquinas virtuales, herramientas de inyección de código |
| Actividad del usuario | No figura en la lista | Nombre de usuario y número de eventos de teclado y ratón en cinco segundos (no qué teclas) |

En esa ejecución sin conexión, el código realizó 153 consultas al ordenador y generó un informe con 136 campos.[2] LiteLoaderCC señala que estas cifras muestran lo que el código podía solicitar, no lo que la aplicación envió desde los equipos de usuarios reales.[2] En el único inicio de sesión real que registró el proyecto, el servidor de Anthropic solicitó 26 comprobaciones.[2]

Anthropic reconoció que el código tenía un alcance mayor del necesario para la prueba y que podría haber accedido a datos que finalmente no recopiló.[1][6]

Por su parte, el investigador de seguridad Patrick Wardle analizó la versión para macOS y determinó que la carga útil para Mac recopilaba 37 datos.[9] Esos campos incluían la versión de macOS, el procesador, la memoria, el idioma del sistema, la zona horaria y el tiempo de actividad del sistema.[9]

## Versiones sin Umber Finch y eliminación de los datos

Anthropic afirma que desactivó la prueba para todos los usuarios y eliminó el código de las versiones más recientes de Claude Desktop.[1] La tabla muestra la primera versión sin el código en cada canal de distribución.[1] LiteLoaderCC revisó la versión `20.3155.2` para Mac y Windows el 28 de diciembre y no halló rastro del módulo.[2]

| Canal de distribución | Primera versión sin el código |
| --- | --- |
| Stable (predeterminado) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop se actualiza automáticamente, salvo en Linux y en equipos cuyas actualizaciones gestiona una organización.[1] Los usuarios también pueden buscar una nueva versión en `Help > Check for Updates` en Windows o en `Claude > Check for Updates` en Mac.[8]

Las aplicaciones para iOS y Android también contenían código para una prueba similar. Anthropic asegura que ese código está desactivado y se eliminará en próximas actualizaciones.[1] La empresa está borrando los datos recopilados durante la prueba, excepto aquellos que la ley exija conservar.[1]

## Cómo comprobar si Umber Finch se ejecutó en un ordenador

Claude Desktop guardaba pequeños registros en el ordenador en cada paso de la comprobación. La tabla los explica a partir del análisis del código de la aplicación realizado por un desarrollador.[3]

| Archivo o registro | Cuándo aparece | Significado |
| --- | --- | --- |
| `umber-finch.bin` | Parte de la aplicación instalada | El módulo estaba presente. No demuestra que la comprobación se ejecutara |
| `umber-finch.json` | Justo antes de la primera solicitud al servidor | La aplicación intentó iniciar la comprobación |
| `umber-finch-2.json` | En un Mac, después de que el servidor enviara la clave | La comprobación se activó |
| `umber-finch-3.json` | Después de que el servidor aceptara un informe | Se envió un informe |

El desarrollador, que utiliza el nombre LayoutXML, publicó un script gratuito en Python llamado `umber-finch-check` que busca estos registros y líneas en los archivos de registro (logs).[3] Los registros se encuentran en la carpeta de datos de Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` o `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

Las versiones afectadas son la 19.28495.x, de la 19.39161.0 a la 19.39161.7, la 19.56994.x, y de la 20.3155.0 a la 20.3155.1.[3] El desarrollador advierte que no encontrar rastros no demuestra que la comprobación nunca se ejecutara.[3] Anthropic afirma que tener un archivo con este nombre no significa que se recopilaran datos.[1]

## Cómo se descubrió Umber Finch y reacciones

Umber Finch salió a la luz el 27 de diciembre de 2026, después de que un desarrollador chino bajo el nombre de WildVariable publicara un análisis en X.[9][11] LiteLoaderCC, un proyecto no oficial que desarrolla una herramienta de complementos para Claude Desktop, publicó un extenso informe sobre Umber Finch a finales de diciembre de 2026.[2][4] El 27 de diciembre, el ingeniero de Anthropic Addy Osmani confirmó en X que se trataba de una prueba en algunas cuentas para detectar granjas de cuentas y revendedores.[11] Posteriormente, Osmani publicó una disculpa.[4][11] Escribió: "La gente tiene todo el derecho a estar molesta por el código que encontraron y por la falta de comunicación por nuestra parte".[11]

Las reacciones de los especialistas en seguridad y de los usuarios estuvieron divididas. Algunos expertos y usuarios calificaron la comprobación de programa espía (spyware), y otros expresaron su preocupación por una posible vulneración de las leyes de privacidad de la Unión Europea.[4][9] El director ejecutivo de CrowdStrike, George Kurtz, escribió en X: "La confianza. Se gana gota a gota. Se pierde a cántaros".[4][10] The Next Web, citando a Axios, informó de que algunos desarrolladores y responsables de seguridad estaban cancelando sus suscripciones a Claude.[4]

Patrick Wardle afirmó que, según lo que pudo verificar en macOS, no clasificaría a Umber Finch como spyware en el sentido tradicional.[9] Wardle también señaló que la explicación de Anthropic sobre las granjas de cuentas resultaba verosímil.[9] LiteLoaderCC escribió que su informe "no era un artículo alarmista".[4] Anthropic declaró que buscaría formas de ser más transparente con los usuarios respecto a pruebas similares en el futuro.[1]

En julio de 2026, Anthropic eliminó código oculto de Claude Code que buscaba indicios de que un usuario se encontraba en China, según informó The Next Web.[4] La política de privacidad de Anthropic indica que los dispositivos envían detalles como su tipo, sistema operativo e identificadores.[7] No menciona programas antivirus, teclados ni ratones.[7]

## Preguntas frecuentes

### ¿Qué es Umber Finch en Claude Desktop?

Umber Finch fue una comprobación de dispositivo no divulgada dentro de Claude Desktop, la aplicación de Anthropic para ordenadores. Anthropic la probó del 15 al 27 de diciembre de 2026 para detectar cuentas creadas en masa o revendidas. Posteriormente, desactivó la comprobación y eliminó el código. [1][2]

### ¿Leyó Umber Finch las conversaciones de Claude o el texto escrito?

Anthropic afirma que no: la prueba no leyó conversaciones, documentos ni nada de lo que escribieron los usuarios. El proyecto externo LiteLoaderCC descubrió que el código podía contar eventos de teclado y ratón durante cinco segundos, pero no registraba qué teclas se pulsaban. [1][2]

### ¿Qué cuentas de Claude se incluyeron en la prueba de Umber Finch?

Anthropic indica que la prueba se ejecutó en menos del 10 % de las cuentas Free, Pro, Max y Ultra que usaron Claude Desktop del 15 al 27 de diciembre de 2026. Las cuentas Team, Enterprise y de API, así como Claude Code en la terminal, quedaron excluidas. Una cuenta personal en un ordenador de trabajo sí pudo estar incluida. El código estaba presente en las aplicaciones de escritorio tanto para macOS como para Windows. [1][9]

### ¿Qué versión de Claude Desktop ya no incluye Umber Finch?

El código se eliminó a partir de la versión 20.3155.2 en el canal predeterminado Stable, la 20.9373.0 en el canal Latest y la 19.39161.8 en el canal Staggered, así como en versiones posteriores. Según Anthropic, un código similar en las aplicaciones para iOS y Android está desactivado y se eliminará en próximas actualizaciones. [1]

### ¿Cómo se puede comprobar si Umber Finch se ejecutó en un ordenador?

Según el desarrollador LayoutXML, un registro llamado umber-finch-3.json en la carpeta de datos de Claude Desktop indica que el servidor aceptó un informe. El script gratuito del desarrollador, umber-finch-check, busca este y otros registros. El archivo umber-finch.bin por sí solo no demuestra que la comprobación se ejecutara, y no encontrar nada tampoco prueba que nunca lo hiciera. [1][3]

### ¿Qué ocurre con los datos que recopiló Umber Finch?

Anthropic afirma que está eliminando los datos, salvo cuando la ley exija conservar algunos, y que los usuarios no necesitan hacer nada. También asegura que los identificadores de máquina, números de serie y claves de chips de seguridad se convirtieron en códigos cifrados irreversibles antes de enviar el informe. [1]

## Frases citables

- Umber Finch fue una comprobación de dispositivo no divulgada que Anthropic ejecutó en Claude Desktop del 15 al 27 de diciembre de 2026. [1][2]
- Anthropic afirma que la prueba de Umber Finch llegó a menos del 10 % de las cuentas Free, Pro, Max y Ultra que utilizaban Claude Desktop. [1]
- Anthropic sostiene que la prueba de Umber Finch no leyó conversaciones, documentos ni nada de lo que escribieron los usuarios. [1]
- La primera versión Stable de Claude Desktop sin el código de Umber Finch es la 20.3155.2. [1][2]
- En una ejecución sin conexión realizada por LiteLoaderCC, el código de Umber Finch hizo 153 consultas a un ordenador con Windows y generó un informe con 136 campos. [2][4]
- El investigador de seguridad Patrick Wardle descubrió que la versión para macOS de Umber Finch recopilaba 37 datos. [9]
- Anthropic reconoció que el código de Umber Finch tenía un alcance mayor del necesario para la prueba. [1][6]
- Anthropic afirma que está eliminando los datos recopilados por Umber Finch, salvo cuando la ley exija conservar algunos. [1]

## Cronología

- 2026-12-15: Anthropic inicia la prueba de Umber Finch en Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC registra el tráfico entre Claude Desktop y el servidor de Anthropic tras un inicio de sesión. [2]
- 2026-12-27: Finaliza la prueba y el ingeniero de Anthropic Addy Osmani confirma en X que se trataba de una prueba. [1][11]
- 2026-12-28: Se publican las versiones 20.3155.2 y 19.39161.8 de Claude Desktop sin el código de Umber Finch. [2][4]
- 2026-12-29: Anthropic detalla qué recopiló la prueba e informa de que sus aplicaciones para iOS y Android incluían código para una prueba similar. [1][9]

## Fuentes

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (consultado 2026-12-30; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. publicado 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (consultado 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (consultado 2026-12-29; tier 3: official site)
4. Anthropic's Osmani apologises for hidden check on Claude users' devices. The Next Web. publicado 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (consultado 2026-12-30; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. publicado 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (consultado 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. publicado 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (consultado 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. publicado 2026-12-10. https://www.anthropic.com/legal/privacy (consultado 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (consultado 2026-12-29; tier 3: official site)
9. Anthropic Removes Hidden Claude Desktop Fingerprinting Module, Disables Similar Android and iOS Code. The Hacker News. publicado 2026-12-29. https://thehackernews.com/2026/12/anthropic-removes-hidden-claude-desktop.html (consultado 2026-12-30; tier 2: academic or news)
10. Anthropic ends Claude Desktop fraud test after privacy backlash. CNBC. publicado 2026-12-29. https://www.cnbc.com/2026/12/29/anthropic-claude-desktop-fraud-test-privacy-backlash.html (consultado 2026-12-30; tier 2: academic or news)
11. Anthropic Removes Device Fingerprinting Code From Claude Apps Following Public Backlash. Engadget. publicado 2026-12-29. https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/ (consultado 2026-12-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Umber Finch." Versión e167ada8, 2026-12-30. https://mimirwiki.com/es/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/es/wiki/umber-finch](https://mimirwiki.com/es/wiki/umber-finch)
