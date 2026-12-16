<p align="center">
  <img src="docs/images/hero-banner.png" alt="Montic — Local-First AI Video Editor for macOS" width="100%" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a>
  <br>
  <a href="https://montic.me">montic.me</a> · <a href="https://montic.me/en">EN</a> · <a href="https://montic.me/ja">日本語</a> · <a href="https://github.com/mindsurf0176/editstyle">EditStyle v0.3.0</a>
</p>

<p align="center">
  <a href="#download"><img src="https://img.shields.io/badge/Platform-macOS%2013%2B%20%7C%20Apple%20Silicon-18181B?style=flat-square&labelColor=09090B" alt="Platform: macOS 13+ | Apple Silicon" /></a>
  <a href="#download"><img src="https://img.shields.io/badge/Apple-Notarized%20%C2%B7%20Developer%20ID-18181B?style=flat-square&labelColor=09090B" alt="Apple Notarized · Developer ID" /></a>
  <a href="#editstyle"><img src="https://img.shields.io/badge/EditStyle-v0.3.0%20%C2%B7%2011%20Presets-18181B?style=flat-square&labelColor=09090B" alt="EditStyle v0.3.0 · 11 Presets" /></a>
  <a href="#montic-mcp"><img src="https://img.shields.io/badge/MCP-Built--in%20Local%20Server-18181B?style=flat-square&labelColor=09090B" alt="MCP: Built-in Local Server" /></a>
  <a href="https://github.com/mindsurf0176/montic-releases/releases/tag/v0.7.1"><img src="https://img.shields.io/badge/Release-v0.7.1-F5F5F7?style=flat-square&labelColor=09090B" alt="Release v0.7.1" /></a>
</p>

<p align="center">
  <a href="#why-montic">Why Montic</a> ·
  <a href="#editor-ui">Workspace</a> ·
  <a href="#editstyle">EditStyle</a> ·
  <a href="#montic-mcp">Montic MCP</a> ·
  <a href="#studio-tools">Studio Tools</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#download">Download</a>
</p>

---

# Montic — Cut by Script, Style by Rules, Automate with Agents

