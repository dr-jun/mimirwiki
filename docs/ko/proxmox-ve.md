---
title: "프록스목스 VE (Proxmox Virtual Environment)"
subtitle: "KVM 가상머신, LXC 컨테이너, 클러스터링 및 소프트웨어 정의 스토리지를 통합한 오픈소스 서버 가상화 플랫폼"
canonical_url: https://mimirwiki.com/ko/wiki/proxmox-ve
language: ko
page_class: entity
revision_sha256: 124633fa3fb0242c1996d11baf7ac3dfdac14afc7a293edbb5bf6c4fa9cc476a
date_modified: 2026-12-27
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ko/wiki/proxmox-ve.md
  txt: https://mimirwiki.com/ko/wiki/proxmox-ve.txt
  json: https://mimirwiki.com/ko/wiki/proxmox-ve.json
  jsonld: https://mimirwiki.com/ko/wiki/proxmox-ve.jsonld
translations:
  en: https://mimirwiki.com/wiki/proxmox-ve
  ja: https://mimirwiki.com/ja/wiki/proxmox-ve
  zh: https://mimirwiki.com/zh/wiki/proxmox-ve
  es: https://mimirwiki.com/es/wiki/proxmox-ve
  de: https://mimirwiki.com/de/wiki/proxmox-ve
  fr: https://mimirwiki.com/fr/wiki/proxmox-ve
  pt: https://mimirwiki.com/pt/wiki/proxmox-ve
  ru: https://mimirwiki.com/ru/wiki/proxmox-ve
  it: https://mimirwiki.com/it/wiki/proxmox-ve
  hi: https://mimirwiki.com/hi/wiki/proxmox-ve
  ar: https://mimirwiki.com/ar/wiki/proxmox-ve
---

