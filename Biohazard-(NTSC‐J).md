# Memory addresses

`MIPS` addresses contain assembly instructions, which may glitch if modified in emulators with `Recompiler` CPU setting (`Interpreter` recommended).

|Address|Type|Description|
|-|-|-|
| `800C8784`-`800C879B` | (Byte+Byte)* | Inventory slots of the player. Each value consists of an item type, followed by item amount (ammo for weapons, uses for keys, etc.). <br />Slots `1-6`: Chris's inventory <br /> Slots `1-8`: Jill's inventory <br /> Slots `7-12`: Rebecca's inventory. |
