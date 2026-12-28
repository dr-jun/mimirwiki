---
title: "HBM4E"
subtitle: "Memoria de gran ancho de banda de séptima generación para procesadores de IA"
canonical_url: https://mimirwiki.com/es/wiki/hbm4e
language: es
page_class: concept
revision_sha256: 5aa9e29d5be8a6b54de60deac6b84ea07187449b959b989156a1d07912c7a99b
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/es/wiki/hbm4e.md
  txt: https://mimirwiki.com/es/wiki/hbm4e.txt
  json: https://mimirwiki.com/es/wiki/hbm4e.json
  jsonld: https://mimirwiki.com/es/wiki/hbm4e.jsonld
translations:
  en: https://mimirwiki.com/wiki/hbm4e
  ko: https://mimirwiki.com/ko/wiki/hbm4e
  ja: https://mimirwiki.com/ja/wiki/hbm4e
  zh: https://mimirwiki.com/zh/wiki/hbm4e
  de: https://mimirwiki.com/de/wiki/hbm4e
  fr: https://mimirwiki.com/fr/wiki/hbm4e
  pt: https://mimirwiki.com/pt/wiki/hbm4e
  ru: https://mimirwiki.com/ru/wiki/hbm4e
  it: https://mimirwiki.com/it/wiki/hbm4e
  hi: https://mimirwiki.com/hi/wiki/hbm4e
  ar: https://mimirwiki.com/ar/wiki/hbm4e
---

