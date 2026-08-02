# Flow Studio 2.0.0

Tag: `v2.0.0`

This is the first stable, non-Beta public release of Flow Studio 2.

## Highlights

- Native Windows ASIO support with direct full-duplex interface recording/playback, driver control panels, and up to 64 named physical input channels.
- A professional application-shell, Mixer, Recording Manager, Effect Rack, and Appearance redesign.
- 53 built-in processors with factory modes, dedicated editors, track-aware Auto Set, project recall, and categorized effect browsing.
- New Zen processors: Flow-Zen-AutoPitch, Limiter 2, VocalTweak, NoiseFocus, OptoPress, FETDrive, and BusGlue.
- Advanced Pro effects including FlowTune Harmony 4, Flow Prism EQ 6, Dynamic Reverb, and Dynamic Formant, while retaining simpler beginner-friendly alternatives.
- Flow Graphic EQ 7 and Flow Tone EQ3-M for fast musical tone shaping.
- Multitrack marquee selection, group movement, clip fading, vertical cross-track dragging, copying/pasting, splitting, duplication, track colors, snapping, looping, and Undo/Redo.
- Persistent VST3 discovery, crash-isolated scanning, custom editors, state recall, and plug-in delay compensation.
- Improved BPM/key analysis, complete-mix export, effect-rendered track/clip export, and broad audio import support.
- Optional non-destructive Applio ReVoice with searchable models/indexes, before/after-AI pitch stages, automatic vocal-track conversion, original-source reuse, and Applio 3.2.9/3.6.3 compatibility.
- A three-second silent countdown before the five-beep headphone-to-microphone latency test.

## Important notes

- Windows x64 only.
- The installer is not yet code-signed, so Windows may show an unknown-publisher warning.
- Third-party VST3 stability depends on each plug-in.
- ReVoice requires a compatible separate Applio installation whose selected root contains `core.py` and `env\python.exe`; Applio and voice models are not bundled.
- Keep backups of projects, project-media folders, presets, and original recordings before updates.

## Installer

`Flow-Studio-Setup-2.0.0.exe`

Verify its SHA-256 digest against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt).
