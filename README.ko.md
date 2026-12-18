<p align="center">
  <img src="docs/images/hero-banner.png" alt="Montic — 대본으로 자르는 macOS AI 영상 편집기" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/mindsurf0176/montic-releases/releases/latest/download/Montic-arm64.dmg"><img src="docs/images/download-macos.svg" width="240" alt="macOS용 Montic 다운로드" /></a>
  <br>
  Apple Silicon · macOS 13 이상 · Apple 공증
</p>

<p align="center">
  <a href="https://github.com/mindsurf0176/montic-releases/releases/tag/v0.8.1">v0.8.1</a> · <a href="#download">설치 및 검증</a> · <a href="https://montic.me">montic.me</a> · <a href="README.md">English</a>
</p>

---

# Montic (몬틱) — 대본으로 자르고, 스타일로 통일하고, 에이전트로 자동화하는 macOS 영상 편집기

**Montic**은 로컬 우선(Local-First) macOS AI 영상 편집 스튜디오입니다. 원본 영상을 클라우드에 억지로 올릴 필요 없이 **4K 로컬 편집, 온디바이스 음성 전사, 오프라인 화자 분리, 9:16 쇼츠 리프레임, 워터마크 없는 내보내기를 평생 0 크레딧 무료**로 제공하며, 필요할 때만 **[`EditStyle`](https://github.com/mindsurf0176/editstyle) 편집 규칙**, **앱 내장 Montic MCP**, **투명한 AI 크레딧 게이트웨이**를 결합해 작업 속도를 끌어올립니다.

> 이 저장소는 Developer ID 서명 및 Apple 공증이 완료된 공식 릴리즈 바이너리(`DMG` / `ZIP`)와 무결성 검증 정보를 배포합니다. 소스 코드는 비공개 저장소에서 관리됩니다.

<a id="why-montic"></a>

## 왜 Montic인가

| 강점 | Montic만의 차별점 |
|---|---|
| **로컬 우선 · 0 크레딧 무료** | 타임라인 컷편집, 온디바이스 전사, 오프라인 화자 분리, 720p/4K 프록시 재생, 워터마크 없는 `MP4`·`SRT`·`VTT`·`TXT` 내보내기가 모두 로컬에서 무료로 실행되며 원본 영상이 Mac 밖으로 나가지 않습니다. |
| **이식 가능한 [`EditStyle`](https://github.com/mindsurf0176/editstyle)** | 컷 호흡, 전환, 모션, 자막, 디졸브, BGM 더킹 규칙을 사람이 읽을 수 있는 `EDITSTYLE.md` 한 파일에 담아 다음 영상에도 그대로 재사용하고 AI 에이전트에게 전달합니다. |
| **앱 내장 Montic MCP** | 별도 설치 없이 앱에 로컬 MCP 서버(**파일 → Montic MCP**)가 내장되어 있습니다. Codex·Claude 같은 에이전트가 배치 편집을 제안하면 검토·승인하거나 한 번에 되돌릴 수 있습니다. |
| **실전 숏폼 · 한국어 자막 최적화** | 한국어 어절 줄바꿈 및 이중 자막 병합, 인물 중심 Saliency 자동 크롭·일괄 9:16 쇼츠 생성, B-Roll 베스트 모먼트 인덱싱, 5초 A/B 오디오 비교 미리듣기를 한 편집기에서 지원합니다. |
| **투명한 AI 크레딧 & BYOK** | 클라우드 AI 실행 전 예상 크레딧과 서버 견적을 검증해 불일치 시 중단하고, 생성 실패 시 예약 크레딧을 자동 복구합니다. 월 구독 이월·일회성 충전 분리 관리 및 개인 API 키(BYOK)도 지원합니다. |

<a id="editor-ui"></a>

## 대본 중심 편집 워크스페이스

<p align="center">
  <img src="docs/images/editor-showcase.webp" alt="Montic 스크립트 컷편집, 화자 분리 및 타임라인 화면" width="100%" />
</p>

- **문서처럼 자르는 영상 편집**: 기기 안에서 대사를 받아적고 화자별로 나눈 뒤, 불필요한 문장·무음·추임새를 지우면 타임라인이 즉시 정리되고 스냅샷 실행 취소(`⌘Z`)로 되돌릴 수 있습니다.
- **16:9 본편과 9:16 쇼츠를 한 프로젝트에서**: 표준 화면과 세로 9:16 쇼츠 미리보기를 세이프존 가이드와 함께 즉시 전환하며 작업합니다.
- **원본 프라이버시**: 로컬 편집·렌더링 과정에서는 원본 영상과 프로젝트 파일을 서버에 업로드하지 않습니다.

<a id="editstyle"></a>

## EditStyle v0.3.0 — 한 번 정한 편집 호흡을 다음 영상에도

<p align="center">
  <img src="docs/images/editstyle-timeline.svg" alt="EditStyle 타임라인 계획 — 2초 리액션 컷 확대 및 자막 타이밍" width="100%" />
</p>

Montic은 영상 편집 규칙을 `EDITSTYLE.md` 한 파일로 정의하는 오픈 포맷 [**EditStyle v0.3.0**](https://github.com/mindsurf0176/editstyle)과 네이티브로 연동됩니다.

편집 스타일에서 파일을 선택하거나 재생 가능한 공개 YouTube 링크(최대 1시간)를 입력하면 분석한 스타일이 내 보관함에 저장됩니다. 다른 프로젝트에서 불러와 자막 모양이나 캠코더 효과 등을 적용하세요. 자막 스타일에는 편집 가능한 텍스트 또는 WebVTT가 필요합니다.

자막은 첫 번째 영상에서, 색감은 두 번째 영상에서 가져오는 식으로 12개 항목을 조합할 수 있습니다. 색감은 .cube LUT로 내보낼 수 있습니다. 렌더링한 영상을 선택하면 참조 영상과 비교하고 보정 스타일을 따로 저장할 수 있습니다.

참조 영상 2~10개로 채널 스타일을 만들 수 있습니다. 대표 장면을 최대 세 번 렌더링해 비교하고 스타일 묶음을 공유하세요. 지원되는 영상 출력은 앱을 다시 시작해도 이어갈 수 있습니다.

- **프리셋 11종 기본 제공**: `Shorts Punchy`, `Shorts / Reels`, `Narrated Clean`, `Podcast Clip`, `Tech Review`, `Cinematic Calm`, `Cinematic`, `Vlog Casual`, `Cooking Show`, `Music Video`, `무한상사 리액션`까지 숏폼·인터뷰·브이로그·리액션 스타일을 바로 적용할 수 있습니다.
- **레퍼런스 추출 · 커스텀 저장 · 브랜드 킷**: 레퍼런스 영상에서 스타일 초안을 뽑고, 저장/삭제 CRUD와 **Brand Kits**를 묶어 디졸브·자막·BGM 더킹 톤을 시리즈 전체에 일관되게 유지합니다.
- **사람과 에이전트가 공유하는 규칙**: Montic UI와 외부 AI 에이전트(Montic MCP)가 동일한 `EDITSTYLE.md`를 읽으므로, 매번 프롬프트를 새로 설명하지 않아도 내 편집 호흡대로 결과물이 나옵니다.

<a id="montic-mcp"></a>

## Montic MCP — 앱 내장 에이전트 편집

프로젝트에서 **파일 → Montic MCP → 연결 방법**을 열면 로컬 에이전트 연결 설정을 바로 복사할 수 있으며, MCP 서버와 실행 환경이 macOS 앱 안에 포함되어 있습니다.

1. **컨텍스트 조회**: 외부 에이전트가 자막, 화자 구간, 하이라이트 후보를 읽습니다.
2. **EditStyle 기반 배치 제안**: `EDITSTYLE.md` 규칙과 결합해 컷 편집, 페이드, 번역, `EditStyle` 적용을 한 번에 제안합니다.
3. **검토 · 승인 · 일괄 되돌리기**: 편집안을 확인하고 승인한 뒤 필요하면 한 번에 되돌리고, YouTube·Shorts·Reels용 MP4로 바로 내보냅니다.

> 외부 에이전트에 프로젝트 정보와 자막이 전달될 수 있으므로 신뢰하는 클라이언트만 연결하고, 검토 전용으로 쓸 때는 셸·파일 쓰기 권한을 제한하세요.

<a id="studio-tools"></a>

## 올인원 스튜디오 도구 구성

| 스튜디오 모듈 | 주요 기능 |
|---|---|
| **스크립트 & 발화 정리** | 온디바이스 전사, 오프라인 화자 분리, 무음·추임새 정리, 한국어 어절 줄바꿈 및 이중 자막 병합 |
| **쇼츠 & 자동 리프레임** | 9:16 쇼츠 일괄 생성, 인물 중심 Saliency 자동 크롭, 플랫폼 세이프존 가이드 |
| **스타일 & 브랜드 킷** | `EditStyle v0.3.0` 가져오기/내보내기, 프리셋 11종, 스타일 추출·CRUD, 디졸브·BGM 더킹, Brand Kits |
| **B-Roll 라이브러리** | 다중 프레임 베스트 모먼트(`bestMoments`) 탐색 및 공용 B-Roll 라이브러리 |
| **오디오 & 로컬 보이스** | 5초 A/B 비교 미리듣기 기반 오디오 개선, 로컬 TTS 화자 미리듣기(Supertonic 2) |
| **애니매틱 & 스토리** | 타임라인과 통합된 스토리보드·애니매틱 편집 워크플로우 |

<a id="architecture"></a>

## 아키텍처

```mermaid
flowchart LR
    UI["Montic macOS 스튜디오
스크립트 · 쇼츠 · EditStyle · 브랜드 킷 · B-Roll · 오디오 · 애니매틱"] --> Local["로컬 엔진 (0 크레딧)
온디바이스 전사 · 화자 분리 · 4K 프록시 · MP4/SRT"]
    UI --> Style["EditStyle v0.3.0
이식 가능한 EDITSTYLE.md · 프리셋 11종 · 브랜드 킷"]
    UI --> MCP["Montic MCP (앱 내장 로컬 서버)
대본 조회 · 배치 편집 · 스냅샷 실행 취소"]
    UI --> Gateway["하이브리드 AI 크레딧 게이트웨이
사전 견적 검증 · 실패 복구 · 이월 원장 · BYOK"]

    MCP <--> Agent["외부 AI 에이전트 (Codex · Claude)"]
    Style -.-> MCP
    Gateway --> Cloud["클라우드 이미지 · 영상 생성 공급자"]
```

<a id="download"></a>

## 설치 및 검증

DMG를 열고 Montic을 응용 프로그램 폴더로 드래그하세요. 파일을 검증하려면 설치 파일과 함께 체크섬 파일을 같은 폴더에 저장하세요.

계정 연결과 AI 기능을 사용하려면 **v0.8.1**로 업데이트하세요. 앱에서 로그인을 시작하면 Google, GitHub 또는 이메일을 선택할 수 있습니다.

| 파일 | 설명 |
|---|---|
| [`Montic-arm64.dmg`](https://github.com/mindsurf0176/montic-releases/releases/download/v0.8.1/Montic-arm64.dmg) | Developer ID 서명 및 Apple 공증 완료 설치 파일 (`489 MB`) |
| [`Montic-0.8.1-arm64-mac.zip`](https://github.com/mindsurf0176/montic-releases/releases/download/v0.8.1/Montic-0.8.1-arm64-mac.zip) | 서명 및 공증 완료 앱 아카이브 |
| [`SHA256SUMS.txt`](https://github.com/mindsurf0176/montic-releases/releases/download/v0.8.1/SHA256SUMS.txt) | 릴리즈 무결성 검증용 SHA-256 해시 |

DMG가 있는 폴더에서 다음 명령을 실행하세요.

```bash
grep '  Montic-arm64[.]dmg$' SHA256SUMS.txt | shasum -a 256 -c -
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```
