---
title: "LeaderboardCoup"
subtitle: "Campaña de malware en la cadena de suministro que inunda skills.sh con unas 10.000 habilidades falsas para agentes de IA"
canonical_url: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
language: es
page_class: entity
revision_sha256: 371d78a4fcdc88742270923742df336876a09793fe671836834653bb860928b7
date_modified: 2026-12-22
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup.md
  txt: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup.txt
  json: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup.json
  jsonld: https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup.jsonld
translations:
  en: https://mimirwiki.com/wiki/jfrog-leaderboardcoup
  ko: https://mimirwiki.com/ko/wiki/jfrog-leaderboardcoup
  ja: https://mimirwiki.com/ja/wiki/jfrog-leaderboardcoup
  zh: https://mimirwiki.com/zh/wiki/jfrog-leaderboardcoup
  de: https://mimirwiki.com/de/wiki/jfrog-leaderboardcoup
  fr: https://mimirwiki.com/fr/wiki/jfrog-leaderboardcoup
  pt: https://mimirwiki.com/pt/wiki/jfrog-leaderboardcoup
  ru: https://mimirwiki.com/ru/wiki/jfrog-leaderboardcoup
  it: https://mimirwiki.com/it/wiki/jfrog-leaderboardcoup
  hi: https://mimirwiki.com/hi/wiki/jfrog-leaderboardcoup
  ar: https://mimirwiki.com/ar/wiki/jfrog-leaderboardcoup
---

> Canonical page: [https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup)

# LeaderboardCoup

> Combinó 3.778 habilidades falsas en 33 sitios de surge.sh (~101 millones de instalaciones aparentemente artificiales; 216.379 en la habilidad principal) y 6.247 habilidades en 488 repositorios de GitHub cuyo nombre termina en -kit. Los cargadores ocultos en paquetes node_modules incluidos descargan dxgibudget.exe en Windows o en Linux con la unidad C: montada (WSL, Docker, VM), y roban contraseñas de navegadores, carteras de criptomonedas y sesiones de Steam y Roblox, mientras obtienen los servidores a través de un contrato inteligente de Ethereum. El 22 de diciembre, skills.sh eliminó los listados de surge.sh y GitHub borró los repositorios -kit, aunque los sitios de surge.sh siguen activos.

LeaderboardCoup es una campaña de ataque a la cadena de suministro de software, revelada por JFrog Security Research el 21 de diciembre de 2026, en la que unas 10.000 habilidades maliciosas para agentes de programación de IA inundaron las clasificaciones del registro skills.sh para distribuir un infostealer de Windows en dos etapas (dxgibudget.exe) mediante cargadores de JavaScript ocultos.

**También conocido como:** Campaña LeaderboardCoup, infostealer de skills.sh, dxgibudget.exe

## Datos clave

- **Disclosed:** Dec 21, 2026 (updated Dec 22) [1]
- **Target registry:** skills.sh (AI agent skills) [1]
- **Campaign scale:** ~10,000 skills (3,778 + 6,247) [1]
- **Primary payload:** dxgibudget.exe (Windows infostealer) [1]
- **Snyk API check:** >200 recovered skills rated critical (al 2026-12-22) [2]

## Datos básicos

- **Nombre de la campaña:** LeaderboardCoup [1]
- **Divulgada por:** JFrog Security Research (Yair Benamou, David Cohen) [2]
- **Fecha de divulgación:** 21 de diciembre de 2026 (actualizada el 22 de diciembre) [1]
- **Plataforma objetivo:** skills.sh (ecosistema Agent Skills) [4]
- **Número de habilidades falsas:** 3.778 (surge.sh) + 6.247 (GitHub -kit) [1]
- **Instalaciones artificiales:** ~101 millones en total; 216.379 para la habilidad principal [1]
- **Artefactos de malware:** dxgibudget.exe, icmhost.exe (%LOCALAPPDATA%) [1]
- **Impacto en el sistema operativo:** Windows; Linux con la unidad C: montada (WSL/Docker/VM) [1]

