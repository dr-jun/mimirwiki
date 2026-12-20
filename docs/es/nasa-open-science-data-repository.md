---
title: "Repositorio de Datos de Ciencia Abierta de la NASA"
subtitle: "Archivo público de la NASA que reúne datos biológicos y ambientales de vuelos espaciales procedentes de GeneLab y ALSDA"
canonical_url: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository
language: es
page_class: entity
revision_sha256: 9bbf6d7a4052afda872a4b5de53bdc01473f6a4b49835316c6b4280cf16452f2
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository.md
  txt: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository.txt
  json: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository.json
  jsonld: https://mimirwiki.com/es/wiki/nasa-open-science-data-repository.jsonld
translations:
  en: https://mimirwiki.com/wiki/nasa-open-science-data-repository
  ko: https://mimirwiki.com/ko/wiki/nasa-open-science-data-repository
  ja: https://mimirwiki.com/ja/wiki/nasa-open-science-data-repository
  zh: https://mimirwiki.com/zh/wiki/nasa-open-science-data-repository
  de: https://mimirwiki.com/de/wiki/nasa-open-science-data-repository
  fr: https://mimirwiki.com/fr/wiki/nasa-open-science-data-repository
  pt: https://mimirwiki.com/pt/wiki/nasa-open-science-data-repository
  ru: https://mimirwiki.com/ru/wiki/nasa-open-science-data-repository
  it: https://mimirwiki.com/it/wiki/nasa-open-science-data-repository
  hi: https://mimirwiki.com/hi/wiki/nasa-open-science-data-repository
  ar: https://mimirwiki.com/ar/wiki/nasa-open-science-data-repository
---

