---
title: "Intel GPU D270 (Crescent Island)"
subtitle: "GPU para centros de datos Xe3P de Intel construida como una tarjeta PCIe de 350 W refrigerada por aire para inferencia de IA"
canonical_url: https://mimirwiki.com/es/wiki/intel-gpu-d270
language: es
page_class: entity
revision_sha256: a1132ffb5e5a7585aad9f1869613b9e333a8817e87567d114a40a1eabe0a64de
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/intel-gpu-d270.md
  txt: https://mimirwiki.com/es/wiki/intel-gpu-d270.txt
  json: https://mimirwiki.com/es/wiki/intel-gpu-d270.json
  jsonld: https://mimirwiki.com/es/wiki/intel-gpu-d270.jsonld
translations:
  en: https://mimirwiki.com/wiki/intel-gpu-d270
  ko: https://mimirwiki.com/ko/wiki/intel-gpu-d270
  ja: https://mimirwiki.com/ja/wiki/intel-gpu-d270
  zh: https://mimirwiki.com/zh/wiki/intel-gpu-d270
  de: https://mimirwiki.com/de/wiki/intel-gpu-d270
  fr: https://mimirwiki.com/fr/wiki/intel-gpu-d270
  pt: https://mimirwiki.com/pt/wiki/intel-gpu-d270
  ru: https://mimirwiki.com/ru/wiki/intel-gpu-d270
  it: https://mimirwiki.com/it/wiki/intel-gpu-d270
  hi: https://mimirwiki.com/hi/wiki/intel-gpu-d270
  ar: https://mimirwiki.com/ar/wiki/intel-gpu-d270
---

