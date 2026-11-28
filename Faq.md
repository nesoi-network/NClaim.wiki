# Frequently Asked Questions

### Which Minecraft versions are supported?
NClaim 4.x runs on Paper, Purpur and Folia **1.21.4 or newer**, including 26.x, with Java 21+. For Spigot or older Minecraft versions use NClaim 3.x.

### Do I need a hologram plugin?
No. Since 4.0 holograms are built in (vanilla text displays). DecentHolograms / FancyHolograms can be removed if you only had them for NClaim. See `hologram_settings` on [Configuration](Configuration).

### Do I need PlaceholderAPI?
No, it is optional. With it installed you get the [Placeholders](Placeholders) and can use placeholders in hologram lines.

### I get errors with odd letters like `contaıner` (Turkish system language)
Add `-Duser.language=en` to your Java start arguments:

```
java -Xmx8G -Xms8G -Duser.language=en -jar server.jar --nogui
```

### Will I lose data when switching from YAML to MySQL or SQLite?
No. If the database is empty, NClaim copies your YAML data into it when you set `database.enable: true`. Back up `plugins/NClaim` first anyway.

### How many claims can a player have?
`claim_settings.max_count` in `config.yml` (default 3). Give more with a permission such as `nclaim.maxclaim.5`.

### Can I transfer a claim to another player?
Yes. Add the player as a co-op member, open their permissions menu and click **Transfer Claim** (golden helmet), then confirm.

### Can players claim right next to each other?
`claim_distance.chunks` sets the minimum gap between claims of different players. Co-op members can be allowed to claim next to each other with `bypass_coop_players`.

### Does it lag with many claims?
World access runs on the owning region thread (Folia) and disk / database work runs off the main thread. Very large servers with thousands of claims should prefer MySQL or SQLite.

### Where can I get support or report a bug?
[Discord](https://discord.gg/qcW6YrxwqJ) or [GitHub Issues](https://github.com/nesoi-network/NClaim/issues). For bugs, include the console output and the steps to reproduce.

### How can I contribute?
Pull requests and translations are welcome on [GitHub](https://github.com/nesoi-network/NClaim).
