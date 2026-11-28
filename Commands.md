# Commands

Aliases: `/nclaim`, `/nc`, `/claim`.

## Player commands

| Command | Description | Permission |
|---|---|---|
| `/nclaim` | Opens the claim menu (buy, manage, co-op, settings, expand) | `nclaim.use` |
| `/nclaim help` / `?` | Shows the help menu | `nclaim.help` |
| `/nclaim list` | Lists your claims | `nclaim.use` |
| `/nclaim border` | Shows / hides the coloured border walls of the claim you stand in | `nclaim.use` |
| `/nclaim level` | Recalculates and shows claim value | `nclaim.level` |
| `/nclaim balance` | Shows your balance | `nclaim.balance` |
| `/nclaim name <claim\|here> <new_name\|off>` | Renames a claim (`off` resets it) | `nclaim.name` |
| `/nclaim about` | Plugin information | - |

## Admin commands

| Command | Description | Permission |
|---|---|---|
| `/nclaim admin` | Lists admin commands | `nclaim.admin` |
| `/nclaim admin menu` | Opens the admin menu (all claims, settings) | `nclaim.adminmenu` |
| `/nclaim admin reload` | Reloads configuration (also from the console) | `nclaim.reload` |
| `/nclaim admin add balance <amount> <player>` | Adds to a player's balance | `nclaim.add` |
| `/nclaim admin remove balance <amount> <player>` | Removes from a player's balance | `nclaim.remove` |
| `/nclaim admin set balance <amount> <player>` | Sets a player's balance | `nclaim.set` |
| `/nclaim admin add blacklisted_world <world>` | Blocks claiming in a world | `nclaim.add` |
| `/nclaim admin remove blacklisted_world <world>` | Allows claiming in a world again | `nclaim.remove` |
| `/nclaim admin add blacklisted_region <region>` | Blocks claiming in a WorldGuard region | `nclaim.add` |
| `/nclaim admin remove blacklisted_region <region>` | Removes a region from the blacklist | `nclaim.remove` |
| `/nclaim admin add blockvalue <material> <value>` | Adds a block to `block_levels.yml` | `nclaim.add` |
| `/nclaim admin set blockvalue <material> <value>` | Sets a block's value | `nclaim.set` |
| `/nclaim admin change blockvalue <material> <value>` | Changes an existing block's value | `nclaim.change` |
| `/nclaim admin remove blockvalue <material>` | Removes a block from the value list | `nclaim.remove` |
| `/nclaim admin change lang <lang>` | Changes the language (`en-US`, `tr-TR`, `fr-FR`); run reload afterwards | `nclaim.change` |

Balance commands use the active economy: Vault if it is installed, otherwise NClaim's own balance.
