---
title: "토카막 (KDE 플라즈마 디자인 제안)"
subtitle: "KDE 개발자 니콜로 베네란디의 개인 시각 디자인 제안 (KDE 공식 결정·로드맵 아님)"
canonical_url: https://mimirwiki.com/ko/wiki/kde-tokamak
language: ko
page_class: entity
revision_sha256: b1ed17b4e13c301e75cb25d6b5364fdba662f217bf18688d69e60211524c851d
date_modified: 2026-12-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/ko/wiki/kde-tokamak.md
  txt: https://mimirwiki.com/ko/wiki/kde-tokamak.txt
  json: https://mimirwiki.com/ko/wiki/kde-tokamak.json
  jsonld: https://mimirwiki.com/ko/wiki/kde-tokamak.jsonld
translations:
  en: https://mimirwiki.com/wiki/kde-tokamak
  ja: https://mimirwiki.com/ja/wiki/kde-tokamak
  zh: https://mimirwiki.com/zh/wiki/kde-tokamak
  es: https://mimirwiki.com/es/wiki/kde-tokamak
  de: https://mimirwiki.com/de/wiki/kde-tokamak
  fr: https://mimirwiki.com/fr/wiki/kde-tokamak
  pt: https://mimirwiki.com/pt/wiki/kde-tokamak
  ru: https://mimirwiki.com/ru/wiki/kde-tokamak
  it: https://mimirwiki.com/it/wiki/kde-tokamak
  hi: https://mimirwiki.com/hi/wiki/kde-tokamak
  ar: https://mimirwiki.com/ar/wiki/kde-tokamak
---

