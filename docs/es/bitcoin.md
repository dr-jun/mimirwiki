---
title: "Bitcoin"
subtitle: "Red descentralizada de pagos entre pares y activo digital nativo protegidos mediante prueba de trabajo y firmas digitales"
canonical_url: https://mimirwiki.com/es/wiki/bitcoin
language: es
page_class: concept
revision_sha256: d85135938ad6e14c41cf8ec45138317fbbb0a3da964a6fc72df80c995d4e2a98
date_modified: 2026-12-06
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/bitcoin.md
  txt: https://mimirwiki.com/es/wiki/bitcoin.txt
  json: https://mimirwiki.com/es/wiki/bitcoin.json
  jsonld: https://mimirwiki.com/es/wiki/bitcoin.jsonld
translations:
  en: https://mimirwiki.com/wiki/bitcoin
  ko: https://mimirwiki.com/ko/wiki/bitcoin
  ja: https://mimirwiki.com/ja/wiki/bitcoin
  zh: https://mimirwiki.com/zh/wiki/bitcoin
  de: https://mimirwiki.com/de/wiki/bitcoin
  fr: https://mimirwiki.com/fr/wiki/bitcoin
  pt: https://mimirwiki.com/pt/wiki/bitcoin
  ru: https://mimirwiki.com/ru/wiki/bitcoin
  it: https://mimirwiki.com/it/wiki/bitcoin
  hi: https://mimirwiki.com/hi/wiki/bitcoin
  ar: https://mimirwiki.com/ar/wiki/bitcoin
---

