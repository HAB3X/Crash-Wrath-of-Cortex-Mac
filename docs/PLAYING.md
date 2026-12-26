# Playing The Wrath of Cortex on Mac

## You need

- An Apple-silicon Mac on a recent macOS
- Your own USA v1.01 disc image (SLUS-20238) as `.cue`/`.bin` or `.iso`. Other versions aren't supported yet.

## First run

1. Unzip and move **Crash Bandicoot The Wrath of Cortex.app** anywhere (Applications is fine).
2. The first time, right-click it, choose **Open**, then **Open** again.
3. Pick your disc image. It's remembered; delete `disc_image.txt` (below) to pick another.

## Where your files are

`~/Library/Application Support/Crash Bandicoot The Wrath of Cortex/` (Finder: Go › Go to Folder)

| What | File |
| --- | --- |
| Saves | `memcards/port0/` |
| Settings | `options.txt`, `graphics.txt`, `bindings.txt` |
| Disc path | `disc_image.txt` |

Started by [RecompLauncher](https://recomplauncher.com), the game keeps these files in the launcher's folder for the game instead:
`recompdata/Crash Bandicoot The Wrath of Cortex/`.

Save in the Warp Room's save screen, or PC Settings › Extras › Save game. Load from the main menu.

## Controls

Controllers work out of the box. Keyboard and mouse:

| Action | Keys |
| --- | --- |
| Move | W A S D |
| Camera | Q / E |
| Jump | Space |
| Spin | Left mouse (or J) |
| Crouch, slide | Left Shift (or K) |
| Triangle | Tab (or I) |
| L1 / R1, L2 / R2 | Z / C, 1 / 3 |
| D-pad | Arrows |
| Walk | Left Ctrl |
| Pause | Esc or Enter |
| Skip cutscene | Hold any button |
| Menus | Arrows or mouse, Enter, Backspace |
| Fullscreen | Cmd+F |

Rebind everything in **PC Settings › Controls**.

## PC Settings

In the pause menu, under **Options**:

- **Gameplay:** skip cutscenes, faster loading, language
- **Display:** window or fullscreen, resolution (1x–8x), texture filtering and upscale, anti-aliasing, CRT filter, v-sync,
  distance blur
- **Sound:** master, music and effects volume
- **Controls:** prompts and key bindings
- **Extras:** level select, save game

Running slowly? Lower the resolution (3x is the default).

## Problems

Run the app from Terminal to see its log:
`"/Applications/Crash Bandicoot The Wrath of Cortex.app/Contents/MacOS/crash-woc"`. Include it in bug reports.

## Licences

The Wrath of Cortex belongs to its owners. The app includes SDL 3, Luckiest Guy, Fredoka and stb_truetype; licences are in
`Contents/Resources/licenses`.
