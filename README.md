<h1 align="center">Ujam Virtual Drummer Solid 2 - Acoustic Drum Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-23a5d5?style=flat" alt="Version 2026"></p>

<p align="center"><i>Ujam Virtual Drummer Solid 2 - drum VST plugin, acoustic drum kits, drum MIDI styles, music production software</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ujam Virtual Drummer Solid 2 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Download for Windows 10/11</h2>

<p align="center">
  <a href="https://igorwu06.github.io/ujam-virtual-drummer-solid-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added 12 new style presets to the Pop and Rock collections, selectable from the style browser.
* Fixed a crash that occurred when switching kits during MIDI playback in VST3 hosts.
* Improved sample streaming performance on non-system drives, reducing kit load times by up to 30 percent.
* Removed the legacy 32-bit installer stub from the Windows package; only the 64-bit installer ships now.
* Updated the VST3 bundle to comply with current Windows code-signing requirements.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-01-14 | New style presets, VST3 signing update |
| 2026.1 | 2025-10-06 | Kit switching fix, streaming performance |
| 2025.3 | 2025-06-19 | Mixer preset export, host crash fixes |
| 2025.2 | 2025-03-04 | 64-bit only installer, style browser cleanup |
| 2025.1 | 2025-01-22 | Initial 2025 build, sample path repair |
​
## Core features

* Ships with 5 acoustic drum kits covering pop, rock, and general session work.
* Includes 138 styles with tempo-linked rhythms and switchable groove variations.
* Provides built-in mixer presets for quick balancing without external processing.
* Supports VST3 and VST2 formats in 64-bit Windows DAWs.
* Offers individual kit piece controls for volume, tuning, and decay.
* Maps drum hits to standard GM MIDI note assignments.
* Includes internal parameter automation for styles and kit piece levels.

## Migration from previous versions

The 2026.2 release drops the 32-bit installer stub, so projects that still reference the old 32-bit plugin path must be pointed at the 64-bit VST3 or VST2 build. Kit and style data remain compatible with the previous major version, but mixer presets saved before 2025.2 use the older preset container and are converted on first load.

Before upgrading, copy your custom mixer presets folder from `C:\Users\<user>\AppData\Roaming\UJAM\VirtualDrummerSolid\Presets` to a backup location. After installing the new build, reopen each saved preset once so it is rewritten in the current format. Rescan plugin folders in your DAW if the VST3 entry does not appear automatically.

## FAQ

### Does the 2026.2 release change how drum kits are loaded from the browser?

No. Kit loading works the same way as in 2025.x, though streaming from secondary drives is faster because of the new read-ahead behavior.

### Can I keep using my existing style assignments in old projects?

Yes. Style assignments and tempo locks are stored in the project file and load unchanged in 2026.2.

### Why does the plugin no longer appear under the 32-bit plugin list in my DAW?

The 32-bit build was retired in 2025.2. Only the 64-bit VST3 and VST2 builds are installed now, so 32-bit hosts will not see the plugin.
​
### Do I need to reinstall the sample library after updating?

No. The sample library location is unchanged between 2025.x and 2026.2, and the installer reuses existing content if it is found.

## Notes

UJAM is a trademark of UJAM Music Technology GmbH. Virtual Drummer Solid 2 is developed and published by UJAM; this page documents release history and upgrade steps for the Windows build.

<!-- m:022ef61276 -->

