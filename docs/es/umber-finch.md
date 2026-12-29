---
title: "Umber Finch"
subtitle: "Comprobación del dispositivo que Anthropic retiró de Claude Desktop"
canonical_url: https://mimirwiki.com/es/wiki/umber-finch
language: es
page_class: entity
revision_sha256: a19b759795ae766f32a854d7b96051ce614e17b33bd40e740ee4b29970e8b1af
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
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

> Umber Finch fue una comprobación no divulgada del dispositivo en Claude Desktop, la aplicación de Anthropic para ordenadores. Anthropic la probó del 15 al 27 de diciembre de 2026 en menos del 10 % de las cuentas Free, Pro, Max y Ultra que usaban la aplicación. Según Anthropic, no leyó chats, documentos ni texto escrito. La versión 20.3155.2 del canal predeterminado Stable ya no contiene el código. La prueba buscaba detectar cuentas creadas en masa o revendidas. Recopiló identificadores del dispositivo con hash, detalles de hardware y ajustes de seguridad, red y región, y Anthropic afirma estar eliminando esos datos.

Umber Finch fue una comprobación no divulgada del dispositivo integrada en Claude Desktop, la aplicación para ordenadores del asistente de IA Claude de Anthropic. Leía detalles técnicos del ordenador para detectar cuentas creadas en masa o revendidas. Anthropic la probó en algunas cuentas personales del 15 al 27 de diciembre de 2026. Desarrolladores externos la descubrieron a finales de diciembre y, a continuación, Anthropic la desactivó y eliminó el código.

**También conocido como:** Comprobación del dispositivo de Claude Desktop, Prueba de prevención de fraude de Claude, umber-finch.bin

## Datos clave

- **Periodo de prueba:** Del 15 al 27 de diciembre de 2026 (Anthropic) (al 2026-12-29) [1]
- **Cuentas incluidas:** Menos del 10 % de las cuentas Free, Pro, Max y Ultra en Claude Desktop (Anthropic) (al 2026-12-29) [1]
- **Planes excluidos:** Team, Enterprise, API y Claude Code en terminal (Anthropic) (al 2026-12-29) [1]
- **Primeras versiones sin el código:** Stable 20.3155.2, Latest 20.9373.0, Staggered 19.39161.8 (al 2026-12-29) [1]
- **Datos recopilados:** Identificadores del dispositivo con hash, hardware y ajustes de seguridad, red y región (Anthropic) (al 2026-12-29) [1]
- **Tratamiento de los datos:** Anthropic afirma que los datos recopilados se están eliminando, salvo donde la ley exija conservarlos (al 2026-12-29) [1]

## Datos básicos

- **Nombre:** Umber Finch (umber-finch.bin) [2]
- **Desarrollador:** Anthropic [1]
- **Aplicación anfitriona:** Claude Desktop (también se desactivó un código de prueba similar en iOS y Android) [1]
- **Propósito declarado:** Detectar cuentas falsas masivas y la reventa no autorizada (Anthropic) [1]
- **Periodo de prueba:** Del 15 al 27 de diciembre de 2026 [1]
- **Alcance:** Menos del 10 % de las cuentas Free, Pro, Max y Ultra en Claude Desktop [1]
- **Primeras versiones sin el código:** 20.3155.2 (Stable), 20.9373.0 (Latest), 19.39161.8 (Staggered) [1]
- **Versiones afectadas:** 19.28495.x, 19.39161.0-7, 19.56994.x, 20.3155.0-1 (LayoutXML) [3]
- **Estado (29 dic 2026):** Desactivado para todos los usuarios; eliminado de las versiones de escritorio actualizadas (al 2026-12-29) [1]

## Qué era Umber Finch y cómo funcionaba

Umber Finch era un componente de la aplicación Claude Desktop que inspeccionaba el ordenador en el que se ejecutaba. Se distribuía dentro de la aplicación como un archivo cifrado llamado `umber-finch.bin`.[2] El archivo permanecía bloqueado hasta que el usuario iniciaba sesión y el servidor de Anthropic enviaba una clave y una lista de comprobaciones.[2][4] BleepingComputer lo describió como un componente no documentado que los servidores de Anthropic podían controlar de forma remota.[5]

