---
title: "GitReels"
subtitle: "Servicio web que convierte repositorios de GitHub en videos cortos animados (reels) de 20 segundos"
canonical_url: https://mimirwiki.com/es/wiki/gitreels
language: es
page_class: entity
revision_sha256: 1127970b5cf3c2a248cc63504aef881674833471b622f5cad4aa6b774e6f60ed
date_modified: 2026-12-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gitreels.md
  txt: https://mimirwiki.com/es/wiki/gitreels.txt
  json: https://mimirwiki.com/es/wiki/gitreels.json
  jsonld: https://mimirwiki.com/es/wiki/gitreels.jsonld
translations:
  en: https://mimirwiki.com/wiki/gitreels
  ko: https://mimirwiki.com/ko/wiki/gitreels
  ja: https://mimirwiki.com/ja/wiki/gitreels
  zh: https://mimirwiki.com/zh/wiki/gitreels
  de: https://mimirwiki.com/de/wiki/gitreels
  fr: https://mimirwiki.com/fr/wiki/gitreels
  pt: https://mimirwiki.com/pt/wiki/gitreels
  ru: https://mimirwiki.com/ru/wiki/gitreels
  it: https://mimirwiki.com/it/wiki/gitreels
  hi: https://mimirwiki.com/hi/wiki/gitreels
  ar: https://mimirwiki.com/ar/wiki/gitreels
---