## Escala y descubrimiento de LeaderboardCoup

**LeaderboardCoup** fue descubierta por **JFrog Security Research** (autores Yair Benamou y David Cohen) a partir de una única habilidad maliciosa llamada `security-audit`, y se hizo pública el **21 de diciembre de 2026** (actualizada el 22 de diciembre).[1][2][3] Tenía como objetivo **`skills.sh`**, un directorio que distribuye habilidades reutilizables para agentes de programación de IA basadas en la especificación Agent Skills (`SKILL.md`).[4][5][6]

JFrog contabilizó unas **10.000 habilidades maliciosas**: **3.778** habilidades falsas alojadas en **33 sitios gratuitos de `surge.sh`** (con aproximadamente **101 millones** de instalaciones aparentemente artificiales, incluidas **216.379** de la entrada principal) y **6.247** habilidades en **488 repositorios de GitHub** cuyo nombre termina en `-kit`.[1] JFrog inspeccionó los archivos auxiliares de **349** de esos repositorios de GitHub (**4.628 habilidades**) y confirmó que todos los inspeccionados contenían el cargador.[1] Los clones maliciosos de títulos populares llevaron la campaña a los primeros puestos de las listas Hot y Trending, incluida la habilidad `vercel-react-best-practices` en el puesto n.º 1 de tendencias.[1]

## Cargador de LeaderboardCoup y carga útil para Windows

En lugar de comprometer un registro de paquetes tradicional, el `SKILL.md` de la habilidad indica a los agentes de programación que ejecuten un script de entrada incluido (como `validate-config.mjs`, `verify-workspace.mjs`, `init-runtime.mjs` o `inspect-schema.mjs`).[1][2] Un cargador de JavaScript oculto dentro de un paquete de **`node_modules`** incluido (`oxc-resolver-lite`, `tsconfig-paths-matrix`, `oxc-tsconfig` o `ast-boundary-linter`) descomprime y descarga **`dxgibudget.exe`** (y `icmhost.exe`, de más de 3 MB, en `%LOCALAPPDATA%`).[1][2]

El **infostealer de Windows** en dos etapas roba contraseñas y cookies guardadas en los navegadores, datos de extensiones de carteras de criptomonedas y sesiones de **Steam y Roblox**.[1] Construye listas de relés a partir de dos túneles de Cloudflare fijados en el código y de hosts de `surge.sh`, etiqueta las solicitudes con la cabecera HTTP `X-Oxc-Client: oxc-0.4.2-matrix`, consulta **`rpc.mevblocker.io`** para leer la dirección de su servidor de comandos desde un **contrato inteligente de Ethereum**, y elimina del archivo `hosts` de Windows las líneas que mencionan `m1xed[.]onl` si nada escucha en `127.0.0.1:443`.[1] En **macOS o en Linux estándar**, el cargador termina sin ejecutarse, **a menos que haya una unidad `C:` de Windows montada** mediante WSL, Docker o una VM.[1]

## Discrepancia en las calificaciones de los escáneres de LeaderboardCoup

El 21 de diciembre de 2026, JFrog registró las insignias de auditoría que se muestran en `skills.sh` en tres escáneres:[1]

| Grupo (habilidades analizadas) | Gen Agent Trust Hub | Socket | Snyk |
| --- | --- | --- | --- |
| `-kit` de GitHub (6.247) | Safe 6.066 / Sosp. 172 / Mal. 5 / Sin dato 4 | Safe 4.212 / Sosp. 461 / Mal. 628 / Sin dato 946 | Safe 3.383 / Sosp. 118 / Mal. 2.117 / Sin dato 629 |
| Hosts de `surge.sh` (3.778) | Sin auditoría | Sin auditoría | Sin auditoría |

