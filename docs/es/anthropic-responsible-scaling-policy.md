---
title: "Política de Escalamiento Responsable de Anthropic"
subtitle: "Marco voluntario de riesgos de IA de Anthropic que abarca umbrales de capacidad, actualizaciones de riesgos y salvaguardas de I+D"
canonical_url: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
language: es
page_class: entity
revision_sha256: 0f523e659a0185e9b7f9a8e79206c5d3f2421ba759fe0603eb13120e37b36c0b
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy.md
  txt: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy.txt
  json: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy.json
  jsonld: https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy.jsonld
translations:
  en: https://mimirwiki.com/wiki/anthropic-responsible-scaling-policy
  ko: https://mimirwiki.com/ko/wiki/anthropic-responsible-scaling-policy
  ja: https://mimirwiki.com/ja/wiki/anthropic-responsible-scaling-policy
  zh: https://mimirwiki.com/zh/wiki/anthropic-responsible-scaling-policy
  de: https://mimirwiki.com/de/wiki/anthropic-responsible-scaling-policy
  fr: https://mimirwiki.com/fr/wiki/anthropic-responsible-scaling-policy
  pt: https://mimirwiki.com/pt/wiki/anthropic-responsible-scaling-policy
  ru: https://mimirwiki.com/ru/wiki/anthropic-responsible-scaling-policy
  it: https://mimirwiki.com/it/wiki/anthropic-responsible-scaling-policy
  hi: https://mimirwiki.com/hi/wiki/anthropic-responsible-scaling-policy
  ar: https://mimirwiki.com/ar/wiki/anthropic-responsible-scaling-policy
---

> Canonical page: [https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy)

# Política de Escalamiento Responsable de Anthropic

> La Política de Escalamiento Responsable (RSP) de Anthropic es su marco voluntario de gobernanza de seguridad, actualizado a la versión 3.4 en julio de 2026. El 10 de diciembre de 2026, Anthropic cambió la valoración del riesgo catastrófico de I+D de IA automatizada del Modelo 7, un modelo desplegado internamente, de «bajo» a «incierto», y retrasó al menos seis semanas su siguiente gran ejecución de preentrenamiento. El 18 de diciembre de 2026, anunció bloqueos visibles a la investigación de preentrenamiento de LLM en su próximo modelo Opus público, así como límites de entrenamiento que mantienen las capacidades públicas de I+D de LLM cerca de Claude Opus 5.5.

La Política de Escalamiento Responsable (RSP, por sus siglas en inglés) de Anthropic es un marco voluntario de gestión de riesgos para modelos avanzados de IA, introducido por Anthropic el 19 de septiembre de 2023. Con la versión 3.4 (8 de julio de 2026), establece umbrales de capacidad, informes de riesgo y mitigaciones. El 18 de diciembre de 2026, Anthropic anunció bloqueos a la investigación de preentrenamiento de LLM a partir del próximo modelo Claude Opus.

**También conocido como:** Anthropic RSP, Política de Escalamiento Responsable

## Datos clave

- **Primera entrada en vigor:** 2023-09-19 (versión 1.0) [3]
- **Versión vigente:** Versión 3.4 (vigente desde 2026-07-08) (al 2026-12-20) [6]
- **Calificación de I+D de IA del 10 dic:** Incierta (desde baja; Modelo 7) (al 2026-12-10) [4]
- **Retraso del preentrenamiento:** Al menos 6 semanas (hasta enero) (al 2026-12-10) [4]
- **Salvaguardas públicas del 18 dic:** Bloqueos al preentrenamiento de LLM en el próximo Opus (al 2026-12-18) [1]

## Datos básicos

- **Nombre de la política:** Política de Escalamiento Responsable (RSP) de Anthropic [3]
- **Organización:** Anthropic PBC [1]
- **Fecha de entrada en vigor inicial:** 2023-09-19 (v1.0) [3]
- **Versión vigente:** Versión 3.4 (vigente desde 2026-07-08) (al 2026-12-20) [6]
- **Responsable de supervisión:** Sam McCandlish (cofundador y RSO) [1]
- **Actualización de riesgo del 10 dic:** Modelo 7: I+D de IA incierta, alineación baja (al 2026-12-10) [4]
- **Actualización de salvaguardas del 18 dic:** Bloqueos a la investigación de preentrenamiento en el próximo Opus (al 2026-12-18) [1]
- **Modelos internos exentos:** Sí (sin límites de lanzamiento público) (al 2026-12-18) [1]
- **Medidas internas de ritmo:** Retraso de más de 6 semanas; espera de prueba de 14 días (al 2026-12-18) [2]

