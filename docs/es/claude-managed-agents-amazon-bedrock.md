---
title: "Claude Managed Agents para Amazon Bedrock"
subtitle: "Servicio en vista previa de Amazon Bedrock que gestiona bucles, sesiones y ejecución de herramientas en cuentas de clientes para agentes de Claude"
canonical_url: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
language: es
page_class: entity
revision_sha256: 14cf3897091445e581856b4833dcf41ad55322a7f07e6eb193b309ad063f8a92
date_modified: 2026-12-12
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock.md
  txt: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock.txt
  json: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock.json
  jsonld: https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-managed-agents-amazon-bedrock
  ko: https://mimirwiki.com/ko/wiki/claude-managed-agents-amazon-bedrock
  ja: https://mimirwiki.com/ja/wiki/claude-managed-agents-amazon-bedrock
  zh: https://mimirwiki.com/zh/wiki/claude-managed-agents-amazon-bedrock
  de: https://mimirwiki.com/de/wiki/claude-managed-agents-amazon-bedrock
  fr: https://mimirwiki.com/fr/wiki/claude-managed-agents-amazon-bedrock
  pt: https://mimirwiki.com/pt/wiki/claude-managed-agents-amazon-bedrock
  ru: https://mimirwiki.com/ru/wiki/claude-managed-agents-amazon-bedrock
  it: https://mimirwiki.com/it/wiki/claude-managed-agents-amazon-bedrock
  hi: https://mimirwiki.com/hi/wiki/claude-managed-agents-amazon-bedrock
  ar: https://mimirwiki.com/ar/wiki/claude-managed-agents-amazon-bedrock
---

> Canonical page: [https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock)

# Claude Managed Agents para Amazon Bedrock

> Anunciado en vista previa el 1 de diciembre de 2026 y detallado por AWS el 11 de diciembre, Claude Managed Agents para Amazon Bedrock ejecuta un entorno de agentes optimizado para Claude y un ciclo de vida de sesiones en 14 regiones de AWS en Norteamérica, Sudamérica, Europa y Asia-Pacífico. Mientras que Amazon Bedrock orquesta los turnos, reintentos, almacenes de memoria y flujos de eventos, las herramientas integradas como bash y las herramientas de archivos se ejecutan dentro de un ejecutor de herramientas en la cuenta de AWS del cliente (a través de AgentCore Runtime o autohospedado) utilizando roles de IAM, Amazon S3 y AgentCore Gateways.

Claude Managed Agents para Amazon Bedrock es un servicio en vista previa pública de Amazon Web Services (AWS) y Anthropic que gestiona el bucle de agentes, las sesiones, los eventos y las llamadas a modelos para agentes autónomos basados en Claude dentro de Amazon Bedrock, mientras ejecuta herramientas integradas en un ejecutor de herramientas controlado por el cliente.

**También conocido como:** Claude Managed Agents en Bedrock, Bedrock Claude Managed Agents

## Datos clave

- **Proveedores:** Amazon Web Services (AWS) y Anthropic [1]
- **Lanzamiento de vista previa:** 1 de diciembre de 2026 (vista previa pública) [1]
- **Regiones compatibles:** 14 regiones de AWS en 4 continentes (al 2026-12-12) [5]
- **Ejecución de herramientas:** AgentCore Runtime o ejecutor autohospedado [7]
- **Fase de lanzamiento:** Vista previa pública (fecha de disponibilidad general por anunciar) (al 2026-12-12) [5]

## Datos básicos

- **Nombre del servicio:** Claude Managed Agents para Amazon Bedrock [1]
- **Plataforma:** Amazon Bedrock (AWS) [1]
- **Socio de modelos:** Anthropic (Claude) [3]
- **Anuncio de vista previa:** 1 de diciembre de 2026 [1]
- **Cobertura regional:** 14 regiones de AWS (vista previa) [5]
- **Estados de sesión:** inactivo (idle), en ejecución (running), terminado (terminated) [6]

## Arquitectura y modelo de ejecución

AWS anunció Claude Managed Agents para Amazon Bedrock en vista previa pública el 1 de diciembre de 2026, seguido de una descripción general del producto por parte de Anthropic el 2 de diciembre y una publicación de blog sobre arquitectura técnica de AWS el 11 de diciembre.[1][2][3] El servicio proporciona API componibles y un entorno de agentes optimizado específicamente para los modelos Claude, gestionando llamadas a herramientas, control de contexto, reintentos, llamadas de coordinador a subagente y almacenes de memoria persistente dentro de la infraestructura de AWS.[3][4][5]

