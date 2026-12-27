---
title: "Proxmox Virtual Environment (Proxmox VE)"
subtitle: "Plataforma empresarial de virtualização de servidores de código aberto que combina KVM, LXC, clustering e armazenamento definido por software"
canonical_url: https://mimirwiki.com/pt/wiki/proxmox-ve
language: pt
page_class: entity
revision_sha256: 4eadb9f963f036208741e5a36741e75e6c845d3a25eadd1712d8358998cac42e
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/pt/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/pt/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/pt/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ko: https://mimirwiki.com/ko/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/pt/wiki/proxmox-ve](https://mimirwiki.com/pt/wiki/proxmox-ve)

# Proxmox Virtual Environment (Proxmox VE)

> O Proxmox VE é uma plataforma de virtualização de código aberto sob licença AGPLv3 que combina máquinas virtuais KVM, contêineres LXC, clustering multi-master e recuperação de desastres integrada. Sua versão mais recente, o Proxmox VE 9.3 (25 de novembro de 2026), opera sobre o Debian Trixie (13.8) com Kernel 7.0 (7.3 opcional), QEMU 11.1, LXC 7.0, ZFS 2.4 e Ceph Tentacle/Umbrella; assinaturas empresariais opcionais custam € 120, € 370, € 550 ou € 1.100 por soquete de CPU ao ano. Em 22 de dezembro de 2026, o alerta PSA-2026-00144-1 corrigiu cinco falhas de console, incluindo a CVE-2026-157312 (CVSS 3.1: 9.9, CVSS 4.0: 9.4), no spiceterm (<3.4.3) e no vncterm (<1.9.3); consoles baseados em xterm.js não foram afetados e nenhuma exploração ativa foi confirmada até 25 de dezembro de 2026.

O Proxmox Virtual Environment (Proxmox VE) é uma plataforma de gerenciamento de virtualização de servidores de código aberto desenvolvida pela Proxmox Server Solutions GmbH. Licenciado sob a GNU Affero General Public License v3 (AGPLv3), ele integra o hipervisor KVM, Linux Containers (LXC), armazenamento definido por software, redes e clustering de alta disponibilidade em uma única solução de gerenciamento baseada na web e em interface de linha de comando (CLI).

**Também conhecido como:** Proxmox VE, PVE, Proxmox Virtual Environment

## Fatos principais

- **Desenvolvedor:** Proxmox Server Solutions GmbH [2]
- **Licença:** GNU Affero General Public License v3 (AGPLv3) [2]
- **Versão mais recente:** Proxmox VE 9.3 (25 de novembro de 2026) (em 2026-11-25) [3]
- **Preços de assinatura:** € 120 / € 370 / € 550 / € 1.100 por soquete de CPU/ano [4]
- **Alerta de segurança PSA-2026-00144-1:** Corrigido em spiceterm >= 3.4.3, vncterm >= 1.9.3 (em 2026-12-22) [5]

## Dados básicos