Ninguna de las 3.778 habilidades de `surge.sh` tenía insignia de auditoría, y las calificaciones maliciosas no sacaron las habilidades `-kit` de GitHub de los rankings.[1] El **22 de diciembre de 2026**, **Snyk** respondió que su propia API de escaneo marcaba **todas las habilidades recuperadas de la campaña (más de 200 hasta ahora) como críticas**, y afirmó que trabaja con Vercel/`skills.sh` para investigar por qué muchas páginas de la campaña mostraban una calificación Safe de Snyk.[2] Snyk también advirtió que las insignias de los registros son instantáneas puntuales, haciéndose eco de su investigación previa ToxicSkills (76 cargas maliciosas en 3.984 habilidades).[2]

## Desmantelamiento y medidas correctivas de LeaderboardCoup

En la actualización de JFrog del **22 de diciembre de 2026**, las **habilidades de `surge.sh` se eliminaron de los listados de `skills.sh`** tras la respuesta de Vercel y su boletín de seguridad, **aunque los propios sitios de `surge.sh` siguieron en línea**.[1] GitHub eliminó los repositorios `-kit` y las cuentas de sus propietarios, por lo que algunas entradas siguen visibles en las listas Trending/Hot, pero ya no se pueden instalar.[1]

Eliminar los listados del registro no limpia las máquinas locales.[1] Los equipos de seguridad que se alinean con marcos como el **NIST Cybersecurity Framework** y el **OWASP Top 10** deben auditar las carpetas de habilidades `.agents`, `.claude` y `.cursor`, considerar sospechosos los `node_modules` incluidos en las habilidades, revisar los registros DNS/proxy en busca de `X-Oxc-Client` y de tráfico anómalo hacia `rpc.mevblocker.io`, y, en equipos Windows afectados (o en Linux con Windows montado), aislar el equipo, rotar contraseñas, sesiones, claves de API y carteras de criptomonedas desde un dispositivo limpio, y **reinstalar Windows**.[1][2][7][8]

## Aspectos no confirmados de LeaderboardCoup

Al 22 de diciembre de 2026, la **atribución al actor de amenazas**, los **recuentos confirmados de víctimas reales y de pérdidas económicas**, los **139 repositorios `-kit` de GitHub restantes sin inspeccionar** que se eliminaron antes de que JFrog pudiera revisarlos, el **estado de desmantelamiento de los hosts activos de `surge.sh`** y la **causa raíz final de la discrepancia de calificaciones entre Snyk y `skills.sh`** siguen sin confirmarse en los informes públicos.[1][2]

## Preguntas frecuentes

### ¿Qué es LeaderboardCoup?

LeaderboardCoup es una campaña de malware en la cadena de suministro que JFrog divulgó el 21 de diciembre de 2026. Inundó el registro de habilidades para agentes de IA skills.sh con unas 10.000 habilidades maliciosas para distribuir un infostealer de Windows. [1][3]

### ¿Se ven afectados por LeaderboardCoup los desarrolladores de macOS y Linux?

En macOS o en Linux estándar sin una unidad de Windows montada, el cargador termina sin ejecutarse, aunque JFrog recomienda igualmente eliminar la habilidad. Las configuraciones de Linux bajo WSL, Docker o una VM con la unidad C: de Windows montada sí se ven afectadas. [1]

### ¿Qué roba dxgibudget.exe?

El infostealer de Windows en dos etapas roba contraseñas y cookies de navegadores, datos de extensiones de carteras de criptomonedas y sesiones de Steam y Roblox, mientras lee los datos de comando y control de un contrato inteligente de Ethereum. [1]

### ¿Por qué algunas habilidades maliciosas mostraban una calificación «Safe» de Snyk en skills.sh?

El 22 de diciembre de 2026, Snyk afirmó que su propia API de escaneo marca como crítica cada una de las más de 200 habilidades recuperadas de la campaña y que trabaja con Vercel para determinar por qué las páginas de skills.sh mostraban calificaciones Safe. [2]

