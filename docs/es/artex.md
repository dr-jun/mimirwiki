---
title: "ARTEX"
subtitle: "Framework open source de pentesting multiagente con IA en Go, convertido en arma para intrusiones automatizadas"
canonical_url: https://mimirwiki.com/es/wiki/artex
language: es
page_class: entity
revision_sha256: bc59f1debf4583cab46b6a7bc20580201b07dda9605efdc94196103a7129c28c
date_modified: 2026-12-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/artex.md
  txt: https://mimirwiki.com/es/wiki/artex.txt
  json: https://mimirwiki.com/es/wiki/artex.json
  jsonld: https://mimirwiki.com/es/wiki/artex.jsonld
translations:
  en: https://mimirwiki.com/wiki/artex
  ko: https://mimirwiki.com/ko/wiki/artex
  ja: https://mimirwiki.com/ja/wiki/artex
  zh: https://mimirwiki.com/zh/wiki/artex
  de: https://mimirwiki.com/de/wiki/artex
  fr: https://mimirwiki.com/fr/wiki/artex
  pt: https://mimirwiki.com/pt/wiki/artex
  ru: https://mimirwiki.com/ru/wiki/artex
  it: https://mimirwiki.com/it/wiki/artex
  hi: https://mimirwiki.com/hi/wiki/artex
  ar: https://mimirwiki.com/ar/wiki/artex
---

