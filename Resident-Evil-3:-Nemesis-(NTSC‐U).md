# Memory addresses

# Binary overlays

RE3 loads parts of its code from the files in `CD_DATA/BIN`. Each file has a set address location where it needs to be placed in order to function correctly. Also, the first byte of each overlay is unique, which can be used to simply check whether a specific overlay is currently loaded.

| File | Load address | First byte |
|-|-|-|
| `DIEDEMO.BIN` | `` | `37` |
| `ENDING.BIN` | `` | `38` |
| `MEMCARD.BIN` | `801C2000` | `39` |

