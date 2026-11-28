# Configuration

Every option is explained by comments inside `plugins/NClaim/config.yml`. This page gives an overview.
Apply changes with `/nclaim admin reload`. When you update NClaim, new keys are added to your config without changing your values.

## Files

| File | Contents |
|---|---|
| `config.yml` | Main settings (below) |
| `guis.yml` | Menu titles, items and icons, see [Menus](Menus) |
| `lang/<language>.yml` | Messages (`en-US`, `tr-TR`, `fr-FR`) |
| `block_levels.yml` | Value of each block type, used for claim value |
| `claim_blocks.yml` | Claim blocks players can unlock and switch to |
| `name_blacklist.txt` | Forbidden claim names (ships with common slurs) |

## config.yml sections

| Section | What it controls |
|---|---|
| `lang_file`, `prefix` | Language and chat prefix |
| `number_format` | `compact` (`1.5k`) or `full` (`1,500`) numbers in menus, holograms and placeholders |
| `blacklisted_worlds`, `blacklisted_regions` | Worlds / WorldGuard regions where claiming is not allowed (empty by default) |
| `claim_distance` | Minimum chunks between claims of different players; co-op members can be allowed to claim next to each other |
| `hologram_settings` | Lines, height, size, background, shadow and time-left colours of the hologram above each claim block |
| `claim_settings` | Max claims, buy and expand price, default claim block, max chunks (up to 117), co-op limits per group, expiry days, buy cooldown, selling, default name, extra name blacklist |
| `claim_settings.tiered_pricing` | Optional price tiers per chunk range instead of a fixed expand price |
| `auto_save` | Save interval in minutes |
| `time_extension` | Price per minute / hour / day to extend a claim, and the tax rate |
| `webhook_settings` | Discord webhook when a claim expires (plain text or embed) |
| `sounds` | Every sound NClaim plays; `NONE` disables one |
| `database` | YAML (default), SQLite or MySQL |

## Example: tiered pricing

```yaml
claim_settings:
  tiered_pricing:
    enable: true
    tiers:
      tier1: { min: 2,  max: 6,  price: 0 }     # chunks 2-6 are free
      tier2: { min: 7,  max: 15, price: 500 }
      tier3: { min: 16, max: 25, price: 1000 }
      tier4: { min: 26, max: 35, price: 2500 }
```

## Example: hologram

```yaml
hologram_settings:
  lines: [title, owner, time_left, coop_count, total_size, "", edit]
  height: 1.25
  scale: 1.0
  background: "#80000000"   # AARRGGBB, or "default" / "none"
  shadow: true
```

Built-in lines are `title, owner, time_left, coop_count, total_size, value, edit`. Any other text is shown as written and may use
`{display_name} {owner} {time_left} {coop_count} {total_size} {value} {claim_id}`, colour codes and PlaceholderAPI placeholders.

## Example: MySQL

```yaml
database:
  enable: true
  type: "mysql"   # or "sqlite"
  mysql:
    host: localhost
    port: 3306
    database: nclaim
    user: root
    password: ""
```

Switching to a database with an empty database copies your YAML data into it.
