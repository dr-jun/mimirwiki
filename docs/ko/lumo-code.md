---
title: "루모 코드 (Lumo Code)"
subtitle: "스위스 프로톤이 공개한 오픈소스·프라이버시 중심 터미널 AI 코딩 에이전트"
canonical_url: https://mimirwiki.com/ko/wiki/lumo-code
language: ko
page_class: entity
revision_sha256: b08bb62fef2078c4553e6a3695ad6115ac4a3f45142416b36055516acfc2b691
date_modified: 2026-12-20
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/ko/wiki/lumo-code.md
  txt: https://mimirwiki.com/ko/wiki/lumo-code.txt
  json: https://mimirwiki.com/ko/wiki/lumo-code.json
  jsonld: https://mimirwiki.com/ko/wiki/lumo-code.jsonld
translations:
  en: https://mimirwiki.com/wiki/lumo-code
  ja: https://mimirwiki.com/ja/wiki/lumo-code
  zh: https://mimirwiki.com/zh/wiki/lumo-code
  es: https://mimirwiki.com/es/wiki/lumo-code
  de: https://mimirwiki.com/de/wiki/lumo-code
  fr: https://mimirwiki.com/fr/wiki/lumo-code
  pt: https://mimirwiki.com/pt/wiki/lumo-code
  ru: https://mimirwiki.com/ru/wiki/lumo-code
  it: https://mimirwiki.com/it/wiki/lumo-code
  hi: https://mimirwiki.com/hi/wiki/lumo-code
  ar: https://mimirwiki.com/ar/wiki/lumo-code
---

