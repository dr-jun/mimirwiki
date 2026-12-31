---
title: "Criptografía poscuántica"
subtitle: "Qué cifrado se retira, cuándo y qué lo reemplaza"
canonical_url: https://mimirwiki.com/es/wiki/post-quantum-cryptography
language: es
page_class: concept
revision_sha256: 0991bd98536e293eeb79bab963a5c7576fe986f1ac2e19b8f5567f70866dbba9
date_modified: 2026-12-31
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/es/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/es/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/es/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  de: https://mimirwiki.com/de/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

> Canonical page: [https://mimirwiki.com/es/wiki/post-quantum-cryptography](https://mimirwiki.com/es/wiki/post-quantum-cryptography)

# Criptografía poscuántica

> La criptografía poscuántica (PQC) es un cifrado diseñado para resistir a las computadoras cuánticas y, según el calendario del NIST del 30 de diciembre de 2026, las curvas de uso extendido P-256 y Ed25519 se permiten para nuevos usos solo hasta el 31 de diciembre de 2027. El NIST planea marcar RSA como desaconsejado después del 31 de diciembre de 2028 y no permitir el cifrado de clave pública vulnerable a la computación cuántica después del 31 de diciembre de 2032. Los estándares de reemplazo son ML-KEM, ML-DSA y SLH-DSA. Este calendario sustituye a las fechas de 2030 y 2035 fijadas en octubre de 2026. Las organizaciones pueden seguir utilizando AES.

La criptografía poscuántica (PQC, por sus siglas en inglés) es un conjunto de métodos de cifrado y firma digital diseñados para resistir ataques tanto de las computadoras actuales como de las futuras computadoras cuánticas. La criptografía de clave pública permite que dos computadoras acuerden una clave secreta compartida o verifiquen su identidad mutuamente, y la PQC reemplaza los métodos antiguos de clave pública que las futuras computadoras cuánticas podrían vulnerar. El Instituto Nacional de Estándares y Tecnología de Estados Unidos (National Institute of Standards and Technology, NIST), la agencia federal de normalización, publicó sus tres primeros estándares definitivos de PQC en agosto de 2024.

**También conocido como:** PQC, Criptografía resistente a la computación cuántica, PQC del NIST

## Datos clave

- **Primeros estándares PQC del NIST:** ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205), 13 de agosto de 2024 [4]
- **Fecha límite de nuevo uso para P-256 y Ed25519:** No permitidas después del 31 de diciembre de 2027 (desaconsejadas en diciembre de 2026) (al 2026-12-30) [1]
- **Fecha en que se desaconseja RSA:** Desaconsejado después del 31 de diciembre de 2028 (2048 bits o más) (al 2026-12-30) [2]
- **Meta de retiro total:** Previsto como no permitido después del 31 de diciembre de 2032 (al 2026-12-30) [1]
- **Estado de AES y SHA-2:** AES y SHA-256, SHA-384 y SHA-512 siguen siendo aceptables (al 2026-12-30) [10]
- **Plazos federales prioritarios:** Intercambio de claves para el 31 dic. 2030; firmas para el 31 dic. 2031 (EO 14412) [6]

## Datos básicos

- **Abreviatura:** PQC [1]
- **Organismo de normalización:** Instituto Nacional de Estándares y Tecnología (National Institute of Standards and Technology, NIST) [4]
- **Estándar de intercambio de claves:** ML-KEM (FIPS 203) [1]
- **Estándar de firma basada en retículos:** ML-DSA (FIPS 204) [1]
- **Estándar de firma basada en hash:** SLH-DSA (FIPS 205) [1]
- **Publicación de los primeros estándares:** 13 de agosto de 2024 [4]
- **Calendario revisado del NIST:** 30 de diciembre de 2026 [1]
- **Desaconsejadas de inmediato:** Curvas elípticas de menos de 384 bits (incluidas P-256 y Ed25519) (al 2026-12-30) [1]
- **No permitidos de inmediato:** Firma DSA; Diffie-Hellman de cuerpo finito con parámetros de tipo FIPS 186 (al 2026-12-30) [10]
- **P-256 y Ed25519 no permitidas:** Después del 31 de diciembre de 2027 (excepción para verificación heredada) (al 2026-12-30) [1]
- **RSA y P-384+ desaconsejados:** Después del 31 de diciembre de 2028 (al 2026-12-30) [1]
- **Prohibición general prevista:** Después del 31 de diciembre de 2032 (al 2026-12-30) [1]
- **Cifrado sin cambios:** AES (FIPS 197) sigue siendo aceptable para todos los usos (al 2026-12-30) [2]
- **Compatibilidad de intercambio de claves en navegadores:** Chrome 131+, Edge 131+, Firefox 132+ (escritorio), Safari 26+ (al 2026-06-24) [11]