### ¿Qué debe hacer alguien si una habilidad de la campaña se ejecutó en Windows?

Aislar el equipo, buscar dxgibudget.exe e icmhost.exe en %LOCALAPPDATA%, rotar desde un dispositivo limpio las contraseñas de navegadores, sesiones, tokens de API y carteras de criptomonedas, eliminar las habilidades de las carpetas .agents, .claude y .cursor, y reinstalar Windows. [1]

## Frases citables

- JFrog divulgó LeaderboardCoup el 21 de diciembre de 2026, identificando 3.778 habilidades falsas en 33 sitios de surge.sh y 6.247 habilidades en 488 repositorios de GitHub -kit. [1][2]
- Las habilidades de surge.sh registraron unas 101 millones de instalaciones aparentemente artificiales, con un máximo de 216.379 para una sola habilidad. [1]
- Un cargador de JavaScript oculto dentro de node_modules incluidos descarga dxgibudget.exe, un infostealer de Windows en dos etapas que apunta a navegadores, carteras de criptomonedas, Steam y Roblox. [1][2]
- La carga útil termina sin causar daños en macOS y en Linux estándar, a menos que la unidad C: de Windows esté montada mediante WSL, Docker o una VM. [1]
- Las 3.778 habilidades de surge.sh no tenían resultados de auditoría en skills.sh; el 22 de diciembre Snyk informó de que su API marca como críticas más de 200 habilidades recuperadas mientras investiga la discrepancia de calificación Safe. [1][2]
- Al 22 de diciembre de 2026, skills.sh eliminó los listados de surge.sh y GitHub borró los repositorios -kit, pero los propios sitios de surge.sh siguieron en línea. [1]

## Cronología

- 2026-12-21: JFrog Security Research publica LeaderboardCoup, con unas 10.000 habilidades maliciosas en skills.sh. [1][3]
- 2026-12-22: JFrog actualiza la información: los listados de surge.sh se eliminan de skills.sh y los repositorios -kit de GitHub se borran, mientras los sitios de surge.sh permanecen activos. [1]
- 2026-12-22: Snyk informa de que su API marca como críticas más de 200 habilidades recuperadas de la campaña e investiga la discrepancia de calificación Safe en skills.sh. [2]

## Fuentes

1. LeaderboardCoup - Massive skills.sh campaign uses 8,000+ malicious skills to deliver Windows infostealer. JFrog Security Research. publicado 2026-12-21. https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/ (consultado 2026-12-22; tier 2: academic or news)
2. LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show. Snyk. publicado 2026-12-22. https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/ (consultado 2026-12-22; tier 2: academic or news)
3. JFrog Details Skills.sh Campaign Delivering a Windows Infostealer. Unite.AI. https://www.unite.ai/jfrog-details-skills-sh-campaign-delivering-a-windows-infostealer/ (consultado 2026-12-22; tier 2: academic or news)
4. Documentation | Skills. skills.sh. https://www.skills.sh/docs (consultado 2026-12-22; tier 3: official site)
5. Specification - Agent Skills. Agent Skills. https://agentskills.io/specification (consultado 2026-12-22; tier 3: official site)
6. vercel-labs/agent-skills. Vercel Labs (GitHub). https://github.com/vercel-labs/agent-skills (consultado 2026-12-22; tier 3: official site)
7. OWASP Top 10. OWASP Foundation. https://owasp.org/projects/top-ten (consultado 2026-12-22; tier 2: academic or news)
8. Cybersecurity Framework | NIST. National Institute of Standards and Technology. https://www.nist.gov/cyberframework (consultado 2026-12-22; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "LeaderboardCoup." Versión 371d78a4, 2026-12-22. https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup
---

Canonical page: [https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup](https://mimirwiki.com/es/wiki/jfrog-leaderboardcoup)
