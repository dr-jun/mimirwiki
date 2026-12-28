---
title: "Salvaguardas de criptoanálisis en IA"
subtitle: "Normas que impiden que Claude, ChatGPT y Gemini ayuden a vulnerar sistemas de cifrado de uso extendido"
canonical_url: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
language: es
page_class: concept
revision_sha256: 4ac93d8275f29422e9e8039e5e44c63560d79340eb3177601faf94f439288e4b
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards.md
  txt: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards.txt
  json: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards.json
  jsonld: https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards.jsonld
translations:
  en: https://mimirwiki.com/wiki/ai-cryptanalysis-safeguards
  ko: https://mimirwiki.com/ko/wiki/ai-cryptanalysis-safeguards
  ja: https://mimirwiki.com/ja/wiki/ai-cryptanalysis-safeguards
  zh: https://mimirwiki.com/zh/wiki/ai-cryptanalysis-safeguards
  de: https://mimirwiki.com/de/wiki/ai-cryptanalysis-safeguards
  fr: https://mimirwiki.com/fr/wiki/ai-cryptanalysis-safeguards
  pt: https://mimirwiki.com/pt/wiki/ai-cryptanalysis-safeguards
  ru: https://mimirwiki.com/ru/wiki/ai-cryptanalysis-safeguards
  it: https://mimirwiki.com/it/wiki/ai-cryptanalysis-safeguards
  hi: https://mimirwiki.com/hi/wiki/ai-cryptanalysis-safeguards
  ar: https://mimirwiki.com/ar/wiki/ai-cryptanalysis-safeguards
---

> Canonical page: [https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards)

# Salvaguardas de criptoanálisis en IA

> En diciembre de 2026, Anthropic (8 de diciembre), OpenAI (17 de diciembre) y Google (27 de diciembre) restringieron por separado sus modelos de IA para evitar que ayudaran en nuevos ataques contra sistemas de cifrado de uso extendido o en los problemas matemáticos que los sustentan. Las salvaguardas surgieron tras revelarse que modelos inéditos habían ayudado a detectar debilidades en ciertos sistemas criptográficos actuales, aunque tanto las agencias gubernamentales como las empresas señalaron que los hallazgos no suponían una amenaza inmediata para el público.

Las salvaguardas de criptoanálisis en IA son normas de uso y filtros automatizados que Anthropic, OpenAI y Google introdujeron en diciembre de 2026 para impedir que sus modelos de inteligencia artificial ayuden a descubrir nuevas formas de vulnerar el cifrado que protege la banca, la mensajería y otros sistemas en línea. El criptoanálisis es el estudio de cómo descifrar sistemas criptográficos sin conocer la clave. Las normas prohíben este tipo de solicitudes y los filtros las bloquean o las redirigen a un modelo anterior. El aprendizaje y el uso de la criptografía siguen estando permitidos.

**También conocido como:** salvaguardas de criptoanálisis, restricciones criptográficas en IA, salvaguardas de criptoanálisis de Gemini, salvaguardas de criptoanálisis de Claude

## Datos clave

- **Anthropic:** En vigor desde el 8 de diciembre de 2026; menos del 0,006 % de las sesiones de Claude Opus afectadas (estimación de la empresa) (al 2026-12-08) [2]
- **OpenAI:** Prohibición en las políticas de uso vigente desde el 17 de diciembre de 2026 (al 2026-12-17) [5]
- **Google:** El despliegue comenzó el 27 de diciembre de 2026 en Gemini 4 Carbon y Gemini 4 Neon (al 2026-12-27) [1]
- **Migración propia de las empresas al cifrado poscuántico:** Primer semestre de 2027 (Anthropic y OpenAI) [7]
- **Carta abierta solicitando acceso para investigadores:** 338 firmas (22 de diciembre de 2026) (al 2026-12-22) [12]

## Datos básicos

- **Tipo:** Normas de políticas de uso y filtros automatizados para modelos de IA [2]
- **Fecha de inicio en Anthropic:** 2026-12-08 (ampliada el 2026-12-21) [2]
- **Fecha de inicio en OpenAI:** 2026-12-17 (programa piloto anunciado el 2026-12-21) [5]
- **Fecha de inicio en Google:** 2026-12-27 (despliegue inicial) [1]
- **Antecedente clave:** Aviso de agencias de EE. UU. del 2 de dic.; comunicado de Anthropic y OpenAI del 5 de dic. [7]
- **Límite de alcance:** Solo se aplica a los clientes de las tres empresas [12]
- **Carta de investigadores:** 338 firmas al 22 de diciembre de 2026 [12]