**Montic** is a local-first AI video editing studio for macOS. Instead of forcing you to upload raw footage to the cloud or lock into a single SaaS workflow, Montic keeps **core 4K editing, speech transcription, speaker diarization, 9:16 Shorts reframing, and watermark-free exports 100% local and free (0 credits)**—and adds **portable [`EditStyle`](https://github.com/mindsurf0176/editstyle) rules**, **built-in Montic MCP**, and a **transparent AI credit gateway** when you want AI acceleration.

> This repository distributes official Developer ID-signed and Apple-notarized release binaries (`DMG` / `ZIP`) and verification metadata. The main application source repository is private.

<a id="why-montic"></a>

## Why Montic

| Strength | How Montic Does It Differently |
|---|---|
| **Local-First, 0-Credit Core** | Timeline cuts, on-device transcription, offline speaker diarization, 720p/4K proxy playback, and watermark-free `MP4` / `SRT` / `VTT` / `TXT` exports run locally for free—source media never leaves your Mac. |
| **Portable [`EditStyle`](https://github.com/mindsurf0176/editstyle) Rules** | Capture your pacing, cut rhythm, captions, dissolves, and BGM ducking in a human-readable `EDITSTYLE.md` file. Reuse the exact same editing style across projects or hand it straight to AI agents. |
| **Agent-Native via Montic MCP** | Ships with a bundled local MCP server (**File → Montic MCP**). Connect Codex, Claude, or other MCP clients to propose batched edits, inspect diffs, approve, or undo the entire batch in one step. |
| **Built for Real Short-Form & Long-Form** | Korean word-boundary caption wrapping, dual subtitles, batch 9:16 Shorts with subject-centered auto-reframe & safe zones, B-roll best-moment indexing, and 5-second A/B audio auditioning. |
| **Predictable AI Billing & BYOK** | Cloud AI checks server credit quotes before running, stops on quote mismatch, automatically restores credits on failure, separates subscription rollover from top-up balances, and supports personal API keys (BYOK). |

<a id="editor-ui"></a>

## Script-First Editing Workspace

<p align="center">
  <img src="docs/images/editor-showcase.webp" alt="Montic Script-Based Cut Editing, Speaker Diarization, and Timeline UI" width="100%" />
</p>

- **Edit Video Like a Document**: Transcribe speech on-device and split speakers offline. Search dialogue, filter by speaker, and remove sentences, silences, or filler words—the timeline updates live with snapshot undo (`⌘Z`).
- **Seamless 16:9 ↔ 9:16 Workflow**: Switch between standard horizontal editing and vertical `9:16` Shorts/Reels preview with subject-centered saliency framing and platform safe-zone overlays.
- **No Forced Uploads**: Your raw clips and project files stay on local storage unless you explicitly invoke a cloud AI generation step.

<a id="editstyle"></a>

## EditStyle v0.3.0 — Reusable Editing Rules as Code

<p align="center">
  <img src="docs/images/editstyle-timeline.svg" alt="EditStyle timeline plan — 2-second reaction zoom and subtitle timing" width="100%" />
</p>

Montic natively integrates [**EditStyle v0.3.0**](https://github.com/mindsurf0176/editstyle), an open format that stores editing rhythm, transitions, motion, captions, and audio rules in a single `EDITSTYLE.md` document.

- **11 Built-In Presets**: Ready-to-use profiles across short-form and long-form formats—`Shorts Punchy`, `Shorts / Reels`, `Narrated Clean`, `Podcast Clip`, `Tech Review`, `Cinematic Calm`, `Cinematic`, `Vlog Casual`, `Cooking Show`, `Music Video`, and `Muhan Sangsa Reaction`.
- **Extract, Save & Reuse**: Draft style profiles from reference clips, manage custom styles (CRUD) alongside **Brand Kits**, and apply consistent cuts, dissolves, caption styles, and BGM ducking across episodes.
- **Shared Language for Humans & Agents**: Both Montic's UI and external AI agents (via Montic MCP) read the same `EDITSTYLE.md` profile, so automated edits follow your exact pacing instead of generic defaults.

<a id="montic-mcp"></a>

## Montic MCP — Built-In Agentic Editing

Open **File → Montic MCP** inside any Montic project to copy the local connection settings—the MCP server and runtime are bundled directly inside the macOS app.

1. **Inspect**: External agents read project transcripts, speaker turns, and highlight candidates.
2. **Plan with EditStyle**: Combine project context with `EDITSTYLE.md` rules to propose batched edits (cuts, fades, translations, `EditStyle` presets).
3. **Review, Apply, or Batch-Undo**: Preview proposed timeline changes, apply them together, or roll back the entire batch in one step before exporting for YouTube, Shorts, or Reels.

> Only connect trusted MCP clients and restrict shell/file write permissions when you want review-only agent access.

<a id="studio-tools"></a>

## All-in-One Studio Tools

| Studio Module | Highlights |
|---|---|
| **Script & Speech Cleanup** | On-device transcription, offline speaker diarization, filler/silence cleanup, Korean word-boundary caption wrapping, and dual-subtitle support |
| **Shorts & Auto-Reframe** | Batch `9:16` Shorts generation, subject-centered auto-crop with saliency fallback, and safe-zone guides |
| **Style & Brand Kits** | `EditStyle v0.3.0` import/export, 11 presets, custom style extraction/CRUD, dissolves, BGM ducking, and reusable Brand Kits |
| **B-Roll Library** | Multi-frame best-moment indexing (`bestMoments`) and shared project B-roll library |
| **Audio & Local Voices** | Audio enhancement with 5-second A/B auditioning and local TTS voice auditioning (Supertonic 2) |
| **Animatic & Story** | Storyboard/animatic planning integrated directly into the editing workspace |

<a id="architecture"></a>

## Architecture

```mermaid
flowchart LR
    UI["Montic macOS Studio
Script · Shorts · EditStyle · Brand Kits · B-Roll · Audio · Animatic"] --> Local["Local Engine (0 Credits)
On-Device STT · Diarization · 4K Proxy · MP4/SRT"]
    UI --> Style["EditStyle v0.3.0
Portable EDITSTYLE.md · 11 Presets · Brand Kits"]
    UI --> MCP["Montic MCP (Bundled Local Server)
Transcript Read · Batched Edits · Snapshot Undo"]
    UI --> Gateway["Hybrid AI Credit Gateway
Pre-Quote Check · Auto-Refund · Rollover Ledger · BYOK"]

    MCP <--> Agent["External AI Agents (Codex · Claude)"]
    Style -.-> MCP
    Gateway --> Cloud["Cloud Image & Video Providers"]
```

<a id="download"></a>

## Download & Verification (macOS)

Download the latest signed & notarized release from [**Releases**](https://github.com/mindsurf0176/montic-releases/releases/latest) (`v0.7.1` · macOS 13 Ventura+ · Apple Silicon `arm64`).

| Asset | Purpose |
|---|---|
| `Montic-arm64.dmg` | Developer ID-signed & Apple-notarized macOS installer (`418 MB`) |
| `Montic-0.7.1-arm64-mac.zip` | Signed & Apple-notarized app archive |
| `SHA256SUMS.txt` | SHA-256 checksums for integrity verification |

```bash
# 1. Verify SHA-256 checksum
shasum -a 256 -c SHA256SUMS.txt

# 2. Verify Apple Developer ID signature & notarization
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```
