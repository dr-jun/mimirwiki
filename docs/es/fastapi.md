---
title: "FastAPI"
subtitle: "Marco de Python para API web, con soporte de MCP desde la versión 0.169.0"
canonical_url: https://mimirwiki.com/es/wiki/fastapi
language: es
page_class: entity
revision_sha256: b73d88849dc3c68acefd02152f43c164a6db871f29cca2ecf77088a9912a8f35
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/es/wiki/fastapi.md
  txt: https://mimirwiki.com/es/wiki/fastapi.txt
  json: https://mimirwiki.com/es/wiki/fastapi.json
  jsonld: https://mimirwiki.com/es/wiki/fastapi.jsonld
translations:
  en: https://mimirwiki.com/wiki/fastapi
  ko: https://mimirwiki.com/ko/wiki/fastapi
  ja: https://mimirwiki.com/ja/wiki/fastapi
  zh: https://mimirwiki.com/zh/wiki/fastapi
  de: https://mimirwiki.com/de/wiki/fastapi
  fr: https://mimirwiki.com/fr/wiki/fastapi
  pt: https://mimirwiki.com/pt/wiki/fastapi
  ru: https://mimirwiki.com/ru/wiki/fastapi
  it: https://mimirwiki.com/it/wiki/fastapi
  hi: https://mimirwiki.com/hi/wiki/fastapi
  ar: https://mimirwiki.com/ar/wiki/fastapi
---

