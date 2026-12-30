---
title: "Amazon Bedrock Managed Agents for OpenAI"
subtitle: "AWS ejecuta el bucle de agente Codex de OpenAI (versión preliminar)"
canonical_url: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
language: es
page_class: entity
revision_sha256: 04775c8cfd5c13ae23af09a9833145a09002f8e9e8a436e4aec991bacbd2efb3
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai.md
  txt: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai.txt
  json: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai.json
  jsonld: https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-bedrock-managed-agents-openai
  ko: https://mimirwiki.com/ko/wiki/aws-bedrock-managed-agents-openai
  ja: https://mimirwiki.com/ja/wiki/aws-bedrock-managed-agents-openai
  zh: https://mimirwiki.com/zh/wiki/aws-bedrock-managed-agents-openai
  de: https://mimirwiki.com/de/wiki/aws-bedrock-managed-agents-openai
  fr: https://mimirwiki.com/fr/wiki/aws-bedrock-managed-agents-openai
  pt: https://mimirwiki.com/pt/wiki/aws-bedrock-managed-agents-openai
  ru: https://mimirwiki.com/ru/wiki/aws-bedrock-managed-agents-openai
  it: https://mimirwiki.com/it/wiki/aws-bedrock-managed-agents-openai
  hi: https://mimirwiki.com/hi/wiki/aws-bedrock-managed-agents-openai
  ar: https://mimirwiki.com/ar/wiki/aws-bedrock-managed-agents-openai
---

> Canonical page: [https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai)

# Amazon Bedrock Managed Agents for OpenAI

> Amazon Bedrock Managed Agents for OpenAI (BMA) es un servicio de AWS lanzado en versión preliminar el 28 de diciembre de 2026 que ejecuta el bucle de agente Codex de OpenAI sin tarifa independiente de BMA durante la versión preliminar. Los clientes pagan solo por la inferencia de modelos de OpenAI en Bedrock y los recursos de AWS que consumen sus agentes. El estado de la conversación y las llamadas al modelo permanecen dentro de Amazon Bedrock, mientras que los comandos y las herramientas se ejecutan en recursos de cómputo controlados por el cliente. Los desarrolladores se autentican con credenciales de AWS IAM y firma SigV4 en lugar de una clave de API de OpenAI.

Amazon Bedrock Managed Agents for OpenAI (BMA) es un servicio en la nube de AWS lanzado en versión preliminar el 28 de diciembre de 2026 que opera agentes de IA impulsados por OpenAI en Amazon Bedrock. Un agente de IA es un programa que decide su siguiente paso y ejecuta herramientas en un bucle hasta finalizar una tarea.

**También conocido como:** BMA, Bedrock Managed Agents OpenAI, Amazon Bedrock Managed Agents for OpenAI (BMA)

## Datos clave

- **Lanzamiento y estado:** Publicado en versión preliminar por AWS el 28 de diciembre de 2026 [1]
- **Motor gestionado:** Ejecuta el bucle de agente Codex de OpenAI mediante rutas de la API Agents de OpenAI [1]
- **Precios en versión preliminar:** Sin tarifa adicional de BMA; pago por el uso de modelos de OpenAI y recursos de AWS [2]
- **Autenticación:** Roles de AWS IAM y firma SigV4; no requiere clave de API de OpenAI [2]
- **Regiones compatibles:** us-east-1, us-east-2, us-west-2 y ap-south-1 (Mumbai) [2]
- **Límite de aislamiento en versión preliminar:** Sin aislamiento por usuario dentro de la misma cuenta y región de AWS [4]

## Datos básicos

- **Nombre del servicio:** Amazon Bedrock Managed Agents for OpenAI (BMA) [2]
- **Proveedor:** Amazon Web Services (AWS) con modelos y entorno de ejecución (harness) de terceros de OpenAI [2]
- **Estado de publicación:** Versión preliminar (lanzado el 28 de diciembre de 2026) [1]
- **Entorno de ejecución del agente:** Bucle de agente Codex de OpenAI [1]
- **Formato de API:** API Agents de OpenAI bajo /openai/v1/ [2]
- **Autenticación:** Credenciales de AWS IAM y Signature Version 4 (SigV4) [2]
- **Regiones en versión preliminar:** us-east-1, us-east-2, us-west-2, ap-south-1 [2]
- **Cargos en versión preliminar:** Sin tarifa adicional de BMA; cargos estándar de modelos de Bedrock y recursos de AWS [2]
- **Intercambio de datos con OpenAI:** Ninguno; los modelos de OpenAI se ejecutan dentro de Amazon Bedrock [4]
- **Borrado de sesiones:** Inaccesible de inmediato al eliminar; borrado definitivo en un plazo de 31 días [4]
- **Requisito para entorno autogestionado:** codex 0.154.0 o posterior (servidor exec) [3]
- **Repositorio de referencia:** github.com/openai-on-aws/bedrock-managed-agents [5]

