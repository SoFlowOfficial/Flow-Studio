# Flow Studio 2.0.0 Beta 3

Tag: `v2.0.0-beta.3`

## What changed

- Rebuilt Visual Point EQ as **Flow EQ 8**, with eight typed bands, interactive points, coloured response curves, and a live post-effect spectrum with peak hold.
- Added **Dynamic Formant**, including vowel-aware liquid motion, character controls, live formant feedback, and the `Wicked Wet A` factory sound.
- Added track-aware **AUTO SET FROM TRACK** analysis to every built-in effect so users can generate editable starting settings from the selected track.
- Added Vocal Rider, Multiband Control, Soft Clipper, Harshness Controller, and Bass Enhancer, bringing the built-in rack to 41 effects.
- Added permission-gated YouTube beat import into a new track with source and producer metadata.
- Refined FlowTune's monophonic correction path for clearer consonants, more reliable scale targets, faster real note changes, and less dulling or wobble.
- Reorganized ReVoice into a cleaner six-stage workflow and added automatic compatibility with both Applio 3.2.9 and 3.6.3.
- Fixed ReVoice opening freezes by moving model discovery off the interface thread and avoiding recursive scans of Applio's embedded Python environment.
- Fixed Dynamic Formant behaving mostly like a level boost instead of an audible vowel transformation.
- Fixed YouTube radio links containing `start_radio=1` being rejected.

## Beta limitations

- Windows x64 only.
- The installer is not yet code-signed, so Windows may show an unknown-publisher warning.
- Third-party VST3 stability depends on each plug-in.
- ReVoice requires a compatible separate Applio installation whose selected root contains `core.py` and `env\python.exe`. Applio 3.2.9 and 3.6.3 are tested in this Beta.
- Flow Studio is Beta software; keep backups of projects and original recordings.

## Installer

`Flow-Studio-Beta-Setup-2.0.0-beta.3.exe`

Verify its SHA-256 digest against [`checksums/SHA256SUMS.txt`](checksums/SHA256SUMS.txt).
