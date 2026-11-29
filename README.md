# Backbeat Forge

[![Community Edition: Free](https://img.shields.io/badge/Community_Edition-Free-16a34a?style=for-the-badge)](https://hannes-software.com/backbeat-forge/download/)
[![Linux](https://img.shields.io/badge/Linux-Desktop-f59e0b?style=flat-square&logo=linux)](https://hannes-software.com/backbeat-forge/download/) [![Windows](https://img.shields.io/badge/Windows-Desktop-2563eb?style=flat-square&logo=windows)](https://hannes-software.com/backbeat-forge/download/) [![macOS](https://img.shields.io/badge/macOS-Desktop-64748b?style=flat-square&logo=apple)](https://hannes-software.com/backbeat-forge/download/) [![Local first](https://img.shields.io/badge/Workflow-Local--first-7c3aed?style=flat-square)](https://hannes-software.com/backbeat-forge/)

> Turn local audio into reviewable five-line drum notation instead of accepting a black-box transcription.

Free Community Edition software for audio to MIDI drums, local drum transcription, and reviewable five-line notation evidence.

Backbeat Forge is a local drum-transcription workbench for turning a full mix or isolated drum stem into readable, editable five-line drum notation with PDF and General MIDI delivery.

**Backbeat Forge Community Edition is free to download and use.** Drum detection and five-line score viewing let you evaluate the transcription before enabling optional licensed editing and export workflows.

[Download Community Edition](https://hannes-software.com/backbeat-forge/download/) · [Product guide](https://hannes-software.com/backbeat-forge/) · [Help](https://hannes-software.com/backbeat-forge/help/) · [Report a bug](https://github.com/hannes-wan/backbeat-forge-official/issues/new?template=bug_report.yml)

<!-- HANNES_STUDIO_HERO_START -->
### Hear & See It Live — Zero Subscription, 100% Offline

**Turn local mixes, drum stems, or GM drum MIDI into editable five-line percussion notation with printable PDF & Channel-10 MIDI export.**

[![Watch Interactive Audio A/B Demo](https://img.shields.io/badge/▶_Hear_Live_Audio_A%2FB-Watch_Walkthrough-2563eb?style=for-the-badge)](https://hannes-software.com/watch/backbeat-forge/?utm_source=github&utm_medium=readme&utm_campaign=backbeat-forge-hero) [![YouTube Short](https://img.shields.io/badge/YouTube-10s_Ear_Test-dc2626?style=for-the-badge&logo=youtube)](https://hannes-software.com/watch/backbeat-forge/)

[![backbeat-forge desktop workbench](https://hannes-software.com/assets/backbeat-forge/screenshots/score-editing-c5a0b7a76a.webp)](https://hannes-software.com/watch/backbeat-forge/?utm_source=github&utm_medium=readme&utm_campaign=backbeat-forge-hero)
<!-- HANNES_STUDIO_HERO_END -->

## Download Backbeat Forge 0.1.10

| Platform | Package | Use it when |
| --- | --- | --- |
| Linux x64 (APPIMAGE) | [backbeat-forge-0.1.10-linux-x64.AppImage](https://github.com/hannes-wan/backbeat-forge-official/releases/download/v0.1.10/backbeat-forge-0.1.10-linux-x64.AppImage) | Portable Linux desktop package |
| Linux x64 (DEB) | [backbeat-forge-0.1.10-linux-x64.deb](https://github.com/hannes-wan/backbeat-forge-official/releases/download/v0.1.10/backbeat-forge-0.1.10-linux-x64.deb) | Debian, Ubuntu, Mint, and compatible systems |
| Linux x64 (RPM) | [backbeat-forge-0.1.10-linux-x64.rpm](https://github.com/hannes-wan/backbeat-forge-official/releases/download/v0.1.10/backbeat-forge-0.1.10-linux-x64.rpm) | Fedora, RHEL, openSUSE, and compatible systems |
| macOS universal | [backbeat-forge-0.1.10-macos-universal.dmg](https://github.com/hannes-wan/backbeat-forge-official/releases/download/v0.1.10/backbeat-forge-0.1.10-macos-universal.dmg) | macOS disk image |
| Windows x64 | [backbeat-forge-0.1.10-windows-x64-setup.exe](https://github.com/hannes-wan/backbeat-forge-official/releases/download/v0.1.10/backbeat-forge-0.1.10-windows-x64-setup.exe) | Guided Windows installer |

Checksums, installation notes, and the complete platform matrix live on the [official download page](https://hannes-software.com/backbeat-forge/download/).

## System requirements

- **Windows:** Windows 10 or Windows 11 on x64.
- **Linux:** a mainstream x64 distribution with glibc 2.35 or newer, such as Ubuntu 22.04+, Debian 12+, Fedora, or openSUSE (AppImage, DEB, and RPM packages).
- **macOS:** a current 64-bit macOS release.
- **Disk space:** a few hundred megabytes free for the application and its bundled resources.

## Why Backbeat Forge exists

Built as the drum-focused sibling of LowEnd Forge. It keeps source evidence, performed timing, kit-piece decisions, score editing, playback, and export in one desktop workflow instead of reducing a groove to a colored event list.

> **Edition boundary:** The technical sections below describe the complete product surface and can include optional licensed workflows. The exact free Community Edition scope is listed separately below.

### A groove is more than a row of onset markers.

Backbeat Forge keeps the recording, performed timing, kit-piece classification, written rhythm, and export draft connected so a drummer can review the machine pass instead of trusting it blindly.

### Audio and drum-stem transcription

Analyze an isolated drum stem directly or separate drums from a full mix before detecting and classifying performed hits with visible confidence.

### Real five-line drum notation

Review measures, percussion clef, normal and X noteheads, rests, stems, beams, accents, ghost notes, open hats, and kit-piece placement in an editable score.

### PDF and General MIDI delivery

Export the corrected current draft as a printable multi-page PDF drum chart or channel-10 General MIDI for a DAW or notation application.

### Start from the source you actually have

- Open a full mix for local drum separation or an isolated drum stem for direct onset analysis.
- Full mixes can use local HTDemucs drum separation; isolated stems skip that work.
- Low-confidence detections remain reviewable instead of being presented as certain.

### Edit notation, not a fake piano roll

- Move hits in time or between kit pieces, change velocity and articulation, add missing hits, and delete false positives.
- Upper and lower notation voices produce rests, stems, beams, normal heads, and cymbal X heads.
- The editor and PDF use the same kit-to-staff semantics.

### The current draft is what leaves the app

- PDF export creates printable A4 drum notation with measures, meter, tempo, articulation, and pagination.
- MIDI export writes General MIDI percussion on channel 10 with velocity and articulation-aware notes.
- Exports consume the current edited score, not an older analysis snapshot.

### Optional licensed workflows

- Community keeps drum detection and five-line score viewing available for evaluation.

## Community Edition is genuinely useful

- Drum detection
- Five-line score viewing

Optional licensed workflows are available for people who need the expanded feature set. Licensing details belong on the website; the Community Edition remains the free way to evaluate and use the core product.

## See the real desktop workflow

### Drum transcription workbench

![Drum transcription workbench — Backbeat Forge](https://hannes-software.com/assets/backbeat-forge/screenshots/workbench-overview-48cfa23175.webp)

A source-first workspace for detection, score review, playback, and export.

### Editable five-line drum score

![Editable five-line drum score — Backbeat Forge](https://hannes-software.com/assets/backbeat-forge/screenshots/score-editing-c5a0b7a76a.webp)

Inspect and correct kit piece, articulation, velocity, timing, and written rhythm in a score that follows the application theme.

### Direct isolated-drum workflow

![Direct isolated-drum workflow — Backbeat Forge](https://hannes-software.com/assets/backbeat-forge/screenshots/drum-stem-workflow-9fb5d76445.webp)

Open an existing drum stem, skip full-mix separation, and move directly into reviewable onset analysis.

### MIDI performance import

![MIDI performance import — Backbeat Forge](https://hannes-software.com/assets/backbeat-forge/screenshots/midi-import-8e84270696.webp)

Bring a drum MIDI performance into the same editable five-line notation workspace without running audio analysis.

### Floating stem mixer during playback

![Floating stem mixer during playback — Backbeat Forge](https://hannes-software.com/assets/backbeat-forge/screenshots/playback-review-3674c107e0.webp)

Balance the generated drums and accompaniment buses with master gain, per-track volume, mute, and solo while reviewing the chart.

## Local-first by design

Backbeat Forge is a desktop workflow. Your working files stay on the machine unless you deliberately export or share them. The product page documents the exact capability boundary so the focused workflow can be evaluated on real evidence.

## Documentation

- [Audio inputs, supported formats, and local drum separation](https://hannes-software.com/backbeat-forge/help/audio-inputs-and-drum-separation/)
- [How to edit and review an automatic five-line drum score](https://hannes-software.com/backbeat-forge/help/edit-and-review-drum-score/)
- [How to export a reviewed drum score as PDF and General MIDI](https://hannes-software.com/backbeat-forge/help/export-pdf-and-midi/)
- [How to review transcription with playback and the stem mixer](https://hannes-software.com/backbeat-forge/help/playback-and-stem-mixer/)
- [How .bforge projects preserve edits and recover source audio](https://hannes-software.com/backbeat-forge/help/projects-and-source-recovery/)
- [Backbeat Forge quick start: source to five-line drum score](https://hannes-software.com/backbeat-forge/help/quickstart/)
- [Transcribe audio into a reviewable drum score](https://hannes-software.com/backbeat-forge/help/transcription-workflow/)
- [Troubleshooting audio, projects, playback, and drum-score export](https://hannes-software.com/backbeat-forge/help/troubleshooting/)

## Frequently asked questions

> **Community scope:** Community Edition keeps drum detection and five-line score viewing free; score editing, PDF, and MIDI export are optional licensed workflows.

<details>
<summary><strong>What can Backbeat Forge import?</strong></summary>

A local full mix or isolated drum stem in WAV, MP3, FLAC, OGG, M4A, or AAC, plus percussion MIDI in .mid or .midi. Full mixes can use local separation; drum stems go directly to onset analysis; MIDI enters the same score editor.

</details>

<details>
<summary><strong>Does a full mix use drum separation?</strong></summary>

Yes when the local HTDemucs model is available. Drum stems bypass separation and go directly to onset analysis.

</details>

<details>
<summary><strong>Can I edit the generated drum score?</strong></summary>

Yes. The editor supports adding, deleting, selecting, moving, quantizing, changing kit pieces, velocity, and articulation.

</details>

<details>
<summary><strong>What does Backbeat Forge export?</strong></summary>

A printable multi-page PDF drum score and General MIDI percussion on channel 10.

</details>

<details>
<summary><strong>How can I balance the separated stems during playback?</strong></summary>

The floating stem mixer keeps the real drums, bass, vocals, and other stems available after separation, with master gain plus per-stem volume, mute, and solo controls that update during playback.

</details>

<details>
<summary><strong>Does the score's Light or Dark appearance follow the application theme?</strong></summary>

Yes. The five-line drum score uses the application's current Light or Dark theme, and changing the application theme updates the score surface as well.

</details>

## Community, support, and security

- Bugs: [open a structured bug report](https://github.com/hannes-wan/backbeat-forge-official/issues/new?template=bug_report.yml)
- Ideas: [request a focused workflow improvement](https://github.com/hannes-wan/backbeat-forge-official/issues/new?template=feature_request.yml)
- Product help: [documentation and troubleshooting](https://hannes-software.com/backbeat-forge/help/)
- Private support: [support@hannes-software.com](mailto:support@hannes-software.com)
- Security reports: follow [SECURITY.md](SECURITY.md); do not post sensitive files, credentials, patient data, or private captures in public issues.

## Official repository

This is the official public distribution and community repository for Backbeat Forge: verified release links, current screenshots, documentation routes, issue intake, and security guidance. Product development happens in a private workspace; public issues here are the right place to report reproducible product behavior and request focused improvements.