## Salvaguardas de criptoanálisis en IA introducidas por Anthropic, OpenAI y Google

[Anthropic](https://mimirwiki.com/es/wiki/anthropic), [OpenAI](https://mimirwiki.com/es/wiki/openai) y Google introdujeron salvaguardas de criptoanálisis en IA en ese orden durante diciembre de 2026.[1][2][5] La siguiente tabla compara lo publicado por cada empresa.[1][2][5]

| Empresa | Inicio | Modelos | Qué se prohíbe | Efecto previsto según la empresa |
| --- | --- | --- | --- | --- |
| Anthropic | 2026-12-08 [2] | Claude Opus 5.5, Fable 5.2 y Mythos 5.2 [2] | Desarrollar formas nuevas o mejoradas de vulnerar el cifrado de uso extendido, incluidos esquemas antiguos, o resolver los problemas matemáticos en los que se basa [3] | Menos del 0,006 % de las sesiones de Opus [2] |
| OpenAI | 2026-12-17 [5] | Todos los modelos sujetos a sus políticas de uso (Usage Policies) [5] | Desarrollar o mejorar ataques contra sistemas de cifrado de uso extendido, incluido el trabajo matemático que impulse de manera directa y sustancial dicho ataque [5] | Sin cifra especificada en la política [5] |
| Google | 2026-12-27 [1] | Gemini 4 Carbon y [Gemini 4 Neon](https://mimirwiki.com/es/wiki/gemini-4-neon) inicialmente [1] | Vulnerar el cifrado de uso extendido, debilitar los problemas matemáticos complejos que lo sustentan o realizar trabajos de teoría de la complejidad que afecten al cifrado [1] | Un número limitado de solicitudes muy específicas [1] |

Anthropic endureció sus filtros el 21 de diciembre de 2026 con [Claude Opus 5.6 y Sonnet 5.6](https://mimirwiki.com/es/wiki/claude-5-6). Estos filtros reaccionan ante la mayor parte de la investigación en criptografía, teoría de números, teoría de la complejidad y algoritmos cuánticos, así como ante algunos trabajos en geometría algebraica y combinatoria, y redirigen dichas solicitudes a Opus 5.5 o Sonnet 5.5.[4] Asimismo, Anthropic limitó este tipo de actividad dentro de la empresa a un pequeño equipo encargado de probar y reparar sistemas de cifrado con fines defensivos.[4] Google anunció que actualizará su Política de Usos Prohibidos de IA Generativa (Generative AI Prohibited Use Policy) para enunciar la prohibición con mayor claridad.[1]

Las salvaguardas cubren únicamente a los clientes de estas tres empresas. No se aplican a los modelos de otras compañías ni a los modelos de pesos abiertos (open-weight models) que los usuarios ejecutan en sus propios servidores.[12]

## Qué actividades siguen permitidas bajo las salvaguardas de criptoanálisis en IA

Bajo las salvaguardas de criptoanálisis en IA, las tres empresas siguen permitiendo que los usuarios aprendan sobre cifrado y lo utilicen.[1][3][5]

- **Anthropic:** Permite aprender, enseñar, explicar investigaciones de dominio público, usar e implementar criptografía, diseñar nuevos esquemas criptográficos y trabajar en matemáticas no relacionadas.[3]
- **OpenAI:** Permite explicar investigaciones de dominio público, usar criptografía, diseñar nuevos esquemas criptográficos y realizar investigaciones matemáticas ajenas a ataques contra sistemas de uso extendido.[5]
- **Google:** Indica que los usuarios aún pueden migrar código a [criptografía poscuántica](https://mimirwiki.com/es/wiki/post-quantum-cryptography) (nuevo cifrado diseñado para resistir a las computadoras cuánticas), proteger software mediante bibliotecas criptográficas, realizar auditorías de seguridad, estudiar criptografía académica convencional y redactar o verificar demostraciones matemáticas.[1]

Los filtros también pueden detener trabajos legítimos. Google señaló que ocasionalmente pueden producirse rechazos innecesarios y que está perfeccionando sus filtros.[1] Anthropic advirtió que sus filtros podrían bloquear el diseño de nuevos sistemas de cifrado y la investigación matemática que se solape con ellos, como la teoría de números.[2]

## Por qué se introdujeron las salvaguardas de criptoanálisis en IA en diciembre de 2026

El 2 de diciembre de 2026, la Oficina del Director Nacional de Ciberseguridad de Estados Unidos (ONCD), la Agencia de Seguridad Nacional (NSA) y la Agencia de Ciberseguridad y Seguridad de las Infraestructuras (CISA) emitieron un comunicado conjunto en el que señalaban que empresas estadounidenses de IA habían notificado descubrimientos que afectaban a ciertos sistemas criptográficos actualmente en uso.[8] Las agencias evaluaron que esos recientes avances en IA no representaban una "amenaza inmediata y generalizada" para dicha criptografía, al tiempo que instaron a la industria y al gobierno a actualizar con rapidez la infraestructura digital.[8]

Tres días después, el 5 de diciembre de 2026, Anthropic y OpenAI publicaron un comunicado conjunto informando de que investigadores de ambas empresas, mientras probaban modelos inéditos, habían encontrado por separado debilidades en parte de la criptografía que protege internet.[7] Según las dos compañías, las debilidades residen en las matemáticas subyacentes y siempre han existido. Afirmaron que dichas vulnerabilidades no afectan a los estándares poscuánticos del Instituto Nacional de Estándares y Tecnología (NIST) y que no suponen una amenaza inmediata para el público.[7] Ni las empresas ni las agencias especificaron cuál era el cifrado afectado.[8][12] Ambas compañías anunciaron que migrarían sus propios sistemas a [criptografía poscuántica](https://mimirwiki.com/es/wiki/post-quantum-cryptography) durante el primer semestre de 2027.[7]

## Revisión gubernamental y calendario poscuántico del NIST

El 3 de diciembre de 2026, el NIST declaró que mantiene la confianza en sus estándares de criptografía poscuántica y que prevé publicar un calendario acelerado para retirar progresivamente los sistemas de cifrado antiguos vulnerables a las computadoras cuánticas.[9]

Por otra parte, The Next Web resumió un informe de Reuters del 6 de diciembre de 2026 basado en dos fuentes anónimas, según el cual la NSA estaba sopesando propuestas para exigir habilitaciones de seguridad gubernamentales en trabajos criptográficos sensibles del sector de la IA, limitar hasta qué punto los usuarios comerciales de IA pueden sondear sistemas de cifrado en busca de fallos y otorgar a la agencia acceso prioritario a los hallazgos relevantes.[10] Reuters señaló que no podía determinar si esas propuestas se convertirían en normas gubernamentales oficiales ni cómo se harían cumplir.[10]

## Respuestas de los investigadores en criptografía y de las empresas

El 11 de diciembre de 2026, investigadores en criptografía publicaron una carta abierta pidiendo a Anthropic y OpenAI que facilitaran el acceso a modelos de frontera (frontier models) bajo salvaguardas acotadas contra el uso indebido.[11] La carta argumentaba que los defensores también necesitan detectar y corregir debilidades antes que los atacantes y que, dado que los adversarios pueden recurrir a otros modelos, imponer restricciones amplias a los defensores puede otorgar ventaja a los atacantes.[11] Para el 22 de diciembre de 2026, 338 personas habían firmado a título personal (207 académicos, 71 profesionales del sector y 60 estudiantes o investigadores posdoctorales), entre ellos el coinventor de la criptografía de clave pública Martin Hellman y los diseñadores de AES Joan Daemen y Vincent Rijmen.[12]

El 21 de diciembre de 2026, la junta directiva de la Asociación Internacional para la Investigación Criptológica (IACR) se opuso a la supervisión gubernamental y a las habilitaciones de seguridad para la investigación independiente, y reclamó en su lugar un acceso amplio para los investigadores y una vía para apelar el bloqueo de trabajos legítimos.[12] Ese mismo día, Anthropic explicó que comenzaba con filtros estrictos porque un solo intento exitoso de eludirlos podría comprometer la privacidad en todo internet, y que planea acotarlos más adelante.[4] OpenAI, en su anuncio de [GPT-6.2 Cyber](https://mimirwiki.com/es/wiki/gpt-6-cyber), indicó que planea un programa piloto llamado Daybreak for Cryptography para ampliar paso a paso el acceso de los investigadores, aunque sin fijar una fecha de inicio.[6][12]

## Preguntas frecuentes

### ¿Qué son las salvaguardas de criptoanálisis en IA?

Las salvaguardas de criptoanálisis en IA son normas de uso y filtros automatizados que Anthropic, OpenAI y Google introdujeron en diciembre de 2026. Impiden que los modelos de inteligencia artificial de estas empresas ayuden a encontrar nuevas formas de vulnerar sistemas de cifrado de uso extendido o a resolver los problemas matemáticos en los que se sustentan. [1][2][5]

### ¿Seguirán ChatGPT, Claude o Gemini respondiendo preguntas sobre criptografía?

Sí. ChatGPT, Claude y Gemini siguen explicando investigaciones publicadas y ayudando a los usuarios a aprender sobre cifrado, aplicarlo en software y migrar código a estándares poscuánticos. Las solicitudes que parezcan buscar nuevos ataques pueden ser bloqueadas, y Claude Opus 5.6 y Sonnet 5.6 redirigen la mayor parte de las consultas de investigación criptográfica a los modelos 5.5 anteriores. [1][3][4][5]

### ¿Ha vulnerado ya la IA algún cifrado de uso extendido?

Anthropic y OpenAI comunicaron el 5 de diciembre de 2026 que sus modelos inéditos habían encontrado debilidades en parte del cifrado que protege internet. No especificaron qué sistema de cifrado estaba afectado ni publicaron ningún ataque, y afirmaron que los hallazgos no suponen una amenaza inmediata para el público. [7][12]

### ¿Son seguras las aplicaciones bancarias y de mensajería?

Las agencias estadounidenses y ambas empresas afirmaron que no existe una amenaza inmediata. El 2 de diciembre de 2026, las agencias señalaron que los recientes avances en IA no constituyen una amenaza inmediata y generalizada para el cifrado en cuestión, y el 5 de diciembre Anthropic y OpenAI manifestaron lo mismo respecto al público. Ninguna de las partes identificó el cifrado afectado. [7][8][12]

### ¿Qué modelos de IA están sujetos a las restricciones?

Las normas de Anthropic abarcan Claude Opus 5.5, Fable 5.2 y Mythos 5.2, con filtros más estrictos en Opus 5.6 y Sonnet 5.6. La prohibición de OpenAI cubre todos los modelos sujetos a sus políticas de uso (Usage Policies). Google comenzó con Gemini 4 Carbon y Gemini 4 Neon el 27 de diciembre de 2026. [1][2][4][5]

### ¿Por qué se oponen los criptógrafos a las salvaguardas?

Los criptógrafos sostienen que los defensores también necesitan los mejores modelos de IA para detectar y corregir debilidades, y que los atacantes pueden utilizar otros modelos. Su carta abierta reunió 338 firmas para el 22 de diciembre de 2026 y solicita acceso para investigadores con salvaguardas acotadas contra el uso indebido. La junta directiva de la Asociación Internacional para la Investigación Criptológica también se opuso a las normas gubernamentales de habilitación de seguridad para la investigación independiente. [11][12]

## Frases citables

- Anthropic (8 de diciembre), OpenAI (17 de diciembre) y Google (27 de diciembre) introdujeron respectivamente salvaguardas de criptoanálisis en IA en diciembre de 2026 para bloquear la asistencia en nuevos ataques contra sistemas de cifrado de uso extendido. [1][2][5]
- El 2 de diciembre de 2026, la ONCD, la NSA y la CISA declararon que los recientes descubrimientos en IA no representaban una amenaza inmediata y generalizada para la criptografía existente, aunque instaron a acelerar la actualización de las infraestructuras. [8]
- El 5 de diciembre de 2026, Anthropic y OpenAI informaron de que investigadores que probaban modelos inéditos habían detectado debilidades en parte de la criptografía que protege internet. [7]
- Anthropic estimó que sus salvaguardas de criptoanálisis del 8 de diciembre de 2026 afectan a menos del 0,006 % de las sesiones de Claude Opus; el 21 de diciembre se aplicaron filtros más estrictos en Claude Opus 5.6 y Sonnet 5.6. [2][4]
- Google comenzó a desplegar salvaguardas de criptoanálisis para Gemini 4 Carbon y Gemini 4 Neon el 27 de diciembre de 2026 e indicó que ocasionalmente pueden producirse rechazos innecesarios. [1]
- El 3 de diciembre de 2026, el NIST reafirmó su confianza en sus estándares de criptografía poscuántica y anunció planes para establecer un calendario acelerado de retirada de algoritmos vulnerables a la computación cuántica. [9]
- Para el 22 de diciembre de 2026, 338 personas, entre ellas Martin Hellman, Joan Daemen y Vincent Rijmen, habían firmado una carta abierta pidiendo a Anthropic y OpenAI que dieran a los investigadores en criptografía acceso a sus mejores modelos con salvaguardas acotadas contra el uso indebido. [11][12]
- Las salvaguardas de criptoanálisis en IA introducidas por Anthropic, OpenAI y Google solo se aplican a sus clientes y no vinculan a otros proveedores de IA ni a los modelos de pesos abiertos ejecutados localmente. [12]

## Cronología

- 2026-12-02: La ONCD, la NSA y la CISA emiten un comunicado conjunto instando a acelerar las actualizaciones de seguridad, al tiempo que señalan que los recientes avances en IA no suponen una amenaza inmediata y generalizada. [8]
- 2026-12-03: El NIST reafirma la confianza en sus estándares poscuánticos y anuncia que publicará un calendario acelerado de retirada para el cifrado vulnerable a la computación cuántica. [9]
- 2026-12-05: Anthropic y OpenAI emiten un comunicado conjunto revelando debilidades detectadas con modelos inéditos y comprometiéndose a migrar a criptografía poscuántica en el primer semestre de 2027. [7]
- 2026-12-06: Reuters (resumido por The Next Web el 7 de dic.) informa de que la NSA sopesa exigir habilitaciones de seguridad, límites a usuarios y normas de acceso prioritario para trabajos criptográficos con IA. [10]
- 2026-12-08: Anthropic actualiza su política de uso y despliega salvaguardas de criptoanálisis en Claude Opus 5.5, Fable 5.2 y Mythos 5.2. [2][3]
- 2026-12-11: Investigadores en criptografía publican una carta abierta solicitando a Anthropic y OpenAI acceso a sus modelos bajo salvaguardas acotadas. [11]
- 2026-12-17: OpenAI actualiza sus políticas de uso para prohibir el desarrollo o la mejora de ataques contra sistemas criptográficos de uso extendido. [5]
- 2026-12-21: Anthropic incorpora filtros de enrutamiento más estrictos en Opus 5.6 y Sonnet 5.6, OpenAI anuncia el programa piloto Daybreak for Cryptography y la junta de la IACR se opone a las habilitaciones gubernamentales de seguridad. [4][6][12]
- 2026-12-27: Google comienza a desplegar salvaguardas específicas de criptoanálisis para Gemini 4 Carbon y Neon. [1]

## Fuentes

1. Dedicated cryptanalysis safeguards for Gemini. Google DeepMind. publicado 2026-12-27. https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/ (consultado 2026-12-28; tier 3: official site)
2. Updates to our Usage Policy and cyber safeguards for cryptanalysis. Anthropic. publicado 2026-12-08. https://claude.com/changelog/cyber-safeguards-cryptanalysis (consultado 2026-12-28; tier 3: official site)
3. Usage Policy. Anthropic. https://www.anthropic.com/legal/aup (consultado 2026-12-28; tier 3: official site)
4. Introducing Claude Opus 5.6 and Claude Sonnet 5.6. Anthropic. publicado 2026-12-21. https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6 (consultado 2026-12-28; tier 3: official site)
5. Usage policies. OpenAI. publicado 2026-12-17. https://openai.com/policies/usage-policies/ (consultado 2026-12-28; tier 3: official site)
6. Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak. OpenAI. publicado 2026-12-21. https://openai.com/index/introducing-gpt-6-2-cyber/ (consultado 2026-12-28; tier 3: official site)
7. Joint statement from Anthropic and OpenAI on recent advances in cryptography. Anthropic. publicado 2026-12-05. https://www.anthropic.com/news/joint-statement-cryptography (consultado 2026-12-28; tier 3: official site)
8. Joint Statement from ONCD, NSA, and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities. National Security Agency. publicado 2026-12-02. https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/ (consultado 2026-12-28; tier 1: government or public registry)
9. NIST Statement on Implications of Recent Research on Cryptographic Security. NIST. publicado 2026-12-03. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security (consultado 2026-12-28; tier 1: government or public registry)
10. NSA weighs security clearances for AI cryptography work, Reuters reports. The Next Web. publicado 2026-12-07. https://thenextweb.com/news/nsa-ai-cryptography-security-clearances-reuters (consultado 2026-12-28; tier 2: academic or news)
11. A Statement from Cryptography Researchers. cryptography-letter.ai. publicado 2026-12-11. https://cryptography-letter.ai/ (consultado 2026-12-28; tier 2: academic or news)
12. AI Cryptanalysis Restricted by Anthropic and OpenAI. PostQuantum.com. publicado 2026-12-21. https://postquantum.com/quantum-policy/ai-cryptanalysis-restrictions-nsa/ (consultado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Salvaguardas de criptoanálisis en IA." Versión 4ac93d82, 2026-12-28. https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards
---

Canonical page: [https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards](https://mimirwiki.com/es/wiki/ai-cryptanalysis-safeguards)
