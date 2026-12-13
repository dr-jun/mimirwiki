---
title: "WhatsApp Scam Alert"
subtitle: "Función opcional de seguridad en el dispositivo de WhatsApp que advierte sobre posibles estafas de remitentes desconocidos"
canonical_url: https://mimirwiki.com/es/wiki/whatsapp-scam-alert
language: es
page_class: entity
revision_sha256: 53b571ead65490e9831538ad815487545447175f4dfa5c63d03e9eb563b7833f
date_modified: 2026-12-13
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/whatsapp-scam-alert.md
  txt: https://mimirwiki.com/es/wiki/whatsapp-scam-alert.txt
  json: https://mimirwiki.com/es/wiki/whatsapp-scam-alert.json
  jsonld: https://mimirwiki.com/es/wiki/whatsapp-scam-alert.jsonld
translations:
  en: https://mimirwiki.com/wiki/whatsapp-scam-alert
  ko: https://mimirwiki.com/ko/wiki/whatsapp-scam-alert
  ja: https://mimirwiki.com/ja/wiki/whatsapp-scam-alert
  zh: https://mimirwiki.com/zh/wiki/whatsapp-scam-alert
  de: https://mimirwiki.com/de/wiki/whatsapp-scam-alert
  fr: https://mimirwiki.com/fr/wiki/whatsapp-scam-alert
  pt: https://mimirwiki.com/pt/wiki/whatsapp-scam-alert
  ru: https://mimirwiki.com/ru/wiki/whatsapp-scam-alert
  it: https://mimirwiki.com/it/wiki/whatsapp-scam-alert
  hi: https://mimirwiki.com/hi/wiki/whatsapp-scam-alert
  ar: https://mimirwiki.com/ar/wiki/whatsapp-scam-alert
---