> Canonical page: [https://mimirwiki.com/es/wiki/fastapi](https://mimirwiki.com/es/wiki/fastapi)

# FastAPI

> FastAPI es un marco de trabajo gratuito y de código abierto en Python para crear API web, la parte de un servicio en línea a la que otros programas llaman. La última versión es la 0.170.1, lanzada el 28 de diciembre de 2026, y requiere Python 3.11 o superior. Desde la versión 0.169.0, FastAPI también puede ejecutar un servidor MCP para que asistentes de IA como ChatGPT y Claude llamen a sus funciones. Las verificaciones de inicio de sesión escritas para la API web no protegen esas herramientas MCP, las cuales requieren su propia autenticación. En una encuesta de 2024, el 38% de los desarrolladores de Python indicó que usaba FastAPI, superando a Django (35%) y Flask (34%).

FastAPI es un marco de trabajo gratuito y de código abierto para crear API web en el lenguaje de programación Python. Una API web es la parte de un servicio en línea a la que otros programas llaman para solicitar datos o acciones. Sebastián Ramírez creó FastAPI, y su primera versión se publicó el 8 de diciembre de 2018. Desde la versión 0.169.0, lanzada el 27 de diciembre de 2026, FastAPI también puede ofrecer funciones de Python a asistentes de IA mediante el protocolo de contexto de modelo (Model Context Protocol, MCP).

**También conocido como:** Marco de trabajo FastAPI, fastapi (paquete de Python)

## Datos clave

- **Licencia:** MIT, de uso gratuito (al 2026-12-29) [4]
- **Primera versión:** 0.1.0, 8 de diciembre de 2018 (al 2026-12-29) [5]
- **Última versión:** 0.170.1, 28 de diciembre de 2026 (al 2026-12-29) [2]
- **Soporte para MCP:** Integrado desde la versión 0.169.0, 27 de diciembre de 2026 (al 2026-12-29) [1]
- **Versión de Python requerida:** 3.11 o superior (al 2026-12-29) [6]
- **Usado por:** 38% de los desarrolladores de Python en una encuesta de 2024 (al 2026-12-29) [7]

## Datos básicos

- **Nombre:** FastAPI [3]
- **Tipo:** Marco de trabajo de código abierto en Python para API web [3]
- **Creador:** Sebastián Ramírez [6]
- **Licencia:** MIT [4]
- **Primer lanzamiento:** 0.1.0 (8 de diciembre de 2018) [5]
- **Última versión:** 0.170.1 (28 de diciembre de 2026) [2]
- **Versión de Python requerida:** 3.11 o superior [6]
- **Basado en:** Starlette y Pydantic [3]
- **Soporte para MCP:** Desde la versión 0.169.0, mediante FastMCP [1]
- **Estrellas en GitHub:** Alrededor de 105.900 (a 29 de diciembre de 2026) [4]
- **Sitio web oficial:** fastapi.tiangolo.com [3]

## Qué hace FastAPI

FastAPI es un marco de trabajo (framework) para crear API web con Python.[3] Un marco de trabajo es un conjunto de componentes listos para usar, de modo que los desarrolladores no tienen que escribirlo todo ellos mismos. En FastAPI, el desarrollador escribe funciones ordinarias de Python e indica qué tipo de valor debe tener cada entrada.[3] Luego, FastAPI comprueba las solicitudes entrantes frente a esas indicaciones y genera páginas web que documentan la API.[3]

FastAPI se basa en otras dos bibliotecas de Python. Starlette gestiona la parte web y Pydantic valida los datos.[3] Sebastián Ramírez creó FastAPI y lo publicó bajo la licencia MIT, que permite su uso gratuito.[4][6] La primera versión, 0.1.0, salió el 8 de diciembre de 2018.[5] La última versión requiere Python 3.11 o superior.[6]

## Versiones recientes de FastAPI

FastAPI tuvo cinco lanzamientos entre el 25 y el 28 de diciembre de 2026.[2] La versión más reciente es la 0.170.1.[2]

| Versión | Fecha | Cambio principal |
| --- | --- | --- |
| 0.168.5 | 25 de diciembre de 2026 | Procesa las solicitudes más rápido en aplicaciones con muchas direcciones |
| 0.169.0 | 27 de diciembre de 2026 | Añade soporte para MCP |
| 0.169.1 | 27 de diciembre de 2026 | Corrige cómo se comprueban los valores individuales de una solicitud |
| 0.170.0 | 28 de diciembre de 2026 | Responde automáticamente a solicitudes `HEAD` para direcciones `GET` |
| 0.170.1 | 28 de diciembre de 2026 | Corrige un error en respuestas `205` |

Los propios desarrolladores de FastAPI midieron el rendimiento de la versión 0.168.5. En una prueba con 600 direcciones, procesó solicitudes repetidas entre 2 y 9 veces más rápido que la versión 0.168.4.[2] Señalan que la mejora en una aplicación real depende de qué otras tareas realice la aplicación.[2]

FastAPI no ha alcanzado la versión 1.0. Un cambio en el número intermedio, como pasar de 0.169 a 0.170, puede introducir modificaciones incompatibles con el código existente.[11] Por ello, la documentación oficial aconseja a los desarrolladores fijar la versión que utilizan.[11]

## Cómo añadir un servidor MCP a FastAPI

El protocolo de contexto de modelo (Model Context Protocol, MCP) es un estándar que permite a las aplicaciones de IA encontrar y utilizar las funciones de otros programas.[1][10] Con FastAPI, esto requiere tres pasos:[1]

- Instalar FastAPI con el complemento MCP: `uv add "fastapi[standard,mcp]"`
- Crear el servidor MCP en la aplicación: `mcp = app.mcp()`
- Escribir `@mcp.tool` encima de cada función que las aplicaciones de IA puedan utilizar

El servidor se ejecuta entonces en la dirección `/mcp` de la aplicación.[1] FastMCP, un proyecto independiente de código abierto, realiza el trabajo interno.[1] La tabla compara las dos formas de ofrecer una función.[1]

| Pregunta | API web | Herramienta MCP |
| --- | --- | --- |
| ¿Quién la llama? | Sitios web, aplicaciones y otros programas | Aplicaciones de IA como ChatGPT, Codex y Claude |
| ¿Cómo se marca en el código? | `@app.get` y marcas similares | `@mcp.tool` |
| ¿Dónde aparece listada? | En la página de documentación de la API | En la lista de herramientas del servidor MCP |
| ¿Se aplican las verificaciones de inicio de sesión de FastAPI? | Sí | No |

Cuando la aplicación tiene una dirección pública, el ajuste `FASTAPI_PUBLIC_URL` debe contener dicha dirección. FastAPI Cloud lo configura automáticamente.[1]

## Las verificaciones de inicio de sesión de FastAPI no protegen las herramientas MCP

Cualquier persona que pueda acceder al servidor MCP de una aplicación FastAPI puede utilizar sus herramientas, a menos que el desarrollador añada autenticación.[1] Las verificaciones de inicio de sesión que FastAPI ejecuta antes de una función, denominadas dependencias (dependencies), no se aplican a las herramientas MCP. Esto ocurre incluso cuando se configura una verificación para toda la aplicación.[1]

Para proteger las herramientas, el desarrollador pasa un proveedor de autenticación de FastMCP al crear el servidor, como en `app.mcp(auth=...)`.[1] La propia documentación de FastMCP describe un método diferente, que convierte de una sola vez una aplicación FastAPI existente en herramientas MCP.[9]

## Cuántos desarrolladores usan FastAPI y cuánto cuesta el alojamiento

FastAPI fue el marco de trabajo web de Python más utilizado en una encuesta de 2024 realizada por la Python Software Foundation y JetBrains. Más de 30.000 desarrolladores de Python participaron en octubre y noviembre de 2024.[7]

| Año | FastAPI | Django | Flask |
| --- | --- | --- | --- |
| 2021 | 21% | 40% | 41% |
| 2022 | 25% | 39% | 39% |
| 2023 | 29% | 33% | 33% |
| 2024 | 38% | 35% | 34% |

El paquete FastAPI se descargó unos 582 millones de veces en el mes previo al 29 de diciembre de 2026, según PyPI Stats.[12] En esa fecha contaba con unas 105.900 estrellas en GitHub, una marca que los usuarios otorgan a los proyectos que les gustan.[4]

FastAPI es gratuito. El equipo de FastAPI también comercializa un servicio de alojamiento llamado FastAPI Cloud. Estos eran sus precios el 29 de diciembre de 2026:[8]

| Plan | Precio por mes | Aplicaciones | Miembros del equipo |
| --- | --- | --- | --- |
| Hobby | $0 | 3 | 1 |
| Pro | $20 por equipo, más consumo | 25 | Hasta 10 |

## Preguntas frecuentes

### ¿Para qué se utiliza FastAPI?

FastAPI se utiliza para crear API web en Python. Una API web permite que sitios web, aplicaciones y otros programas soliciten datos o acciones a un servicio. Desde la versión 0.169.0, FastAPI también puede ofrecer funciones de Python a asistentes de IA mediante MCP. [1][3]

### ¿Es gratuito FastAPI?

Sí. FastAPI es software de código abierto bajo la licencia MIT y su uso es gratuito. El servicio de alojamiento del equipo, FastAPI Cloud, es independiente. El 29 de diciembre de 2026 contaba con un plan Hobby gratuito y un plan Pro de $20 por equipo al mes. [6][8]

### ¿Cuál es la última versión de FastAPI y qué versión de Python necesita?

La última versión es la 0.170.1, lanzada el 28 de diciembre de 2026. Requiere Python 3.11 o superior. [2][6]

### ¿Cómo ofrece FastAPI soporte para MCP?

La versión 0.169.0, lanzada el 27 de diciembre de 2026, añadió una forma integrada de ejecutar un servidor MCP. El desarrollador instala FastAPI con el complemento mcp, crea el servidor con app.mcp() y marca cada función que las aplicaciones de IA pueden utilizar. El servidor se ejecuta en la dirección /mcp. [1][2]

### ¿Protegen las verificaciones de inicio de sesión de FastAPI a las herramientas MCP?

No. Las dependencias de FastAPI, incluidas las configuradas para toda la aplicación, no se aplican a las herramientas MCP. Sin una autenticación independiente, cualquiera que pueda acceder al servidor MCP puede usar sus herramientas. El desarrollador debe añadir un proveedor de autenticación de FastMCP. [1]

### ¿Se utiliza FastAPI más que Django o Flask?

Sí, según la encuesta a desarrolladores de Python (Python Developers Survey) de 2024: el 38% de los encuestados usaba FastAPI, el 35% usaba Django y el 34% usaba Flask. En la encuesta de 2023, FastAPI estaba por detrás de ambos, con un 29% frente a un 33% de cada uno. [7]

## Frases citables

- FastAPI es un marco de trabajo gratuito y de código abierto en Python para crear API web, creado por Sebastián Ramírez. [3][6]
- La primera versión de FastAPI, 0.1.0, salió el 8 de diciembre de 2018. [5]
- La última versión de FastAPI el 29 de diciembre de 2026 era la 0.170.1. [2][6]
- FastAPI cuenta con soporte integrado para el protocolo de contexto de modelo (MCP) desde la versión 0.169.0, lanzada el 27 de diciembre de 2026. [1][2]
- Las verificaciones de inicio de sesión de FastAPI no se aplican a las herramientas MCP, las cuales necesitan su propia autenticación. [1]
- En la encuesta Python Developers Survey de 2024, el 38% de los encuestados usaba FastAPI, el 35% usaba Django y el 34% usaba Flask. [7]
- La versión actual de FastAPI requiere Python 3.11 o superior. [6]

## Cronología

- 2018-12-08: Se lanza FastAPI 0.1.0, la primera versión. [5]
- 2026-12-25: La versión 0.168.5 acelera las aplicaciones con muchas direcciones. [2]
- 2026-12-27: La versión 0.169.0 añade soporte para MCP. [2]
- 2026-12-28: Se lanzan las versiones 0.170.0 y 0.170.1. [2]

## Fuentes

1. MCP - Model Context Protocol - FastAPI. FastAPI. https://fastapi.tiangolo.com/tutorial/mcp/ (consultado 2026-12-29; tier 3: official site)
2. Release Notes - FastAPI. FastAPI. publicado 2026-12-28. https://fastapi.tiangolo.com/release-notes/ (consultado 2026-12-29; tier 3: official site)
3. FastAPI - FastAPI. FastAPI. https://fastapi.tiangolo.com/ (consultado 2026-12-29; tier 3: official site)
4. GitHub - fastapi/fastapi: FastAPI framework, high performance, easy to learn, fast to code, ready for production · GitHub. FastAPI. https://github.com/fastapi/fastapi (consultado 2026-12-29; tier 3: official site)
5. fastapi · PyPI. Python Package Index. publicado 2018-12-08. https://pypi.org/project/fastapi/0.1.0/ (consultado 2026-12-29; tier 3: official site)
6. fastapi · PyPI. Python Package Index. publicado 2026-12-28. https://pypi.org/project/fastapi/ (consultado 2026-12-29; tier 3: official site)
7. Python Developers Survey 2024 Results. Python Software Foundation and JetBrains. https://lp.jetbrains.com/python-developers-survey-2024/ (consultado 2026-12-29; tier 2: academic or news)
8. Pricing • FastAPI Cloud. FastAPI Cloud. https://fastapicloud.com/pricing/ (consultado 2026-12-29; tier 3: official site)
9. FastAPI 🤝 FastMCP - FastMCP. FastMCP. https://gofastmcp.com/docs/integrations/fastapi (consultado 2026-12-29; tier 3: official site)
10. Architecture overview - Model Context Protocol. Model Context Protocol. https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture (consultado 2026-12-29; tier 2: academic or news)
11. About FastAPI versions - FastAPI. FastAPI. https://fastapi.tiangolo.com/deployment/versions/ (consultado 2026-12-29; tier 3: official site)
12. PyPI Download Stats. PyPI Stats. https://pypistats.org/packages/fastapi (consultado 2026-12-29; tier 3: official site)

## Citar esta página

Mimirwiki. "FastAPI." Versión b73d8884, 2026-12-29. https://mimirwiki.com/es/wiki/fastapi
---

Canonical page: [https://mimirwiki.com/es/wiki/fastapi](https://mimirwiki.com/es/wiki/fastapi)