> Canonical page: [https://mimirwiki.com/es/wiki/bitcoin](https://mimirwiki.com/es/wiki/bitcoin)

# Bitcoin

> Bitcoin (BTC) es una red descentralizada de pagos entre pares y un activo digital presentados en 2008. Evita el doble gasto mediante pruebas de trabajo basadas en funciones hash y autentica el gasto con firmas digitales de curva elíptica sobre secp256k1 (ECDSA y Schnorr según BIP 340). En diciembre de 2026, una fuerte oleada de ventas coincidió con el temor del mercado a debilidades criptográficas descubiertas mediante IA. Ni OpenAI ni Anthropic señalaron que el esquema de firma de Bitcoin estuviera afectado. Los desarrolladores siguen debatiendo borradores de medidas de mitigación mediante bifurcaciones suaves, como BIP 360.

Bitcoin (BTC) es una red descentralizada de pagos electrónicos entre pares y el activo digital nativo de esa red. Satoshi Nakamoto presentó Bitcoin en un documento técnico publicado el 31 de octubre de 2008 con el fin de permitir transacciones directas por internet sin un emisor central ni un intermediario de confianza.

**También conocido como:** BTC, red Bitcoin

## Datos clave

- **Publicación del documento técnico:** 2008-10-31 (Satoshi Nakamoto) [1]
- **Mecanismo de consenso:** Prueba de trabajo basada en funciones hash [1]
- **Esquemas de firma:** ECDSA y Schnorr según BIP 340 (secp256k1) [3]
- **Estándar Taproot:** BIP 341 (SegWit v1, implementado) [4]
- **Borrador de mitigación de riesgos cuánticos:** BIP 360 P2MR (borrador, asignado el 2024-12-18) [5]

## Datos básicos

- **Símbolo / unidad:** BTC (subdivisión: satoshi) [2]
- **Autor original:** Satoshi Nakamoto [1]
- **Fecha del documento técnico:** 2008-10-31 [1]
- **Modelo contable:** Salidas de transacción no gastadas (UTXO) [2]
- **Curva elíptica:** secp256k1 [3]
- **BIP de firma implementadas:** BIP 340 (Schnorr), BIP 341 (Taproot) [3]
- **Borrador de BIP para la mitigación:** BIP 360 (Pay-to-Merkle-Root, P2MR) [5]
- **Proceso de actualización:** Bifurcaciones suaves de consenso mediante BIP [4]

## Arquitectura de Bitcoin, prueba de trabajo y modelo UTXO

Satoshi Nakamoto propuso Bitcoin el 31 de octubre de 2008 como un sistema de efectivo electrónico entre pares basado en pruebas criptográficas que prescinde de intermediarios financieros.[1] Para impedir el doble gasto sin una autoridad central, la red registra las transacciones con un sello temporal en una cadena de bloques que crece continuamente y se asegura mediante pruebas de trabajo basadas en funciones hash. Alterar la cadena exige repetir el trabajo computacional.[1]

En el protocolo de Bitcoin, las transacciones gastan satoshis al consumir como entradas salidas de transacciones anteriores que aún no se han gastado (UTXO) y al crear nuevas salidas bloqueadas mediante scripts de clave pública que establecen condiciones de gasto.[2] Para desbloquear una salida, quien la gasta proporciona un script de firma válido que satisface esas condiciones. El número de versión de la transacción, de cuatro bytes, permite introducir nuevas reglas de validación sin invalidar las transacciones anteriores.[2]

## Firmas de curva elíptica de Bitcoin y reglas de Taproot

Tradicionalmente, Bitcoin ha autenticado las transacciones mediante firmas ECDSA sobre la curva elíptica secp256k1 con resúmenes criptográficos SHA-256.[3] Para mejorar la seguridad demostrable, la resistencia a la maleabilidad y la eficiencia, la propuesta de mejora de Bitcoin (BIP) 340, asignada el 19 de enero de 2020 y ya implementada, estandarizó las firmas Schnorr de 64 bytes sobre secp256k1.[3]

La BIP 341 (Taproot), ya implementada, introdujo mediante una bifurcación suave de consenso las reglas de gasto de SegWit versión 1. Estas reglas combinan las firmas Schnorr de la BIP 340 con ramas de árboles de Merkle para que las salidas de transacción revelen en la cadena la mínima información sobre las condiciones de gasto.[4]

## Actualizaciones de consenso y BIP 360 (Pay-to-Merkle-Root)

Modificar las reglas de gasto o de criptografía de Bitcoin requiere actualizaciones de consenso en toda la red, generalmente mediante bifurcaciones suaves especificadas en propuestas de mejora de Bitcoin (BIP).[4][5] El algoritmo de Shor, ejecutado en una futura computadora cuántica con capacidad relevante para la criptografía (CRQC, por sus siglas en inglés), podría resolver el problema del logaritmo discreto en curvas elípticas y derivar claves privadas a partir de claves públicas expuestas. Ante esa posibilidad, los desarrolladores redactaron la BIP 360 (Pay-to-Merkle-Root, P2MR), un borrador al que se le asignó ese número el 18 de diciembre de 2024.[5]

La BIP 360 propone introducir mediante una bifurcación suave un tipo de salida similar a Pay-to-Taproot (P2TR) que elimina la posibilidad de gastar por la vía de la clave. Su objetivo es proteger contra los «ataques de exposición prolongada» a claves públicas de curva elíptica expuestas en la cadena.[5] El borrador de la BIP 360 indica expresamente que la propuesta deja sin cubrir los «ataques de exposición breve» mientras una transacción espera confirmación en la mempool. Incorporar firmas digitales poscuánticas requeriría otra propuesta en el futuro.[5]

## Oleada de ventas de diciembre de 2026 y afirmaciones de seguridad sin confirmar

A principios de diciembre de 2026, Bitcoin atrajo mayor atención del mercado cuando una fuerte caída de su precio coincidió con advertencias públicas de organismos de seguridad estadounidenses y laboratorios de IA sobre la seguridad criptográfica.[6][7] El 5 de diciembre de 2026, NPR entrevistó al periodista de Bloomberg News David Pan sobre la caída de Bitcoin de casi la mitad respecto a los niveles de octubre, en medio del temor a que los avances de la IA pudieran amenazar el cifrado de las criptomonedas. Bitcoin Magazine informó de que Bitcoin repuntó brevemente hasta acercarse a los 45.000 dólares tras el comunicado conjunto de OpenAI y Anthropic del 5 de diciembre.[6][7]

Ni OpenAI ni Anthropic identificaron los algoritmos criptográficos afectados ni afirmaron que las firmas de curva elíptica de Bitcoin sobre secp256k1 se vieran afectadas.[7] Al 6 de diciembre de 2026, seguían sin confirmarse una relación directa entre las debilidades criptográficas no divulgadas y el sistema de firmas de Bitcoin, el peso exacto de los temores sobre la seguridad en la oleada de ventas de diciembre y un posible calendario de adopción de la BIP 360.[5][7]

## Preguntas frecuentes

### ¿Qué algoritmos de firma digital utiliza Bitcoin?

Bitcoin utiliza tradicionalmente ECDSA sobre la curva elíptica secp256k1 con SHA-256. También admite firmas Schnorr de 64 bytes sobre secp256k1 conforme a los estándares BIP 340 y BIP 341 (Taproot), ya implementados. [3][4]

### ¿Dijeron OpenAI y Anthropic que se había vulnerado el cifrado de Bitcoin en diciembre de 2026?

No. En su comunicado conjunto del 5 de diciembre de 2026, ninguna de las dos empresas identificó los algoritmos afectados ni indicó si las firmas de curva elíptica de Bitcoin estaban implicadas. Ambas señalaron que los hallazgos no representaban una amenaza inmediata para el público. [7]

### ¿Qué es la BIP 360 (Pay-to-Merkle-Root) y está activa en Bitcoin?

La BIP 360 es un borrador de bifurcación suave al que se le asignó ese número el 18 de diciembre de 2024. Propone eliminar el gasto por la vía de la clave de Taproot para mitigar los ataques de exposición prolongada a claves públicas. Sigue pendiente de implementación y por sí sola no incorpora firmas poscuánticas. [5]

### ¿Cómo cambia Bitcoin sus reglas criptográficas o de gasto?

Los cambios en las reglas de validación de transacciones de Bitcoin requieren actualizaciones de consenso especificadas en propuestas de mejora de Bitcoin (BIP), como la bifurcación suave que activó Taproot (BIP 341). [4][5]

## Frases citables

- Satoshi Nakamoto publicó el documento técnico de Bitcoin el 31 de octubre de 2008 y propuso un sistema de efectivo electrónico entre pares con prueba de trabajo basada en funciones hash. [1]
- Las transacciones de Bitcoin gastan satoshis al consumir salidas de transacción no gastadas (UTXO) y verificar firmas digitales sobre la curva elíptica secp256k1. [2][3]
- Los estándares ya implementados BIP 340 y BIP 341 introdujeron mediante una bifurcación suave las firmas Schnorr de 64 bytes y las reglas de gasto de Taproot (SegWit versión 1). [3][4]
- La BIP 360 (Pay-to-Merkle-Root) es un borrador de bifurcación suave centrado en mitigar los ataques de exposición prolongada a claves públicas de curva elíptica. La implementación completa de firmas poscuánticas queda fuera de su alcance. [5]
- El 5 de diciembre de 2026, Bitcoin Magazine informó de que ni OpenAI ni Anthropic señalaron las firmas de curva elíptica de Bitcoin entre los elementos afectados en su comunicado conjunto sobre criptografía. [7]

## Cronología

- 2008-10-31: Satoshi Nakamoto publica el documento técnico de Bitcoin, en el que presenta un sistema de efectivo electrónico entre pares. [1]
- 2020-01-19: Se asignan los números BIP 340 a la propuesta de firmas Schnorr para secp256k1 y BIP 341 a la propuesta de reglas de gasto de Taproot para SegWit v1. [3][4]
- 2024-12-18: Se asigna el número BIP 360 (Pay-to-Merkle-Root, P2MR) al borrador que aborda los ataques de exposición prolongada a claves de curva elíptica. [5]
- 2026-12-05: NPR y Bitcoin Magazine informan sobre la fuerte oleada de ventas de Bitcoin en medio de preocupaciones por la seguridad criptográfica y sobre el repunte hasta cerca de los 45.000 dólares tras el comunicado conjunto de OpenAI y Anthropic. [6][7]

## Fuentes

1. Bitcoin: A Peer-to-Peer Electronic Cash System. Satoshi Nakamoto (bitcoin.org). publicado 2008-10-31. https://bitcoin.org/bitcoin.pdf (consultado 2026-12-06; tier 3: official site)
2. Transactions - Bitcoin Developer Guide. Bitcoin.org Developer Documentation. https://developer.bitcoin.org/devguide/transactions.html (consultado 2026-12-06; tier 3: official site)
3. BIP 340: Schnorr Signatures for secp256k1. Bitcoin Improvement Proposals (bips.dev). publicado 2020-01-19. https://bips.dev/340/ (consultado 2026-12-06; tier 2: academic or news)
4. BIP 341: Taproot: SegWit version 1 spending rules. Bitcoin Improvement Proposals (bips.dev). publicado 2020-01-19. https://bips.dev/341/ (consultado 2026-12-06; tier 2: academic or news)
5. BIP 360: Pay-to-Merkle-Root (P2MR). Bitcoin Improvement Proposals (bips.dev). publicado 2024-12-18. https://bips.dev/360/ (consultado 2026-12-06; tier 2: academic or news)
6. Bloomberg News' David Pan on Bitcoin's crash and AI threats to crypto security. NPR. publicado 2026-12-05. https://www.npr.org/2026/12/05/nx-s1-6064065/bloomberg-news-david-pan-on-bitcoins-crash-and-ai-threats-to-crypto-security (consultado 2026-12-06; tier 2: academic or news)
7. Anthropic, OpenAI Say AI-Found Encryption Flaws Pose No Immediate Threat. Bitcoin Magazine. publicado 2026-12-05. https://bitcoinmagazine.com/news/anthropic-openai-encryption-no-threat (consultado 2026-12-06; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Bitcoin." Versión d8513593, 2026-12-06. https://mimirwiki.com/es/wiki/bitcoin
---

Canonical page: [https://mimirwiki.com/es/wiki/bitcoin](https://mimirwiki.com/es/wiki/bitcoin)
