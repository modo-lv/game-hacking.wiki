# GameShark codes

## Save anywhere (Disc 1)
Press `[L1]+[Triangle]` to save game in any room. Will use a ribbon if available, but works without as well. The save file will have generic location ("LeonA / ?? / Scenario 1st"), and intro cutscenes will play on load. Can cause glitches after loading if saved away from the room entrance or in rooms where cutscenes happen (such as the weapons shop at the start).
```
D00CE2FC 0014 // If [L1]+[Triangle]
E00DF348 0000 // And nothing loading
200CFB76 0004 // Set the save menu bit (add 4). Relies on the bit being 0.
D00CE2FC 0014 // If [L1]+[Triangle]
E00DF348 0000 // And nothing loading
300DF348 0002 // Load save menu
```

## Open chest anywhere (Disc 1)
Press `[L1]+[Circle]` to open the item chest in any room. May cause temporary graphical glitches in player inventory that should resolve when the next room loads.

```
D00CE2FC 0024 ; If [L1]+[Circle]
300D5C00 0001 ; Set the inventory mode to "chest" ([Circle] will trigger it to open).
```

# Addresses

|Address (Disc 1)|Address (Disc 2)|Type|Description|
|-|-|-|-|
| `0x00E3BC` | `0x00E3BC` | Int32 | 4th survivor playtime counter (millisecons) |
| `0x0CE2FC` | | Int32 | Joker command.
| `0x0CFB76` | | Binary8 | Misc. flags<br />`Bit 1`: Playing Original game. <br /> `Bit 2`: Sets the save menu as the next menu to load with *Loading trigger*. Allows to save without having ribbons.<br />`Bit 3`: Playing Arrange game. <br /> `Bit 5`: In credits. |
| `0x0CFBD9` |  | Binary8 | `Bit 7`: Inventory open state & trigger. |
| `0x0D4A64` | | Int8 | Item code in the Lighter slot. |
| `0x0D449C` |  | Int32 | `0x80051B04` triggers the typewriter text, leading to save menu (if player has ribbons in inventory). |
| `0x0D5C00` | | Int8 | Determines whether inventory will open as normal (`0x00`) or with box access (`0x01`). |
| `0x0D5C14` | | Int8 | Currently selected item chest slot (`0`-`0x3F`). Resets to `0` when chest is opened. |
| `0x0D5BFC` | | Int8 | Currently selected inventory item slot (`0x00`-`0x0A`). |
| `0x0DF348` |  | Int8 | Loading trigger. <br />`0x00`: No loading (normal gameplay)<br />`0x01`: Load a room (door transition). Will freeze if the room ID is not set (address unknown). <br /> `0x02`: Load a menu. Will fade to black and back again if the menu to load is not set (see *Misc. flags*). |
