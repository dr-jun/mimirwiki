---
title: "Agentic Resource Discovery (ARD)"
subtitle: "Especificación abierta de descubrimiento federado que permite a los clientes de IA localizar herramientas externas, habilidades, servidores MCP y agentes antes de invocarlos"
canonical_url: https://mimirwiki.com/es/wiki/agentic-resource-discovery
language: es
page_class: concept
revision_sha256: 0bdf1cecbb9ac3e21b79239af07f49d39d8e046c31eff4bbf91de86c11848583
date_modified: 2026-12-15
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/agentic-resource-discovery.md
  txt: https://mimirwiki.com/es/wiki/agentic-resource-discovery.txt
  json: https://mimirwiki.com/es/wiki/agentic-resource-discovery.json
  jsonld: https://mimirwiki.com/es/wiki/agentic-resource-discovery.jsonld
translations:
  en: https://mimirwiki.com/wiki/agentic-resource-discovery
  ko: https://mimirwiki.com/ko/wiki/agentic-resource-discovery
  ja: https://mimirwiki.com/ja/wiki/agentic-resource-discovery
  zh: https://mimirwiki.com/zh/wiki/agentic-resource-discovery
  de: https://mimirwiki.com/de/wiki/agentic-resource-discovery
  fr: https://mimirwiki.com/fr/wiki/agentic-resource-discovery
  pt: https://mimirwiki.com/pt/wiki/agentic-resource-discovery
  ru: https://mimirwiki.com/ru/wiki/agentic-resource-discovery
  it: https://mimirwiki.com/it/wiki/agentic-resource-discovery
  hi: https://mimirwiki.com/hi/wiki/agentic-resource-discovery
  ar: https://mimirwiki.com/ar/wiki/agentic-resource-discovery
---

