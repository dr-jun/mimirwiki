---
title: "Cosechar ahora, descifrar después"
subtitle: "Modelo de amenaza de ciberseguridad a largo plazo que impulsa la migración inmediata a la criptografía poscuántica"
canonical_url: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
language: es
page_class: concept
revision_sha256: 071edc68e719277fb6fe011074793091963ceddc3925d721c56b468eacd646ca
date_modified: 2026-12-18
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later.md
  txt: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later.txt
  json: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later.json
  jsonld: https://mimirwiki.com/es/wiki/harvest-now-decrypt-later.jsonld
translations:
  en: https://mimirwiki.com/wiki/harvest-now-decrypt-later
  ko: https://mimirwiki.com/ko/wiki/harvest-now-decrypt-later
  ja: https://mimirwiki.com/ja/wiki/harvest-now-decrypt-later
  zh: https://mimirwiki.com/zh/wiki/harvest-now-decrypt-later
  de: https://mimirwiki.com/de/wiki/harvest-now-decrypt-later
  fr: https://mimirwiki.com/fr/wiki/harvest-now-decrypt-later
  pt: https://mimirwiki.com/pt/wiki/harvest-now-decrypt-later
  ru: https://mimirwiki.com/ru/wiki/harvest-now-decrypt-later
  it: https://mimirwiki.com/it/wiki/harvest-now-decrypt-later
  hi: https://mimirwiki.com/hi/wiki/harvest-now-decrypt-later
  ar: https://mimirwiki.com/ar/wiki/harvest-now-decrypt-later
---

