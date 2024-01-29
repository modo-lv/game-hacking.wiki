|Address|Type|Description|
|-|-|-|
| `0x0343F3` | Binary8 | `Bit 5`: If set, all typewriters completely ignore Ink Ribbons. |
| `0x0C8456` | Int8 | Read/write player's interaction with a typewriter.<br />`0x00`: No interaction (default)<br />`0x01`: "Do you want to use the ribbon" prompt (doesn't actually check for ribbons in inventory)<br />`0x02`: Typewriter opening (fade to black transition)<br />`0x03`: Showing save menu<br />`0x04`: Returning back to game (fade to black transition) after saved/canceled.<br />Setting it to any of the non-null values will trigger that event and naturally continue through the rest.|
| `0x0C8457` | Int8 | Read/write player's interaction with an item box.<br />`0x00`: No interaction (default)<br />`0x02`: Box lid opening<br />`0x03`: Box open (inventory exchange view)<br />`0x04`: Returning back to game after quitting.<br />Setting it to any of the non-null values will trigger that event and naturally continue through the rest.|
