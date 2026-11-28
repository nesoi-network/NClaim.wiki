# Integrations

All integrations are optional. NClaim detects the plugin on startup.

| Plugin | What it does with NClaim |
|---|---|
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Claim prices and balances use your economy plugin. Without Vault, NClaim uses its own balance. |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | NClaim placeholders (see [Placeholders](Placeholders)) and placeholders in hologram lines. |
| WorldGuard | Block claiming in chosen regions (`blacklisted_regions`). |
| [PvPManager](https://modrinth.com/plugin/pvpmanager) | Claims with PvP off are safe zones: combat tagged players are pushed back. |
| [Farmer](https://github.com/Geik-xyz/Farmer-v6) | One farmer per claim; co-op members are added as farmer users. Add your claim worlds to `allowed-worlds` in Farmer's `config.yml`. |
| AxSellwands | Sell wands respect claim permissions (`nclaim.bypass.axsellwand` to bypass). |
| SkinsRestorer | Correct skins on player heads in menus. |
| ItemsAdder, Nexo, Oraxen | Custom items as menu icons, see [Menus](Menus). |

## Developer events

NClaim fires Bukkit events that other plugins can listen to:

`ClaimBuyEvent`, `ClaimCreateEvent`, `ClaimRemoveEvent`, `ClaimBuyLandEvent`, `ClaimEnterEvent`, `ClaimLeaveEvent`, `ClaimSettingChangeEvent`, `ClaimCalculateLevelEvent`, `ClaimCoopAddEvent`, `ClaimCoopRemoveEvent`, `ClaimCoopPermissionToggleEvent`, `ClaimCoopPermissionCategoryToggleEvent`.
