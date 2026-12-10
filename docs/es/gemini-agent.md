---
title: "Agente Gemini"
subtitle: "Agente de IA empresarial de Google para tareas multipaso entre aplicaciones y agentes colaboradores especializados"
canonical_url: https://mimirwiki.com/es/wiki/gemini-agent
language: es
page_class: entity
revision_sha256: 9ec777f4001cc04d58c05687594cb4ebcc42200c7dbcb2d3fe58ac84834bd7aa
date_modified: 2026-12-10
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gemini-agent.md
  txt: https://mimirwiki.com/es/wiki/gemini-agent.txt
  json: https://mimirwiki.com/es/wiki/gemini-agent.json
  jsonld: https://mimirwiki.com/es/wiki/gemini-agent.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-agent
  ko: https://mimirwiki.com/ko/wiki/gemini-agent
  ja: https://mimirwiki.com/ja/wiki/gemini-agent
  zh: https://mimirwiki.com/zh/wiki/gemini-agent
  de: https://mimirwiki.com/de/wiki/gemini-agent
  fr: https://mimirwiki.com/fr/wiki/gemini-agent
  pt: https://mimirwiki.com/pt/wiki/gemini-agent
  ru: https://mimirwiki.com/ru/wiki/gemini-agent
  it: https://mimirwiki.com/it/wiki/gemini-agent
  hi: https://mimirwiki.com/hi/wiki/gemini-agent
  ar: https://mimirwiki.com/ar/wiki/gemini-agent
---

