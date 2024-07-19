# Memory addresses

## Code

Code addresses contain assembly instructions, which may glitch if modified in emulators with `Recompiler` CPU setting (`Interpreter` recommended).

| Address |Description|
|-|-|
| `80051B3C` | `08 00 40 04` (`bltz v0, => 80051434`): Jumps to the typewriter rejection code if player doesn't have any Ink Ribbons. Jump distance `08` can be patched to `01` to always continue with the "ribbon found" code. |

# Binary overlays

RE3 loads parts of its code from the files in `CD_DATA/BIN`. Each file has a set address location where it needs to be placed in order to function correctly. Also, the first byte of each overlay is unique, which can be used to simply check whether a specific overlay is currently loaded.

| File | Load address | First byte |
|-|-|-|
| `DIEDEMO.BIN` | `` | `37` |
| `ENDING.BIN` | `` | `38` |
| `MEMCARD.BIN` | `801C2000` | `39` |

