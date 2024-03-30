# Memory addresses

`MIPS` addresses contain assembly instructions, which may glitch if modified in emulators with `Recompiler` CPU setting (`Interpreter` recommended).

|Address|Type|Description|
|-|-|-|
| `80018858` | MIPS | `05000011` (`beq t0,zero,800189FC`). Part of the save menu routine, checks if some (currently unclear) value is `0` and if yes, skips the Ink Ribbon spending subroutine. Patching the 3rd byte `00`->`08` compares the value to itself instead, thus never consuming a ribbon. |
| `800350A0` | MIPS | `4A008210` (`beq a0,v0,800351CC`). Part of the "spend item" subroutine, skips the whole thing if the **Target Item** is `D` ("Dum Dum Rounds", ammo type cut from the game). Patching the `82` byte to `84` will instead compare the **Target Item** to itself, thus always skipping the rest of the function and preventing item expenditure. Does not seem to apply to gun ammo. |
| `800C8666` | Byte | **Target Item**. Internal storage for an item type that the game is looking for in the player's inventory. <ul><li> Gets set to Ink Ribbon when player has clicked on a save slot in the save screen and the writing to memory card is about to start. </li></ul> |
| `800C8784`-`800C879B` | (Byte+Byte)* | Inventory slots of the player. Each value consists of an item type, followed by item amount (ammo for weapons, uses for keys, etc.). <br />Slots `1-6`: Chris's inventory <br /> Slots `1-8`: Jill's inventory <br /> Slots `7-12`: Rebecca's inventory. |
