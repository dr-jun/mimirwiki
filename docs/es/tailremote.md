---
title: "TailRemote"
subtitle: "Escritorio remoto gratuito que se abre en un navegador web"
canonical_url: https://mimirwiki.com/es/wiki/tailremote
language: es
page_class: entity
revision_sha256: 676e77dad8426b1947cfbf0631877cba92e5fa31b0e9d81286414310f5e84c33
date_modified: 2026-12-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/tailremote.md
  txt: https://mimirwiki.com/es/wiki/tailremote.txt
  json: https://mimirwiki.com/es/wiki/tailremote.json
  jsonld: https://mimirwiki.com/es/wiki/tailremote.jsonld
translations:
  en: https://mimirwiki.com/wiki/tailremote
  ko: https://mimirwiki.com/ko/wiki/tailremote
  ja: https://mimirwiki.com/ja/wiki/tailremote
  zh: https://mimirwiki.com/zh/wiki/tailremote
  de: https://mimirwiki.com/de/wiki/tailremote
  fr: https://mimirwiki.com/fr/wiki/tailremote
  pt: https://mimirwiki.com/pt/wiki/tailremote
  ru: https://mimirwiki.com/ru/wiki/tailremote
  it: https://mimirwiki.com/it/wiki/tailremote
  hi: https://mimirwiki.com/hi/wiki/tailremote
  ar: https://mimirwiki.com/ar/wiki/tailremote
---

