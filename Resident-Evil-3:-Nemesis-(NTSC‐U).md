# Memory addresses

## Code

Code addresses contain assembly instructions, which may glitch if modified in emulators with `Recompiler` CPU setting (`Interpreter` recommended).

| Address |Description|
|-|-|
| `80051410` | `08 00 40 04` (`bltz v0, => 80051434`): Jumps to the typewriter rejection code if player doesn't have any Ink Ribbons. Jump distance `08` can be patched to `01` to always continue with the "ribbon found" code. |

### With MEM_CARD overlay loaded
| Address (Leon d.)|Description|
|-|-|
| `801C3560` | `01 00 05 24` (`li a1,1`). | Reduces Ink Ribbon amount by 1 on save. The `01` can be patched to `00` to prevent ribbon loss. |

## Data
| Address | Type | Description |
|-|-|-|
| `800CCBA0` | `Binary32` | Flags. <br /> `FF000000`: Freeze game while displaying interaction text. |
| `800D1D18` | `Pointer` | Points to memory address to jump to. Modified by game when interacting with typewriters, item boxes or blue herb boxes, but can be set to any address. <br /> `00000000`: Do nothing (no interaction) <br /> `800513CC`: Typewriter activation <br /> `800514F0`: Item box activation <br /> `80051D60`: Blue herb box activation |


# Binary overlays

RE3 loads parts of its code from the files in `CD_DATA/BIN`. Each file has a set address location where it needs to be placed in order to function correctly. Also, the first byte of each overlay is unique, which can be used to simply check whether a specific overlay is currently loaded.

| File | Load address | First byte |
|-|-|-|
| `DIEDEMO.BIN` | `` | `37` |
| `ENDING.BIN` | `` | `38` |
| `MEMCARD.BIN` | `801C2000` | `39` |


# GameShark codes

## Save anywhere

* Press `[L1]+[Triangle]` to trigger a typewriter prompt in any room.
* Requires Ink Ribbons (unless a save-without-ribbons code is used as well).

```
D00CC830 0014 ; If [L1+Triangle]
800D1D18 13CC ; (1/2) Set jump address
D00CC830 0014 ; If [L1+Triangle]
800D1D1A 8005 ; (2/2) Set jump address
```

## Save without ribbons

* Hold `[L1]` while activating a typewriter to save for free.

```
D00CC830 0004 ; If [L1]
30051410 0000 ; Skip ribbon checking on typewriter
E0051410 0000 ; If ribbon checking skipped
E01C2000 0039 ; And MEM_CARD overlay loaded
301C3560 0000 ; Set the Ink Ribbon change to 0 (will be reverted when exiting save screen).
D00CC830 0000 ; If [nothing] pressed
30051410 0008 ; Restore ribbon checking at typewriters
```