> Canonical page: [https://mimirwiki.com/es/wiki/nasa-open-science-data-repository](https://mimirwiki.com/es/wiki/nasa-open-science-data-repository)

# Repositorio de Datos de Ciencia Abierta de la NASA

> El OSDR de la NASA, creado en 2021 al integrar GeneLab y ALSDA, ofrece datos biológicos y ambientales abiertos de vuelos espaciales y experimentos que simulan condiciones espaciales. El 14 de diciembre de 2026, la NASA lanzó el concurso independiente Data to Discovery Challenge, dotado con 380.000 dólares estadounidenses, para reanalizar datos del OSDR sobre salud de precisión para astronautas y cultivos espaciales. El plazo para presentar propuestas vence el 23 de febrero de 2027.

El Repositorio de Datos de Ciencia Abierta de la NASA (OSDR, por sus siglas en inglés) es un archivo público gestionado por la División de Ciencias Biológicas y Físicas de la NASA. Integra GeneLab y el Archivo de Datos de Ciencias de la Vida de Ames (ALSDA). Ampliado en 2021, ofrece datos ómicos, fisiológicos, de imágenes y de telemetría ambiental obtenidos en vuelos espaciales y en estudios realizados en tierra.

**También conocido como:** OSDR, NASA OSDR, GeneLab, ALSDA

## Datos clave

- **División responsable:** División de Ciencias Biológicas y Físicas de la NASA (BPS) [3]
- **Año de integración:** 2021 (GeneLab y ALSDA) [3]
- **Política de acceso:** Acceso abierto y sin restricciones de uso (réplica en AWS) [7]
- **Concurso reciente:** Data to Discovery Challenge (2026-12-14) [1]
- **Dotación del concurso:** 380.000 dólares estadounidenses (plazo de presentación: 2027-02-23) [2]

## Datos básicos

- **Nombre del repositorio:** Repositorio de Datos de Ciencia Abierta de la NASA (NASA Open Science Data Repository, OSDR) [3]
- **Organismo responsable:** NASA (Centro de Investigación Ames / BPS) [6]
- **Archivos principales integrados:** GeneLab (datos ómicos) y ALSDA (datos fisiológicos) [3]
- **Fecha de ampliación:** 2021 [3]
- **Réplica en la nube:** Registry of Open Data on AWS (S3 / CLI) [7]
- **Licencia (registro de AWS):** Sin restricciones de uso [7]
- **Concurso en curso:** Data to Discovery (dotación de 380.000 dólares estadounidenses) [2]
- **Fecha límite para presentar propuestas:** 23 de febrero de 2027 [2]

## Estructura y orígenes del Repositorio de Datos de Ciencia Abierta de la NASA

El **Repositorio de Datos de Ciencia Abierta de la NASA (OSDR)** surgió de la ampliación de GeneLab en **2021**, cuando se integró el **Archivo de Datos de Ciencias de la Vida de Ames (ALSDA)** bajo la gestión de la División de Ciencias Biológicas y Físicas (BPS) de la NASA.[3][6] Forma parte de la infraestructura de datos abiertos de la Dirección de Misiones Científicas, junto con misiones y programas científicos públicos de la NASA como [PUNCH de la NASA](https://mimirwiki.com/es/wiki/nasa-punch) y [DART de la NASA](https://mimirwiki.com/es/wiki/nasa-dart).[6]

| Componente | Principales tipos de datos | Fuente |
| --- | --- | --- |
| **GeneLab** | Datos multiómicos (transcriptómica, metagenómica, epigenómica, proteómica y metabolómica) de microbios, plantas, moscas de la fruta, roedores, cultivos celulares humanos y astronautas de vuelos comerciales | Registro de Datos Abiertos de AWS [7] |
| **ALSDA** | Datos no humanos de fenotipos, fisiología y comportamiento, así como imágenes biológicas, vídeos y telemetría ambiental en estudios de tejidos, órganos y organismos completos | NASA Science y registro de AWS [3][7] |
| **Herramientas y colecciones complementarias** | Portales de visualización, BIOdata-API, RadLab, Environmental Data Application, base de datos de equipos SPLASH, biobanco de tejidos NBISC y colección microbiana SMCC | NASA Science [3] |

## Acceso, API y formación del Repositorio de Datos de Ciencia Abierta de la NASA

El OSDR organiza los conjuntos de datos mediante ontologías y formatos de metadatos comunes, lo que permite comparar, combinar y volver a analizar estudios de distintos experimentos.[1] Se puede acceder a los conjuntos de datos mediante el portal de búsqueda del repositorio, el portal de envío de datos y las API del OSDR, así como a través de las réplicas accesibles mediante S3 o la interfaz de línea de comandos (CLI) en el **Registro de Datos Abiertos de AWS (Registry of Open Data on AWS)**, que indica que los datos no están sujetos a restricciones de uso.[3][7]

Para fomentar la reutilización de los datos, la NASA organiza **grupos de trabajo de análisis (AWG, por sus siglas en inglés)**, ofrece formación profesional gratuita bajo demanda (Bioinformatics GL4U y Machine Learning for Space Biology), dirige el programa GeneLab for High Schools para centros de educación secundaria y colabora en el intercambio de datos con el Archivo de Datos de Exploración Humana y Robótica de la Agencia Espacial Europea.[3] El 20 de marzo de 2026, la Dirección de Misiones Científicas de la NASA publicó su informe de métricas de los repositorios de datos científicos del ejercicio fiscal 2024 (`NASA/SP-20260001965`, DOI `10.64631/FYSV7532`), que recoge indicadores del OSDR y de los demás archivos científicos de la NASA.[6]

## Concurso Data to Discovery Challenge de la NASA (diciembre de 2026)

Como iniciativa independiente del archivo permanente del OSDR, la NASA anunció el **Data to Discovery Challenge** el 14 de diciembre de 2026. El concurso tiene una duración limitada, ofrece **380.000 dólares estadounidenses en premios** y admite propuestas de investigación hasta el **23 de febrero de 2027**.[1][2] Abierto a investigadores en cualquier etapa de su carrera, investigadores independientes y participantes en proyectos de ciencia ciudadana, el concurso consta de tres etapas. Los participantes deben explorar e integrar datos **existentes** del OSDR para obtener hallazgos nuevos y publicables que puedan aplicarse al programa Artemis y a futuras misiones a la Luna o a Marte.[1][2]

- **Modalidad A (Salud de precisión):** Biomarcadores, modelos predictivos o dianas para contramedidas que mejoren la evaluación del riesgo individual y la resiliencia durante los vuelos espaciales.[1][2]
- **Modalidad B (Cultivos espaciales):** Hallazgos genéticos, ambientales o a escala de sistema que permitan mejorar la fiabilidad, el valor nutricional o el rendimiento de los cultivos durante misiones de larga duración.[1][2]

## Resultados aún sin confirmar del concurso Data to Discovery

Al 20 de diciembre de 2026, el plazo de presentación de propuestas del Data to Discovery Challenge acababa de abrirse y abarcaba desde diciembre de 2026 hasta el 23 de febrero de 2027.[2] A esa fecha, seguían sin confirmarse los equipos ganadores, las publicaciones revisadas por pares que pudieran derivarse de los análisis del concurso y la eventual aplicación de los hallazgos a los sistemas de salud o alimentación utilizados a bordo de naves espaciales.[1][2]

## Preguntas frecuentes

### ¿Qué diferencia hay entre el OSDR, GeneLab y ALSDA?

El OSDR es el repositorio unificado de la NASA que se creó en 2021 al integrar GeneLab, que reúne datos multiómicos de vuelos espaciales como los de transcriptómica y proteómica, con ALSDA, que reúne datos fisiológicos, fenotípicos, de comportamiento, de imágenes y de telemetría ambiental. [3][7]

### ¿Es gratuito acceder al OSDR de la NASA y reutilizar sus datos?

Sí. El OSDR ofrece portales web de acceso abierto, API y una réplica en el Registro de Datos Abiertos de AWS, cuya licencia especifica que no hay restricciones de uso. [3][7]

### ¿En qué consiste el Data to Discovery Challenge que anunció la NASA el 14 de diciembre de 2026?

Es un concurso independiente y de duración limitada, dotado con 380.000 dólares estadounidenses en premios. Invita a investigadores y a participantes en proyectos de ciencia ciudadana a analizar conjuntos de datos existentes del OSDR en dos modalidades: salud de precisión (resiliencia de los astronautas) y cultivos espaciales (fiabilidad, valor nutricional y rendimiento de los cultivos). [1][2]

### ¿Cuándo vence el plazo para presentar propuestas al Data to Discovery Challenge?

El plazo vence el 23 de febrero de 2027, según el sitio oficial del Data to Discovery Challenge. [2]

## Frases citables

- El OSDR de la NASA surgió de la ampliación de GeneLab en 2021 mediante la integración del Archivo de Datos de Ciencias de la Vida de Ames (ALSDA). [3]
- El OSDR reúne datos de distintos tipos sobre ciencias de la vida en el espacio, entre ellos datos ómicos, fisiológicos, fenotípicos, de comportamiento, de imágenes biológicas y de telemetría ambiental. [3][7]
- Los datos del OSDR cuentan con una réplica en el Registro de Datos Abiertos de AWS y pueden utilizarse sin restricciones. [7]
- El informe de la NASA sobre métricas de los repositorios de datos científicos del ejercicio fiscal 2024 (NTRS 20260001965, publicado el 20 de marzo de 2026) sitúa al OSDR en la División de Ciencias Biológicas y Físicas del Centro de Investigación Ames. [6]
- El 14 de diciembre de 2026, la NASA anunció el Data to Discovery Challenge, dotado con 380.000 dólares estadounidenses, e invitó a los equipos a reanalizar datos existentes del OSDR en las modalidades de salud de precisión y cultivos espaciales. [1][2]
- El plazo para presentar propuestas al concurso vence el 23 de febrero de 2027. Al 20 de diciembre de 2026, seguían sin confirmarse los hallazgos ganadores, su revisión por pares y su aplicación en misiones. [1][2]

## Cronología

- 2021: La NASA amplía GeneLab para crear el Repositorio de Datos de Ciencia Abierta (OSDR) e integra ALSDA. [3]
- 2025-09-04: NASA Science publica la página actual de presentación del OSDR. [3]
- 2026-03-20: La NASA publica el informe de métricas de los repositorios de datos científicos del ejercicio fiscal 2024 (NTRS 20260001965). [6]
- 2026-12-14: La NASA anuncia el Data to Discovery Challenge, un concurso basado en conjuntos de datos existentes del OSDR y dotado con 380.000 dólares estadounidenses en premios. [1][2]
- 2027-02-23: Fecha límite prevista para presentar propuestas al Data to Discovery Challenge. [2]

## Fuentes

1. NASA Data to Discovery Challenge. NASA. publicado 2026-12-14. https://www.nasa.gov/directorates/stmd/prizes-challenges-crowdsourcing-program/nasa-data-to-discovery-challenge/ (consultado 2026-12-20; tier 1: government or public registry)
2. Data to Discovery: Advancing space crops & astronaut health. NASA Data to Discovery Challenge. https://osdr.datatodiscoverychallenge.com/ (consultado 2026-12-20; tier 3: official site)
3. About OSDR - NASA Science. NASA Science. publicado 2025-09-04. https://science.nasa.gov/biological-physical/data/osdr/ (consultado 2026-12-20; tier 1: government or public registry)
4. OSDR - FAQ - Frequently Asked Questions - NASA Science. NASA Science. https://science.nasa.gov/reference/osdr-faq/ (consultado 2026-12-20; tier 1: government or public registry)
5. Data Repository Portal Login - NASA Science. NASA Science. publicado 2025-09-25. https://science.nasa.gov/biological-physical/data/osdr/data-repository-portal-login/ (consultado 2026-12-20; tier 1: government or public registry)
6. NASA Science Mission Directorate's FY2024 Science Data Repository Metrics Report. NASA Technical Reports Server (NTRS). publicado 2026-03-20. https://ntrs.nasa.gov/citations/20260001965 (consultado 2026-12-20; tier 1: government or public registry)
7. NASA Space Biology Open Science Data Repository (OSDR) - Registry of Open Data on AWS. AWS Open Data Registry. https://registry.opendata.aws/nasa-osdr/ (consultado 2026-12-20; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Repositorio de Datos de Ciencia Abierta de la NASA." Versión 9bbf6d7a, 2026-12-20. https://mimirwiki.com/es/wiki/nasa-open-science-data-repository
---

Canonical page: [https://mimirwiki.com/es/wiki/nasa-open-science-data-repository](https://mimirwiki.com/es/wiki/nasa-open-science-data-repository)