Anthropic afirma haber detectado un aumento de cuentas falsas creadas en masa y revendidas a usuarios bloqueados o a personas en regiones donde no presta servicio.[1] La prueba tenía como objetivo ayudar a identificar esas cuentas. Se ejecutó del 15 al 27 de diciembre de 2026 en menos del 10 % de las cuentas Free, Pro, Max y Ultra que utilizaban Claude Desktop.[1]

Según Anthropic, la prueba no se ejecutó en cuentas Team, Enterprise o API, ni en Claude Code en la terminal.[1] Aun así, una cuenta personal utilizada en un ordenador de trabajo podría haber sido incluida.[1]

## Qué recopiló Umber Finch y qué podía leer su código

Anthropic asegura que la prueba no leyó chats, documentos ni nada de lo que escribieron los usuarios.[1] La columna central muestra lo que Anthropic afirma haber recopilado.[1] La columna derecha muestra lo que el código podía solicitar cuando el proyecto externo LiteLoaderCC lo ejecutó en un ordenador con Windows.[2]

| Categoría | Recopilado en la prueba, según Anthropic | Lo que el código podía solicitar, según LiteLoaderCC |
| --- | --- | --- |
| Identificadores del dispositivo | ID de máquina, número de serie del hardware, clave pública del TPM (con hash antes de enviarse) | ID de máquina de Windows, ID de producto, clave pública del TPM |
| Hardware | Procesador, memoria, tarjeta gráfica, modelo de disco | Añade placa base, BIOS, monitor y dispositivos de audio |
| Ajustes de seguridad | Versión del sistema operativo, cifrado de disco, estado del antivirus | Añade Secure Boot y estado de activación |
| Red | Tipo de conexión, uso de VPN o proxy | Añade puertos abiertos, direcciones de red y ediciones del archivo hosts |
| Región | Zona horaria, idioma, país | Zona horaria e idioma |
| Gestión del dispositivo | Acceso remoto, gestión escolar o empresarial | Acceso remoto, unión a dominio y permisos de administrador |
| Herramientas | Si estaban presentes ciertas herramientas, como las que camuflan un dispositivo | Depuradores, máquinas virtuales y herramientas de inyección de código |
| Actividad del usuario | No figura en la lista | Nombre de usuario y cantidad de eventos de teclado y ratón en cinco segundos (no qué teclas) |

En esa ejecución sin conexión, el código realizó 153 consultas al ordenador y generó un informe con 136 campos.[2] LiteLoaderCC señala que estas cifras reflejan lo que el código podía consultar, no lo que la aplicación envió de usuarios reales.[2] En el único inicio de sesión real que registró el proyecto, el servidor de Anthropic solicitó 26 comprobaciones.[2][4]

Anthropic reconoció que el código tenía un alcance mayor del necesario para la prueba y que podría haber accedido a datos que finalmente no recopiló.[1][6]

## Versiones sin Umber Finch y eliminación de los datos

Anthropic afirma que desactivó la prueba para todos los usuarios y eliminó el código de las versiones más recientes de Claude Desktop.[1] La tabla muestra la primera versión sin el código en cada canal de distribución.[1] LiteLoaderCC revisó la versión `20.3155.2` para Mac y Windows el 28 de diciembre y no halló rastro del módulo.[2]

| Canal de distribución | Primera versión sin el código |
| --- | --- |
| Stable (predeterminado) | 20.3155.2 |
| Latest | 20.9373.0 |
| Staggered | 19.39161.8 |

Claude Desktop se actualiza automáticamente, salvo en Linux y en ordenadores cuyas actualizaciones gestiona una organización.[1] Los usuarios también pueden buscar una versión nueva desde `Help > Check for Updates` en Windows o `Claude > Check for Updates` en un Mac.[8]

Las aplicaciones para iOS y Android también contenían código para una prueba similar. Anthropic indica que ese código está desactivado y se eliminará en próximas actualizaciones.[1] Asimismo, está eliminando los datos recopilados durante la prueba, salvo en aquellos casos en los que la ley exija conservar una parte.[1]

## Cómo comprobar si Umber Finch se ejecutó en un ordenador

Claude Desktop guardaba pequeños registros en el ordenador en cada etapa de la comprobación. La tabla los explica a partir del análisis del código de la aplicación realizado por un desarrollador.[3]

