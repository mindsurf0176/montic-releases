<p align="center">
  <img src="docs/images/hero-banner.png" alt="Montic — Local-First AI Video Editor for macOS" width="100%" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a>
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
  <a href="#capabilities">Capabilities</a> ·
  <a href="#editor-ui">Editor UI</a> ·
  <a href="#montic-mcp">Montic MCP</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#local-vs-cloud">Local vs Cloud</a> ·
  <a href="#download">Download & Verify</a>
</p>

---

# Montic — Cut by Script, Powered by AI Only When You Need It

Montic is a local-first macOS video editor that combines **script-based cut editing**, **9:16 vertical Shorts reframing**, **built-in Montic MCP** for coding/AI agents, and a **transparent AI credit gateway**.

All local editing—timeline cuts, on-device speech transcription, offline speaker diarization, 720p/4K proxy playback, and watermark-free `MP4` / `SRT` / `VTT` / `TXT` exports—runs completely free with **0 credits** and never uploads your source media.

> This repository distributes official Developer ID-signed and Apple-notarized release binaries (`DMG` / `ZIP`) and verification metadata. The application source repository is private.

<a id="capabilities"></a>

## Core Capabilities

| Area | What Montic Does | Execution | Cost |
|---|---|---|---|
| **Script-Based Cut Editing** | On-device transcription & speaker diarization; delete sentences, silences, or filler words like a doc to edit the timeline (`⌘Z` undo) | Local (macOS) | **0 credits** |
| **9:16 Shorts & Reels** | Auto subject-centered crop, safe-zone guides, subtitle styles, and reusable `EditStyle` presets | Local (macOS) | **0 credits** |
| **4K Proxy & Export** | 720p/4K proxy playback and watermark-free `MP4`, `SRT`, `VTT`, and `TXT` export | Local (macOS) | **0 credits** |
| **Montic MCP** | Built-in local MCP server (**File → Montic MCP**) for AI agents to inspect transcripts, propose batched edits, and batch-undo | Local (macOS) | **0 credits** |
| **Cloud AI Generation** | AI image/video generation and editing assistant with pre-execution credit quotes and automatic refund on failure (or BYOK) | Cloud / BYOK | Pay-per-use / BYOK |

<a id="editor-ui"></a>

## Script-First Editing Workspace

<p align="center">
  <img src="docs/images/editor-showcase.webp" alt="Montic Script-Based Cut Editing, Speaker Diarization, and Timeline UI" width="100%" />
</p>

- **Edit Video Like Text**: Filter by speaker, search dialogue, remove filler words or silences in one click, and keep timeline clips synced automatically.
- **Built for Short-Form & Long-Form**: Switch between `16:9` standard and `9:16` vertical preview with safe-zone overlays without leaving the project.
- **Privacy by Default**: Original footage and project files stay on your Mac during local editing and rendering.

<a id="montic-mcp"></a>

## Montic MCP — Native Agent Integration

Open **File → Montic MCP** inside any Montic project to copy the local connection configuration for your MCP client.

- **Bundled Runtime**: Both the MCP server and execution environment ship inside the macOS app—no separate setup required.
- **Inspect & Propose**: Agents can read transcripts and highlight candidates, then propose batched edits (cuts, fades, translations, `EditStyle` presets).
- **Review & Batch Undo**: Preview agent proposals, approve changes together, or roll back an entire batch in one step before exporting for YouTube, Shorts, or Reels.
- **Safety Controls**: External agents can read project metadata and transcripts; connect only trusted clients and restrict shell/file write permissions when needed.

<a id="architecture"></a>

## Architecture

```mermaid
flowchart LR
    UI["Montic macOS App
Script Editor · Timeline · 9:16 Shorts"] --> Local["Local Engine (0 Credits)
Transcription · Diarization · 4K Proxy · MP4/SRT"]
    UI --> MCP["Montic MCP (Local Server)
Transcript Read · Batched Edits · Batch Undo"]
    UI --> Gateway["Hybrid AI Credit Gateway
Pre-Quote Check · Auto-Refund · BYOK"]

    MCP --> Agent["External AI / Coding Agents"]
    Gateway --> Cloud["Cloud Image & Video Providers"]
```

<a id="local-vs-cloud"></a>

## Local Free vs. Cloud Credits

- **Forever Free Locally**: Unlimited timeline editing, transcription, speaker separation, 9:16 reframing, `EditStyle` application, and watermark-free `MP4` / subtitle export.
- **Predictable Cloud Billing**: Before any cloud AI generation runs, Montic checks your account eligibility and server credit quote—if the quote mismatches or generation fails, execution stops or reserved credits are restored. Personal API keys (BYOK) are also supported.

<a id="download"></a>

## Download & Verification (macOS)

Download the latest release from [**Releases**](https://github.com/mindsurf0176/montic-releases/releases/latest) (`v0.7.0` · macOS 13 Ventura+ · Apple Silicon `arm64`).

| Asset | Purpose |
|---|---|
| `Montic-arm64.dmg` | Signed & Apple-notarized macOS installer (`418 MB`) |
| `Montic-0.7.0-arm64-mac.zip` | Signed & Apple-notarized app archive |
| `SHA256SUMS.txt` | Checksums for release integrity verification |

```bash
# 1. Verify SHA-256 checksum
shasum -a 256 -c SHA256SUMS.txt

# 2. Verify Developer ID signature & Apple notarization
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```
