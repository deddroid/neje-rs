# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Size row in the window: the width and height in mm of what will be burnt, editable with
  the proportions kept (by [moskrin](https://github.com/moskrin)).
- Text in the window is a floating layer over the preview, to drag and resize before
  placing it, in any installed font; the last font is remembered (by moskrin).

### Changed

- `neje preview drawing.nc` (and `upload`, `engrave`) treats a G-code file given in place
  of the picture as a drawing, like the window does.

### Fixed

- Error messages no longer repeat their cause twice.
- A very narrow picture (2000×3 pixels, say) no longer crashes the program: its short side
  stays one pixel.
- The name of the chosen font is readable on the light theme.
- When the engraver does not answer the V10 handshake, the error says to try protocol V20:
  DK-8-KZ units with newer firmware need it. README and protocol notes no longer call V10
  the protocol of every DK-8-KZ.

### Verified on hardware

- DK-8-KZ, V10 firmware, 15/11/2026, with the 0.1.0 program: `detect`, `reset`, `upload`,
  `box`, `center`, and `engrave --print-mode line --stroke 2` on `examples/badge.png`: three
  jobs in a row without a restart, 133 s against 129 s estimated, all parts readable; and
  `engrave --print-mode split --burn 30` on the same picture, with a cut across a filled
  ring: 441 s against 439 s estimated.

## [0.1.0] - 2026-11-15

First release.

### Added

- Image preparation as in the original NEJE V3.6 program: shrink to the 490×490 work area,
  grey, black and white with the Otsu threshold or NEJE's dithering. Pictures, text
  (built-in font) and G-code drawings can be combined, rotated and shrunk.
- Serial control of the engraver: detection, erase, upload, start, pause, progress and end
  of job, for protocol V10 (DK-8-KZ) and, untested on hardware, V20, V21 and V30.
- Print modes: single job, split in vertical bands engraved one after the other, and line
  art with a stroke of 1 to 6 pixels. Each has a description, a picture of the plan (empty
  space crossed and saved, cuts) and a time estimate, in `neje preview` and in the window.
- `neje` command line and `neje-gui` window, in English and Italian, following the system
  theme. Commands that switch the laser on ask for confirmation.
- `neje doctor` and a banner in the window detect a missing driver binding or permission
  on the serial port and can install the udev rule.
- Virtual engraver (`neje simulate`) to try everything without the machine.
- Packages: AUR (`neje`, `neje-bin`), archives for Linux and Windows, `install.sh` for a
  per-user installation, udev rule with `uaccess`.

### Verified on hardware

- On a DK-8-KZ with V10 firmware (14–15/11/2026) the commands, the image format, the timing
  model and the split in jobs were measured with the Python prototype and scripts that send
  the same bytes as this program (see `docs/PROTOCOL.md`).
- This program itself has not driven a real engraver yet; the line art it generates has
  not been engraved; the Windows build has never been tried with an engraver.