| Archivo o registro | Cuándo aparece | Significado |
| --- | --- | --- |
| `umber-finch.bin` | Parte de la aplicación instalada | El módulo estaba presente. No demuestra que la comprobación se ejecutara |
| `umber-finch.json` | Justo antes de la primera solicitud al servidor | La aplicación intentó iniciar la comprobación |
| `umber-finch-2.json` | En un Mac, tras enviar el servidor la clave | La comprobación fue activada |
| `umber-finch-3.json` | Después de que el servidor aceptara un informe | Se envió un informe |

El desarrollador, que utiliza el nombre LayoutXML, publicó un script gratuito en Python llamado `umber-finch-check` que busca estos registros y líneas en los archivos de registro.[3] Los registros se encuentran en la carpeta de datos de Claude Desktop:[3]

- macOS: `~/Library/Application Support/Claude`
- Windows: `%LOCALAPPDATA%\Claude-Data` o `%APPDATA%\Claude`
- Linux: `~/.config/Claude`

Las versiones afectadas son 19.28495.x, de 19.39161.0 a 19.39161.7, 19.56994.x y de 20.3155.0 a 20.3155.1.[3] No encontrar rastros no demuestra que la comprobación nunca se ejecutara, advierte el desarrollador.[3] Anthropic señala que tener un archivo con este nombre no implica que se hayan recopilado datos.[1]

## Cómo se descubrió Umber Finch y reacciones

LiteLoaderCC, un proyecto no oficial que desarrolla una herramienta de complementos para Claude Desktop, publicó un extenso informe sobre Umber Finch a finales de diciembre de 2026.[2][4] El 27 de diciembre, el ingeniero de Anthropic Addy Osmani confirmó en X que se trataba de una prueba en algunas cuentas para detectar granjas de cuentas y revendedores.[4]

Algunos expertos en seguridad y usuarios calificaron la comprobación de programa espía (spyware).[4] LiteLoaderCC escribió que su informe «no era un artículo alarmista».[4] Anthropic declaró que buscaría formas de ser más transparente con los usuarios sobre pruebas similares en el futuro.[1]

En julio de 2026, Anthropic eliminó código oculto de Claude Code que buscaba indicios de que un usuario se encontraba en China, según informó The Next Web.[4] La política de privacidad de Anthropic indica que los dispositivos envían datos como su tipo, sistema operativo e identificadores.[7] No menciona software antivirus, teclados ni ratones.[4]

## Preguntas frecuentes

### ¿Qué es Umber Finch en Claude Desktop?

Umber Finch fue una comprobación no divulgada del dispositivo integrada en Claude Desktop, la aplicación de Anthropic para ordenadores. Anthropic la probó del 15 al 27 de diciembre de 2026 para detectar cuentas creadas en masa o revendidas. Posteriormente, desactivó la comprobación y eliminó el código. [1][2]

### ¿Leyó Umber Finch los chats de Claude o el texto escrito?

Anthropic afirma que no: la prueba no leyó chats, documentos ni nada que escribieran los usuarios. El proyecto externo LiteLoaderCC descubrió que el código podía contar eventos de teclado y ratón durante cinco segundos, pero no registraba qué teclas se pulsaban. [1][2]

### ¿Qué cuentas de Claude se incluyeron en la prueba de Umber Finch?

Anthropic indica que la prueba se ejecutó en menos del 10 % de las cuentas Free, Pro, Max y Ultra que usaron Claude Desktop del 15 al 27 de diciembre de 2026. Las cuentas Team, Enterprise y API, así como Claude Code en la terminal, quedaron excluidas. Una cuenta personal en un ordenador de trabajo sí pudo haber sido incluida. [1]

### ¿Qué versión de Claude Desktop ya no incluye Umber Finch?

El código desapareció a partir de la versión 20.3155.2 en el canal predeterminado Stable, la 20.9373.0 en el canal Latest y la 19.39161.8 en el canal Staggered, así como en versiones posteriores. Según Anthropic, un código similar en las aplicaciones de iOS y Android está desactivado y se eliminará en próximas actualizaciones. [1]

### ¿Cómo se puede comprobar si Umber Finch se ejecutó en un ordenador?

