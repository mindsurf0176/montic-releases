<p align="center">
  <img src="docs/images/hero-banner.png" alt="Montic — 대본으로 자르는 macOS AI 영상 편집기" width="100%" />
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>한국어</strong>
  <br>
  <a href="https://montic.me">montic.me</a> · <a href="https://montic.me/en">EN</a> · <a href="https://montic.me/ja">日本語</a>
</p>

<p align="center">
  <a href="#download"><img src="https://img.shields.io/badge/Platform-macOS%2013%2B%20%7C%20Apple%20Silicon-18181B?style=flat-square&labelColor=09090B" alt="Platform: macOS 13+ | Apple Silicon" /></a>
  <a href="#download"><img src="https://img.shields.io/badge/Apple-Notarized%20%C2%B7%20Developer%20ID-18181B?style=flat-square&labelColor=09090B" alt="Apple Notarized · Developer ID" /></a>
  <a href="#montic-mcp"><img src="https://img.shields.io/badge/MCP-Built--in%20Local%20Server-18181B?style=flat-square&labelColor=09090B" alt="MCP: Built-in Local Server" /></a>
  <a href="https://github.com/mindsurf0176/montic-releases/releases/tag/v0.7.0"><img src="https://img.shields.io/badge/Release-v0.7.0-F5F5F7?style=flat-square&labelColor=09090B" alt="Release v0.7.0" /></a>
  <a href="https://montic.me"><img src="https://img.shields.io/badge/Web-montic.me-18181B?style=flat-square&labelColor=09090B" alt="montic.me" /></a>
</p>

<p align="center">
  <a href="#capabilities">주요 기능</a> ·
  <a href="#editor-ui">편집기 화면</a> ·
  <a href="#montic-mcp">Montic MCP</a> ·
  <a href="#architecture">아키텍처</a> ·
  <a href="#local-vs-cloud">로컬 무료 · AI 크레딧</a> ·
  <a href="#download">설치 및 검증</a>
</p>

---

# Montic (몬틱) — 말한 대로 자르고, 필요한 순간만 AI로 채우는 영상 편집기

Montic은 **대본 기반 스크립트 컷편집**, **9:16 세로 쇼츠 리프레임**, **앱 내장 Montic MCP**, 그리고 **투명한 AI 크레딧 게이트웨이**를 결합한 로컬 우선(Local-First) macOS 영상 편집기입니다.

타임라인 컷편집, 온디바이스 음성 전사, 오프라인 화자 자동 분리, 720p/4K 프록시 재생, 워터마크 없는 `MP4` · `SRT` · `VTT` · `TXT` 내보내기까지 모든 로컬 기능은 **0 크레딧 무료**로 실행되며 원본 영상을 서버에 올리지 않습니다.

> 이 저장소는 Developer ID 서명 및 Apple 공증이 완료된 공식 릴리즈 바이너리(`DMG` / `ZIP`)와 무결성 검증 정보를 배포합니다. 소스 코드는 비공개 저장소에서 관리됩니다.

<a id="capabilities"></a>

## 주요 기능

| 영역 | 기능 설명 | 실행 위치 | 비용 |
|---|---|---|---|
| **스크립트 컷편집** | 온디바이스 음성 전사 및 화자 분리; 대본에서 문장·무음·추임새를 지우면 타임라인이 함께 정리됨 (`⌘Z` 되돌리기) | 로컬 (macOS) | **0 크레딧** |
| **9:16 쇼츠 · 릴스** | 인물 중심 자동 크롭, 세이프존 가이드, 자막 스타일 및 `EditStyle` 프리셋 적용 | 로컬 (macOS) | **0 크레딧** |
| **4K 프록시 & 내보내기** | 720p/4K 프록시 재생 및 워터마크 없는 `MP4`, `SRT`, `VTT`, `TXT` 내보내기 | 로컬 (macOS) | **0 크레딧** |
| **Montic MCP** | 앱 내장 로컬 MCP 서버(**파일 → Montic MCP**)로 AI 에이전트가 자막·하이라이트를 읽고 배치 편집 제안 및 일괄 되돌리기 지원 | 로컬 (macOS) | **0 크레딧** |
| **클라우드 AI 생성** | 실행 전 예상 크레딧 검증 및 실패 시 자동 복구를 지원하는 AI 이미지·영상 생성 (개인 API 키 BYOK 지원) | 클라우드 / BYOK | 사용량 과금 / BYOK |