> Canonical page: [https://mimirwiki.com/es/wiki/hbm4e](https://mimirwiki.com/es/wiki/hbm4e)

# HBM4E

> HBM4E es la memoria de gran ancho de banda de séptima generación para procesadores de IA. La empresa de tecnología de memoria Rambus le atribuye 16 Gbps por pin y unos 4,1 TB/s por pila, el doble de la tasa estándar de HBM4. Samsung Electronics envió las primeras muestras el 29 de mayo de 2026. SK hynix anunció el 27 de diciembre de 2026 el inicio de la producción en masa de una versión de 8 capas y 32 GB.

HBM4E es la séptima generación de la memoria de gran ancho de banda (HBM), un tipo de memoria que apila chips DRAM unos sobre otros y se sitúa justo al lado de un procesador de IA. Suministra datos al procesador más rápido que la generación anterior, HBM4. En la parte inferior de cada pila se encuentra una matriz base (base die), un chip que controla el tráfico entre la memoria y el procesador. SK hynix, Samsung Electronics y Micron desarrollan o fabrican HBM4E para procesadores de IA previstos a partir de 2027.

**También conocido como:** High Bandwidth Memory 4E, HBM de séptima generación

## Datos clave

- **Velocidad (comparativa de Rambus):** 16 Gbps por pin; 4.096 GB/s por pila [7]
- **Primeras muestras:** Samsung Electronics, 12 capas y 48 GB, 29 de mayo de 2026 (al 2026-05-29) [5]
- **Muestras de SK hynix:** 12 capas y 48 GB, 18 de junio de 2026 (al 2026-06-18) [2]
- **Producción en masa de SK hynix:** 8 capas y 32 GB, anunciada el 27 de diciembre de 2026 (al 2026-12-27) [1]
- **Estándar de la generación anterior:** HBM4, estándar JEDEC JESD270-4A (diciembre de 2025) [6]

## Datos básicos

- **Generación:** HBM de séptima generación (sucesora de HBM4) [11]
- **Tipo de memoria:** Chips DRAM apilados sobre una matriz base [1]
- **Ancho de interfaz:** 2.048 bits, igual que HBM4 [7]
- **Velocidad (comparativa de Rambus):** 16 Gbps por pin; 4.096 GB/s por pila [7]
- **Capacidades anunciadas:** 8 capas y 32 GB, 12 capas y 48 GB, 16 capas y 64 GB (planificada) [5]
- **Estándar de la generación anterior:** JEDEC JESD270-4A, versión 1.1 (diciembre de 2025) [6]
- **Principales fabricantes:** SK hynix, Samsung Electronics, Micron [9]
- **Hito más reciente:** SK hynix inicia la producción en masa de la versión de 8 capas y 32 GB (2026-12-27) (al 2026-12-27) [1]

## Cómo funciona HBM4E y por qué la utilizan los chips de IA

HBM4E, al igual que las anteriores memorias de gran ancho de banda, apila chips DRAM unos sobre otros y coloca la pila justo al lado del procesador.[6][7] Ambos elementos están conectados mediante una ruta muy ancha de 2.048 líneas de datos, lo que permite mover una gran cantidad de datos a la vez.[7] Los procesadores de IA necesitan esta capacidad porque el ancho de banda de la memoria se ha convertido en un importante cuello de botella para las tareas de IA.[7]

La matriz base situada en la parte inferior de la pila controla el movimiento de datos entre los chips DRAM apilados y el sistema externo.[1] Los espacios entre los chips se rellenan para proteger los circuitos. SK hynix denomina a su método Advanced MR-MUF: se inyecta un material protector líquido entre los chips y se endurece.[1]

## Comparación de HBM4E con HBM3E y HBM4

HBM4 duplicó el ancho de interfaz de HBM3E, y HBM4E duplica la velocidad estándar por pin de HBM4, según Rambus, una empresa que comercializa diseños de controladores de memoria.[7] El estándar de HBM4 publicado por el organismo industrial JEDEC es JESD270-4A (versión 1.1, diciembre de 2025).[6]

| Generación | Velocidad por pin | Ancho de interfaz | Ancho de banda por pila |
| --- | --- | --- | --- |
| HBM3E | 9,6 Gbps [7] | 1.024 bits [7] | 1.229 GB/s [7] |
| HBM4 | 8,0 Gbps [7] | 2.048 bits [7] | 2.048 GB/s [7] |
| HBM4E | 16,0 Gbps [7] | 2.048 bits [7] | 4.096 GB/s [7] |

Gbps significa gigabits por segundo. Los productos reales difieren de estas velocidades de referencia. Samsung Electronics, por ejemplo, informó haber alcanzado 11,7 Gbps con su HBM4 en pruebas.[5]

## Desarrollo de HBM4E en SK hynix, Samsung Electronics y Micron

SK hynix, Samsung Electronics y Micron han anunciado productos o planes sobre HBM4E hasta diciembre de 2026.[1][5][9]

| Empresa | Capas y capacidad | Velocidad, según la empresa | Matriz base | Estado |
| --- | --- | --- | --- | --- |
| [SK hynix](https://mimirwiki.com/es/wiki/sk-hynix) | 8 capas y 32 GB, y 12 capas y 48 GB [1] | Más de 16 Gbps por pin (8 capas) [1] | Proceso de 12 nm [1] | Muestras de 12 capas en junio de 2026; 8 capas en producción en masa, anunciada el 27 de diciembre de 2026 [1][2] |
| [Samsung Electronics](https://mimirwiki.com/es/wiki/samsung-foundry) | 12 capas y 48 GB; planificadas de 8 capas y 32 GB y de 16 capas y 64 GB [5] | 14 Gbps por pin, hasta 16 Gbps; hasta 3,6 TB/s por pila [5] | Proceso de 4 nm, fabricada por Samsung Foundry [5] | Muestras de 12 capas en mayo de 2026; producción en masa prevista para el primer semestre de 2027, posiblemente en marzo, según informó SamMobile [5][8] |
| [Micron Technology](https://mimirwiki.com/es/wiki/micron-technology) | No anunciado | No anunciada | Versiones personalizadas fabricadas por TSMC [10] | Producción en masa prevista para 2027 [9] |

Tanto SK hynix como Samsung fabrican los chips DRAM con el proceso de clase 10 nm de sexta generación, conocido como 1c.[1][5] Samsung afirma que su HBM4E de 12 capas tiene un 16 % más de eficiencia energética que HBM4 y una resistencia térmica más de un 14 % superior.[5]

## Anuncio de producción en masa de HBM4E de 8 capas de SK hynix

SK hynix anunció el 27 de diciembre de 2026 que había finalizado el desarrollo de HBM4E e iniciado la producción en masa de la versión de 8 capas. Cada pila contiene ocho chips DRAM de 32 gigabits, para un total de 32 GB.[1] La agencia de noticias Yonhap (Yonhap News Agency) informó que ninguna otra empresa había producido en masa HBM4E de 8 capas con anterioridad.[11] Según SK hynix, el producto funciona a más de 16 Gbps por pin y ofrece más de un 20 % adicional de eficiencia energética en comparación con HBM4. La cifra compara ambos productos de memoria entre sí.[1]

SK hynix había enviado muestras de una versión de 12 capas y 48 GB en junio de 2026.[2] La empresa explicó que eligió primero la versión de 8 capas para la producción en masa porque los clientes requieren más pilas HBM a medida que fabrican más aceleradores de IA, y su demanda se ha desplazado hacia las pilas de 8 capas y 32 GB.[1] *The Hankyoreh* informó que la primera producción está destinada principalmente a pruebas de los clientes.[3] El suministro a gran escala seguirá los calendarios de lanzamiento de los productos de los clientes, según SK hynix.[1]

## Aceleradores de IA previstos y perspectivas de suministro de HBM4E

HBM4E está diseñada para aceleradores de IA, los procesadores que entrenan y ejecutan modelos de inteligencia artificial. *The Korea Times* informó en junio de 2026 que es probable que Vera Rubin Ultra de [Nvidia](https://mimirwiki.com/es/wiki/nvidia), previsto para 2027, utilice 12 pilas HBM4E por GPU, frente a las ocho pilas HBM4 de Vera Rubin.[4]

La expansión de HBM también influye en los equipos de fabricación de chips. El grupo de investigación Epoch AI estimó en diciembre de 2026 que HBM representó alrededor del 60 % del crecimiento registrado entre 2023 y 2026 en el uso de [litografía ultravioleta extrema (EUV)](https://mimirwiki.com/es/wiki/euv-lithography) para los chips de IA de Nvidia.[12]

## Preguntas frecuentes

### ¿Qué es HBM4E?

HBM4E es la séptima generación de memoria de gran ancho de banda. Apila chips DRAM unos sobre otros y se sitúa junto a un procesador de IA, de modo que los datos llegan al procesador más rápido que con la generación anterior, HBM4. [1][7][11]

### ¿En qué se diferencia HBM4E de HBM4?

HBM4E envía datos más rápido a través de la misma interfaz de 2.048 bits que HBM4. En una comparativa de Rambus, HBM4E funciona a 16 Gbps por pin y 4.096 GB/s por pila, el doble de la velocidad estándar de HBM4, que es de 8 Gbps y 2.048 GB/s. Los productos reales varían: la memoria HBM4 de Samsung alcanzó 11,7 Gbps en pruebas. [5][7]

### ¿Qué velocidad alcanza HBM4E?

HBM4E está clasificada en 16 Gbps por pin, o 4.096 GB/s por pila, según una comparativa de Rambus. SK hynix afirma que su producto de 8 capas funciona a más de 16 Gbps por pin. Samsung Electronics señala que sus muestras de 12 capas funcionan a 14 Gbps y pueden alcanzar los 16 Gbps. [1][5][7]

### ¿Cuándo comenzó SK hynix la producción en masa de HBM4E?

SK hynix anunció el inicio de la producción en masa de HBM4E el 27 de diciembre de 2026 con la versión de 8 capas y 32 GB. La agencia de noticias Yonhap informó que fue la primera memoria HBM4E de 8 capas producida en masa. El suministro a gran escala seguirá los calendarios de lanzamiento de los productos de los clientes. [1][11]

### ¿Por qué SK hynix produjo en masa la HBM4E de 8 capas antes que la de 12 capas?

SK hynix indicó que la demanda de los clientes se ha desplazado hacia la versión de 8 capas y 32 GB porque fabricar más aceleradores de IA requiere más pilas HBM. La empresa había enviado muestras de 12 capas y 48 GB en junio de 2026. The Hankyoreh informó que la primera producción de 8 capas se destina principalmente a pruebas de los clientes. [1][2][3]

### ¿Cuándo producirán en masa HBM4E Samsung Electronics y Micron?

Samsung Electronics había previsto la producción en masa para el primer semestre de 2027, y SamMobile informó el 14 de diciembre de 2026, citando a un periódico surcoreano, que la fecha se había adelantado a marzo de 2027. Micron planea producir en masa HBM4E en 2027, según TrendForce. [8][9]

## Frases citables

- HBM4E es la séptima generación de memoria de gran ancho de banda, que apila chips DRAM sobre una matriz base junto a un procesador de IA. [1][11]
- En una comparativa de Rambus, HBM4E funciona a 16 Gbps por pin a través de una interfaz de 2.048 bits, lo que equivale a 4.096 GB/s por pila, el doble de la tasa estándar de HBM4. [7]
- JEDEC publicó el estándar de la generación anterior HBM4, JESD270-4A (versión 1.1), en diciembre de 2025. [6]
- SK hynix anunció el 27 de diciembre de 2026 el inicio de la producción en masa de HBM4E de 8 capas y 32 GB, un hecho que la agencia de noticias Yonhap señaló como primicia en la industria. [1][11]
- Según SK hynix, su HBM4E de 8 capas funciona a más de 16 Gbps por pin y tiene más de un 20 % adicional de eficiencia energética respecto a HBM4. [1]
- Samsung Electronics comenzó a enviar muestras de HBM4E de 12 capas y 48 GB el 29 de mayo de 2026 y sitúa su velocidad en 14 Gbps por pin, con posibilidad de alcanzar hasta 16 Gbps. [5]
- Micron planea producir en masa HBM4E en 2027, y TSMC fabricará sus matrices base personalizadas. [9][10]
- The Korea Times informó en junio de 2026 que es probable que Vera Rubin Ultra de Nvidia, previsto para 2027, utilice 12 pilas HBM4E por GPU. [4]

## Cronología

- 2024-12-20: Tom's Hardware informa que TSMC fabricará matrices base personalizadas de HBM4E para Micron. [10]
- 2025-12-01: JEDEC publica el estándar HBM4 JESD270-4A (versión 1.1, con fecha de diciembre de 2025). [6]
- 2026-05-29: Samsung Electronics envía muestras de HBM4E de 12 capas y 48 GB a los clientes. [5]
- 2026-06-18: SK hynix envía muestras de HBM4E de 12 capas y 48 GB a los clientes. [2]
- 2026-12-14: SamMobile informa que Samsung Electronics ha adelantado su producción en masa de HBM4E a marzo de 2027. [8]
- 2026-12-27: SK hynix anuncia el inicio de la producción en masa de HBM4E de 8 capas y 32 GB. [1][11]

## Fuentes

1. SK hynix Completes Development and Begins Mass Production of 'HBM4E'. SK hynix. publicado 2026-12-27. https://news.skhynix.com/en/mass-production-hbm4e/ (consultado 2026-12-28; tier 3: official site)
2. SK hynix Ships Samples of 12-Layer Next-Gen 'HBM4E'. SK hynix. publicado 2026-06-18. https://news.skhynix.com/en/sk-hynix-ships-samples-of-12-layer-next-gen-hbm4e-2/ (consultado 2026-12-28; tier 3: official site)
3. SK하이닉스, 차세대 메모리 'HBM4E' 8단 양산 개시. 한겨레. publicado 2026-12-27. https://www.hani.co.kr/arti/economy/marketing/1293787.html (consultado 2026-12-28; tier 2: academic or news)
4. SK hynix ships 12-high HBM4E samples to customers. The Korea Times. publicado 2026-06-18. https://www.koreatimes.co.kr/business/tech-science/20260618/sk-hynix-ships-12-high-hbm4e-samples-to-customers (consultado 2026-12-28; tier 2: academic or news)
5. Samsung Electronics Begins Shipment of Industry-First HBM4E Samples. Samsung Electronics. publicado 2026-05-29. https://news.samsung.com/global/samsung-electronics-begins-shipment-of-industry-first-hbm4e-samples (consultado 2026-12-28; tier 3: official site)
6. High Bandwidth Memory (HBM4) DRAM. JEDEC. publicado 2025-12-01. https://www.jedec.org/standards-documents/docs/jesd270-4a (consultado 2026-12-28; tier 2: academic or news)
7. High Bandwidth Memory (HBM): Everything You Need to Know. Rambus. publicado 2026-03-04. https://www.rambus.com/blogs/hbm3-everything-you-need-to-know/ (consultado 2026-12-28; tier 3: official site)
8. Samsung could become the world's first company to mass-produce HBM4E chips. SamMobile. publicado 2026-12-14. https://www.sammobile.com/news/samsung-become-world-first-company-make-hbm4e-chips/ (consultado 2026-12-28; tier 2: academic or news)
9. [News] Samsung Starts Shipping Industry-First HBM4E Samples 3 Months After HBM4 Ramp; Performance Up 20%+. TrendForce. publicado 2026-05-29. https://www.trendforce.com/news/2026/05/29/news-samsung-starts-shipping-industry-first-hbm4e-samples-three-months-after-hbm4-mass-production-performance-up-over-20/ (consultado 2026-12-28; tier 2: academic or news)
10. Micron's HBM4E heralds a new era of customized memory for AI GPUs and beyond. Tom's Hardware. publicado 2024-12-20. https://www.tomshardware.com/pc-components/gpus/microns-hbm4e-heralds-a-new-era-of-customized-memory-for-ai-gpus-and-beyond (consultado 2026-12-28; tier 2: academic or news)
11. SK하이닉스, 7세대 HBM4E 개발 완료…세계 최초 8단 양산 개시(종합). 연합뉴스. publicado 2026-12-27. https://www.yna.co.kr/view/AKR20261227012800003 (consultado 2026-12-28; tier 2: academic or news)
12. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (consultado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "HBM4E." Versión 5aa9e29d, 2026-12-28. https://mimirwiki.com/es/wiki/hbm4e
---

Canonical page: [https://mimirwiki.com/es/wiki/hbm4e](https://mimirwiki.com/es/wiki/hbm4e)