## Qué es la criptografía poscuántica

La criptografía poscuántica (PQC) protege los mensajes y las cuentas digitales contra ataques tanto de las computadoras actuales como de las futuras computadoras cuánticas.[5] La seguridad cotidiana en línea depende de la criptografía de clave pública.[5] La criptografía de clave pública permite que dos computadoras acuerden una clave secreta compartida o confirmen la identidad de la otra cuando se conectan por primera vez.[5]

Entre los métodos comunes de clave pública se encuentran RSA y la criptografía de curva elíptica, que abarca curvas de uso extendido denominadas P-256 y Ed25519.[1] Los sitios web y las aplicaciones también utilizan firmas digitales, que son valores que demuestran quién envió los datos y acreditan que el contenido permaneció intacto.[5]

Los investigadores advierten que una futura computadora cuántica podría resolver los problemas matemáticos en los que se basan RSA y el cifrado de curva elíptica mucho más rápido que las computadoras ordinarias.[1][5] Las agencias de seguridad también señalan los ataques de recolectar ahora y descifrar después (harvest now, decrypt later), en los que los atacantes guardan datos cifrados hoy para desbloquearlos más adelante con una computadora cuántica.[5][6] Para prepararse con antelación, el Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST), la agencia federal de normalización, publicó sus tres primeros estándares definitivos de PQC el 13 de agosto de 2024.[4]

## Calendario de criptografía poscuántica del NIST

El 30 de diciembre de 2026, el NIST actualizó sus páginas de transiciones de algoritmos criptográficos (Cryptographic Algorithm Transitions) con un calendario acelerado para retirar el cifrado de clave pública vulnerable a la computación cuántica.[1][2] La siguiente tabla resume las fechas de estado del NIST al 30 de diciembre de 2026.[1][2][10]

| Cuándo | Algoritmo | Estado |
| --- | --- | --- |
| Ahora (diciembre de 2026) | Criptografía de curva elíptica de menos de 384 bits (incluidas P-256 y Ed25519) | Desaconsejado |
| Ahora (diciembre de 2026) | Firmas digitales DSA | No permitido |
| Ahora (diciembre de 2026) | Diffie-Hellman de cuerpo finito con parámetros de tipo FIPS 186 | No permitido |
| Después del 31 de diciembre de 2027 | Criptografía de curva elíptica de menos de 384 bits | No permitido (se exceptúan la verificación heredada y la lectura de datos antiguos protegidos) |
| Después del 31 de diciembre de 2028 | RSA (2048 bits o más) y curvas elípticas de 384 bits o más (P-384 y superiores) | Desaconsejado |
| Después del 31 de diciembre de 2032 | Todo el cifrado de clave pública vulnerable a la computación cuántica | Previsto como no permitido |

El NIST define cada estado con precisión en su guía de transición.[2] Desaconsejado (deprecated) significa que una organización aún puede utilizar el algoritmo, aunque este conlleva un riesgo de seguridad que el usuario debe evaluar.[2] No permitido (disallowed) significa que una organización ya no puede utilizar el algoritmo para ese propósito.[2] El uso heredado (legacy use) permite verificar firmas antiguas o recalcular claves únicamente para datos que los sistemas protegieron con anterioridad.[2]