<a id="editor-ui"></a>

## 대본 중심 편집 워크스페이스

<p align="center">
  <img src="docs/images/editor-showcase.webp" alt="Montic 스크립트 컷편집, 화자 분리 및 타임라인 화면" width="100%" />
</p>

- **문서처럼 자르는 영상 편집**: 화자별 필터, 대사 검색, 추임새·무음 구간 일괄 정리가 타임라인과 즉시 동기화됩니다.
- **롱폼과 숏폼을 한 프로젝트에서**: `16:9` 표준 화면과 `9:16` 세로 쇼츠 화면을 세이프존 가이드와 함께 바로 전환합니다.
- **로컬 프라이버시**: 로컬 편집·렌더링 중에는 원본 영상과 프로젝트 파일이 Mac 밖으로 나가지 않습니다.

<a id="montic-mcp"></a>

## Montic MCP — 내장 에이전트 연동

영상 프로젝트에서 **파일 → Montic MCP → 연결 방법**을 열면 MCP 클라이언트용 로컬 연결 설정을 바로 복사할 수 있습니다.

- **앱 내장 런타임**: MCP 서버와 실행 환경이 macOS 앱 안에 포함되어 별도 설치가 필요 없습니다.
- **검토 · 승인 · 일괄 되돌리기**: 에이전트가 자막과 하이라이트 후보를 확인한 뒤 컷 편집, 페이드, 번역, `EditStyle` 적용을 묶어서 제안하고, 사용자가 승인하거나 한 번에 되돌릴 수 있습니다.
- **보안 권장사항**: 외부 에이전트에 프로젝트 정보와 자막이 전달될 수 있으므로 신뢰하는 클라이언트만 연결하고 필요 시 셸·파일 쓰기 권한을 제한하세요.

<a id="architecture"></a>

## 아키텍처

```mermaid
flowchart LR
    UI["Montic macOS 앱
스크립트 편집 · 타임라인 · 9:16 쇼츠"] --> Local["로컬 엔진 (0 크레딧)
전사 · 화자 분리 · 4K 프록시 · MP4/SRT"]
    UI --> MCP["Montic MCP (로컬 서버)
대본 조회 · 배치 편집 · 일괄 되돌리기"]
    UI --> Gateway["하이브리드 AI 크레딧 게이트웨이
사전 견적 검증 · 실패 시 자동 복구 · BYOK"]

    MCP --> Agent["외부 AI / 코딩 에이전트"]
    Gateway --> Cloud["클라우드 이미지 · 영상 생성 공급자"]
```

<a id="local-vs-cloud"></a>

## 로컬 무료와 클라우드 크레딧

- **로컬 편집은 평생 무료**: 컷편집, 음성 전사, 화자 분리, 9:16 리프레임, `EditStyle` 적용, 워터마크 없는 `MP4`·자막 내보내기를 횟수 제한 없이 무료로 사용할 수 있습니다.
- **투명한 크레딧 게이트웨이**: 클라우드 AI 생성 시 승인한 예상 크레딧과 서버 견적이 다르면 실행을 중단하고, 생성에 실패하면 예약한 크레딧을 복구합니다. 개인 API 키 직접 연결(BYOK)도 지원합니다.

<a id="download"></a>

## 설치 및 무결성 검증 (macOS)

[**Releases**](https://github.com/mindsurf0176/montic-releases/releases/latest)에서 최신 버전을 다운로드하세요 (`v0.7.0` · macOS 13 Ventura 이상 · Apple Silicon `arm64`).

| 파일 | 설명 |
|---|---|
| `Montic-arm64.dmg` | Developer ID 서명 및 Apple 공증 완료 설치 파일 (`418 MB`) |
| `Montic-0.7.0-arm64-mac.zip` | 서명 및 공증 완료 앱 아카이브 |
| `SHA256SUMS.txt` | 릴리즈 무결성 검증용 해시 목록 |

```bash
# 1. SHA-256 체크섬 검증
shasum -a 256 -c SHA256SUMS.txt

# 2. Apple Developer ID 서명 및 공증 검증
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```