> Canonical page: [https://mimirwiki.com/es/wiki/intel-gpu-d270](https://mimirwiki.com/es/wiki/intel-gpu-d270)

# Intel GPU D270 (Crescent Island)

> La Intel GPU D270 encabeza la familia de inferencia GPU D-Series de Intel, presentada el 14 de octubre de 2025 como Crescent Island y nombrada formalmente en la OCP Global Summit el 12 de octubre de 2026. Integra 32 núcleos Xe3P (256 motores vectoriales y 256 XMX), hasta 1,3 PFLOPS pico en FP8 y un formato PCIe 5.0 x16 de 350 W refrigerado por aire. La tarjeta de Intel incluye 160 GB de memoria LPDDR5X y los socios ODM pueden fabricar variantes de hasta 480 GB. El muestreo para clientes comenzó en octubre de 2026 (objetivo del segundo semestre de 2026), con disponibilidad general prevista en 2027 y precios sin revelar. En mediciones preliminares de Intel con una tarjeta de preproducción el 12 de diciembre de 2026 (Qwen4-35B-A3B, MXFP4, TP1), vLLM y SGLang alcanzaron casi 1.000 tokens/s de salida con TPOT medio menor a 8 ms y más de 2.000 tokens/s por debajo de 30 ms.

La Intel GPU D270 (anteriormente conocida con el nombre en clave Crescent Island) es una unidad de procesamiento gráfico para centros de datos desarrollada por Intel para la inferencia de inteligencia artificial en lugar de gráficos 3D. Construida sobre la microarquitectura Xe3P como una tarjeta PCIe 5.0 x16 de 350 W refrigerada por aire, se ofrece con 160 GB de memoria LPDDR5X en la tarjeta propia de Intel y hasta 480 GB en configuraciones de socios y fabricantes ODM.

**También conocido como:** Crescent Island, Intel GPU D-Series, D270

## Datos clave

- **Arquitectura:** Intel Xe3P (32 núcleos: 256 motores vectoriales, 256 motores XMX) [4]
- **Configuración de memoria:** 160 GB LPDDR5X (tarjeta Intel); hasta 480 GB (socios ODM) [4]
- **Factor de forma / TDP:** Tarjeta PCIe 5.0 x16 de 350 W refrigerada por aire [4]
- **Muestreo / Disponibilidad:** Muestreo iniciado en oct. de 2026 (2S 2026); disponibilidad general prevista en 2027 [4]
- **Precios / Pruebas de terceros:** Precios y pruebas independientes sin revelar hasta dic. de 2026 [4]

## Datos básicos

- **Nombre del producto:** Intel GPU D270 (GPU D-Series) [4]
- **Nombre en clave:** Crescent Island [2]
- **Fabricante:** Intel Corporation [2]
- **Microarquitectura:** Xe3P (orientada a inferencia, sin bloques 3D, trazado de rayos ni pantalla) [4]
- **Especificaciones de cómputo (Intel):** 32 núcleos Xe3P, 32 MB L2, 1,3 PFLOPS pico en FP8, FP4-FP64 [4]
- **Memoria:** 160 GB LPDDR5X (tarjeta Intel); hasta 480 GB (tarjetas de socios/ODM) [4]
- **Ancho de banda reportado (Intel):** 1,5 TB/s [4]
- **Térmica / Bus:** 350 W refrigerada por aire, PCIe 5.0 x16 [4]
- **Bloque multimedia:** 4 codificadores y 4 decodificadores [4]
- **Muestreo para clientes:** Iniciado en octubre de 2026 (objetivo 2S 2026) [4]

## Historial de anuncios y posicionamiento exclusivo para inferencia

Intel presentó la GPU para centros de datos con nombre en clave Crescent Island el 14 de octubre de 2025 en la OCP Global Summit, posicionándola como un acelerador de inferencia optimizado en consumo y costos para servidores empresariales estándar refrigerados por aire.[2][5] En Computex 2026, en junio, la cobertura destacó el diseño PCIe de 350 W refrigerado por aire de Intel y las configuraciones de socios con hasta 480 GB de LPDDR5X.[6] En agosto de 2026, durante Hot Chips 2026, los arquitectos de Intel detallaron el enfoque de Crescent Island en los tokens por vatio, la gran capacidad de memoria y el software abierto para la inferencia de IA agéntica.[3]

El 12 de octubre de 2026, en la OCP Global Summit, Intel denominó formalmente a la familia como Intel GPU D-Series, encabezada por la D270, y confirmó el inicio del muestreo para clientes.[4] Intel prevé una disponibilidad general en 2027, aunque las fechas exactas de lanzamiento y los precios aún no se han revelado.[4][6]

## Arquitectura y especificaciones de hardware divulgadas

Según las divulgaciones de Intel reportadas por Jon Peddie Research, la D270 es el primer chip construido sobre Xe3P, una variante derivada de Xe3 optimizada para la inferencia.[4] Intel eliminó el hardware de trazado de rayos, las unidades de gráficos 3D y las canalizaciones de visualización para dedicar el área del silicio al cómputo matricial y vectorial.[4]

| Especificación | Valor divulgado | Notas |
| --- | --- | --- |
| Núcleos | 32 núcleos Xe3P | 8 motores vectoriales + 8 motores matriciales XMX por núcleo (256 de cada uno)[4] |
| Profundidad sistólica XMX | Profundidad de 16 | Incremento frente a la profundidad de 4 en Xe3[4] |
| Caché | 32 MB L2 unificada | Banco de registros de 1 MB y 512 KB de L1 por núcleo[4] |
| Cómputo FP8 pico | 1,3 PFLOPS | Admite tipos de datos desde FP4 hasta FP64[4][6] |
| Memoria (tarjeta Intel) | 160 GB LPDDR5X | Hasta 480 GB en variantes de socios/ODM[4] |
| Ancho de banda de memoria (Intel) | 1,5 TB/s | Especificación divulgada por la compañía[4] |
| Bloque multimedia | 4 codificadores / 4 decodificadores | Soporte de video para flujos de trabajo multimodales[4] |
| Consumo / Factor de forma | 350 W, refrigerada por aire | Tarjeta PCIe 5.0 x16[4] |

Intel afirma que una sola tarjeta puede servir modelos de hasta 300.000 millones de parámetros y que un servidor de ocho GPU puede manejar modelos que superen el billón (1.000.000 de millones) de parámetros, dependiendo de la cuantización y la carga de trabajo.[4]

## Pila de software abierto y mediciones preliminares de Intel de diciembre de 2026

El 23 de diciembre de 2026, Intel publicó resultados de preparación de software que mostraban compatibilidad con los entornos de servicio de código abierto vLLM y SGLang en la D270.[1] Las cifras reportadas corresponden a mediciones preliminares de ingeniería realizadas por la propia Intel el 12 de diciembre de 2026 utilizando 1 tarjeta de preproducción (TP1, de 4 instaladas) en un servidor con un procesador Intel Xeon 6741P (48 núcleos, 768 GB DDR5) y Ubuntu 26.04.1.[1] La tarjeta GPU evaluada contaba con 160 GiB de LPDDR5X (163.828 MiB), GT0 bloqueado a 2.500 MHz y un límite de potencia de 350 W.[1]

Utilizando el modelo Qwen4-35B-A3B con cuantización MXFP4, una carga de trabajo de 8.192 tokens de entrada y 1.024 tokens de salida (conjunto de datos de texto neutral AIPerf) y predicción multitoken (MTP, por sus siglas en inglés) habilitada, Intel reportó el siguiente rendimiento agregado de salida tanto en SGLang como en vLLM:[1]

- **Escenario interactivo:** Casi 1.000 tokens de salida por segundo manteniendo el tiempo medio por token de salida (TPOT) por debajo de 8 milisegundos.[1]
- **Escenario de alto rendimiento:** Más de 2.000 tokens de salida por segundo manteniendo el TPOT medio por debajo de 30 milisegundos.[1]
- **Aceptación de MTP:** SGLang alcanzó una longitud de aceptación de 2,82 (tasa de aceptación de tokens propuestos de ~60,5 %); vLLM alcanzó 2,60 (~53,3 %).[1]

Intel advirtió que el rendimiento de la decodificación especulativa varía según la carga de trabajo y la longitud de aceptación, y calificó todas las cifras como mediciones preliminares de ingeniería en hardware de preproducción.[1]

## Detalles no confirmados y límites de despliegue

Hasta el 27 de diciembre de 2026, Intel no ha anunciado precios de lista, fechas exactas de disponibilidad general en 2027, especificaciones finales de producción para las tarjetas de 480 GB de socios ni resultados de pruebas comparativas independientes de terceros.[1][4] Dado que las cifras de diciembre de 2026 provienen exclusivamente de pruebas de preproducción de Intel con una sola tarjeta en un modelo cuantizado, el rendimiento general de servicio en entornos reales a través de diversos modelos y clústeres de múltiples tarjetas permanece sin confirmar.[1]

## Preguntas frecuentes

### ¿Cuál es la relación entre Intel GPU D270 y Crescent Island?

Crescent Island fue el nombre en clave original de Intel presentado el 14 de octubre de 2025. En la OCP Global Summit el 12 de octubre de 2026, Intel nombró formalmente a la familia de productos como Intel GPU D-Series, encabezada por la D270. [2][4]

### ¿Cuánta memoria tiene la Intel GPU D270?

La tarjeta D270 propia de Intel se entrega con 160 GB de memoria LPDDR5X. Los socios del ecosistema y fabricantes ODM pueden desarrollar configuraciones con hasta 480 GB de LPDDR5X. [4][6]

### ¿Cuáles son las principales especificaciones de hardware y consumo energético de la D270?

Según las divulgaciones de Intel, la D270 utiliza 32 núcleos Xe3P (256 motores vectoriales y 256 motores XMX), 32 MB de caché L2, 1,3 PFLOPS de cómputo pico en FP8, 1,5 TB/s de ancho de banda de memoria y soporte desde FP4 hasta FP64 en una tarjeta PCIe 5.0 x16 de 350 W refrigerada por aire, sin bloques de gráficos 3D, trazado de rayos ni visualización. [4][6]

### ¿Cuándo estará disponible la Intel GPU D270 y cuánto cuesta?

El muestreo para clientes comenzó en octubre de 2026 (dentro del objetivo del segundo semestre de 2026 de Intel) y se espera disponibilidad general en 2027. Los precios y las fechas exactas de envío no se han anunciado. [4][6]

### ¿Qué midió la publicación de pruebas de rendimiento de Intel de diciembre de 2026?

El 12 de diciembre de 2026, Intel ejecutó mediciones preliminares de ingeniería en 1 tarjeta D270 de preproducción (160 GiB LPDDR5X, 350 W, host Xeon 6741P) ejecutando Qwen4-35B-A3B (MXFP4, 8.192 de entrada / 1.024 de salida, MTP activado, texto neutral AIPerf, TP1). Tanto SGLang como vLLM alcanzaron casi 1.000 tokens/s de salida por debajo de 8 ms de TPOT medio y más de 2.000 tokens/s de salida por debajo de 30 ms de TPOT medio. [1]

## Frases citables

- Intel presentó Crescent Island el 14 de octubre de 2025 y la nombró formalmente Intel GPU D270 (GPU D-Series) en la OCP Global Summit el 12 de octubre de 2026. [2][4]
- La tarjeta D270 propia de Intel cuenta con 160 GB de memoria LPDDR5X, mientras que los socios ODM pueden fabricar tarjetas con hasta 480 GB. [4]
- La D270 utiliza 32 núcleos Xe3P (256 motores vectoriales y 256 motores XMX) en una tarjeta PCIe 5.0 x16 de 350 W refrigerada por aire, calificada por Intel con 1,3 PFLOPS pico en FP8 y 1,5 TB/s de ancho de banda. [4]
- El muestreo para clientes de la Intel GPU D270 comenzó en octubre de 2026, mientras que los precios y las pruebas independientes de terceros siguen sin revelarse. [4]
- En las pruebas preliminares de ingeniería de Intel del 12 de diciembre de 2026 con una tarjeta de preproducción (Qwen4-35B-A3B, MXFP4, 8K entrada / 1K salida, MTP activado, TP1), tanto SGLang como vLLM alcanzaron casi 1.000 tokens/s de salida por debajo de 8 ms de TPOT medio y más de 2.000 tokens/s de salida por debajo de 30 ms de TPOT medio. [1]

## Cronología

- 2025-10-14: Intel anuncia su futura GPU para centros de datos orientada a la inferencia con nombre en clave Crescent Island (Xe3P, 160 GB LPDDR5X) en la OCP Global Summit de 2025. [2][5]
- 2026-06: La cobertura de Computex 2026 detalla el diseño PCIe de 350 W refrigerado por aire y las versiones de socios con hasta 480 GB de LPDDR5X. [6]
- 2026-08-24: Intel presenta la arquitectura de inferencia de IA agéntica de Crescent Island en Hot Chips 2026. [3]
- 2026-10-12: En la OCP Global Summit, Intel denomina al producto Intel GPU D270 (D-Series), publica sus especificaciones principales e inicia el muestreo para clientes. [4]
- 2026-12-12: Intel realiza mediciones preliminares de ingeniería de inferencia en una tarjeta D270 de preproducción ejecutando Qwen4-35B-A3B con SGLang y vLLM. [1]
- 2026-12-23: Intel publica su anuncio de preparación de software de la D270 detallando las mediciones preliminares del 12 de diciembre. [1]

## Fuentes

1. Intel GPU D270: Software Ready for Evolving AI Models. Intel Newsroom. publicado 2026-12-23. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html (consultado 2026-12-27; tier 3: official site)
2. Intel to Expand AI Accelerator Portfolio with New GPU (Crescent Island). Intel Newsroom. publicado 2025-10-14. https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/intel-to-expand-ai-accelerator-portfolio-with-new-gpu.html (consultado 2026-12-27; tier 3: official site)
3. Intel Crescent Island 160GB to 480GB LPDDR5X AI GPU at Hot Chips 2026. ServeTheHome. publicado 2026-08-24. https://www.servethehome.com/intel-crescent-island-160gb-to-480gb-lpddr5x-ai-gpu-at-hot-chips-2026/ (consultado 2026-12-27; tier 2: academic or news)
4. Intel's D270 puts inference in ordinary racks. Jon Peddie Research. publicado 2026-10-14. https://www.jonpeddie.com/news/intels-d270-puts-inference-in-ordinary-racks/ (consultado 2026-12-27; tier 2: academic or news)
5. Intel unveils Crescent Island, an inference-only GPU with Xe3P architecture and 160GB of memory. Tom's Hardware. publicado 2025-10-14. https://www.tomshardware.com/pc-components/gpus/intel-unveils-crescent-island-an-inference-only-gpu-with-xe3p-architecture-and-160gb-of-memory (consultado 2026-12-27; tier 2: academic or news)
6. Intel Crescent Island data center GPU supports up to 480GB LPDDR5X with 350W air-cooled TDP. TechSpot. publicado 2026-06-01. https://www.techspot.com/news/112608-intel-crescent-island-gpu-support-up-480gb-lpddr5x.html (consultado 2026-12-27; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Intel GPU D270 (Crescent Island)." Versión a1132ffb, 2026-12-27. https://mimirwiki.com/es/wiki/intel-gpu-d270
---

Canonical page: [https://mimirwiki.com/es/wiki/intel-gpu-d270](https://mimirwiki.com/es/wiki/intel-gpu-d270)