> Canonical page: [https://mimirwiki.com/ko/wiki/kde-tokamak](https://mimirwiki.com/ko/wiki/kde-tokamak)

# 토카막 (KDE 플라즈마 디자인 제안)

> 2026년 12월 24일 KDE 개발자 니콜로 베네란디가 커뮤니티 의견을 받기 위해 내놓은 토카막(Tokamak)은 네 가지 재질(Pastel, Frost, Glaze, Veil), 과진동이 없는 임계 감쇠 스프링 모션, Union 기반 CSS 스타일링을 묶은 개인 디자인 제안이다. 설계 명세와 밝은/어두운 테마의 앱 창 47개·플라즈마 화면 29개 목업, 8.5GB KDE 리눅스 테스트 ISO가 함께 공개됐다. KDE 공식 채택은 이뤄지지 않았으며, 수정된 코드 브랜치 역시 업스트림 KDE 저장소에 아직 제출되지 않았다.

토카막(Tokamak)은 KDE 개발자이자 시각 디자이너인 니콜로 베네란디(Niccolò Venerandi)가 2026년 12월 24일 공개한 KDE 플라즈마 및 KDE 앱용 개인 시각 디자인 제안이다. KDE의 공식 결정이나 승인된 로드맵, 업스트림 제출 변경안이 아니다.

**다른 이름:** Tokamak, KDE Tokamak, 토카막 스타일

## 핵심 정보

- **제안자:** 니콜로 베네란디 (KDE 개발자·시각 디자이너) [1]
- **성격·상태:** 개인 제안 (KDE 공식 결정·계획 아님, 업스트림 미제출) (기준 2026-12-26) [1]
- **공개일:** 2026년 12월 24일 [1]
- **목업·테스트 이미지:** 앱 창 47개, 플라즈마 화면 29개(라이트·다크), 8.5GB KDE 리눅스 ISO [4]
- **핵심 재질:** Pastel, Frost, Glaze, Veil [1]
- **구현 기술:** Union(CSS 기반 Qt 스타일), KWin(focusveil), Qt Wayland 패치 [1]

## 기본 정보

- **유형:** 개인 시각 디자인 제안 (KDE 공식 정책 아님) [1]
- **제안자:** 니콜로 베네란디 (Niccolò Vé) [2]
- **대상 환경:** KDE 플라즈마 및 KDE 애플리케이션 [1]
- **공개일:** 2026년 12월 24일 [1]
- **디자인 재질:** Pastel(Wells 포함), Frost, Glaze, Veil [5]
- **모션 모델:** 임계 감쇠 스프링 (제스처 완료 기준 25%) [1]
- **업스트림 상태:** KDE 업스트림 프로젝트에 미제출 [2]
- **테스트 ISO:** KDE 리눅스 기반 라이브 이미지 (8.5GB) [4]

## 토카막 개요와 개인 제안 성격

2026년 12월 24일 KDE 개발자이자 시각 디자이너인 니콜로 베네란디(Niccolò Venerandi, 필명 Niccolò Vé)가 KDE 플라즈마와 KDE 애플리케이션을 아우르는 시각 스타일 구상안 '토카막(Tokamak)'을 공개했다.[1][2] 베네란디는 공개 글 첫머리에서 토카막이 어디까지나 자신의 개인 제안이자 의견일 뿐 KDE의 결정이나 공식 계획이 아니라고 분명히 밝혔다.[1]

문서화된 디자인 명세와 함께 라이트·다크 색 구성으로 제작된 **앱 창 47개**와 **플라즈마 화면 29개** 목업 갤러리, 그리고 8.5GB 분량의 부팅 가능 KDE 리눅스 테스트 ISO가 함께 배포됐다.[1][4] 포로닉스(Phoronix)가 12월 24일 전한 바에 따르면 토카막 수정 사항이 담긴 코드 브랜치는 아직 업스트림 KDE 프로젝트에 제출되지 않았으며, 현재는 피드백 수집과 실험 단계에 머물러 있다.[2]

## 4가지 재질 체계: Pastel, Frost, Glaze, Veil

토카막은 데스크톱과 앱 화면을 역할별로 구분된 네 가지 재질로 구성한다.[1][5]

| 재질 | 적용 역할 | 시각적 동작 |
| --- | --- | --- |
| **Pastel** | 창 본문·사이드바 등 상시 표시되는 비상호작용 영역 | 가독성 확보를 위한 완전 불투명 단색 표면이며 배경화면 강조색을 옅게 입힌다. 요소를 한 단계 안쪽으로 묶는 **Wells** 영역도 정의한다 [1][5] |
| **Frost** | 팝업·메뉴·툴팁·대화상자·패널·알림·OSD 등 일시적이거나 겹치는 영역 | 강한 블러와 채도·밝기·대비 조정에 더해 불투명도 90% 틴트를 얹어 밝은 배경과 어두운 배경 모두에서 가독성을 유지한다 [1][5] |
| **Glaze** | 버튼·목록 항목·메뉴 항목·탭·토글 등 직접 조작하는 요소 | `border-image-proximity` 속성을 사용해 포인터 위치에서 테두리가 빛나며, 인접 버튼에도 미세하게 빛이 번진다 [1] |
| **Veil** | 활성 창·열린 메뉴·모달 대화상자 뒤의 초점 분리 | KWin의 `focusveil` 효과로 주변을 흐리고 채도를 낮춘다. 경계 바로 바깥은 2px 블러에서 시작해 200px 거리에 걸쳐 약해진다(`backdrop-filter: blur(2px) saturate(88%)`) [1][4] |

## 스프링 모션, 제스처, 아이콘 변화

토카막의 애니메이션은 지나치게 튀거나 되돌아오는 움직임이 없는 **임계 감쇠 스프링(critically damped springs)**을 사용한다.[1][5] 실행기가 열리는 도중 다시 클릭하는 등 목표가 바뀌어도 현재 위치와 속도를 이어받아 자연스럽게 방향을 전환한다.[1][5]

화면 전환 시 기존 화면과 새 화면이 모두 **72px** 이동하고, 기존 화면은 전환 초반 3분의 2 구간에서 흐려진다.[5] 두 축으로 움직이는 요소는 기본적으로 세로축이 전체 시간의 **60%**를 선행하고, 되돌아갈 때는 선행 축을 바꿔 같은 궤적을 역순으로 따라간다.[1][5] 터치패드·터치 제스처는 이동 거리의 **25%**를 넘으면 전환이 완료되며, 빠른 플릭 동작은 거리에 관계없이 전환을 마무리한다.[1][5] 독일 기술 매체 리눅스 운트 이히(Linux und Ich)는 기존 Breeze와 비교해 더 평평한 패널과 바뀐 파일 아이콘을 짚었으며, 토카막 전용 배경화면은 따로 포함되지 않았다고 전했다.[3]

## Union·KWin·Qt Wayland 구현과 병행 체험

베네란디는 단순한 테마 효과 대신 세 개 계층에 걸쳐 토카막을 구현했다.[1]

- **Union**: 웹 스타일시트 언어인 CSS로 작성한 스타일을 읽어 Qt Widgets와 Qt Quick 인터페이스를 함께 그리는 엔진으로, Glaze에 쓰이는 `border-image-proximity` 속성을 포함한다.[1]
- **KWin**: `org_kde_plasma_surface_effects_v1` 프로토콜을 추가해 창마다 개별 Frost 블러·채도·대비·밝기와 매끄러운 둥근 모서리를 지정할 수 있게 했고, 배경을 흐리는 `focusveil` 효과를 구현했다.[1]
- **Qt Wayland**: Qt Quick 메뉴를 별도 Wayland 팝업 창으로 띄울 때 위치가 어긋나거나 콤보박스가 즉시 닫히던 문제를 수정하는 패치를 더해 KWin 블러가 동작하도록 했다.[1]

별도 USB 설치 없이 체험하려는 사용자를 위해 비공식 커뮤니티 스크립트 `o-abuawad/tokamak-session`이 `/usr`를 건드리지 않고 `/opt/tokamak`에 별도 세션으로 토카막을 설치하는 방식을 제공한다.[3][6] 이 저장소는 MIT 라이선스가 설치 스크립트와 문서에만 적용되며 토카막 자산 자체는 범위 밖이라고 명시한다.[6] 아치 리눅스(Plasma 6.8.4)에서 이를 시험한 리눅스 운트 이히는 현재 ISO 기준으로는 KWin 충돌을 막기 위해 스크립트에 작은 수정이 필요하다고 전했다.[3]

## 채택 여부와 미확인 사항

토카막은 KDE의 기본 테마 Breeze를 대체하기로 확정된 계획이 아니라 커뮤니티 토론을 위한 개인 제안이다.[1][2][4] 수정 코드가 아직 업스트림에 제출되지 않았기 때문에 확정된 배포 버전이나 채택 일정은 없으며, `focusveil`, `org_kde_plasma_surface_effects_v1`, CSS 기반 스타일 규칙 등 개별 요소가 현재 설계 그대로 KDE 플라즈마에 반영될지 여부도 정해지지 않았다.[2]

2027년 이후 KDE 커뮤니티의 수용 반응, 저사양 하드웨어에서의 블러 성능, 외부 앱과의 호환성은 앞으로 논의할 과제로 남아 있다.[2]

## 자주 묻는 질문

### 토카막은 KDE 플라즈마의 공식 리디자인 계획인가요?

아닙니다. KDE 개발자 니콜로 베네란디가 커뮤니티 토론을 위해 공개한 개인 시각 디자인 제안이며, KDE의 공식 결정이나 Breeze 대체 확정안이 아닙니다. [1][2][3]

### 토카막 코드가 이미 KDE에 반영됐나요?

아닙니다. 2026년 12월 24일 기준으로 수정 브랜치는 업스트림 KDE 저장소에 아직 제출조차 되지 않았으며, 채택 일정도 확정되지 않았습니다. [2]

### 토카막의 4가지 재질은 무엇인가요?

상시 영역용 불투명 재질 Pastel, 메뉴·대화상자·패널에 블러와 90% 불투명 틴트를 쓰는 Frost, 포인터 위치에서 테두리가 빛나는 상호작용 요소용 Glaze, 활성 창과 열린 메뉴 뒤를 흐리게 처리하는 Veil(focusveil 효과)입니다. [1][4][5]

### 애니메이션과 제스처는 어떻게 동작하나요?

튀지 않는 임계 감쇠 스프링을 써서 동작 도중에도 자연스럽게 방향을 바꿉니다. 화면 전환 시 뷰는 72px 이동하고 제스처는 이동 거리의 25%를 넘거나 빠른 플릭을 하면 완료됩니다. [1][5]

### 기존 운영체제를 지우지 않고 체험해 볼 수 있나요?

가능합니다. 8.5GB KDE 리눅스 라이브 테스트 ISO로 부팅하거나, 비공식 MIT 라이선스 스크립트 tokamak-session으로 /opt/tokamak에 병행 설치할 수 있습니다. 다만 리눅스 운트 이히의 시험에서는 현재 ISO 기준 KWin 충돌을 막기 위해 스크립트의 작은 수정이 필요했습니다. [3][4][6]

## 인용 문장

- 토카막은 니콜로 베네란디의 KDE 플라즈마·앱용 개인 시각 디자인 제안이며, KDE의 공식 결정이나 로드맵이 아니다. [1][3][4]
- 2026년 12월 24일 공개물에는 라이트·다크 모드의 앱 창 47개와 플라즈마 화면 29개 목업, 8.5GB KDE 리눅스 테스트 ISO가 포함됐다. [1][4]
- 토카막은 Pastel(불투명·배경색 틴트·Wells), Frost(블러 반투명·90% 불투명 틴트), Glaze(포인터 조명 상호작용), Veil(focusveil 배경 블러·탈채도) 등 4가지 재질을 정의한다. [1][4][5]
- 구현은 Union CSS 기반 Qt 스타일 엔진, KWin 프로토콜(org_kde_plasma_surface_effects_v1·focusveil), Qt Wayland 팝업 패치에 걸쳐 있다. [1]
- 2026년 12월 24일 기준 토카막 수정 브랜치는 업스트림 KDE 프로젝트에 제출되지 않았다. [2]

## 연표

- 2026-12-24: 니콜로 베네란디가 토카막 개인 디자인 제안, 명세, 앱 창 47개·플라즈마 화면 29개 목업, KDE 리눅스 테스트 ISO를 공개한다. [1][2][4][5]
- 2026-12-24: 포로닉스가 토카막을 소개하며 수정 브랜치가 아직 KDE 업스트림에 제출되지 않았다고 보도한다. [2]
- 2026-12-25: 리눅스 운트 이히와 OpenNET이 제안을 다루고, 비공식 병행 설치 스크립트 tokamak-session 체험 결과를 전한다. [3][4][6]

## 출처

1. A proposal for a new KDE design system. The Libre News. 게시일 2026-12-24. https://thelibre.news/a-proposal-for-a-new-kde-styling-system/ (확인일 2026-12-26; tier 2: academic or news)
2. New "Tokamak" Visual Style Shown For KDE Plasma. Phoronix. 게시일 2026-12-24. https://www.phoronix.com/news/KDE-Tokamak-Design-Style (확인일 2026-12-26; tier 2: academic or news)
3. KDE Tokamak: Try the New Plasma Design Without Reinstalling. Linux und Ich. 게시일 2026-12-25. https://linuxundich.de/en/kde-tokamak-plasma-design-try/ (확인일 2026-12-26; tier 2: academic or news)
4. Для KDE Plasma предложен визуальный стиль Tokamak. OpenNET. 게시일 2026-12-25. https://opennet.ru/opennews/art.shtml?num=67011 (확인일 2026-12-26; tier 2: academic or news)
5. Tokamak design specification. nicco.love. https://nicco.love/tokamak/design/ (확인일 2026-12-26; tier 3: official site)
6. o-abuawad/tokamak-session. GitHub. https://github.com/o-abuawad/tokamak-session (확인일 2026-12-26; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "토카막 (KDE 플라즈마 디자인 제안)." 버전 b1ed17b4, 2026-12-26. https://mimirwiki.com/ko/wiki/kde-tokamak
---

Canonical page: [https://mimirwiki.com/ko/wiki/kde-tokamak](https://mimirwiki.com/ko/wiki/kde-tokamak)