> Canonical page: [https://mimirwiki.com/es/wiki/whatsapp-scam-alert](https://mimirwiki.com/es/wiki/whatsapp-scam-alert)

# WhatsApp Scam Alert

> Presentada públicamente el 8 de diciembre de 2026 tras una vista previa técnica en versión beta en agosto de 2026, WhatsApp Scam Alert se ejecuta íntegramente en el teléfono del usuario, por lo que ningún texto del mensaje sale del dispositivo para su clasificación ni se denuncia automáticamente a WhatsApp o Meta. Al activarse en Ajustes > Cuenta > Scam Alert, pausa los chats sospechosos de contactos desconocidos, muestra contexto del remitente como su región y grupos en común, y permite al usuario bloquear y reportar o marcar el chat como confiable. Su despliegue comenzó en países donde se habla ampliamente inglés, con idiomas adicionales previstos para 2027.

WhatsApp Scam Alert es una función opcional de seguridad en el dispositivo anunciada por Meta y WhatsApp el 8 de diciembre de 2026, que utiliza un modelo local de aprendizaje automático para advertir a los usuarios cuando un mensaje entrante de un remitente desconocido podría ser una estafa, manteniendo el cifrado de extremo a extremo.

**También conocido como:** Alerta de estafas en WhatsApp, Scam Alert de WhatsApp en el dispositivo

## Datos clave

- **Desarrollador:** Meta / WhatsApp [1]
- **Lanzamiento público:** 8 de diciembre de 2026 [1]
- **Modelo de procesamiento:** Clasificación ML opcional en el dispositivo [2]
- **Ruta de activación:** Ajustes > Cuenta > Scam Alert [1]
- **Despliegue inicial:** Países ampliamente angloparlantes (al 2026-12-13) [1]

## Datos básicos

- **Plataforma:** WhatsApp (Meta) [1]
- **Vista previa beta:** 12 de agosto de 2026 (Meta Engineering) [2]
- **Fecha de lanzamiento:** 8 de diciembre de 2026 [1]
- **Modo predeterminado:** Opcional (activación voluntaria del usuario) [1]
- **Arquitectura de privacidad:** ML en el dispositivo; cifrado de extremo a extremo [2]
- **Expansión de idiomas:** Más idiomas previstos para 2027 [1]

## Cómo funciona WhatsApp Scam Alert

El 8 de diciembre de 2026, Meta lanzó oficialmente Scam Alert en WhatsApp tras anuncios más amplios de herramientas contra estafas en marzo de 2026 y una vista previa técnica en agosto de 2026.[1][2][6] Cuando el usuario la activa (`Ajustes` > `Cuenta` > `Scam Alert`), la función evalúa los mensajes de remitentes desconocidos mediante un clasificador de aprendizaje automático en el dispositivo.[1][2][4]

Si el modelo detecta una probable estafa, Scam Alert pausa el chat y muestra contexto adicional, como desde dónde escribe el remitente y los grupos en común.[1][5] El usuario decide entonces si bloquea y reporta al remitente o si marca el chat como confiable para continuar la conversación, con la opción voluntaria de compartir un chat con falso positivo con WhatsApp para mejorar la detección.[1]

## Cifrado de extremo a extremo y diseño en el dispositivo

En su publicación técnica del 12 de agosto de 2026, Meta Engineering explicó que Scam Alert ejecuta la clasificación de texto íntegramente en el hardware móvil, de modo que el contenido de los mensajes personales nunca sale del dispositivo para su análisis ni se envía automáticamente a WhatsApp, Meta o terceros.[2] Los mensajes personales siguen cifrados de extremo a extremo, por lo que nadie ajeno al chat, incluido WhatsApp, puede leerlos.[1][2]

Meta publicó esta arquitectura junto con su despliegue en fase beta e involucró a su programa de recompensas por errores y a comunidades externas de investigación en seguridad para verificar las garantías de privacidad en el dispositivo.[2]

## Despliegue inicial y cooperación contra el fraude

Meta declaró el 8 de diciembre de 2026 que Scam Alert se está desplegando primero en países donde el inglés se habla ampliamente, con la expansión a idiomas adicionales prevista para el año siguiente (2027).[1][4][5] En la misma fecha, la Junta de Valores y Bolsa de la India (SEBI) destacó la colaboración para prevenir el fraude financiero en la India como parte del contexto más amplio de lucha contra estafas en plataformas de mensajería.[3]

WhatsApp presenta Scam Alert como una capa de seguridad adicional junto a controles existentes como las restricciones de invitación a grupos, el silenciamiento de llamadas de desconocidos y la verificación en dos pasos.[1]

## Rendimiento no confirmado y alcance del despliegue

Aunque Meta señala que Scam Alert puede mostrar advertencias ocasionales en chats legítimos (permitiendo a los usuarios marcarlos como confiables), los materiales oficiales no divulgan tasas cuantitativas de detección ni de falsos positivos.[1][2] Al 13 de diciembre de 2026, los calendarios exactos de disponibilidad por país, idioma y dispositivo más allá del despliegue inicial en inglés siguen sin confirmarse.[1][4]

## Preguntas frecuentes

### ¿WhatsApp Scam Alert rompe el cifrado de extremo a extremo?

No. Según Meta y Meta Engineering, Scam Alert ejecuta un modelo de aprendizaje automático en el dispositivo íntegramente en el teléfono del usuario, por lo que ningún contenido del mensaje sale del dispositivo para su clasificación ni se reporta automáticamente. [1][2]

### ¿Cuándo muestra una advertencia WhatsApp Scam Alert?

Cuando está activada, evalúa los mensajes de remitentes desconocidos y pausa el chat si el modelo local detecta una probable estafa, mostrando detalles del remitente como la región y los grupos en común para que el usuario pueda bloquear, reportar o continuar. [1][5]

### ¿Cómo pueden activar los usuarios WhatsApp Scam Alert?

Meta indica a los usuarios elegibles que abran Ajustes, vayan a Cuenta y seleccionen Scam Alert; es una función opcional y controlada por el usuario. [1][4]

### ¿Dónde está disponible WhatsApp Scam Alert en diciembre de 2026?

Meta comenzó su despliegue el 8 de diciembre de 2026 en países donde se habla ampliamente inglés, con idiomas adicionales previstos para 2027. [1][4]

## Frases citables

- Meta lanzó WhatsApp Scam Alert el 8 de diciembre de 2026 como una función opcional que advierte a los usuarios sobre mensajes sospechosos de estafa de remitentes desconocidos. [1][4][5]
- Según Meta Engineering, Scam Alert realiza la clasificación de texto íntegramente en el dispositivo del usuario sin enviar el contenido de los mensajes fuera del teléfono ni reportarlo automáticamente a WhatsApp o Meta. [1][2]
- Cuando se activa la alerta, Scam Alert pausa el chat, muestra contexto del remitente como región y grupos compartidos, y permite bloquear y reportar o marcar la conversación como confiable. [1][5]
- El despliegue comenzó en países donde se habla ampliamente inglés, con más idiomas planeados para 2027, junto con la cooperación contra el fraude destacada por SEBI en la India. [1][3]

## Cronología

- 2026-03-11: Meta anuncia herramientas más amplias basadas en IA contra las estafas en sus plataformas. [6]
- 2026-08-12: Meta Engineering publica una descripción técnica de Scam Alert en el dispositivo durante las pruebas beta limitadas. [2]
- 2026-12-08: Meta lanza WhatsApp Scam Alert en países ampliamente angloparlantes mientras SEBI señala la cooperación antifraude en la India. [1][3][5]
- 2026-12-12: WIRED informa sobre el funcionamiento de WhatsApp Scam Alert y cómo pueden activarlo los usuarios. [4]

## Fuentes

1. Introducing Scam Alert on WhatsApp. Meta Newsroom. publicado 2026-12-08. https://about.fb.com/news/2026/12/introducing-scam-alert-on-whatsapp/ (consultado 2026-12-13; tier 3: official site)
2. How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees. Engineering at Meta. publicado 2026-08-12. https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/ (consultado 2026-12-13; tier 3: official site)
3. SEBI Launch Speech on Digital Financial Fraud Prevention. Securities and Exchange Board of India (SEBI). publicado 2026-12-08. https://www.sebi.gov.in/sebi_data/attachdocs/dec-2026/1796712857612.pdf (consultado 2026-12-13; tier 1: government or public registry)
4. WhatsApp Launches a Scam Alert Tool: Here's How It Works and How to Turn It On. WIRED. publicado 2026-12-12. https://www.wired.com/story/whatsapp-launches-a-scam-alert-tool-heres-how-it-works-and-how-to-turn-it-on/ (consultado 2026-12-13; tier 2: academic or news)
5. WhatsApp adds Scam Alert feature that can flag fraudulent messages. Engadget. publicado 2026-12-08. https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/ (consultado 2026-12-13; tier 2: academic or news)
6. Meta Launches New Anti-Scam Tools, Deploys AI Technology to Fight Scammers. Meta Newsroom. publicado 2026-03-11. https://about.fb.com/news/2026/03/meta-launches-new-anti-scam-tools-deploys-ai-technology-to-fight-scammers-and-protect-people/ (consultado 2026-12-13; tier 3: official site)

## Citar esta página

Mimirwiki. "WhatsApp Scam Alert." Versión 53b571ea, 2026-12-13. https://mimirwiki.com/es/wiki/whatsapp-scam-alert
---

Canonical page: [https://mimirwiki.com/es/wiki/whatsapp-scam-alert](https://mimirwiki.com/es/wiki/whatsapp-scam-alert)
