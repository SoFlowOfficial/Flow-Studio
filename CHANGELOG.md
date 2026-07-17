# Flow Studio Changelog

Flow Studio public Betas use `MAJOR.MINOR.PATCH-beta.N`. The Beta number increases for every public Beta installer so releases and bug reports can always be matched to an exact build.

## 2.0.0-beta.2 - 2026-07-16

### Added

- FL Studio vocal effect-chain import from Mixer Track State files, Project Bones folders, and Flow chain manifests.
- A redesigned recording manager and searchable effect browser.
- An Applio model manager that accepts model links and dragged `.pth`/`.index` files.
- A unique FlowTune editor with live detected/target pitch traces, scale keyboard, confidence display, voice range, and factory modes.

### Changed

- Rebuilt FlowTune as a monophonic scale-quantized pitch engine with smooth-to-snappy retune control, automatic formant protection, stronger octave stability, and a single corrected output voice.
- ReVoice trims now remain connected to the preserved original recording when changing AI models.

### Fixed

- Fixed original and corrected FlowTune vocals being heard together as a doubled or chorused voice.
- Fixed FlowTune missing scale targets, reacting too weakly at maximum settings, and jumping to loud vocal harmonics.
- Fixed trimming a clip while ReVoice was processing causing the returned AI vocal to move off-beat.

## 2.0.0-beta.1 - 2026-07-15

### Added

- First public Flow Studio Beta release.
- Native Windows multitrack recording, editing, mixing, project save/load, and export.
- Built-in studio effects, VST3 hosting, BPM/key analysis, latency tools, themes, and optional Applio ReVoice conversion.
