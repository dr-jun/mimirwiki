---
title: "Litografía ultravioleta extrema (EUV)"
subtitle: "Proceso de impresión de chips que utiliza luz de 13,5 nm"
canonical_url: https://mimirwiki.com/es/wiki/euv-lithography
language: es
page_class: concept
revision_sha256: 8a0a09306c630dc40aa867051a773e9964322ca64977c5c6c6c1445c9282a9b5
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/euv-lithography.md
  txt: https://mimirwiki.com/es/wiki/euv-lithography.txt
  json: https://mimirwiki.com/es/wiki/euv-lithography.json
  jsonld: https://mimirwiki.com/es/wiki/euv-lithography.jsonld
translations:
  en: https://mimirwiki.com/wiki/euv-lithography
  ko: https://mimirwiki.com/ko/wiki/euv-lithography
  ja: https://mimirwiki.com/ja/wiki/euv-lithography
  zh: https://mimirwiki.com/zh/wiki/euv-lithography
  de: https://mimirwiki.com/de/wiki/euv-lithography
  fr: https://mimirwiki.com/fr/wiki/euv-lithography
  pt: https://mimirwiki.com/pt/wiki/euv-lithography
  ru: https://mimirwiki.com/ru/wiki/euv-lithography
  it: https://mimirwiki.com/it/wiki/euv-lithography
  hi: https://mimirwiki.com/hi/wiki/euv-lithography
  ar: https://mimirwiki.com/ar/wiki/euv-lithography
---

