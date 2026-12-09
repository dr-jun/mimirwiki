---
title: "Criptografía poscuántica"
subtitle: "Algoritmos criptográficos diseñados para resistir ataques tanto de computadoras convencionales como de futuras computadoras cuánticas"
canonical_url: https://mimirwiki.com/es/wiki/post-quantum-cryptography
language: es
page_class: concept
revision_sha256: eafbc667dc5177f3c2572997b1dd14a2be8157d53333cce90490be3305b0ba05
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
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

> La criptografía poscuántica (PQC) comprende algoritmos de cifrado y firma digital diseñados para resistir ataques de computadoras convencionales y de futuras computadoras cuánticas. El NIST finalizó sus principales estándares (FIPS 203 ML-KEM, FIPS 204 ML-DSA y FIPS 205 SLH-DSA) en agosto de 2024 y publicó el informe de transición NIST IR 8547 en octubre de 2026. En diciembre de 2026, el NIST reafirmó su confianza en sus estándares de PQC mientras preparaba un calendario de retirada más rápido, y OpenAI y Anthropic adelantaron al primer semestre de 2027 el plazo previsto para su propia migración a la PQC.

La criptografía poscuántica (PQC) es una clase de algoritmos criptográficos diseñados para proteger la información electrónica frente a ataques tanto de computadoras convencionales como de futuras computadoras cuánticas a gran escala. Abarca mecanismos de encapsulación de claves para establecer claves secretas compartidas y esquemas de firma digital para autenticar los datos y a los firmantes. El Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST) finalizó sus tres primeros estándares de PQC, FIPS 203, FIPS 204 y FIPS 205, el 13 de agosto de 2024.

**También conocido como:** PQC, Criptografía resistente a ataques cuánticos

## Datos clave

- **Primeros estándares del NIST:** FIPS 203, FIPS 204, FIPS 205 (2024-08-13) [1]
- **Informe de transición del NIST:** NIST IR 8547 (2026-10-27) [2]
- **Orientaciones del NIST de diciembre de 2026:** Revisión del calendario de retirada y prioridad para los sistemas de alto riesgo (al 2026-12-03) [3]
- **Plazo previsto por OpenAI y Anthropic:** Primer semestre de 2027 (antes para los sistemas críticos) (al 2026-12-05) [6]
- **Funciones principales:** Encapsulación de claves y firmas digitales [1]

## Datos básicos

- **Sigla:** PQC [1]
- **Categoría:** Criptografía de clave pública [1]
- **Organismo de normalización:** Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST) [1]
- **Encapsulación de claves:** FIPS 203 (ML-KEM) [1]
- **Firma basada en retículas:** FIPS 204 (ML-DSA) [1]
- **Firma basada en funciones hash:** FIPS 205 (SLH-DSA) [1]
- **Orientaciones para la transición:** NIST IR 8547 (octubre de 2026) [2]
- **Modelo de amenazas:** Ataques clásicos, asistidos por IA y futuros ataques cuánticos [3]

## Panorama general de la criptografía poscuántica y su modelo de amenazas

La criptografía poscuántica (PQC) aborda el riesgo de que futuras computadoras cuánticas a gran escala o métodos avanzados de criptoanálisis puedan vulnerar sistemas de clave pública de uso generalizado, como RSA y la criptografía de curvas elípticas.[1][10] Migrar a la PQC implica sustituir sistemáticamente los mecanismos de intercambio de claves y firma digital heredados que se utilizan en redes, en la firma de software y en infraestructuras.[1][2]

Las agencias de seguridad también destacan la amenaza de «recolectar ahora y descifrar después» (Harvest Now, Decrypt Later), que consiste en recopilar datos cifrados hoy para descifrarlos cuando se disponga de mayor capacidad de cómputo o de métodos matemáticos más potentes.[9] El NIST coordina una iniciativa internacional de normalización con la industria, el sector académico y los gobiernos para sustituir los algoritmos vulnerables a ataques cuánticos en productos y protocolos.[1]

## Estándares de criptografía poscuántica del NIST

El 13 de agosto de 2024, el NIST publicó las versiones definitivas de sus tres primeros Estándares Federales de Procesamiento de Información (FIPS) para la criptografía poscuántica: FIPS 203 (ML-KEM, un mecanismo de encapsulación de claves basado en retículas modulares para establecer secretos compartidos), FIPS 204 (ML-DSA, un estándar de firma digital basado en retículas modulares) y FIPS 205 (SLH-DSA, un estándar de firma digital sin estado basado en funciones hash).[1]