> Canonical page: [https://mimirwiki.com/es/wiki/harvest-now-decrypt-later](https://mimirwiki.com/es/wiki/harvest-now-decrypt-later)

# Cosechar ahora, descifrar después

> A diferencia de los ataques que requieren romper el cifrado de inmediato, HNDL solo necesita interceptar o robar datos, almacenamiento de bajo costo y paciencia, lo que hace vulnerables hoy los secretos de larga duración, como historiales médicos, secretos de Estado y propiedad intelectual. La norma NIST IR 8547 (octubre de 2026) cita HNDL como una razón central por la que las agencias federales de EE. UU. enfrentan plazos estrictos de migración poscuántica (31 de diciembre de 2030 para el establecimiento de claves; 31 de diciembre de 2031 para las firmas digitales), mientras que los rumores de una brecha de Cloudflare de diciembre de 2026 seguían sin confirmarse.

Cosechar ahora, descifrar después (HNDL), también llamado almacenar ahora, descifrar después (SNDL) o descifrado retrospectivo, es un modelo de amenaza de ciberseguridad en el que los adversarios recopilan hoy datos cifrados y los conservan para descifrarlos cuando haya una tecnología de descifrado suficientemente capaz, como una computadora cuántica criptográficamente relevante.

**También conocido como:** HNDL, Almacenar ahora, descifrar después, SNDL, Descifrado retrospectivo

## Datos clave

- **Nombres alternativos:** Almacenar ahora, descifrar después (SNDL), descifrado retrospectivo [1]
- **Estándares PQC de NIST:** FIPS 203 (ML-KEM), FIPS 204 (ML-DSA), FIPS 205 (SLH-DSA) [6]
- **Plazos federales de EE. UU.:** Establecimiento de claves: 31 dic 2030; firmas: 31 dic 2031; total: 2035 [6]
- **Meta de servicios públicos de la PSC de Nueva York:** Plan de PQC para sistemas críticos con meta al 15 de marzo de 2027 [2]
- **Estado de Cloudflare (dic 2026):** 73 % del tráfico humano cifrado con PQ; objetivo de conjunto completo para 2027; negó la brecha [5]

## Datos básicos

- **Categoría:** Modelo de amenaza criptográfica a largo plazo [1]
- **Alias:** HNDL, SNDL, descifrado retrospectivo [1]
- **Objetivo principal:** Tráfico cifrado de clave pública que protege secretos de larga duración [1]
- **Defensa principal:** Acuerdo de claves con criptografía poscuántica (PQC) [4]
- **Guía clave de EE. UU.:** NIST IR 8547 (oct 2026); aviso de la NSA (2 dic 2026) [6]
- **No confirmado:** Momento del descifrado cuántico práctico [1]

## Cómo funciona el modelo de amenaza

Un ataque HNDL no necesita una computadora cuántica hoy. Un adversario solo necesita acceso al tráfico de red cifrado o a textos cifrados robados, almacenamiento de bajo costo y paciencia para esperar futuros avances en el descifrado (a menudo llamados Q-Day).[1] Por lo tanto, la cuestión central del riesgo no es estrictamente cuándo llegará el descifrado cuántico, sino si los datos transmitidos o archivados hoy seguirán siendo sensibles cuando eso ocurra.[1]

NIST IR 8547 explica que los algoritmos de clave pública utilizados para establecer claves secretas compartidas sobre redes públicas son vulnerables al algoritmo de Shor en una futura computadora cuántica criptográficamente relevante.[6] Como los historiales médicos, los secretos de Estado, la propiedad intelectual y las credenciales de larga duración pueden seguir siendo valiosos durante décadas, protegerlos requiere migrar a la criptografía poscuántica (PQC) antes de que los adversarios puedan descifrar las capturas almacenadas.[1][6]

## Estándares de transición y plazos regulatorios

En 2024, NIST finalizó sus tres primeros estándares PQC: FIPS 203 (ML-KEM para encapsulación de claves), FIPS 204 (ML-DSA para firmas digitales) y FIPS 205 (SLH-DSA para firmas basadas en hash sin estado).[3][6] Como las transiciones criptográficas históricas tardan entre 10 y 20 años en completarse, NIST IR 8547 (octubre de 2026) insta a realizar de inmediato inventarios criptográficos y a desplegar las soluciones con antelación.[6]

| Autoridad / directiva | Hito / plazo | Alcance |
| --- | --- | --- |
| NSM-10 (federal de EE. UU.) | 2035 | Migración federal general a PQC [6] |
| EO 14412 / OMB M-26-15 | 31 dic 2030 | Establecimiento de claves en los sistemas más sensibles [6] |
| EO 14412 / OMB M-26-15 | 31 dic 2031 | Firmas digitales en los sistemas más sensibles [6] |
| Orden de la PSC de Nueva York (11 dic 2026) | 15 mar 2027 | Meta para los sistemas más críticos de las empresas eléctricas, de gas y de vapor de Nueva York [2] |
| Hoja de ruta de Cloudflare | 2027 (adelantada desde 2029) | Cobertura poscuántica completa en todo el conjunto de productos [4][5] |

## Novedades de diciembre de 2026 frente a rumores no verificados

El interés público se disparó en diciembre de 2026 tras una serie de anuncios de investigación, avisos gubernamentales y afirmaciones virales en redes sociales.[2][5][7] Distinguir el estado verificado de la criptografía de la especulación es esencial:

- **Investigación teórica sobre retículos (30 nov 2026):** Anthropic publicó cuatro artículos matemáticos con formalizaciones en Lean que proponen estrategias cuánticas teóricas relacionadas con Module-LWE y Module-SIS. La revisión criptográfica de Cloudflare del 1 de diciembre subrayó que el trabajo es puramente teórico y no compromete los sistemas ML-KEM o ML-DSA desplegados.[5]
- **Avisos gubernamentales (2 y 11 dic 2026):** La NSA recomendó a los operadores y proveedores de sistemas de seguridad nacional acelerar de inmediato la migración a PQC, mientras que CISA y la Oficina del Director Nacional de Ciberseguridad señalaron que los avances en IA no representaban una ruptura operativa inmediata.[1][2][7] El 11 de diciembre, la Comisión de Servicios Públicos de Nueva York ordenó a los servicios públicos críticos revisar el aviso de la NSA y redactar planes de PQC que hicieran referencia a NIST IR 8547.[2]
- **Rumores de hackeo de Cloudflare (8-9 dic 2026):** Cuentas de criptomonedas en X afirmaron que Cloudflare había sido hackeada tras una sátira dirigida a las advertencias del CEO Matthew Prince sobre la IA y la criptografía. Cloudflare negó cualquier brecha («Estamos funcionando con normalidad»; el CFO Thomas Seifert dijo «No hemos sido comprometidos»), aunque sus acciones cayeron un 7 % el 9 de diciembre.[7]

## Defensas prácticas desplegadas hoy

La principal defensa técnica contra HNDL es desplegar el acuerdo de claves PQC, a menudo en modo híbrido que combina algoritmos clásicos y poscuánticos, en las conexiones TLS antes de que los datos sensibles crucen redes no confiables.[1][4] Cloudflare informó el 1 de diciembre de 2026 que el 73 % del tráfico humano hacia su red ya estaba cifrado con criptografía poscuántica, y actualizó su documentación sobre TLS/SSL poscuántico el 18 de diciembre de 2026.[4][5]

Las organizaciones que gestionan registros de larga duración suelen empezar por inventarios criptográficos, planes de migración priorizados según el riesgo y controles compensatorios cuando el equipo heredado no puede actualizarse de inmediato, tal como se indica tanto en NIST IR 8547 como en la orden de la PSC de servicios públicos de Nueva York.[2][6] Los plazos del descifrado cuántico práctico siguen siendo inciertos, y estas fuentes técnicas no establecen cuál fue el desencadenante del repunte de visitas a Wikipedia del 17 de diciembre.

## Preguntas frecuentes

### ¿En qué se diferencia HNDL de la criptografía poscuántica (PQC) en general?

HNDL es el modelo de amenaza de robar hoy datos cifrados para descifrarlos en el futuro; PQC es la familia de algoritmos resistentes a la computación cuántica (como ML-KEM y ML-DSA) diseñados para defenderse de esa amenaza y de futuros ataques cuánticos. [1][6]

### ¿Rompieron los artículos de Anthropic del 30 de noviembre de 2026 el cifrado desplegado?

No. La revisión criptográfica de Cloudflare del 1 de diciembre afirmó que los artículos son investigación teórica pura sobre problemas de retículos (Module-LWE y Module-SIS) y que no afectan la seguridad de los criptosistemas desplegados. [5]

### ¿Fue hackeada Cloudflare en diciembre de 2026?

No se ha confirmado ninguna brecha creíble. Cloudflare negó públicamente los rumores virales en X el 8 de diciembre, y el CFO Thomas Seifert reiteró en la conferencia de Barclays del 9 de diciembre que Cloudflare no había sido comprometida. [7]

### ¿Por qué centrarse en los plazos de 2030 y 2031 si no hay una fecha confirmada para el descifrado cuántico práctico?

Porque las transiciones criptográficas históricas tardan entre 10 y 20 años, y los datos cifrados de larga duración capturados hoy podrían seguir siendo sensibles cuando el descifrado madure. [1][6]

## Frases citables

- Cosechar ahora, descifrar después (HNDL), también conocido como almacenar ahora, descifrar después (SNDL) o descifrado retrospectivo, consiste en almacenar datos cifrados hoy para descifrarlos cuando maduren las capacidades de descifrado futuras. [1]
- NIST IR 8547 (octubre de 2026) identifica HNDL como un factor importante de la migración a PQC y enumera FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) y FIPS 205 (SLH-DSA) como los tres primeros estándares PQC. [6]
- Según la EO 14412 y la OMB M-26-15, los sistemas federales de EE. UU. más sensibles deben adoptar PQC para el establecimiento de claves antes del 31 de diciembre de 2030 y para las firmas digitales antes del 31 de diciembre de 2031, mientras que NSM-10 mantiene 2035 como meta general. [6]
- El 1 de diciembre de 2026, Cloudflare describió los artículos de criptografía de retículos de Anthropic del 30 de noviembre como puramente teóricos e informó que el 73 % del tráfico humano en Cloudflare estaba cifrado con criptografía poscuántica. [5]
- El 3 de diciembre de 2026, Cloudflare adelantó su objetivo de hoja de ruta poscuántica completa de 2029 a 2027. [4][5]
- El 11 de diciembre de 2026, la Comisión de Servicios Públicos de Nueva York ordenó a los servicios públicos críticos de electricidad, gas y vapor revisar el aviso de la NSA del 2 de diciembre y fijar como meta la adopción de PQC en sus sistemas más críticos para el 15 de marzo de 2027. [2]
- Cloudflare negó los rumores virales en redes sociales del 8 de diciembre de 2026 que alegaban que había sido hackeada, afirmando que operaba con normalidad y que no había sido comprometida. [7]