> Canonical page: [https://mimirwiki.com/es/wiki/agentic-resource-discovery](https://mimirwiki.com/es/wiki/agentic-resource-discovery)

# Agentic Resource Discovery (ARD)

> Publicada como Propuesta v0.91 el 26 de agosto de 2026 (redactada por colaboradores de Google y Hugging Face junto con R.V. Guha), ARD se combina con AI Catalog (/.well-known/ai-catalog.json) mediante manifiestos /.well-known/ard.json y consultas POST /search. El 14 de diciembre de 2026, Google Developers Blog destacó la alineación del ecosistema entre SAP Agent Gateway, AWS, Microsoft y GitHub, Cisco, Snowflake, Hugging Face y Google, además de una investigación conjunta sobre confianza criptográfica con MIT Media Lab y Cisco Outshift.

Agentic Resource Discovery (ARD) es una especificación abierta de descubrimiento que permite a los clientes de IA consultar servicios de descubrimiento federados para encontrar capacidades externas como agentes, servidores MCP, habilidades, complementos y APIs antes de invocarlos. ARD opera estrictamente antes de la ejecución y se apoya en inventarios legibles por máquina de AI Catalog.

**También conocido como:** ARD, Agent Resource Discovery, Descubrimiento de Recursos Agénticos

## Datos clave

- **Versión de la especificación:** Propuesta v0.91 (26 de agosto de 2026) (al 2026-12-15) [3]
- **Manifiestos Well-Known:** /.well-known/ard.json y /.well-known/ai-catalog.json [1]
- **Tipos de recursos indexados:** Complementos de agente, habilidades, servidores MCP, agentes A2A [1]
- **Estado del borrador IETF:** Internet-Draft individual (30 oct 2026; no es RFC) (al 2026-12-15) [6]
- **Alineación del ecosistema:** SAP, AWS, Microsoft/GitHub, Cisco, Snowflake, HF, Google (al 2026-12-15) [1]

## Datos básicos

- **Nombre de la especificación:** Agentic Resource Discovery (ARD) [2]
- **Abreviatura:** ARD [2]
- **Versión de propuesta:** v0.91 (fechada el 26 de agosto de 2026) [3]
- **Autores de la v0.91:** Junjie Bu (Google), R.V. Guha, Shaun Smith (HF) [3]
- **Capa complementaria:** AI Catalog (ai-catalog.io) [4]
- **Formato de descripción:** Nodos y espacios de nombres JSON-LD [3]
- **Envío al IETF:** draft-jimenez-dawn-ard-initial-contact-00 [6]
- **Límite de alcance:** Solo descubrimiento previo a la invocación (no es un entorno de ejecución) [2]

## Propósito de Agentic Resource Discovery y relación con AI Catalog

Agentic Resource Discovery (ARD) define cómo los clientes de IA preguntan a los servicios de descubrimiento ('finders') qué capacidades externas existen para una tarea determinada antes de ejecutar nada.[2][3] ARD no es explícitamente un entorno de ejecución y no reemplaza protocolos como MCP, A2A o Agent Skills; una vez que un cliente localiza una entrada coincidente, invoca ese recurso utilizando su propio protocolo nativo y sus controles de acceso.[1][2]

ARD opera sobre la especificación complementaria AI Catalog: los editores exponen inventarios de recursos legibles por máquina en `/.well-known/ai-catalog.json`, mientras que ARD define manifiestos listos para búsqueda (`/.well-known/ard.json`), consultas `POST /search` en tiempo de ejecución y referencias federadas entre múltiples finders independientes mediante descripciones JSON-LD.[1][3][4][5]

## Tipos de recursos indexados por Agentic Resource Discovery

Según el resumen del 14 de diciembre de 2026 de Google Developers Blog, los catálogos de AI Catalog y los finders de ARD indexan actualmente cuatro categorías principales de recursos para que los clientes puedan cargar progresivamente solo las herramientas o los agentes necesarios para un flujo de trabajo.[1]

| Tipo de recurso | Empaquetado / Descriptor | Cómo lo resuelve ARD | Fuente |
| --- | --- | --- | --- |
| Complementos de agente | Manifiesto `plugin.json` con `skills/` y `mcp.json` opcionales | Indexado para descubrir paquetes antes de cargarlos | [1] |
| Habilidades de agente | Instrucciones `SKILL.md` y paquetes de múltiples archivos | Clasificado mediante `representativeQueries` para divulgación progresiva | [1] |
| Clientes y servidores MCP | MCP Server Cards | `POST /search` resuelve puntos finales de transporte remotos y versiones de protocolo | [1] |
| Agentes A2A | Agent Card, `urn:air:<publisher>:...`, manifiesto de confianza firmado | Vincula capacidades de agentes pares con una identidad de editor verificable | [1] |

## Alineación del ecosistema de Agentic Resource Discovery y estado del borrador IETF

El 14 de diciembre de 2026, Google Developers Blog informó sobre la alineación del ecosistema en torno al descubrimiento abierto de agentes con participación de SAP (que integró AI Catalog y ARD en SAP Agent Gateway de disponibilidad general), AWS, Microsoft y GitHub, Cisco, Snowflake, Hugging Face y Google, junto con implementaciones de referencia enumeradas por el grupo de trabajo de ARD.[1][7] La publicación también destacó la investigación conjunta de MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) y Google para conectar catálogos empresariales y desarrolladores independientes con confianza criptográfica.[1]

En paralelo, un Internet-Draft individual del IETF, `draft-jimenez-dawn-ard-initial-contact-00` (redactado por Jaime Jimenez, Junjie Bu y Jari Arkko, actualizado por última vez el 30 de octubre de 2026), documenta los mecanismos de contacto inicial para ARD.[6] El Datatracker del IETF señala que se trata de un envío individual sin una vía RFC definida, sin respaldo del IETF y sin estatus formal en el proceso de estándares del IETF.[6]

## Límites de estandarización y adopción de Agentic Resource Discovery

A 15 de diciembre de 2026, ARD v0.91 sigue siendo una propuesta de especificación y el documento complementario del IETF es un Internet-Draft individual, en lugar de un estándar adoptado por un grupo de trabajo o un RFC finalizado.[3][6]

La interoperabilidad real entre proveedores, las tasas de adopción en producción en AWS, Microsoft/GitHub, Cisco, Snowflake y otras plataformas mencionadas, así como el alcance exacto de funcionalidades soportadas por la implementación de cada proveedor, requieren verificación independiente proveedor por proveedor.[1][7]

## Preguntas frecuentes

### ¿Agentic Resource Discovery (ARD) reemplaza a MCP o A2A?

No. ARD se sitúa estrictamente antes de la invocación para ayudar a los clientes de IA a encontrar recursos externos. Una vez descubiertos, los servidores MCP, agentes A2A, habilidades o APIs se invocan mediante sus propios protocolos nativos y controles de acceso. [1][2]

### ¿Cómo funcionan juntos ARD y AI Catalog?

