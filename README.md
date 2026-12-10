# elektron-mod
# Digitakt LED colours

A custom LED theme editor, per-track colours, light effects and a standby light show for the **Elektron Digitakt MKI running OS 1.54**. The Elekloader mod adds theme selection, per-colour-family RGB editing, trig-key previews, and optional idle animations, with user settings saved across restarts.

> **Device compatibility:** Version 1.2 has been **tested on a physical Digitakt MKI running OS 1.54**. Firmware modding always carries risk: keep a stock OS image and a project backup.

## Features

- **New in 1.2:** LED LOCKS (steps with p-locks glow their own colour), SCALE LIGHTS in the chromatic keyboard (LED SCALE and LED ROOT), LED LFO (the LFO key pulses with the track's LFO), the MOOD LAMP standby show, and LED FX SLOW (a slow colour wash behind your trigs).
- **New in 1.1.3:** fixes the trig keys going dark after a machine switch when DIGIARCADE or VISUALS isn't in the build (1.1.2), TRK n COLOR rows now preview on the trig keys, and the standby show reads the AMP envelope (1.1.1).
- **New in 1.1:** **BLOOM**, a standby show that grows itself (a cellular automaton on the 16 trig keys, each lit in the colour of its age). While recording, only RIPPLE shows: BREATH and the screensaver lights wait.
- **New in 1.0:** the trig keys light up for every **DIGIARCADE** game ([DigiArcade](https://github.com/ceredmeat/DigiArcade)) and follow the **VISUALS** screensavers.
- **In 0.9:** **LED FX**: HEAT (a live heat map of the pattern on the trig keys, paused while recording, following the DJ filter when djfilter 0.6+ is in the build), RIPPLE and BREATH. Fixes: quick mute (TRK + FUNC) shows the green/red mute colours (thanks to pituzinho for the report), and editing CUSTOM red shows even when the active track has its own colour.
- **How the colours work** (and why a track colour also recolours REC and some menu keys) is explained in [the mod's README](digitakt-ledcolors/README.md).
- All LED rows fold under one **LED COLORS** section in SETTINGS (0.5).
- **Per-track colours (0.4):** each of the 16 tracks gets its own trig colour (TRK n COLOR rows, or hold TRK and press LEFT/RIGHT); hold TRK to see every track's colour.
- Six built-in looks: PINK, SOFT, LAVENDER, OCEAN, SUNSET, and STOCK, plus CUSTOM.
- Eleven editable colour families, with red, green, and blue channels adjustable from 0 to 31, previewed on the trig keys.
- Eleven idle light shows: COMET, RAINBOW, BREATHE, RAIN, SCANNER, SPARKLE, WAVE, HEARTBEAT, FIREWORKS, LITESHOW and BLOOM, with wake-on-first-input behavior.
- Saved settings, including custom colours, restored at startup.
- Digitakt MKI OS 1.54, Elekloader **core** 4.4 or later and **seq-events** (needed since 0.6). **djfilter** 0.6+ is optional.

![Theme colour preview](themes_preview.png)

## Project files

| File | Purpose |
|---|---|
| `ledc.c`, `ledc.s` | Mod source |
| `common/heapbuf.h` | A shared helper the source includes (a heap buffer for saving) |
| `mod.json` | Elekloader build and patch configuration |
| `ledcolors-1.2.elemod` | Packaged mod for Elekloader |
| `README.md` (in the mod folder) | How it works, every setting, FAQ |
| `themes_preview.png` | Approximate theme preview |
| `LICENSE` | GNU GPL v2 (this project is GPL-2.0-or-later) |

The full firmware `.syx` is intentionally not included. It contains Elektron firmware; this repository distributes the mod package and source only.

## Installation notes

Use Elekloader with the required core version and a compatible **Digitakt MKI OS 1.54** base. Keep a known-good stock firmware image and a backup of your projects before attempting any firmware modification. The packaged mod is not a substitute for checking Elekloader's current instructions and device compatibility.

The mod changes firmware code and writes one 512-byte block at eMMC block `0x60000` for its settings. The source describes this location as outside the stock firmware's normal writes; that storage assumption has not been independently verified here. Use at your own risk and keep a recovery path available.

## License

The source, configuration, and packaged mod in this repository are licensed under the **GNU General Public License v2.0 or later** (GPL-2.0-or-later), the same licence as Elekloader, which the mod is built on. See [LICENSE](LICENSE). The licence does not cover Elektron firmware, trademarks, or other third-party materials.

Copyright (c) 2026 CERELYDAT