> Canonical page: [https://mimirwiki.com/es/wiki/gemini-agent](https://mimirwiki.com/es/wiki/gemini-agent)

# Agente Gemini

> El agente Gemini es el agente de IA laboral de Google que ejecuta tareas multipaso en Google Workspace y herramientas empresariales conectadas mediante ejecución persistente en la nube y memoria compartida. Anunciado en octubre de 2026 y ampliado a nivel global el 9 de diciembre de 2026, está optimizado para Gemini 4 Neon, admite minis personales y de equipo, y permite a los administradores activar modelos de Anthropic Claude y modelos de OpenAI en versión preliminar.

El agente Gemini es un agente de inteligencia artificial empresarial desarrollado por Google que conecta datos y herramientas corporativas para ejecutar flujos de trabajo de varios pasos en Google Workspace y aplicaciones de terceros. Presentado el 8 de octubre de 2026, inició su expansión global el 9 de diciembre de 2026 junto con agentes especializados llamados minis y una consola de administración unificada.

**También conocido como:** Gemini agent for business, Gemini Minis

## Datos clave

- **Desarrollador:** Google (Google Cloud y Workspace) [1]
- **Anuncio inicial:** 2026-10-08 (Gemini at Work) [4]
- **Expansión global:** 2026-12-09 (despliegue gradual) (al 2026-12-09) [1]
- **Modelo principal:** Optimizado para Gemini 4 Neon (al 2026-12-09) [3]
- **Consola de administración:** gemini.admin.google.com (al 2026-12-09) [2]

## Datos básicos

- **Desarrollador:** Google [1]
- **Anuncio inicial:** 2026-10-08 [4]
- **Inicio del despliegue global:** 2026-12-09 (al 2026-12-09) [1]
- **Agentes especializados:** Minis personales y minis de equipo (versión preliminar) (al 2026-12-09) [2]
- **Modelos compatibles:** Familia Gemini 4; Claude 5.5 opcional; OpenAI en versión preliminar (al 2026-12-09) [3]
- **Estándar de integración:** Conectores nativos y Model Context Protocol (MCP) [3]
- **Entorno de ejecución:** microVMs de Agent Compute Engine (sandboxes aislados) [6]
- **Directorios de identidad:** Google Cloud Identity, Microsoft Entra ID, Okta (al 2026-12-09) [3]
- **Consola de administración:** gemini.admin.google.com (al 2026-12-09) [2]

## Descripción general e historial de despliegue del agente Gemini

El agente Gemini es un agente de IA para el trabajo presentado por el CEO de Google Cloud, Thomas Kurian, en Gemini at Work el 8 de octubre de 2026 para ejecutar trabajo de conocimiento en varios pasos, análisis de datos, generación multimedia y programación a partir de objetivos de alto nivel.[4] A diferencia de las herramientas de chat de un solo turno, el agente Gemini se ejecuta de forma persistente en la nube en web, dispositivos móviles (iOS y Android), CLI y aplicaciones integradas, manteniendo memoria de sesión, semántica, procedimental y episódica entre dispositivos.[3][4]

El 9 de diciembre de 2026, el CEO de Google y Alphabet, Sundar Pichai, junto con Google Cloud y Google Workspace anunciaron una expansión global gradual del agente Gemini junto con agentes especializados llamados minis y una consola de administración unificada.[1][2][3] La cobertura independiente de The Verge confirmó el despliegue gradual de las integraciones con Workspace, las opciones multimodelo y los minis de equipo en versión preliminar.[7] A partir del 9 de diciembre de 2026, el despliegue comenzó para nuevos clientes de autoservicio de Google Workspace Business Standard y Business Plus (tanto dentro de las aplicaciones de Workspace como en la experiencia independiente web y móvil) y para clientes de Business Starter (solo en la experiencia independiente web y móvil).[2] Los clientes existentes de planes Business y Enterprise elegibles se incorporarán progresivamente durante las semanas siguientes, mientras que Enterprise Starter, Google Workspace for Education y las cuentas personales de Google One quedan excluidos del despliegue inicial; las fechas exactas de acceso por organización y la disponibilidad regional final no se han divulgado.[2]

## Integración en Google Workspace y minis

El agente Gemini opera directamente dentro de las aplicaciones de Google Workspace, incluidas Gmail, Google Chat, Docs, Sheets, Slides, Drive y Calendar.[2][3] En el AI Inbox de Gmail, los usuarios pueden delegar tareas multipaso con un solo clic, como extraer cronogramas desde Drive para redactar respuestas o consolidar hilos de proveedores en hojas de seguimiento de Sheets, mientras las puertas de confirmación con supervisión humana pausan el proceso antes de enviar mensajes externos o invitaciones de calendario.[2]

Para separar el contexto privado del usuario de los flujos de trabajo compartidos del equipo, Google introdujo un modelo de doble agente con agentes especializados llamados minis.[2][3] Los minis personales actúan como extensiones privadas del agente Gemini de un usuario individual bajo sus permisos existentes y no pueden enviar comunicaciones externas sin aprobación explícita.[2][3] Los minis de equipo funcionan como agentes colaboradores con una cuenta dedicada de Workspace, dirección de correo (`name@agents.yourcompany.com`), almacenamiento en Drive, Calendar y computadora en la nube; comienzan sin acceso a datos privados y solo ven carpetas, hilos o espacios de Chat compartidos explícitamente con ellos.[2][3] En Google Chat y Google Docs, los colegas pueden hacer `@mention` a un mini de equipo para clasificar incidencias o proponer ediciones con control de cambios en el historial de versiones bajo su propia identidad verificada.[2] El despliegue preliminar comenzó con los minis de equipo, mientras que los minis personales y la colaboración multiusuario para minis de equipo en Chat, Docs y correo electrónico están programados para fases posteriores.[2]

## Elección de modelos y fundamentación en datos empresariales

El agente Gemini está optimizado para Gemini 4 Neon y enruta dinámicamente entre Gemini 4 Argon y Gemini 4 Hydrogen según la complejidad de la tarea y las necesidades de latencia.[3] Google también admite modelos fundacionales de terceros dentro del mismo perímetro de seguridad mediante activación opcional por parte del administrador: desde el 9 de diciembre de 2026, los administradores pueden habilitar [Claude](https://mimirwiki.com/es/wiki/claude) Opus 5.5 y Claude Sonnet 5.5 de Anthropic en Google Cloud, y los modelos de OpenAI están programados para entrar en versión preliminar la semana siguiente.[1][3][7]

Para acceder a datos empresariales sin copiar tablas, el agente Gemini se conecta a Agentic Data Cloud de Google, que incluye Knowledge Catalog (habilitado de forma predeterminada en versión preliminar para definiciones semánticas de negocio y control de acceso) y Borderless Lakehouse para consultas directas en BigQuery, bases de datos operativas, AWS, Azure, Databricks y Snowflake.[3] Google informó en sus propias pruebas comparativas que fundamentar los agentes en Knowledge Catalog generó una precisión casi 4 veces mayor, hasta un 33% menos de latencia y hasta un 75% menos de tokens.[1][3] Mediante conectores nativos y el protocolo abierto [Model Context Protocol](https://mimirwiki.com/es/wiki/model-context-protocol) (MCP), el agente Gemini se integra con más de 20 socios validados de lanzamiento, incluidos Salesforce (con Slack y Tableau), Jira, Microsoft 365, ServiceNow, GitHub y Workday.[2][3]

## Infraestructura de cómputo y gobernanza empresarial

El agente Gemini ejecuta tareas dentro de sandboxes microVM efímeros aislados por hardware e impulsados por Agent Compute Engine, presentado por Google Cloud el 22 de octubre de 2026.[3][6] En funcionamiento sobre la unidad de procesamiento de infraestructura (IPU) de descarga Titanium de Google, cada microVM utiliza memoria compartida con copia en escritura, puntos de control y restauración rápidos para pausas inactivas, persistencia dedicada en Hyperdisk e identidad de agente (Agent Identity) basada en SPIFFE y verificada criptográficamente, con credenciales de servicio inyectadas fuera del sandbox.[6]

Para la supervisión a nivel organizacional, Google lanzó una consola de administración unificada (`gemini.admin.google.com`) el 9 de diciembre de 2026, que permite a los equipos de TI y seguridad gestionar agentes, responsables humanos designados, conectores, habilidades, disponibilidad de modelos, reglas de cumplimiento y límites de gasto en tiempo real.[2][3][5] El tráfico saliente hacia herramientas pasa por Agent Gateway con inspección de Model Armor frente a inyección de prompts y filtración de datos, mientras cada llamada a herramientas queda registrada en pistas de auditoría inmutables.[3][6] Google afirma que los prompts, datos y contextos de Workspace y entornos empresariales no se utilizan para entrenar modelos fundacionales de Gemini sin permiso explícito, y la creación de minis de equipo está deshabilitada de forma predeterminada para organizaciones empresariales hasta que los administradores la activen.[2][3]

## Preguntas frecuentes

### ¿Qué es el agente Gemini?

El agente Gemini es el agente de IA empresarial de Google que se conecta a Google Workspace, bases de datos corporativas y herramientas de terceros para completar tareas de varios pasos en la nube. Fue anunciado el 8 de octubre de 2026 e inició una expansión global gradual el 9 de diciembre de 2026. [1][3][4]

### ¿En qué se diferencian los minis personales de los minis de equipo?

Los minis personales se ejecutan bajo la identidad y los permisos de Workspace de un usuario individual para tareas privadas y requieren aprobación del usuario para comunicaciones externas. Los minis de equipo reciben su propia cuenta verificada de Workspace y dirección de correo (`name@agents.yourcompany.com`), comienzan sin acceso a datos privados y solo acceden a archivos y espacios compartidos explícitamente con ellos. [2][3]

### ¿Puede el agente Gemini usar modelos de Anthropic o OpenAI?

Sí. Aunque está optimizado para Gemini 4 Neon con enrutamiento dinámico entre los modelos Gemini 4, los administradores pueden optar por habilitar Anthropic Claude Opus 5.5 y Claude Sonnet 5.5 desde el 9 de diciembre de 2026, y los modelos de OpenAI entran en versión preliminar la semana siguiente. [1][3][7]

### ¿Qué planes de Google Workspace reciben el despliegue inicial de diciembre de 2026?

A partir del 9 de diciembre de 2026, el despliegue comenzó para nuevos clientes de autoservicio de Business Standard y Business Plus (en aplicaciones y versión independiente) y para clientes de Business Starter (solo web y móvil independiente). Los planes Business y Enterprise elegibles existentes se incorporan en las semanas siguientes, mientras que Enterprise Starter, Education y las cuentas personales de Google One quedan excluidos inicialmente. [2]

### ¿Cómo protege y gobierna Google el agente Gemini?

Las tareas se ejecutan en microVMs efímeros aislados por hardware de Agent Compute Engine con Agent Identity criptográfica, inspección de firewall de Agent Gateway, defensas contra inyección de prompts de Model Armor y controles centralizados en gemini.admin.google.com. Google afirma que los datos empresariales de Workspace no se usan para entrenar modelos fundacionales sin permiso. [2][3][6]

## Frases citables

- Google Cloud presentó por primera vez el agente Gemini como un agente de IA universal para el trabajo el 8 de octubre de 2026 en Gemini at Work. [4]
- El 9 de diciembre de 2026, Google inició una expansión global gradual del agente Gemini dentro de Google Workspace junto con agentes especializados llamados minis y la consola de administración gemini.admin.google.com. [1][2][3]
- Los minis de equipo reciben una cuenta dedicada de Workspace y una dirección de correo (`name@agents.yourcompany.com`) sin acceso predeterminado a los datos privados de los usuarios. [2][3]
- Desde el 9 de diciembre de 2026, los administradores del agente Gemini pueden habilitar Anthropic Claude Opus 5.5 y Claude Sonnet 5.5 en Google Cloud, con los modelos de OpenAI programados para vista previa la semana siguiente. [1][3][7]
- La disponibilidad inicial del 9 de diciembre de 2026 cubre a nuevos clientes de autoservicio de Workspace Business Standard, Business Plus y Business Starter (solo versión independiente), excluyendo Enterprise Starter, Education y cuentas personales de Google One. [2]
- El agente Gemini ejecuta tareas en microVMs efímeros aislados por hardware respaldados por Agent Compute Engine, Agent Gateway y Model Armor de Google Cloud. [3][6]

## Cronología

- 2026-10-08: El CEO de Google Cloud, Thomas Kurian, presenta el agente Gemini para el trabajo en Gemini at Work 2026. [4]
- 2026-10-15: Google Cloud detalla flujos de trabajo para startups, conectividad MCP y límites de gasto en tiempo real de Cloud Billing para el agente Gemini. [5]
- 2026-10-22: Google Cloud presenta las microVMs de Agent Compute Engine y la gobernanza ampliada de Agent Gateway que respaldan al agente Gemini. [6]
- 2026-12-09: Google anuncia la expansión global gradual del agente Gemini en Google Workspace, el despliegue preliminar de minis de equipo, la activación multimodelo y la consola de administración unificada. [1][2][3][7]

## Fuentes

1. Gemini agent for business expands globally. Google. publicado 2026-12-09. https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/ (consultado 2026-12-10; tier 3: official site)
2. New Gemini agent integrated in Google Workspace apps | Google Workspace Blog. Google Workspace. publicado 2026-12-09. https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace (consultado 2026-12-10; tier 3: official site)
3. Whats new with the Gemini agent | Google Cloud Blog. Google Cloud. publicado 2026-12-09. https://cloud.google.com/blog/products/ai-machine-learning/whats-new-gemini-agent (consultado 2026-12-10; tier 3: official site)
4. Gemini at Work 2026: Introducing Gemini agent | Google Cloud Blog. Google Cloud. publicado 2026-10-08. https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026 (consultado 2026-12-10; tier 3: official site)
5. What the Gemini agent means for startups | Google Cloud Blog. Google Cloud. publicado 2026-10-15. https://cloud.google.com/blog/topics/startups/what-the-gemini-agent-means-for-startups (consultado 2026-12-10; tier 3: official site)
6. Introducing Agent Compute Engine and expanding agent governance | Google Cloud Blog. Google Cloud. publicado 2026-10-22. https://cloud.google.com/blog/topics/ai-infrastructure/introducing-agent-compute-engine-and-expanded-agent-governance (consultado 2026-12-10; tier 3: official site)
7. Google is rolling out its Gemini AI agent for work | The Verge. The Verge. publicado 2026-12-09. https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis (consultado 2026-12-10; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Agente Gemini." Versión 9ec777f4, 2026-12-10. https://mimirwiki.com/es/wiki/gemini-agent
---

Canonical page: [https://mimirwiki.com/es/wiki/gemini-agent](https://mimirwiki.com/es/wiki/gemini-agent)
