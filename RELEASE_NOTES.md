# Flow Studio 2.0.0 Beta 2

Tag: `v2.0.0-beta.2`

## What changed

- Rebuilt FlowTune as a monophonic pitch-correction engine with stronger scale snapping, smoother low-speed correction, stable fundamental tracking, automatic formant protection, and no dry/corrected vocal layering.
- Added a dedicated FlowTune interface with live input and target pitch traces, note readouts, a confidence meter, scale keyboard, voice range, and improved factory modes.
- Fixed ReVoice timing when a clip is trimmed from either edge while Applio is processing. The returned AI vocal now preserves the live trim and stays at the same musical position.
- ReVoice continues to use the preserved original recording when changing models, including after trimming.
- Added FL Studio vocal effect-chain import.
- Added a redesigned recording manager and searchable effect browser.
- Added an Applio model manager for links and dragged `.pth`/`.index` files.
- Added a versioned [Changelog](CHANGELOG.md) for this and future updates.

## Beta limitations

- Windows x64 only.
- The installer is not yet code-signed, so Windows may show an unknown-publisher warning.
- Third-party VST3 stability depends on each plug-in.
- ReVoice requires a compatible separate Applio installation whose selected root contains `core.py` and `env\python.exe`.
- Flow Studio is Beta software; keep backups of projects and original recordings.

## Installer

`Flow-Studio-Beta-Setup-2.0.0-beta.2.exe`

Verify its SHA-256 digest against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt).
