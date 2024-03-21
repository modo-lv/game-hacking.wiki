# GameShark codes

## Change Bazooka ammo type 
With Bazooka in inventory, press `[Select]` to switch it to Explosive Rounds, `[L1]` to switch to Acid Rounds, and `[Circle]` to switch to Flame Rounds.
```
```


# Addresses

|Address|Type|Description|
|-|-|-|
| `0x0343F3` | Binary8 | `Bit 5`: If set, all typewriters completely ignore Ink Ribbons. |
| `0x0C51AC` | Int8 | Player's life. Maximum value depends on character:<ul /><li>Chris: `0x8C`</li><li>Jill: `0x60`</li><li>Rebecca: `0x58`</li></ul> |
| `0x0C8456` | Int8 | Player's interaction with a typewriter.<br />`0x00`: No interaction (default)<br />`0x01`: Interaction start<br />`0x02`: "Do you want to use the ribbon" prompt (doesn't actually check for ribbons in inventory)<br />`0x03`: Inside save menu<br />`0x04`: Save complete/canceled, returning to game.<br />Setting it to any of the `0x01`-`0x03` values will trigger that event and naturally continue through the rest.|
| `0x0C8457` | Int8 | Player's interaction with an item box.<br />`0x00`: No interaction (default).<br />`0x01`: Interaction start.<br />`0x02`: Box lid opening.<br />`0x03`: Box inventory screen opening.<br />`0x04`: Inside box inventory screen.<br />Setting it to `0x01`-`0x03` will naturally progress through the states and open the box screen, ending with `0x04`. Setting it to `0x04` directly does nothing (game clears it back to `0x00`). |
| `0x0C8667` | Int8 | Total number of items (non-empty slots) in the player inventory. |
| `0x0C8669` | Int8 | Which character is being played as.<br />`0x00`: Chris (mansion & helipad roof)<br/>`0x01`: Jill (mansion & helipad roof)<br />`0x03`: Rebecca<br />`0x04`: Chris (underground)<br />`0x05`: Jill (underground)<br />Switching characters takes effect after loading (going through a door), and can be glitchy, especially switching to Rebecca. |
| `0x0C8784`-`0x0C8792` | (Int8+Int8)* | Inventory slots of the player. Each value consists of an item type, followed by item amount (ammo for weapons, uses for keys, etc.). |

# Item types
* `0x07`: Bazooka (Explosive Rounds)
* `0x08`: Bazooka (Acid Rounds)
* `0x09`: Bazooka (Flame Rounds)