> Canonical page: [https://mimirwiki.com/es/wiki/gitreels](https://mimirwiki.com/es/wiki/gitreels)

# GitReels

> GitReels (gitreels.com) convierte un proyecto de GitHub en un video animado de presentación de 20 segundos. Claude lee el archivo README del proyecto para generarlo. Para usarlo, se reemplaza "hub" por "reels" en la dirección del proyecto: github.com/owner/repo pasa a ser gitreels.com/owner/repo. Si el proyecto aún no cuenta con un reel, se debe iniciar sesión con GitHub para crearlo. Los reels se descargan en formato WebP o MP4, y cualquier persona puede proponer añadir un reel a un README mediante una solicitud de incorporación de cambios (pull request). La página de inicio mostraba 546 reels recientes el 28 de diciembre de 2026.

GitReels (gitreels.com) es un servicio web que crea un video animado de 20 segundos, denominado reel, para presentar un proyecto de software de GitHub. [Claude](/wiki/claude) lee el archivo README del proyecto y muestra qué hace el proyecto y por qué resulta útil. El reel puede colocarse en la parte superior del archivo README o descargarse como imagen WebP o video MP4.

**También conocido como:** gitreels.com, GitReels README Reel Generator

## Datos clave

- **Sitio web y regla de URL:** gitreels.com/owner/repo (reemplazar hub por reels) [1]
- **Duración y formatos del reel:** Reel de 20 segundos; descargas en WebP y MP4 [2]
- **Catálogo público (2026-12-28):** 546 reels recientes en la página de inicio (al 2026-12-28) [1]
- **Tarifa de anuncio de texto:** 29 USD por semana antes de impuestos (pagado mediante Polar) (al 2026-12-28) [6]
- **Visitantes declarados:** 3661 desde el 2026-12-10 (cifra declarada por el propio sitio) (al 2026-12-28) [6]

## Datos básicos

- **Nombre:** GitReels [1]
- **Tipo:** Servicio web [1]
- **Sitio web:** https://gitreels.com/ [1]
- **Patrón de URL:** gitreels.com/owner/repo [1]
- **Lector de IA:** Claude (lee el README del repositorio) [1]
- **Formatos de salida:** Reel de 20 segundos, WebP, MP4, insignias para README [2]
- **Idiomas de la interfaz:** Inglés, coreano, chino [1]
- **Inicio de sesión:** Cuenta de GitHub [3]
- **Anuncio de texto patrocinado:** 29 USD por semana antes de impuestos (hasta 6 anuncios rotativos) (al 2026-12-28) [6]
- **Herramienta relacionada:** dr-jun/awesome-showreels (licencia MIT) [4]

## Qué es GitReels

GitReels (`gitreels.com`) es un servicio web que genera videos animados de presentación de 20 segundos, llamados reels, para repositorios de GitHub.[1] [Claude](https://mimirwiki.com/es/wiki/claude) lee el archivo README de cada repositorio y produce un breve resumen con gráficos en movimiento (motion graphics) que muestra qué hace el proyecto y por qué es relevante.[1]

El sitio ofrece su interfaz en inglés (`EN`), coreano (`한`) y chino (`中`).[1] Según su archivo `robots.txt`, GitReels mantiene las páginas de los repositorios abiertas a los rastreadores automatizados y bloquea únicamente las rutas `/api/`.[7]

## Cómo crear y descargar un reel en GitReels

GitReels utiliza un flujo de trabajo de sustitución en la URL para crear o abrir la página del reel de un repositorio.[1][3]

1. Abrir la dirección de un repositorio de GitHub, como `github.com/owner/repo`, y cambiar `hub` por `reels` para obtener `gitreels.com/owner/repo`.[1] 2. Si el repositorio todavía no tiene un reel, iniciar sesión con una cuenta de GitHub para solicitar su generación.[3] Los propietarios del repositorio que inicien sesión también pueden subir un reel elaborado por ellos mismos.[2][3] 3. Una vez generado, la página del reel conserva múltiples versiones del reel de un repositorio (por ejemplo, de la `v1` a la `v4` en `dr-jun/awesome-showreels`).[2] 4. Descargar el reel finalizado en formato `WebP` (imagen animada) o `MP4` (video).[2]

## Cómo añadir GitReels a un README y enviar solicitudes de incorporación de cambios

GitReels proporciona fragmentos de código copiables en `GitHub HTML` y `Markdown` diseñados para colocarse en la parte superior del archivo `README.md` de un repositorio, junto con insignias como "Made with GitReels" y "Reel of the Week".[2]

Incluso si un visitante no es el propietario del repositorio, GitReels ofrece un botón de un solo clic para sugerir la adición del reel mediante una solicitud de incorporación de cambios (pull request, una propuesta de edición en GitHub).[2] Esa propuesta llega al propietario del repositorio, quien puede fusionarla o cerrarla.[2]

## Catálogo público, clasificaciones y biblioteca personal de GitReels

Al 28 de diciembre de 2026, la página de inicio de GitReels mostraba 546 reels recientes, que se podían ordenar por Aleatorio (Random), Más recientes (Newest), Más estrellas (Most stars), Más vistos (Most watched) y Nombre (Name).[1]

GitReels realiza un seguimiento de los repositorios que incluyen un reel dentro de su archivo README y los clasifica según sus visualizaciones semanales y totales.[3][5] Todos los viernes, los 10 repositorios mejor clasificados reciben la insignia "Reel of the Week".[3][5] Los visitantes también pueden organizar los reels guardados o marcados con "me gusta" en carpetas dentro de la página `Library`; sin iniciar sesión, esa biblioteca permanece almacenada únicamente en el navegador actual, mientras que al iniciar sesión con GitHub se sincroniza entre dispositivos.[5]

## Publicidad en GitReels y herramienta awesome-showreels

GitReels vende anuncios de texto rotativos por 29 USD a la semana antes de impuestos, procesados a través de Polar, distribuidos en hasta seis espacios de patrocinio ubicados junto a las páginas en pantallas anchas y debajo del README en las páginas de los reels.[6] El 28 de diciembre de 2026, la página de publicidad registraba 3661 visitantes desde el 10 de diciembre de 2026 (una cifra declarada por el propio sitio).[6]

El enlace "How reels are made" del sitio dirige al repositorio de GitHub `dr-jun/awesome-showreels`.[1][4] Publicado bajo la licencia MIT, `awesome-showreels` es una habilidad de agente (agent skill) para Claude Code, Codex CLI y Gemini CLI que convierte un repositorio, artículo académico o idea en un video de demostración (showreel) en formato MP4.[4]

## Preguntas frecuentes

### ¿Qué es GitReels?

GitReels (gitreels.com) es un servicio web que crea videos animados de presentación de 20 segundos (reels) para repositorios de GitHub haciendo que Claude lea el archivo README de cada repositorio. Ofrece interfaces en inglés, coreano y chino. [1]

### ¿Cómo creo un reel para mi repositorio de GitHub?

Reemplaza "hub" por "reels" en la URL del repositorio para que github.com/owner/repo pase a ser gitreels.com/owner/repo. Si aún no existe ningún reel, inicia sesión con GitHub para generar uno, o sube un reel creado por ti mismo si eres el propietario del repositorio. [1][2][3]

### ¿Es necesario iniciar sesión?

Explorar los reels existentes no requiere iniciar sesión, y los reels guardados o marcados con "me gusta" pueden conservarse localmente en el navegador. Se requiere iniciar sesión con GitHub para generar un reel en un repositorio que carezca de él, subir un reel propio, enviar sugerencias mediante solicitudes de incorporación de cambios (pull requests) o sincronizar la biblioteca entre dispositivos. [2][3][5]

### ¿Puedo descargar el reel como video?

Sí. Las páginas de los reels ofrecen descargas tanto en formato WebP (imagen animada) como MP4 (video), y conservan múltiples versiones del reel de un repositorio (como de la v1 a la v4). [2]

### ¿Cómo añado un reel a un README del que no soy propietario?

En la página del reel, copia el fragmento de código en GitHub HTML o Markdown, o utiliza el botón de sugerencia de un solo clic para enviar una solicitud de incorporación de cambios (pull request, un cambio propuesto en GitHub) al propietario del repositorio. El propietario puede aceptarla y fusionarla, o bien cerrarla. [2]

### ¿Qué es Reel of the Week?

GitReels clasifica según sus visualizaciones semanales a los repositorios que incrustan un reel en su archivo README. Cada viernes, los 10 primeros repositorios reciben la insignia "Reel of the Week". [2][3][5]

## Frases citables

- GitReels (gitreels.com) crea reels animados de presentación de 20 segundos para repositorios de GitHub haciendo que Claude lea el archivo README. [1]
- Cambiar "hub" por "reels" en una dirección de GitHub (de github.com/owner/repo a gitreels.com/owner/repo) abre la página del reel del repositorio, y se requiere iniciar sesión con GitHub para generar un nuevo reel cuando no existe ninguno. [1][3]
- GitReels ofrece descargas en WebP y MP4 y conserva múltiples versiones de reels por repositorio, como de la v1 a la v4 en dr-jun/awesome-showreels. [2]
- GitReels proporciona fragmentos copiables en GitHub HTML y Markdown para el README, así como un flujo de sugerencia de solicitud de incorporación de cambios (pull request) de un solo clic para colaboradores que no son propietarios del repositorio. [2]
- Al 28 de diciembre de 2026, la página de inicio de GitReels mostraba 546 reels recientes, ordenables por Aleatorio (Random), Más recientes (Newest), Más estrellas (Most stars), Más vistos (Most watched) y Nombre (Name). [1]
- GitReels clasifica por visualizaciones semanales a los repositorios que incrustan reels en su README y otorga la insignia Reel of the Week a los 10 primeros cada viernes. [3][5]
- GitReels vende anuncios de texto rotativos por 29 USD por semana antes de impuestos a través de Polar y declaró 3661 visitantes desde el 10 de diciembre de 2026 en su página de publicidad. [6]
- GitReels enlaza "How reels are made" con el repositorio bajo licencia MIT dr-jun/awesome-showreels, una habilidad (skill) para Claude Code, Codex CLI y Gemini CLI que crea videos de demostración (showreels) en MP4. [1][4]

## Fuentes

1. GitReels: any GitHub repo, a 20-second reel. GitReels. https://gitreels.com/ (consultado 2026-12-28; tier 3: official site)
2. dr-jun/awesome-showreels · GitReels. GitReels. https://gitreels.com/dr-jun/awesome-showreels (consultado 2026-12-28; tier 3: official site)
3. expo/expo · GitReels. GitReels. https://gitreels.com/expo/expo (consultado 2026-12-28; tier 3: official site)
4. GitHub - dr-jun/awesome-showreels: Agent skill for Claude Code, Codex & Gemini CLI that turns any repo, paper, or idea into a styled MP4 showreel.. GitHub. https://github.com/dr-jun/awesome-showreels (consultado 2026-12-28; tier 3: official site)
5. Your library · GitReels. GitReels. https://gitreels.com/library (consultado 2026-12-28; tier 3: official site)
6. Advertise on GitReels · GitReels. GitReels. https://gitreels.com/advertise (consultado 2026-12-28; tier 3: official site)
7. GitReels robots.txt. GitReels. https://gitreels.com/robots.txt (consultado 2026-12-28; tier 3: official site)

## Citar esta página

Mimirwiki. "GitReels." Versión 1127970b, 2026-12-28. https://mimirwiki.com/es/wiki/gitreels
---

Canonical page: [https://mimirwiki.com/es/wiki/gitreels](https://mimirwiki.com/es/wiki/gitreels)
