---
title: "Meta Muse Network"
subtitle: "La capa de coordinación cifrada entre agentes de Meta y los Shared Spaces de Muse AI"
canonical_url: https://mimirwiki.com/es/wiki/meta-muse-network
language: es
page_class: entity
revision_sha256: ca7614371261d94a551b104efb96d2c19e9586226aa3e851caf5b35c0eefc2d1
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/meta-muse-network.md
  txt: https://mimirwiki.com/es/wiki/meta-muse-network.txt
  json: https://mimirwiki.com/es/wiki/meta-muse-network.json
  jsonld: https://mimirwiki.com/es/wiki/meta-muse-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/meta-muse-network
  ko: https://mimirwiki.com/ko/wiki/meta-muse-network
  ja: https://mimirwiki.com/ja/wiki/meta-muse-network
  zh: https://mimirwiki.com/zh/wiki/meta-muse-network
  de: https://mimirwiki.com/de/wiki/meta-muse-network
  fr: https://mimirwiki.com/fr/wiki/meta-muse-network
  pt: https://mimirwiki.com/pt/wiki/meta-muse-network
  ru: https://mimirwiki.com/ru/wiki/meta-muse-network
  it: https://mimirwiki.com/it/wiki/meta-muse-network
  hi: https://mimirwiki.com/hi/wiki/meta-muse-network
  ar: https://mimirwiki.com/ar/wiki/meta-muse-network
---