En el modelo de implementación de Bedrock, Amazon Bedrock ejecuta el bucle de agentes y las invocaciones de modelos, mientras que las herramientas integradas como bash y las herramientas de archivos se ejecutan dentro de un ejecutor de herramientas en la propia cuenta de AWS del cliente.[7] Los clientes pueden implementar el ejecutor de herramientas como un contenedor por sesión en Amazon Bedrock AgentCore Runtime (respaldado por un repositorio de Amazon ECR llamado cma-tool-runner) o conectar un ejecutor de herramientas autohospedado en sus propias máquinas.[5][7] Los recursos de IAM requeridos incluyen ClaudeManagedAgentsSessionRole, CmaToolRunnerRuntimeRole (o CmaSelfHostedToolRunnerRole) y una directiva ClaudeManagedAgentsCaller.[7]

## Sesiones, eventos y disponibilidad regional

Cada sesión representa una conversación con un agente que persiste el estado entre turnos hasta que se archiva o elimina.[6] Una sesión transita entre tres estados: inactivo (idle, esperando la entrada del usuario, la aprobación de llamadas a herramientas o resultados de herramientas personalizadas), en ejecución (running, ejecutando activamente un turno o herramienta integrada) y terminado (terminated, finalizado por archivo o fallo, sin aceptar más eventos).[6] Cuando finaliza un turno, un evento session.status_idle informa stop_reason.type como end_turn, requires_action o retries_exhausted, con los rechazos del modelo reflejados en stop_details.[6]

Durante la vista previa, Claude Managed Agents para Amazon Bedrock está disponible en 14 regiones de AWS: Este de EE. UU. (N. Virginia), Este de EE. UU. (Ohio), Oeste de EE. UU. (Oregón), Canadá (Central), Sudamérica (São Paulo), Europa (Fráncfort), Europa (Irlanda), Europa (Londres), Europa (Estocolmo), Asia-Pacífico (Mumbai), Asia-Pacífico (Seúl), Asia-Pacífico (Singapur), Asia-Pacífico (Sídney) y Asia-Pacífico (Tokio).[5]

## Límites de la vista previa y elementos no confirmados

La documentación de AWS define varios límites en la vista previa en comparación con la API independiente de Anthropic.[5] Los modelos deben especificarse mediante el ID de perfil de inferencia de Amazon Bedrock (por ejemplo, us.anthropic.claude-sonnet-5-5), se rechazan los nombres simples de los modelos Claude y inference_geo no se puede configurar directamente.[5] Las herramientas integradas web_fetch y web_search no están disponibles (la búsqueda web se enruta a través de una AgentCore Gateway), los servidores MCP deben conectarse mediante AgentCore Gateways, y no existen API de entornos, API de habilidades de Anthropic, API de archivos ni API de bóvedas (vaults); los clientes montan carpetas y archivos de Amazon S3 en el tiempo de ejecución y obtienen credenciales de corta duración desde AWS Secrets Manager.[5]

Dentro de un proyecto, no existe un aislamiento integrado por usuario más allá de los permisos de IAM en el proyecto, y la identidad de usuario final JWT/on-behalf-of está restringida a la vista previa privada.[5] A fecha de 12 de diciembre de 2026, la fecha de disponibilidad general (GA), los cambios en los precios o en los acuerdos de nivel de servicio (SLA) posteriores a la vista previa y las pruebas comparativas independientes a escala de producción siguen sin confirmarse.[1][5]

## Requisitos previos de la cuenta y roles de IAM

AWS proporciona flujos de trabajo en la consola y una plantilla de AWS CloudFormation para aprovisionar los requisitos previos de IAM y de tiempo de ejecución en la cuenta de un cliente.[7] La ejecución de herramientas administradas utiliza ClaudeManagedAgentsSessionRole (asumido por el servicio como execution_identity del agente), CmaToolRunnerRuntimeRole para el contenedor de AgentCore, un repositorio de Amazon ECR llamado cma-tool-runner, un AgentCore Runtime llamado cma_tool_runner y la directiva ClaudeManagedAgentsCaller.[7]

Los clientes que ejecutan herramientas estrictamente en sus propias máquinas pueden omitir el repositorio de ECR y el AgentCore Runtime y aprovisionar en su lugar CmaSelfHostedToolRunnerRole junto con el rol de sesión y la directiva de llamadas, mientras que la directiva de llamadas deniega explícitamente bedrock:CreateAnthropicSessionConnection para que los llamadores de la aplicación no puedan conectar un ejecutor de herramientas directamente.[7]

