# Flow Studio Changelog

Flow Studio public Betas use `MAJOR.MINOR.PATCH-beta.N`. The Beta number increases for every public Beta installer so releases and bug reports can always be matched to an exact build.

## 2.0.0-beta.3 - 2026-07-18

### Added

- Dynamic Formant, a zero-latency vocal-resonance processor with an interactive vowel field, liquid vowel motion, character controls, live F1/F2/F3 feedback, and a `Wicked Wet A` factory sound.
- Permission-gated YouTube beat import from one public video into a new track, with preserved producer and source metadata.
- Track-aware `AUTO SET FROM TRACK` analysis for every built-in effect.
- Vocal Rider, Multiband Control, Soft Clipper, Harshness Controller, and Bass Enhancer built-in processors.
- Live post-EQ spectrum analysis in Flow EQ 8 with smooth movement, peak hold, and spectral peak markers.

### Changed

- Rebuilt Visual Point EQ as Flow EQ 8 with eight independent filter bands, selectable bell/shelf/cut types, per-band Q and bypass, a source spectrum, coloured response curves, and a dedicated editor.
- Reorganized ReVoice into a clean six-stage Applio workflow without removing model search, model management, selected-clip conversion, whole-track conversion, or track-locked automation.
- ReVoice now negotiates the installed Applio inference API at runtime, preserving Applio 3.2.9 support while adding Applio 3.6.3 compatibility.
- Refined FlowTune's monophonic correction path for clearer consonants, more stable targets, faster real melody changes, and less timbre dulling or wobble.
- Rebuilt Dynamic Formant around selectable vowel detection, retriggered vowel trajectories, dedicated liquid motion, consonant preservation, and automatic loudness matching.

### Fixed

- Opening ReVoice no longer freezes the DAW while recursively scanning Applio's embedded Python environment; voice-library discovery now runs in the background and searches only Applio's model locations.
- ReVoice no longer passes removed `hop_length`/`f0_file` arguments to Applio 3.6.3 and supplies the new required defaults safely.
- Dynamic Formant no longer behaves primarily like a louder static resonant EQ.
- YouTube radio links containing `start_radio=1` are canonicalized to the requested video before download.
- FlowTune no longer dulls the whole vocal simply by being enabled, folds confident octave changes back to stale notes, or holds unpitched consonants inside the pitch shifter.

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
