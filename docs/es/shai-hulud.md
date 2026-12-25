---
title: "Shai-Hulud (gusano de la cadena de suministro)"
subtitle: "Familia de gusanos autopropagables de la cadena de suministro de software dirigida a npm, GitHub y credenciales de desarrolladores"
canonical_url: https://mimirwiki.com/es/wiki/shai-hulud
language: es
page_class: entity
revision_sha256: 3af619c26a1aa594a8c1645dee47da72266406c4606e08cbaaaf850247f41181
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/shai-hulud.md
  txt: https://mimirwiki.com/es/wiki/shai-hulud.txt
  json: https://mimirwiki.com/es/wiki/shai-hulud.json
  jsonld: https://mimirwiki.com/es/wiki/shai-hulud.jsonld
translations:
  en: https://mimirwiki.com/wiki/shai-hulud
  ko: https://mimirwiki.com/ko/wiki/shai-hulud
  ja: https://mimirwiki.com/ja/wiki/shai-hulud
  zh: https://mimirwiki.com/zh/wiki/shai-hulud
  de: https://mimirwiki.com/de/wiki/shai-hulud
  fr: https://mimirwiki.com/fr/wiki/shai-hulud
  pt: https://mimirwiki.com/pt/wiki/shai-hulud
  ru: https://mimirwiki.com/ru/wiki/shai-hulud
  it: https://mimirwiki.com/it/wiki/shai-hulud
  hi: https://mimirwiki.com/hi/wiki/shai-hulud
  ar: https://mimirwiki.com/ar/wiki/shai-hulud
---

