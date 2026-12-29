# Serious Sam Classic — native arm64 for Apple Silicon

Native **The First Encounter** and **The Second Encounter** for Apple Silicon Macs, built from the
[SeriousSamClassic](https://github.com/tx00100xt/SeriousSamClassic) 1.10.7 source
(commit [`80b9893`](https://github.com/tx00100xt/SeriousSamClassic/commit/80b9893e5b74e5a2160eaf63e6d6b3f3981dfbbd)).
The engine is compiled to **arm64** with Apple Clang and uses the original OpenGL renderer plus SDL2.

No Rosetta 2, no Wine, no virtual machine. This repository contains only a patch, installer and
helper files — **no game data**. You need your own copy of the game(s) you install; one part or
both.

Primary repository: [GitHub](https://github.com/totalfractal/serious-sam-classic-macos).
Mirror: [GitVerse](https://gitverse.ru/fractal_dev/serious-sam-classic-macos).

<p align="center">
  <img src="screenshots/cover-tfe.jpg" width="45%" alt="Serious Sam Classic: The First Encounter — cover art">
  <img src="screenshots/cover-tse.jpg" width="45%" alt="Serious Sam Classic: The Second Encounter — cover art">
</p>

| The First Encounter | The Second Encounter |
|---|---|
| ![TFE gameplay](screenshots/tfe-2560x1440-gameplay.jpg) | ![TSE gameplay](screenshots/tse-2560x1440-gameplay.jpg) |

*In-game screenshots: native arm64 build, macOS 26.5.2, M1 Pro.*

## Requirements

- Apple Silicon Mac (M1 or newer), macOS 11+.
  Tested on M1 Pro / macOS 26.5.2; older macOS versions were not tested at runtime.
- Xcode Command Line Tools: `xcode-select --install`
- [Homebrew](https://brew.sh). The script installs missing formulae:
  `cmake sdl2 bison flex libogg libvorbis zlib-ng` (and `git` if needed).
- Your own purchased game data:
  - **Steam 41050** — Serious Sam Classic: The First Encounter — folder with `1_00c.gro`
  - **Steam 41060** — Serious Sam Classic: The Second Encounter — folder with `SE1_00.gro`
- About 2 GB free disk space (the game data is copied into the build tree).

You can install only one part — the other game is not required. By default the installer builds
every game whose data it finds; use `--only tfe` or `--only tse` to restrict it to one.

These Steam apps are Windows-only. Copy the game folders from a Windows install, or obtain them
with SteamCMD on a supported platform, for example:

```sh
steamcmd +@sSteamCmdForcePlatformType windows +login <steam-login> \
  +app_update 41050 validate +app_update 41060 validate +quit
```

Only the folder with `*.gro`, `Levels/`, `Help/` and the rest of the game content is needed. The
installer never downloads the games and never asks for your Steam password.

## Quick installation

One line in Terminal:

```sh
curl -fsSL https://raw.githubusercontent.com/totalfractal/serious-sam-classic-macos/main/quick-install.sh | bash
```

The script looks for the game data in the usual places (Steam, `~/Downloads`, `~/Desktop`,
`~/Documents`, `~/Games`) and in the already-installed tree. If the files are somewhere else,
pass the folder(s) — a folder with `1_00c.gro`/`SE1_00.gro`, or a parent folder containing both
games:

```sh
curl -fsSL https://raw.githubusercontent.com/totalfractal/serious-sam-classic-macos/main/quick-install.sh \
  | bash -s -- "/path/to/Serious Sam Classic TFE" "/path/to/Serious Sam Classic TSE"
```

Or clone this repository and run the installer locally:

```sh
git clone https://github.com/totalfractal/serious-sam-classic-macos.git
cd serious-sam-classic-macos
bash quick-install.sh
```

Options:

```
--res 2560x1440   set the initial video mode (WxH)
--only tfe|tse    build only one part
--root DIR        install/build directory
--no-links        do not create shortcuts in ~/Applications
--skip-deps       do not run brew install for missing dependencies
--clean           remove build/ and stage/ and rebuild from scratch
--help
```

### Only one game

If you have only one of the two games, just let the installer find it or pass its folder:

```sh
curl -fsSL https://raw.githubusercontent.com/totalfractal/serious-sam-classic-macos/main/quick-install.sh \
  | bash -s -- --only tfe -- "/path/to/Serious Sam Classic TFE"
```

The same works for `--only tse`. Without `--only`, both games are built if both are found. The
other game is not built, its data is not copied, and no shortcut for it is created. If it was
already installed earlier, its files are left as they were.

### What the installer does

1. Checks Apple Silicon, Command Line Tools and Homebrew dependencies.
2. Clones `tx00100xt/SeriousSamClassic` at commit `80b9893…` into
   `~/Library/Application Support/SeriousSamClassic-macOS/source/SeriousSamClassic`.
3. Applies [`patches/serioussamclassic-apple-silicon.patch`](patches/serioussamclassic-apple-silicon.patch).
4. Copies your game data into `SamTFE/` and/or `SamTSE/` (without your Windows `Bin/`), builds
   the selected game(s) in Release mode (`arm64`, deployment target 11.0), installs the binaries
   into `Bin/` and links the data files from `Bin/`.
5. Creates the app bundle(s) `apps/SeriousSamTFE.app` and/or `apps/SeriousSamTSE.app` with icons,
   launchers, `Info.plist`, ad-hoc code signature and the usual `~/Applications` shortcuts.
6. Writes `Scripts/MacSettings.ini` for the installed game(s) using the resolution of the main
   display.

Resulting layout with both games installed (default root):

```
~/Library/Application Support/SeriousSamClassic-macOS/
  source/SeriousSamClassic/   # patched upstream source + your game data
    SamTFE/ ...
    SamTSE/ ...
  build/                      # CMake build trees
  apps/SeriousSamTFE.app
  apps/SeriousSamTSE.app
  logs/tfe-last.log
  logs/tse-last.log
  logs/build-tfe.log
  logs/build-tse.log
~/Applications/Serious Sam Classic - The First Encounter.app  → symlink
~/Applications/Serious Sam Classic - The Second Encounter.app → symlink
```

All build/launch logs are kept in the `logs/` directory.

## Controls and video mode

The launcher starts the engine from `Bin/` and passes the generated `MacSettings.ini` with
`+script` **on every launch**:

```
~/Library/Application Support/SeriousSamClassic-macOS/source/SeriousSamClassic/SamTFE/Scripts/MacSettings.ini
~/Library/Application Support/SeriousSamClassic-macOS/source/SeriousSamClassic/SamTSE/Scripts/MacSettings.ini
```

So these values are the source of truth and override what you select in the in-game menu on the
next start. Change them in the file, or re-run the installer with `--res WxH`, for example:

```sh
bash quick-install.sh --res 3456x2160
```

`sam_bWideScreen` is intentionally `0`: the old "Wide screen" switch is a 4:3 letterbox
option. For real 16:9 / 16:10 displays the engine detects the aspect itself and applies the
appropriate FOV correction. The installer detects the main display, uses its native pixel
resolution and snaps 16:9 / 16:10 sizes (for example 3456×2234 → 3456×2160).

The engine writes its own saved games, profiles, controls and shader cache to its standard user
directories:

```
~/Library/Application Support/Serious-Engine/serioussam/       # TFE (SaveGame/, Players/, ...)
~/Library/Application Support/Serious-Engine/serioussamse/     # TSE
```

The installer's own logs are in `~/Library/Application Support/SeriousSamClassic-macOS/logs/`
(`tfe-last.log`, `tse-last.log`, `build-tfe.log`, `build-tse.log`).

## What is fixed in the patch

Base: `tx00100xt/SeriousSamClassic` @ `80b9893e5b74e5a2160eaf63e6d6b3f3981dfbbd` (1.10.7).
The complete diff is in [`patches/serioussamclassic-apple-silicon.patch`](patches/serioussamclassic-apple-silicon.patch).

1. **CMake, both games** — Apple Silicon (`arm64`) is no longer treated as 32-bit ARM despite
   the upstream CMake arm detection. The forced `-O0` / 32-bit ARM flags are dropped, so the
   normal Release flags (`-O2 -fno-delete-null-pointer-checks -fno-unsafe-math-optimizations`)
   apply.
2. **`WorldCollisionGrid.cpp`, both games** — `BoxToGrid()` gets an `__aarch64__` branch using
   `isfinite()` before converting floats to integers. On arm64 an infinite collision sphere
   (the `MovingBrush "Serious Sam Below"` in `Levels/Intro.wld` has an empty brush, radius `inf`)
   saturates to `INT_MAX` and the grid loop scans 64001² cells, freezing the Intro. The new
   branch maps non-finite coordinates to `GRID_MIN`, like the existing 32-bit ARM branch. After
   this fix TFE reaches the main menu from a normal launch.
3. **`Gfx_OpenGL.cpp`, both games** — `GL_SGIS_texture_edge_clamp` is recognized in addition to
   `GL_EXT_texture_edge_clamp`. macOS exposes the edge-clamp extension under the SGIS name; without
   it `GL_CLAMP` samples the black border and produces dark seams between sky polygons. The
   affected textures now use `GL_CLAMP_TO_EDGE`.
4. **Blood and gore menu, both games** — restores the
   **Single Player → Game Options → Blood and gore** toggle: None / Green / Red / Hippie.
   Upstream 1.10.7 only exposed the toggle in TFE's network and split-screen options and
   omitted it from the TSE menu entirely. The patch also adds a **GAME OPTIONS** entry to
   the in-game Options menu (**Esc → Options → Game Options**), and in local single-player
   and split-screen games the session copy (`sp_iBlood` / `sp_bGibs`) is re-synced from
   `gam_iBlood` / `gam_bGibs` every frame — so the choice takes effect immediately, without
   starting a new game. "Hippie" is the classic flower-power mode (flowers and fruit instead
   of blood). Values: `0` none, `1` green, `2` red, `3` hippie. Online network games keep
   the original session behaviour.
5. **Keyboard input, both games** — the SDL key table now maps physical scancodes instead of
   looking up layout-dependent keycodes. Gameplay controls such as WASD, strafing and the
   default `[` / `]` weapon keys therefore work with Russian (or any other) keyboard layout,
   including after switching layout while the game is running. The old table also mapped both
   bracket keys to the same keycode and left Tilde unmapped; those entries are fixed. Console
   toggle and the `Ctrl+G` mouse-grab toggle now check physical Grave and G keys. Bindings are
   positional: on a non-QWERTY layout, `W` means the key at the QWERTY W position. Text fields
   still receive characters according to the active layout.

Plus the glue in this repository: app bundles, launchers, icons, settings generation and the
installer.

## Verified

- **TFE**: normal launch → splash → Intro → main menu → New Game → Hatshepsut → HUD, weapon,
  movement; 2560×1440 (16:9) and 3456×2160 (16:10) displays.
- **TSE**: normal launch → main menu → New Game → opening slideshow → first level
  ("In the Last Episode") → HUD, weapon, movement; 2560×1440.
- Both builds are native `arm64` Mach-O binaries.
- The installer was run end-to-end from a clean install root: fresh clone → patch → build →
  app bundles → TFE menu → New Game → Hatshepsut gameplay.
- Single-game mode was tested for both variants: `--only tfe` and `--only tse` build and
  package only the chosen game.
- Both games show the restored **Single Player → Game Options → Blood and gore** toggle
  on screen (`Hippie` selected).
- With the macOS **RussianWin** layout active, TFE movement (`W`) and opening the console
  (physical Grave / `ё`) worked after the patch; TSE also opens the console with that key.
  In the same environment the old SDL lookup returned `SDL_SCANCODE_UNKNOWN` for `SDLK_w`.
- Not tested: a full playthrough, multiplayer, all screen options, other Macs / macOS versions.

## Rebuilding and uninstalling

Re-run the installer; CMake does an incremental rebuild. Use `--clean` for a from-scratch build.
Manual build commands (the same as the installer uses) are:

```sh
SRC="$HOME/Library/Application Support/SeriousSamClassic-macOS/source/SeriousSamClassic"
cmake -S "$SRC/SamTFE/Sources" -B "$HOME/Library/Application Support/SeriousSamClassic-macOS/build/tfe" \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_RPATH='@loader_path' \
  -DCMAKE_OSX_ARCHITECTURES=arm64 -DCMAKE_OSX_DEPLOYMENT_TARGET=11.0
cmake --build "$HOME/Library/Application Support/SeriousSamClassic-macOS/build/tfe" --parallel 8
```

Remove the install root and the two symlinks if you want to uninstall:

```sh
rm -rf "$HOME/Library/Application Support/SeriousSamClassic-macOS"
rm -f "$HOME/Applications/Serious Sam Classic - The First Encounter.app" \
      "$HOME/Applications/Serious Sam Classic - The Second Encounter.app"
```

## License and credits

The Serious Engine source is distributed under **GPL v2** by Croteam; the SeriousSamClassic
maintainers keep the Linux/macOS/Windows build alive. See [LICENSE](LICENSE) and the
[upstream repository](https://github.com/tx00100xt/SeriousSamClassic).

The patch and installer in this repository are provided under the same GPL v2.

- [tx00100xt/SeriousSamClassic](https://github.com/tx00100xt/SeriousSamClassic) — source code base
- [Croteam](https://www.croteam.com/) — original games and Serious Engine
- The two cover images at the top are the official Steam library art, and the app icons are
  derived from the same covers (© Croteam), included as fan art for identification; no
  ownership of the artwork is implied. Sources are listed in
  [`screenshots/SOURCES.txt`](screenshots/SOURCES.txt).
- This is an unofficial fan build. It is not affiliated with, sponsored by, or endorsed by
  Croteam, Devolver Digital or Take-Two Interactive. Serious Sam is a trademark of its owners.
- Game assets are **not** included or downloaded by this repository. Buy the games to use them.