## Preguntas frecuentes

### ¿Qué gestiona Claude Managed Agents para Amazon Bedrock?

Amazon Bedrock gestiona el bucle de agentes optimizado para Claude, las sesiones, los eventos, los reintentos, los almacenes de memoria y las llamadas a modelos, mientras que las herramientas integradas como bash y las herramientas de archivos se ejecutan en un ejecutor de herramientas dentro de la cuenta de AWS del cliente o en una máquina autohospedada. [3][4][7]

### ¿Qué regiones de AWS admiten la vista previa?

La vista previa está disponible en 14 regiones de AWS: N. Virginia, Ohio, Oregón, Canadá (Central), São Paulo, Fráncfort, Irlanda, Londres, Estocolmo, Mumbai, Seúl, Singapur, Sídney y Tokio. [5]

### ¿Cuáles son las principales limitaciones de la vista previa en comparación con las API independientes de Anthropic?

Los modelos deben usar IDs de perfiles de inferencia de Bedrock, las funciones web_fetch y web_search integradas no están disponibles (en su lugar se usa AgentCore Gateway), los servidores MCP requieren AgentCore Gateways, y los archivos y credenciales utilizan Amazon S3 y AWS Secrets Manager en lugar de las API de archivos o bóvedas de Anthropic. [5]

### ¿Cómo informa una sesión su estado de ejecución?

Las sesiones pasan por los estados inactivo, en ejecución y terminado; cuando un turno se detiene, el evento session.status_idle informa stop_reason.type como end_turn, requires_action o retries_exhausted. [6]

## Frases citables

- AWS anunció Claude Managed Agents para Amazon Bedrock en vista previa pública el 1 de diciembre de 2026 y publicó su guía detallada de arquitectura técnica el 11 de diciembre de 2026. [1][2][3]
- La vista previa está disponible en 14 regiones de AWS en Norteamérica, Sudamérica, Europa y Asia-Pacífico, incluyendo Asia-Pacífico (Seúl). [5]
- Amazon Bedrock ejecuta el bucle de agentes y las llamadas a modelos, mientras que las herramientas integradas se ejecutan en el ejecutor de herramientas de la cuenta del cliente en AgentCore Runtime o en máquinas autohospedadas bajo roles de IAM. [4][5][7]
- Los límites de la vista previa requieren IDs de perfiles de inferencia de Bedrock, enrutan las búsquedas web y MCP a través de AgentCore Gateways, reemplazan las API de archivos y bóvedas de Anthropic con Amazon S3 y AWS Secrets Manager, y restringen la identidad JWT a la vista previa privada. [5]

## Cronología

- 2026-12-01: AWS anuncia la vista previa pública de Claude Managed Agents para Amazon Bedrock. [1]
- 2026-12-02: Anthropic publica su descripción general de producto de Claude Managed Agents para Amazon Bedrock junto con Claude Platform en AWS. [3]
- 2026-12-11: AWS publica un análisis detallado en su blog de aprendizaje automático sobre la arquitectura de la vista previa, las sesiones y el ejecutor de herramientas en la cuenta del cliente. [2]

## Fuentes

1. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS What's New). publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (consultado 2026-12-12; tier 3: official site)
2. Introducing Claude Managed Agents for Amazon Bedrock (preview). Amazon Web Services (AWS Machine Learning Blog). publicado 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (consultado 2026-12-12; tier 3: official site)
3. Claude Managed Agents for Amazon Bedrock. Anthropic (Claude). publicado 2026-12-02. https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock (consultado 2026-12-12; tier 3: official site)
4. Claude Managed Agents for Amazon Bedrock (User Guide). Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html (consultado 2026-12-12; tier 3: official site)
5. Preview scope and limitations for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html (consultado 2026-12-12; tier 3: official site)
6. Work with Claude Managed Agents sessions, events, and results. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-sessions.html (consultado 2026-12-12; tier 3: official site)
7. Set up permissions and prerequisites for Claude Managed Agents. Amazon Web Services Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-account-setup.html (consultado 2026-12-12; tier 3: official site)

## Citar esta página

Mimirwiki. "Claude Managed Agents para Amazon Bedrock." Versión 14cf3897, 2026-12-12. https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock
---

Canonical page: [https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock](https://mimirwiki.com/es/wiki/claude-managed-agents-amazon-bedrock)
