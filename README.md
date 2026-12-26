# The Perplexity of Haruhi Suzumiya — English Translation

**Suzumiya Haruhi no Tomadoi | PlayStation 2 | Unofficial fan translation**

[Download the patch](https://github.com/muriloX61/haruhi-tomadoi-translation/releases) · [Report an issue](https://github.com/muriloX61/haruhi-tomadoi-translation/issues)

## About

This project aims to make the Japanese-exclusive PlayStation 2 game *The Perplexity of Haruhi Suzumiya* accessible to English-speaking players while preserving the original Japanese voice acting, artwork, gameplay, and presentation wherever possible.

The translation is currently available as a work-in-progress preview. The goal is a complete, polished English localization with natural dialogue, consistent terminology, and text that fits the game's original interface.

## Translation progress

**Current preview: 0.9 Preview 7**

| Area | Status |
| --- | --- |
| Extracted story and event dialogue | 28,687 records translated |
| Full contextual proofreading | 9,209 / 28,687 records (32.1%) |
| Menus and interface | Partially translated |
| Minigames, tutorials, and credits | Partially translated |
| Opening narration | Seven scripted English captions |
| Opening and ending movies | Selected on-screen text captioned |
| Complete playthrough testing | Pending |

The percentage above measures full contextual proofreading of the extracted dialogue. It is not a percentage of the entire game or a measure of runtime testing.

## Features

- English story dialogue and dialogue choices.
- Localized interface text, menu labels, tutorials, minigame text, and selected credits.
- Improved text layout, proportional lettering, and line wrapping using the game's native rendering.
- Original Japanese audio retained.
- Optional English captions for selected on-screen writing in the opening and ending movies.
- Portable offline patching tools for Windows and Linux.

## Downloads and installation

Download the archive for your operating system from the [Releases page](https://github.com/muriloX61/haruhi-tomadoi-translation/releases). No separate Python installation or internet connection is required.

### Requirements

- Your own original Japanese PS2 disc image in ISO format, game ID **SLPS-25822** (executable `SLPS_258.22`).
- At least 3.1 GB of free disk space for the patched image.
- Windows 10/11 (64-bit) or a recent glibc-based Linux distribution (x86-64).

### Windows

1. Download and extract the Windows ZIP archive.
2. Run `HaruhiPatcher.exe`. Keep the bundled runtime folder alongside it.
3. Choose whether to include the optional movie captions.
4. Select the original Japanese ISO and choose a new output filename.
5. Wait for verification to finish.

The Windows launcher is currently unsigned and may display a Windows security prompt.

### Linux

1. Download and extract the Linux archive.
2. Open a terminal in the extracted folder and run:

   ```bash
   chmod +x HaruhiPatcher
   ./HaruhiPatcher
   ```

3. Choose the movie-caption option, select the original Japanese ISO, and choose a new output filename.

The graphical interface requires an X11 or XWayland desktop. A command-line mode is also available, including on systems without a graphical session. See the documentation included with the patch.

### Playing the game

Open the generated ISO in your PS2 emulator, such as PCSX2, and boot from the title screen. The original image remains unchanged.

- Always apply new releases to an unmodified Japanese ISO.
- Avoid loading emulator save states created with older patch versions.
- If movie playback issues occur, generate a new patched ISO with movie captions disabled.

## Compatibility and known issues

The patch modifies the original PS2 game and does not require an emulator-specific translation overlay.

| Platform | Compatibility status |
| --- | --- |
| PCSX2 | Playtesting in progress. A complete playthrough of the current preview is pending. |
| Original PlayStation 2 hardware | A project target. Physical hardware validation is pending. |
| Windows patcher | Standalone build available. Windows runtime testing is pending. |
| Linux patcher | Standalone build available. Offline synthetic ISO verification passed. |

Some dialogue still needs proofreading. Japanese text may remain in artwork, menus, and less common minigame variants. Text clipping, layout issues, and inconsistent translations may also occur in untested scenes. The movie captions currently cover selected written text, with spoken dialogue in uncaptioned cutscenes awaiting further investigation.

## Roadmap

- [ ] Finish contextual proofreading of the complete dialogue.
- [ ] Review remaining untranslated interface text and artwork.
- [ ] Refine fonts, dialogue boxes, line breaks, and subtitle placement.
- [ ] Investigate subtitles for currently uncaptioned spoken dialogue.
- [ ] Test all character routes, minigames, and endings.
- [ ] Verify compatibility on original PS2 hardware.
- [ ] Prepare the first stable English release.

A native PC port or recompilation may be explored separately in the future. The current project focuses on the PS2 translation.

## Feedback and contributions

Playtesting and feedback are welcome. If you encounter a translation error, untranslated text, graphical issue, crash, or subtitle timing problem, please [open an issue](https://github.com/muriloX61/haruhi-tomadoi-translation/issues/new).

When possible, include:

- Patch version and platform.
- Game route, scene, or minigame.
- The affected dialogue or a description of the problem.
- A screenshot of the full game frame, or a short video for timing issues.
- Whether you started from a fresh boot or loaded a save state.
- For emulator users, the PCSX2 version and renderer.

Please avoid story spoilers in issue titles and do not upload full game images or extracted game archives.

## Credits and disclaimer

This is an independent, unofficial fan translation project and is not affiliated with the original developers, publishers, or rights holders.

All rights to the original game and its characters, artwork, and audio belong to their respective owners. The project distributes patching tools and localization data. A copy of the original Japanese game is required.

The patch uses modified lettering based on Open Sans Semibold (Apache 2.0) and Nunito Bold (SIL Open Font License 1.1). The corresponding notices are included with the downloads.
