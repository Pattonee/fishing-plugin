# 🎣 FishingPlugin

An advanced fishing system for **Paper** servers (Minecraft 26.2, Java 25). It turns vanilla fishing into a full progression game: a catch minigame, custom fish with real conditions, rods and armor sets, levels, a bestiary, daily missions, tournaments and a sell shop, with its own resource pack.

> Player wiki: [Fishing Wiki](https://github.com/Pattonee/fishing-wiki) · Resource pack: [`fishing-resource-pack`](https://github.com/Pattonee/fishing-resource-pack)

## Features

- **Catch minigame**: every bite is a short fight, harder for rarer fish
- **Custom fish** with rarity, weight range and spawn conditions (biome, time, weather, sky, moon phase)
- **Rods and armor sets** with their own stats and set bonuses
- **Fishing levels and XP**, per-player stats and personal records
- **Bestiary GUI**: species caught and still missing
- **Daily missions** with rewards and a daily prize
- **Tournaments** by points, total weight, quantity or biggest fish, with a live leaderboard
- **Sell shop** through Vault, and leaderboards by XP, catches or records
- **Luck breakdown** command that explains every luck source and what it means per rarity
- **Custom textures** for every fish and rod through the resource pack
- Everything configurable from YAML: `config.yml`, `messages.yml`, `fish.yml`, `rods.yml`, `sets.yml`, `quests.yml`

## Commands

Aliases: `/fishing`, `/fish`, `/pesca`

| Command | Description |
|---|---|
| `/fishing stats [player]` | Level, XP, catches, total weight, species, records |
| `/fishing bestiario` | Collection GUI |
| `/fishing missioni` | Today's missions |
| `/fishing top [xp\|catture\|record]` | Server leaderboards |
| `/fishing condizioni` | Biome, time, weather, moon and what you can catch here |
| `/fishing shop` | Sell your catch (requires Vault) |
| `/fishing luck` | Your luck, source by source |
| `/fishing torneo start <minutes> [mode]` | Start a tournament (admin) |
| `/fishing reload` · `/patti reload` | Reload configs (admin) |

## Tech

Java 25 · Paper API · Maven · YAML configuration · custom resource pack (item models and textures)

## Source code

The source code is private. This page shows what the project does.
Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

---

Made by **Stefano Patti** · Commissions open: [pattideveloping.web.app](https://pattideveloping.web.app)
