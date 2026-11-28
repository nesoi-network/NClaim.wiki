# Installation

## Requirements

- [Paper](https://papermc.io/software/paper) or [Folia](https://papermc.io/software/folia) **1.21.4 or newer** (including 26.x). Purpur works too.
- Java 21+.
- Spigot and Minecraft versions before 1.21.4 are no longer supported; use NClaim 3.x for those.

## Install

1. Download the latest version from [Modrinth](https://modrinth.com/plugin/nclaim) or [GitHub Releases](https://github.com/nesoi-network/NClaim/releases).
2. Put the `.jar` into your server's `plugins` folder and restart.
3. Edit `plugins/NClaim/config.yml` (every option is explained in the file, see [Configuration](Configuration)).
4. Apply changes with `/nclaim admin reload` (also works from the console).

Optional plugins are listed on [Integrations](Integrations).

## Upgrading from 3.x

- Existing `claims.yml`, `players/` and database data are read as-is. Claims in the nether/end that older versions failed to load are recovered.
- `config.yml` is kept; new keys are added without touching your values.
- `guis.yml` and your language file are **replaced** once, because menus and messages were redesigned. The old files are saved to `backups/`.
- Switching `database.enable` to `true` with an empty database copies the YAML data into it.
- DecentHolograms / FancyHolograms are no longer used and can be removed.
- Full list of changes: [CHANGELOG.md](https://github.com/nesoi-network/NClaim/blob/main/CHANGELOG.md).

## Building from source

```bash
./gradlew build          # -> build/libs/NClaim-<version>.jar
./gradlew runServer      # Paper test server
./gradlew runFolia       # Folia test server
```
