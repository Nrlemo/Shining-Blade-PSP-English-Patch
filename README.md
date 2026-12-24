# Shining Blade (PSP): English Patch

![Platform: PSP](https://img.shields.io/badge/platform-PSP-555555)
![Translation: Japanese to English](https://img.shields.io/badge/translation-Japanese%20%E2%86%92%20English-blue)
![Status: release candidate](https://img.shields.io/badge/status-release%20candidate%20(testers%20wanted)-orange)
[![Release: v1.0-rc1](https://img.shields.io/badge/release-v1.0--rc1-yellow)](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/releases)
[![Total downloads](https://img.shields.io/github/downloads/Nrlemo/Shining-Blade-PSP-English-Patch/total?label=total%20downloads&cacheSeconds=300)](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/releases)
[![Open issues](https://img.shields.io/github/issues/Nrlemo/Shining-Blade-PSP-English-Patch?label=issues)](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/issues)

An English fan patch for **Shining Blade** (シャイニング・ブレイド, NPJH-50530 / ULJM-06020), released by SEGA only in Japan on PSP in 2012. It is distributed as an xdelta patch for your own Japanese dump.

<p align="center">
  <img src="screenshots/cover.png" width="600" alt="Shining Blade English Patch">
  <br><sub>Illustration by Tony Taka. Game artwork and logo © SEGA, shown only to identify the game.</sub>
</p>

**Download:** [Releases](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/releases)

> 🧪 **v1.0-rc1 is a release candidate: testers wanted!** It needs much more testing before 1.0. If you play it, please [report what you find](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/issues). Reports from real hardware (PSP with custom firmware, Vita with Adrenaline) are especially welcome, since development has been done on PPSSPP only.

## What is translated

- **Story, side events and conversations**, tutorials, town and battle messages, translated from the Japanese script (about 14,000 text entries).
- **Menus and data:** items, weapons, accessories, materials, bread, Force skills and songs, personalities, quests, character profiles and system messages.
- **Textures:** about 300 images with Japanese text redrawn in English, including chapter and quest cards, victory and defeat conditions, menu labels, location names and song titles.
- **Startup:** a dedication screen replaces the legal notice.
- **Video:** English subtitles for the captions in the credits video. Japanese voices are unchanged.
- **Font:** a new, narrower Latin font.

Character names follow the game's own romanization, and Japanese honorifics are kept.

## Screenshots

Captured on PPSSPP. More in the [full gallery](screenshots/README.md).

| | |
|---|---|
| <img src="screenshots/gallery/02-title-menu.png" alt="Title menu"><br><sub>Title menu</sub> | <img src="screenshots/gallery/07-dialogue.png" alt="Story dialogue"><br><sub>Story dialogue</sub> |
| <img src="screenshots/gallery/08-character-intro.png" alt="Character introduction"><br><sub>Character introduction</sub> | <img src="screenshots/gallery/04-chapter-1-card.png" alt="Chapter 1 card"><br><sub>Chapter 1 card</sub> |
| <img src="screenshots/gallery/14-world-map-town.png" alt="World map: town"><br><sub>World map: town</sub> | <img src="screenshots/gallery/16-quest-info.png" alt="Quest briefing"><br><sub>Quest briefing</sub> |
| <img src="screenshots/gallery/18-battle-map.png" alt="Battle map"><br><sub>Battle map</sub> | <img src="screenshots/gallery/22-result-items.png" alt="Battle result: items"><br><sub>Battle result: items</sub> |
| <img src="screenshots/gallery/24-status-personality.png" alt="Status: personality"><br><sub>Status: personality</sub> | <img src="screenshots/gallery/28-item-shop.png" alt="Item shop"><br><sub>Item shop</sub> |

## Installation

You need **your own copy** of the Japanese game. No game image or game data is distributed here, only a patch.

**1. Check your base ISO**

| File | MD5 | Size |
|---|---|---|
| Japanese ISO, required base, matches redump | `788d75d479b2feb2aa688bc2dc75c7d1` | 1,013,415,936 B |
| `ShiningBlade_PSP_EN_v1.0-rc1.xdelta` | `93bed77fb2937db792f5153a6bde2134` | 55,397,680 B |
| Patched ISO (result) | `6de95e0587410bc8ac1663ceb3fae3ce` | 1,013,757,952 B |

**2. Download** the `.xdelta` file from the [Releases page](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/releases).

**3. Apply it**

- **Windows / macOS / Linux (GUI):** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
- **Command line:**

```sh
xdelta3 -d -s "Shining Blade (Japan).iso" ShiningBlade_PSP_EN_v1.0-rc1.xdelta "Shining Blade (English).iso"
```

Your original ISO is never modified. You can check any file with `scripts/verify_md5.sh <file> <md5>`.

**4. Play** on PPSSPP, or on hardware that loads ISOs.

> ℹ️ The patched game installs its data to its own folder, so data installed by the Japanese game is not reused. If you want the install option, install again from the title menu.
>
> 💾 Use in-game saves. Emulator save states from the Japanese game or other builds will not work correctly.

## How it was translated

The translation was made with AI assistance (Anthropic's Claude, through Claude Code), from the Japanese text. No other translation was used as a source.

| Step | Model | Reasoning effort |
|---|---|---|
| Speech profile for each character | Claude Opus | high |
| Glossary: term extraction, translation and recommendations | Claude Opus | high |
| Translation, in batches, with glossary and profiles | Claude Sonnet | medium |

Name and style decisions were made by the maintainer.

**Reviews, comparing English against Japanese:**

| Pass | Scope | Model | Effort |
|---|---|---|---|
| 1 | Chapters 1–6 | Claude Opus | high |
| 1 (cont.) | Chapters 7–10, side events, conversations, tutorials, menus and data tables | Claude Opus | default |
| Targeted | English lines using "he" or "she" | Claude Sonnet | default |

So the text has had **one full review pass** (1,821 entries corrected). In-game testing has been partial.

## Known issues

- Many screens, battles and side content have not been checked in-game. The latest layout fixes are among them.
- Tutorial pictures, song lyrics, staff names in the credits and the game logo are still in Japanese. So is the title shown in the PSP menu.
- Some names are shortened to fit, and a few labels are tight (for example the "Song" tab).
- The quest title "First Comeback Battle" may appear off-centre.
- If you find cut-off or overlapping text, Japanese left on screen or an odd line, please report it.

## Reporting problems

Please [open an issue](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/issues) with a screenshot, where it happened, the patch version and how you ran it (PPSSPP version, or console model and firmware). Please do not attach game files.

## Acknowledgements

- [redump.org](http://redump.org/): dump verification.
- The players who shared the save files used for testing.
- [PPSSPP](https://www.ppsspp.org/): emulator and debugger.
- [Ghidra](https://ghidra-sre.org/) with [ghidra-allegrex](https://github.com/kotcrab/ghidra-allegrex): executable analysis.
- [pspdecrypt](https://github.com/John-K/pspdecrypt) and libkirk: decryption of the executable and game data.
- [xdelta3](https://github.com/jmacd/xdelta): patch format.
- [FFmpeg](https://ffmpeg.org/), [Python](https://www.python.org/) and [Pillow](https://python-pillow.org/): video, tooling and textures.
- [Noto Sans and Noto Serif](https://fonts.google.com/noto) (SIL OFL): font, textures and subtitles.
- [Claude Code](https://claude.com/claude-code): reverse engineering, tools and translation.

## Support

| Report issues | Support development |
|:---:|:---:|
| <img src="screenshots/qr_github.png" width="180" alt="QR code for the GitHub issues page"> | <img src="screenshots/qr_bmc.png" width="180" alt="QR code for Buy Me a Coffee"> |
| [GitHub Issues](https://github.com/Nrlemo/Shining-Blade-PSP-English-Patch/issues) | [buymeacoffee.com/Srwa_en](https://buymeacoffee.com/Srwa_en) |

<a href="https://www.buymeacoffee.com/Srwa_en" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" style="height: 60px !important;width: 217px !important;"></a>

## Dedication

The startup screen of the patch is dedicated to **Tony Taka**, the character designer of the game.

This project is also dedicated to [retrogametalk.com](https://retrogametalk.com), its maintainers and users.

## Credits and rights

*Shining Blade* © SEGA. This is an unofficial, non-commercial fan translation, not affiliated with or endorsed by SEGA. No disc image, BIOS or firmware is provided. All trademarks and copyrighted material belong to their owners; the GPL-3.0 [license](LICENSE) of this repository does not cover the game or its assets. Please support the official releases.