Este calendario del 30 de diciembre reemplaza el plan anterior del Informe Interno (Internal Report, IR) 8547 del NIST, del 27 de octubre de 2026.[1][9] Ese informe de octubre había fijado que RSA y la criptografía de curva elíptica pasarían a estar desaconsejados después de 2030 y no permitidos después de 2035.[9] El NIST indicó el 30 de diciembre de 2026 que los estados y las fechas de su página de transiciones sustituyen a las directrices de SP 800-131A y NIST IR 8547.[1]

## Qué reemplaza al cifrado heredado en la criptografía poscuántica

El NIST publicó tres estándares poscuánticos definitivos el 13 de agosto de 2024 para reemplazar el intercambio de claves y las firmas digitales vulnerables a la computación cuántica.[4] La siguiente tabla relaciona tareas habituales de seguridad con los algoritmos anteriores y sus reemplazos del NIST.[1][2][4]

| Tarea | Algoritmo actual | Estándar de reemplazo |
| --- | --- | --- |
| Establecer una clave secreta compartida | Diffie-Hellman de curva elíptica (ECDH), RSA | ML-KEM (FIPS 203) |
| Firmas digitales | ECDSA, Ed25519, RSA | ML-DSA (FIPS 204) |
| Firmas digitales basadas en hash | ECDSA, Ed25519, RSA | SLH-DSA (FIPS 205) |
| Cifrar datos con una clave compartida | AES | Seguir usando AES |

ML-KEM (FIPS 203) y ML-DSA (FIPS 204) se basan en problemas matemáticos de retículos, mientras que SLH-DSA (FIPS 205) se basa en funciones hash.[4][5] Ambas familias matemáticas están diseñadas para seguir siendo difíciles tanto para las computadoras clásicas como para las cuánticas.[5]

Las organizaciones no necesitan reemplazar el cifrado simétrico que protege los datos almacenados o el tráfico de red mediante una clave compartida.[2] El NIST mantiene AES (FIPS 197) como aceptable para todos los usos al 30 de diciembre de 2026.[2] El NIST también mantiene las funciones hash SHA-256, SHA-384 y SHA-512 como aceptables para todos los usos.[10]

## Qué aconsejan migrar primero las agencias de EE. UU. a la criptografía poscuántica

El 30 de diciembre de 2026, cinco agencias del gobierno de Estados Unidos emitieron una declaración conjunta de seguimiento sobre la criptografía poscuántica.[3] La declaración enumera estas cinco agencias.[3]

- **ODNI:** Oficina del Director de Inteligencia Nacional (Office of the Director of National Intelligence), que coordina la inteligencia de Estados Unidos.[3]
- **ONCD:** Oficina del Director Nacional de Ciberseguridad (Office of the National Cyber Director), la oficina de política cibernética de la Casa Blanca.[3]
- **NSA:** Agencia de Seguridad Nacional (National Security Agency), la agencia de inteligencia de defensa de Estados Unidos.[3]
- **CISA:** Agencia de Ciberseguridad y Seguridad de las Infraestructuras (Cybersecurity and Infrastructure Security Agency), la agencia federal de ciberdefensa.[3]
- **NIST:** Instituto Nacional de Estándares y Tecnología (National Institute of Standards and Technology), la agencia federal de normalización.[3]

La declaración conjunta identificó dos niveles de urgencia para los sistemas sensibles.[3]

- **Mitigación inmediata (más vulnerables):** DSA, grupos Diffie-Hellman desaconsejados como los grupos IKE 22, 23 y 24, y criptografía basada en emparejamientos de curvas elípticas.[3]
- **Transición rápida:** Criptografía de curva elíptica sobre cuerpos primos distinta de P-384 o P-521, incluidas ECDH P-256, ECDSA P-256 y Ed25519.[3]

