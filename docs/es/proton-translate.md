---
title: "Proton Translate"
subtitle: "Traductor web centrado en la privacidad, con tecnología de Lumo AI en 75 idiomas"
canonical_url: https://mimirwiki.com/es/wiki/proton-translate
language: es
page_class: entity
revision_sha256: 61bd650a92081bab86394a86a98482f387b9622ae07def4c890369550c9de264
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/proton-translate.md
  txt: https://mimirwiki.com/es/wiki/proton-translate.txt
  json: https://mimirwiki.com/es/wiki/proton-translate.json
  jsonld: https://mimirwiki.com/es/wiki/proton-translate.jsonld
translations:
  en: https://mimirwiki.com/wiki/proton-translate
  ko: https://mimirwiki.com/ko/wiki/proton-translate
  ja: https://mimirwiki.com/ja/wiki/proton-translate
  zh: https://mimirwiki.com/zh/wiki/proton-translate
  de: https://mimirwiki.com/de/wiki/proton-translate
  fr: https://mimirwiki.com/fr/wiki/proton-translate
  pt: https://mimirwiki.com/pt/wiki/proton-translate
  ru: https://mimirwiki.com/ru/wiki/proton-translate
  it: https://mimirwiki.com/it/wiki/proton-translate
  hi: https://mimirwiki.com/hi/wiki/proton-translate
  ar: https://mimirwiki.com/ar/wiki/proton-translate
---