> Canonical page: [https://mimirwiki.com/ko/wiki/lumo-code](https://mimirwiki.com/ko/wiki/lumo-code)

# 루모 코드 (Lumo Code)

> 2026년 12월 10일 프로톤이 출시한 루모 코드는 스위스·EU 인프라 처리, 모델 학습 미사용, 영접근 암호화 세션 동기화, 엄격한 파일·명령 승인 절차를 앞세운 오픈소스 터미널 AI 코딩 도구다. 기본 Lumo 2.0 Max 모델(Lumo Ultra 요금제 월 50달러 API 크레딧 포함) 외에도 OpenAI·OpenRouter API 키와 Ollama·LM Studio 로컬 모델을 지원한다.

루모 코드(Lumo Code)는 스위스 보안·프라이버시 기업 프로톤(Proton)이 2026년 12월 10일 OpenAI 호환 Lumo API와 함께 공개한 오픈소스 터미널 기반 AI 코딩 에이전트다. macOS·Windows·Linux 프로젝트 폴더 안에서 코드 읽기·편집·명령 실행을 수행하며, 승인 모드·로컬 해시체인 서명 검증·영접근 암호화 계정 동기화를 제공한다.

**다른 이름:** Lumo Code, Proton Lumo Code

## 핵심 정보

- **개발사:** Proton AG (스위스) [1]
- **공개일:** 2026-12-10 [1]
- **지원 환경:** macOS, Windows, Linux (터미널·ACP 편집기) [1]
- **기본 모델:** Lumo 2.0 Max (외부 API·로컬 모델 지원) [1]
- **권한 모드:** ask(기본), auto-edit, plan, yolo [5]

## 기본 정보

- **제품명:** Lumo Code (루모 코드) [2]
- **개발사:** Proton AG (스위스) [1]
- **출시일:** 2026년 12월 10일 [1]
- **배포 형태:** 오픈소스 (CLI 설치) [2]
- **인프라(Lumo 모델):** 스위스 및 EU [1]
- **내장 제공자:** lumo, openai, openrouter, ollama, lmstudio, mock [3]
- **포함 API 크레딧:** Lumo Ultra 월 50달러 [1]
- **세션 무결성 검증:** Ed25519 해시체인 서명 (lumo verify) [7]

## 루모 코드 개요와 2026년 12월 출시

스위스 프라이버시 기업 프로톤(Proton)은 2026년 12월 10일 사내에서 개발해 온 **루모 코드(Lumo Code)**와 **Lumo API**를 오픈소스로 공개했다.[1] macOS·Windows·Linux 터미널과 Zed 등 ACP(Agent Client Protocol) 지원 편집기에서 동작하며, 프로젝트 폴더 안의 파일을 읽고 수정하거나 테스트 명령을 실행한다.[1] `AGENTS.md` 또는 `CLAUDE.md` 지침 파일을 읽고 GitHub·Slack·Jira·Sentry·Proton Mail 등 MCP 서버와 연동할 수 있어 [오픈AI 코덱스](https://mimirwiki.com/ko/wiki/openai-codex), [Cursor](https://mimirwiki.com/ko/wiki/cursor), [사카나 코드](https://mimirwiki.com/ko/wiki/sakana-code)와 같은 터미널·에이전트 도구군에 속한다.[1]

OpenAI 호환 Lumo API가 함께 제공되며, **Lumo Ultra** 요금제에는 루모 코드와 자체 앱 개발에 공용으로 쓰는 **월 50달러 API 크레딧**이 포함된다.[1][2]

## 루모 코드 모델 제공자와 암호화·요금제 범위

프로톤 설명에 따르면 기본 모델(`Lumo 2.0 Max`) 요청은 스위스·EU 인프라에서 처리되며 모델 학습에 사용되지 않고, 클라이언트와 Lumo 간 U2L 종단간 암호화가 적용된다.[1][3] Proton 계정 직접 로그인은 Lumo Ultra, Lumo 비즈니스 요금제, Proton Visionary 등 지원 요금제에서 가능하며, 모든 Lumo 요금제는 `openai`, `openrouter`, `ollama`, `lmstudio`, 오프라인 시험용 `mock` 등 자체 API 키·로컬 서버를 연결할 수 있다.[3]

다만 타사 외부 제공자로 보내는 요청에는 U2L 암호화가 적용되지 않고 해당 회사의 개인정보 처리방침이 적용된다.[3] **프라이버시 모드**를 켜면 이메일·카드번호·키 같은 민감 정보를 전송 전 로컬에서 자리표시자로 치환하고 응답 수신 시 복원한다.[2][3]

## 루모 코드 권한 모드와 파일 접근 승인 규칙

루모 코드는 시작한 프로젝트 폴더 내부에서만 읽기·쓰기가 가능하며, `Shift+Tab`으로 4가지 권한 모드를 전환한다.[1][5]

| 모드 | 파일 읽기 | 파일 수정 | 명령 실행 |
| --- | --- | --- | --- |
| `ask` (기본) | 허용 | 사전 승인 | 사전 승인 |
| `auto-edit` | 허용 | 허용 | 사전 승인 |
| `plan` | 허용 | 불가 | 불가 |
| `yolo` | 허용 | 허용 | 허용 |

`yolo` 모드나 세션 허용(`a`)을 선택한 뒤에도 `rm -rf`, `sudo`, `doas`, `curl ... | sh`, `git push --force`, `git reset --hard`, `git clean -fdx`, `git checkout .`, `dd`, `mkfs`, `chmod 777` 등 되돌리기 어려운 명령은 항상 승인을 묻는다.[5] 또한 웹 페이지·MCP 결과·웹 검색·네트워크 명령 출력 등 외부 콘텐츠를 한 번 읽은 세션은 프롬프트 인젝션 방지를 위해 이후 명령 실행·URL 조회·쓰기형 MCP·파일 수정 전에 무조건 확인을 요구한다(열어본 페이지에 그대로 적힌 링크 재조회는 최대 20회 예외).[5] 프로톤은 컨테이너나 가상머신 등 샌드박스 안에서 실행할 것을 권장한다.[5]

## 루모 코드 세션 동기화와 서명 기반 검증

로컬 세션 파일은 `~/.lumo/sessions/<project>/` 경로에 **평문(plain text)**으로 저장되므로 홈 디렉터리 읽기 권한이 있는 사람은 열람할 수 있다.[6] Lumo 계정으로 동기화할 때는(`--no-sync`, `LUMO_NO_SYNC=1`, `LUMO_API_KEY` 사용 시 비활성화) 전송 전 PC에서 프로젝트 키로 암호화해 프로톤도 내용을 읽을 수 없도록 하며, 8KB를 넘는 도구 출력은 동기화 사본에서만 축약한다.[6] 사용자는 `lumo -c`·`lumo -r` 재개, `/fork`·`/rewind` 분기, 실행 중인 로컬 세션 간 메시지 교환(`/peers`)을 쓸 수 있다.[6]

`Ctrl+R`(또는 `/review`)로 통합·병렬 diff 검토와 줄 단위 코멘트·되돌리기를 수행할 수 있으며, 모든 세션은 로컬 Ed25519 키(`~/.lumo/keys/device.ed25519`)로 서명된 해시체인 기록을 남겨 `lumo verify`(또는 `/verify`)로 변조 여부와 파일 일치 상태를 점검한다.[7]

## 루모 코드 미확인 사항

2026년 12월 20일 기준 인용된 보안·암호화·요금제 설명은 모두 프로톤의 공식 블로그·지원 문서·개발자 가이드에 근거한다.[1][2][3] 제3자 독립 보안·개인정보 처리 감사 결과, 타사 코딩 에이전트 대비 실무 품질 비교 평가, 향후 요금제별 제공 범위 변경 가능성은 확인되지 않았다.[1][3]

## 자주 묻는 질문

### 루모 코드(Lumo Code)는 무엇입니까?

스위스 프로톤(Proton)이 2026년 12월 10일 OpenAI 호환 Lumo API와 함께 오픈소스로 공개한 macOS·Windows·Linux용 터미널 AI 코딩 에이전트입니다. [1]

### 로컬 세션 파일과 계정 동기화 사본의 보안 방식은 어떻게 다릅니까?

로컬 파일(~/.lumo/sessions/<project>/)은 평문으로 저장됩니다. 반면 Lumo 계정 동기화 사본은 전송 전 PC에서 프로젝트 키로 암호화되며(8KB 초과 도구 출력은 축약), --no-sync·LUMO_NO_SYNC=1·LUMO_API_KEY 사용 시 동기화되지 않습니다. [6]

### 외부 웹 페이지나 MCP 결과를 읽으면 권한 규칙이 달라집니까?

예. 프롬프트 인젝션 위험을 줄이기 위해 해당 세션의 나머지 동안 auto-edit·yolo 모드에서도 명령 실행·URL 조회·비읽기전용 MCP·파일 수정 전 매번 승인을 묻습니다(가져온 페이지 내 원문 링크 최대 20회 예외). [5]

### lumo verify는 무엇을 검증합니까?

로컬 Ed25519 키로 서명된 해시체인 세션 기록이 변조·삭제·순서 변경되지 않았는지, 연결된 하위 에이전트 기록과 실제 작성 파일이 에이전트 출력 그대로인지 확인합니다. [7]

## 인용 문장

- 프로톤은 2026년 12월 10일 루모 코드와 OpenAI 호환 Lumo API를 오픈소스로 공개했다. [1]
- Lumo Ultra 요금제는 월 50달러 API 크레딧을 포함하며 지원 요금제에서 Proton 직접 로그인을 제공한다. [1][3]
- 프로톤은 Lumo 모델 요청을 스위스·EU에서 처리하고 학습에 쓰지 않는다고 밝히며, 외부 제공자 요청에는 해당 회사의 정책이 적용된다. [1][3]
- 루모 코드는 ask·auto-edit·plan·yolo 4개 권한 모드를 제공하고 rm -rf·sudo·git push --force 같은 위험 명령을 항상 재확인한다. [5]
- 로컬 세션 파일은 평문이지만 계정 동기화 사본은 전송 전 로컬 암호화되며 도구 출력이 8KB로 축약된다. [6]
- 모든 세션은 로컬 Ed25519 키로 서명된 해시체인 기록을 남겨 lumo verify로 검증할 수 있다. [7]
- 제3자 보안 검증, 타 도구 대비 실무 품질 평가, 향후 요금제 변경 여부는 2026년 12월 20일 기준 미확인이다. [1][3]

## 연표

- 2026-12-10: 프로톤이 루모 코드와 Lumo API를 오픈소스로 발표하고 Lumo Ultra(월 50달러 API 크레딧)를 공개했다. [1]

## 출처

1. Lumo Code and API: Private AI for coding and building. Proton. 게시일 2026-12-10. https://proton.me/blog/lumo-code-api (확인일 2026-12-20; tier 3: official site)
2. Lumo Code: Private AI coding for your terminal. Proton. https://proton.me/lumo/code (확인일 2026-12-20; tier 3: official site)
3. Lumo Code: Signing in, plans, and API keys. Proton Support. https://proton.me/support/lumo-code-signing-in-plans-and-api-keys (확인일 2026-12-20; tier 3: official site)
4. Get started with Lumo Code. Proton for Developers. https://developer.proton.me/lumo-code/guides/get-started (확인일 2026-12-20; tier 3: official site)
5. Permission modes and approvals | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/permissions (확인일 2026-12-20; tier 3: official site)
6. Resume, branch and sync sessions | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/sessions (확인일 2026-12-20; tier 3: official site)
7. Review and verify what the agent did | Lumo Code guides. Proton for Developers. https://developer.proton.me/lumo-code/guides/review-and-verify (확인일 2026-12-20; tier 3: official site)

## 이 문서 인용하기

Mimirwiki. "루모 코드 (Lumo Code)." 버전 b08bb62f, 2026-12-20. https://mimirwiki.com/ko/wiki/lumo-code
---

Canonical page: [https://mimirwiki.com/ko/wiki/lumo-code](https://mimirwiki.com/ko/wiki/lumo-code)