## Historia y estructura de gobernanza de la Política de Escalamiento Responsable de Anthropic

[Anthropic](https://mimirwiki.com/es/wiki/anthropic) introdujo la versión 1.0 de su Política de Escalamiento Responsable (RSP) el 19 de septiembre de 2023, y la revisó con las versiones 2.0 (15 de octubre de 2024), 3.0 (24 de febrero de 2026) y 3.4 (vigente desde el 8 de julio de 2026).[3][6] Junto con las [evaluaciones de seguridad de IA de frontera](https://mimirwiki.com/es/wiki/frontier-ai-safety-evaluations), la RSP establece umbrales de capacidad, informes de riesgo (Risk Reports), objetivos de la Hoja de Ruta de Seguridad de Frontera y procedimientos de revisión del Responsable de Escalamiento Responsable (RSO).[2][3]

Bajo la RSP versión 3.4, Anthropic se compromete a publicar un análisis de riesgos en un plazo de 30 días cada vez que el RSO determine que un modelo desplegado internamente podría plantear riesgos de desalineación de alto impacto o de I+D de IA automatizada que superen significativamente los de los modelos analizados previamente.[5] También se requiere la aprobación del RSO antes de ejecutar entrenamientos o despliegues sustancialmente más potentes.[2]

## Actualizaciones de riesgo del Modelo 7 del 10 de diciembre de la Política de Escalamiento Responsable de Anthropic

El 10 de diciembre de 2026, Anthropic publicó dos actualizaciones de su Informe de Riesgos de agosto de 2026 sobre un modelo desplegado internamente llamado Modelo 7.[2][4][5] Anthropic consideró que el Modelo 7 superó el umbral de la RSP para «I+D automatizada en dominios clave» (Automated R&D in key domains), aclarando que los modelos no habían alcanzado una I+D de IA totalmente autónoma desde cero.[2][4]

| Fecha / modelo de amenaza | Calificación anterior | Calificación actualizada | Respuesta principal declarada o factor impulsor |
| --- | --- | --- | --- |
| 10 dic: I+D de IA automatizada | Baja (ago 2026) | Incierta | Límites de seguridad de los pesos y aceleración rápida de capacidades; retraso de más de 6 semanas en el preentrenamiento [2][4] |
| 10 dic: desalineación de alto impacto | Baja (precautoria) | Baja (mayor riesgo, menor confianza) | Salto del Modelo 7 respecto a Claude Fable 5.2; capacidades encubiertas y sin razonamiento en cadena (no-CoT) [4][5] |
| 18 dic: salvaguardas de I+D de LLM públicos | Límites de entrenamiento desde Fable 5.2 | Bloqueos al preentrenamiento (próximo Opus) | Evitar la propagación de multiplicadores de cómputo mediante modelos públicos [1][7] |

Anthropic afirmó que «incierto» refleja la incapacidad de calificar con confianza el riesgo de I+D de IA automatizada como bajo sin tratar «medio» o «alto» como valores precisos.[2][4] Tras la determinación del 10 de diciembre, Anthropic retrasó al menos seis semanas (hasta enero) su siguiente gran ejecución de preentrenamiento de frontera, para mejorar la seguridad de los pesos del modelo y la alineación. Mientras tanto, continuó con I+D de IA a menor escala, ejecuciones experimentales y postentrenamiento de modelos existentes. También introdujo un periodo de espera experimental de 14 días antes de usar nuevos modelos de frontera en investigación de capacidades internas.[2][4]

## Salvaguardas de investigación en IA del 18 de diciembre de la Política de Escalamiento Responsable de Anthropic

El 18 de diciembre de 2026, el cofundador y Responsable de Escalamiento Responsable de Anthropic, Sam McCandlish, anunció salvaguardas ampliadas para el uso de modelos Claude públicos en investigación de IA.[1] A partir del próximo modelo Claude Opus, Claude bloqueará de forma visible el trabajo en investigación de preentrenamiento de LLM (datos de entrenamiento, tokenizadores, arquitecturas de modelos, optimizadores y escalado en todos los tamaños de modelo).[1][7] Las solicitudes bloqueadas recurrirán automáticamente a un modelo Claude anterior en las aplicaciones de Anthropic, y los desarrolladores de API pueden optar por activar esa alternativa.[1] La mayor parte del trabajo de aprendizaje por refuerzo (RL) y de kernels no se bloqueará en el próximo Opus, aunque Anthropic prevé añadir más bloqueos a futuros modelos.[1]

Anthropic también reveló cambios de entrenamiento específicos introducidos desde el lanzamiento de [Claude Fable 5.2](https://mimirwiki.com/es/wiki/claude-fable-5-2) en noviembre de 2026. Estos cambios ralentizan la mejora de los métodos de preentrenamiento, las arquitecturas de IA y los kernels al limitar lo que el modelo sabe, en lugar de actuar sobre el comportamiento ante solicitudes.[1][8] Ambas medidas buscan evitar que los modelos publicados avancen sustancialmente más allá de [Claude Opus 5.5](https://mimirwiki.com/es/wiki/claude-opus-5-5) en I+D de LLM.[1] McCandlish citó el riesgo de **multiplicadores de cómputo** (avances algorítmicos que reducen la demanda de cómputo de entrenamiento; señaló que tres multiplicadores de reducción a la mitad dividen el cómputo requerido entre ocho) que se propaguen de forma irreversible a través de artículos, filtraciones o movimientos de personal. Añadió que Anthropic quiere evitar modelos peligrosos sin salvaguardas, la automejora recursiva descontrolada y que se acorte la brecha en beneficio de gobiernos autoritarios, como el de China.[1][7] El trabajo de programación y aprendizaje automático que no es LLM (como modelos financieros, sistemas de recomendación o herramientas de prevención de fraude) no está dirigido.[1]

Anthropic afirmó que sus **modelos de investigación internos no tienen estos límites**, argumentando que puede proteger, probar y regular internamente los multiplicadores que descubra. Al mismo tiempo, reconoció críticas previas por una salvaguarda de junio de 2026 que debilitó en silencio las respuestas antes de sustituirse por un respaldo visible.[1][8] McCandlish pidió leyes obligatorias para la IA de frontera, con periodos de espera de quizá 60 a 90 días y autoridad gubernamental para bloquear ejecuciones de entrenamiento o lanzamientos.[1]

## Límites de transparencia de la Política de Escalamiento Responsable de Anthropic y elementos no confirmados

La Política de Escalamiento Responsable es un marco voluntario redactado y aplicado por la propia Anthropic, y sus Informes de Riesgos públicos están redactados.[2][3] En la actualización de alineación del 10 de diciembre de 2026, Anthropic señaló que el juicio subjetivo influyó en mantener la desalineación en «baja», porque la brecha de capacidades del Modelo 7 debilitó la previsibilidad de las auditorías anteriores.[4][5]

A 20 de diciembre de 2026, existen distinciones clave entre la actualización interna de riesgo del 10 de diciembre, el anuncio público de salvaguardas del 18 de diciembre y el despliegue futuro.[1][4] No se han confirmado la fecha de lanzamiento del próximo modelo Claude Opus, las tasas reales de falsos positivos y la eficacia de los bloqueos de preentrenamiento previstos, las evaluaciones externas independientes de esas restricciones, las especificaciones no redactadas del Modelo 7 ni la fecha real de reinicio de la gran ejecución de preentrenamiento retrasada de Anthropic.[1][2][5]

## Preguntas frecuentes

### ¿Qué anunció Anthropic el 18 de diciembre de 2026 en sus salvaguardas de investigación en IA?

Anthropic anunció que, a partir de su próximo modelo Claude Opus, los modelos Claude públicos bloquearán de forma visible la investigación de preentrenamiento de LLM (datos, tokenizadores, arquitecturas, optimizadores y escalado en todos los tamaños), recurriendo a un modelo anterior. También detalló los cambios de entrenamiento usados desde Claude Fable 5.2 para evitar que las capacidades públicas de I+D de LLM avancen sustancialmente más allá de Claude Opus 5.5. [1][7]

### ¿Se aplican los límites del 18 de diciembre de 2026 a los modelos de investigación internos de Anthropic?

No. Anthropic afirmó explícitamente que sus modelos de investigación internos no tienen esos límites, argumentando que puede proteger, evaluar y regular los avances internos, mientras que no puede controlar los descubrimientos que hagan usuarios externos de los modelos públicos. [1][8]

### ¿Quedan bloqueadas todas las tareas de aprendizaje automático y programación con la nueva política?

No. Anthropic indica que el trabajo de programación y aprendizaje automático fuera de los LLM (como modelos financieros, sistemas de recomendación y herramientas de prevención de fraude) no está dirigido, y que la mayoría de las tareas de RL y de kernels seguirán sin bloquearse en el próximo Opus, aunque los filtros imperfectos podrían marcar trabajo relacionado con LLM. [1]

### ¿En qué se diferencia el anuncio del 18 de diciembre de la actualización de riesgo del Modelo 7 del 10 de diciembre?

La actualización del 10 de diciembre trató el Modelo 7 interno bajo la RSP v3.4, cambiando el riesgo de I+D de IA automatizada de bajo a incierto y retrasando al menos seis semanas la siguiente gran ejecución de preentrenamiento de Anthropic. El anuncio del 18 de diciembre amplió las salvaguardas visibles para los usuarios y los límites de entrenamiento de los modelos Claude publicados. [1][2][4]

## Frases citables

- Anthropic aprobó la versión 1.0 de la RSP el 19 de septiembre de 2023, y la versión 3.4 entró en vigor el 8 de julio de 2026. [3][6]
- El 10 de diciembre de 2026, Anthropic cambió el riesgo catastrófico de I+D de IA automatizada del Modelo 7 interno de bajo a incierto y retrasó al menos seis semanas su siguiente gran ejecución de preentrenamiento. [2][4]
- El 18 de diciembre de 2026, Anthropic anunció bloqueos visibles a la investigación de preentrenamiento de LLM a partir de su próximo modelo Claude Opus público. [1][7]
- Desde el lanzamiento de Claude Fable 5.2 en noviembre de 2026, Anthropic ha aplicado cambios de entrenamiento diseñados para mantener los modelos publicados cerca de las capacidades de I+D de LLM de Claude Opus 5.5. [1][8]
- Los modelos de investigación internos de Anthropic están exentos de las restricciones de investigación del 18 de diciembre de 2026 para modelos públicos. [1][8]
- Las solicitudes bloqueadas en las aplicaciones de Anthropic recurrirán de forma visible a un modelo Claude anterior, con alternativa de activación voluntaria para los desarrolladores de API. [1]

## Cronología

- 2023-09-19: Anthropic aprueba la versión 1.0 de la Política de Escalamiento Responsable. [3]
- 2026-07-08: Anthropic aprueba la versión 3.4 de la Política de Escalamiento Responsable. [3][6]
- 2026-11: Anthropic introduce cambios de entrenamiento que limitan el crecimiento de las capacidades de I+D de LLM con el lanzamiento de Claude Fable 5.2. [1][8]
- 2026-12-10: Anthropic publica actualizaciones de riesgo del Modelo 7 que cambian el riesgo de I+D de IA automatizada a incierto y retrasan al menos seis semanas su siguiente gran ejecución de preentrenamiento. [2][4][5]
- 2026-12-18: Sam McCandlish anuncia los próximos bloqueos a la investigación de preentrenamiento de LLM para el próximo modelo Claude Opus público. [1]

## Fuentes

1. Expanding our safeguards on AI research. Anthropic. publicado 2026-12-18. https://www.anthropic.com/news/expanding-safeguards-ai-research (consultado 2026-12-20; tier 3: official site)
2. AI R&D Risk Update: December 2026. Anthropic. publicado 2026-12-10. https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf (consultado 2026-12-20; tier 3: official site)
3. Anthropic's Responsible Scaling Policy. Anthropic. publicado 2026-12-10. https://www.anthropic.com/responsible-scaling-policy (consultado 2026-12-20; tier 3: official site)
4. Updating the alignment and AI R&D risk assessments from our August Risk Report. Anthropic. publicado 2026-12-10. https://www.anthropic.com/news/risk-report-updates (consultado 2026-12-20; tier 3: official site)
5. Alignment Risk Update: December 2026. Anthropic. publicado 2026-12-10. https://assets.claude.com/3199356bf2d4d9dcf89f3d15d1eea9c3e40e2d40.pdf (consultado 2026-12-20; tier 3: official site)
6. Responsible Scaling Policy Version 3.4. Anthropic. publicado 2026-07-08. https://assets.claude.com/0bacdc8440ea96e62a8766d99ebe1d4eea6d5f3a.pdf (consultado 2026-12-20; tier 3: official site)
7. Anthropic expands Claude safeguards on AI research. The Straits Times. publicado 2026-12-19. https://www.straitstimes.com/world/united-states/anthropic-expands-claude-safeguards-on-ai-research/ (consultado 2026-12-20; tier 2: academic or news)
8. Anthropic to block Claude users from AI pretraining research while exempting its own labs. The Decoder. publicado 2026-12-19. https://the-decoder.com/anthropic-to-block-claude-users-from-ai-pretraining-research-while-exempting-its-own-labs/ (consultado 2026-12-20; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Política de Escalamiento Responsable de Anthropic." Versión 0f523e65, 2026-12-20. https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy
---

Canonical page: [https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy](https://mimirwiki.com/es/wiki/anthropic-responsible-scaling-policy)
