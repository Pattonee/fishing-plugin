<!-- pattone:header -->
<p align="center"><img src="images/preview.png" alt="FishingPlugin" width="100%"/></p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.2.1-f26b1d?style=flat-square" alt="version 1.2.1"/>
  <img src="https://img.shields.io/badge/Paper-26.2-2b2b2b?style=flat-square&logo=papermc&logoColor=white" alt="Paper 26.2"/>
  <img src="https://img.shields.io/badge/Java-25-2b2b2b?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25"/>
  <img src="https://img.shields.io/badge/build-Maven-2b2b2b?style=flat-square&logo=apachemaven&logoColor=white" alt="build Maven"/>
  <img src="https://img.shields.io/badge/source-private-3a3e47?style=flat-square" alt="source private"/>
</p>
<!-- /pattone:header -->

# 🎣 FishingPlugin

An advanced fishing system for **Paper** servers (Minecraft 26.2, Java 25). It turns vanilla fishing into a full progression game: a catch minigame, custom fish with real conditions, rods and armor sets, levels, a bestiary, daily missions, tournaments and a sell shop, with its own resource pack.

> Player wiki: [Fishing Wiki](https://github.com/Pattonee/fishing-wiki) · Resource pack: [`fishing-resource-pack`](https://github.com/Pattonee/fishing-resource-pack)

<!-- pattone:gallery -->
## 📸 Screenshots

<p align="center"><img src="images/bestiary.png" width="100%" alt="Every fish has its own pixel-art texture"/><br/><sub>Every fish has its own pixel-art texture</sub></p>

<table><tr><td align="center"><img src="images/rods.png" width="400" alt="Rods, each with an idle and a cast texture"/><br/><sub>Rods, each with an idle and a cast texture</sub></td><td align="center"><img src="images/minigame.png" width="400" alt="The catch minigame, from the player wiki"/><br/><sub>The catch minigame, from the player wiki</sub></td></tr></table>
<!-- /pattone:gallery -->

## ✨ Features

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

## ⌨️ Commands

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

## 🧰 Tech

Java 25 · Paper API · Maven · YAML configuration · custom resource pack (item models and textures)

## 🔒 Source code

> [!NOTE]
> The source code is private: this page shows what the project does.
> Want something like this for your server or project? I build custom ones on commission: [pattideveloping.web.app](https://pattideveloping.web.app)

<!-- pattone:footer -->
---

<p align="center">
  <a href="https://pattideveloping.web.app"><img src="https://img.shields.io/badge/Commissions-open-f26b1d?style=for-the-badge" alt="Commissions open"/></a>
  <a href="https://www.fiverr.com/pattonee"><img src="https://img.shields.io/badge/Fiverr-pattonee-1dbf73?style=for-the-badge&logo=fiverr&logoColor=white" alt="Fiverr"/></a>
  <a href="https://github.com/Pattonee"><img src="https://img.shields.io/badge/More_projects-Pattonee-2b2b2b?style=for-the-badge&logo=github&logoColor=white" alt="More projects"/></a>
  <br/><sub>Made by <b>Pattone</b></sub>
</p>