> Canonical page: [https://mimirwiki.com/es/wiki/shai-hulud](https://mimirwiki.com/es/wiki/shai-hulud)

# Shai-Hulud (gusano de la cadena de suministro)

> Shai-Hulud es una familia de gusanos autopropagables de la cadena de suministro surgida en septiembre de 2025 que roba credenciales de npm, GitHub y la nube para infectar paquetes adicionales de forma automática. Las oleadas posteriores incluyeron Shai-Hulud 2.0, Mini Shai-Hulud (en npm y PyPI) y ChainDrop en agosto de 2026. La atribución general sigue sin confirmarse, y los defensores recomiendan deshabilitar los scripts de instalación, rotar secretos y emplear tokens de corta duración.

Shai-Hulud es una familia de gusanos autopropagables de la cadena de suministro de software observada por primera vez en septiembre de 2025, dirigida al ecosistema de paquetes npm y a las canalizaciones de CI/CD de desarrolladores. En lugar de depender únicamente del typosquatting aislado, las variantes recolectan credenciales de desarrolladores, repositorios y servicios en la nube de máquinas infectadas o ejecutores de compilación y vuelven a publicar automáticamente versiones contaminadas de paquetes derivados accesibles mediante esos tokens. Entre finales de 2025 y agosto de 2026, los investigadores de seguridad documentaron múltiples oleadas, incluidas Shai-Hulud 2.0, Mini Shai-Hulud (que abarca tanto npm como PyPI) y la campaña ChainDrop de agosto de 2026. La autoría general de las campañas sigue sin confirmarse, aunque Unit 42 de Palo Alto Networks atribuyó las oleadas de Mini Shai-Hulud de mayo de 2026 a TeamPCP, señalando al mismo tiempo que la actividad de imitadores complica la atribución.

**También conocido como:** Shai-Hulud, Shai-Hulud 2.0, Mini Shai-Hulud, ChainDrop

## Datos clave

- **Primera oleada observada:** 15 de septiembre de 2025 (más de 180 paquetes npm en 24 h) [2]
- **Escala de la oleada ChainDrop:** Más de 400 paquetes distintos (Veracode/Unit 42) / más de 1.300 versiones de paquetes (CSA) (al 2026-08-06) [1]
- **Ecosistemas afectados:** npm (todas las oleadas); PyPI también afectado en mayo de 2026 con Mini Shai-Hulud [3]
- **Estado de la atribución:** Sin confirmar en general; Unit 42 atribuyó las oleadas de mayo de 2026 a TeamPCP (al 2026-07-15) [4]

## Datos básicos

- **Categoría:** Familia de gusanos autopropagables de la cadena de suministro de software [1]
- **Primera oleada documentada:** 2025-09-15 (npm) [2]
- **Oleadas con nombre:** Shai-Hulud, Shai-Hulud 2.0, Shai-Hulud: The Third Coming, Mini Shai-Hulud, ChainDrop [1]
- **Registros objetivo:** npm (principal), PyPI (oleada de mayo de 2026) [3]
- **Fase de ejecución:** Scripts del ciclo de vida del paquete (postinstall / preinstall) [2]
- **Objetivos principales:** Tokens de npm, tokens de GitHub, credenciales de nube y CI/CD, hooks locales de IDE [6]
- **Atribución:** Sin confirmar en general; se ha observado actividad de imitadores [4]
- **Organismos informantes clave:** CSA Singapur, AWS Security, Microsoft, Unit 42, Veracode [1]

## Variantes de Shai-Hulud y cronología documentada de las campañas

Los avisos de seguridad distinguen varias oleadas entre septiembre de 2025 y agosto de 2026, señalando diferencias en las métricas de alcance (paquetes distintos frente a versiones publicadas) y en el modo en que los investigadores clasifican las variantes posteriores.[1][3][4]

| Campaña / nombre | Periodo reportado | Alcance reportado por las fuentes | Clasificación en la fuente |
| --- | --- | --- | --- |
| Shai-Hulud (inicial) | 15 de septiembre de 2025 | Más de 180 paquetes npm en 24 horas (AWS) | Oleada inicial de gusano autopropagable (posterior al compromiso independiente de Chalk/Debug del 8 de septiembre que afectó a 18 paquetes) |
| Shai-Hulud 2.0 | Del 24 de nov. al 1 de dic. de 2025 | Cientos de paquetes npm, incluidas cuentas de mantenedores vinculadas a Zapier, PostHog y Postman (Microsoft) | Segunda gran oleada que incorporó ejecución en `preinstall` y cargas útiles basadas en Bun |
| Shai-Hulud: The Third Coming | Iniciada el 22 de abril de 2026 | Señalada por Unit 42 (recuento de paquetes no especificado en el resumen) | Campaña independiente de abril de 2026 que hacía referencia al nombre Shai-Hulud |
| Mini Shai-Hulud | 29 de abril y 11 de mayo de 2026 | Más de 170 paquetes npm y 2 paquetes PyPI en 404 versiones (Microsoft) | Resurgimiento rastreado por Microsoft que abarcó npm y PyPI de forma simultánea |
| ChainDrop | Principios de agosto de 2026 (aviso del 6 de ago.) | Más de 400 paquetes distintos (Veracode, Unit 42) o más de 1.300 versiones de paquetes / 2.000 millones de descargas mensuales (CSA Singapur), incl. `keyv`, `cacheable`, `flat-cache` | CSA la denomina una "variante de la familia de malware Shai-Hulud"; Veracode cita a Microsoft identificándola como una "variante de Mini Shai-Hulud" |

La atribución general de la oleada inicial de Shai-Hulud, Shai-Hulud 2.0 y ChainDrop no está confirmada en los avisos revisados.[1][2][3] Unit 42 de Palo Alto Networks atribuyó dos oleadas de Mini Shai-Hulud de mayo de 2026 a `TeamPCP`, advirtiendo al mismo tiempo que la actividad de imitadores dificulta cada vez más las atribuciones posteriores.[4]

## Mecanismo conceptual y evolución de Shai-Hulud

A diferencia de los paquetes aislados de typosquatting, un gusano de la cadena de suministro instrumentaliza los flujos de trabajo estándar de instalación de paquetes y las identidades de mantenedores de confianza.[2][5]

- **Activación inicial durante la instalación:** Las primeras infecciones de septiembre de 2025 aprovecharon los hooks `postinstall`, mientras que Shai-Hulud 2.0, Mini Shai-Hulud y ChainDrop pasaron a emplear scripts de ciclo de vida `preinstall` o dependencias opcionales, de modo que el código se ejecuta automáticamente durante la instalación rutinaria de dependencias antes de que se realicen pruebas o revisiones.[2][3][6]
- **Recolección de credenciales:** Una vez en ejecución dentro de la estación de trabajo de un desarrollador o de un ejecutor de CI/CD, las variantes inspeccionan archivos, puntos de enlace de metadatos en la nube o (en el caso de ChainDrop, según Unit 42) la memoria activa del ejecutor de compilación en busca de tokens de publicación de npm, tokens de GitHub, credenciales de nube, secretos de Kubernetes/Vault y claves SSH.[3][5][6]
- **Autopropagación y persistencia:** Los tokens de publicación recuperados se utilizan para descargar paquetes dependientes legítimos, inyectar el cargador (loader) sin alterar de forma visible la funcionalidad esperada, incrementar el número de versión de parche y volver a publicarlos.[5][6] Las variantes posteriores también establecieron persistencia dentro de herramientas locales de desarrollo, como los hooks de configuración de VS Code o Claude Code, crearon repositorios de respaldo en GitHub para la exfiltración de datos (suplantando en ocasiones nombres de desarrolladores reconocidos en los metadatos de confirmación o incluyendo descripciones que hacían referencia a Shai-Hulud) y, en ChainDrop, consultaron contratos inteligentes de Ethereum para localizar dinámicamente la infraestructura de mando y control (command-and-control).[1][3][5][6]

Asimismo, Veracode advirtió que múltiples oleadas de ChainDrop contaban con firmas válidas de procedencia (provenance) o de SLSA, lo que demuestra que no basta con verificar la presencia de una firma para detectar versiones comprometidas cuando estas se publican utilizando credenciales robadas de mantenedores legítimos.[5]

## Controles defensivos y recomendaciones de respuesta ante incidentes frente a Shai-Hulud

Los avisos de CSA Singapur, AWS Security, Microsoft, Unit 42 de Palo Alto Networks y Veracode coinciden en recomendar controles preventivos en capas y una rápida contención de credenciales, en lugar de limitarse al análisis puntual de vulnerabilidades.[1][2][3][4][5][6]

- **Control de ejecución e higiene de dependencias:** Deshabilitar los scripts automáticos del ciclo de vida durante la instalación (`--ignore-scripts`) cuando sea viable, exigir archivos de bloqueo de dependencias (lockfiles) fijados a versiones verificadas o hashes SHA de confirmación, aplicar periodos de espera (cooldown) antes de adoptar versiones recién publicadas, mantener actualizadas las listas de materiales de software y de canalizaciones (SBOM y PBOM), y ejecutar análisis continuos de composición de software (SCA) o cortafuegos de paquetes en repositorios y canalizaciones de CI/CD.[1][5][6]
- **Refuerzo de credenciales:** Eliminar los tokens de publicación y de nube de larga duración en favor de la autenticación de corta duración mediante OpenID Connect (OIDC) y la publicación de confianza (trusted publishing) de npm, aplicar permisos de mínimo privilegio a las identidades de CI/CD, y exigir autenticación multifactor resistente al phishing (como WebAuthn en lugar de usar únicamente TOTP) junto con la verificación de firmas de confirmación.[2][3][6]
- **Contención y recuperación tras la exposición:** Tratar cualquier estación de trabajo o ejecutor de compilación que haya instalado un paquete afectado como potencialmente comprometido; aislarlo y reconstruirlo a partir de fuentes limpias, revocar y rotar de inmediato todos los secretos accesibles de npm, GitHub, nube, SSH, Kubernetes y Vault, y auditar los repositorios de GitHub, los flujos de trabajo de Actions y los hooks de herramientas de desarrollo en busca de adiciones no autorizadas o repositorios con marcadores de Shai-Hulud.[1][2][3][5]
- **Supervisión del tráfico saliente y del tiempo de ejecución:** Restringir el tráfico de red saliente (egress) desde los ejecutores de CI/CD, utilizar agentes de compilación efímeros y correlacionar la telemetría de endpoints, contenedores y entornos de ejecución para detectar lanzamientos inesperados de scripts o anomalías en el acceso a secretos.[3][6]

## Límites de la información y detalles no confirmados sobre Shai-Hulud

Hasta el 23 de diciembre de 2026, varios datos públicos clave siguen sin confirmarse en los avisos oficiales.[1][4] En primer lugar, ninguna acusación policial ni atribución concluyente conjunta entre agencias identifica a los operadores detrás del gusano Shai-Hulud inicial de septiembre de 2025, de Shai-Hulud 2.0 o de la campaña ChainDrop de agosto de 2026, y Unit 42 señaló específicamente que la actividad de imitadores difumina la atribución.[1][4] En segundo lugar, las pérdidas económicas totales entre las organizaciones afectadas a nivel mundial no se han recopilado públicamente en los avisos revisados.[1][5]

En tercer lugar, los recuentos de paquetes reportados varían según si los avisos contabilizan paquetes distintos (por ejemplo, más de 400 en Veracode y Unit 42 para ChainDrop) o versiones individuales publicadas (más de 1.300 versiones de paquetes en CSA Singapur), y las fuentes revisadas no anuncian un calendario firme para el bloqueo totalmente automatizado de paquetes maliciosos en npm y PyPI.[1][5][6]

## Preguntas frecuentes

### ¿Se considera a ChainDrop parte de la familia Shai-Hulud?

Sí, según la formulación de los avisos oficiales. CSA Singapur describe a ChainDrop como una variante autopropagable de la familia de malware Shai-Hulud, y Veracode cita a Inteligencia de Amenazas de Microsoft (Microsoft Threat Intelligence) identificándola como una variante de Mini Shai-Hulud. [1][5]

### ¿Quién está detrás de Shai-Hulud y ChainDrop?

La atribución general de la oleada inicial de Shai-Hulud, Shai-Hulud 2.0 y ChainDrop sigue sin confirmarse en los avisos revisados. Unit 42 de Palo Alto Networks atribuyó las oleadas de Mini Shai-Hulud de mayo de 2026 a TeamPCP, advirtiendo al mismo tiempo que la actividad de imitadores complica las atribuciones futuras. [1][4]

### ¿Garantizan las firmas de procedencia o de SLSA que un paquete esté a salvo de ChainDrop?

No. Veracode informó que aparecieron firmas válidas de procedencia/SLSA en múltiples oleadas de ChainDrop debido a que se utilizaron credenciales legítimas de mantenedores para publicar las actualizaciones maliciosas. [5]

### ¿Cuáles son las defensas prioritarias recomendadas por las agencias de seguridad?

Las recomendaciones principales incluyen deshabilitar los scripts del ciclo de vida de instalación (`--ignore-scripts`), fijar dependencias y aplicar periodos de espera para paquetes nuevos, adoptar OIDC de corta duración o la publicación de confianza de npm con autenticación de dos factores (2FA) basada en WebAuthn, aislar y reconstruir los ejecutores de CI/CD comprometidos, y rotar de inmediato todos los tokens y secretos en la nube accesibles. [1][2][3][6]

## Frases citables

- El gusano inicial de npm Shai-Hulud surgió el 15 de septiembre de 2025, comprometiendo más de 180 paquetes npm en 24 horas según AWS Security. [2]
- Microsoft documentó Shai-Hulud 2.0 (del 24 de noviembre al 1 de diciembre de 2025) y el resurgimiento de Mini Shai-Hulud del 11 de mayo de 2026, que abarcó más de 170 paquetes npm y 2 paquetes PyPI en 404 versiones maliciosas. [3]
- CSA Singapur clasifica a ChainDrop (agosto de 2026) como una variante de la familia Shai-Hulud que afectó a más de 1.300 versiones de paquetes npm con un total combinado de 2.000 millones de descargas mensuales; Veracode y Unit 42 citan más de 400 paquetes distintos. [1][5][6]
- La autoría general de Shai-Hulud y ChainDrop no está confirmada, aunque Unit 42 atribuyó las oleadas de Mini Shai-Hulud de mayo de 2026 a TeamPCP señalando a la vez actividad de imitadores. [4]
- Veracode informó que múltiples oleadas de ChainDrop portaban firmas válidas de procedencia/SLSA, por lo que la verificación de firmas por sí sola no impidió el compromiso. [5]
- Los defensores recomiendan deshabilitar los scripts del ciclo de vida (`--ignore-scripts`), rotar las credenciales expuestas, adoptar OIDC de corta duración y publicación de confianza con 2FA basada en WebAuthn, y exigir ejecutores de CI/CD efímeros junto con seguimiento de SBOM/PBOM. [1][2][3][6]

## Cronología

- 2025-09-08: Un compromiso independiente de mantenedores de npm en Chalk/Debug afecta a 18 paquetes (una semana antes de Shai-Hulud). [2]
- 2025-09-15: El gusano autopropagable inicial de npm Shai-Hulud compromete más de 180 paquetes en 24 horas. [2]
- 2025-11-24: Shai-Hulud 2.0 comienza a utilizar hooks preinstall y cargas útiles basadas en Bun (observado hasta el 1 de diciembre de 2025). [3]
- 2026-04-22: Unit 42 observa una campaña que utiliza la cadena 'Shai-Hulud: The Third Coming', seguida de Mini Shai-Hulud el 29 de abril. [4]
- 2026-05-11: Microsoft documenta el resurgimiento de Mini Shai-Hulud que abarca tanto npm como PyPI (404 versiones maliciosas). [3]
- 2026-08-06: CSA Singapur emite el aviso AD-2026-009 sobre la variante ChainDrop que afecta a keyv y paquetes npm relacionados. [1]

## Fuentes

1. Ongoing npm Supply Chain Attack Affecting Keyv and Related Packages ("Shai-Hulud" Worm). Cyber Security Agency of Singapore (CSA). publicado 2026-08-06. https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (consultado 2026-12-23; tier 1: government or public registry)
2. Defending against supply chain attacks like Chalk/Debug and the Shai-Hulud worm. AWS Security Blog. publicado 2025-10-02. https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm/ (consultado 2026-12-23; tier 2: academic or news)
3. Shai-Hulud 2.0: Guidance for detecting, investigating, and defending against the supply chain attack. Microsoft Security Blog. publicado 2025-12-09. https://www.microsoft.com/en-us/security/blog/2025/12/09/shai-hulud-2-0-guidance-for-detecting-investigating-and-defending-against-the-supply-chain-attack/ (consultado 2026-12-23; tier 2: academic or news)
4. The npm Threat Landscape: Attack Surface and Mitigations (Updated July 15). Palo Alto Networks Unit 42. publicado 2026-07-15. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (consultado 2026-12-23; tier 2: academic or news)
5. What To Do About ChainDrop and Software Supply Chain Security. Veracode Threat Research. publicado 2026-08-07. https://www.veracode.com/blog/chaindrop-npm-supply-chain-worm/ (consultado 2026-12-23; tier 2: academic or news)
6. Connecting the Dots: Securing the Overlooked Corners of the Software Development Lifecycle (SDLC) Supply Chain. Palo Alto Networks Unit 42. publicado 2026-08-21. https://unit42.paloaltonetworks.com/sdlc-supply-chain/ (consultado 2026-12-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Shai-Hulud (gusano de la cadena de suministro)." Versión 3af619c2, 2026-12-23. https://mimirwiki.com/es/wiki/shai-hulud
---

Canonical page: [https://mimirwiki.com/es/wiki/shai-hulud](https://mimirwiki.com/es/wiki/shai-hulud)