> Canonical page: [https://mimirwiki.com/es/wiki/euv-lithography](https://mimirwiki.com/es/wiki/euv-lithography)

# Litografía ultravioleta extrema (EUV)

> La litografía ultravioleta extrema (EUV) imprime las capas más complejas de los chips avanzados con luz de 13,5 nm. Solo ASML fabrica estas máquinas, que cuestan unos 180 millones de dólares cada una, o unos 380 millones de dólares en el caso del modelo más reciente de alta apertura numérica (High-NA), según Tom's Hardware. Nunca se han vendido a China. El grupo de investigación Epoch AI estima que la fabricación de los chips de IA de Nvidia consumió entre el 5,8 % y el 8,9 % de la capacidad mundial de EUV en 2026.

La litografía ultravioleta extrema (EUV) es un proceso de fabricación de chips que imprime patrones de circuitos sobre obleas de silicio con luz de una longitud de onda muy corta, de 13,5 nanómetros. Los fabricantes de chips la utilizan para trazar las líneas más finas en chips avanzados de inteligencia artificial (IA) y teléfonos inteligentes. Dado que incluso el aire absorbe esta luz, las máquinas operan en el vacío y emplean espejos en lugar de lentes. La empresa neerlandesa ASML es el único fabricante de máquinas EUV.

**También conocido como:** EUV, EUVL, Litografía EUV, EUV de alta NA (High-NA EUV)

## Datos clave

- **Longitud de onda:** 13,5 nm, más de 14 veces más corta que la luz de 193 nm de las máquinas anteriores [2]
- **Fabricante:** Solo ASML; 48 sistemas EUV entregados en 2025 [7]
- **Precio (Tom's Hardware):** Unos 180 millones de dólares (NXE:3800E); unos 380 millones de dólares (EXE:5200B, High-NA) (al 2026-05-01) [7]
- **Resolución:** 13 nm (EUV estándar); 8 nm (EUV de alta NA) [3]
- **Proporción utilizada para los chips de IA de Nvidia (estimación de Epoch AI):** 5,8-8,9 % de la capacidad mundial de EUV en 2026 (al 2026-12-22) [1]

## Datos básicos

- **Longitud de onda:** 13,5 nm [2]
- **Fuente de luz:** Plasma láser de gotas de estaño (50.000 veces por segundo) [2]
- **Óptica:** Trayectoria en el vacío, espejos multicapa, retícula reflectante [3]
- **EUV estándar (NXE):** 0,33 NA, resolución de 13 nm [3]
- **EUV de alta NA (EXE):** 0,55 NA, resolución de 8 nm [3]
- **Fabricante:** ASML (el único) [1]
- **Entregas en 2025:** 48 máquinas EUV (Tom's Hardware) [7]
- **Precios comunicados:** Unos 180 millones de dólares (NXE:3800E); unos 380 millones de dólares (EXE:5200B) (al 2026-05-01) [7]

## Cómo la litografía ultravioleta extrema genera luz e imprime circuitos

Para generar luz de 13,5 nm, la litografía EUV comercial dispara gotas de estaño fundido de unos 25 micrómetros de ancho a 70 metros por segundo, según [ASML](https://mimirwiki.com/es/wiki/asml).[2] Un primer pulso láser más débil aplana cada gota, y un segundo pulso más potente la vaporiza hasta convertirla en un plasma que emite luz ultravioleta extrema; esto ocurre 50.000 veces por segundo.[2]

Dado que el aire absorbe la luz de 13,5 nm, toda la trayectoria óptica se encuentra en el vacío.[3] En lugar de lentes de vidrio, los sistemas EUV hacen rebotar la luz en espejos multicapa para reducir cuatro veces el patrón del circuito procedente de una retícula reflectante (la máscara con el patrón maestro) sobre la oblea de silicio.[3] Los fabricantes de chips no imprimen todas las capas con EUV: solo las capas más complejas emplean EUV, mientras que las capas más sencillas siguen utilizando herramientas más antiguas de ultravioleta profundo (DUV).[3]

## Comparación entre DUV, EUV y EUV de alta NA

Una longitud de onda más corta permite trazar líneas más finas. Las máquinas anteriores de ultravioleta profundo (DUV) con láser de fluoruro de argón utilizan luz de 193 nm, y la luz EUV es más de 14 veces más corta.[2] La apertura numérica (NA) describe cuánta luz puede captar el sistema óptico, y una NA mayor también permite obtener líneas más finas.[3][6]

| Método | Longitud de onda | NA | Elemento más pequeño | Máquina de ejemplo |
| --- | --- | --- | --- | --- |
| DUV (fluoruro de argón) | 193 nm [2] | 1,35 (inmersión NXT:2100i) [7] | 38 nm (ASML) [2] | TWINSCAN NXT:2100i [7] |
| EUV (baja NA) | 13,5 nm [2] | 0,33 [3] | 13 nm [3] | NXE:3800E [7] |
| EUV de alta NA (High-NA EUV) | 13,5 nm [2] | 0,55 [3] | 8 nm [3] | EXE:5200B [7] |

La EUV de alta NA conlleva nuevas dificultades, según *Semiconductor Engineering*. La imagen se mantiene nítida en un intervalo de alturas más reducido, y el área impresa en una sola exposición es más pequeña en una dirección, por lo que es posible que los diseños grandes deban unirse a partir de dos exposiciones.[6]

## Historia de la litografía EUV del laboratorio a la fábrica

Según la reseña histórica de ASML, el investigador japonés Hiroo Kinoshita proyectó las primeras imágenes EUV a mediados de la década de 1980 y presentó el resultado en una conferencia en 1986.[4] ASML comenzó a desarrollar sistemas EUV en 1997 y envió sus primeros prototipos al centro de investigación belga imec y a la Universidad Estatal de Nueva York en Albany (State University of New York at Albany) en 2006.[4]

En 2010, ASML entregó su primera herramienta de preproducción, la `NXE:3100`, a un laboratorio de investigación de Samsung. Pasaron nueve años más antes de que los clientes lanzaran productos fabricados con EUV.[4] ASML afirma haber invertido más de 6.000 millones de euros a lo largo de 17 años para llevar la tecnología EUV a la fabricación industrial.[3]

## Fabricante de máquinas EUV, precios, usuarios y normas de exportación a China

ASML, de los Países Bajos, es la única empresa que fabrica máquinas EUV.[1][7] Según *Tom's Hardware* (1 de mayo de 2026), ASML entregó 48 sistemas EUV en 2025, con un precio aproximado de 180 millones de dólares por una `NXE:3800E` y de unos 380 millones de dólares por una `EXE:5200B` de alta NA (High-NA).[7] TrendForce informó el 17 de julio de 2025 que ASML confirmó su primer envío de un sistema `EXE:5200` de alta NA, vinculado según los informes a los preparativos del proceso `14A` de Intel.[9]

- **Intel:** Planea utilizar EUV de alta NA en su proceso `14A`, con el objetivo de iniciar la producción de prueba (risk production) en 2027 (*Tom's Hardware*).[7]
- **SK hynix:** Instaló un sistema comercial de alta NA en su planta de fabricación M16 en Icheon, Corea del Sur, en septiembre de 2025 (*Tom's Hardware*).[7]
- **[Samsung Electronics](https://mimirwiki.com/es/wiki/samsung-foundry):** Recibió su primera `EXE:5200B` en octubre de 2025 (*Tom's Hardware*).[7]
- **TSMC:** Declaró que no utilizará EUV de alta NA para sus nodos `A16` ni `A14` (*Tom's Hardware*).[7]
- **imec:** Anunció la llegada de un sistema `EXE:5200` de alta NA de ASML el 18 de marzo de 2026.[5]

Las máquinas EUV nunca se han vendido a China. Las ventas están bloqueadas desde 2019 bajo presión de Estados Unidos, aunque clientes chinos habían realizado pedidos, según informó *Tom's Hardware*.[7] La Ley de Modernización de los Controles de Exportación ([Export Controls Modernization Act](https://mimirwiki.com/es/wiki/export-controls-modernization-act)) de Estados Unidos, aprobada por el Congreso en diciembre de 2026, también podría afectar a máquinas menos avanzadas y a su mantenimiento si se convierte en ley, según BBC News.[8]

## Capacidad estimada de EUV utilizada por los chips de IA de Nvidia

El 22 de diciembre de 2026, el grupo de investigación Epoch AI publicó una estimación basada en modelos sobre qué proporción de la capacidad mundial de impresión de obleas con EUV se destina a fabricar chips de IA de [Nvidia](https://mimirwiki.com/es/wiki/nvidia).[1] Una exposición equivale a que una oblea de silicio pase una vez por una máquina EUV para imprimir una capa de circuito.[1]

| Año | Proporción de la capacidad mundial de EUV (rango estimado) | Exposiciones (estimación) |
| --- | --- | --- |
| 2023 | 0,6-1,2 % [1] | 0,73 millones [1] |
| 2025 | 4,1-6,6 % [1] | 7,4 millones [1] |
| 2026 | 5,8-8,9 % [1] | 12,6 millones [1] |

Alrededor del 60 % del crecimiento provino de la [memoria de gran ancho de banda (HBM)](https://mimirwiki.com/es/wiki/hbm4e) acoplada a los chips, según Epoch AI.[1] En 2026, las exposiciones para los chips de Nvidia crecieron un 72 % estimado, mientras que la capacidad mundial de EUV aumentó entre un 24 % y un 25 %.[1] Las estimaciones parten del supuesto de que los chips se imprimen dos trimestres antes de su venta, por lo que las cifras a partir del segundo trimestre de 2026 se basan en parte en previsiones de ventas.[1] Nvidia y sus proveedores publican pocos de los datos en los que se sustentan dichas cifras.[1]

## Preguntas frecuentes

### ¿Qué es la litografía ultravioleta extrema (EUV)?

La litografía ultravioleta extrema (EUV) es un proceso de fabricación de chips que imprime circuitos sobre obleas de silicio con luz de 13,5 nanómetros. Los fabricantes de chips la utilizan para las capas más complejas de los chips avanzados y emplean máquinas más antiguas de ultravioleta profundo (DUV) para el resto. [2][3]

### ¿Quién fabrica las máquinas de litografía EUV?

ASML, de los Países Bajos, es la única empresa que fabrica máquinas EUV. Entregó 48 unidades en 2025, según Tom's Hardware. [1][7]

### ¿Cuánto cuesta una máquina EUV?

Una máquina EUV cuesta unos 180 millones de dólares (el modelo NXE:3800E de ASML), y el modelo más reciente de alta apertura numérica (High-NA) EXE:5200B cuesta unos 380 millones de dólares, según informó Tom's Hardware en mayo de 2026. [7]

### ¿En qué se diferencia la EUV de alta NA de la EUV estándar?

La EUV de alta NA (High-NA EUV) utiliza la misma luz de 13,5 nm, pero capta una mayor cantidad: la apertura numérica (NA) pasa de 0,33 a 0,55. Esto le permite imprimir elementos de 8 nm, frente a los 13 nm de la EUV estándar. A cambio, el área impresa en una sola exposición es más pequeña en una dirección. [3][6]

### ¿Puede China comprar máquinas de litografía EUV?

No. Las máquinas EUV nunca se han vendido a China y sus ventas están bloqueadas desde 2019 por presión de Estados Unidos, según Tom's Hardware. La Ley de Modernización de los Controles de Exportación (Export Controls Modernization Act) de Estados Unidos, aprobada por el Congreso en diciembre de 2026, también podría afectar a máquinas menos avanzadas y al mantenimiento si entra en vigor. [7][8]

### ¿Qué proporción de la capacidad mundial de EUV utilizan los chips de IA de Nvidia?

La fabricación de los chips de IA de Nvidia consumió entre el 5,8 % y el 8,9 % estimado de la capacidad mundial de EUV en 2026, frente al 0,6-1,2 % en 2023, según Epoch AI. Alrededor del 60 % de ese crecimiento provino de la memoria de gran ancho de banda acoplada a los chips. [1]

## Frases citables

- La litografía ultravioleta extrema (EUV) imprime circuitos de chips utilizando luz de 13,5 nm, una longitud de onda más de 14 veces más corta que la de 193 nm de los sistemas DUV de fluoruro de argón. [2]
- Según ASML, la luz EUV se genera 50.000 veces por segundo al impactar gotas de estaño fundido (de unos 25 micrómetros de ancho, que viajan a 70 m/s) con dos pulsos láser en el vacío. [2][3]
- ASML fabrica dos gamas de sistemas EUV: los sistemas NXE de 0,33 NA (resolución de 13 nm) y los sistemas EXE de alta NA (High-NA) de 0,55 NA (resolución de 8 nm). [3]
- ASML inició su programa EUV en 1997, entregó sus primeros prototipos en 2006 y envió la máquina de preproducción NXE:3100 a Samsung en 2010. [4]
- ASML es el único fabricante de máquinas EUV; entregó 48 unidades en 2025 y cuestan unos 180 millones de dólares (NXE:3800E) o 380 millones de dólares (EXE:5200B de alta NA), según Tom's Hardware. [1][7]
- Intel planea utilizar EUV de alta NA para su proceso 14A, SK hynix y Samsung Electronics recibieron máquinas de alta NA en 2025, y TSMC ha declarado que no empleará alta NA para sus procesos A16 y A14. [7]
- Epoch AI estima que la fabricación de los chips de IA de Nvidia representó entre el 5,8 % y el 8,9 % de la capacidad mundial de EUV en 2026, en comparación con el 0,6-1,2 % en 2023. [1]
- Las máquinas EUV nunca se han vendido a China; las ventas están bloqueadas desde 2019 bajo presión de Estados Unidos, según Tom's Hardware. [7]

## Cronología

- 1986: Hiroo Kinoshita presenta las primeras imágenes EUV proyectadas en una conferencia. [4]
- 1997: ASML inicia el desarrollo comercial de la litografía EUV. [4]
- 2006: ASML envía sus primeros prototipos de máquinas EUV al centro imec en Bélgica y a la Universidad Estatal de Nueva York en Albany (State University of New York at Albany). [4]
- 2010: ASML envía su primera herramienta EUV de preproducción, la NXE:3100, a un laboratorio de investigación de Samsung. [4]
- 2025-07-17: TrendForce informa que ASML confirmó su primer envío del sistema EUV de alta NA EXE:5200, vinculado según los informes a los preparativos del proceso 14A de Intel. [9]
- 2025-09: SK hynix instala un sistema comercial EUV de alta NA en su planta M16 de Icheon (Tom's Hardware). [7]
- 2025-10: Samsung Electronics recibe su primer sistema EUV de alta NA EXE:5200B (Tom's Hardware). [7]
- 2026-03-18: imec anuncia la llegada de un sistema EUV de alta NA EXE:5200 de ASML. [5]
- 2026-12-22: Epoch AI estima que la fabricación de los chips de IA de Nvidia consumió entre el 5,8 % y el 8,9 % de la capacidad mundial de EUV en 2026. [1]

## Fuentes

1. Nvidia's AI chips use 6-9% of world EUV capacity, up from 1% in 2023. Epoch AI. publicado 2026-12-22. https://epoch.ai/data-insights/nvidia-euv-capacity-share (consultado 2026-12-28; tier 2: academic or news)
2. Light & lasers - Lithography principles. ASML. https://www.asml.com/en/technology/lithography-principles/light-and-lasers (consultado 2026-12-28; tier 3: official site)
3. EUV lithography systems - Products. ASML. https://www.asml.com/en/products/euv-lithography-systems (consultado 2026-12-28; tier 3: official site)
4. Making EUV: from lab to fab. ASML. publicado 2022-03-30. https://www.asml.com/en/company/stories/2022/making-euv-lab-to-fab (consultado 2026-12-28; tier 3: official site)
5. Imec receives the world's most advanced High NA EUV system. imec. publicado 2026-03-18. https://www.imec-int.com/en/press/imec-receives-worlds-most-advanced-high-na-euv-system (consultado 2026-12-28; tier 3: official site)
6. EUV: Extreme Ultraviolet Lithography. Semiconductor Engineering. https://semiengineering.com/knowledge_centers/manufacturing/lithography/euv/ (consultado 2026-12-28; tier 2: academic or news)
7. ASML's roadmap for chipmaking lithography tools examined - from DUV to Low-NA, High-NA, Hyper-NA, and beyond. Tom's Hardware. publicado 2026-05-01. https://www.tomshardware.com/tech-industry/semiconductors/asml-lithograpy-roadmap-examined-from-duv-to-hyper-na (consultado 2026-12-28; tier 2: academic or news)
8. China warns of global economic chaos over US chip law. BBC News. publicado 2026-12-25. https://www.bbc.co.uk/news/articles/c9x22ny8pjpno (consultado 2026-12-28; tier 2: academic or news)
9. [News] ASML Confirms First High-NA EUV EXE:5200 Shipment, Reportedly Prepping for Intel's 14A in 2027. TrendForce. publicado 2025-07-17. https://www.trendforce.com/news/2025/07/17/news-asml-confirms-first-high-na-euv-exe5200-shipment-reportedly-prepping-for-intels-14a-in-2027/ (consultado 2026-12-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Litografía ultravioleta extrema (EUV)." Versión 8a0a0930, 2026-12-28. https://mimirwiki.com/es/wiki/euv-lithography
---

Canonical page: [https://mimirwiki.com/es/wiki/euv-lithography](https://mimirwiki.com/es/wiki/euv-lithography)
