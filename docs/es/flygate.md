---
title: "FlyGate"
subtitle: "Flujo de trabajo de agentes de IA de código abierto que conecta la predicción de unión farmacológica previa a la comercialización y la revisión de eventos adversos poscomercialización"
canonical_url: https://mimirwiki.com/es/wiki/flygate
language: es
page_class: entity
revision_sha256: f62375b401cebfe0a9acdf8f940865eee43b156e1981e149d54d1912ba0bbbc8
date_modified: 2026-12-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/flygate.md
  txt: https://mimirwiki.com/es/wiki/flygate.txt
  json: https://mimirwiki.com/es/wiki/flygate.json
  jsonld: https://mimirwiki.com/es/wiki/flygate.jsonld
translations:
  en: https://mimirwiki.com/wiki/flygate
  ko: https://mimirwiki.com/ko/wiki/flygate
  ja: https://mimirwiki.com/ja/wiki/flygate
  zh: https://mimirwiki.com/zh/wiki/flygate
  de: https://mimirwiki.com/de/wiki/flygate
  fr: https://mimirwiki.com/fr/wiki/flygate
  pt: https://mimirwiki.com/pt/wiki/flygate
  ru: https://mimirwiki.com/ru/wiki/flygate
  it: https://mimirwiki.com/it/wiki/flygate
  hi: https://mimirwiki.com/hi/wiki/flygate
  ar: https://mimirwiki.com/ar/wiki/flygate
---

