<h1 align="center">Magix Movie Studio 2026 Platinum - Video Editing and Compositing Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Magix Movie Studio 2026 Platinum - video editing software, multi-track timeline, 4K export, Windows movie maker</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Magix Movie Studio 2026 Platinum on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://mergeio4871.github.io/magix-movie-studio-2026-platinum/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added AV1 hardware encoding to the Export wizard for NVIDIA RTX and Intel Arc GPUs, cutting export times on 4K timelines by roughly a third.
* Fixed an audio drift bug where long projects with mixed 48 kHz and 44.1 kHz clips slipped out of sync after the 30 minute mark on the timeline.
* Improved proxy workflow: proxies are now generated in the background while you keep editing, and the media pool shows a progress ring per clip.
* Removed the legacy Intel Quick Sync v5 export path from the encoder list, since it is no longer maintained on current drivers.
* Added HEIF and AVIF still image support to the media pool and title designer, including EXIF orientation handling.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3.2 | 2026-06-18 | AV1 hardware export, background proxy generation, HEIF import fix |
| 2026.3.1 | 2026-05-27 | Timeline zoom presets, color grading LUT browser, crash on undo |
| 2026.3 | 2026-05-06 | New motion tracking panel, 10-bit preview, GPU decode fixes |
| 2026.2.4 | 2026-04-14 | Audio sync drift fix, multicam sync tolerance, installer repair |
| 2026.2 | 2026-03-11 | HDR10 export profiles, nested timelines, faster project open |
​
## Core features

* Edit on a multi-track timeline with unlimited video, audio, and effect tracks.
* Composite layers with blend modes, masks, chroma key, and picture-in-picture through the Compositing panel.
* Apply color correction and grading with primary wheels, curves, LUTs, and scopes in the Color Grading workspace.
* Export to MP4, MOV, MKV, and HEVC up to 4K, with hardware encoding on supported GPUs.
* Record narration and mix audio with ducking, EQ, compressor, and loudness normalization in the Audio panel.
* Import footage from cameras, phones, and action cams, with proxy generation for high bitrate sources.
* Create titles and lower thirds in the Title Designer, with templates and keyframed text animation.
* Use multicam editing to sync multiple angles by audio waveform and switch between cameras on the timeline.

## Migration from previous versions

Magix Movie Studio 2025 project files (.msp) open in 2026 Platinum through a one time conversion, and the converted project is saved as .msp with the new version stamp. Legacy title templates and effect presets from 2025 are imported into the new preset library, but custom keyboard layouts are not carried over and must be recreated. The legacy DVD Architect style disc authoring module is no longer included; existing disc projects open as read-only references.

Before upgrading, open your project in 2025 and run File > Backup Project to a folder outside the default project directory, then export any custom keyboard layouts via Preferences > Keyboard > Export. Install 2026 Platinum alongside 2025, launch it once, and confirm the Import Settings dialog picks up your preset library; after that, you can uninstall 2025 without affecting the 2026 installation.

## FAQ
​
### Do older .msp projects keep their effect keyframes after conversion?

Yes. Keyframes on color, transform, and audio effects are preserved during conversion, though custom effect chains built from third party OFX plugins may prompt for the plugin again on first open.

### Can I run 2026 Platinum alongside Movie Studio 2025 on the same machine?

Both versions install to separate directories and register their own file associations. The 2026 installer asks which version owns .msp files by default, and you can change that later under Preferences > File Types.

### Which GPUs get hardware encoding for AV1 export?

NVIDIA RTX 40 series and newer, Intel Arc and Iris Xe with driver 31.0.101 or later, and AMD Radeon RX 7000 series. On other hardware the Export wizard falls back to software encoding with a visible warning.

### Are the HDR10 export profiles available on every project?

HDR10 export requires a 10-bit timeline and a GPU that supports 10-bit hardware encoding, otherwise the profile is disabled in the Export wizard with a tooltip explaining the unmet requirement.

## Notes
​
Magix and Movie Studio are trademarks of Magix GmbH. Windows is a trademark of Microsoft Corporation. Feature availability, encoder support, and hardware acceleration depend on the installed build, graphics driver version, and project settings. Screenshots and release dates in this document reflect the 2026 Platinum release line.

<!-- m:90b452f6f8 -->
