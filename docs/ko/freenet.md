---
title: "프리넷 (Freenet, Freenet 1.0)"
subtitle: "2026년 12월 25일 v1.0.0으로 출시된 Rust 기반 탈중앙화 P2P 웹 플랫폼(구세대 Java Hyphanet과 분리)"
canonical_url: https://mimirwiki.com/ko/wiki/freenet
language: ko
page_class: entity
revision_sha256: 3e98e212ed866764c3189cc8c3bbd79994203b1b64f36af6b071b7369e3456f1
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/ko/wiki/freenet.md
  txt: https://mimirwiki.com/ko/wiki/freenet.txt
  json: https://mimirwiki.com/ko/wiki/freenet.json
  jsonld: https://mimirwiki.com/ko/wiki/freenet.jsonld
translations:
  en: https://mimirwiki.com/wiki/freenet
  ja: https://mimirwiki.com/ja/wiki/freenet
  zh: https://mimirwiki.com/zh/wiki/freenet
  es: https://mimirwiki.com/es/wiki/freenet
  de: https://mimirwiki.com/de/wiki/freenet
  fr: https://mimirwiki.com/fr/wiki/freenet
  pt: https://mimirwiki.com/pt/wiki/freenet
  ru: https://mimirwiki.com/ru/wiki/freenet
  it: https://mimirwiki.com/it/wiki/freenet
  hi: https://mimirwiki.com/hi/wiki/freenet
  ar: https://mimirwiki.com/ar/wiki/freenet
---