Un registro llamado umber-finch-3.json en la carpeta de datos de Claude Desktop indica que el servidor aceptó un informe, según el desarrollador LayoutXML. Su script gratuito, umber-finch-check, busca este y otros registros. El archivo umber-finch.bin por sí solo no demuestra que la comprobación se ejecutara, y no hallar nada tampoco prueba que nunca lo hiciera. [1][3]

### ¿Qué ocurre con los datos que recopiló Umber Finch?

Anthropic afirma que está eliminando los datos, salvo donde la ley exija conservar una parte, y que los usuarios no necesitan hacer nada. También indica que los identificadores de máquina, los números de serie y las claves del chip de seguridad se convirtieron en códigos cifrados (hash) antes de enviar el informe. [1]

## Frases citables

- Umber Finch fue una comprobación no divulgada del dispositivo que Anthropic ejecutó en Claude Desktop del 15 al 27 de diciembre de 2026. [1][2]
- Anthropic afirma que la prueba de Umber Finch llegó a menos del 10 % de las cuentas Free, Pro, Max y Ultra que utilizaban Claude Desktop. [1]
- Anthropic afirma que la prueba de Umber Finch no leyó chats, documentos ni nada de lo que escribieron los usuarios. [1]
- Según Anthropic, la prueba de Umber Finch no se ejecutó en cuentas Team, Enterprise ni API. [1]
- La primera versión Stable de Claude Desktop sin el código de Umber Finch es la 20.3155.2. [1][2]
- En una ejecución sin conexión realizada por LiteLoaderCC, el código de Umber Finch hizo 153 consultas a un ordenador con Windows y generó un informe con 136 campos. [2][4]
- Anthropic reconoció que el código de Umber Finch tenía un alcance mayor del necesario para la prueba. [1][6]
- Anthropic afirma que está eliminando los datos recopilados por Umber Finch, salvo donde la ley exija conservar una parte. [1]

## Cronología

- 2026-12-15: Anthropic inicia la prueba de Umber Finch en Claude Desktop. [1]
- 2026-12-25: LiteLoaderCC registra el tráfico entre Claude Desktop y el servidor de Anthropic tras un inicio de sesión. [2]
- 2026-12-27: La prueba finaliza y el ingeniero de Anthropic Addy Osmani confirma en X que se trataba de una prueba. [1][4]
- 2026-12-28: Se publican las versiones 20.3155.2 y 19.39161.8 de Claude Desktop sin el código de Umber Finch. [2][4]

## Fuentes

1. Removing a fraud prevention test from Claude | Claude Help Center. Anthropic. https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (consultado 2026-12-29; tier 3: official site)
2. claude-risk-control-report/README.en.md at main · LiteLoaderCC/claude-risk-control-report · GitHub. LiteLoaderCC. publicado 2026-12-28. https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md (consultado 2026-12-29; tier 3: official site)
3. GitHub - LayoutXML/Umber-Finch-check: Check whether Claude Desktop's hidden device check ran on your computer and whether it was installed · GitHub. LayoutXML. https://github.com/LayoutXML/Umber-Finch-check (consultado 2026-12-29; tier 3: official site)
4. Anthropic removes a hidden Claude check that scanned some computers. The Next Web. publicado 2026-12-28. https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic (consultado 2026-12-29; tier 2: academic or news)
5. Anthropic removes Claude app system scanner after privacy backlash. BleepingComputer. publicado 2026-12-28. https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/ (consultado 2026-12-29; tier 2: academic or news)
6. Anthropic Disables Claude Fraud-Prevention Test After Privacy Concerns - BW Businessworld. BW Businessworld. publicado 2026-12-29. https://www.businessworld.in/article/anthropic-disables-claude-fraud-prevention-test-after-privacy-concerns-640440 (consultado 2026-12-29; tier 2: academic or news)
7. Privacy Policy \ Anthropic. Anthropic. publicado 2026-12-10. https://www.anthropic.com/legal/privacy (consultado 2026-12-29; tier 3: official site)
8. Install Claude Desktop | Claude Help Center. Anthropic. https://support.claude.com/en/articles/10065433-install-claude-desktop (consultado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Umber Finch." Versión a19b7597, 2026-12-29. https://mimirwiki.com/es/wiki/umber-finch
---

Canonical page: [https://mimirwiki.com/es/wiki/umber-finch](https://mimirwiki.com/es/wiki/umber-finch)