> Canonical page: [https://mimirwiki.com/es/wiki/flygate](https://mimirwiki.com/es/wiki/flygate)

# FlyGate

> FlyGate es un flujo de trabajo de agentes de IA de código abierto bajo licencia Apache-2.0 que vincula la predicción de unión previa a la comercialización (FlyDiscovery) con el triaje de eventos adversos de FAERS de la FDA poscomercialización (FlyVigilance) y un crítico de afirmaciones de tres etapas. El equipo FlyGate ganó el hackatón celebrado junto con AI Day Seoul en noviembre de 2026 y recibió un sistema NVIDIA DGX Spark. Según los materiales del proyecto, las métricas de evaluación son reproducciones autoinformadas, no monitoreo en vivo ni asesoramiento clínico.

FlyGate (Project-FlyGate) es un proyecto de software de IA agéntica de código abierto (Apache-2.0) desarrollado en Corea del Sur que conecta la predicción de unión fármaco-diana previa a la comercialización (FlyDiscovery) y la revisión de eventos adversos posterior a la comercialización (FlyVigilance) en un único flujo de trabajo diseñado para rechazar afirmaciones que vayan más allá de la evidencia de respaldo. Su código fuente y su documentación están publicados en GitHub con un panel web en flygate.kr y una interfaz de línea de comandos (CLI) local que requiere una clave de API de NVIDIA.

**También conocido como:** Project-FlyGate, FlyDiscovery, FlyVigilance

## Datos clave

- **Licencia:** Apache-2.0 (código abierto) [5]
- **Módulos:** FlyDiscovery (precomercialización) + FlyVigilance (poscomercialización) [5]
- **Premio de hackatón:** Ganador (NVIDIA DGX Spark) en el hackatón de AI Day Seoul 2026 (finales el 10 de noviembre de 2026) (al 2026-11-15) [1]
- **Alcance de datos FAERS (autoinformado):** 2012T4 a 2026T2 (55 trimestres; 17.585.242 casos únicos) (al 2026-09-28) [6]
- **Requisitos de ejecución:** macOS, Linux o Windows WSL; Python 3.10+; clave de API de NVIDIA (clave de TypeSafe opcional) [5]

## Datos básicos

- **Nombre del proyecto:** FlyGate (Project-FlyGate) [5]
- **Componentes:** FlyDiscovery (precomercialización) y FlyVigilance (poscomercialización) [5]
- **Licencia:** Apache-2.0 [5]
- **Composición del equipo:** Equipo de 5 personas integrado por investigadores de IA médica y descubrimiento de fármacos y un farmacéutico en ejercicio [2]
- **Premio:** Ganador del hackatón, receptor de NVIDIA DGX Spark (AI Day Seoul 2026) (al 2026-11-15) [1]
- **Tecnologías principales:** NVIDIA Nemotron, BioNeMo NIM, Agent Skills, NemoClaw/OpenShell/OpenClaw, TypeSafe AI Jev [7]
- **Sitio web:** https://flygate.kr/ [4]
- **Repositorio:** github.com/Team-FlyGate/Project-FlyGate [5]

## Descripción general de FlyGate, composición del equipo y premio del hackatón de 2026

**FlyGate** (`Project-FlyGate`) es un proyecto de agentes de IA de código abierto (Apache-2.0) que vincula el análisis de unión de candidatos a fármacos previo a la comercialización y la revisión de eventos adversos poscomercialización en un solo flujo de trabajo, utilizando una capa crítica para bloquear conclusiones que excedan la evidencia citada.[4][5] Según Digital Insight (11 de noviembre de 2026), Team FlyGate es un equipo de cinco personas compuesto por investigadores de IA médica y descubrimiento de fármacos y un farmacéutico en ejercicio; la documentación del proyecto describe además trayectorias que abarcan el análisis de biodatos, la ómica unicelular y espacial, la investigación de IA en patología y radiología, la ciencia de datos hospitalarios y la revisión especializada en el ámbito farmacéutico.[2][5]

En noviembre de 2026, FlyGate ganó un hackatón coorganizado por [NVIDIA](https://mimirwiki.com/es/wiki/nvidia) y Fastcampus (Day1Company), cuyas finales se celebraron el 10 de noviembre de 2026 en COEX, Seúl, durante el evento NVIDIA AI Day Seoul 2026.[1][2] Según el blog oficial de NVIDIA (fechado el 15 de noviembre de 2026 en la página) y Blockchain.News (16 de noviembre de 2026), cinco finalistas desarrollaron agentes utilizando el entorno de ejecución OpenShell, y el equipo ganador, FlyGate, recibió un sistema NVIDIA DGX Spark.[1][3]

Las fuentes emplean diferentes nombres para el evento del hackatón:[1][2][3][4] - **Blog oficial de NVIDIA** (15 de noviembre de 2026) y **Blockchain.News** (16 de noviembre de 2026): "Hangul Day hackathon" (hackatón del Día del Hangul, coorganizado con Fastcampus).[1][3] - **Digital Insight** (11 de noviembre de 2026): "Agentic AI 해커톤" (Agentic AI Hackathon), celebrado dentro del programa Agentic AI 10x Bootcamp Community Day de NVIDIA AI Day Seoul 2026.[2] - **Sitio y repositorio del proyecto** (`flygate.kr`, README de GitHub): "NVIDIA Korea Agentic AI Hackathon 2026" (y "NVIDIA Agentic AI Hackathon 2026" en los gráficos del premio).[4][5]

## Arquitectura de dos etapas de FlyGate y pila tecnológica de NVIDIA

Según la documentación de arquitectura del proyecto (`ARCHITECTURE.md`, v3.0.0, fechada el 28 de septiembre de 2026), FlyGate combina dos módulos a través de la CLI `flygate` dentro de un despliegue de **NVIDIA NemoClaw**, **OpenClaw** y **OpenShell**, utilizando el empaquetado **NVIDIA Agent Skills**.[5][7] Las reglas deterministas y las consultas SQL gestionan las verificaciones que no requieren generación de lenguaje, un modelo de juicio no autorregresivo (**Jev** de TypeSafe AI) devuelve probabilidades para preguntas fijas en una sola pasada, y los modelos de lenguaje **NVIDIA Nemotron** se encargan de redactar memorandos de evaluación, estructurar formularios nacionales coreanos y realizar comprobaciones de seguridad.[5][7]

- **Paso 1: FlyDiscovery (precomercialización)**: Utiliza el inhibidor aprobado de PARP1 **niraparib** como caso de demostración e invoca en secuencia modelos **NVIDIA BioNeMo NIM**: **MSA-Search** (alineamiento múltiple de secuencias), **OpenFold3** (predicción de estructura proteína-ligando), **DiffDock** (acoplamiento de pose de unión) y **Boltz-2** (predicción de afinidad de unión), seguidos de un crítico de tres etapas impulsado por **NVIDIA Nemotron 3 Super** para la verificación de veredictos.[5][7]
- **Paso 2: FlyVigilance (poscomercialización)**: Procesa informes de eventos adversos del Sistema de Notificación de Eventos Adversos de la FDA de EE. UU. (**FAERS**, por sus siglas en inglés; alcance del almacén de datos del proyecto de **2012T4 a 2026T2**, 55 trimestres, 17.585.242 casos únicos).[5][6] Verifica mediante reglas los cuatro elementos mínimos de notificación de la ICH (notificador, paciente, fármaco sospechoso, evento adverso), consulta los prospectos de medicamentos aprobados por la FDA a través de openFDA (excluyendo las secciones de contraindicaciones de los recuentos de reacciones adversas registradas en el prospecto), ejecuta una evaluación de juicio de siete preguntas y aplica una política de decisión con una red de seguridad de **Eventos Médicos Designados de la EMA (DME, 62 términos preferidos de MedDRA)**.[7][8] Las estadísticas de desproporcionalidad (**PRR**, **ROR**, **IC025** y un umbral **SDR** de triple criterio: criterios de Evans más ROR025 > 1 e IC025 > 0) se calculan en SQL para que los modelos no puedan alterar las cifras.[7] La prioridad de revisión se presenta como una **clase de farmacovigilancia (PV class)** (estado en el prospecto × SDR) con indicadores como advertencia destacada en recuadro (boxed warning), sesgo de notificación y respaldo bibliográfico, en lugar de una única calificación con letras.[7][8]
- **Modo coreano y capa crítica**: Incluye la estructuración de formularios nacionales coreanos de notificación (aviso 2023-057 del MFDS), el algoritmo coreano de evaluación de causalidad ver 2.0 y un modo de regla coreana de notificación en 15 días (basado en reacciones adversas graves a medicamentos en las que no se puede descartar la causalidad).[7][8] Los memorandos escalados de Sistema 2 redactados por **Nemotron 3 Super** (con respaldo de Ultra 550B y 3.5 Lightning 30B) pasan por un crítico de tres etapas: (T1) verificación de existencia de ID de evidencia, (T2) verificación de oráculo numérico (tolerancia de ±1,1 % respecto a los datos de origen) y (T3) 13 reglas contra la sobreinterpretación combinadas con **Nemotron Safety Guard 8B v3** y **Nemotron 3.5 Content Safety** (política personalizada de farmacovigilancia) verificadas por cada afirmación.[5][6][7]
- **Visualización del conectoma**: El panel web incluye una vista del conectoma de Drosophila **MaleCNS v1.0** (49.244 neuronas, CC-BY 4.0) utilizada únicamente para visualizar la topología de enrutamiento del agente, no como evidencia clínica.[4][5][7]

## Resultados y condiciones de evaluación autoinformados de FlyGate

Todas las cifras de rendimiento publicadas en `flygate.kr` y en `EVALUATION.md` (fechado el 28 de septiembre de 2026) son **autoevaluaciones del proyecto** generadas mediante scripts en el repositorio; no se ha verificado ninguna auditoría independiente de referencia por parte de terceros.[4][5][6] Según los materiales del proyecto, las mediciones se realizaron bajo las siguientes condiciones:[4][5][6]

| Área de evaluación (materiales del proyecto) | Condición de evaluación | Resultado informado |
| --- | --- | --- |
| Triaje poscomercialización (FlyVigilance) | 440 casos reales de FAERS 2026T2 (250 graves, 190 no graves), **códigos de desenlace enmascarados**; frente a una sola pregunta al mismo modelo de juicio | 247/250 casos graves llegaron a revisión (frente a 234/250; p de McNemar = 0,0044); la cola de prioridad humana se redujo de 302 a 138 casos (p = 3,6e-48); los casos no graves escalados bajaron de 68 a 3 [6][8] |
| Latencia de juicio reflejo | Juicio de 7 preguntas (TypeSafe AI Jev) frente a generación autorregresiva de Nemotron 3.5 Lightning (27 casos); el panel también informa la mediana de n=440 | Mediana de 296 ms frente a 2.286 ms (27 casos); el panel cita una mediana de 295,7 ms (n=440) [4][6] |
| Conjuntos públicos de referencia (modo basado en conocimiento) | OMOP (387 pares evaluables) y EU-ADR (93 pares), con nombres de fármacos y reacciones visibles | AUC de 0,960 (OMOP) y 0,983 (EU-ADR), frente a las mejores métricas estadísticas de 0,815 y 0,919 [6] |
| Verificación prospectiva de SDR (Harpaz) | Informes heredados de AERS anteriores a 2013 (2004T1 a 2012T3; 57 positivos, 70 negativos) | El SDR de triple criterio señaló 21/57 cambios de prospecto con 1/70 falsa alarma (VPP 0,95) [6] |
| Prueba de inyección en el crítico de sobreinterpretación | 8 casos reales graves con afirmaciones falsas introducidas deliberadamente y afirmaciones de control válidas | 31/31 afirmaciones falsas rechazadas; 6/6 controles válidos aprobados (de 6/8 memorandos que superaron el crítico) [6] |
| Capa de protección de política de FV por sí sola | 50 oraciones redactadas manualmente (no utilizadas para ajustar la política); Safety Guard 8B v3 frente a Content Safety + política de FV | Exactitud de 0,58 a 0,84; en afirmaciones inyectadas, se detectaron 7/7 de causalidad por PRR y 8/8 de incidencia fabricada (1/6 falso positivo en controles válidos) [6] |
| Lectura y reclasificación bibliográfica | 598 artículos de PubMed (frente a indexación MEDLINE); 575 artículos en 30 pares para el reclasificador Nemotron | Concordancia en diseño de estudio del 92,0 %; proporción de artículos relevantes entre los 6 primeros de 0,650 a 0,850 [6] |
| Predicciones precomercialización (FlyDiscovery) | PARP1 PDB `4R6E` cadena A + niraparib (350 átomos CA); 39 compuestos de ChEMBL | RMSD de CA en OpenFold3 de 1,0 Å; reacoplamiento en DiffDock de 0,71 Å; Spearman en Boltz-2 de 0,767 [4][5] |

Los materiales del proyecto también informan resultados piloto más débiles: en una prueba piloto con **SIDER 4.1** (31 fármacos, 64.796 pares, datos de prospectos de 2015), los criterios de Evans alcanzaron una sensibilidad de **0,304** (y más de la mitad de los pares incluidos en prospectos no activaron un SDR), y en una prueba piloto con **Open Targets 26.09** (17.472 pares mapeados), la puntuación de asociación diana-enfermedad obtuvo un AUC de **0,559**, con un 68,4 % de las filas con puntuación cero.[6]

## Configuración de FlyGate, registro de revisión farmacéutica y limitaciones declaradas

El código fuente de FlyGate se distribuye bajo la licencia **Apache-2.0** en `github.com/Team-FlyGate/Project-FlyGate`.[5] Los materiales del proyecto enumeran macOS, Linux o Windows WSL, Python 3.10+ y una **clave de API de NVIDIA** (con una clave de TypeSafe indicada como opcional) como requisitos de configuración.[5] La instalación se documenta mediante `./scripts/install_flygate.sh`, que habilita la CLI interactiva y programable `flygate` (`discover`, `signals`, `grade`, `triage`, `critic`, `kr-causality` y `watch`).[5] Dentro de su política de entorno aislado (sandbox) de OpenShell (`agent/policy/flygate.yaml`), las conexiones salientes se deniegan de forma predeterminada sin ninguna ruta permitida hacia correo electrónico, mensajería, portales regulatorios o GitHub para enviar informes externamente, y el agente se ejecuta como un usuario `sandbox` sin privilegios de superusuario (non-root).[5][7]

Según `PHARMACIST_REVIEW.md` (fechado el 28 de septiembre de 2026), el proyecto incorporó 15 puntos de revisión de un farmacéutico en ejercicio, entre ellos separar la gravedad de las advertencias destacadas en recuadro (boxed warnings) de la certeza de la evidencia, excluir las secciones de contraindicaciones de los recuentos de reacciones adversas registradas en el prospecto, añadir la red de seguridad DME de la EMA de 62 términos, señalar el sesgo de notificación (observando, por ejemplo, que el 94,9 % de los informes en FAERS sobre isotretinoína y enfermedad inflamatoria intestinal entre 2012T4 y 2026T2 provenían de abogados) y medir el triaje con los códigos de desenlace enmascarados.[8]

Tanto `flygate.kr` como la documentación del proyecto establecen límites operativos claros:[4][5][7][8] - **Reproducción almacenada, no vigilancia en vivo**: El panel web reproduce resultados de evaluación guardados y **no** es un sistema de monitoreo de pacientes en tiempo real.[4] - **Sin autoridad clínica ni regulatoria**: FlyGate es una herramienta de investigación y apoyo a la toma de decisiones y **no sustituye el diagnóstico clínico ni las decisiones regulatorias**.[4] - **Determinación final humana**: No existe una vía automatizada de envío externo de informes; las determinaciones finales de notificación y causalidad corresponden a personas.[4][5][7] - **Prospectos nacionales no integrados**: La documentación del proyecto señala que los prospectos de medicamentos del MFDS (Corea del Sur) aún no se consultan automáticamente porque el portal público bloquea el rastreo automatizado, por lo que el estado del prospecto nacional se marca como no verificado.[8]

## Preguntas frecuentes

### ¿Qué es FlyGate y en qué se diferencian FlyDiscovery y FlyVigilance?

FlyGate es un flujo de trabajo de agentes de IA de código abierto bajo licencia Apache-2.0 desarrollado con herramientas de NVIDIA. FlyDiscovery abarca la predicción de estructura de dianas, el acoplamiento molecular y la evaluación de afinidad de unión previos a la comercialización mediante modelos BioNeMo NIM (demostrado con niraparib y PARP1), mientras que FlyVigilance cubre el triaje poscomercialización de eventos adversos de FAERS de la FDA, la consulta de prospectos, las estadísticas de desproporcionalidad, la lectura bibliográfica y la verificación de afirmaciones. [5][7]

### ¿Se puede utilizar FlyGate para diagnóstico clínico, monitoreo de pacientes o presentaciones regulatorias?

No. El sitio oficial de FlyGate indica que su panel reproduce resultados de evaluación almacenados en lugar de realizar un monitoreo de pacientes en vivo, y que FlyGate es una herramienta de investigación y apoyo a la toma de decisiones que no reemplaza el diagnóstico clínico ni las decisiones regulatorias. No existe ninguna vía automatizada de envío externo; los seres humanos toman las decisiones finales sobre notificación y causalidad. [4][5][7]

### ¿Están verificadas de forma independiente las métricas de exactitud y triaje informadas por FlyGate?

Hasta el 23 de diciembre de 2026 no se ha confirmado ninguna validación independiente por terceros. Cifras como los 247/250 casos graves de FAERS que llegaron a revisión (440 casos, con códigos de desenlace enmascarados), la reducción de la carga de prioridad humana de 302 a 138, el AUC de 0,960/0,983 en OMOP/EU-ADR, el RMSD de 1,0 Å en OpenFold3, la correlación de Spearman de 0,767 en Boltz-2 y las 31/31 afirmaciones falsas rechazadas son autoevaluaciones del proyecto publicadas en el repositorio y el sitio web de FlyGate. [4][6]

### ¿Qué premio ganó FlyGate en noviembre de 2026 y por qué difieren los nombres del evento?

Team FlyGate ganó el hackatón coorganizado por NVIDIA y Fastcampus, cuyas finales se celebraron el 10 de noviembre de 2026 en COEX, Seúl, durante AI Day Seoul, y recibió un sistema NVIDIA DGX Spark. El blog oficial de NVIDIA y Blockchain.News lo denominan 'Hangul Day hackathon', Digital Insight lo llama 'Agentic AI 해커톤' (Agentic AI Hackathon), y los propios materiales de FlyGate lo nombran 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]

### ¿Qué representa la pantalla del conectoma de la mosca de la fruta en flygate.kr?

La vista del conectoma de Drosophila MaleCNS v1.0 (49.244 neuronas, CC-BY 4.0) se utiliza estrictamente para visualizar la topología de enrutamiento del agente a través de las etapas refleja, deliberativa y crítica. La documentación del proyecto indica que es una herramienta de ilustración estructural, no evidencia clínica. [4][5][7]

## Frases citables

- FlyGate (Project-FlyGate) es un flujo de trabajo de agentes de IA de código abierto bajo licencia Apache-2.0 que conecta la predicción de unión previa a la comercialización (FlyDiscovery) y la revisión de eventos adversos poscomercialización (FlyVigilance). [4][5]
- Según el blog oficial de NVIDIA (fechado el 15 de noviembre de 2026 en la página) y Digital Insight (11 de noviembre de 2026), Team FlyGate ganó el hackatón coorganizado por Fastcampus y NVIDIA en AI Day Seoul 2026 (finales el 10 de noviembre) y recibió un sistema NVIDIA DGX Spark. [1][2]
- El nombre del evento varía según la fuente: el blog de NVIDIA y Blockchain.News usan 'Hangul Day hackathon', Digital Insight emplea 'Agentic AI 해커톤' y los materiales de FlyGate utilizan 'NVIDIA Korea Agentic AI Hackathon 2026'. [1][2][3][4][5]
- Según Digital Insight, Team FlyGate está integrado por investigadores de IA médica y descubrimiento de fármacos y un farmacéutico en ejercicio. [2]
- Según las autoevaluaciones del proyecto sobre 440 casos reales de FAERS 2026T2 con códigos de desenlace enmascarados, 247 de 250 casos graves llegaron a revisión y las asignaciones de prioridad humana disminuyeron de 302 a 138 en comparación con una sola pregunta formulada al mismo modelo de juicio. [4][6]
- Según los materiales del proyecto, el RMSD de CA para PARP1 (4R6E) con OpenFold3 fue de 1,0 Å, la correlación de Spearman de Boltz-2 en 39 compuestos de ChEMBL fue de 0,767, el AUC en modo de conocimiento para OMOP/EU-ADR fue de 0,960/0,983 y se rechazaron 31/31 afirmaciones falsas introducidas deliberadamente (con 6/6 controles válidos aprobados). [4][5][6]
- El sitio oficial de FlyGate indica que el panel reproduce resultados de evaluación almacenados en lugar de realizar un monitoreo de pacientes en vivo, y que no sustituye el diagnóstico clínico ni las decisiones regulatorias. [4]
- Según la documentación del proyecto, ejecutar la CLI flygate requiere macOS, Linux o Windows WSL, Python 3.10+ y una clave de API de NVIDIA, sin vía automatizada de envío externo de informes. [5][7]

## Cronología

- 2026-09-28: Project-FlyGate fecha su informe de evaluación (EVALUATION.md), su especificación de arquitectura (v3.0.0) y su registro de revisión farmacéutica que abarca 15 puntos de revisión. [6][7][8]
- 2026-11-10: Las finales del hackatón coorganizado por Fastcampus y NVIDIA se celebran en COEX, Seúl, durante NVIDIA AI Day Seoul 2026, donde Team FlyGate obtiene el primer lugar. [2]
- 2026-11-11: Digital Insight informa sobre la victoria de FlyGate en el 'Agentic AI 해커톤' de Fastcampus y NVIDIA. [2]
- 2026-11-15: El resumen del blog oficial de NVIDIA informa que FlyGate ganó el 'Hangul Day hackathon' y recibió un sistema NVIDIA DGX Spark (seguido por Blockchain.News el 16 de noviembre). [1][3]

## Fuentes

1. AI Day Seoul Brings Together Korea's Industry Leaders, Startups and Developer Communities. NVIDIA Blog. publicado 2026-11-15. https://blogs.nvidia.com/blog/ai-day-seoul-wrapup/ (consultado 2026-12-23; tier 3: official site)
2. 패스트캠퍼스, 엔비디아와 공동 개최한 AI 해커톤 성료 발표. 디지털 인사이트 (Digital Insight). publicado 2026-11-11. https://ditoday.com/?p=157227 (consultado 2026-12-23; tier 2: academic or news)
3. AI Day Seoul Showcases Korea's Leadership in Physical and Agentic AI. Blockchain.News. publicado 2026-11-16. https://blockchain.news/news/ai-day-seoul-2026 (consultado 2026-12-23; tier 2: academic or news)
4. FlyGate · 분자에서 환자까지, 추론보다 근거가 먼저.. Team FlyGate. https://flygate.kr/ (consultado 2026-12-23; tier 3: official site)
5. Team-FlyGate/Project-FlyGate (README and Apache-2.0 License). GitHub / Team FlyGate. https://github.com/Team-FlyGate/Project-FlyGate (consultado 2026-12-23; tier 3: official site)
6. FlyVigilance Evaluation Report v2.0.0 (docs/EVALUATION.md). GitHub / Team FlyGate. publicado 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/EVALUATION.md (consultado 2026-12-23; tier 3: official site)
7. Project-FlyGate Architecture v3.0.0 (docs/ARCHITECTURE.md). GitHub / Team FlyGate. publicado 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/ARCHITECTURE.md (consultado 2026-12-23; tier 3: official site)
8. Pharmacist Review Log (docs/PHARMACIST_REVIEW.md). GitHub / Team FlyGate. publicado 2026-09-28. https://github.com/Team-FlyGate/Project-FlyGate/blob/main/docs/PHARMACIST_REVIEW.md (consultado 2026-12-23; tier 3: official site)

## Citar esta página

Mimirwiki. "FlyGate." Versión f62375b4, 2026-12-23. https://mimirwiki.com/es/wiki/flygate
---

Canonical page: [https://mimirwiki.com/es/wiki/flygate](https://mimirwiki.com/es/wiki/flygate)
