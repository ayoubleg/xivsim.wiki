## In your browser

1. Open [Play](https://xivsim.raidslop.workers.dev/play/) in a browser with WebGPU.
2. Select your local FINAL FANTASY XIV `game` folder when asked. It provides the visuals.
3. Pick a fight and start.

## On your computer

1. Download the file for your system from the [latest release](https://github.com/ayoubleg/xivsim/releases/latest).

   | System | File |
   | --- | --- |
   | Windows | `xivsim.exe` |
   | Linux | `xivsim` |
   | Mac, Apple Silicon | `xivsim-macos-arm64` |
   | Mac, Intel | `xivsim-macos-intel` |

2. On Linux and Mac, make the file executable. Use the name of the file you downloaded:

   ```sh
   chmod +x xivsim
   ```

3. Start it and give it your game folder when asked. The folder is the one that contains `sqpack`.

The TEA and DSR fights are already inside the desktop app. `SHA256SUMS.txt` in the release lets you check a download.

## Why it needs your game

XIVSim distributes fight logic and file lists, never game files. Arenas, models, animations and effects are read from your own installation. To keep a separate local copy of the files a fight needs, use [xivsim-extract](https://github.com/ayoubleg/xivsim-extract/releases/latest).

## If something blocks

| Message or problem | What to do |
| --- | --- |
| "No game archives found there" | Give the folder that contains `game\sqpack`, or the `game` or `sqpack` folder itself. |
| The browser version does not start | Check that your browser supports WebGPU, or use the desktop app. |
| Anything else | [Open an issue](https://github.com/ayoubleg/xivsim/issues) with your system, the version and the steps. |

Next: [Practice a mechanic](https://github.com/ayoubleg/xivsim/wiki/Practice)
