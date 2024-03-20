|Address (Leon)|Address (Claire)|Type|Description|
|-|-|-|-|
| `0x00E3BC` | `0x00E3bC` | Int32 | 4th survivor playtime counter (millisecons) |
| `0x0CE2FC` | | Int32 | Joker command.
| `0x0D4A64` | | Int8 | Item code in the Lighter slot. |
| `0x0D5C00` | `0xD5BB8` | Int8 | Determines whether inventory will open as normal (`0x00`) or with box access (`0x01`). |
| `0x0CFB76` | `--` | Binary8 | Misc. flags (Leon)<br />`Bit 1`: Playing Original game. <br /> `Bit 2`: Sets the save menu as the next menu to load with *Loading trigger*. Allows to save without having ribbons.<br />`Bit 3`: Playing Arrange game. <br /> `Bit 5`: In credits. |
| `0x0CFBD9` |  | Binary8 | `Bit 7`: Inventory open state & trigger. |
| `0x0D449C` |  | Int32 | `0x80051B04` triggers the typewriter text, leading to save menu (if player has ribbons in inventory). |
| `0x0DF348` |  | Int8 | Loading trigger. <br />`0x00`: No loading (normal gameplay)<br />`0x01`: Load a room (door transition). Will freeze if the room ID is not set (address unknown). <br /> `0x02`: Load a menu. Will fade to black and back again if the menu to load is not set (see *Misc. flags (Leon)*). |