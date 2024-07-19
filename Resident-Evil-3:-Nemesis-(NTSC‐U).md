# Memory addresses

# Binary overlays

# Binary overlays

RE2 loads parts of its code on the fly from the files in `COMMON/BIN`. Each file has a set address location where it needs to be placed in order to function correctly as part of the main code. Also, the first byte of each overlay is unique, which can be used to simply check whether a specific overlay is currently loaded.

| File | Load address | First byte |
|-|-|-|
| `DIEDEMO.BIN` | `` | `37` |
| `ENDING.BIN` | `` | `38` |
| `MEMCARD.BIN` | `` | `39` |