## Qué hace Amazon Bedrock Managed Agents for OpenAI

Amazon Bedrock Managed Agents for OpenAI (BMA) es un servicio en la nube que AWS presentó en versión preliminar el 28 de diciembre de 2026.[1] Ejecuta agentes de IA basados en modelos de OpenAI, de modo que los equipos no tienen que programar su propio bucle de agente ni almacenar las conversaciones por su cuenta.[1][2]

BMA ejecuta el entorno de ejecución (harness) Codex de OpenAI detrás de puntos de enlace (endpoints) basados en la API Agents de OpenAI bajo /openai/v1/.[1][2] En el flujo de trabajo de ejemplo de AWS, un agente financiero coteja una factura de proveedor de 18.400 dólares con una orden de compra de 16.000 dólares por 400 brazos para monitor.[1] Cuando el agente detecta el sobrecargo de 2.400 dólares, aplica una retención de pago y notifica al personal.[1] AWS también publica plantillas de referencia funcionales y ejemplos en el repositorio de GitHub openai-on-aws/bedrock-managed-agents.[2][5]

Otros dos servicios de Bedrock tienen nombres similares. Claude Managed Agents for Amazon Bedrock, en versión preliminar desde el 1 de diciembre de 2026, ejecuta los modelos Claude de Anthropic.[6][8] Amazon Bedrock AgentCore puede ejecutar los comandos del agente y conectar sus herramientas.[1][2]

## Capacidades gestionadas por AWS dentro de BMA

AWS opera el bucle de agente, las llamadas al modelo y el historial de sesiones en Amazon Bedrock para que las aplicaciones de los clientes puedan centrarse en las herramientas y las reglas de negocio.[1][2] La siguiente tabla enumera las seis funciones principales que AWS gestiona dentro de BMA.[1]

| Capacidad | Qué gestiona BMA |
| --- | --- |
| Bucle de agente | Llama al modelo, ejecuta las herramientas solicitadas y devuelve los resultados hasta que finaliza la tarea |
| Almacenamiento de sesiones | Guarda el historial de conversación para que el trabajo pueda pausarse y reanudarse horas o días después |
| Compactación de contexto | Condensa las conversaciones en crecimiento para mantenerse dentro de la ventana de contexto del modelo |
| Orquestación de subagentes | Divide el trabajo independiente entre subagentes en paralelo cuando está habilitado |
| Coordinación de herramientas | Enruta las llamadas a herramientas hacia los recursos de cómputo del cliente, servidores MCP o AgentCore Gateway |
| Dirección en curso (steering) | Acepta nuevas instrucciones del usuario a mitad de turno o cancela una ejecución activa |

Los equipos pueden guardar configuraciones de agentes reutilizables en BMA o definir un agente en línea al abrir una sesión.[2] También se pueden adjuntar a cada agente instrucciones reutilizables denominadas habilidades (skills) y servidores de herramientas de Model Context Protocol (MCP).[1][2]

## Tres opciones para ejecutar comandos y herramientas

BMA ejecuta el modelo y el bucle de agente.[2] Los comandos y las herramientas locales se ejecutan en la propia cuenta de AWS del cliente o en una máquina bajo su control.[2] Los clientes eligen una de tres opciones.[1][2]

| Opción | Qué se prepara | Mejor opción para |
| --- | --- | --- |
| Ninguna (None) | Sin configuración de cómputo adicional | Tareas solo de conversación o únicamente con herramientas remotas |
| Autogestionada (Self-hosted) | Máquina, espacio de trabajo, red y servidor exec de Codex | Equipos que utilizan máquinas de desarrollador o contenedores existentes |
| AgentCore Runtime | Contenedor de AgentCore Runtime que ejecuta el servidor exec | Equipos que desean cómputo gestionado por AWS en su propia cuenta |

Al utilizar una máquina o un contenedor autogestionado, los clientes necesitan la versión 0.154.0 o posterior de codex, que proporciona el conector codex exec-server.[3] El servidor exec abre una conexión saliente hacia BMA y no acepta conexiones entrantes desde el servicio.[2]

## Seguridad, residencia de datos y límites de acceso en versión preliminar

