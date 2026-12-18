---
title: "Sakana Code"
subtitle: "Entorno de agente de programación de código abierto lanzado por Sakana AI"
canonical_url: https://mimirwiki.com/es/wiki/sakana-code
language: es
page_class: entity
revision_sha256: 5e02020378a9cbe4d4c1a97998e6accc1487c2b5aa7d93413d718d87c24e16e9
date_modified: 2026-12-17
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/sakana-code.md
  txt: https://mimirwiki.com/es/wiki/sakana-code.txt
  json: https://mimirwiki.com/es/wiki/sakana-code.json
  jsonld: https://mimirwiki.com/es/wiki/sakana-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/sakana-code
  ko: https://mimirwiki.com/ko/wiki/sakana-code
  ja: https://mimirwiki.com/ja/wiki/sakana-code
  zh: https://mimirwiki.com/zh/wiki/sakana-code
  de: https://mimirwiki.com/de/wiki/sakana-code
  fr: https://mimirwiki.com/fr/wiki/sakana-code
  pt: https://mimirwiki.com/pt/wiki/sakana-code
  ru: https://mimirwiki.com/ru/wiki/sakana-code
  it: https://mimirwiki.com/it/wiki/sakana-code
  hi: https://mimirwiki.com/hi/wiki/sakana-code
  ar: https://mimirwiki.com/ar/wiki/sakana-code
---