> Canonical page: [https://mimirwiki.com/ko/wiki/proxmox-ve](https://mimirwiki.com/ko/wiki/proxmox-ve)

# 프록스목스 VE (Proxmox Virtual Environment)

> 프록스목스 VE는 KVM 가상머신과 LXC 컨테이너, 다중 마스터 클러스터링, 재해복구 도구를 결합한 AGPLv3 오픈소스 가상화 플랫폼이다. 최신 버전인 9.3(2026년 11월 25일 출시)은 Debian Trixie(13.8), 커널 7.0 기본(7.3 선택), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle/Umbrella를 기반으로 하며, 선택형 연간 구독 요금은 CPU 소켓당 €120·€370·€550·€1,100(부가세 별도)이다. 2026년 12월 22일 프록스목스는 보안 권고 PSA-2026-00144-1을 통해 spiceterm(<3.4.3)·vncterm(<1.9.3) 콘솔 취약점 5건(CVE-2026-157312 등, CVSS 3.1 9.9 / v4.0 9.4)을 수정했다. xterm.js 기반 콘솔은 영향을 받지 않았으며 2026년 12월 25일 기준 실제 악용 사례는 확인되지 않았다.

프록스목스 VE(Proxmox Virtual Environment)는 Proxmox Server Solutions GmbH가 개발·유지보수하는 오픈소스 서버 가상화 관리 플랫폼이다. GNU AGPLv3 라이선스로 배포되며 KVM 하이퍼바이저, 리눅스 컨테이너(LXC), 소프트웨어 정의 스토리지·네트워킹, 고가용성(HA) 클러스터링을 단일 웹 UI와 CLI로 통합 제공한다.

**다른 이름:** Proxmox Virtual Environment (Proxmox VE), Proxmox VE, PVE

## 핵심 정보

- **개발사:** Proxmox Server Solutions GmbH [2]
- **라이선스:** GNU Affero General Public License v3 (AGPLv3) [2]
- **최신 버전:** Proxmox VE 9.3 (2026년 11월 25일 출시) (기준 2026-11-25) [3]
- **연간 구독 요금:** CPU 소켓당 €120 / €370 / €550 / €1,100 [4]
- **보안 권고 PSA-2026-00144-1:** spiceterm >= 3.4.3, vncterm >= 1.9.3 수정 (기준 2026-12-22) [5]

## 기본 정보

- **제품명:** Proxmox Virtual Environment (Proxmox VE) [1]
- **개발사:** Proxmox Server Solutions GmbH [2]
- **라이선스:** GNU AGPLv3 [2]
- **가상화 기술:** KVM (가상머신) / LXC (컨테이너) [1]
- **최신 버전:** 9.3 (2026-11-25 출시) (기준 2026-11-25) [3]
- **기반 OS (9.3):** Debian Trixie (13.8), 커널 7.0 (7.3 선택) [3]
- **주요 구성 (9.3):** QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph 20.2.5 / 21.2.0 [3]
- **연간 구독 구간:** 소켓당 €120 / €370 / €550 / €1,100 [4]

## 개요와 구조

**프록스목스 VE(Proxmox Virtual Environment)**는 **Proxmox Server Solutions GmbH**가 개발하고 유지하는 데비안(Debian) 기반 오픈소스 서버 가상화 플랫폼이다.[1][2] **GNU AGPLv3** 라이선스를 따르며 리눅스·윈도우 가상머신용 **KVM 전가상화**와 경량 **리눅스 컨테이너(LXC)**를 단일 소프트웨어 정의 플랫폼에 통합했다.[1][2]

운영자는 내장 웹 인터페이스 또는 CLI를 통해 노드, 소프트웨어 정의 스토리지·네트워킹, 백업, 고가용성(HA) 다중 마스터 클러스터를 관리한다.[1][2][4] 공식 ISO 이미지로 베어메탈에 직접 설치하거나 기존 데비안 위에 올릴 수 있다.[2]

## Proxmox VE 9.3 출시 및 주요 기능

**Proxmox VE 9.3**은 **2026년 11월 25일** 출시되었으며 **Debian Trixie(13.8)**를 기반으로 **리눅스 커널 7.0**을 안정 기본값으로 제공한다(커널 **7.3** 선택 가능).[3] 함께 포함된 핵심 구성 요소는 **QEMU 11.1**, **LXC 7.0**, **ZFS 2.4**, **Ceph Tentacle 20.2.5**, **Ceph Umbrella 21.2.0**이다.[3]

로드맵 문서가 강조한 9.3의 주요 변화는 다음과 같다.[3]

- **공유 LVM·멀티패스 안내형 설정:** `Datacenter -> SAN` 화면에서 클러스터 전체 노드의 LUN 경로·사용 상태를 보고 iSCSI, Fibre Channel, NVMe over Fabrics 기반 공유 LVM을 중앙에서 구성한다.[3]
- **구조화된 운영 로그:** 중요도별 색상 구분이 적용된 시스템 로그, `Node -> System` 아래 새 API 접근 로그 패널, `Node -> Updates` 아래 변경 이력과 패키지 기록을 보여주는 APT 기록 패널을 추가했다.[3]
- **소프트웨어 정의 네트워킹(SDN) 개선:** WireGuard 패브릭을 포함한 SDN 영역·패브릭 기능을 보강했다.[3]

## 구독 요금 및 지원 등급

프록스목스 VE 코드는 AGPLv3로 무료 공개되어 있으며, 엔터프라이즈 저장소·Proxmox Datacenter Manager 연동·기술 지원이 포함된 연간 구독은 CPU 소켓당 다음과 같다(부가세 별도).[2][4]

| 구독 등급 | 연간 요금 (CPU 소켓당) | 주요 지원 조건 |
| --- | --- | --- |
| **Community** | **€120** | 커뮤니티 포럼 지원, 엔터프라이즈 저장소 [4] |
| **Basic** | **€370** | 연 3건 지원 티켓, 영업일 1일 응답 [4] |
| **Standard** | **€550** | 연 10건 지원 티켓, 4시간 응답, 2026년 말까지 24/7 지원 예정, SSH 원격 지원·오프라인 업데이트 [4] |
| **Premium** | **€1,100** | 무제한 티켓, 2시간 응답, 24/7 지원(2026년 10월 19일부터 적용), SSH 원격 지원·오프라인 업데이트 [4] |

## 콘솔 보안 권고: PSA-2026-00144-1과 CVE-2026-157312

2026년 12월 22일 프록스목스는 공식 보안 권고 **`PSA-2026-00144-1`**을 게시하고, SPICE·VNC 가상 콘솔을 담당하는 **`spiceterm`**과 **`vncterm`**의 다중 취약점을 수정했다.[5] 해당 취약점을 통해 **콘솔 접근 권한이 있는 인증된 공격자가 호스트에서 root 권한으로 임의 코드를 실행**할 수 있었다.[5] 반면 **`xterm.js` 기반 콘솔은 영향을 받지 않았다**.[5] 취약점은 **John JEAN (Wargan)**이 발견해 비공개 제보했으며, 권고문에는 **`CVE-2026-157310`**, **`CVE-2026-157311`**, **`CVE-2026-157312`**, **`CVE-2026-157313`**, **`CVE-2026-157866`** 5건이 묶여 있다.[5]

| 항목 | 내용 |
| --- | --- |
| **공식 보안 권고** | `PSA-2026-00144-1` (2026년 12월 22일) [5] |
| **핵심 식별자** | **`CVE-2026-157312`** (3.4.3 미만 `spiceterm`의 힙·정수 오버플로, CNA: VulnCheck) [7][8] |
| **심각도 평가** | **CVSS v3.1: 9.9 (Critical)**, **CVSS v4.0: 9.4 (Critical)** (VulnCheck 부여, NVD 화면 상태: `Awaiting Enrichment`) [7] |
| **영향 범위** | Proxmox VE 9.3 이하, SPICE(`spiceterm <= 3.4.2`)·VNC(`vncterm <= 1.9.2`) 콘솔 해당, **`xterm.js` 기반 콘솔 비영향** [5][9] |
| **수정 버전** | **`spiceterm >= 3.4.3`**, **`vncterm >= 1.9.3`** [5][6] |
| **실제 악용 여부** | **2026년 12월 25일 기준** 확인된 보고 없음, CISA 악용 취약점(KEV) 목록 미등재 [10] |

공식 `spiceterm` Git 저장소 기록상 `3.4.3` 버전은 2026년 12월 22일 단말 크기 제한(clamp), `vdagent` 청크·메시지 크기 검증, 커서 백업 메모리 보정, 인증 요청 경계 처리 등을 포함해 배포됐다.[6] 발견자 **John Jean (Wargan)**의 권고문은 영향 범위를 **Proxmox VE 9.3 이하**(`spiceterm <= 3.4.2`, `vncterm <= 1.9.2`)로 명시하며 컨테이너의 **`VM.Console`** 권한(내장 `LibVNCServer` 문제는 직렬 디스플레이 VM의 콘솔 권한 또는 `PVEVMAdmin`)이 필요하다고 적었다.[9] 보안 업체 **StepSecurity** 블로그는 **Proxmox VE 8**이 2026년 8월 지원 종료(EOL)됐으며 **2026년 12월 24일 기준** `pve-no-subscription` 저장소에서 수정 패키지가 확인되지 않았고, **2026년 12월 25일 기준** 야생 악용 보고는 확인되지 않았다고 전했다.[10]

운영자는 각 노드에서 `dpkg-query -W spiceterm vncterm`으로 설치 버전을 확인한 뒤 `apt update && apt install --only-upgrade spiceterm vncterm`으로 패치할 수 있으며(StepSecurity는 이 두 패키지 갱신 시 호스트 재부팅이나 게스트 중단이 필요 없다고 안내), 즉시 패치가 어려운 환경에서는 `VM.Console` 권한을 제한한다.[5][10] 한편 하루 뒤인 **2026년 12월 23일** 프록스목스는 별도 권고 **`PSA-2026-00148-1`**(`CVE-2026-137688`)로 `pve-qemu-kvm >= 11.1.3-5`의 QEMU `vhost-net` 취약점을 수정했다.[5]

## 자주 묻는 질문

### 프록스목스 VE(Proxmox VE)는 어떤 소프트웨어인가요?

Proxmox Server Solutions GmbH가 GNU AGPLv3 라이선스로 개발하는 데비안 기반 오픈소스 서버 가상화 관리 플랫폼입니다. KVM 가상머신, LXC 컨테이너, 스토리지, 네트워킹, 고가용성 클러스터링을 단일 웹 UI와 CLI로 통합 관리합니다. [1][2]

### Proxmox VE의 최신 버전과 출시일은 언제인가요?

2026년 11월 25일 출시된 Proxmox VE 9.3입니다. Debian Trixie(13.8)를 기반으로 커널 7.0(7.3 선택), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5 및 Umbrella 21.2.0을 탑재했습니다. [3]

### Proxmox VE 구독 요금은 얼마인가요?

CPU 소켓당 연간(부가세 별도) Community €120, Basic €370, Standard €550, Premium €1,100입니다. Premium 24/7 지원은 2026년 10월 19일부터 제공되며 Standard 24/7 지원은 2026년 말까지 적용될 예정입니다. [4]

### PSA-2026-00144-1과 CVE-2026-157312는 어떤 콘솔에 영향을 주나요?

spiceterm(3.4.3 미만)과 vncterm(1.9.3 미만)이 제공하는 SPICE·VNC 콘솔에 영향을 주며 인증된 콘솔 사용자가 호스트 root 권한으로 코드를 실행할 수 있게 했습니다. 프록스목스는 xterm.js 기반 콘솔은 영향을 받지 않는다고 명시했습니다. [5]

### CVE-2026-157312 패치 여부 확인과 조치는 어떻게 하나요?

dpkg-query -W spiceterm vncterm으로 spiceterm 3.4.3 이상과 vncterm 1.9.3 이상 여부를 확인하고 apt update && apt install --only-upgrade spiceterm vncterm으로 업데이트합니다. 즉시 적용이 어려우면 VM.Console 권한을 제한합니다. 야생 악용은 확인되지 않았습니다. [5][10]

### Proxmox VE 8에도 CVE-2026-157312 수정 패키지가 제공됐나요?

StepSecurity에 따르면 Proxmox VE 8은 2026년 8월 지원이 종료됐고 2026년 12월 24일 기준 pve-no-subscription 저장소에서 수정 패키지가 확인되지 않았습니다. [10]

## 인용 문장

- 프록스목스 VE는 Proxmox Server Solutions GmbH가 개발하는 GNU AGPLv3 라이선스 오픈소스 KVM·LXC 가상화 플랫폼이다. [1][2]
- Proxmox VE 9.3은 2026년 11월 25일 Debian Trixie(13.8), 커널 7.0(7.3 선택), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2.5/Umbrella 21.2.0 기반으로 출시되었다. [3]
- 연간 구독 요금은 CPU 소켓당 Community €120, Basic €370, Standard €550, Premium €1,100(부가세 별도)이며 Premium 24/7 지원은 2026년 10월 19일부터 적용된다. [4]
- 공식 권고 PSA-2026-00144-1(2026-12-22)은 John JEAN (Wargan)이 제보한 CVE 5건(CVE-2026-157310~157313, CVE-2026-157866)을 spiceterm >= 3.4.3 및 vncterm >= 1.9.3에서 수정했다. [5]
- 프록스목스는 xterm.js 기반 콘솔이 PSA-2026-00144-1의 영향을 받지 않았다고 명시했다. [5]
- NVD·MITRE 기록에서 CVE-2026-157312(VulnCheck 부여)는 CVSS v3.1 9.9(Critical), CVSS v4.0 9.4(Critical)로 등재되었고 NVD 화면 상태는 Awaiting Enrichment다. [7][8]
- 발견자 John Jean (Wargan)의 권고문은 영향 범위를 Proxmox VE 9.3 이하(spiceterm <= 3.4.2, vncterm <= 1.9.2)로 명시하며 컨테이너의 VM.Console 권한(내장 LibVNCServer 문제는 직렬 디스플레이 VM 콘솔 권한 또는 PVEVMAdmin)이 필요하다고 적었다. [9]
- StepSecurity는 2026년 12월 24일 기준 지원 종료된 Proxmox VE 8의 수정 패키지를 pve-no-subscription 저장소에서 찾지 못했고, 2026년 12월 25일 기준 야생 악용 보고 없음(CISA KEV 미등재)을 확인했다. [10]
- 별도 권고 PSA-2026-00148-1(2026-12-23)은 CVE-2026-137688을 pve-qemu-kvm >= 11.1.3-5에서 수정했다. [5]

## 연표

- 2026-10-19: 기존 가입자를 포함한 Proxmox Premium 24/7 지원이 시작되었다. [4]
- 2026-11-25: Debian Trixie(13.8)·커널 7.0·QEMU 11.1·LXC 7.0·ZFS 2.4와 공유 LVM/멀티패스 안내형 설정을 탑재한 Proxmox VE 9.3이 출시되었다. [3]
- 2026-12-17: 보안 연구자 John JEAN (Wargan)이 CVE-2026-157312를 프록스목스에 비공개 제보했다. [9][10]
- 2026-12-22: 프록스목스가 PSA-2026-00144-1과 spiceterm 3.4.3·vncterm 1.9.3을 배포했고 VulnCheck이 CVE-2026-157312(CVSS 3.1 9.9 / v4.0 9.4)를 공개했다. [5][6][7][8]
- 2026-12-23: 프록스목스가 별도 권고 PSA-2026-00148-1(CVE-2026-137688, pve-qemu-kvm >= 11.1.3-5 수정)을 게시했다. [5]
- 2026-12-24: StepSecurity가 분석 글을 공개하며 2026년 12월 24일 기준 EOL된 Proxmox VE 8 수정 패키지가 pve-no-subscription에서 확인되지 않았다고 적었다. [10]
- 2026-12-25: StepSecurity가 2026년 12월 25일 기준 야생 악용 보고가 없고 CISA 악용 취약점(KEV) 목록에도 없다고 적었다. [10]

## 출처

1. Proxmox Virtual Environment - Overview. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/overview (확인일 2026-12-27; tier 3: official site)
2. Proxmox VE Wiki - Main Page. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Main_Page (확인일 2026-12-27; tier 3: official site)
3. Roadmap - Proxmox VE Wiki. Proxmox Server Solutions GmbH. https://pve.proxmox.com/wiki/Roadmap (확인일 2026-12-27; tier 3: official site)
4. Pricing for Subscription Plans - Proxmox Virtual Environment. Proxmox Server Solutions GmbH. https://www.proxmox.com/en/products/proxmox-virtual-environment/pricing (확인일 2026-12-27; tier 3: official site)
5. Proxmox Virtual Environment - Security Advisories (Page 7: PSA-2026-00144-1, PSA-2026-00148-1). Proxmox Community Forum (Proxmox Staff). 게시일 2026-12-22. https://forum.proxmox.com/threads/proxmox-virtual-environment-security-advisories.149331/page-7 (확인일 2026-12-27; tier 3: official site)
6. spiceterm.git - summary. Proxmox Git. https://git.proxmox.com/?p=spiceterm.git;a=summary (확인일 2026-12-27; tier 3: official site)
7. NVD - CVE-2026-157312. National Vulnerability Database (NIST). 게시일 2026-12-22. https://nvd.nist.gov/vuln/detail/CVE-2026-157312 (확인일 2026-12-27; tier 1: government or public registry)
8. MITRE CVE record: CVE-2026-157312. CVE Program / MITRE (CNA: VulnCheck). 게시일 2026-12-22. https://cveawg.mitre.org/api/cve/CVE-2026-157312 (확인일 2026-12-27; tier 2: academic or news)
9. Proxmox VE <= 9.3: hypervisor takeover from a container or VM console. John Jean (Wargan). 게시일 2026-12-22. https://johnjean.io/advisories/proxmox-ve-hypervisor-takeover-from-console/ (확인일 2026-12-27; tier 3: official site)
10. Proxmox VE CVE-2026-157312: Console Flaw Lets Container Users Run Commands as Root on the Host. StepSecurity. 게시일 2026-12-24. https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root (확인일 2026-12-27; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "프록스목스 VE (Proxmox Virtual Environment)." 버전 124633fa, 2026-12-27. https://mimirwiki.com/ko/wiki/proxmox-ve
---

Canonical page: [https://mimirwiki.com/ko/wiki/proxmox-ve](https://mimirwiki.com/ko/wiki/proxmox-ve)