Las aplicaciones se autentican en BMA con credenciales de roles de AWS IAM y firma Signature Version 4 (SigV4) en lugar de una clave de API de OpenAI.[1][2] Dado que AWS aloja los modelos de OpenAI dentro de Amazon Bedrock, BMA no envía datos de sesión ni instrucciones (prompts) a OpenAI.[4]

BMA almacena los elementos y eventos de la conversación cifrados en reposo dentro de la región de AWS de la sesión hasta que el cliente la elimina.[4] AWS cifra los registros almacenados con una clave propiedad de AWS de forma predeterminada y permite que las cuentas proporcionen en su lugar una clave de AWS KMS gestionada por el cliente.[1][4] Eliminar una sesión bloquea el acceso de inmediato; el borrado definitivo comienza a los 28 días y finaliza en un plazo de 31 días.[4] AWS CloudTrail registra automáticamente las llamadas a la API de administración de BMA, mientras que el registro de eventos de datos de sesión requiere un selector avanzado de eventos y genera cargos independientes por eventos de datos de CloudTrail.[1][4]

La versión preliminar tiene una limitación importante: BMA no separa a los usuarios dentro de una misma cuenta y región.[4] Cualquier persona con permisos de IAM para sesiones y agentes de BMA en ese ámbito puede ver, usar y eliminar todas las sesiones y los agentes guardados, incluidos los creados por otras personas.[4]

## Precios, regiones compatibles y requisitos previos

Durante la versión preliminar, AWS no cobra ninguna tarifa adicional por el propio BMA.[2] Los clientes pagan las tarifas estándar de Amazon Bedrock por la inferencia de modelos de OpenAI.[2][7] Las cuentas también pagan por los recursos de AWS que utilizan sus agentes, incluidos AgentCore Runtime, Amazon ECR, Amazon S3, CloudWatch Logs y redes.[2] AWS indica que los precios de BMA están sujetos a cambios en el lanzamiento de disponibilidad general.[2]

AWS ofrece la versión preliminar de BMA en cuatro regiones:[2]

- Este de EE. UU. (Norte de Virginia, us-east-1)[2]
- Este de EE. UU. (Ohio, us-east-2)[2]
- Oeste de EE. UU. (Oregón, us-west-2)[2]
- Asia-Pacífico (Mumbai, ap-south-1)[2]

La región Asia-Pacífico (Seúl) no figura en la lista de regiones de la versión preliminar.[2] Para comenzar se requiere una cuenta de AWS en una región compatible, acceso en Bedrock a los modelos de OpenAI y dos roles de IAM.[1][3] Los clientes identifican los modelos con un ID de perfil de inferencia con prefijo geográfico, como us.openai.gpt-5.4 (solo EE. UU.) o global.openai.gpt-5.6-luna (cualquier región comercial).[1][3] En la región de Mumbai, BMA solo acepta los prefijos de perfil de inferencia global e in.[3]

## Preguntas frecuentes

### ¿Qué es Amazon Bedrock Managed Agents for OpenAI?

Amazon Bedrock Managed Agents for OpenAI (BMA) es un servicio en versión preliminar de AWS lanzado el 28 de diciembre de 2026 que ejecuta el bucle de agente Codex de OpenAI en Amazon Bedrock. AWS gestiona el almacenamiento de conversaciones, el enrutamiento de herramientas y las llamadas al modelo, mientras que los comandos se ejecutan en recursos de cómputo controlados por el cliente. [1][2]

### ¿Cuánto cuesta Amazon Bedrock Managed Agents for OpenAI?

AWS no cobra una tarifa independiente por BMA durante el período de versión preliminar. Los clientes pagan por el uso de modelos de OpenAI a los precios de Amazon Bedrock más los recursos de AWS como AgentCore Runtime, S3, CloudWatch Logs y redes. AWS señala que los precios de BMA pueden cambiar en el lanzamiento de disponibilidad general. [2][7]

### ¿Necesito una clave de API de OpenAI para usar Amazon Bedrock Managed Agents?

No, los desarrolladores no necesitan una clave de API de OpenAI para usar BMA. Las aplicaciones firman las solicitudes con credenciales de roles de AWS IAM y SigV4, y AWS ejecuta los modelos de OpenAI dentro de Amazon Bedrock sin compartir datos de sesión con OpenAI. [2][4]

### ¿Dónde ejecuta los comandos y las herramientas Amazon Bedrock Managed Agents?