En octubre de 2026, el NIST publicó el informe final NIST IR 8547 (*Transition to Post-Quantum Cryptography Standards*, «Transición a los estándares de criptografía poscuántica») para orientar a las organizaciones en el paso de los algoritmos vulnerables a ataques cuánticos a la PQC normalizada.[2] El 3 de diciembre de 2026, tras evaluar investigaciones recientes, el NIST reafirmó su confianza en la seguridad de sus estándares definitivos de PQC. También anunció que estaba reevaluando los estándares vulnerables a ataques cuánticos y que publicaría un calendario revisado para acelerar su retirada, con prioridad para los sistemas de alto riesgo y los sistemas críticos.[3]

## Orientaciones del Gobierno de Estados Unidos y declaraciones de la industria en diciembre de 2026

El 2 de diciembre de 2026, la Casa Blanca publicó una declaración conjunta sobre avances recientes en las capacidades criptográficas y de ciberseguridad. Las agencias de seguridad estadounidenses NSA, ONCD y CISA estimaron que los avances recientes en inteligencia artificial no suponían una amenaza inmediata y generalizada para la criptografía en uso. La NSA instó a acelerar la adopción de la PQC.[4][8][9][10] Ese mismo día, nueve grandes empresas tecnológicas (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI y Oracle) emitieron una declaración conjunta en apoyo de las orientaciones del Gobierno de Estados Unidos para acelerar la migración a los estándares de PQC del NIST.[5]

El 5 de diciembre de 2026, OpenAI y Anthropic publicaron el mismo comunicado conjunto. En él informaron de que, al probar modelos aún no publicados, sus equipos de investigación habían descubierto de manera independiente debilidades matemáticas preexistentes en algunos sistemas criptográficos que protegen Internet. Comunicaron sin demora los hallazgos al Gobierno de Estados Unidos, que hizo referencia a ellos el 2 de diciembre.[6][7] Según la evaluación de ambas empresas, los hallazgos no afectan a los estándares de PQC del NIST, no guardan relación con los artículos recientes de Anthropic sobre criptografía basada en retículas y no suponen una amenaza inmediata para el público.[6][7] Ambos laboratorios anunciaron que habían adelantado al primer semestre de 2027 la migración de sus propios sistemas, inicialmente prevista para dentro de varios años, y que los sistemas críticos completarían la migración antes. También restringieron el acceso a los hallazgos y mantuvieron en reserva los métodos de ataque y la cronología de los descubrimientos.[6][7][8]

## Detalles técnicos pendientes de confirmación al 6 de diciembre de 2026

Al 6 de diciembre de 2026, ni las agencias estadounidenses ni OpenAI y Anthropic habían identificado públicamente los algoritmos criptográficos heredados concretos que se ven afectados por las debilidades matemáticas comunicadas, las fechas exactas de los descubrimientos ni los métodos empleados.[6][7][8] La evaluación de que los hallazgos no afectan a los estándares de PQC del NIST ni suponen una amenaza inmediata para el público se basa en las declaraciones de los laboratorios y las agencias implicados. Sigue pendiente confirmar qué sistemas han completado efectivamente la migración en cada organización.[3][6]

## Preguntas frecuentes

### ¿Qué es la criptografía poscuántica?

La criptografía poscuántica (PQC) es un conjunto de algoritmos de clave pública diseñados para proteger el intercambio de claves y las firmas digitales frente a ataques tanto de computadoras convencionales como de futuras computadoras cuánticas a gran escala. [1][9]

### ¿Qué estándares de criptografía poscuántica ha finalizado el NIST?

El 13 de agosto de 2024, el NIST finalizó FIPS 203 (ML-KEM para la encapsulación de claves), FIPS 204 (ML-DSA para las firmas digitales basadas en retículas modulares) y FIPS 205 (SLH-DSA para las firmas digitales sin estado basadas en funciones hash). [1]

### ¿Qué anunciaron OpenAI y Anthropic el 5 de diciembre de 2026?

