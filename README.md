# Crash Bandicoot: The Wrath of Cortex for Mac

The Wrath of Cortex (PS2) running natively on Mac. Recompiled, not emulated.

Work in progress: expect bugs.

## Play

Apple-silicon Macs. Download `Crash-Wrath-of-Cortex-macOS.zip` from
[Releases](https://github.com/HAB3X/Crash-Wrath-of-Cortex-Mac/releases), unzip and open it. The first time, right-click it and
choose Open, then pick your own USA disc image (SLUS-20238, v1.01). No game data is included.

Controls and options: [docs/PLAYING.md](docs/PLAYING.md).

## RecompLauncher

The game is set up to work with [RecompLauncher](https://recomplauncher.com), a free app that sets up and starts recompiled
games. This starts with the first release after 0.1.4: older downloads don't have the file it reads
(`recomplauncher.json`).

1. Unzip the download into a folder of its own. In RecompLauncher, open Settings, Developers and turn on Developer tools. Then
   choose **Add a build** and pick that folder. (This project isn't in RecompLauncher's catalog yet. The entry there for the
   same game is someone else's project.)
2. Choose your own USA v1.01 disc image (SLUS-20238), as an `.iso` or a `.cue` with its `.bin`.
   RecompLauncher checks its serial number.
3. Press Play. The game opens straight away.

You need an Apple-silicon Mac with macOS 26 or later. RecompLauncher keeps your saves and settings in the game's own folder and
backs them up. It doesn't bring over saves you made by opening the app yourself.

## What works

- Runs at 60 fps
- Up to 8x resolution, texture filtering and upscale, anti-aliasing
- Sound and music
- Saving with no memory card screens
- Keyboard, mouse and controllers, all remappable; mouse in the menus; type your name
- PC Settings inside the game's own pause menu
- Cutscene skip, faster loading, level select
- No memory card or console wording ([PC_TEXT.md](PC_TEXT.md))

## To do

- Full playthrough of every level
- Skipping in-level cutscenes (written, not tested)
- Intel Macs, Linux, Windows

## Building

See [docs/BUILDING.md](docs/BUILDING.md).

## Credits

Shares its graphics, sound and PC menus with the [Crash Twinsanity Mac port](https://github.com/HAB3X/Crash-Twinsanity-Mac).
Thanks to the Wrath of Cortex decompilation project, PCSX2 and PS2SDK.

The Wrath of Cortex is by Traveller's Tales and Universal Interactive. You need your own copy of the game.
