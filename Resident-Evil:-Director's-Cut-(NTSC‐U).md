# Addresses

|Address|Type|Description|
|-|-|-|
| `0x0343F3` | Binary8 | `Bit 5`: If set, all typewriters completely ignore Ink Ribbons. |
| `0x0B7FEB` | Int8 | Item code of the item currently selected in the inventory. |
| `0x0B7FF3` | Int8 | Player's inventory focus.<br />`0x00`: Map <br />`0x02`: File <br />`0x04`: Radio <br />`0x06`: Exit <br /> `0x08`-`0x16`: Item slots 1-8, increasing by 2. |
| `0x0C51AC` | Int8 | Player's life. Maximum value depends on character:<ul /><li>Chris: `0x8C`</li><li>Jill: `0x60`</li><li>Rebecca: `0x58`</li></ul> |
| `0x0C8456` | Int8 | Player's interaction with a typewriter.<br />`0x00`: No interaction (default)<br />`0x01`: Interaction start<br />`0x02`: "Do you want to use the ribbon" prompt (doesn't actually check for ribbons in inventory)<br />`0x03`: Inside save menu<br />`0x04`: Save complete/canceled, returning to game.<br />Setting it to any of the `0x01`-`0x03` values will trigger that event and naturally continue through the rest.|
| `0x0C8457` | Int8 | Player's interaction with an item box.<br />`0x00`: No interaction (default).<br />`0x01`: Interaction start.<br />`0x02`: Box lid opening.<br />`0x03`: Box inventory screen opening.<br />`0x04`: Inside box inventory screen.<br />Setting it to `0x01`-`0x03` will naturally progress through the states and open the box screen, ending with `0x04`. Setting it to `0x04` directly does nothing (game clears it back to `0x00`). |
| `0x0C845B` | Int8 | Player's inventory screen. <br />`0x00`: Closed <br />`0x01`: Open (triggers opening)<br /> |
| `0x0C8667` | Int8 | Total number of items (non-empty slots) in the player inventory. |
| `0x0C8669` | Int8 | Which character is being played as.<br />`0x00`: Chris (mansion & helipad roof)<br/>`0x01`: Jill (mansion & helipad roof)<br />`0x03`: Rebecca<br />`0x04`: Chris (underground)<br />`0x05`: Jill (underground)<br />Switching characters takes effect after loading (going through a door), and can be glitchy, especially switching to Rebecca. |
| `0x0C8784`-`0x0C8792` | (Int8+Int8)* | Inventory slots of the player. Each value consists of an item type, followed by item amount (ammo for weapons, uses for keys, etc.). |

# Item types
* `0x07`: Bazooka (Explosive Rounds)
* `0x08`: Bazooka (Acid Rounds)
* `0x09`: Bazooka (Flame Rounds)

# GameShark codes

## Change Bazooka ammo
Open inventory with Bazooka in it and press `[Select]` to change the ammo inside Bazooka to Explosive Rounds.
```
E00C845B 0001 // If in inventory
C00CF844 0100 // And [Select] pressed then...
E00C8784 0008 // If slot 1 is Acid Bazooka
300C8784 0007 // Set to Explosive
E00C8786 0008 // If slot 2 is Acid Bazooka
300C8786 0007 // Set to Explosive
E00C8788 0008 // If slot 3 is Acid Bazooka
300C8788 0007 // Set to Explosive
E00C878A 0008 // If slot 4 is Acid Bazooka
300C878A 0007 // Set to Explosive
E00C878C 0008 // If slot 5 is Acid Bazooka
300C878C 0007 // Set to Explosive
E00C878E 0008 // If slot 6 is Acid Bazooka
300C878E 0007 // Set to Explosive
E00C8790 0008 // If slot 7 is Acid Bazooka
300C8790 0007 // Set to Explosive
E00C8792 0008 // If slot 8 is Acid Bazooka
300C8792 0007 // Set to Explosive
E00C8784 0009 // If slot 1 is Flame Bazooka
300C8784 0007 // Set to Explosive
E00C8786 0009 // If slot 2 is Flame Bazooka
300C8786 0007 // Set to Explosive
E00C8788 0009 // If slot 3 is Flame Bazooka
300C8788 0007 // Set to Explosive
E00C878A 0009 // If slot 4 is Flame Bazooka
300C878A 0007 // Set to Explosive
E00C878C 0009 // If slot 5 is Flame Bazooka
300C878C 0007 // Set to Explosive
E00C878E 0009 // If slot 6 is Flame Bazooka
300C878E 0007 // Set to Explosive
E00C8790 0009 // If slot 7 is Flame Bazooka
300C8790 0007 // Set to Explosive
E00C8792 0009 // If slot 8 is Flame Bazooka
300C8792 0007 // Set to Explosive
00000000 FFFF
```