## Cronología

- 2024-08-13: NIST publicó una visión general de sus primeros estándares finalizados de criptografía poscuántica. [3]
- 2026-10-21: Se publicó NIST IR 8547, que detalla los plazos federales de transición a PQC (2030, 2031, 2035). [6]
- 2026-11-30: Anthropic publicó cuatro artículos matemáticos teóricos sobre criptografía basada en retículos. [5]
- 2026-12-01: Cloudflare publicó una evaluación que confirma que la PQC desplegada sigue siendo segura (73 % del tráfico humano cifrado con PQ). [5]
- 2026-12-02: La NSA emitió un aviso que insta a acelerar de inmediato la transición a PQC. [2][7]
- 2026-12-03: Cloudflare adelantó su objetivo de conjunto completo poscuántico de 2029 a 2027. [5]
- 2026-12-08: Cuentas de criptomonedas difundieron rumores no verificados de hackeo de Cloudflare, que la empresa negó. [7]
- 2026-12-11: La PSC de Nueva York emitió una orden de PQC con meta el 15 de marzo de 2027 para los sistemas críticos de servicios públicos. [2]

## Fuentes

1. What Is A Harvest Now Decrypt Later Attack?. IBM Think. publicado 2026-12-10. https://www.ibm.com/think/topics/harvest-now-decrypt-later (consultado 2026-12-18; tier 3: official site)
2. Order Directing Critical Utilities to Take Appropriate Actions in Response to Recent and Ongoing Developments in Cryptography. New York State Public Service Commission. publicado 2026-12-11. https://content.govdelivery.com/attachments/NYSDPSPO/2026/12/11/file_attachments/3894671/pr%2026115%20PSC%20Order%20Regarding%20Cybersecurity%20and%20AI%20Developments%20in%20Cryptography.pdf (consultado 2026-12-18; tier 2: academic or news)
3. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). publicado 2024-08-13. https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (consultado 2026-12-18; tier 1: government or public registry)
4. Post-quantum cryptography (PQC) - Cloudflare SSL/TLS docs. Cloudflare. publicado 2026-12-18. https://developers.cloudflare.com/ssl/post-quantum-cryptography/ (consultado 2026-12-18; tier 3: official site)
5. Post-quantum cryptography is still safe. Cloudflare Blog. publicado 2026-12-01. https://blog.cloudflare.com/pq-is-still-safe/ (consultado 2026-12-18; tier 3: official site)
6. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). publicado 2026-10-21. https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf (consultado 2026-12-18; tier 1: government or public registry)
7. Cloudflare denies it has been hacked after cryptobros spread rumors online. TechRadar. publicado 2026-12-11. https://www.techradar.com/pro/ai-has-many-scaremongers-and-naysayers-but-i-didnt-have-cryptobros-spreading-cloudflare-hack-rumors-on-my-bingo-card-for-2026 (consultado 2026-12-18; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Cosechar ahora, descifrar después." Versión 071edc68, 2026-12-18. https://mimirwiki.com/es/wiki/harvest-now-decrypt-later
---

Canonical page: [https://mimirwiki.com/es/wiki/harvest-now-decrypt-later](https://mimirwiki.com/es/wiki/harvest-now-decrypt-later)
