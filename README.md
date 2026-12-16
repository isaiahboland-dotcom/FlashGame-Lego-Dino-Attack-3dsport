# Lego Dino Attack 3DS

[![Latest release](https://img.shields.io/github/v/release/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport?label=release)](https://github.com/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/total)](https://github.com/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/releases)
[![Release build](https://img.shields.io/github/actions/workflow/status/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/release.yml?label=release%20build)](https://github.com/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/actions/workflows/release.yml)
![Platform: Nintendo 3DS](https://img.shields.io/badge/platform-Nintendo%203DS-d12228)
![Launcher: Linux and Windows (untested)](https://img.shields.io/badge/launcher-Linux%20%7C%20Windows%20(untested)-informational)
[![Rust version](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fisaiahboland-dotcom%2FFlashGame-Lego-Dino-Attack-3dsport%2Fmain%2Flauncher%2FCargo.toml&query=%24.package%5B%27rust-version%27%5D&label=rust&prefix=%E2%89%A5)](launcher/Cargo.toml)
[![License: MIT](https://img.shields.io/github/license/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport)](LICENSE.md)

An unofficial port for the Nintendo 3DS of the original Flash game
Lego Dino Attack. This repository supplies the port and build tools. **You must
supply your own copy of the original game files**; the game, its artwork, and
its audio are not included. The build extracts assets from those files and
embeds them in the generated executables. Do not publish those generated files
as a substitute for supplying the original game.

**AI disclosure:** This codebase, its build scripts, and its documentation were
written by AI assistants under the project owner's direction. Behavior was
reconstructed from the game files and refined through player testing; it is
not an official source release or a complete reproduction of the original.

## Quick start

1. Find your own copy of the original game's `DinoAttackGame` folder (the one
   with `Launcher.swf` in it). This project can't provide it.
2. Download the launcher package for Linux or Windows from the
   [latest release](https://github.com/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/releases/latest).
3. Install the programs the build needs, listed in the table below (about 15
   minutes, once).
4. Run the launcher, pick your game folder and your 3DS's SD card, and press
   **Build**. Then start Dino Attack from the Homebrew Launcher.

## Status

All nine levels are playable individually in the development builds. The
campaign, save progression, audio, and recent rendering fixes still need a
complete playthrough and further hardware testing. Some mechanics and animation
timings are approximations, and the original ending movies are not implemented.

## Build from your files

### The easy way: the launcher

The launcher is a window that runs the build for you. Download the
`DinoAttack-Launcher-<version>-linux.tar.gz` or `-windows.zip` package from the
[releases page](https://github.com/isaiahboland-dotcom/FlashGame-Lego-Dino-Attack-3dsport/releases) and unpack it, or build the launcher from source with
`cargo build --release --manifest-path launcher/Cargo.toml`.

**The release packages don't include everything the build needs.** They
contain the launcher, the build scripts, FFDec, and the `.cia` tools, but you
install these yourself (about 15 minutes, once):

| Needed for | Windows | Linux (Arch) | Linux (Debian/Ubuntu) |
| --- | --- | --- | --- |
| Python 3 with Pillow and NumPy | `winget install Python.Python.3.12`, then `py -3 -m pip install -r requirements.txt` in the package folder | `sudo pacman -S python-pillow python-numpy` | `sudo apt install python3-pil python3-numpy` |
| Java 8 or newer (runs FFDec) | `winget install EclipseAdoptium.Temurin.21.JDK` | `sudo pacman -S jre-openjdk-headless` | `sudo apt install default-jre-headless` |
| FFmpeg | `winget install Gyan.FFmpeg` | `sudo pacman -S ffmpeg` | `sudo apt install ffmpeg` |
| devkitPro's 3DS tools (`3ds-dev`) | Install the devkitPro Updater from [devkitpro.org](https://devkitpro.org/wiki/Getting_Started) and select the 3DS development tools | Install devkitPro's pacman (see [devkitPro pacman](https://devkitpro.org/wiki/devkitPro_pacman)), then `sudo dkp-pacman -S 3ds-dev` | the same as Arch |

Open a new terminal after installing so the programs are on PATH. The package
names are the usual ones but can differ between distributions and versions.

Then:

1. Run `dino-launcher` (`dino-launcher.exe` on Windows). Keep it in the folder
   it came in, next to `build.py`, `tools/` and `ffdec_26.4.0/`.
2. The launcher looks for each program above by itself and shows what it
   found on the **Settings** tab. The log on the **Build** tab says what's
   missing, and Build stays disabled until the core programs are found.
3. If a program is somewhere unusual (devkitPro in a custom folder, Python in
   a virtual environment, and so on), set its path on the **Settings** tab with
   **Browse...**. Clear a field and press **Automatic** to go back to finding it
   by itself. Settings are saved in `%APPDATA%\dinoattack-3ds-launcher\settings.txt`
   on Windows and `~/.config/dinoattack-3ds-launcher/settings.txt` on Linux.
4. Pick your `DinoAttackGame` folder (the one that contains `Launcher.swf`),
   pick your SD card, tick `.3dsx` and/or `.cia`, and press **Build**. The
   first build converts all nine levels and takes a while; later builds are
   faster.

The launcher copies `3ds/dinodino.3dsx` and `cias/dinodino.cia` to the card and
leaves your saves in `3ds/dinodino/` alone. The `.cia` option is experimental,
and the Windows build is untested. `dino-launcher --check` prints where each
program was found, which helps when something is missing.

### Command line

The build pipeline has been developed on Linux. You need:

- Python 3, [Pillow and NumPy](requirements.txt), Java, and FFmpeg on PATH.
- [devkitPro](https://devkitpro.org/wiki/Getting_Started), including devkitARM,
  libctru, citro2d, citro3d, and the 3DS tools. The default installation is
  `/opt/devkitpro`; set `DEVKITPRO` and `DEVKITARM` for another location.
- [JPEXS FFDec](https://github.com/jindrapetrik/jpexs-decompiler), tested with
  version 26.4.0. You need the `ffdec.jar` from its distribution.
- For CIA output, [makerom](https://github.com/3DSGuy/Project_CTR/tree/master/makerom)
  and [bannertool](https://github.com/carstene1ns/3ds-bannertool) on PATH or
  placed in `tools/` as executables. They are not included in this repository.

Install the Python dependencies once:

```sh
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -r requirements.txt
```

Then run **one command** from the repository root, replacing both paths with
locations on your machine. Keep the quotes if either path contains spaces:

```sh
python3 build.py "/path/to/DinoAttackGame" --ffdec "/path/to/ffdec/ffdec.jar"
```

This creates `build-output/dinodino.3dsx` and `build-output/dinodino.cia`.
To build just one format, add `--3dsx-only` or `--cia-only`:

```sh
python3 build.py "/path/to/DinoAttackGame" --ffdec "/path/to/ffdec/ffdec.jar" --3dsx-only
python3 build.py "/path/to/DinoAttackGame" --ffdec "/path/to/ffdec/ffdec.jar" --cia-only
```

You can set `FFDEC_JAR` once instead of passing `--ffdec` each time:

```sh
export FFDEC_JAR="/path/to/ffdec/ffdec.jar"
python3 build.py "/path/to/DinoAttackGame"
```

Use `--output-dir` to choose another output directory, and `--makerom` and
`--bannertool` to specify those executables explicitly. Run `python3 build.py --help` for all options.
The output directory must be outside the original game folder. The first build
extracts and converts all nine levels and can take a while.

Your game folder must contain the original files in this layout:

```text
DinoAttackGame/
  Launcher.swf  intro.swf  main.swf  mobile.swf
  soundmain.swf  soundgame.swf
  player/hammer.swf  player/predator.swf  player/typhon.swf
  editor/decor/bclip.swf  editor/decor/fclip.swf
  editor/maps/mtrx1.swf ... editor/maps/mtrx9.swf
```

The builder checks for these files, but other game versions may have different
assets or structures and are not guaranteed to work. See the [build
notes](docs/BUILDING.md) for installation, prerequisites, troubleshooting,
and the separate development selector.

## Playing

Copy the `.3dsx` to your SD card and launch it through the Homebrew Launcher.
The `.cia` can be installed with a title manager such as FBI on a suitably
configured 3DS and started from the HOME Menu. Both formats use the same
campaign saves.

The main menu offers **Play**, **Continue**, and **Level Select**. Play starts
at level 1. Continue starts at the beginning of the current level; completing a
level saves and unlocks the next one. Level Select offers unlocked levels, and
starting a new game keeps previous unlocks. Press **A** on a completion screen
to advance. **START** returns to the menu.

Drive and steer with the **D-pad**, or steer with the **Circle Pad** and use
**A/B** for forward/reverse. **L/R** fire; hold and release to use charged
weapons after collecting upgrades. **X** uses a bomb and **SELECT** restarts
the current level.

The game uses the original menu theme, vehicle sounds, and selected combat,
pickup, and boss effects. Audio timing and balance still need 3DS testing.
There is no background music during normal gameplay, matching the original
launcher behavior. Sound needs the console's DSP firmware at `3ds/dspfirm.cdc`
on the SD card (run the DSP1 homebrew once to create it); the launcher tells you
if it's missing.

## Project documentation

- [Build and installation guide](docs/BUILDING.md)
- [Porting decisions and known limitations](docs/DECISIONS.md)
- [Architecture and asset pipeline](docs/ARCHITECTURE.md)