Open inventory with Bazooka in it and press `[L3]` to change the ammo inside Bazooka to Acid Rounds.
```
E00C845B 0001 // If in inventory
C00CF844 0200 // And [L3] pressed then...
E00C8784 0007 // If slot 1 is Regular Bazooka
300C8784 0008 // Set to Acid
E00C8786 0007 // If slot 2 is Regular Bazooka
300C8786 0008 // Set to Acid
E00C8788 0007 // If slot 3 is Regular Bazooka
300C8788 0008 // Set to Acid
E00C878A 0007 // If slot 4 is Regular Bazooka
300C878A 0008 // Set to Acid
E00C878C 0007 // If slot 5 is Regular Bazooka
300C878C 0008 // Set to Acid
E00C878E 0007 // If slot 6 is Regular Bazooka
300C878E 0008 // Set to Acid
E00C8790 0007 // If slot 7 is Regular Bazooka
300C8790 0008 // Set to Acid
E00C8792 0007 // If slot 8 is Regular Bazooka
300C8792 0008 // Set to Acid
E00C8784 0009 // If slot 1 is Flame Bazooka
300C8784 0008 // Set to Acid
E00C8786 0009 // If slot 2 is Flame Bazooka
300C8786 0008 // Set to Acid
E00C8788 0009 // If slot 3 is Flame Bazooka
300C8788 0008 // Set to Acid
E00C878A 0009 // If slot 4 is Flame Bazooka
300C878A 0008 // Set to Acid
E00C878C 0009 // If slot 5 is Flame Bazooka
300C878C 0008 // Set to Acid
E00C878E 0009 // If slot 6 is Flame Bazooka
300C878E 0008 // Set to Acid
E00C8790 0009 // If slot 7 is Flame Bazooka
300C8790 0008 // Set to Acid
E00C8792 0009 // If slot 8 is Flame Bazooka
300C8792 0008 // Set to Acid
00000000 FFFF
```

Open inventory with Bazooka in it and press `[R3]` to change the ammo inside Bazooka to Flame Rounds.
```
E00C845B 0001 // If in inventory
C00CF844 0400 // And [R3] pressed then...
E00C8784 0007 // If slot 1 is Explosive Bazooka
300C8784 0009 // Set to Flame
E00C8786 0007 // If slot 2 is Explosive Bazooka
300C8786 0009 // Set to Flame
E00C8788 0007 // If slot 3 is Explosive Bazooka
300C8788 0009 // Set to Flame
E00C878A 0007 // If slot 4 is Explosive Bazooka
300C878A 0009 // Set to Flame
E00C878C 0007 // If slot 5 is Explosive Bazooka
300C878C 0009 // Set to Flame
E00C878E 0007 // If slot 6 is Explosive Bazooka
300C878E 0009 // Set to Flame
E00C8790 0007 // If slot 7 is Explosive Bazooka
300C8790 0009 // Set to Flame
E00C8792 0007 // If slot 8 is Explosive Bazooka
300C8792 0009 // Set to Flame
E00C8784 0008 // If slot 1 is Acid Bazooka
300C8784 0009 // Set to Flame
E00C8786 0008 // If slot 2 is Acid Bazooka
300C8786 0009 // Set to Flame
E00C8788 0008 // If slot 3 is Acid Bazooka
300C8788 0009 // Set to Flame
E00C878A 0008 // If slot 4 is Acid Bazooka
300C878A 0009 // Set to Flame
E00C878C 0008 // If slot 5 is Acid Bazooka
300C878C 0009 // Set to Flame
E00C878E 0008 // If slot 6 is Acid Bazooka
300C878E 0009 // Set to Flame
E00C8790 0008 // If slot 7 is Acid Bazooka
300C8790 0009 // Set to Flame
E00C8792 0008 // If slot 8 is Acid Bazooka
300C8792 0009 // Set to Flame
00000000 FFFF
```