Las agencias aconsejaron a las organizaciones dar prioridad a los activos de alto valor y a los datos que deben permanecer en secreto durante muchos años.[3] También destacaron las claves utilizadas para sistemas de autenticación y confianza y los sistemas expuestos a internet.[3] La declaración constituye una recomendación para el sector privado: señala que las agencias aconsejan e instan encarecidamente a realizar la migración.[3]

Las agencias federales de Estados Unidos ya enfrentan plazos formales en virtud de la Orden Ejecutiva 14412 (Executive Order 14412), firmada el 22 de junio de 2026.[6] La orden exige que las agencias federales migren los activos de alto valor y los sistemas de alto impacto al intercambio de claves PQC a más tardar el 31 de diciembre de 2030.[6] Las agencias deben migrar esos mismos sistemas a firmas digitales PQC a más tardar el 31 de diciembre de 2031.[6] Los sistemas de seguridad nacional siguen el paquete Commercial National Security Algorithm (CNSA) 2.0 de la NSA, utilizando CNSA 1.0 hasta que CNSA 2.0 esté listo.[3]

## Por qué se adelantaron los plazos de la criptografía poscuántica y qué hacen los usuarios cotidianos

En 2026, laboratorios estadounidenses de IA de frontera divulgaron debilidades matemáticas en parte del cifrado tradicional de clave pública, lo que motivó una declaración conjunta de la Casa Blanca el 2 de diciembre de 2026.[1][3][7] El 5 de diciembre de 2026, OpenAI y Anthropic informaron que las pruebas de modelos de IA no publicados revelaron debilidades matemáticas preexistentes en parte de la criptografía utilizada en internet.[8] Ambas firmas comunicaron esos hallazgos al gobierno de Estados Unidos.[8] Ambas empresas afirmaron que los hallazgos no representan una amenaza inmediata para el público y no afectan a los estándares PQC del NIST, al tiempo que reservaron los métodos de ataque y las fechas de descubrimiento.[8]

El NIST evaluó la investigación y declaró el 30 de diciembre de 2026 que mantiene su confianza en sus estándares PQC definitivos.[1] Al mismo tiempo, las agencias estadounidenses instaron a las organizaciones a migrar a PQC con mayor urgencia y una priorización clara.[3] El NIST señala que nadie sabe cuándo aparecerá una computadora cuántica capaz de romper el cifrado actual.[5] Las estimaciones de los expertos van desde unos pocos años hasta unas pocas décadas.[5]

Para los usuarios cotidianos de internet, los principales navegadores y sistemas operativos ya incluyen de forma predeterminada el intercambio de claves poscuántico cuando el sitio web de destino también admite PQC.[9][11] La documentación de Cloudflare actualizada el 24 de junio de 2026 detalla la compatibilidad predeterminada con el intercambio de claves poscuántico en los principales navegadores.[11]

- **Chrome:** Versión 131 y posteriores.[11]
- **Edge:** Versión 131 y posteriores.[11]
- **Firefox:** Versión 132 y posteriores en escritorio.[11]
- **Safari:** Versión 26 y posteriores, incluidos iOS 26 y macOS 26.[11]

Las firmas digitales poscuánticas siguen en planificación para Chrome y aún no se han implementado en Safari, Edge ni Firefox.[11] Las personas que usan estas versiones de navegador o posteriores obtienen intercambio de claves poscuántico sin cambiar ninguna configuración.[11]

## Preguntas frecuentes

### ¿Qué es la criptografía poscuántica?

La criptografía poscuántica (PQC) es un conjunto de algoritmos de cifrado y firma digital creados para resistir ataques tanto de las computadoras actuales como de las futuras computadoras cuánticas. El NIST publicó sus tres primeros estándares definitivos de PQC en agosto de 2024 para reemplazar métodos antiguos de cifrado de clave pública como RSA y la criptografía de curva elíptica. [1][4][5]

### ¿Cuándo dejarán de permitirse P-256 y Ed25519 según el calendario poscuántico del NIST?

