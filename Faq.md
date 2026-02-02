# Frequently Asked Questions ❔

Find answers to the most common questions about NClaim below.

---
# Turkish computer errors
> If you get random errors like this:

`contaıner` 

you can fix it by adding this into your Java launch arguments: `-Duser.language=en`

Example:
`java -Xmx8G -Xms8G -Duser.language=en -jar server.jar --nogui`

---

> ### :speech_balloon: Does it support PlaceholderAPI?
> Yes, the plugin offers many custom placeholders. You can review all available placeholders [here](https://github.com/aysihuniks/NClaim/wiki/Placeholders).

---

> ### :eyeglasses: Which hologram plugin do you recommend?
> If I have to choose between FancyHolograms and DecentHolograms; FancyHolograms has more features, but you may encounter a bug where holograms duplicate after a reload. I haven't seen this issue in DecentHolograms, though it lacks some features compared to FancyHolograms.

---

> ### :globe_with_meridians: Do claim holograms update when I change the language?
> No, holograms stay in the language that was active when the claim was created. For example, if a claim is created with `en-US` active, changing the language later will not affect existing holograms. Dynamic language switching is currently not supported.

---

> ### :floppy_disk: Will I lose data when switching from YML to MySQL storage?
> No, you won't lose data. The plugin automatically migrates your data when you switch the database type. However, we strongly recommend backing up your data before making the switch.

---

> ### :straight_ruler: How many claims can I create?
> The server owner can set this value in the config; the default is 3. If you want to allow a player to buy more claims, you can set permissions like `nclaim.maxclaim.5` for 5 claims.

---

> ### :arrows_counterclockwise: Can I transfer my claim to another player?
> Yes, you can transfer your claim to another player. Add the player to your coop list, then use the permissions menu and click the `Golden Helmet` slot to transfer. (A confirmation menu will appear.)

---

> ### :video_game: Which Minecraft versions are supported?
> Works smoothly on Paper/Spigot servers 1.16 and above.

---

> ### :rocket: Will performance drop if there are too many claims?
> The plugin is optimized. You may notice minor performance differences with thousands of claims, depending on your hardware.

---

> ### :speech_balloon: Where can I get support?
> For any questions or issues, you can reach us through our [Discord server](https://discord.gg/qcW6YrxwqJ) or the [GitHub issues section](https://github.com/aysihuniks/NClaim/issues).

---

> ### :lady_beetle: What should I do if I encounter an error?
> Please report it on [GitHub Issues](https://github.com/aysihuniks/NClaim/issues), including console output and, if possible, the steps to reproduce the error.

---

> ### :handshake: How can I contribute to the project?
> You can make a pull request, help with translations, or share your suggestions. Check our [GitHub page](https://github.com/aysihuniks/NClaim) for contribution guidelines and details.

---
*This document is regularly updated. If you can't find an answer here, feel free to ask on our [Discord](https://discord.gg/qcW6YrxwqJ)!*