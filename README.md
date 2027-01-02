# 🟣 SPT + Fika (Windows)

**Required:** your own legitimate copy of Escape from Tarkov, EFT build `0.16.9.5.40743`, SPT `4.1.7` and Fika Core `2.4.7`. Don’t auto-update to a newer version.

1. Use the [official SPT Installer](https://sp-mod.com/installer/) and choose [SPT 4.1.7](https://github.com/SP-Tushonka/build/releases/tag/4.1.7) in a new empty folder. Keep your retail installation. If EFT build 40743 is unavailable, stop and ask the host.
2. With SPT closed, extract [Fika 2.4.7](https://github.com/project-fika/Fika-Plugin/releases/tag/v2.4.7) into the folder containing `EscapeFromTarkov.exe`. Players do **not** need the separate Headless plugin.
3. Run SPT Launcher only (do not start a local SPT server). In the launcher, enter the full join address supplied privately by the host, sign in or create your own profile, and select **Start Game**.
4. Check the menu shows Fika 2.4.7 and SPT 4.1.7. In the raid lobby select **Use Headless Host** when available.

## 🟣 AI mod pack (SPT 4.1.7)

Install this only if your host has confirmed the matching mod set.

**Friends’ downloads:** [SPT mod downloads](https://downloads.nocturnus.io/spt/) (friends’ login required).

1. Close the game and launcher, then back up your SPT folder.
2. Download the same versions as the other players from the original authors:
   - [BigBrain 1.5.0](https://github.com/DrakiaXYZ/SPT-BigBrain/releases/tag/1.5.0)
   - [Waypoints 1.9.0](https://github.com/DrakiaXYZ/SPT-Waypoints/releases/tag/1.9.0)
   - [SAIN 4.5.1](https://github.com/ArchangelWTF/SAIN/releases/tag/v4.5.1)
   - [Looting Bots 1.8.1](https://github.com/ozen-m/SPT-LootingBots/releases/tag/v1.8.1-spt-4.1)
   - [Questing Bots 1.2.0](https://github.com/dwesterwick/SPTQuestingBots/releases/tag/1.2.0)
   - [Questing Bots Fika Sync 1.2.0](https://sp-mod.com/index.php/addon/160/questing-bots-fika-sync)
3. Merge only each archive’s `BepInEx` folder into the folder with `EscapeFromTarkov.exe`. Skip `SPT_Runtime`.
4. Launch SPT as usual. Do not update mods without confirming compatibility with the host.

## 🟣 What each mod does

| Mod | What you’ll notice in raids |
| --- | --- |
| Fika Core | Play co-op with friends. The optional Headless host runs raid AI so the players’ PCs do less work. |
| Questing Bots 1.2.0 | AI PMCs and player Scavs pursue objectives and travel around the map. Replacement PMCs can spawn as others die, but the raid has a finite population. |
| SAIN 4.5.1 | More varied combat AI: bots have different personalities, react to sounds and visibility, use cover and coordinate. |
| Looting Bots 1.8.1 | Bots collect actual loot from the ground, containers and bodies, and can upgrade their equipment. They may reach valuable loot before you. |
| Waypoints 1.9.0 | Expanded bot navigation, so encounters can happen beyond the usual patrol areas. |
| BigBrain 1.5.0 | AI framework used by other mods. It does not add enemies or change difficulty on its own. |
| Questing Bots Fika Sync 1.2.0 | Keeps supported Questing Bots interactions and raid loading status synchronized across players. |

Together, these mods make PvE raids feel more active and varied. Spawn counts, difficulty and loot behaviour depend on the host’s settings. Questing Bots and its Fika Sync add-on are host-side requirements when using Headless; follow the host’s confirmed player mod list.

This is an installation guide for private games with friends, not a public server invitation or a copy of Tarkov. All game files and mods remain with their respective owners and authors.