Según el calendario poscuántico del NIST del 30 de diciembre de 2026, P-256 y Ed25519 dejarán de estar permitidas para nuevas firmas e intercambio de claves después del 31 de diciembre de 2027. El NIST ya marcó las curvas elípticas de menos de 384 bits como desaconsejadas en diciembre de 2026, dejando únicamente la verificación heredada y el acceso a datos antiguos protegidos después de 2027. [1][2]

### ¿Cuándo retirará el NIST el algoritmo RSA en favor de la criptografía poscuántica?

El NIST planea marcar las claves RSA de 2048 bits o más como desaconsejadas después del 31 de diciembre de 2028 y no permitir ningún cifrado de clave pública vulnerable a la computación cuántica después del 31 de diciembre de 2032. Este calendario del 30 de diciembre de 2026 reemplaza el plan del NIST de octubre de 2026, que había fijado que pasarían a estar desaconsejados después de 2030 y no permitidos después de 2035. [1][2][9]

### ¿Qué reemplaza a RSA y a las curvas elípticas en la criptografía poscuántica?

El NIST reemplaza el intercambio de claves mediante RSA y curvas elípticas con ML-KEM (FIPS 203) y reemplaza las firmas digitales con RSA y curvas elípticas por ML-DSA (FIPS 204) o SLH-DSA (FIPS 205). El NIST aprobó de forma definitiva los tres estándares el 13 de agosto de 2024. [1][4]

### ¿La criptografía poscuántica reemplaza a AES?

La criptografía poscuántica no reemplaza a AES porque AES cifra los datos con una clave simétrica compartida en lugar de matemáticas de clave pública. El NIST mantiene AES (FIPS 197) como aceptable para todos los usos al 30 de diciembre de 2026, junto con las funciones hash SHA-256, SHA-384 y SHA-512. [2][10]

### ¿Los usuarios habituales de internet deben hacer algo respecto a la criptografía poscuántica?

Los usuarios habituales de internet que utilizan un navegador reciente ya cuentan con criptografía poscuántica sin cambiar ninguna configuración. Chrome 131+, Edge 131+, Firefox 132+ de escritorio y Safari 26+ activan el intercambio de claves poscuántico de forma predeterminada, el cual funciona cuando el servidor del sitio web también lo admite. [9][11]

## Frases citables

- El NIST aprobó de forma definitiva sus tres primeros estándares de criptografía poscuántica, ML-KEM (FIPS 203), ML-DSA (FIPS 204) y SLH-DSA (FIPS 205), el 13 de agosto de 2024. [4]
- El 30 de diciembre de 2026, el NIST marcó como desaconsejada la criptografía de curva elíptica de menos de 384 bits, incluidas P-256 y Ed25519, y estableció que no se permitirá su nuevo uso después del 31 de diciembre de 2027. [1][2]
- Según el calendario del NIST del 30 de diciembre de 2026, RSA (2048 bits o más) y las curvas elípticas de 384 bits o más pasan a estar desaconsejados después del 31 de diciembre de 2028, y está previsto que los algoritmos de clave pública vulnerables a la computación cuántica dejen de permitirse después del 31 de diciembre de 2032. [1][2]
- El NIST declaró el 30 de diciembre de 2026 que su calendario actualizado de transiciones de algoritmos criptográficos sustituye a las directrices de transición de 2030 y 2035 contenidas en NIST IR 8547 y SP 800-131A. [1][9]
- El NIST clasifica AES (FIPS 197) y las funciones hash SHA-256, SHA-384 y SHA-512 como aceptables para todos los usos al 30 de diciembre de 2026. [2][10]
- El 30 de diciembre de 2026, ODNI, ONCD, NSA, CISA y NIST aconsejaron la mitigación inmediata de DSA, los grupos Diffie-Hellman desaconsejados y la criptografía de curva elíptica basada en emparejamientos. [3]
- La Orden Ejecutiva 14412, firmada el 22 de junio de 2026, ordena a las agencias federales de Estados Unidos migrar los activos de alto valor y los sistemas de alto impacto al intercambio de claves poscuántico a más tardar el 31 de diciembre de 2030 y a las firmas digitales a más tardar el 31 de diciembre de 2031. [6]
- El 5 de diciembre de 2026, OpenAI y Anthropic declararon conjuntamente que las debilidades matemáticas halladas al probar modelos no publicados no afectan a los estándares poscuánticos del NIST ni representan una amenaza inmediata para el público. [8]