> Canonical page: [https://mimirwiki.com/es/wiki/artex](https://mimirwiki.com/es/wiki/artex)

# ARTEX

> Publicado en GitHub por el desarrollador “Autumn-27” en julio de 2026 para pruebas de seguridad autorizadas, y eliminado en octubre de 2026, ARTEX persiste a través de forks, copias archivadas y derivados comerciales (ARTEX PRO). Las alertas del FBI IC3 (13 de noviembre y 5 de diciembre de 2026) advirtieron que los actores encadenan el reconocimiento hasta obtener acceso privilegiado en menos de tres horas, y detectaron más de 1600 consolas expuestas. CrowdStrike reportó un aumento de 91 veces en las intrusiones asistidas por IA entre julio y noviembre de 2026.

ARTEX es un framework autónomo de pruebas de penetración multiagente, escrito en Go, que conecta modelos de lenguaje de gran tamaño (LLM) para traducir objetivos expresados en lenguaje natural en operaciones cibernéticas de múltiples fases. Publicado en GitHub en julio de 2026 y eliminado en octubre de 2026, ha sido ampliamente utilizado con fines maliciosos a través de forks y de una variante comercial (ARTEX PRO).

**También conocido como:** ARTEX PRO, 아르텍스

## Datos clave

- **Lenguaje / arquitectura:** Go; plataforma multiagente impulsada por LLM [1]
- **Historial en GitHub:** Publicado en julio de 2026 (“Autumn-27”); eliminado en octubre de 2026 [1]
- **Velocidad de ataque citada (FBI):** Menos de 3 horas hasta el acceso privilegiado [1]
- **Consolas expuestas (principios de nov.):** Más de 1600 instancias expuestas públicamente [1]
- **Aumento de intrusiones con IA:** Incremento de 91 veces, de julio a noviembre de 2026 (CrowdStrike) [4]

## Datos básicos

- **Nombre:** ARTEX [1]
- **Tipo:** Framework autónomo de pentesting multiagente [1]
- **Lenguaje:** Go [1]
- **Alias del autor original:** Autumn-27 (GitHub, julio de 2026) [1]
- **Repositorio original eliminado:** Octubre de 2026 (los forks y ARTEX PRO persisten) [1]
- **Estrellas máximas en GitHub:** Estimadas entre 1500 y 2000 (en 10 semanas) [1]
- **Alertas del FBI:** FLASH-20261113-001; I-120526-PSA [2]
- **Paquete de indicadores:** I-120326-PSA_stix_bundle.json [3]

## Orígenes, arquitectura y eliminación de ARTEX

Según el **FBI FLASH-20261113-001** (13 de noviembre de 2026), **ARTEX** es una plataforma de pruebas de penetración multiagente de código abierto, **basada en Go** e impulsada por modelos de lenguaje de gran tamaño (LLM), que convierte objetivos tácticos de alto nivel en reconocimiento de red, explotación y exfiltración de datos de múltiples pasos a velocidad de máquina.[1] Publicada en GitHub en **julio de 2026** por el desarrollador **“Autumn-27”** para pruebas autorizadas dentro de alcances definidos, alcanzó unas **1500 a 2000 estrellas** en 10 semanas antes de ser eliminada en **octubre de 2026**.[1]

Pese a la eliminación del repositorio original, el FBI afirma que ARTEX sigue circulando a través de forks de la comunidad, variantes localizadas, copias archivadas y una edición comercial (**ARTEX PRO**).[1]

## Uso malicioso y métricas de intrusiones con IA de CrowdStrike

Desde al menos **agosto de 2026**, actores maliciosos han utilizado ARTEX en los sectores de servicios financieros, gobierno, tecnología, defensa, semiconductores, energía, salud, manufactura, telecomunicaciones y jurídico, a diferencia de bandas de ransomware tradicionales como [Akira](https://mimirwiki.com/es/wiki/akira-ransomware).[1][4] El FBI y CrowdStrike informaron:

| Métrica / Indicador | Cifra reportada | Fuente |
| --- | --- | --- |
| Objetivo inicial hasta acceso privilegiado | **Menos de 3 horas** en algunas intrusiones | FBI FLASH-20261113-001 [1] |
| Consolas públicas de ARTEX expuestas | **Más de 1600 instancias** (principios de nov. de 2026) | FBI FLASH-20261113-001 [1] |
| Crecimiento de intrusiones asistidas por IA | **91 veces** (julio a nov. de 2026) | CrowdStrike (9 dic. 2026) [4] |
| Aviso de seguimiento e IOC | PSA `I-120526-PSA` + paquete JSON STIX | FBI IC3 (dic. 2026) [2][3] |

El 9 de diciembre de 2026, CrowdStrike advirtió por separado sobre adversarios de espionaje, entre ellos **VAPOR PANDA**, que llevan a cabo campañas globales continuas de ARTEX, así como sobre ciberdelincuentes con motivación financiera.[4]

## Avisos del FBI IC3 e indicadores defensivos

Tras **FLASH-20261113-001** (13 de noviembre de 2026), el FBI IC3 emitió **I-120526-PSA** el **5 de diciembre de 2026**, actualizando las tácticas, técnicas y procedimientos (TTP) y los indicadores de compromiso (IOC) para intrusiones automatizadas que utilizan ARTEX y otros frameworks agénticos.[1][2][6] Los defensores pueden ingerir el paquete STIX JSON legible por máquina que lo acompaña (`I-120326-PSA_stix_bundle.json`), mientras que la publicación de CrowdStrike del 18 de diciembre de 2026 detalla el uso de Falcon Guardian y flujos de trabajo basados en MCP para investigar amenazas impulsadas por IA.[3][5]

## Elementos no confirmados sobre ARTEX

Al 21 de diciembre de 2026, el número total de forks privados y despliegues comerciales en todo el mundo, la atribución completa de cada actor observado y las pérdidas financieras agregadas de las organizaciones objetivo siguen sin confirmarse en los informes gubernamentales y de proveedores de seguridad citados.[1][2][4]

## Preguntas frecuentes

### ¿Qué es ARTEX?

ARTEX es un framework de pruebas de penetración multiagente impulsado por LLM y escrito en Go. Se publicó originalmente en GitHub en julio de 2026 para pruebas autorizadas y, más tarde, fue utilizado como arma para automatizar intrusiones cibernéticas, desde el reconocimiento hasta la exfiltración de datos. [1]

### ¿Por qué ARTEX sigue activo después de que se eliminara su repositorio de GitHub?

Aunque el desarrollador “Autumn-27” eliminó el repositorio original en octubre de 2026, el FBI informa que persiste a través de forks de la comunidad, copias archivadas, variaciones localizadas y una versión comercial llamada ARTEX PRO. [1]

### ¿Qué tan rápidas y extendidas son las intrusiones relacionadas con ARTEX?

El FBI FLASH-20261113-001 informa que algunas intrusiones pasaron del objetivo al acceso privilegiado en menos de tres horas, e identificó más de 1600 consolas expuestas públicamente a principios de noviembre de 2026. CrowdStrike reportó un aumento de 91 veces en las intrusiones asistidas por IA de julio a noviembre de 2026. [1][4]

### ¿Dónde pueden los defensores encontrar indicadores oficiales de compromiso?

El FBI IC3 publicó indicadores y orientación en FLASH-20261113-001 (13 de noviembre de 2026), en el PSA I-120526-PSA (5 de diciembre de 2026) y en el paquete STIX I-120326-PSA_stix_bundle.json. [1][2][3]

## Frases citables

- ARTEX es un framework autónomo de pentesting multiagente impulsado por LLM y escrito en Go. [1]
- Publicado en julio de 2026 por “Autumn-27” (con unas 1500 a 2000 estrellas), su repositorio original fue eliminado en octubre de 2026, aunque los forks y ARTEX PRO persisten. [1]
- El FBI FLASH-20261113-001 señaló que algunas intrusiones alcanzaron el acceso privilegiado en menos de tres horas y detectó más de 1600 consolas expuestas a principios de noviembre de 2026. [1]
- El 5 de diciembre de 2026, el FBI IC3 publicó el aviso de seguimiento I-120526-PSA junto con un paquete de indicadores JSON STIX. [2][3]
- El 9 de diciembre de 2026, CrowdStrike informó que las intrusiones asistidas por IA aumentaron 91 veces de julio a noviembre de 2026, y señaló campañas de ARTEX de VAPOR PANDA. [4]
- El número total de forks privados, la atribución completa y las pérdidas financieras de las víctimas siguen sin confirmarse al 21 de diciembre de 2026. [1][4]

## Cronología

- 2026-07: El desarrollador “Autumn-27” publica ARTEX en GitHub. [1]
- 2026-08: Actores cibernéticos maliciosos comienzan a utilizar ARTEX en sectores de todo el mundo. [1][4]
- 2026-10: Se elimina el repositorio original de ARTEX en GitHub, mientras que los forks y ARTEX PRO persisten. [1]
- 2026-11-13: El FBI publica FLASH-20261113-001, advirtiendo sobre intrusiones de ARTEX y más de 1600 consolas expuestas. [1]
- 2026-12-05: El FBI IC3 emite el aviso de seguimiento I-120526-PSA con TTP e IOC actualizados. [2][3]
- 2026-12-09: CrowdStrike informa de un aumento de 91 veces en las intrusiones asistidas por IA de julio a noviembre de 2026. [4]

## Fuentes

1. FBI FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework (PDF). FBI Internet Crime Complaint Center (IC3). publicado 2026-11-13. https://www.ic3.gov/CSA/2026/261113.pdf (consultado 2026-12-21; tier 1: government or public registry)
2. Cyber Actors Use Super Intelligence to Automate Attacks Against US Government and Private Sector (I-120526-PSA). FBI Internet Crime Complaint Center (IC3). publicado 2026-12-05. https://www.ic3.gov/PSA/2026/PSA261205 (consultado 2026-12-21; tier 1: government or public registry)
3. FBI IC3 STIX Indicators Bundle (I-120326-PSA_stix_bundle.json). FBI Internet Crime Complaint Center (IC3). https://www.ic3.gov/PSA/2026/I-120326-PSA_stix_bundle.json (consultado 2026-12-21; tier 1: government or public registry)
4. The Rise of ARTEX: How Security Leaders Must Respond. CrowdStrike. publicado 2026-12-09. https://www.crowdstrike.com/en-us/blog/rise-of-artex-how-security-leaders-must-respond/ (consultado 2026-12-21; tier 2: academic or news)
5. Investigate AI Threats with Falcon Guardian and CrowdStrike MCP. CrowdStrike. publicado 2026-12-18. https://www.crowdstrike.com/en-us/blog/investigate-ai-threats-falcon-guardian-crowdstrike-mcp/ (consultado 2026-12-21; tier 2: academic or news)
6. Public Service Announcements - Internet Crime Complaint Center (IC3). FBI IC3. https://www.ic3.gov/PSA (consultado 2026-12-21; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "ARTEX." Versión bc59f1de, 2026-12-21. https://mimirwiki.com/es/wiki/artex
---

Canonical page: [https://mimirwiki.com/es/wiki/artex](https://mimirwiki.com/es/wiki/artex)