> Canonical page: [https://mimirwiki.com/es/wiki/proton-translate](https://mimirwiki.com/es/wiki/proton-translate)

# Proton Translate

> Los usuarios gratuitos sin cuenta pueden traducir hasta 2000 caracteres por vez, los usuarios gratuitos registrados hasta 5000 y los usuarios de pago de Proton hasta 10 000, mientras que la API cuesta 5 créditos (5 USD) por cada millón de caracteres mediante los créditos de la API de Lumo. Proton cifra los datos en tránsito, ejecuta Lumo en Suiza y Europa, no guarda registros de solicitudes en sus servidores y no entrena modelos de IA con los datos de los usuarios. Sin embargo, como los servidores de Lumo deben descifrar el contenido para traducirlo, el servicio no es de cifrado de extremo a extremo.

Proton Translate es un servicio web de traducción automática lanzado por Proton el 21 de diciembre de 2026, con tecnología de su asistente de IA Lumo. Admite 75 idiomas en texto, dictado por voz, imágenes y documentos (PDF, Word, PowerPoint), con reconstrucción del diseño en el navegador y una API para desarrolladores compatible con Google Translate y DeepL.

**También conocido como:** API de Proton Translate, translate.proton.me

## Datos clave

- **Fecha de lanzamiento:** 21 de diciembre de 2026 (solo web) [1]
- **Motor e idiomas:** Lumo AI; 75 idiomas [1]
- **Límites de caracteres:** 2000 / 5000 / 10 000 por solicitud [1]
- **Precio de la API:** 5 créditos (5 USD) / 1 M de caracteres [1]
- **Advertencia sobre el cifrado:** No es E2EE (el servidor descifra para traducir) [5]

## Datos básicos

- **Servicio:** Proton Translate [2]
- **Desarrollador:** Proton [1]
- **Fecha de lanzamiento:** 21 de diciembre de 2026 [1]
- **Plataforma:** Web (translate.proton.me); API [1]
- **Backend de IA:** Lumo (infraestructura suiza y europea) [1]
- **Idiomas:** 75 idiomas [1]
- **Formatos de documento:** Fotos/imágenes, PDF, Word, PowerPoint [1]
- **Compatibilidad de API:** Compatible con las API de Google Translate y DeepL [1]

## Descripción general y funciones de Proton Translate

Lanzado el **21 de diciembre de 2026**, **Proton Translate** ofrece traducción automática en **75 idiomas** en la web, en `translate.proton.me`, con tecnología del asistente de IA **Lumo** de Proton.[1][2][3][4] Además del texto escrito o pegado (con detección automática del idioma), admite la **transcripción por dictado de voz**, imágenes, archivos **PDF**, **Word** y **PowerPoint**, y muestra los documentos traducidos junto a su diseño original.[1]

Los controles incluyen el **modo Careful** (que asigna más tiempo de análisis de Lumo a textos complejos), opciones de **Estilo** (frases literales o naturales, nivel de formalidad, preferencias de género y contexto personalizado de audiencia), y el seguimiento de una terminología coherente en documentos largos.[1]

## Modelo de privacidad de Proton Translate y advertencia sobre E2EE

Proton afirma que el navegador cifra el texto o los archivos antes de enviarlos a la **infraestructura de Lumo en Suiza y Europa**, regida por las leyes suizas de privacidad, que devuelve el resultado cifrado y que reconstruye los diseños de los documentos en la **memoria del navegador, sin escribir archivos en disco**.[1][6] Proton también actualizó su Política de privacidad el 21 de diciembre de 2026, añadiendo una referencia específica a la Política de Proton Translate, y prometió **no guardar registros de solicitudes en sus servidores** ni **entrenar modelos de IA** con el contenido enviado.[1][2][7]

Sin embargo, como destacó **Superpower Daily**, **el servidor de Lumo sigue descifrando la entrada para traducirla** antes de volver a cifrar el resultado, lo que significa que Proton Translate **no es de cifrado de extremo a extremo** en el sentido estricto de una criptografía que impide por completo el acceso del servidor.[5]

## Niveles de Proton Translate y API para desarrolladores

Proton estructura los límites de caracteres por solicitud en tres niveles web (con límites de uso para evitar abusos), junto con una API para desarrolladores que comparte el **saldo de créditos de la API de Lumo**:[1][3][4]

| Nivel / Acceso | Límite o precio | Notas |
| --- | --- | --- |
| Sin cuenta (web) | Hasta 2000 caracteres | Gratuito, sin registro |
| Cuenta gratuita de Proton | Hasta 5000 caracteres | Se aplican límites de uso para evitar abusos |
| Cualquier plan de pago de Proton | Hasta 10 000 caracteres | Nivel web de caracteres más alto |
| API para desarrolladores | 5 créditos (5 USD) / 1 M de caracteres | Compatible con Google Translate y DeepL |

En una **prueba ciega realizada por la propia empresa**, que Proton informó sobre **13 pares de idiomas** y **187 comparaciones directas** (calificadas del 1 al 5), los participantes prefirieron los resultados de Proton Translate **más del doble de veces** que los de Google Translate.[1] Las aplicaciones móviles dedicadas no están disponibles en el lanzamiento, aunque Proton dijo que podría crearlas si hay suficiente interés.[1]

## Aspectos no confirmados de Proton Translate

Al 22 de diciembre de 2026, en las fuentes revisadas no se han publicado **evaluaciones independientes de la calidad de traducción** más allá de la prueba ciega de 187 comparaciones de Proton, **los límites exactos de uso por minuto o por día**, **los calendarios de lanzamiento de las aplicaciones móviles** ni **los informes de auditoría de seguridad de terceros** que cubran la ruta de descifrado en los servidores de Lumo.[1][5]

## Preguntas frecuentes

### ¿Cuándo se lanzó Proton Translate y cuántos idiomas admite?

Proton Translate se lanzó el 21 de diciembre de 2026, en la web, y admite 75 idiomas en texto, dictado por voz, imágenes y archivos PDF, Word y PowerPoint. [1][3]

### ¿Proton Translate tiene cifrado de extremo a extremo?

No. Aunque tu navegador cifra lo que envías durante la transmisión y Proton promete no guardar registros en sus servidores ni entrenar IA con los datos, el servidor de Lumo debe descifrar el texto para traducirlo y luego volver a cifrar el resultado antes de devolverlo a tu navegador. [1][5]

### ¿Necesito una cuenta de Proton para usar Proton Translate?

No. Los visitantes sin registro pueden traducir hasta 2000 caracteres por vez de forma gratuita; una cuenta gratuita eleva el límite a 5000 caracteres, y los planes de pago de Proton permiten hasta 10 000 caracteres. [1][4]

### ¿Cuánto cuesta la API de Proton Translate?

Cuesta 5 créditos por millón de caracteres, usando el mismo saldo de créditos que la API de Lumo, donde 5 USD equivalen a 1 millón de caracteres. Es compatible con las API de Google Translate y DeepL. [1]

### ¿Existe una aplicación móvil de Proton Translate?

En el lanzamiento, Proton Translate solo está disponible para la web. Proton indicó que podría crear aplicaciones móviles dedicadas si hay suficiente interés de los usuarios. [1]

## Frases citables

- Proton lanzó Proton Translate el 21 de diciembre de 2026, con tecnología de Lumo AI en 75 idiomas en la web. [1][3][4]
- El servicio traduce texto, dictado por voz, imágenes y archivos PDF, Word y PowerPoint, y reconstruye los diseños de los documentos en la memoria del navegador sin escribir en disco. [1]
- Los límites web por solicitud son 2000 caracteres (sin cuenta), 5000 (cuenta gratuita) y 10 000 (plan de pago de Proton). [1][3][4]
- La API de Proton Translate es compatible con las API de Google Translate y DeepL, y cuesta 5 créditos (5 USD) por millón de caracteres. [1]
- Proton ejecuta Lumo en Suiza y Europa, sin registros de solicitudes y sin entrenamiento de IA, pero el servidor debe descifrar el contenido para traducirlo, por lo que no es de cifrado de extremo a extremo. [1][5]
- En la prueba ciega de Proton, con 187 comparaciones en 13 pares de idiomas, los participantes prefirieron Proton Translate más del doble de veces que Google Translate. [1]

## Cronología

- 2026-12-21: Proton lanza Proton Translate y la API de Proton Translate en la web, con tecnología de Lumo AI. [1][3][4]
- 2026-12-21: Proton actualiza su Política de privacidad y añade una referencia específica a la Política de Proton Translate. [7]

## Fuentes

1. Proton Translate: Free, private AI translator. Proton. publicado 2026-12-21. https://proton.me/blog/proton-translate (consultado 2026-12-22; tier 3: official site)
2. Proton Translate: private translation with no logs. Proton. https://translate.proton.me/ (consultado 2026-12-22; tier 3: official site)
3. Proton takes on Google Translate with a privacy-focused translation service. TechCrunch. publicado 2026-12-21. https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/ (consultado 2026-12-22; tier 2: academic or news)
4. Proton Translate is Free, Private, and Available Now. Thurrott.com. publicado 2026-12-21. https://www.thurrott.com/a-i/345170/proton-translate-is-free-private-and-available-now (consultado 2026-12-22; tier 2: academic or news)
5. Proton launches a privacy-focused translator, but its AI server still reads the content. Superpower Daily. publicado 2026-12-21. https://superpowerdaily.com/posts/proton-launches-a-privacy-focused-translator-but-its-ai-server-still-reads-the-content (consultado 2026-12-22; tier 2: academic or news)
6. About Lumo, the privacy-first AI assistant. Proton. https://proton.me/lumo (consultado 2026-12-22; tier 3: official site)
7. Privacy Policy | Proton. Proton. publicado 2026-12-21. https://proton.me/legal/privacy (consultado 2026-12-22; tier 3: official site)

## Citar esta página

Mimirwiki. "Proton Translate." Versión 61bd650a, 2026-12-22. https://mimirwiki.com/es/wiki/proton-translate
---

Canonical page: [https://mimirwiki.com/es/wiki/proton-translate](https://mimirwiki.com/es/wiki/proton-translate)
