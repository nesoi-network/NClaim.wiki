# Menus and custom items

All menus are configured in `plugins/NClaim/guis.yml`: titles, item names, lore and icons.

## Icons

The `material` of any menu item accepts:

| Value | Result |
|---|---|
| `STONE` | A vanilla item |
| `PAPER:1001` | A vanilla item with custom model data |
| `model:namespace:key` | An item model from a resource pack (1.21.4+) |
| `HEAD-<texture>` | A player head (base64 or textures.minecraft.net id) |
| `itemsadder:namespace:id` | An ItemsAdder item |
| `nexo:id` / `oraxen:id` | A Nexo or Oraxen item |

## Background

`guis.background_buttons` turns the glass pane background on or off; `background_1` and `background_2` set its two items.
