# Flow Studio 2.0.0 Beta 4

Tag: `v2.0.0-beta.4`

## What changed

- Added **FlowTune Harmony 4**, a separate advanced pitch processor with modern/classic models, detailed retune controls, custom scales, formant and vibrato shaping, a four-voice Harmony Player, and a dedicated three-page editor.
- Added **Flow Prism EQ 6**, a separate six-band Pro EQ with eight filter types, selectable slopes, minimum/linear phase, live pre/post spectra, A/B comparison, band solo, and an original dedicated interface.
- Added **Dynamic Reverb**, with five space models, early/late shaping, tone-dependent decay, motion, ducking, de-hiss, level matching, and optional S/T-focused tail excitation.
- Added effect-category tabs, a **Pro Effects** filter, and a Recording/Mixer dock that can detach into its own resizable window or snap back to the bottom.
- Added equal-power clip fade handles, vertical dragging between tracks, multi-track marquee selection, group movement, and Ctrl+C/Ctrl+V clip copy and paste.
- Upgraded **Find BPM + Key** with multi-band onset analysis, tempo consensus, tuning-aware harmonic profiles, and section-level key voting.
- Rebuilt Dynamic Formant as a pitch-independent vocal-tract processor and removed the phasey parallel core that could sound like a second vocal.
- Added two independent ReVoice pitch stages: **Conversion Pitch / Before AI** affects voice generation, while optional **Output Pitch / After AI** shifts the completed AI vocal on Applio 3.6 or newer.
- Repaired Undo/Redo state handling, invalid multi-clip moves, clip fades after trimming or splitting, and timeline menu positioning.

## Beta limitations

- Windows x64 only.
- The installer is not yet code-signed, so Windows may show an unknown-publisher warning.
- Third-party VST3 stability depends on each plug-in.
- ReVoice requires a compatible separate Applio installation whose selected root contains `core.py` and `env\python.exe`. Applio 3.2.9 and 3.6.3 are tested in this Beta.
- Flow Studio is Beta software; keep backups of projects and original recordings.

## Installer

`Flow-Studio-Beta-Setup-2.0.0-beta.4.exe`

Verify its SHA-256 digest against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt).
