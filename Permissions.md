# Permissions

## Groups

| Permission | Gives | Default |
|---|---|---|
| `nclaim.*` | `nclaim.admin` + `nclaim.bypass.*` | op |
| `nclaim.use` | Buy and manage claims, plus `help`, `balance`, `buy`, `level`, `maxcoop.default` | true |
| `nclaim.admin` | `adminmenu`, `reload`, `add`, `remove`, `change`, `set` | false |
| `nclaim.bypass.*` | Every bypass below | false |

## Limits

| Permission | Description |
|---|---|
| `nclaim.maxclaim.<amount>` | Maximum number of claims for a player (default from `claim_settings.max_count`) |
| `nclaim.maxcoop.<group>` | Maximum co-op members per claim, `<group>` is a key under `claim_settings.max_coop_count` (e.g. `nclaim.maxcoop.vip`) |

## Single permissions

| Permission | Description | Since |
|---|---|---|
| `nclaim.help` | Help command | 1.0 |
| `nclaim.balance` | View balance | 1.0 |
| `nclaim.buy` | Buy new claims | 1.0 |
| `nclaim.level` | View claim value | 2.0 |
| `nclaim.name` | Rename claims with `/nclaim name` (`nclaim.use` also allows it) | 3.3.4 |
| `nclaim.manage_claim_block` | Open the claim block manager menu | 2.1 |
| `nclaim.adminmenu` | Admin menu | 1.3.1 |
| `nclaim.reload` | Reload configuration | 1.0 |
| `nclaim.add` / `remove` / `set` / `change` | Admin sub-commands | 1.0 |

## Bypass permissions

| Permission | Bypasses | Since |
|---|---|---|
| `nclaim.bypass.claim_buy_price` | Claim purchase price | 1.0 |
| `nclaim.bypass.land_buy_price` | Chunk expansion price | 1.0 |
| `nclaim.bypass.max_claim_count` | Maximum claim count | 1.3 |
| `nclaim.bypass.max_coop_count` | Maximum co-op count | 2.1 |
| `nclaim.bypass.blacklisted_worlds` | World blacklist | 2.0 |
| `nclaim.bypass.blacklisted_regions` | WorldGuard region blacklist | 2.0 |
| `nclaim.bypass.pvp` | PvP restrictions in claims | 2.0 |
| `nclaim.bypass.interact` | Interaction restrictions in claims | 2.0 |
| `nclaim.bypass.break` | Block break restrictions in claims | 2.0 |
| `nclaim.bypass.place` | Block place restrictions in claims | 2.0 |
| `nclaim.bypass.axsellwand` | AxSellwands restrictions in claims | 2.1.4 |
| `nclaim.bypass.buy_cooldown` | Cooldown between claim purchases | 3.3.4 |
| `nclaim.bypass.claim_nearby_others` | Minimum distance to other players' claims (`claim_distance`) | 4.0 |