- **Produto:** Proxmox Virtual Environment (Proxmox VE) [1]
- **Desenvolvedor:** Proxmox Server Solutions GmbH [2]
- **Licença:** GNU AGPLv3 [2]
- **Virtualização principal:** KVM (VMs completas) e LXC (contêineres) [1]
- **Versão mais recente:** 9.3 (lançada em 25 de nov. de 2026) (em 2026-11-25) [3]
- **SO base (9.3):** Debian Trixie (13.8), Kernel 7.0 (7.3 opcional) [3]
- **Componentes principais (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **Níveis de assinatura anual:** € 120 / € 370 / € 550 / € 1.100 por soquete [4]

## Visão geral e arquitetura

O **Proxmox Virtual Environment (Proxmox VE)** é uma plataforma de gerenciamento de virtualização de servidores de código aberto baseada em Debian, desenvolvida e mantida pela **Proxmox Server Solutions GmbH**.[1][2] Disponibilizada sob a **GNU Affero General Public License, versão 3 (AGPLv3)**, ela combina **virtualização completa via KVM** (para máquinas virtuais Linux e Windows) com **Linux Containers (LXC)** leves em uma única plataforma definida por software.[1][2]

Os administradores gerenciam nós de computação, armazenamento definido por software, redes definidas por software, backups e clusters multi-master de alta disponibilidade (HA) por meio de uma interface web integrada ou de ferramentas de linha de comando.[1][2][4] O Proxmox VE pode ser instalado diretamente no hardware físico (bare metal) a partir de imagens ISO ou sobre uma instalação existente do Debian.[2]

## Lançamento e destaques do Proxmox VE 9.3

O **Proxmox VE 9.3** foi lançado em **25 de novembro de 2026**, construído sobre o **Debian Trixie (13.8)** com o **kernel Linux 7.0** como padrão estável (e o Kernel **7.3** disponível como opção).[3] Os componentes integrados da plataforma incluem **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5** e **Ceph Umbrella 21.2.0**.[3]

As principais adições destacadas nas notas do roteiro (roadmap) do Proxmox VE 9.3 incluem:[3]

- **Configuração guiada de LVM compartilhado e multipath:** Uma nova visualização de SAN em `Datacenter -> SAN` exibe o estado de caminhos e de uso para LUNs nos nós do cluster e oferece configuração guiada para LVMs compartilhados em iSCSI, Fibre Channel e NVMe over Fabrics.[3]
- **Registros operacionais estruturados:** Visualizações de diário (journal) codificadas por cores no painel System Log, um novo painel API Access Log em `Node -> System` e um painel APT History em `Node -> Updates` exibindo transações de pacotes e registros de alterações (changelogs).[3]
- **Atualizações em redes definidas por software:** Melhorias nas zonas e malhas (fabrics) de SDN, incluindo aprimoramentos na malha WireGuard.[3]

## Assinaturas e níveis de suporte

Embora o código-fonte do Proxmox VE seja gratuito sob a licença AGPLv3, a Proxmox oferece assinaturas anuais por soquete de CPU que dão acesso ao Repositório Empresarial (Enterprise Repository), à integração com o Proxmox Datacenter Manager e a níveis escalonados de suporte técnico (preços líquidos, sem IVA):[2][4]

| Nível de assinatura | Preço anual (por soquete de CPU) | Principais termos de suporte |
| --- | --- | --- |
| **Community** | **€ 120** | Suporte via fórum da comunidade; Enterprise Repository [4] |
| **Basic** | **€ 370** | 3 chamados de suporte/ano; resposta em 1 dia útil [4] |
| **Standard** | **€ 550** | 10 chamados de suporte/ano; resposta em 4 horas; suporte 24/7 previsto até o final de 2026; suporte remoto via SSH e atualizações offline [4] |
| **Premium** | **€ 1.100** | Chamados ilimitados; resposta em 2 horas; suporte 24/7 (disponível desde 19 de outubro de 2026); suporte remoto via SSH e atualizações offline [4] |

## Alerta de segurança de console: PSA-2026-00144-1 e CVE-2026-157312

Em **22 de dezembro de 2026**, a Proxmox publicou o alerta oficial de segurança **`PSA-2026-00144-1`**, abordando múltiplas vulnerabilidades no **`spiceterm`** e no **`vncterm`**, os programas do lado do host que fornecem consoles virtuais via SPICE e VNC.[5] A Proxmox informou que as falhas permitiam que um **invasor autenticado com acesso a esses consoles** executasse **código arbitrário como root no host**.[5] De modo crucial, **consoles baseados em `xterm.js` não foram afetados**.[5] Os problemas foram descobertos e relatados de forma privada por **John JEAN (Wargan)**, e a Proxmox agrupou cinco identificadores sob o alerta: **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`** e **`CVE-2026-157866`**.[5]

| Item | Detalhe |
| --- | --- |
| **Alerta principal** | `PSA-2026-00144-1` (publicado em 22 de dezembro de 2026) [5] |
| **ID rastreado mais grave** | **`CVE-2026-157312`** (estouro de heap/inteiro no `spiceterm` anterior à versão 3.4.3; CNA: VulnCheck) [7][8] |
| **Classificações de gravidade** | **CVSS v3.1: 9.9 (Crítica)**; **CVSS v4.0: 9.4 (Crítica)** (atribuídas pela VulnCheck; status da página no NVD: `Awaiting Enrichment`) [7] |
| **Consoles afetados / seguros** | Afetados: Proxmox VE <= 9.3, consoles SPICE (`spiceterm <= 3.4.2`) e VNC (`vncterm <= 1.9.2`). **Não afetados:** consoles baseados em `xterm.js` [5][9] |
| **Versões corrigidas dos pacotes** | **`spiceterm >= 3.4.3`** e **`vncterm >= 1.9.3`** [5][6] |
| **Status de exploração** | **Nenhum relato confirmado** até **25 de dezembro de 2026**; não listado no catálogo Known Exploited Vulnerabilities (KEV) da CISA [10] |

De acordo com o repositório git oficial do `spiceterm`, a versão `3.4.3` foi disponibilizada em 22 de dezembro de 2026 com correções para restringir os tamanhos de terminal solicitados, validar tamanhos de blocos (chunks) e mensagens do `vdagent`, corrigir a memória de suporte do cursor e delimitar solicitações de autenticação.[6] O alerta do descobridor (**John Jean, Wargan**) especifica que as instalações afetadas são o **Proxmox VE 9.3 e anteriores** (`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`) e exigem uma conta com a permissão **`VM.Console`** em um contêiner (ou, para o problema do `LibVNCServer` embutido, acesso ao console em uma VM com monitor serial ou `PVEVMAdmin`).[9] Uma análise de fornecedor da **StepSecurity** observou que o **Proxmox VE 8** atingiu o fim do suporte em agosto de 2026, sem nenhum pacote corrigido encontrado no repositório `pve-no-subscription` até **24 de dezembro de 2026**, e não relatou nenhuma exploração ativa (in-the-wild) conhecida até **25 de dezembro de 2026**.[10]

Nas implantações afetadas, os administradores podem inspecionar as versões instaladas em cada nó com `dpkg-query -W spiceterm vncterm`, atualizar os pacotes via `apt update && apt install --only-upgrade spiceterm vncterm` (a StepSecurity observa que a atualização desses dois pacotes não exige a reinicialização dos hosts nem a interrupção dos convidados) e restringir as permissões `VM.Console` onde a aplicação imediata da correção não for possível.[5][10] Separadamente, um dia depois, em **23 de dezembro de 2026**, a Proxmox emitiu o alerta **`PSA-2026-00148-1`** (`CVE-2026-137688`) para uma falha distinta de escape de convidado para host no `vhost-net` do QEMU, corrigida no `pve-qemu-kvm >= 11.1.3-5`.[5]

## Perguntas frequentes

### O que é o Proxmox Virtual Environment (Proxmox VE)?

O Proxmox VE é uma plataforma de gerenciamento de virtualização de servidores de código aberto baseada em Debian, desenvolvida pela Proxmox Server Solutions GmbH sob a licença GNU AGPLv3. Ela integra máquinas virtuais KVM, contêineres LXC, armazenamento, redes e clustering de alta disponibilidade em uma única interface web e de linha de comando (CLI). [1][2]

### Qual é a versão mais recente do Proxmox VE e quando foi lançada?

O Proxmox VE 9.3 foi lançado em 25 de novembro de 2026, baseado no Debian Trixie (13.8) com o Kernel 7.0 como padrão estável (Kernel 7.3 opcional), QEMU 11.1, LXC 7.0, ZFS 2.4 e Ceph Tentacle 20.2.5 / Umbrella 21.2.0. [3]

### Quanto custam as assinaturas do Proxmox VE?

Os preços líquidos anuais por soquete de CPU são € 120 (Community), € 370 (Basic), € 550 (Standard) e € 1.100 (Premium). O suporte 24/7 do nível Premium tornou-se disponível em 19 de outubro de 2026, e o suporte 24/7 do nível Standard está programado para até o final de 2026. [4]

### Quais consoles do Proxmox VE são afetados pelo PSA-2026-00144-1 e pela CVE-2026-157312?

Os consoles virtuais SPICE e VNC fornecidos pelo spiceterm (anterior à versão 3.4.3) e pelo vncterm (anterior à versão 1.9.3) são afetados, permitindo que um usuário autenticado do console execute código arbitrário como root no host. A Proxmox afirma explicitamente que os consoles baseados em xterm.js não são afetados. [5]

### Como os administradores verificam e corrigem a CVE-2026-157312 nos nós do Proxmox VE?

Execute dpkg-query -W spiceterm vncterm para confirmar se spiceterm >= 3.4.3 e vncterm >= 1.9.3 estão instalados e aplique as correções com apt update && apt install --only-upgrade spiceterm vncterm. Caso a atualização precise ser adiada, restrinja o acesso à permissão VM.Console. Nenhuma exploração ativa (in-the-wild) foi confirmada. [5][10]

### A CVE-2026-157312 foi corrigida para o Proxmox VE 8?

Nenhum pacote corrigido foi encontrado para o Proxmox VE 8 no repositório pve-no-subscription até 24 de dezembro de 2026, de acordo com a StepSecurity, que observou que o Proxmox VE 8 atingiu o fim do suporte em agosto de 2026. [10]

## Frases citáveis

- O Proxmox VE é uma plataforma de virtualização de servidores de código aberto licenciada sob AGPLv3 que combina KVM e LXC, desenvolvida pela Proxmox Server Solutions GmbH. [1][2]
- O Proxmox VE 9.3 foi lançado em 25 de novembro de 2026 sobre o Debian Trixie (13.8) com Kernel 7.0 por padrão (7.3 opcional), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 e Ceph Umbrella 21.2.0. [3]
- Os preços líquidos de assinatura anual por soquete de CPU são € 120 (Community), € 370 (Basic), € 550 (Standard) e € 1.100 (Premium, com suporte 24/7 desde 19 de outubro de 2026). [4]
- O alerta oficial PSA-2026-00144-1 (22 de dezembro de 2026) abrange cinco CVEs (CVE-2026-157310 a 157313 e CVE-2026-157866) relatadas por John JEAN (Wargan) e as corrige em spiceterm >= 3.4.3 e vncterm >= 1.9.3. [5]
- A Proxmox afirma que os consoles baseados em xterm.js não foram afetados pelo PSA-2026-00144-1. [5]
- Os registros do NVD e da MITRE listam a CVE-2026-157312 (atribuída pela VulnCheck) com CVSS v3.1 9.9 (Crítica) e CVSS v4.0 9.4 (Crítica), com o NVD exibindo o status Awaiting Enrichment. [7][8]
- O descobridor John Jean (Wargan) especifica as versões afetadas como Proxmox VE 9.3 e anteriores (spiceterm <= 3.4.2, vncterm <= 1.9.2), exigindo acesso VM.Console em um contêiner (ou VM com monitor serial / PVEVMAdmin para o problema do LibVNCServer embutido). [9]
- A StepSecurity não encontrou nenhum pacote corrigido para o Proxmox VE 8 (em fim de suporte) no repositório pve-no-subscription até 24 de dezembro de 2026 e não relatou nenhuma exploração ativa confirmada (nem inclusão na lista KEV da CISA) até 25 de dezembro de 2026. [10]
- Separadamente, o alerta PSA-2026-00148-1 (23 de dezembro de 2026) abordou a CVE-2026-137688 no pve-qemu-kvm >= 11.1.3-5. [5]

## Linha do tempo

- 2026-10-19: O suporte 24/7 do nível Proxmox Premium torna-se disponível, inclusive para assinantes Premium existentes. [4]
- 2026-11-25: O Proxmox VE 9.3 é lançado sobre o Debian Trixie (13.8) com Kernel 7.0, QEMU 11.1, LXC 7.0, ZFS 2.4 e configuração guiada de LVM compartilhado/multipath. [3]
- 2026-12-17: O pesquisador John JEAN (Wargan) relata a CVE-2026-157312 de forma privada à Proxmox. [9][10]
- 2026-12-22: A Proxmox publica o alerta PSA-2026-00144-1 e disponibiliza o spiceterm 3.4.3 e o vncterm 1.9.3; a VulnCheck publica a CVE-2026-157312 (CVSS 3.1 9.9 / v4.0 9.4). [5][6][7][8]
- 2026-12-23: A Proxmox publica o alerta separado PSA-2026-00148-1 (CVE-2026-137688), corrigido no pve-qemu-kvm >= 11.1.3-5. [5]
- 2026-12-24: A StepSecurity publica uma análise da CVE-2026-157312 observando que nenhum pacote corrigido foi encontrado para o Proxmox VE 8 (em fim de vida útil) no pve-no-subscription até 24 de dezembro de 2026. [10]
- 2026-12-25: A StepSecurity relata não haver confirmação de exploração ativa da CVE-2026-157312 e observa que ela não consta no catálogo Known Exploited Vulnerabilities da CISA. [10]

## Fontes

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (verificado 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (verificado 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (verificado 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (verificado 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). publicado 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (verificado 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (verificado 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). publicado 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (verificado 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). publicado 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (verificado 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). publicado 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (verificado 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. publicado 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (verificado 2026-12-27; tier 3: official site)

## Citar esta página

Mimirwiki. "Proxmox Virtual Environment (Proxmox VE)." Versão 4eadb9f9, 2026-12-27. https://mimirwiki.com/pt/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/pt/wiki/proxmox-ve](https://mimirwiki.com/pt/wiki/proxmox-ve)
