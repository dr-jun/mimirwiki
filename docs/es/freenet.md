---
title: "Freenet (Freenet 1.0)"
subtitle: "Plataforma web descentralizada entre pares (peer-to-peer) escrita en Rust, lanzada como v1.0.0 el 25 de diciembre de 2026 y distinta del proyecto histórico Hyphanet basado en Java"
canonical_url: https://mimirwiki.com/es/wiki/freenet
language: es
page_class: entity
revision_sha256: 2be002348395911e0799880704c60e997099d89080e1af80733dc5ef20c57a72
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/es/wiki/freenet.md
  txt: https://mimirwiki.com/es/wiki/freenet.txt
  json: https://mimirwiki.com/es/wiki/freenet.json
  jsonld: https://mimirwiki.com/es/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ko: https://mimirwiki.com/ko/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/es/wiki/freenet](https://mimirwiki.com/es/wiki/freenet)

# Freenet (Freenet 1.0)

> Lanzado el 25 de diciembre de 2026 (freenet-core v1.0.0), Freenet 1.0 permite que nodos operados por usuarios compartan ancho de banda, almacenamiento y cómputo para alojar aplicaciones en vivo accesibles desde el navegador sin servidores centrales. Las aplicaciones listadas en el lanzamiento incluyen River (chat grupal), Atlas (directorio con más de 180 aplicaciones y publicaciones), Delta, freenet-git, Fora, Freebird y FreeHole. A diferencia de Hyphanet (el Freenet original), la arquitectura rediseñada en Rust no garantiza un anonimato fuerte a nivel de red. Pasarelas web como river.freenet.org y atlas.freenet.org advierten que las claves alojadas se guardan cifradas en el servidor de la pasarela, mientras que la privacidad total requiere un nodo local. Aún no se han confirmado auditorías de seguridad independientes ni pruebas de rendimiento a gran escala.

Freenet (v1.0.0, repositorio principal freenet/freenet-core) es una plataforma descentralizada entre pares (peer-to-peer) escrita en Rust y licenciada bajo AGPL, lanzada el 25 de diciembre de 2026 por Ian Clarke como una alternativa sin servidores a la World Wide Web para aplicaciones en tiempo real. Sustituye al antiguo nombre en clave Locutus y es independiente del almacén de datos anónimo original de 1999 basado en Java, el cual continúa de forma separada bajo el nombre de Hyphanet.

**También conocido como:** Freenet 1.0, freenet-core, Locutus

## Datos clave

- **Última versión:** v1.0.0 (25 de diciembre de 2026, fin de la fase alfa) [6]
- **Lenguaje y licencia:** Rust / AGPLv3 (las aplicaciones sobre Freenet no están obligadas a usar AGPL) [1]
- **Tracción en GitHub:** 3.229 estrellas, 205 bifurcaciones (forks), 44 observadores (al 26 de diciembre de 2026) (al 2026-12-26) [5]
- **Aplicaciones destacadas:** River, Atlas (>180 listadas), Delta, freenet-git [3]
- **Separación del proyecto histórico:** El Freenet original de 1999 en Java pasó a llamarse Hyphanet en 2023 [10]
- **Plataformas:** Windows, macOS, Linux, Docker, Nix (sin aplicación móvil aún) [6]

## Datos básicos

- **Fundador:** Ian Clarke (Freenet Project Inc., organización sin ánimo de lucro 501(c)(3)) [3]
- **Repositorio principal:** github.com/freenet/freenet-core [5]
- **Antiguo nombre en clave:** Locutus (hasta 2023) [1]
- **Licencia principal:** GNU Affero General Public License (AGPLv3) [1]
- **Lanzamiento de v1.0.0:** 25 de diciembre de 2026 (15:58 UTC) [6]
- **Contraparte histórica:** Hyphanet (Freenet original basado en Java) [10]
- **Clientes compatibles:** Navegador web o aplicaciones nativas mediante la API de Freenet [3]
- **Soporte móvil:** Ninguno aún (a partir de la v1.0.0) [6]

## Lanzamiento de Freenet 1.0 y diseño entre pares sin servidores

El **25 de diciembre de 2026**, el fundador Ian Clarke anunció el lanzamiento de **Freenet 1.0** (`freenet/freenet-core` `v1.0.0`, poniendo fin a la etapa alfa tras un año de pruebas en red activa).[3][6] Reconstruido en **Rust** bajo la licencia **AGPLv3** (`freenet-core` contaba con **3.229 estrellas**, **205 bifurcaciones** y **44 observadores** el 26 de diciembre de 2026, junto con `freenet/web` con 369 estrellas), Freenet funciona como una capa descentralizada de cómputo y aplicaciones en lugar de un almacén de archivos estáticos.[1][2][5][7]