Los comandos y las herramientas locales se ejecutan fuera del bucle gestionado de Bedrock, en un entorno de ejecución controlado por el cliente. Los equipos pueden elegir ningún entorno local para tareas exclusivamente remotas, una máquina autogestionada con codex 0.154.0 o posterior, o un contenedor de Amazon Bedrock AgentCore Runtime. [1][2][3]

### ¿Está disponible de forma general Amazon Bedrock Managed Agents for OpenAI?

No, a diciembre de 2026 BMA se encuentra en versión preliminar y no en disponibilidad general. AWS ofrece la versión preliminar en cuatro regiones: Este de EE. UU. (Norte de Virginia, us-east-1), Este de EE. UU. (Ohio, us-east-2), Oeste de EE. UU. (Oregón, us-west-2) y Asia-Pacífico (Mumbai, ap-south-1), y Seúl no figura en la lista. [1][2]

### ¿En qué se diferencia Bedrock Managed Agents for OpenAI de Claude Managed Agents en Bedrock?

Amazon Bedrock Managed Agents for OpenAI ejecuta modelos de OpenAI con el bucle de agente Codex de OpenAI. Claude Managed Agents for Amazon Bedrock, en versión preliminar desde el 1 de diciembre de 2026, ejecuta los modelos Claude de Anthropic. [1][6][8]

## Frases citables

- AWS lanzó Amazon Bedrock Managed Agents for OpenAI (BMA) en versión preliminar el 28 de diciembre de 2026, ejecutando el bucle de agente Codex de OpenAI en Amazon Bedrock. [1]
- BMA expone puntos de enlace que siguen la API Agents de OpenAI bajo /openai/v1/ y autentica las llamadas con AWS IAM y SigV4 en lugar de una clave de API de OpenAI. [2]
- AWS no cobra una tarifa independiente por BMA durante la versión preliminar y factura a los clientes solo por la inferencia de modelos de OpenAI en Bedrock y por recursos de AWS como AgentCore Runtime, ECR, S3, CloudWatch Logs y redes. [2][7]
- La versión preliminar de BMA está disponible en cuatro regiones de AWS: us-east-1, us-east-2, us-west-2 y ap-south-1 (Mumbai). [2]
- BMA mantiene los datos de conversación cifrados en la región de AWS de la sesión sin enviarlos a OpenAI, vuelve inaccesibles de inmediato las sesiones eliminadas y completa el borrado en un plazo de 31 días. [4]
- En la versión preliminar, BMA no cuenta con aislamiento por usuario, lo que significa que cualquier persona con acceso de IAM a las sesiones y los agentes de BMA en la misma cuenta y región puede verlos, usarlos y eliminarlos todos. [4]
- BMA requiere ID de perfil de inferencia con prefijo geográfico (en Mumbai solo se aceptan los prefijos global. e in.) y exige codex 0.154.0 o posterior para entornos de ejecución autogestionados. [3]

## Cronología

- 2026-12-01: AWS anunció la versión preliminar de Claude Managed Agents for Amazon Bedrock, un servicio similar para los modelos Claude de Anthropic. [8]
- 2026-12-28: AWS lanzó Amazon Bedrock Managed Agents for OpenAI (BMA) en versión preliminar en cuatro regiones de AWS. [1][2]

## Fuentes

1. Introducing Amazon Bedrock Managed Agents for OpenAI (preview). AWS. publicado 2026-12-28. https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/ (consultado 2026-12-29; tier 3: official site)
2. Amazon Bedrock Managed Agents for OpenAI (BMA) (preview). AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html (consultado 2026-12-29; tier 3: official site)
3. Set up permissions and prerequisites. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.html (consultado 2026-12-29; tier 3: official site)
4. Security and IAM. AWS Documentation. https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html (consultado 2026-12-29; tier 3: official site)
5. openai-on-aws/bedrock-managed-agents. GitHub. https://github.com/openai-on-aws/bedrock-managed-agents (consultado 2026-12-29; tier 3: official site)
6. Introducing Claude Managed Agents for Amazon Bedrock (preview). AWS. publicado 2026-12-11. https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/ (consultado 2026-12-29; tier 3: official site)
7. Amazon Bedrock pricing. AWS. https://aws.amazon.com/bedrock/pricing/ (consultado 2026-12-29; tier 3: official site)
8. Claude Managed Agents for Amazon Bedrock is now available in preview. Amazon Web Services (AWS). publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (consultado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Bedrock Managed Agents for OpenAI." Versión 04775c8c, 2026-12-29. https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai
---

Canonical page: [https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai](https://mimirwiki.com/es/wiki/aws-bedrock-managed-agents-openai)