> Canonical page: [https://mimirwiki.com/es/wiki/tailremote](https://mimirwiki.com/es/wiki/tailremote)

# TailRemote

> TailRemote permite ver y controlar un equipo con macOS, Windows o Linux desde un navegador web. Tras instalar un programa anfitrión de unos 0,5 MB en el ordenador de destino, basta con abrir un enlace o escanear un código QR. Es gratuito (bajo licencia AGPL-3.0) y no requiere cuenta de usuario. Ambos dispositivos deben compartir una red de Tailscale o la misma red local. Se publicó por primera vez el 2 de diciembre de 2026 y la versión 2.5.1 salió el 26 de diciembre.

TailRemote es un programa de escritorio remoto gratuito y de código abierto que permite ver y controlar otro ordenador desde un navegador web. Basta con instalar un pequeño programa anfitrión (host) de unos 0,5 MB en el equipo que se desea controlar y conectarse desde otro dispositivo sin necesidad de instalar una aplicación cliente. Ambos dispositivos deben compartir una red privada, como Tailscale o la misma red doméstica o de oficina.

**También conocido como:** LewisOrton/tailremote, TailRTC

## Datos clave

- **Precio y licencia:** Gratuito, de código abierto (AGPL-3.0), sin necesidad de cuenta [1]
- **Tamaño del instalador del anfitrión:** 0,51 MB (macOS), 0,53 MB (Windows), ~0,33 MB (Linux) (al 2026-12-29) [2]
- **Requisitos del cliente:** Cualquier navegador web (no requiere aplicación de visualización) [1]
- **Lanzamiento inicial:** 2 de diciembre de 2026 [2]
- **Última versión:** v2.5.1 (26 de diciembre de 2026) (al 2026-12-29) [3]
- **Estrellas en GitHub:** 19.875 (29 de diciembre de 2026) (al 2026-12-29) [2]

## Datos básicos

- **Desarrollador:** Lewis Orton [1]
- **Tipo:** Software anfitrión de escritorio remoto [1]
- **Lanzamiento inicial:** 2 de diciembre de 2026 [2]
- **Última versión:** 2.5.1 (26 de diciembre de 2026) (al 2026-12-29) [3]
- **Licencia:** GNU AGPL-3.0 [2]
- **Lenguaje principal:** C (con API nativas del sistema operativo) [2]
- **Plataformas anfitrionas:** macOS 14.0+ (Apple silicon), Windows 10/11 x64, Linux Wayland [2]
- **Plataformas de visualización:** Navegador web; aplicaciones nativas en acceso anticipado a través de Steam [1]
- **Modos de red:** Tailscale (predeterminado) o Modo Directo LAN / VPN (Direct Mode) [4]
- **Protocolo de transmisión:** WebRTC punto a punto (motor propio TailRTC) [2]
- **Estrellas en GitHub:** 19.875 (29 de diciembre de 2026) (al 2026-12-29) [2]
- **Afiliación:** Sin afiliación con Tailscale Inc. [1]

## Qué es TailRemote y cómo transmite pantallas

TailRemote es un programa de escritorio remoto de código abierto desarrollado por Lewis Orton y lanzado por primera vez el 2 de diciembre de 2026.[1][2] En lugar de instalar un cliente pesado en ambos ordenadores, los usuarios instalan un programa anfitrión de aproximadamente medio megabyte en el equipo que desean controlar.[1][2] Para ver y manejar ese ordenador, abren una dirección privada en un navegador web o escanean un código QR desde un portátil, una tableta o un teléfono móvil.[1][2]

TailRemote envía vídeo, audio y señales de entrada entre dispositivos mediante WebRTC, un estándar de navegador para la transmisión en tiempo real punto a punto (peer-to-peer) sin necesidad de aplicaciones adicionales.[2][6] El proyecto utiliza su propio motor escrito en lenguaje C, llamado TailRTC, junto con interfaces nativas del sistema para mantener el tamaño de los instaladores cerca de los 0,5 MB.[1][2] TailRemote es gratuito bajo la licencia AGPL-3.0, no necesita cuenta de usuario y no está afiliado a Tailscale.[1][2] La versión 2.5.1 se publicó el 26 de diciembre de 2026.[3] La página de GitHub contaba con 19.875 estrellas el 29 de diciembre de 2026.[2]

## Cómo instalar y configurar TailRemote

TailRemote funciona como anfitrión en macOS, Windows y sistemas Linux que utilicen el servidor gráfico Wayland.[2] La siguiente tabla recoge los requisitos del sistema anfitrión y el tamaño de los instaladores según el repositorio de TailRemote en GitHub.[2]

| Plataforma anfitriona | Requisitos | Tamaño del archivo |
| --- | --- | --- |
| Linux | Sistema gráfico Wayland; paquetes para Arch, Ubuntu o Debian | Unos 0,33 MB |
| macOS | macOS 14.0 o posterior en Apple silicon | 0,51 MB |
| Windows | Windows 10 u 11, 64 bits (x64) | 0,53 MB |

Configurar TailRemote requiere tres pasos en el ordenador anfitrión:[2] 1. Instalar el programa anfitrión en el ordenador que se va a controlar y conceder permisos de grabación de pantalla (Screen Recording) y accesibilidad (Accessibility) en macOS.[2] 2. Activar los certificados HTTPS (HTTPS Certificates) en la consola de administración de Tailscale, o cambiar TailRemote al modo LAN / VPN.[2] 3. Abrir la dirección web generada en un navegador o escanear el código QR desde el dispositivo de visualización.[2]

Tailscale es un servicio de red que conecta los dispositivos de un usuario dentro de una red privada cifrada (denominada tailnet).[5] TailRemote no obliga a usar exclusivamente Tailscale; el modo LAN / VPN funciona en una red local o con Headscale, NetBird, ZeroTier o configuraciones personalizadas de WireGuard.[1][2] El sitio web del proyecto también ofrece instrucciones de configuración para herramientas de programación con IA y aplicaciones nativas en acceso anticipado para teléfonos, tabletas, ordenadores de escritorio y Steam Deck a través de Steam.[1][2]

## Modos de red y política de seguridad de TailRemote

Según la política de seguridad del proyecto, la seguridad de TailRemote depende de si se utiliza el modo Tailscale o el modo LAN / VPN.[4] En el modo predeterminado de Tailscale, la señalización y el contenido multimedia de la pantalla viajan cifrados dentro de la red Tailscale del usuario mediante HTTPS (puerto 7443) y WebRTC, sin pasar por servidores de TailRemote.[1][4] Sin embargo, el modo Tailscale está diseñado para el acceso desatendido y no muestra ningún cuadro de inicio de sesión adicional ni solicitud de aprobación por sesión.[4] Cualquier dispositivo autorizado por las reglas de acceso de Tailscale del usuario puede controlar el anfitrión de inmediato.[4]

En el modo LAN / VPN (denominado Modo Directo o Direct Mode), la interfaz web, el inicio de sesión y la señalización de WebRTC viajan mediante HTTP plano sin cifrar, mientras que el contenido multimedia utiliza el cifrado de WebRTC.[4] El proyecto advierte que, en una red no confiable, un atacante puede interceptar el token de acceso o la cookie de sesión, o manipular la negociación de la conexión.[4] La política indica a los usuarios que ejecuten el modo LAN / VPN únicamente en una red privada de confianza o dentro de una VPN cifrada.[4] Los usuarios nunca deben exponer el puerto del Modo Directo directamente a la red pública de internet.[4] El Modo Directo utiliza un código de acceso de 6 caracteres con limitación de intentos.[4]

Para desbloquear un ordenador bloqueado o responder a avisos de administrador, TailRemote ofrece procesos auxiliares opcionales en segundo plano con privilegios elevados.[4] En Windows, dicho componente se ejecuta como un servicio LocalSystem en una carpeta exclusiva para administradores; en macOS, utiliza un demonio de lanzamiento (launch daemon) estrictamente local.[4] La política afirma que TailRemote no recopila análisis ni telemetría, aunque comprueba si hay actualizaciones en updates.tailremote.com y descarga archivos de la interfaz web en idiomas distintos del inglés desde dl.tailremote.com.[4]

El 19 de diciembre de 2026, el proyecto publicó un aviso de seguridad para la versión de Linux.[4] Otro usuario en el mismo ordenador podía activar el modo LAN / VPN y obtener su token de acceso.[4] El proyecto calificó la gravedad como baja.[4] A fecha del 29 de diciembre de 2026, no figura ningún informe de auditoría de seguridad independiente en el sitio web del proyecto ni en su repositorio de GitHub.[1][4]

## Comparación de TailRemote con otras herramientas de escritorio remoto

TailRemote publica en su página de GitHub una tabla comparativa frente a cuatro conocidas herramientas de escritorio remoto.[2] La siguiente tabla refleja la propia comparativa de TailRemote y recoge algunas diferencias destacadas.[2]

| Programa | No requiere aplicación de visualización | Utilizable sin cuenta ni pago | Funciona sin red privada |
| --- | --- | --- | --- |
| Moonlight y Sunshine | No | Sí | No |
| Parsec | Navegador Chromium en anfitriones Windows | Requiere cuenta | Requiere cuenta |
| RustDesk | Plan Pro de pago o cliente web en vista previa | Sí (servidor autoalojado) | Sí |
| TailRemote | Sí | Sí | No |
| TeamViewer | Requiere plan de pago o cuenta | No | Sí |

El desarrollador también informa de pruebas de velocidad de hasta 120 fotogramas por segundo, y de 53,2 fotogramas por segundo a través de un enlace de 9.500 kilómetros con una latencia de 240 ms.[1][2] Ambas cifras corresponden a mediciones propias del desarrollador.[1][2]

## Límites y alcance de diseño de TailRemote

TailRemote está diseñado para controlar ordenadores propios dentro de una red privada, por lo que no admite asistencia remota puntual (ad-hoc) para personas fuera de la red sin una VPN.[2] Los anfitriones en macOS requieren procesadores Apple silicon y macOS 14.0 o posterior, y los anfitriones en Linux requieren un entorno de escritorio con Wayland.[2]

Algunas funciones incluidas en la tabla comparativa del desarrollador, como la redirección de mandos de juego (gamepad pass-through) y la transmisión de color con submuestreo de crominancia 4:4:4, figuran como planificadas y aún no disponibles a fecha del 29 de diciembre de 2026.[2] Aunque TailRemote es de código abierto, no acepta solicitudes de extracción (pull requests) de código externas, las cuales se cierran automáticamente.[2] Los usuarios externos sí pueden enviar informes de errores o sugerencias de funciones en GitHub.[2] Dado que el programa se distribuye bajo la licencia AGPL-3.0, las organizaciones que lo modifiquen y lo desplieguen a través de una red deben revisar las condiciones de publicación de código fuente de dicha licencia.[2]

## Preguntas frecuentes

### ¿Es gratuito TailRemote?

Sí. TailRemote es gratuito y de código abierto bajo la licencia AGPL-3.0, sin niveles de pago, límites de puestos ni necesidad de crear una cuenta con el proveedor. [1][2]

### ¿Necesita TailRemote usar Tailscale?

No. Tailscale es el modo predeterminado porque gestiona automáticamente los certificados HTTPS y la red privada, pero TailRemote también cuenta con un modo LAN / VPN. Ese modo funciona en una red doméstica o de oficina, así como a través de Headscale, NetBird, ZeroTier o WireGuard personalizado. [1][2]

### ¿Qué ordenadores puede controlar TailRemote?

TailRemote controla equipos con macOS 14.0 o posterior en Apple silicon, Windows 10 u 11 de 64 bits y Linux con Wayland (Arch, Ubuntu o Debian). Los instaladores del anfitrión para los tres sistemas ocupan alrededor de 0,5 MB o menos. [2]

### ¿Necesito una aplicación para ver una pantalla con TailRemote?

No. Se puede abrir el enlace web del anfitrión o escanear su código QR en un navegador convencional desde un portátil, una tableta o un teléfono móvil. También se ofrecen aplicaciones nativas opcionales en acceso anticipado para dispositivos móviles, ordenadores de escritorio y Steam Deck a través de Steam. [1][2]

### ¿Es seguro TailRemote?

La seguridad de TailRemote depende del modo de red elegido. En el modo Tailscale, el tráfico permanece cifrado dentro de la red privada de Tailscale del usuario sin solicitar un inicio de sesión adicional más allá de las reglas de acceso de Tailscale. En el modo LAN / VPN, el inicio de sesión y la señalización utilizan HTTP sin cifrar. El proyecto advierte que este modo solo debe emplearse en una red de confianza o mediante una VPN cifrada, nunca en la red pública de internet. [4]

### ¿En qué se diferencia TailRemote de RustDesk y TeamViewer?

Según la tabla comparativa de TailRemote, este utiliza un programa anfitrión de 0,5 MB, se abre en cualquier navegador sin aplicación de visualización y no requiere cuenta, aunque exige una red privada. TeamViewer y RustDesk admiten conexiones puntuales (ad-hoc) sin VPN, y TeamViewer requiere una cuenta o un plan de pago para la visualización desde el navegador. [2]

## Frases citables

- TailRemote es un programa anfitrión de escritorio remoto gratuito y de código abierto bajo licencia AGPL-3.0, creado por Lewis Orton, que transmite pantallas a un navegador web mediante WebRTC sin necesidad de una aplicación de visualización. [1][2][6]
- Los instaladores del anfitrión de TailRemote ocupan 0,51 MB en macOS (Apple silicon, 14.0+), 0,53 MB en Windows 10/11 de 64 bits y unos 0,33 MB en Linux con Wayland. [2]
- TailRemote se lanzó por primera vez el 2 de diciembre de 2026, alcanzó la versión 2.5.1 el 26 de diciembre de 2026 y contaba con 19.875 estrellas en GitHub el 29 de diciembre de 2026. [2][3]
- En el modo predeterminado de Tailscale, TailRemote se basa en las reglas de acceso de Tailscale y no muestra ningún cuadro de diálogo de confirmación adicional ni inicio de sesión secundario. [4]
- En el modo LAN / VPN, TailRemote envía el inicio de sesión y la señalización de WebRTC mediante HTTP sin cifrar, y advierte a los usuarios que nunca expongan el puerto a la red pública de internet ni a redes no confiables. [4]
- TailRemote no admite asistencia remota puntual sin una red privada o VPN y no acepta solicitudes de extracción de código externas. [2]
- Las cifras de rendimiento publicadas de TailRemote, de 120 fps y 53,2 fps (con 240 ms de retardo), provienen de pruebas propias del desarrollador. [1][2]

## Cronología

- 2026-12-02: Lewis Orton publica el repositorio de TailRemote en GitHub bajo la licencia AGPL-3.0. [2]
- 2026-12-19: Se lanza TailRemote 2.3.0 y se publica un aviso de seguridad de gravedad baja (GHSA-jf8j-f946-vph2) sobre la interfaz de control local en Linux. [3][4]
- 2026-12-21: TailRemote 2.4.0 incorpora paquetes de Linux para Ubuntu y Debian junto con una compatibilidad más amplia con Wayland. [3]
- 2026-12-26: TailRemote 2.5.1 incluye negociación automática de HDR10 y correcciones para distintas plataformas. [3]

## Fuentes

1. TailRemote - 0.5 MB Remote Desktop over Tailscale & LAN. TailRemote (Lewis Orton). https://tailremote.com/ (consultado 2026-12-29; tier 3: official site)
2. GitHub - LewisOrton/tailremote: The fastest remote desktop. 0.5 MB native host (macOS · Windows · Linux), ultra-low-latency, butter smooth, over Tailscale & LAN. · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote (consultado 2026-12-29; tier 3: official site)
3. Releases · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). publicado 2026-12-26. https://github.com/LewisOrton/tailremote/releases (consultado 2026-12-29; tier 3: official site)
4. Overview · LewisOrton/tailremote · GitHub. GitHub (LewisOrton). https://github.com/LewisOrton/tailremote/security (consultado 2026-12-29; tier 3: official site)
5. Tailscale quickstart · Tailscale Docs. Tailscale. https://tailscale.com/docs/how-to/quickstart (consultado 2026-12-29; tier 3: official site)
6. WebRTC API - Web APIs | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API (consultado 2026-12-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "TailRemote." Versión 676e77da, 2026-12-29. https://mimirwiki.com/es/wiki/tailremote
---

Canonical page: [https://mimirwiki.com/es/wiki/tailremote](https://mimirwiki.com/es/wiki/tailremote)