Cada usuario que ejecuta un nodo aporta una pequeña fracción de ancho de banda, almacenamiento y potencia de procesamiento para que las aplicaciones permanezcan distribuidas entre pares, sin que ningún servidor u operador central sea su propietario.[3] Los usuarios acceden a las aplicaciones mediante navegadores web estándar o clientes nativos que invocan la API de Freenet, y la versión `1.0` se compromete a mantener la **retrocompatibilidad** con las interfaces de contratos y delegados ya desplegadas.[3] El lanzamiento `v1.0.0` incluye instaladores de escritorio para **Windows (`freenet.exe`), macOS (`Freenet.dmg`) y Linux**, además de guías para Docker y Nix, señalando que **aún no existe una aplicación móvil**.[6]

## Aplicaciones (River, Atlas, Delta, freenet-git) y límite de confianza de las pasarelas

El sitio web oficial de Freenet y el anuncio de lanzamiento destacan aplicaciones entre pares en vivo que ya se ejecutan en la red:[3][4]

- **River**: Chat grupal descentralizado diseñado para ofrecer una experiencia similar a Signal o WhatsApp sin un operador central.[3][4]
- **Atlas**: Directorio de descubrimiento dentro de la red que enumera **más de 180** aplicaciones, blogs y publicaciones.[3]
- **Delta y freenet-git**: Destacados junto con aplicaciones de la comunidad que incluyen foros y tablones de imágenes (`Fora`), juegos (`FreeChess`, `VoxRedux`), lienzo colaborativo (`FreePlace`), transferencia cifrada de archivos (`FreeHole`), microblogueo (`Freebird`) y búsqueda (`clover-search`).[3][4]

Las pasarelas web alojadas permiten a los visitantes previsualizar las aplicaciones antes de instalar un nodo, pero tanto **`atlas.freenet.org`** como **`river.freenet.org`** muestran advertencias explícitas de que los datos y las claves de acceso a las cuentas se guardan cifrados en ese servidor (**"Stored encrypted on this server. Install Freenet for full privacy."**), y Atlas señala que quien controla la pasarela puede leer la clave de acceso almacenada en el servidor.[6][8][9]

## Distinción respecto al Freenet histórico (Hyphanet)

Tanto la cobertura tecnológica independiente (OpenNET) como el propio sitio web del equipo histórico subrayan que **Freenet 1.0** y **Hyphanet** son sistemas distintos e independientes que comparten un linaje histórico.[1][10]

| Dimensión | Hyphanet (Freenet original, 1999) | Freenet 1.0 (antiguo nombre en clave Locutus) |
| --- | --- | --- |
| Lenguaje | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| Enfoque principal | Almacén de datos anónimo resistente a la censura y sitios estáticos (Opennet / amigo a amigo) [1][10] | Aplicaciones web descentralizadas en tiempo real y cómputo en vivo [1][3] |
| Transición de nombre | Renombrado a Hyphanet en 2023 [10] | Adoptó el nombre Freenet en sustitución de Locutus en 2023 [1][10] |
| Modelo de anonimato | Fuertes protecciones de privacidad y anonimato [10] | **No** garantiza un anonimato fuerte a nivel de red [1] |

## Estado experimental, auditorías de seguridad y pruebas de rendimiento no confirmadas

Tanto la publicación del blog del 25 de diciembre como las notas de lanzamiento de la `v1.0.0` advierten explícitamente que la versión `1.0` marca el fin de la fase alfa y no un software terminado: Freenet **"todavía tiene errores"** (*"still has bugs"*), sigue siendo **"experimental"** en muchos aspectos y requiere un uso real más amplio para sacar a la luz problemas de enrutamiento y sincronización.[3][6] Al 26 de diciembre de 2026, la realización de una **auditoría de seguridad independiente por terceros** y de **pruebas comparativas de rendimiento o latencia de red a gran escala** sigue sin confirmarse.[3][6]

## Preguntas frecuentes

### ¿En qué se diferencia Freenet 1.0 del antiguo Freenet (ahora Hyphanet)?

Son bases de código y arquitecturas independientes. El almacén de datos anónimo original de 1999 basado en Java pasó a llamarse Hyphanet en 2023, mientras que Freenet 1.0 (anteriormente conocido con el nombre en clave Locutus) es una reescritura en Rust creada para aplicaciones web descentralizadas en tiempo real que no garantiza un anonimato fuerte a nivel de red. [1][10]

