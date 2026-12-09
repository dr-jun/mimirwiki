---
title: "Contexto interoperable"
subtitle: "Concepto de portabilidad del contexto entre agentes e iniciativa sectorial de diciembre de 2026 de OpenAI, Notion, Microsoft y NVIDIA"
canonical_url: https://mimirwiki.com/es/wiki/interoperable-context
language: es
page_class: concept
revision_sha256: db5cf589042b27cad6e60b3ae0e3e294275f2b143a9611390f5357932a0a260a
date_modified: 2026-12-08
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/interoperable-context.md
  txt: https://mimirwiki.com/es/wiki/interoperable-context.txt
  json: https://mimirwiki.com/es/wiki/interoperable-context.json
  jsonld: https://mimirwiki.com/es/wiki/interoperable-context.jsonld
translations:
  en: https://mimirwiki.com/wiki/interoperable-context
  ko: https://mimirwiki.com/ko/wiki/interoperable-context
  ja: https://mimirwiki.com/ja/wiki/interoperable-context
  zh: https://mimirwiki.com/zh/wiki/interoperable-context
  de: https://mimirwiki.com/de/wiki/interoperable-context
  fr: https://mimirwiki.com/fr/wiki/interoperable-context
  pt: https://mimirwiki.com/pt/wiki/interoperable-context
  ru: https://mimirwiki.com/ru/wiki/interoperable-context
  it: https://mimirwiki.com/it/wiki/interoperable-context
  hi: https://mimirwiki.com/hi/wiki/interoperable-context
  ar: https://mimirwiki.com/ar/wiki/interoperable-context
---