> Canonical page: [https://mimirwiki.com/es/wiki/sakana-code](https://mimirwiki.com/es/wiki/sakana-code)

# Sakana Code

> Sakana AI presentó Sakana Code para permitir que desarrolladores y personas sin perfil técnico inspeccionen repositorios, ejecuten comandos con control de permisos y generen informes o gráficos con fuentes a partir de documentos y hojas de cálculo locales. El motor principal y la CLI se publicaron en GitHub bajo la licencia Apache 2.0 con una arquitectura de complementos que abarca el bucle de control, el conjunto de herramientas, la interfaz de usuario, las instrucciones del sistema editables y el middleware WebAssembly. Aunque el software del entorno es de código abierto, utilizar el modelo predeterminado Fugu Max v2 requiere una cuenta en la Plataforma de API de Sakana con facturación por token, además de un crédito promocional gratuito de 10 dólares válido hasta el 31 de enero de 2027.

Sakana Code es un entorno de agente de programación extensible y de código abierto lanzado por Sakana AI el 15 de diciembre de 2026, que ofrece una aplicación de escritorio y una interfaz de línea de comandos vinculadas por defecto al modelo de orquestación Fugu Max v2.

**También conocido como:** SakanaCode, Sakana AI Coding Agent

## Datos clave

- **Desarrollador:** Sakana AI [1]
- **Fecha de lanzamiento:** 15 de diciembre de 2026 [1]
- **Licencia:** Apache 2.0 (motor principal y CLI) [1]
- **Modelo predeterminado:** Fugu Max v2 (Plataforma de API de Sakana) [1]
- **Plataformas:** Aplicación de escritorio para macOS; CLI para macOS y Linux (soporte para Windows planificado) [1]

## Datos básicos

- **Desarrollador:** Sakana AI [1]
- **Lanzamiento inicial:** 15 de diciembre de 2026 [1]
- **Repositorio:** github.com/SakanaAI/SakanaCode [2]
- **Licencia:** Apache 2.0 [2]
- **Modelo predeterminado:** Fugu Max v2 [1]
- **Precios de la API:** $1,00 por entrada / $4,50 por salida / $0,10 en caché por millón de tokens [4]

## Resumen y arquitectura

Sakana Code es un entorno de agente de programación diseñado para orquestar modelos de lenguaje en flujos de trabajo de desarrollo de software y análisis de documentos. Anunciado por Sakana AI el 15 de diciembre de 2026, se distribuye como una aplicación de escritorio para macOS junto con una interfaz de línea de comandos para macOS y Linux, y con compatibilidad para Windows prevista para el futuro. El código fuente del motor principal y de la CLI se publica en el repositorio público de GitHub SakanaAI/SakanaCode bajo la licencia Apache 2.0. En lugar de imponer un único flujo de trabajo, el entorno expone una arquitectura de complementos modular que permite a los desarrolladores reemplazar o ampliar el bucle de control del agente, el conjunto de herramientas disponible, la interfaz de usuario, las instrucciones del sistema editables y el middleware basado en WebAssembly.[1][2][5]

## Capacidades y flujos de trabajo

Más allá de leer y editar código fuente, Sakana Code puede inspeccionar archivos locales, ejecutar comandos de terminal con el permiso explícito del usuario y analizar documentos comerciales u hojas de cálculo para generar informes y gráficos respaldados por fuentes. Según las notas de lanzamiento de Sakana AI y la cobertura de la prensa tecnológica japonesa, el cliente de escritorio también permite importar archivos desde Google Drive para que los usuarios sin perfil técnico puedan combinar documentos en la nube con el análisis de espacios de trabajo locales. Las solicitudes de permisos y las instrucciones del sistema editables están integradas en el entorno para que los equipos puedan supervisar y limitar la forma en que el agente interactúa con los entornos locales.[1][5][6]

## Modelo predeterminado y precios de la API

Sakana Code se vincula por defecto a Fugu Max v2, una versión actualizada del modelo de orquestación Fugu Max de Sakana AI presentado originalmente en septiembre de 2026. Es importante distinguir el software de código abierto del entorno del servicio de modelos alojados: aunque Sakana Code se distribuye bajo la licencia Apache 2.0, invocar a Fugu Max v2 requiere registrarse en la Plataforma de API de Sakana. En el catálogo de modelos de dicha plataforma, Fugu Max v2 tiene un precio de 1,00 dólar por millón de tokens de entrada, 4,50 dólares por millón de tokens de salida y 0,10 dólares por millón de tokens de entrada almacenados en caché. Para fomentar su adopción temprana, Sakana AI ofreció 10 dólares en créditos de API gratuitos hasta el 31 de enero de 2027, los cuales, según informó ITmedia, se limitaron a las primeras 5.000 cuentas.[1][3][4][6]

## Disponibilidad y detalles no confirmados

En su lanzamiento, la aplicación de escritorio se limita a macOS, mientras que los usuarios de Linux cuentan con soporte a través de la CLI y el soporte para Windows sigue figurando en la hoja de ruta futura. Debido a que el lanzamiento se produjo el 15 de diciembre de 2026, aún no se han documentado de forma independiente comparaciones de rendimiento de terceros frente a otros entornos de agentes de programación de la competencia, niveles de implementación empresarial o regional, ni el gasto típico de tokens en el mundo real bajo cargas de trabajo pesadas de múltiples pasos.[1][5][6]

## Preguntas frecuentes

### ¿Es Sakana Code completamente gratuito?

El motor principal y la CLI de Sakana Code son de código abierto bajo la licencia Apache 2.0, pero utilizar el modelo alojado predeterminado Fugu Max v2 requiere una cuenta en la Plataforma de API de Sakana con facturación por token, además de un crédito promocional de 10 dólares disponible hasta el 31 de enero de 2027. [1][2][4][6]

### ¿Qué sistemas operativos admite Sakana Code en su lanzamiento?

En su lanzamiento el 15 de diciembre de 2026, Sakana Code ofrece una aplicación de escritorio para macOS y una CLI para macOS y Linux, con soporte para Windows planificado. [1][5]

### ¿Cómo pueden los desarrolladores personalizar Sakana Code?

Sakana Code proporciona una arquitectura de complementos que permite reemplazar o ampliar el bucle de control, el conjunto de herramientas, la interfaz de usuario, las instrucciones del sistema editables y el middleware WebAssembly. [1][2]

### ¿Pueden las personas sin perfil técnico usar Sakana Code para documentos que no sean de programación?

Sí. Sakana Code permite analizar documentos locales y hojas de cálculo para generar informes y gráficos con fuentes, y su aplicación de escritorio puede importar archivos desde Google Drive. [1][5][6]

## Frases citables

- Sakana AI lanzó Sakana Code el 15 de diciembre de 2026 como un entorno de agente de programación extensible con una aplicación de escritorio para macOS y una CLI para macOS y Linux. [1][5]
- El motor principal y la CLI de Sakana Code se publican en GitHub bajo la licencia Apache 2.0 con soporte de complementos para el bucle de control, el conjunto de herramientas, la interfaz de usuario y el middleware WebAssembly. [1][2]
- Sakana Code utiliza Fugu Max v2 como su modelo de orquestación predeterminado a través de la Plataforma de API de Sakana. [1][4]
- Los precios de la API de Fugu Max v2 se establecen en 1,00 dólar por millón de tokens de entrada, 4,50 dólares por millón de tokens de salida y 0,10 dólares por millón de tokens de entrada en caché. [4][6]
- Sakana AI ofreció un crédito de API promocional de 10 dólares hasta el 31 de enero de 2027, el cual, según ITmedia, estuvo disponible para las primeras 5.000 cuentas. [1][6]

## Cronología

- 2026-09-11: Sakana AI presenta el modelo de orquestación Fugu Max. [3]
- 2026-12-15: Sakana AI lanza Sakana Code (aplicación de escritorio y CLI) bajo la licencia Apache 2.0 junto con Fugu Max v2 en la Plataforma de API de Sakana. [1][2][5]
- 2027-01-31: Fecha de caducidad programada para la promoción de 10 dólares de crédito de API gratuito por el lanzamiento. [1][6]

## Fuentes

1. Sakana Code Release. Sakana AI. publicado 2026-12-15. https://sakana.ai/sakana-code-release/ (consultado 2026-12-17; tier 3: official site)
2. SakanaAI/SakanaCode GitHub Repository. GitHub. https://github.com/SakanaAI/SakanaCode (consultado 2026-12-17; tier 3: official site)
3. Fugu Max Release. Sakana AI. publicado 2026-09-11. https://sakana.ai/fugu-max-release/ (consultado 2026-12-17; tier 3: official site)
4. Sakana API Platform Models. Sakana AI. https://console.sakana.ai/models (consultado 2026-12-17; tier 3: official site)
5. Sakana AI releases open-source coding agent harness Sakana Code. Impress Watch (AI Watch). publicado 2026-12-15. https://ai.watch.impress.co.jp/docs/news/2164954.html (consultado 2026-12-17; tier 2: academic or news)
6. Sakana AI launches Sakana Code with Fugu Max v2 and API credit campaign. ITmedia AI+. publicado 2026-12-15. https://www.itmedia.co.jp/aiplus/article/2612/15/2000004039/ (consultado 2026-12-17; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Sakana Code." Versión 5e020203, 2026-12-17. https://mimirwiki.com/es/wiki/sakana-code
---

Canonical page: [https://mimirwiki.com/es/wiki/sakana-code](https://mimirwiki.com/es/wiki/sakana-code)
