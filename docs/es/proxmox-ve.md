---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "Plataforma empresarial de virtualización de servidores de código abierto que combina KVM, LXC, clústeres y almacenamiento definido por software"
canonical_url: https://mimirwiki.com/es/wiki/proxmox-ve
language: es
page_class: entity
revision_sha256: ebc406bf3946f53c90db2a89d4cfd33ea4970064feae960151da8e34d4e8e5b1
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/es/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/es/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/es/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/es/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/es/wiki/proxmox-ve](https://mimirwiki.com/es/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> Proxmox VE es una plataforma de virtualización de código abierto bajo licencia AGPLv3 que combina máquinas virtuales KVM, contenedores LXC, clústeres multimaestro y recuperación ante desastres integrada. Su versión más reciente, Proxmox VE 9.3 (25 de noviembre de 2026), se ejecuta sobre Debian Trixie (13.8) con Kernel 7.0 (7.3 opcional), QEMU 11.1, LXC 7.0, ZFS 2.4 y Ceph Tentacle/Umbrella; sus suscripciones empresariales opcionales cuestan 120 €, 370 €, 550 € o 1100 € por zócalo de CPU al año. El 22 de diciembre de 2026, Proxmox publicó el aviso PSA-2026-00144-1 corrigiendo cinco vulnerabilidades de consola, incluida CVE-2026-157312 (CVSS 3.1: 9.9, CVSS 4.0: 9.4), en spiceterm (<3.4.3) y vncterm (<1.9.3); las consolas xterm.js no fueron afectadas y no había explotación activa confirmada al 25 de diciembre de 2026.

Proxmox Virtual Environment (Proxmox VE) es una plataforma de gestión de virtualización de servidores de código abierto desarrollada por Proxmox Server Solutions GmbH. Publicada bajo la licencia GNU Affero General Public License v3 (AGPLv3), integra el hipervisor KVM, contenedores de Linux (Linux Containers, LXC), almacenamiento definido por software, redes y clústeres de alta disponibilidad en un único entorno de administración basado en web y línea de comandos (CLI).

**También conocido como:** Proxmox VE, PVE, Proxmox Virtual Environment

## Datos clave

- **Desarrollador:** Proxmox Server Solutions GmbH [2]
- **Licencia:** GNU Affero General Public License v3 (AGPLv3) [2]
- **Última versión:** Proxmox VE 9.3 (25 de noviembre de 2026) (al 2026-11-25) [3]
- **Precios de suscripción:** 120 € / 370 € / 550 € / 1100 € por zócalo de CPU/año [4]
- **Aviso de seguridad PSA-2026-00144-1:** Corregido en spiceterm >= 3.4.3, vncterm >= 1.9.3 (al 2026-12-22) [5]

## Datos básicos

- **Producto:** Proxmox Virtual Environment (Proxmox VE) [1]
- **Desarrollador:** Proxmox Server Solutions GmbH [2]
- **Licencia:** GNU AGPLv3 [2]
- **Virtualización principal:** KVM (máquinas virtuales completas) y LXC (contenedores) [1]
- **Última versión:** 9.3 (publicada el 25 de nov. de 2026) (al 2026-11-25) [3]
- **Sistema operativo base (9.3):** Debian Trixie (13.8), Kernel 7.0 (7.3 opcional) [3]
- **Componentes clave (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **Niveles de suscripción anual:** 120 € / 370 € / 550 € / 1100 € por zócalo [4]

## Descripción general y arquitectura

**Proxmox Virtual Environment (Proxmox VE)** es una plataforma de código abierto basada en Debian para la gestión de virtualización de servidores, desarrollada y mantenida por **Proxmox Server Solutions GmbH**.[1][2] Publicada bajo la **GNU Affero General Public License, versión 3 (AGPLv3)**, combina la **virtualización completa KVM** (para máquinas virtuales Linux y Windows) con los ligeros **contenedores de Linux (Linux Containers, LXC)** en una única plataforma definida por software.[1][2]

Los administradores gestionan nodos de cómputo, almacenamiento definido por software, redes definidas por software, copias de seguridad y clústeres multimaestro de alta disponibilidad (HA) a través de una interfaz web integrada o mediante herramientas de línea de comandos.[1][2][4] Proxmox VE puede instalarse directamente sobre el hardware físico (bare metal) a partir de imágenes ISO o sobre una instalación existente de Debian.[2]

## Lanzamiento y novedades destacadas de Proxmox VE 9.3

**Proxmox VE 9.3** se lanzó el **25 de noviembre de 2026**, construido sobre **Debian Trixie (13.8)** con el **núcleo Linux 7.0** como opción estable predeterminada (y el Kernel **7.3** disponible como opción).[3] Los componentes integrados incluyen **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5** y **Ceph Umbrella 21.2.0**.[3]

Entre las principales novedades destacadas en las notas de la hoja de ruta de Proxmox VE 9.3 se encuentran:[3]

- **Configuración guiada de LVM compartido y multirruta (multipath):** Una nueva vista SAN en `Datacenter -> SAN` muestra el estado de las rutas y el uso de los LUN en todos los nodos del clúster, además de ofrecer una configuración guiada para volúmenes LVM compartidos sobre iSCSI, Fibre Channel y NVMe over Fabrics.[3]
- **Registros operativos estructurados:** Vistas del diario (journal) codificadas por colores en el panel de registro del sistema (System Log), un nuevo panel de registro de acceso a la API (API Access Log) en `Node -> System` y un panel de historial de APT (APT History) en `Node -> Updates` que muestra las transacciones de paquetes y los registros de cambios.[3]
- **Actualizaciones de redes definidas por software (SDN):** Mejoras en las zonas y mallas (fabrics) SDN, incluidas mejoras en la malla WireGuard.[3]

## Suscripciones y niveles de soporte

Si bien el código fuente de Proxmox VE es libre bajo la licencia AGPLv3, Proxmox ofrece suscripciones anuales por zócalo de CPU que brindan acceso al repositorio empresarial (Enterprise Repository), integración con Proxmox Datacenter Manager y soporte técnico por niveles (precios netos, IVA excluido):[2][4]

| Nivel de suscripción | Precio anual (por zócalo de CPU) | Condiciones principales de soporte |
| --- | --- | --- |
| **Community** | **120 €** | Soporte en el foro de la comunidad; Enterprise Repository [4] |
| **Basic** | **370 €** | 3 tickets de soporte/año; tiempo de respuesta de 1 día hábil [4] |
| **Standard** | **550 €** | 10 tickets de soporte/año; respuesta en 4 horas; soporte 24/7 previsto para finales de 2026; soporte remoto por SSH y actualizaciones sin conexión [4] |
| **Premium** | **1100 €** | Tickets ilimitados; respuesta en 2 horas; soporte 24/7 (disponible desde el 19 de octubre de 2026); soporte remoto por SSH y actualizaciones sin conexión [4] |

## Aviso de seguridad en consolas: PSA-2026-00144-1 y CVE-2026-157312

El **22 de diciembre de 2026**, Proxmox publicó el aviso de seguridad oficial **`PSA-2026-00144-1`**, que aborda múltiples vulnerabilidades en **`spiceterm`** y **`vncterm`**, los programas del lado del anfitrión (host) encargados de proporcionar consolas virtuales mediante SPICE y VNC.[5] Proxmox indicó que estos fallos permitían a un **atacante autenticado con acceso a dichas consolas** ejecutar **código arbitrario como root en el anfitrión**.[5] De manera crucial, **las consolas basadas en `xterm.js` no se vieron afectadas**.[5] Los problemas fueron descubiertos y reportados de forma privada por **John JEAN (Wargan)**, y Proxmox agrupó cinco identificadores bajo el mismo aviso: **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`** y **`CVE-2026-157866`**.[5]

| Elemento | Detalle |
| --- | --- |
| **Aviso principal** | `PSA-2026-00144-1` (publicado el 22 de diciembre de 2026) [5] |
| **Identificador más grave registrado** | **`CVE-2026-157312`** (desbordamiento de memoria dinámica/enteros en `spiceterm` anterior a 3.4.3; CNA: VulnCheck) [7][8] |
| **Calificaciones de gravedad** | **CVSS v3.1: 9.9 (Crítica)**; **CVSS v4.0: 9.4 (Crítica)** (asignadas por VulnCheck; estado en NVD: `Awaiting Enrichment`) [7] |
| **Consolas afectadas / seguras** | Afectadas: Proxmox VE <= 9.3, consolas SPICE (`spiceterm <= 3.4.2`) y VNC (`vncterm <= 1.9.2`). **No afectadas:** consolas basadas en `xterm.js` [5][9] |
| **Versiones de paquetes corregidas** | **`spiceterm >= 3.4.3`** y **`vncterm >= 1.9.3`** [5][6] |
| **Estado de explotación** | **Sin informes confirmados** al **25 de diciembre de 2026**; no figura en el catálogo de vulnerabilidades explotadas conocidas (Known Exploited Vulnerabilities, KEV) de CISA [10] |

Según el repositorio git oficial de `spiceterm`, la versión `3.4.3` se incorporó el 22 de diciembre de 2026 con correcciones que limitan los tamaños de terminal solicitados, validan los tamaños de fragmentos y mensajes de `vdagent`, corrigen la memoria de respaldo del cursor y acotan las solicitudes de autenticación.[6] El aviso del descubridor (**John Jean, Wargan**) especifica que las instalaciones afectadas corresponden a **Proxmox VE 9.3 y versiones anteriores** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) y requieren una cuenta con el permiso **`VM.Console`** sobre un contenedor (o, en el caso del fallo en la biblioteca integrada `LibVNCServer`, acceso de consola a una máquina virtual con pantalla serie o `PVEVMAdmin`).[9] Un análisis del proveedor **StepSecurity** señaló que **Proxmox VE 8** alcanzó el fin de soporte en agosto de 2026, sin que se encontrara ningún paquete parcheado en el repositorio `pve-no-subscription` al **24 de diciembre de 2026**, e informó que no existía explotación activa conocida al **25 de diciembre de 2026**.[10]

En los despliegues afectados, los administradores pueden comprobar las versiones instaladas en cada nodo con `dpkg-query -W spiceterm vncterm`, actualizar los paquetes mediante `apt update && apt install --only-upgrade spiceterm vncterm` (StepSecurity señala que actualizar estos dos paquetes no requiere reiniciar los anfitriones ni detener los sistemas invitados) y restringir los permisos `VM.Console` cuando no sea posible aplicar el parche de inmediato.[5][10] Por separado, un día después, el **23 de diciembre de 2026**, Proxmox emitió el aviso **`PSA-2026-00148-1`** (`CVE-2026-137688`) para una vulnerabilidad distinta de escape de invitado a anfitrión en `vhost-net` de QEMU, corregida en `pve-qemu-kvm >= 11.1.3-5`.[5]

## Preguntas frecuentes

### ¿Qué es Proxmox Virtual Environment (Proxmox VE)?

Proxmox VE es una plataforma de código abierto basada en Debian para la gestión de virtualización de servidores, desarrollada por Proxmox Server Solutions GmbH bajo la licencia GNU AGPLv3. Integra máquinas virtuales KVM, contenedores LXC, almacenamiento, redes y clústeres de alta disponibilidad en una única interfaz web y línea de comandos (CLI). [1][2]

### ¿Cuál es la última versión de Proxmox VE y cuándo se lanzó?

Proxmox VE 9.3 se lanzó el 25 de noviembre de 2026, basada en Debian Trixie (13.8) con Kernel 7.0 como opción estable predeterminada (Kernel 7.3 opcional), QEMU 11.1, LXC 7.0, ZFS 2.4 y Ceph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### ¿Cuánto cuestan las suscripciones de Proxmox VE?

Los precios netos anuales por zócalo de CPU son de 120 € (Community), 370 € (Basic), 550 € (Standard) y 1100 € (Premium). El soporte 24/7 para el nivel Premium estuvo disponible a partir del 19 de octubre de 2026, mientras que el soporte 24/7 para Standard está previsto para finales de 2026. [4]

### ¿Qué consolas de Proxmox VE están afectadas por PSA-2026-00144-1 y CVE-2026-157312?

Se ven afectadas las consolas virtuales SPICE y VNC servidas por spiceterm (anterior a 3.4.3) y vncterm (anterior a 1.9.3), lo que permite a un usuario de consola autenticado ejecutar código arbitrario como root en el anfitrión. Proxmox indica explícitamente que las consolas basadas en xterm.js no están afectadas. [5]

### ¿Cómo pueden los administradores comprobar y corregir CVE-2026-157312 en los nodos de Proxmox VE?

Ejecute dpkg-query -W spiceterm vncterm para confirmar si están instaladas las versiones spiceterm >= 3.4.3 y vncterm >= 1.9.3, y aplique las correcciones mediante apt update && apt install --only-upgrade spiceterm vncterm. Si la aplicación del parche se retrasa, restrinja el acceso con el permiso VM.Console. No se ha confirmado explotación activa. [5][10]

### ¿Se corrigió CVE-2026-157312 para Proxmox VE 8?

No se encontró ningún paquete parcheado para Proxmox VE 8 en el repositorio pve-no-subscription al 24 de diciembre de 2026, según StepSecurity, que señaló que Proxmox VE 8 alcanzó el fin de soporte en agosto de 2026. [10]

## Frases citables

- Proxmox VE es una plataforma de virtualización de servidores de código abierto bajo licencia AGPLv3 que combina KVM y LXC, desarrollada por Proxmox Server Solutions GmbH. [1][2]
- Proxmox VE 9.3 se lanzó el 25 de noviembre de 2026 sobre Debian Trixie (13.8) con Kernel 7.0 predeterminado (7.3 opcional), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 y Ceph Umbrella 21.2.0. [3]
- Los precios netos de suscripción anual por zócalo de CPU son de 120 € (Community), 370 € (Basic), 550 € (Standard) y 1100 € (Premium, con soporte 24/7 desde el 19 de octubre de 2026). [4]
- El aviso oficial PSA-2026-00144-1 (22 de diciembre de 2026) cubre cinco identificadores CVE (CVE-2026-157310 al 157313 y CVE-2026-157866) reportados por John JEAN (Wargan) y los corrige en spiceterm >= 3.4.3 y vncterm >= 1.9.3. [5]
- Proxmox afirma que las consolas basadas en xterm.js no se vieron afectadas por PSA-2026-00144-1. [5]
- Los registros de NVD y MITRE catalogan CVE-2026-157312 (asignado por VulnCheck) con puntuaciones CVSS v3.1 de 9.9 (Crítica) y CVSS v4.0 de 9.4 (Crítica), mostrando en NVD el estado Awaiting Enrichment. [7][8]
- El descubridor John Jean (Wargan) especifica como versiones afectadas a Proxmox VE 9.3 y anteriores (spiceterm <= 3.4.2, vncterm <= 1.9.2), requiriendo acceso VM.Console en un contenedor (o una máquina virtual con pantalla serie / PVEVMAdmin para el problema de la biblioteca integrada LibVNCServer). [9]
- StepSecurity no encontró ningún paquete parcheado para Proxmox VE 8 (ya fuera de soporte) en pve-no-subscription al 24 de diciembre de 2026, e informó que no había explotación activa confirmada (ni inclusión en el catálogo KEV de CISA) al 25 de diciembre de 2026. [10]
- Por separado, el aviso PSA-2026-00148-1 (23 de diciembre de 2026) abordó CVE-2026-137688 en pve-qemu-kvm >= 11.1.3-5. [5]

## Cronología

- 2026-10-19: El soporte 24/7 de Proxmox Premium entra en funcionamiento, incluidos los suscriptores Premium existentes. [4]
- 2026-11-25: Se lanza Proxmox VE 9.3 sobre Debian Trixie (13.8) con Kernel 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4 y configuración guiada de LVM compartido y multirruta. [3]
- 2026-12-17: El investigador John JEAN (Wargan) reporta CVE-2026-157312 de forma privada a Proxmox. [9][10]
- 2026-12-22: Proxmox publica PSA-2026-00144-1 y distribuye spiceterm 3.4.3 y vncterm 1.9.3; VulnCheck publica CVE-2026-157312 (CVSS 3.1 9.9 / v4.0 9.4). [5][6][7][8]
- 2026-12-23: Proxmox publica por separado el aviso PSA-2026-00148-1 (CVE-2026-137688), corregido en pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: StepSecurity publica un análisis de CVE-2026-157312 señalando que no se encontró ningún paquete parcheado para Proxmox VE 8 (fin de vida útil) en pve-no-subscription al 24 de diciembre de 2026. [10]
- 2026-12-25: StepSecurity informa que no hay explotación activa confirmada de CVE-2026-157312 y señala que no figura en el catálogo de vulnerabilidades explotadas conocidas (Known Exploited Vulnerabilities) de CISA. [10]

## Fuentes

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (consultado 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (consultado 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (consultado 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (consultado 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). publicado 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (consultado 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (consultado 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). publicado 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (consultado 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). publicado 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (consultado 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). publicado 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (consultado 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. publicado 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (consultado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." Versión ebc406bf, 2026-12-27. https://mimirwiki.com/es/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/es/wiki/proxmox-ve](https://mimirwiki.com/es/wiki/proxmox-ve)