> Canonical page: [https://mimirwiki.com/ko/wiki/freenet](https://mimirwiki.com/ko/wiki/freenet)

# 프리넷 (Freenet, Freenet 1.0)

> 2026년 12월 25일 v1.0.0(알파 종료)으로 출시된 Freenet 1.0은 참여자 노드가 대역폭·저장 공간·연산 자원을 조금씩 공유해 중앙 서버 없이 브라우저 접속 앱을 호스팅한다. 대표 생태계 앱은 River(그룹 채팅), Atlas(180개 이상 앱·발행물 디렉터리), Delta, freenet-git, Fora, Freebird, FreeHole 등이다. 구세대 Freenet(Hyphanet)과 달리 새 Rust 아키텍처는 강력한 네트워크 수준 익명성을 보장하지 않는다. river.freenet.org·atlas.freenet.org 웹 게이트웨이는 서버에 키가 암호화 저장된다고 경고하며 완전한 프라이버시를 위해 로컬 노드 설치를 안내한다. 독립 보안 감사와 대규모 성능 벤치마크는 아직 미확인이다.

프리넷(Freenet, 핵심 저장소 freenet/freenet-core)은 이언 클라크(Ian Clarke)가 2026년 12월 25일 정식 출시한 Rust 기반·AGPL 라이선스 탈중앙화 P2P 플랫폼으로, 중앙 서버 없이 실시간 웹 애플리케이션을 구동한다. 코드명 Locutus를 이어받았으며, 1999년 출발한 구세대 Java 기반 익명 데이터 저장소(현 Hyphanet)와는 별개의 시스템이다.

**다른 이름:** Freenet, Freenet 1.0, freenet-core, Locutus

## 핵심 정보

- **최신 릴리스:** v1.0.0 (2026-12-25, 알파 종료) [6]
- **언어·라이선스:** Rust / AGPLv3 (위에서 도는 앱은 AGPL 강제 아님) [1]
- **깃허브 지표:** 스타 3,229개, 포크 205개, 워처 44명 (2026-12-26 기준) (기준 2026-12-26) [5]
- **대표 앱:** River, Atlas(180개 이상), Delta, freenet-git [3]
- **구세대 프로젝트 분리:** 1999년 Java Freenet은 2023년 Hyphanet으로 개칭 [10]
- **지원 플랫폼:** Windows, macOS, Linux, Docker, Nix (모바일 앱 없음) [6]

## 기본 정보

- **창시자·운영:** Ian Clarke (Freenet Project Inc., 501(c)(3) 비영리) [3]
- **핵심 저장소:** github.com/freenet/freenet-core [5]
- **구 코드명:** Locutus (2023년까지) [1]
- **코어 라이선스:** GNU Affero General Public License (AGPLv3) [1]
- **v1.0.0 출시:** 2026년 12월 25일 (15:58 UTC) [6]
- **구세대 대응 프로젝트:** Hyphanet (원조 Java 기반 Freenet) [10]
- **접속 방식:** 웹 브라우저 또는 Freenet API 네이티브 앱 [3]
- **모바일 지원:** 아직 없음 (v1.0.0 기준) [6]

## Freenet 1.0 출시와 서버 없는 P2P 구조

2026년 **12월 25일** 창시자 이언 클라크가 **`Freenet 1.0`**(`freenet/freenet-core` `v1.0.0`) 정식 출시를 발표하며 1년간의 실네트워크 시험을 거친 알파 단계를 마무리했다.[3][6] **Rust**와 **AGPLv3** 라이선스로 재구축된 코어(`freenet-core`, 12월 26일 기준 **스타 3,229개·포크 205개·워처 44명**, 웹 저장소 `freenet/web` 스타 369개)는 단순 정적 파일 저장소가 아니라 탈중앙 연산·앱 플랫폼으로 설계됐다.[1][2][5][7]

노드를 실행하는 모든 참여자가 소량의 대역폭·저장 공간·처리 능력을 공유해 중앙 서버 소유자 없이 앱을 공동 호스팅한다.[3] 사용자는 웹 브라우저나 API 네이티브 앱으로 접속하며, `1.0`은 이미 배포된 컨트랙트·델리게이트 인터페이스의 **하위 호환성 유지**를 약속했다.[3] `v1.0.0`은 **Windows(`freenet.exe`)·macOS(`Freenet.dmg`)·Linux** 설치 및 Docker·Nix 가이드를 제공하며 **모바일 앱은 아직 없다**.[6]

## 주요 앱(River·Atlas·Delta·freenet-git)과 게이트웨이 신뢰 경계

공식 사이트와 출시 글이 소개하는 대표 네트워크 앱은 다음과 같다.[3][4]

- **River**: 중앙 운영사 없이 Signal·WhatsApp과 비슷한 사용성을 지향하는 탈중앙 그룹 채팅.[3][4]
- **Atlas**: **180개 이상**의 앱·블로그·발행물을 색인하는 네트워크 내부 탐색 디렉터리.[3]
- **Delta·freenet-git**: 그 외 포럼·이미지보드(`Fora`), 게임(`FreeChess`, `VoxRedux`), 협업 픽셀 캔버스(`FreePlace`), 암호화 파일 전송(`FreeHole`), 마이크로블로그(`Freebird`), 검색(`clover-search`) 등이 운영 중이다.[3][4]

노드 설치 전 체험용으로 호스팅되는 **`atlas.freenet.org`**와 **`river.freenet.org`** 웹 게이트웨이는 계정 접근 키가 **"이 서버에 암호화 저장되며 완전한 프라이버시를 위해 Freenet을 설치하라"**는 경고를 띄운다(Atlas는 게이트웨이 운영자가 서버 저장 키를 읽을 수 있다고 명시).[6][8][9]

## 구세대 Freenet(현 Hyphanet)과의 명칭·구조 분리

독립 기술 매체 OpenNET과 구세대 프로젝트 공식 사이트는 **Freenet 1.0**과 **Hyphanet**이 역사만 공유하는 별개 시스템임을 분명히 구분한다.[1][10]

| 구분 | Hyphanet (1999년 원조 Freenet) | Freenet 1.0 (구 코드명 Locutus) |
| --- | --- | --- |
| 구현 언어 | Java [1] | Rust (`freenet-core`, AGPLv3) [1][2] |
| 핵심 지향 | 검열 저항 익명 데이터 저장·정적 사이트(Opennet / 지인 간 연결) [1][10] | 실시간 탈중앙 웹 앱·분산 연산 [1][3] |
| 명칭 전환 | 2023년 Hyphanet으로 개칭 [10] | 2023년 Locutus에서 Freenet 명칭 승계 [1][10] |
| 익명성 보장 | 강력한 프라이버시·익명성 보호 [10] | 네트워크 수준 **익명성 미보장** [1] |

## 실험 단계 유의점과 미확인 사항

출시 블로그와 `v1.0.0` 노트는 1.0이 완성품이 아니라 알파 종료 시점이며, **여전히 버그가 있고 여러 면에서 실험적**이어서 더 많은 실사용자 규모에서 라우팅·동기화 문제를 드러내며 보완할 필요가 있다고 명시한다.[3][6] 2026년 12월 26일 기준 **독립 제3자 보안 감사 완료 여부**와 **대규모 네트워크 성능·지연시간 벤치마크**는 확인되지 않았다.[3][6]

## 자주 묻는 질문

### Freenet 1.0은 예전 Freenet(Hyphanet)과 무엇이 다른가요?

서로 다른 코드베이스와 구조입니다. 1999년 출발한 Java 기반 익명 데이터 저장소는 2023년 Hyphanet으로 개칭됐고, Freenet 1.0(구 코드명 Locutus)은 실시간 탈중앙 웹 앱을 위한 Rust 플랫폼으로 네트워크 수준 익명성을 보장하지 않습니다. [1][10]

### 중앙 서버 없이 River 같은 실시간 앱을 어떻게 실행하나요?

Freenet 노드를 띄운 참여자들이 대역폭·저장 공간·연산 능력을 조금씩 나눠 호스팅하는 방식입니다. 1.0 버전은 배포된 컨트랙트·델리게이트 인터페이스의 하위 호환성 유지를 약속했습니다. [3]

### 웹 게이트웨이 체험과 로컬 노드 설치의 프라이버시 차이는 무엇인가요?

river.freenet.org와 atlas.freenet.org 게이트웨이는 접근 키를 게이트웨이 서버에 암호화해 저장하므로 서버 운영자를 신뢰해야 합니다. 완전한 P2P 프라이버시를 원하면 로컬에 Freenet 노드를 설치해야 합니다. [6][8][9]

### River, Atlas, Delta, freenet-git은 각각 무엇인가요?

Freenet 생태계 대표 앱·구성요소입니다. River는 탈중앙 그룹 채팅, Atlas는 180개 이상 앱·발행물을 모은 디렉터리이며 Delta와 freenet-git이 Fora·Freebird·FreeHole 등과 함께 소개됩니다. [3][4]

### Freenet 1.0은 보안 검증이 끝났고 모바일에서도 쓸 수 있나요?

아닙니다. v1.0.0은 Windows·macOS·Linux·Docker·Nix용으로 알파를 종료했을 뿐 모바일 앱은 아직 없으며, 창시자가 버그와 실험적 성격을 명시했고 독립 보안 감사와 대규모 성능 벤치마크도 미확인입니다. [3][6]

## 인용 문장

- Freenet 1.0(freenet/freenet-core v1.0.0)은 2026년 12월 25일 출시된 Rust 기반·AGPLv3 탈중앙 P2P 실시간 앱 플랫폼이다. [1][2][3][6]
- Freenet 1.0(구 코드명 Locutus)은 1999년 Java 기반 원조 Freenet(현 Hyphanet)과 별개이며 강력한 네트워크 수준 익명성을 보장하지 않는다. [1][10]
- 생태계 앱으로 River(그룹 채팅), Atlas(180개 이상 앱·발행물 디렉터리), Delta, freenet-git이 제공되며 브라우저 또는 네이티브 API로 접속한다. [3][4]
- 웹 게이트웨이 river.freenet.org와 atlas.freenet.org는 접근 키가 서버에 암호화 저장된다고 경고하며 완전한 프라이버시를 위해 로컬 노드 설치를 요구한다. [6][8][9]
- 2026년 12월 26일 기준 모바일 앱은 없고 창시자 스스로 실험적·버그 존재를 명시했으며, 독립 보안 감사와 대규모 성능 벤치마크는 미확인이다. [3][6]

## 연표

- 1999: 원조 Freenet 프로젝트가 탈중앙 익명 데이터 저장소로 출범한다. [1][10]
- 2023: 원조 Java 팀은 Hyphanet으로 이름을 바꾸고, Rust 재작성판(코드명 Locutus)이 Freenet 명칭을 사용한다. [1][10]
- 2026-12-25: Ian Clarke가 알파를 마치고 하위 호환성을 약속하는 Freenet 1.0(freenet-core v1.0.0)을 출시한다. [3][6]
- 2026-12-26: OpenNET과 XERJ가 출시를 다루며 freenet-core 깃허브 스타가 3,229개를 기록한다. [1][2][5]

## 출처

1. Freenet 1.0 release news. OpenNET. 게시일 2026-12-26. https://opennet.ru/opennews/art.shtml?num=67019 (확인일 2026-12-26; tier 2: academic or news)
2. Freenet 1.0: Rust peer-to-peer web. XERJ. 게시일 2026-12-26. https://xerj.org/rust/freenet-1-0-rust-p2p-web (확인일 2026-12-26; tier 2: academic or news)
3. Freenet 1.0. Freenet Project Inc.. 게시일 2026-12-25. https://freenet.org/about/news/freenet-1-0/ (확인일 2026-12-26; tier 3: official site)
4. Freenet official homepage. Freenet Project Inc.. https://freenet.org/ (확인일 2026-12-26; tier 3: official site)
5. freenet/freenet-core repository. GitHub. https://github.com/freenet/freenet-core (확인일 2026-12-26; tier 3: official site)
6. freenet-core v1.0.0 release. GitHub. 게시일 2026-12-25. https://github.com/freenet/freenet-core/releases/tag/v1.0.0 (확인일 2026-12-26; tier 3: official site)
7. freenet/web repository. GitHub. https://github.com/freenet/web (확인일 2026-12-26; tier 3: official site)
8. Atlas web gateway (Freenet). Freenet Project Inc.. https://atlas.freenet.org/ (확인일 2026-12-26; tier 3: official site)
9. River web gateway (Freenet). Freenet Project Inc.. https://river.freenet.org/ (확인일 2026-12-26; tier 3: official site)
10. Hyphanet (original Freenet). Hyphanet Project. https://www.hyphanet.org/ (확인일 2026-12-26; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "프리넷 (Freenet, Freenet 1.0)." 버전 3e98e212, 2026-12-26. https://mimirwiki.com/ko/wiki/freenet
---

Canonical page: [https://mimirwiki.com/ko/wiki/freenet](https://mimirwiki.com/ko/wiki/freenet)
