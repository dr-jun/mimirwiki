---
title: "MCP de compras de Amazon"
subtitle: "Protocolo de comercio agente a agente que conecta el descubrimiento de Instinct con el pago de Alexa para compras"
canonical_url: https://mimirwiki.com/es/wiki/amazon-shopping-mcp
language: es
page_class: entity
revision_sha256: 377c98e77f78a77c0b0fe17ec6fee2612e2870b081946f8024176ab418e01e7f
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/amazon-shopping-mcp.md
  txt: https://mimirwiki.com/es/wiki/amazon-shopping-mcp.txt
  json: https://mimirwiki.com/es/wiki/amazon-shopping-mcp.json
  jsonld: https://mimirwiki.com/es/wiki/amazon-shopping-mcp.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-shopping-mcp
  ko: https://mimirwiki.com/ko/wiki/amazon-shopping-mcp
  ja: https://mimirwiki.com/ja/wiki/amazon-shopping-mcp
  zh: https://mimirwiki.com/zh/wiki/amazon-shopping-mcp
  de: https://mimirwiki.com/de/wiki/amazon-shopping-mcp
  fr: https://mimirwiki.com/fr/wiki/amazon-shopping-mcp
  pt: https://mimirwiki.com/pt/wiki/amazon-shopping-mcp
  ru: https://mimirwiki.com/ru/wiki/amazon-shopping-mcp
  it: https://mimirwiki.com/it/wiki/amazon-shopping-mcp
  hi: https://mimirwiki.com/hi/wiki/amazon-shopping-mcp
  ar: https://mimirwiki.com/ar/wiki/amazon-shopping-mcp
---