Anunciaron conjuntamente que, al probar modelos aún no publicados, sus equipos habían descubierto de manera independiente debilidades matemáticas preexistentes en algunos sistemas criptográficos de Internet y que las habían comunicado al Gobierno de Estados Unidos. Según su evaluación, los hallazgos no afectan a los estándares de PQC del NIST y no suponen una amenaza inmediata para el público. Ambas empresas adelantaron al primer semestre de 2027 el plazo previsto para su propia migración a la PQC. [6][7]

### ¿Cómo respondió el NIST a los informes de investigación criptográfica de diciembre de 2026?

El 3 de diciembre de 2026, el NIST reafirmó su confianza en sus estándares de PQC, instó a las organizaciones a dar prioridad a los sistemas de alto riesgo y a los sistemas críticos, y anunció que pronto publicaría un calendario revisado para acelerar la retirada de los algoritmos vulnerables a ataques cuánticos. [3]

## Frases citables

- El NIST publicó sus tres primeros estándares definitivos de criptografía poscuántica, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) y FIPS 205 (SLH-DSA), el 13 de agosto de 2024. [1]
- En octubre de 2026, el NIST publicó el informe final NIST IR 8547, que detalla la transición a los estándares de criptografía poscuántica. [2]
- El 3 de diciembre de 2026, el NIST reafirmó su confianza en sus estándares de PQC y anunció que preparaba un calendario revisado para acelerar la retirada de los estándares vulnerables a ataques cuánticos. [3]
- El 2 de diciembre de 2026, nueve empresas tecnológicas (Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI y Oracle) respaldaron las orientaciones del Gobierno de Estados Unidos para acelerar la migración a los estándares de PQC del NIST. [5]
- El 5 de diciembre de 2026, OpenAI y Anthropic anunciaron conjuntamente que adelantaban al primer semestre de 2027 su propia migración a la PQC y que los sistemas críticos completarían la migración antes. [6][7]

## Cronología

- 2024-08-13: El NIST finaliza sus tres primeros estándares de PQC: FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) y FIPS 205 (SLH-DSA). [1]
- 2026-10-27: El NIST publica el informe final IR 8547 sobre la transición a los estándares de criptografía poscuántica. [2]
- 2026-12-02: La Casa Blanca emite una declaración conjunta sobre los avances criptográficos y nueve empresas tecnológicas respaldan la aceleración de la migración a los estándares de PQC del NIST. [4][5]
- 2026-12-03: El NIST reafirma su confianza en sus estándares de PQC y anuncia que publicará un calendario revisado para acelerar la retirada de los estándares vulnerables. [3]
- 2026-12-05: OpenAI y Anthropic informan de que descubrieron de manera independiente debilidades matemáticas durante las pruebas de modelos aún no publicados y adelantan al primer semestre de 2027 el plazo previsto para su migración a la PQC. [6][7][8]

## Fuentes

1. NIST Releases First 3 Finalized Post-Quantum Encryption Standards. National Institute of Standards and Technology (NIST). publicado 2024-08-13. https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards (consultado 2026-12-06; tier 1: government or public registry)
2. NIST IR 8547: Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology (NIST). publicado 2026-10-27. https://csrc.nist.gov/pubs/ir/8547/final (consultado 2026-12-06; tier 1: government or public registry)
3. NIST Statement on Implications of Recent Research on Cryptographic Security. National Institute of Standards and Technology (NIST). publicado 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (consultado 2026-12-06; tier 1: government or public registry)
4. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. publicado 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (consultado 2026-12-06; tier 1: government or public registry)
5. Joint statement on transition to post-quantum cryptography. OpenAI. publicado 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (consultado 2026-12-06; tier 3: official site)
6. Joint statement from OpenAI and Anthropic on recent advances in cryptography. OpenAI. publicado 2026-12-05. https://openai.com/index/joint-statement-recent-advances-cryptography/ (consultado 2026-12-06; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publicado 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (consultado 2026-12-06; tier 3: official site)
8. OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'. TechCrunch. publicado 2026-12-05. https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/ (consultado 2026-12-06; tier 2: academic or news)
9. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. publicado 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (consultado 2026-12-06; tier 2: academic or news)
10. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. publicado 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (consultado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Criptografía poscuántica." Versión eafbc667, 2026-12-06. https://mimirwiki.com/es/wiki/post-quantum-cryptography
---

Canonical page: [https://mimirwiki.com/es/wiki/post-quantum-cryptography](https://mimirwiki.com/es/wiki/post-quantum-cryptography)