AI Catalog define cómo los editores listan recursos en /.well-known/ai-catalog.json, mientras que ARD se construye encima con manifiestos /.well-known/ard.json, consultas POST /search en tiempo de ejecución y referencias federadas entre finders. [1][4][5]

### ¿Es ARD un estándar oficial RFC del IETF?

No. A 15 de diciembre de 2026, draft-jimenez-dawn-ard-initial-contact-00 (actualizado el 30 de octubre de 2026) es un Internet-Draft individual sin vía RFC ni respaldo formal del IETF, y la especificación ARD v0.91 es una propuesta. [3][6]

### ¿Qué plataformas fueron citadas como alineadas en torno a ARD en diciembre de 2026?

El 14 de diciembre de 2026, Google Developers Blog citó a SAP Agent Gateway (disponibilidad general), AWS, Microsoft y GitHub, Cisco, Snowflake, Hugging Face y Google, además de investigación conjunta con MIT Media Lab y Cisco Outshift. [1]

## Frases citables

- Agentic Resource Discovery (ARD) es una especificación abierta de descubrimiento previo a la invocación (Propuesta v0.91, 26 de agosto de 2026) que utiliza JSON-LD para ayudar a los clientes de IA a localizar herramientas externas, habilidades, servidores MCP y agentes. [2][3]
- ARD se apoya en AI Catalog (/.well-known/ai-catalog.json) definiendo manifiestos /.well-known/ard.json, consultas POST /search y referencias federadas entre finders independientes. [1][4][5]
- El 14 de diciembre de 2026, Google Developers Blog informó sobre la alineación en torno al descubrimiento abierto de agentes con SAP Agent Gateway (GA), AWS, Microsoft y GitHub, Cisco, Snowflake, Hugging Face y Google. [1]
- La investigación conjunta de MIT Media Lab (Project NANDA), Cisco Outshift (AGNTCY) y Google explora la conexión entre catálogos empresariales y desarrolladores independientes con confianza criptográfica. [1]
- El documento IETF draft-jimenez-dawn-ard-initial-contact-00 (actualizado el 30 de octubre de 2026) es un Internet-Draft individual sin respaldo formal del IETF ni estatus RFC. [6]

## Cronología

- 2026-08-26: Se publica la Propuesta v0.91 de la especificación ARD, reformulando la capa de descripción de descubrimiento federado en JSON-LD y espacios de nombres. [3]
- 2026-10-30: Se actualiza en el IETF Datatracker el Internet-Draft individual draft-jimenez-dawn-ard-initial-contact-00 sobre el contacto inicial de ARD. [6]
- 2026-12-14: Google Developers Blog detalla la integración de ARD y AI Catalog en SAP Agent Gateway, una mayor alineación de plataformas y la investigación conjunta de confianza con MIT Media Lab y Cisco Outshift. [1]

## Fuentes

1. Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog. Google Developers Blog. publicado 2026-12-14. https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/ (consultado 2026-12-15; tier 3: official site)
2. Agentic Resource Discovery Specification. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ (consultado 2026-12-15; tier 3: official site)
3. ARD Specification v0.91 (Proposal). AgenticResourceDiscovery.org. publicado 2026-08-26. https://agenticresourcediscovery.org/spec/ (consultado 2026-12-15; tier 3: official site)
4. AI Catalog. AI Catalog. https://ai-catalog.io/ (consultado 2026-12-15; tier 3: official site)
5. AI Catalog Specification. AI Catalog. https://ai-catalog.io/specification/ (consultado 2026-12-15; tier 3: official site)
6. draft-jimenez-dawn-ard-initial-contact-00 - Agent Resource Discovery (ARD): Initial Contact. IETF Datatracker. publicado 2026-10-30. https://datatracker.ietf.org/doc/draft-jimenez-dawn-ard-initial-contact/ (consultado 2026-12-15; tier 2: academic or news)
7. Reference Implementations. AgenticResourceDiscovery.org. https://agenticresourcediscovery.org/ref_implementations/ (consultado 2026-12-15; tier 3: official site)

## Citar esta página

Mimirwiki. "Agentic Resource Discovery (ARD)." Versión 0bdf1cec, 2026-12-15. https://mimirwiki.com/es/wiki/agentic-resource-discovery
---

Canonical page: [https://mimirwiki.com/es/wiki/agentic-resource-discovery](https://mimirwiki.com/es/wiki/agentic-resource-discovery)