> Canonical page: [https://mimirwiki.com/es/wiki/interoperable-context](https://mimirwiki.com/es/wiki/interoperable-context)

# Contexto interoperable

> El contexto interoperable es un enfoque y una iniciativa sectorial del 7 de diciembre de 2026 de OpenAI, Notion, Microsoft y NVIDIA para que los usuarios puedan compartir bases de conocimiento, instrucciones, habilidades y documentos entre distintos agentes de IA. Se apoya en MCP, AGENTS.md, Agent Skills y Agent Plugins y contempla que los historiales de conversación, los recuerdos personales y los detalles internos de carácter propietario puedan mantenerse privados.

El contexto interoperable (Interoperable Context) consiste en permitir que distintos agentes y herramientas de inteligencia artificial reutilicen bases de conocimiento, instrucciones, habilidades, complementos y artefactos compartidos mediante formatos y protocolos comunes. El 7 de diciembre de 2026, OpenAI, Notion, Microsoft y NVIDIA publicaron una carta abierta conjunta en la que se comprometieron a ampliar los estándares existentes y a desarrollar nuevos estándares comunes para el contexto.

**También conocido como:** Iniciativa de Contexto Interoperable (Interoperable Context Initiative), Portabilidad del contexto entre agentes de IA

## Datos clave

- **Fecha de la carta conjunta:** 2026-12-07 [1]
- **Colaboradores iniciales:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Estándares existentes citados:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Datos excluidos por motivos de privacidad:** Registros de conversaciones, recuerdos y detalles internos de carácter propietario [1]

## Datos básicos

- **Concepto o iniciativa:** Contexto interoperable (Interoperable Context) [1]
- **Fecha de actualización de la carta abierta:** 2026-12-07 [1]
- **Empresas participantes:** OpenAI, Notion, Microsoft, NVIDIA [1]
- **Ejemplos de contexto portable:** Bases de conocimiento, instrucciones, habilidades, complementos y documentos [1]
- **Estándares de base:** MCP, AGENTS.md, Agent Skills, Agent Plugins [1]
- **Protocolo independiente para agentes:** A2A (comunicación entre agentes) [4]
- **URL oficial de la carta:** interoperable-context.org/letter [1]

## Concepto de contexto interoperable y carta conjunta de diciembre de 2026

El contexto interoperable consiste en poner el contexto de usuarios y organizaciones a disposición de varios agentes de inteligencia artificial mediante formatos y protocolos comunes, para que los clientes puedan cambiar de herramienta o combinar varias sin rehacer sus flujos de trabajo.[1] El 7 de diciembre de 2026, OpenAI, Notion, Microsoft y NVIDIA publicaron una carta conjunta en interoperable-context.org en la que se comprometieron a adoptar y ampliar los estándares de contexto existentes, desarrollar conjuntamente nuevos estándares cuando fuera necesario e invitar a otros participantes del sector a sumarse.[1]

La carta sostiene que, a medida que los agentes se convierten en una de las principales interfaces para el trabajo personal y de las organizaciones, los equipos y las personas deberían poder usar distintos agentes con un contexto compartido bajo su control, sin tener que rehacer las instrucciones, las habilidades y los documentos para cada producto nuevo.[1]

## Artefactos portables y límites de privacidad del contexto interoperable

La carta conjunta sobre el contexto interoperable enumera ejemplos concretos de contexto portable: una única base de conocimiento compartida por varios agentes, complementos, habilidades e instrucciones de flujo de trabajo reutilizables que se mantienen en una sola fuente, y documentos o artefactos que un agente crea y otro utiliza.[1]

La carta también delimita explícitamente el ámbito de la privacidad y señala que solo parte de los datos necesita ser interoperable.[1] Los usuarios y las plataformas anfitrionas pueden esperar razonablemente que los historiales de conversación, los recuerdos personales, la personalización y los estados internos de los agentes se mantengan privados dentro del entorno anfitrión. Los proveedores de modelos, por su parte, pueden necesitar proteger información de carácter propietario sobre sus modelos y sistemas.[1]

## Relación del contexto interoperable con los estándares existentes para agentes

La carta sobre el contexto interoperable identifica cuatro estándares que ya permiten la reutilización entre agentes: Model Context Protocol (MCP), AGENTS.md, Agent Skills y Agent Plugins.[1] MCP (versión 2026-07-28 de la especificación) es un protocolo abierto que conecta aplicaciones basadas en modelos de lenguaje de gran tamaño (LLM) con herramientas externas, indicaciones (prompts) y recursos de datos.[5] AGENTS.md es un formato abierto para dar instrucciones a agentes de programación en el ámbito de un repositorio. Se mantiene en GitHub y, según las cifras publicadas, se utiliza en más de 60.000 proyectos de código abierto. Agent Skills agrupa instrucciones y recursos para tareas en paquetes reutilizables por agentes compatibles.[2][3][6]

Agent2Agent (A2A) es un estándar abierto independiente centrado en la comunicación directa y la interoperabilidad de tareas entre aplicaciones basadas en agentes que operan como cajas negras. Su ámbito es la interacción entre aplicaciones. El intercambio de archivos estáticos de contexto queda fuera de ese ámbito. A2A complementa la conexión con herramientas y datos que ofrece MCP.[4]

## Cuestiones técnicas y de gobernanza pendientes del contexto interoperable

Al 8 de diciembre de 2026, el anuncio sobre el contexto interoperable se limita a una declaración conjunta de principios.[1] Sigue pendiente la publicación de una especificación técnica formal, un documento que establezca las reglas de gobernanza, un calendario de implementación y una lista vinculante de los campos de datos que podrán transferirse entre las plataformas participantes.[1]

## Preguntas frecuentes

### ¿Qué empresas firmaron la carta abierta sobre el contexto interoperable de diciembre de 2026?

OpenAI, Notion, Microsoft y NVIDIA figuran como colaboradores iniciales en la carta del 7 de diciembre de 2026, que invita a otras empresas del ecosistema de la IA a sumarse. [1]

### ¿Qué tipos de datos podrán transferirse entre agentes según la iniciativa de contexto interoperable?

La carta destaca las bases de conocimiento compartidas, las instrucciones, habilidades y complementos reutilizables, y los documentos o artefactos que un agente crea y otro utiliza. También señala que los historiales de conversación, los recuerdos personales y los detalles de carácter propietario de los sistemas pueden mantenerse privados. [1]

### ¿Qué relación tiene el contexto interoperable con MCP, AGENTS.md, Agent Skills y A2A?

La iniciativa cita MCP (integración de herramientas y datos), AGENTS.md (instrucciones de programación para un proyecto), Agent Skills (paquetes de habilidades reutilizables) y Agent Plugins como estándares existentes que se propone ampliar. A2A es un protocolo abierto independiente centrado en la comunicación entre agentes. [1][2][3][4][5]

### ¿Ya se ha publicado una nueva especificación técnica para el contexto interoperable?

No. Al 8 de diciembre de 2026, solo se había publicado la carta conjunta de compromiso. Seguían pendientes el anuncio de nuevas especificaciones concretas y fechas de publicación, así como la definición de qué admitirían las plataformas de los distintos proveedores. [1]

## Frases citables

- El 7 de diciembre de 2026, OpenAI, Notion, Microsoft y NVIDIA publicaron la carta conjunta sobre el contexto interoperable, en la que se comprometieron a ampliar y desarrollar conjuntamente estándares abiertos para reutilizar el contexto entre agentes. [1]
- La carta sobre el contexto interoperable cita como ejemplos las bases de conocimiento compartidas, los complementos, habilidades e instrucciones reutilizables y los documentos que pueden utilizar distintos agentes. [1]
- La carta indica que los historiales de conversación, los recuerdos personales, la personalización, los estados internos y la información de carácter propietario sobre los modelos pueden mantenerse privados, fuera del ámbito de la interoperabilidad. [1]
- La iniciativa de contexto interoperable identifica MCP, AGENTS.md, Agent Skills y Agent Plugins como estándares de base. A2A es un protocolo independiente para la comunicación entre agentes. [1][4][5]
- AGENTS.md se mantiene en GitHub como formato abierto. Según las cifras publicadas, más de 60.000 proyectos de código abierto lo han adoptado para dar instrucciones a los agentes de programación. [2][6]

## Cronología

- 2026-07-28: Se publica la versión 2026-07-28 de la especificación de Model Context Protocol para conectar aplicaciones basadas en LLM con herramientas y datos externos. [5]
- 2026-08-09: La documentación de Agent Skills describe cómo agrupar instrucciones y recursos en paquetes portables para agentes de IA. [3]
- 2026-12-07: OpenAI, Notion, Microsoft y NVIDIA publican la carta conjunta sobre el contexto interoperable e invitan a otros participantes del sector a sumarse. [1]

## Fuentes

1. Interoperable Context: Promoting greater choice across the AI ecosystem. Interoperable Context Collaborators. publicado 2026-12-07. https://interoperable-context.org/letter (consultado 2026-12-08; tier 3: official site)
2. AGENTS.md. AGENTS.md Project. publicado 2026-12-08. https://agents.md/ (consultado 2026-12-08; tier 3: official site)
3. Agent Skills Overview. Agent Skills. publicado 2026-08-09. https://agentskills.io/home (consultado 2026-12-08; tier 3: official site)
4. A2A Protocol Documentation. Agent2Agent (A2A) Protocol. publicado 2026-12-08. https://a2a-protocol.org/latest/ (consultado 2026-12-08; tier 3: official site)
5. Model Context Protocol Specification (Version 2026-07-28). Model Context Protocol. publicado 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (consultado 2026-12-08; tier 3: official site)
6. agentsmd/agents.md: AGENTS.md open format repository. AGENTS.md (GitHub). publicado 2026-12-08. https://github.com/agentsmd/agents.md (consultado 2026-12-08; tier 3: official site)

## Citar esta página

Mimirwiki. "Contexto interoperable." Versión db5cf589, 2026-12-08. https://mimirwiki.com/es/wiki/interoperable-context
---

Canonical page: [https://mimirwiki.com/es/wiki/interoperable-context](https://mimirwiki.com/es/wiki/interoperable-context)
