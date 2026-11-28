# Placeholders

Requires [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

Claim placeholders take an optional `_<world>_<chunkX>_<chunkZ>` suffix (world names may contain `_`, e.g. `%nclaim_owner_world_nether_0_0%`). Without it, the chunk the player stands in is used.

## Player

| Placeholder | Description | Since |
|---|---|---|
| `%nclaim_player_balance%` | Balance (Vault or NClaim's own) | 1.0 |
| `%nclaim_claim_count%` / `%nclaim_claim_count_<player>%` | Number of claims the player owns | 3.2 |
| `%nclaim_coop_count%` / `%nclaim_coop_count_<player>%` | Number of claims the player is a co-op member of | 3.2 |
| `%nclaim_total_value%` | Total value of the player's claims, formatted (`1.5k`) | 4.0 |
| `%nclaim_total_value_raw%` | Same as a plain number, for leaderboard plugins | 4.0 |
| `%nclaim_total_chunks%` | Total chunks of the player's claims | 4.0 |

## Claim

| Placeholder | Description | Since |
|---|---|---|
| `%nclaim_owner%` | Owner of the claim | 2.1 |
| `%nclaim_display_name%` | Name of the claim | 3.3.4 |
| `%nclaim_expiration%` / `%nclaim_claim_expiry%` | Time left until the claim expires | 1.0 / 3.4.1 |
| `%nclaim_coop_count%` (with location) | Number of co-op members | 1.0 |
| `%nclaim_total_size%` | Number of chunks | 1.0 |
| `%nclaim_claim_main_value%` | Block value of the main chunk | 2.0 |
| `%nclaim_claim_total_value%` | Block value of the whole claim | 2.0 |
| `%nclaim_sale_status%` | Sale text with price, empty when not for sale | 3.3.4 |

## Other

| Placeholder | Description | Since |
|---|---|---|
| `%nclaim_block_value_<material>%` | Value of a block in `block_levels.yml`, e.g. `diamond_block` | 2.0 |
| `%nclaim_get_<string\|int\|boolean>_<path>%` | A value from `config.yml` | 1.0 |
| `%nclaim_get_list_<path>_<index>%` | An entry of a list in `config.yml` | 1.0 |

## Notes

- Claim values are cached and updated when the claim is recalculated (auto-save or `/nclaim level`).
- `%nclaim_get_...%` never reveals the `database` or `webhook_settings` sections.
- Leaderboards with [ajLeaderboards](https://modrinth.com/plugin/ajleaderboards): `/ajlb add nclaim_total_value_raw`, `nclaim_claim_count` or `nclaim_total_chunks`.