## Cronología

- 2024-08-13: El NIST publica sus tres primeros estándares definitivos de criptografía poscuántica: ML-KEM (FIPS 203), ML-DSA (FIPS 204) y SLH-DSA (FIPS 205). [4]
- 2026-06-22: La Casa Blanca emite la Orden Ejecutiva 14412, que fija plazos de migración poscuántica en 2030 y 2031 para los sistemas prioritarios federales de Estados Unidos. [6]
- 2026-10-27: El NIST publica el informe final IR 8547, que establece inicialmente que el cifrado de clave pública vulnerable a la computación cuántica pasará a estar desaconsejado después de 2030 y no permitido después de 2035. [9]
- 2026-12-02: La Casa Blanca emite una declaración conjunta sobre avances recientes en capacidades criptográficas y de ciberseguridad. [7]
- 2026-12-05: Anthropic y OpenAI informan conjuntamente haber hallado debilidades matemáticas en parte de la criptografía de internet durante pruebas de modelos no publicados, y precisan que los estándares PQC del NIST no se ven afectados. [8]
- 2026-12-30: El NIST publica su calendario acelerado de transición de algoritmos para 2027, 2028 y 2032, y cinco agencias estadounidenses publican prioridades de seguimiento para la migración. [1][2][3]

## Fuentes

1. Cryptographic Algorithm Transitions. National Institute of Standards and Technology (NIST). publicado 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions (consultado 2026-12-31; tier 1: government or public registry)
2. Cryptographic Algorithm Transitions - Transition Timelines. National Institute of Standards and Technology (NIST). publicado 2026-12-30. https://csrc.nist.gov/projects/crypto-transitions/timelines (consultado 2026-12-31; tier 1: government or public registry)
3. USG Follow-Up Joint Statement on Post Quantum Cryptography. National Institute of Standards and Technology (NIST). publicado 2026-12-30. https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography (consultado 2026-12-31; tier 1: government or public registry)
4. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). publicado 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (consultado 2026-12-31; tier 1: government or public registry)
5. What Is Post-Quantum Cryptography?. National Institute of Standards and Technology (NIST). https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography (consultado 2026-12-31; tier 1: government or public registry)
6. Securing the Nation Against Advanced Cryptographic Attacks. The White House. publicado 2026-06-22. https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/ (consultado 2026-12-31; tier 1: government or public registry)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publicado 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (consultado 2026-12-31; tier 1: government or public registry)
8. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publicado 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (consultado 2026-12-31; tier 3: official site)
9. NIST Finalizes Its Post-Quantum Transition Plan, Deprecating RSA and ECC at All Approved Key Sizes After 2030. PostQuantum.com. publicado 2026-10-28. https://postquantum.com/security-pqc/nist-ir-8547-final/ (consultado 2026-12-31; tier 2: academic or news)
10. U.S. Government Issues Accelerated PQC Migration Timelines and Specific Algorithm Warnings Following Frontier SI Lab Disclosures. Quantum Computing Report. publicado 2026-12-30. https://quantumcomputingreport.com/u-s-government-issues-accelerated-pqc-migration-timelines-and-specific-algorithm-warnings-following-frontier-si-lab-disclosures/ (consultado 2026-12-31; tier 2: academic or news)
11. PQC support. Cloudflare. publicado 2026-06-24. https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/ (consultado 2026-12-31; tier 3: official site)

## Citar esta página

Mimirwiki. "Criptografía poscuántica." Versión 0991bd98, 2026-12-31. https://mimirwiki.com/es/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/es/wiki/post-quantum-cryptography](https://mimirwiki.com/es/wiki/post-quantum-cryptography)
