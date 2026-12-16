# Montic (몬틱)

Local-first AI video editor for macOS with built-in **Montic MCP**, script-based cut editing, 9:16 Shorts reframing, and a transparent AI credit gateway.

- **Website:** [montic.me](https://montic.me) ([English](https://montic.me/en) · [日本語](https://montic.me/ja))
- **Latest Release:** [Releases](https://github.com/mindsurf0176/montic-releases/releases) (`v0.7.0` · macOS Apple Silicon `arm64`, macOS 13 Ventura+, Developer ID signed & Apple-notarized)
- **Source Code:** Private repository (this repository distributes signed release binaries and verification metadata)

---

## Core Capabilities

### 1. Local-First 4K Editing (Free · 0 Credits · No Watermark)
- **Script-Based Cut Editing:** On-device speech transcription and offline speaker diarization. Deleting sentences, silences, or filler words in the transcript updates the timeline directly (with full `⌘Z` undo).
- **9:16 Vertical Shorts & Reels:** Subject-centered auto-crop, safe-zone guides, subtitle styling, and `EditStyle` presets for turning horizontal videos into vertical clips.
- **Local Export:** 720p/4K proxy playback and local `MP4`, `SRT`, `VTT`, and `TXT` export without uploading source media or project files.

### 2. Montic MCP (Built-In Agent Integration)
- Bundled local MCP server and runtime inside the app (**File → Montic MCP**).
- External AI agents can inspect transcripts and highlight candidates, propose batched edits (cuts, fades, translations, `EditStyle`), and let users review, approve, or batch-undo changes before exporting.

### 3. Hybrid AI Credit Gateway & BYOK
- Cloud AI image/video generation and editing assistance run only with an eligible account and matching pre-execution credit quote (with automatic credit restoration on failure) or personal API keys (BYOK).

---

## Installation & Verification (macOS)

Download `Montic-arm64.dmg` (or `Montic-0.7.0-arm64-mac.zip`) and `SHA256SUMS.txt` from the [latest release](https://github.com/mindsurf0176/montic-releases/releases/latest).

```bash
# Verify SHA-256 checksum
shasum -a 256 -c SHA256SUMS.txt

# Verify Apple Developer ID signature & notarization
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```
