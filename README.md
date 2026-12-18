<p align="center">
  <img src="docs/images/montic-en.png" width="100%" alt="Montic — Cut video by editing text. Local video editing for Mac." />
</p>

<p align="center">
  <a href="https://github.com/mindsurf0176/montic-releases/releases/latest/download/Montic-arm64.dmg"><img src="docs/images/download-macos.svg" width="240" alt="Download for macOS" /></a>
  <br>
  Apple Silicon · macOS 13+ · Apple&nbsp;notarized
</p>

<p align="center">
  <a href="https://github.com/mindsurf0176/montic-releases/releases/tag/v0.8.1">v0.8.1</a> · <a href="#download">Install</a> · <a href="https://montic.me/en">Website</a> · <a href="README.ko.md">한국어</a>
</p>

<a id="why-montic"></a>

**Montic** turns speech into an editable transcript on your Mac. Select a sentence, delete it, and the matching footage comes out of the timeline. Press **⌘Z** to bring it back.

Transcription, speaker detection, 4K proxy editing and watermark-free exports run locally for free. Cloud image and video generation is optional. Montic shows the credit cost before you approve a request.

<a id="editor-ui"></a>

## From an interview to a vertical clip

**Find the line.** Search the transcript or filter by speaker. Trim a false start, shorten a pause and check the cut against the original audio.

![Montic showing a Korean transcript beside the video preview and timeline](docs/images/editor-showcase.webp)

**Frame the short.** Switch to 9:16, check the automatic crop and keep captions inside the safe zones for Shorts or Reels. Both screenshots show the same Korean-language project.

![A vertical preview of the same coastal footage in Montic](docs/images/shorts.webp)

<a id="editstyle"></a>

## Keep the same rhythm across episodes

[EditStyle](https://github.com/mindsurf0176/editstyle) stores your pacing, transitions, captions, motion and audio choices in one `EDITSTYLE.md` file. Start with [one of 11 presets](https://github.com/mindsurf0176/editstyle#11-presets) or draft a style from a reference clip.

In **Edit Styles**, choose a file or paste a playable public YouTube link (up to one hour). Select the saved look in another project to apply caption styling, camcorder overlays and supported effects. The Mac app includes the analyzer. Caption styling needs editable text or WebVTT.

Mix assets across 12 categories. Try captions from one reference and color from another, then export the color transform as a .cube LUT. Select a render to compare it with your reference and save an adjusted style separately.

Select 2–10 references for a channel style. Preview a short sample, compare up to three renders and share the result as a style pack. Supported video exports can resume after a restart.

For example, this two-second reaction shot zooms to **112%** in **0.16 seconds**. The caption appears just before the zoom ends and stays on screen for **1.1 seconds**.

![EditStyle plan showing the zoom and caption on a two-second timeline](docs/images/editstyle-timeline.svg)

<a id="montic-mcp"></a>

## Review edits with an AI agent

Open **File → Montic MCP** in a video project. Copy the connection settings into a trusted MCP client such as Codex or Claude. Montic includes the local server and runtime.

Try asking your agent to prepare a first cut.

> Find a 30-second exchange that makes sense on its own. Keep the pause before the answer. Show me the proposed cuts with timestamps and wait for my approval.

Review the proposed changes, apply them together or undo the batch in one step. You can also ask for fades, translations and EditStyle presets.

> External clients may receive project details and transcripts. For review-only access, restrict the client's shell and file permissions as well.

<a id="studio-tools"></a>

## Studio tools

| Task | In Montic |
|---|---|
| Clean up dialogue | Find filler words, shorten silences and compare audio changes in a five-second preview. |
| Prepare captions | Wrap Korean text at word boundaries, add bilingual subtitles and export SRT, VTT or TXT. |
| Organize footage | Index highlights across B-roll clips and reuse them in a project. |
| Plan a sequence | Build a storyboard or animatic and preview local voices with Supertonic 2. |
| Match an existing series | Reuse Brand Kits, dissolves and music ducking across edits. |
| Export clips | Batch vertical cuts and export watermark-free MP4 files. |

<a id="architecture"></a>

<details>
<summary><strong>How local editing, agents and cloud services connect</strong></summary>

Local editing works without a cloud generation request. For cloud tools, Montic checks the quoted cost before generation and restores credits if generation fails. Supported providers can also use your own API key.

```mermaid
flowchart TD
  App[Montic for macOS] --> Local[Local transcription, timeline and export]
  App --> Style[EditStyle and Brand Kits]
  App <--> MCP[Built-in MCP server]
  Style -.-> MCP
  MCP <--> Client[Connected agent]
  App --> Credits[Credit check]
  Credits --> Cloud[Cloud image and video providers]
```

</details>

<a id="download"></a>

## Install and verify

Open the DMG and drag **Montic** into **Applications**. If you prefer the ZIP, extract it and move the app to the same folder.

Update to **v0.8.1** for the new account and AI server. Start sign-in from the app to continue with Google, GitHub or email.

| Asset | Purpose |
|---|---|
| [**DMG**](https://github.com/mindsurf0176/montic-releases/releases/download/v0.8.1/Montic-arm64.dmg) | Mac installer (489 MB) |
| [**ZIP**](https://github.com/mindsurf0176/montic-releases/releases/download/v0.8.1/Montic-0.8.1-arm64-mac.zip) | App archive |
| [**SHA-256**](https://github.com/mindsurf0176/montic-releases/releases/download/v0.8.1/SHA256SUMS.txt) | Checksums for both files |

To verify the DMG, save **SHA256SUMS.txt** beside it and run these commands in that folder.

```bash
grep '  Montic-arm64[.]dmg$' SHA256SUMS.txt | shasum -a 256 -c -
spctl -a -t open --context context:primary-signature -vv Montic-arm64.dmg
```

This repository hosts official Developer ID–signed, Apple-notarized builds. The app source is private.

[All releases](https://github.com/mindsurf0176/montic-releases/releases) · [Website](https://montic.me/en) · [한국어](README.ko.md) · [日本語](https://montic.me/ja)