> Canonical page: [https://mimirwiki.com/es/wiki/amazon-shopping-mcp](https://mimirwiki.com/es/wiki/amazon-shopping-mcp)

# MCP de compras de Amazon

> Disponible para todos los usuarios de Instinct en Estados Unidos a través de iMessage y RCS, sin necesidad de vincular una cuenta de Amazon, la integración combina el contexto personal de Instinct con el catálogo de Amazon, que tiene cientos de millones de productos. Sin embargo, Instinct no puede completar compras: los usuarios siguen un enlace de traspaso a Alexa para compras, en el sitio web o la aplicación de Amazon, para investigar detalles y pagar. TechCrunch señaló que el movimiento contrasta con el bloqueo, en septiembre de 2026, del agente Muse de Meta por parte de Amazon.

El Protocolo de Contexto de Modelos (MCP) para compras de Amazon es una integración de comercio agente a agente presentada el 21 de diciembre de 2026 que permite a un asistente de IA externo, empezando por Instinct, obtener recomendaciones de productos personalizadas de Alexa para compras, mientras el inicio de sesión en la cuenta y el pago se mantienen dentro de Amazon.

**También conocido como:** Protocolo de Contexto de Modelos para compras de Amazon, Alianza de Amazon con Instinct, MCP de Alexa para compras

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (solo Estados Unidos) [1]
- **Primer socio:** Instinct (iMessage y RCS) [1]
- **Base del protocolo:** MCP de compras (Protocolo de Contexto de Modelos) [1]
- **Cuenta requerida:** No para el descubrimiento; sí para el pago [1]
- **Gestor del pago:** Alexa para compras (aplicación o web de Amazon) [2]

## Datos básicos

- **Nombre de la integración:** MCP de compras de Amazon [1]
- **Operador:** Amazon (AI Commerce) [1]
- **Primer agente externo:** Instinct (fundador: Noah Shinn) [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **Canales:** iMessage y RCS (usuarios de Estados Unidos) [1]
- **Alcance del catálogo:** Cientos de millones de productos [1]
- **Destino del traspaso:** Alexa para compras (aplicación o web) [2]
- **Estándar base:** Protocolo de Contexto de Modelos (MCP) [6]

## Descripción general del MCP de compras de Amazon y lanzamiento con Instinct

El **21 de diciembre de 2026**, **Amazon** anunció una alianza con el asistente personal de IA **Instinct** (fundado por **Noah Shinn**), que marca su primer acuerdo divulgado para conectar un agente de IA externo con la tienda de Amazon mediante el **Protocolo de Contexto de Modelos (MCP) para compras de Amazon**.[1][2][3] **MCP** es un estándar abierto (mantenido bajo `modelcontextprotocol`, con revisiones de especificación como `2025-11-25`) diseñado para conectar modelos de IA con herramientas y fuentes de datos externas.[6][7][8]

Ed Banti, vicepresidente de AI Commerce en Amazon, dijo que la integración permite a los **usuarios de Instinct en Estados Unidos** que usan **iMessage y RCS** obtener recomendaciones personalizadas de **Alexa para compras** dentro del catálogo de Amazon, que incluye cientos de millones de artículos.[1][5]

## Flujo del MCP de compras de Amazon y modelo de traspaso

La integración separa el **descubrimiento de productos** del **pago**:[1][2]

| Etapa | Plataforma | ¿Necesita cuenta? |
| --- | --- | --- |
| Descubrimiento y filtrado | Instinct (iMessage / RCS) | No requiere configuración ni inicio de sesión en Amazon |
| Investigación detallada y carrito | Alexa para compras (aplicación o web de Amazon) | Opcional hasta la compra |
| Pago final | Aplicación o web de Amazon | Sí (inicio de sesión en la cuenta de Amazon) |

Amazon puso como ejemplos zapatillas para maratón o ingredientes para tarta de manzana filtrados por código postal. Explicó que Instinct recuerda las preferencias indicadas entre conversaciones, refina las opciones y envía a los usuarios un **enlace de traspaso** para continuar con **Alexa para compras** en el sitio web o la aplicación de Amazon, donde pueden revisar artículos complementarios y precios, y completar el pago de forma segura.[1][3]

## Contexto estratégico del MCP de compras de Amazon

TechCrunch y The Next Web describieron el modelo de Instinct como un enfoque de generación de clientes potenciales que permite a Amazon participar en el comercio agéntico **según sus propios términos**, sin ceder el control del pago ni las comisiones por transacción.[2][3] TechCrunch señaló que Amazon **bloqueó el agente de compras Muse de Meta** en su plataforma de comercio electrónico en **septiembre de 2026**, después de que Meta indicara que Muse podía cobrar un porcentaje de las transacciones habilitadas por el agente.[2][3]

Las condiciones comerciales entre Amazon e Instinct **no se divulgaron**.[2]

## Aspectos no confirmados del MCP de compras de Amazon

Al 22 de diciembre de 2026, las **condiciones financieras o de reparto de ingresos** del acuerdo con Instinct, las **especificaciones técnicas de la API o del esquema** del endpoint propietario del MCP de compras de Amazon, las **fechas de despliegue internacional** más allá de Estados Unidos y los **plazos para incorporar a otros agentes de IA externos** siguen sin divulgarse en las fuentes revisadas.[1][2]

## Preguntas frecuentes

### ¿Qué es el MCP de compras de Amazon?

Es la integración de comercio agente a agente de Amazon, basada en el concepto del Protocolo de Contexto de Modelos (MCP), que permite a asistentes de IA externos como Instinct solicitar recomendaciones de productos de Amazon personalizadas desde Alexa para compras. [1][3]

### ¿Pueden los usuarios comprar productos directamente dentro de Instinct?

No. Instinct se encarga del descubrimiento y las recomendaciones, y luego proporciona un enlace para continuar con Alexa para compras en la aplicación o el sitio web de Amazon y completar el pago. [1][2]

### ¿Los usuarios de Instinct necesitan vincular una cuenta de Amazon?

No se requiere cuenta ni configuración para descubrir recomendaciones de Amazon dentro de Instinct a través de iMessage o RCS, aunque sí es necesario iniciar sesión en una cuenta de Amazon para completar el pago. [1][2]

### ¿En qué se diferencia esto de la postura de Amazon frente al Muse de Meta?

TechCrunch informó de que Amazon bloqueó Muse de Meta en septiembre de 2026 por preocupaciones sobre agentes que se quedan con una parte de las transacciones, mientras que Instinct devuelve a los compradores a la aplicación o al sitio de Amazon para el pago. [2][3]

### ¿Dónde está disponible la integración de Amazon e Instinct?

En el lanzamiento, el 21 de diciembre de 2026, está disponible para todos los usuarios de Instinct en Estados Unidos a través de iMessage y RCS. [1][5]

## Frases citables

- El 21 de diciembre de 2026, Amazon se asoció con Instinct mediante el Protocolo de Contexto de Modelos (MCP) para compras de Amazon, con el fin de ofrecer recomendaciones de compra entre agentes. [1][3]
- La función está disponible para todos los usuarios de Instinct en Estados Unidos a través de iMessage y RCS, sin necesidad de vincular una cuenta de Amazon para el descubrimiento de productos. [1][5]
- Instinct no puede completar compras; los usuarios hacen clic en un enlace de traspaso a Alexa para compras, en la aplicación o el sitio web de Amazon, para pagar. [1][2]
- Las condiciones comerciales de la alianza entre Amazon e Instinct no se divulgaron. [2]
- Amazon bloqueó previamente el agente de compras Muse de Meta en su plataforma de comercio electrónico en septiembre de 2026. [2][3]

## Cronología

- 2026-09: Amazon bloquea el agente de compras Muse de Meta en su plataforma de comercio electrónico. [2]
- 2026-12-21: Amazon e Instinct lanzan en Estados Unidos recomendaciones de compra por iMessage y RCS, impulsadas por el MCP de compras y Alexa para compras. [1][2]

## Fuentes

1. Amazon and Instinct partner to make AI shopping easier. About Amazon. publicado 2026-12-21. https://www.aboutamazon.com/news/retail/amazon-instinct-alexa-for-shopping (consultado 2026-12-22; tier 3: official site)
2. AI agent Instinct now lets you browse Amazon, but you'll need to use Alexa to check out. TechCrunch. publicado 2026-12-21. https://techcrunch.com/2026/12/21/ai-agent-instinct-now-lets-you-browse-amazon-but-youll-need-to-use-alexa-to-check-out/ (consultado 2026-12-22; tier 2: academic or news)
3. Instinct partners with Amazon for AI shopping via Alexa for Shopping. The Next Web (TNW). publicado 2026-12-21. https://thenextweb.com/news/instinct-amazon-ai-agent-shopping-alexa-for-shopping (consultado 2026-12-22; tier 2: academic or news)
4. Amazon Brings Shopping Recommendations to Instinct's US Users. Unite.AI. https://www.unite.ai/amazon-brings-shopping-recommendations-to-instincts-us-users/ (consultado 2026-12-22; tier 2: academic or news)
5. 아마존, 외부 AI 에이전트에 문 열었다...인스팅트와 첫 협력. DigitalToday (디지털투데이). publicado 2026-12-22. https://www.digitaltoday.co.kr/news/articleView.html?idxno=724353 (consultado 2026-12-22; tier 2: academic or news)
6. Specification (2025-11-25) | Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/specification/2025-11-25 (consultado 2026-12-22; tier 2: academic or news)
7. What is the Model Context Protocol (MCP)?. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro (consultado 2026-12-22; tier 2: academic or news)
8. Model Context Protocol | GitHub. Model Context Protocol (GitHub). https://github.com/modelcontextprotocol (consultado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "MCP de compras de Amazon." Versión 377c98e7, 2026-12-22. https://mimirwiki.com/es/wiki/amazon-shopping-mcp
---

Canonical page: [https://mimirwiki.com/es/wiki/amazon-shopping-mcp](https://mimirwiki.com/es/wiki/amazon-shopping-mcp)