### ¿Cómo funcionan aplicaciones como River sin servidores centrales?

Cada usuario que ejecuta un nodo de Freenet aporta ancho de banda, almacenamiento y potencia de procesamiento para que las aplicaciones residan en los pares participantes en lugar de en servidores en la nube de una empresa. La versión 1.0 se compromete a mantener la retrocompatibilidad con las interfaces de contratos y delegados ya desplegadas. [3]

### ¿Cuál es la diferencia de privacidad entre las pasarelas web y la instalación de un nodo local de Freenet?

Las pasarelas alojadas como river.freenet.org y atlas.freenet.org almacenan la clave de acceso cifrada en el servidor de la pasarela, por lo que el operador de dicha pasarela controla ese límite de seguridad. Para obtener una privacidad completa entre pares es necesario instalar Freenet localmente. [6][8][9]

### ¿Qué son River, Atlas, Delta y freenet-git?

Son aplicaciones y componentes destacados del ecosistema Freenet: River es un chat grupal descentralizado, Atlas es un directorio dentro de la red que enumera más de 180 aplicaciones y publicaciones, y Delta y freenet-git figuran junto a aplicaciones comunitarias como Fora, Freebird y FreeHole. [3][4]

### ¿Está Freenet 1.0 consolidado para producción y disponible en dispositivos móviles?

No. El lanzamiento v1.0.0 finaliza la etapa alfa para Windows, macOS, Linux, Docker y Nix, pero aún no existe una aplicación móvil; Ian Clarke describe la plataforma como todavía experimental y con errores, y tanto las auditorías de seguridad independientes como las pruebas de rendimiento a gran escala siguen sin confirmarse. [3][6]

## Frases citables

- Freenet 1.0 (freenet/freenet-core v1.0.0) se lanzó el 25 de diciembre de 2026 como una plataforma descentralizada entre pares escrita en Rust y con licencia AGPLv3 para aplicaciones en tiempo real sin servidores. [1][2][3][6]
- Freenet 1.0 (anteriormente con nombre en clave Locutus) es independiente del Freenet original de 1999 basado en Java, que continúa como Hyphanet; Freenet 1.0 no garantiza anonimato a nivel de red. [1][10]
- Las aplicaciones del ecosistema listadas en el lanzamiento incluyen River (chat grupal), Atlas (directorio con más de 180 aplicaciones y publicaciones), Delta y freenet-git, accesibles mediante navegador o clientes nativos de la API. [3][4]
- Las pasarelas alojadas river.freenet.org y atlas.freenet.org advierten que las claves de cuenta se almacenan cifradas en el servidor de la pasarela e indican a los usuarios que instalen Freenet localmente para obtener privacidad total. [6][8][9]
- Al 26 de diciembre de 2026, Freenet 1.0 no ofrece aplicación móvil, sigue siendo descrito por su fundador como experimental y con errores, y carece de auditorías de seguridad independientes o pruebas de rendimiento a gran escala confirmadas. [3][6]

## Cronología

- 1999: El proyecto Freenet original se lanza como un almacén de datos anónimo y descentralizado. [1][10]
- 2023: El equipo del Freenet original en Java cambia el nombre de su red a Hyphanet, mientras que la nueva reescritura en Rust (nombre en clave Locutus) adopta el nombre Freenet. [1][10]
- 2026-12-25: Ian Clarke lanza Freenet 1.0 (freenet/freenet-core v1.0.0), poniendo fin a la fase alfa y comprometiéndose con la retrocompatibilidad de los contratos. [3][6]
- 2026-12-26: OpenNET y XERJ cubren el lanzamiento de Freenet 1.0; freenet-core alcanza las 3.229 estrellas en GitHub. [1][2][5]

## Fuentes

1. Freenet 1.0 release news. OpenNET. publicado 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (consultado 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. publicado 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (consultado 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. publicado 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (consultado 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (consultado 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (consultado 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. publicado 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (consultado 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (consultado 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (consultado 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (consultado 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (consultado 2026-12-26; tier 3: official site)

## Citar esta página

Mimirwiki. "Freenet (Freenet 1.0)." Versión 2be00234, 2026-12-26. https://mimirwiki.com/es/wiki/freenet
---

Canonical page: [https://mimirwiki.com/es/wiki/freenet](https://mimirwiki.com/es/wiki/freenet)