> Canonical page: [https://mimirwiki.com/es/wiki/meta-muse-network](https://mimirwiki.com/es/wiki/meta-muse-network)

# Meta Muse Network

> Disponible a nivel global donde Muse opera (con soporte para WhatsApp previsto), Muse Network requiere aprobación mutua entre amigos de Facebook o seguidores mutuos en Instagram. Cada Muse permanece dentro de su propia máquina virtual Muse Secure e intercambia respuestas mínimas (como «el jueves funciona») mediante claves de cifrado efímeras inaccesibles para el backend de Meta. Un revisor independiente comprueba los mensajes salientes frente a las reglas de uso compartido del usuario, y los usuarios pueden seguir las transcripciones en tiempo real.

Meta Muse Network es una función de colaboración entre agentes que Meta presentó el 21 de diciembre de 2026 para su agente de IA personal, Muse. Permite que los Muse de los usuarios conectados se comuniquen directamente mediante canales cifrados de máquina virtual a máquina virtual (VM a VM) para coordinar horarios, proyectos y Shared Spaces, sin exponer calendarios privados completos ni datos sensibles.

**También conocido como:** Muse Network, Meta Muse Shared Spaces

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (al 2026-12-21) [1]
- **Regla de conexión:** Amigo en Facebook o seguimiento mutuo en Instagram + aceptación voluntaria [2]
- **Modelo de cifrado:** Directo entre VM, con claves efímeras [2]
- **Disponibilidad:** Global donde opera Muse; WhatsApp próximamente [1]
- **Función complementaria:** Shared Spaces (colaboración en viajes y proyectos) [1]

## Datos básicos

- **Función:** Meta Muse Network [1]
- **Desarrollador:** Meta [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **Punto de acceso:** Pestaña Network en la app de Muse (WhatsApp próximamente) [1]
- **Elegibilidad para invitaciones:** Amigos de Facebook o seguimientos mutuos en Instagram [2]
- **Entorno de aislamiento:** Máquina virtual Muse Secure por usuario + sandbox [2]
- **Privacidad del canal:** Sin retransmisión central de mensajes; las claves permanecen en las máquinas virtuales [2]
- **Supervisión:** Transcripción en tiempo real para el usuario y revisor de mensajes salientes [2]

## Visión general de Meta Muse Network y Shared Spaces

El **21 de diciembre de 2026**, Meta presentó **Muse Network**, que amplía su agente de IA personal **Muse** de la asistencia para un solo usuario a la **coordinación entre agentes (A2A)** entre socios de confianza, familiares, amigos y colegas.[1][8] Se accede desde la pestaña **Network** del menú lateral de la app de Muse (o pidiéndole a Muse que invite a alguien). Cada participante conserva su propio Muse, sus preferencias y su contexto, mientras los agentes gestionan la ida y vuelta de la programación, los recordatorios y los seguimientos. Por ejemplo, pueden encontrar una noche libre para cenar sin revelar por qué ninguna de las dos personas está ocupada otros días.[1][8]

Junto con Muse Network, Meta hizo que los **Spaces** (presentados el 6 de noviembre de 2026 como herramientas interactivas personalizables dentro de Muse) pudieran compartirse como **Shared Spaces**.[1][3] Los usuarios pueden colaborar en planificadores de viajes, calendarios de conciertos, planes de boda o listas de compras, incluso con personas que no forman parte de su Muse Network.[1][8] Meta indicó que ambas funciones estarán disponibles en todos los lugares donde se ofrece Muse, y que la integración con **WhatsApp** para Muse Network llegará más adelante.[1][9]

## Diseño de seguridad y privacidad de Meta Muse Network

En una entrada de blog de ingeniería publicada el 21 de diciembre, Tarek Sheasha, de Meta, explicó que permitir que dos agentes personales se comuniquen reúne los tres elementos de la **«trifecta letal»** de la inyección de prompts: acceso a datos privados, exposición a contenido externo no confiable y comunicación saliente.[2] Para contrarrestar este modelo de amenazas, Muse Network se basa en dos decisiones arquitectónicas centrales: **canales cifrados directos de máquina virtual a máquina virtual** sin retransmisión central de mensajes (con **material de claves efímero** nuevo en cada sesión, que protege frente a ataques de «cosechar ahora, descifrar después», de modo que las claves de descifrado nunca llegan al balanceador de carga ni al backend de Meta) y **gestión de conversaciones en sandbox**.[2]

Dentro de la **máquina virtual Muse Secure** de cada usuario, el agente que lee los mensajes entrantes del Muse de otra persona no puede responder directamente. Solo puede proponer texto, que un **revisor independiente** verifica frente a las reglas de uso compartido del usuario y a la tarea solicitada antes de la transmisión.[2] Las invitaciones deben provenir de un **amigo de Facebook o de un seguimiento mutuo en Instagram**. Ambas partes deben aprobarlas (y cualquiera puede revocar el acceso en cualquier momento), y los usuarios pueden inspeccionar en tiempo real la transcripción completa entre agentes.[2][9] Los mensajes reformulados por el revisor no pueden incluir enlaces, archivos, videos ni elementos interactivos, y las respuestas salientes que otorgan acceso continuo requieren aprobación explícita cuando no se aplica ninguna regla válida.[2]

## Meta Muse Network dentro del ecosistema más amplio de Muse

Muse Network se apoya en los rápidos lanzamientos del ecosistema de finales de 2026. El **6 de noviembre de 2026**, Meta presentó **Spaces**, applets interactivos personalizados dentro de Muse.[3] El **10 de diciembre de 2026**, Meta lanzó Muse en **Corea del Sur** con integración de Instagram, alianzas de comercio local y la arquitectura Muse Secure VM, que exige aprobación para acciones sensibles como enviar correos electrónicos.[4] El **17 de diciembre de 2026**, Meta AI Research publicó **Muse Realtime Voice**, un modelo de voz a voz que admite la delegación asíncrona en segundo plano a modelos de texto de Muse o a agentes de desarrolladores mediante la Meta Model API.[5][6][7]

## Elementos no confirmados de Meta Muse Network

Al 22 de diciembre de 2026, Meta no ha publicado las fechas exactas de despliegue por país (incluido el momento concreto en que las cuentas de Corea del Sur podrán usar Muse Network) ni una fecha de lanzamiento para la integración con **WhatsApp**.[1][9] La interoperabilidad con agentes de IA de terceros que no son de Muse (como protocolos abiertos como MCP o A2A) y las auditorías externas independientes del protocolo de máquina virtual a máquina virtual y del sandbox del revisor no están confirmadas en las fuentes citadas.[1][2]

## Preguntas frecuentes

### ¿Qué hace Meta Muse Network?

Permite que el agente de IA personal Muse de un usuario se comunique directamente con los Muse de sus conexiones de confianza para coordinar planes, comparar disponibilidad y gestionar seguimientos, sin compartir calendarios completos ni detalles privados. [1][2]

### ¿Quién puede invitarte a conectarte en Muse Network?

Las invitaciones solo pueden provenir de un amigo de Facebook o de un seguimiento mutuo en Instagram, y ambos usuarios deben aprobar la conexión (cualquiera de las partes puede desconectarse en cualquier momento). [2][9]

### ¿Puede Meta leer los mensajes intercambiados entre dos Muse?

Meta afirma que no hay ninguna retransmisión de mensajes en medio: los Muse se comunican mediante canales cifrados directos de máquina virtual a máquina virtual, con claves efímeras nuevas en cada sesión, de modo que las claves de descifrado permanecen en las dos máquinas virtuales y no en el backend de Meta. [2]

### ¿Cómo reduce Muse Network las filtraciones por inyección de prompts?

Las conversaciones se ejecutan en sandboxes aislados donde el agente que lee no puede enviar mensajes directamente. Solo puede proponer respuestas, que un revisor independiente verifica frente a las reglas de uso compartido del usuario, y los usuarios pueden ver las transcripciones en vivo. [2]

### ¿Está disponible el soporte de WhatsApp en el lanzamiento?

Todavía no, en el lanzamiento del 21 de diciembre de 2026. Meta anunció que Muse Network comienza en la pestaña Network de la app de Muse, y que el soporte de WhatsApp llegará más adelante. [1][8][9]

## Frases citables

- Meta presentó Muse Network y Shared Spaces el 21 de diciembre de 2026, habilitando la coordinación entre agentes dentro de la app de Muse, con soporte para WhatsApp previsto. [1][8][9]
- Las conexiones de Muse Network requieren aprobación mutua y se limitan a amigos de Facebook o seguimientos mutuos en Instagram. [2][9]
- Según el blog de ingeniería de Meta, los Muse de las máquinas virtuales se comunican mediante canales cifrados directos con claves de sesión efímeras, de modo que las claves de descifrado no quedan en el backend central de Meta. [2]
- Para mitigar la inyección de prompts, el agente que lee los mensajes externos de Muse solo puede proponer respuestas, que un revisor independiente verifica frente a las reglas de uso compartido antes de enviarlas. [2]
- Meta lanzó previamente Spaces el 6 de noviembre de 2026, llevó Muse a Corea del Sur el 10 de diciembre de 2026 y publicó Muse Realtime Voice el 17 de diciembre de 2026. [3][4][5]

## Cronología

- 2026-11-06: Meta presenta Spaces personalizables en la app de Muse. [3]
- 2026-12-10: Meta lanza el agente de IA personal Muse en Corea del Sur. [4]
- 2026-12-17: Meta AI Research presenta Muse Realtime Voice en la Meta Model API. [5]
- 2026-12-21: Meta lanza Muse Network y Shared Spaces a nivel global donde se ofrece Muse. [1][2]

## Fuentes

1. Muse Network: Connect Your Muses and Get More Done Together. Meta Newsroom. publicado 2026-12-21. https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/ (consultado 2026-12-22; tier 3: official site)
2. How We Built Muse Network. Muse Blog (Meta). publicado 2026-12-21. https://muse.ai/blog/how-we-built-muse-network (consultado 2026-12-22; tier 3: official site)
3. Design the Muse App, Just for You (Spaces). Meta Newsroom. publicado 2026-11-06. https://about.fb.com/news/2026/11/introducing-spaces-customize-muse-app/ (consultado 2026-12-22; tier 3: official site)
4. Meta의 개인 AI 에이전트 'Muse' 한국 출시. Meta Korea Newsroom. publicado 2026-12-10. https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/ (consultado 2026-12-22; tier 3: official site)
5. Introducing Muse Realtime Voice. Meta AI Research. publicado 2026-12-17. https://research.meta.ai/blog/muse-realtime-voice (consultado 2026-12-22; tier 3: official site)
6. Speech to speech with Muse Realtime Voice. Meta Model API Docs. https://dev.meta.ai/docs/muse-realtime-voice (consultado 2026-12-22; tier 3: official site)
7. Pricing and rate limits - Meta Model API. Meta Model API Docs. https://dev.meta.ai/docs/pricing-rate-limits (consultado 2026-12-22; tier 3: official site)
8. Meta launches AI agent collaboration with Muse Network, WhatsApp support coming. 9to5Mac. publicado 2026-12-21. https://9to5mac.com/2026/12/21/meta-muse-network-dinner-plans/ (consultado 2026-12-22; tier 2: academic or news)
9. Your Meta Muse Can Now Make Plans With Your Friend's Muse. MacRumors. publicado 2026-12-21. https://www.macrumors.com/2026/12/21/meta-muse-network/ (consultado 2026-12-22; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Meta Muse Network." Versión ca761437, 2026-12-22. https://mimirwiki.com/es/wiki/meta-muse-network
---

Canonical page: [https://mimirwiki.com/es/wiki/meta-muse-network](https://mimirwiki.com/es/wiki/meta-muse-network)
