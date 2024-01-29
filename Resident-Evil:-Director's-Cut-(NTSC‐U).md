|Address|Type|Description|
|-|-|-|
| `0x0343F3` | Binary8 | `Bit 5`: If set, all typewriters completely ignore Ink Ribbons. |
| `0x0C8456` | Int8 | Player's interaction with a typewriter.<br />`0x00`: No interaction (default)<br />`0x01`: Interaction start<br />`0x02`: "Do you want to use the ribbon" prompt (doesn't actually check for ribbons in inventory)<br />`0x03`: Inside save menu<br />`0x04`: Save complete/canceled, returning to game.<br />Setting it to any of the `0x01`-`0x03` values will trigger that event and naturally continue through the rest.|
| `0x0C8457` | Int8 | Read/write player's interaction with an item box.<br />`0x00`: No interaction (default).<br />`0x01`: Interaction start.<br />`0x02`: Box lid opening.<br />`0x03`: Box inventory screen opening.<br />`0x04`: Inside box inventory screen.<br />Setting it to `0x01`-`0x03` will enter the box screen. Setting it to `0x04` manually does nothing (game clears it back to `0x00`).
