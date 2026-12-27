# The Perplexity of Haruhi Suzumiya — English Translation

*Suzumiya Haruhi no Tomadoi* (涼宮ハルヒの戸惑) · PlayStation 2 · Unofficial fan translation

[Project website](https://murilox61.github.io/haruhi-tomadoi-translation/) · [Browse releases](https://github.com/muriloX61/haruhi-tomadoi-translation/releases) · [Report a problem](https://github.com/muriloX61/haruhi-tomadoi-translation/issues/new)

Play the Japanese PS2 game in English with the original Japanese voices, artwork and gameplay. The portable patcher creates a new ISO from your own Japanese disc image. The game is not included.

**1.0 RC1 is ready for playtesting.** All 28,687 extracted dialogue records have been translated and reviewed in context. Full playthrough testing is pending. Preview 7 is the previous public preview. Check the Releases page for available builds.

## What's changed since Preview 7

- Completed the dialogue review, bringing the total to 1,458 editorial corrections across all review passes.
- Adjusted line breaks and font selection in 66 messages to keep letters inside the dialogue boxes.
- Updated the save list, interval menu descriptions and tutorial graphics, including ATK and DEF.
- Repositioned English captions alongside the Japanese opening title and manifesto and updated the optional external subtitles.
- Restored the original Japanese credits in the main game and minigames to preserve names and roles exactly as written.

## Install the patch

You need a clean ISO from your Japanese PS2 DVD (**SLPS-25822**, executable `SLPS_258.22`) and at least **3.1 GB** of free space for the output. Keep your original ISO and back up your saves.

1. Open [Releases](https://github.com/muriloX61/haruhi-tomadoi-translation/releases) and expand **Assets** under the version you want. For RC1, choose the portable archive below. Both packages work offline and include Python.
2. Extract the entire archive into a new folder and launch the patcher.

   | Platform | RC1 archive | Launch |
   | --- | --- | --- |
   | Windows 10/11 x64 | `Haruhi_English_1.0_RC1_Windows_x64.zip` | Double-click `HaruhiPatcher.exe` |
   | Linux x86-64 | `Haruhi_English_1.0_RC1_Linux_x86_64.tar.gz` | Run `./HaruhiPatcher` from the extracted folder |

3. Choose whether to add English captions to signs in the opening and ending movies. Leave this option off to keep the original movies unchanged.
4. Select the clean Japanese ISO and a **new output filename**. Even if you played Preview 7, always start from the original ISO.
5. Wait for verification to finish. Boot the new ISO from the title screen. Avoid loading an emulator save state made with another build.

The Windows executable is unsigned. Linux requires a recent glibc-based distribution and X11 or XWayland for the graphical interface. For command-line use, see the instructions in the package. The separate Source ZIP and GitHub's automatic source archives are intended for developers.

## Translation coverage

| Area | RC1 coverage |
| --- | --- |
| Story, events and choices | English dialogue with proportional lettering and revised wrapping |
| Menus, tutorials and minigames | Partially localized. Some text and artwork remain in Japanese. |
| Opening narration | Seven scripted English captions |
| Opening and ending movies | Four optional captions for on-screen writing. These do not cover all speech or song lyrics. |
| Voices and credits | Original Japanese preserved |

## Testing and feedback

Both movie options passed full-size synthetic disc tests. The Linux executable created and verified a test image. Windows scripts passed command-line checks under Python 3.13 on Linux. Native Windows execution, interactive file selection, full PCSX2 playthroughs, audio synchronization and physical PS2 testing with OPL still need verification.

[Open an issue](https://github.com/muriloX61/haruhi-tomadoi-translation/issues/new) for awkward dialogue, clipped text, missing translations, subtitle timing problems or crashes. Keep spoilers out of the title and include as much of the following as possible.

- Patch version, movie caption setting and operating system
- PCSX2 version and renderer or your PS2 and OPL setup
- Route, scene or minigame, steps to reproduce and whether you loaded a save state
- A full 4:3 screenshot or a short clip for timing problems

Some dialogue deliberately ends mid-sentence. If a line looks cut off, include the last visible words so we can check the script against the screen. Please leave disc images, extracted game archives and executables out of reports.

## Credits and licenses

This independent fan project is unaffiliated with the original developers, publishers and rights holders. The original game, characters, artwork and audio belong to their respective owners.

The patch uses modified lettering based on Open Sans Semibold (Apache 2.0) and Nunito Bold (SIL Open Font License 1.1). The corresponding notices are included in the downloads.
