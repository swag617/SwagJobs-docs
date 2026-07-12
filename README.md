# Welcome to SwagJobs

> **SwagJobs** is an advanced jobs/profession plugin for Minecraft servers running Paper/Spigot 1.21+, built on top of the shared **SwagAPI** platform.

## What Makes SwagJobs Special?

SwagJobs turns everyday survival actions — mining, chopping, farming, fishing, fighting, building, enchanting, smelting, brewing, crafting — into a full profession system:

* **10 Jobs** — Miner, Lumberjack, Farmer, Fisher, Hunter, Builder, Enchanter, Smelter, Brewer, Crafter, each with its own hand-tuned per-action XP and money curve
* **Leveling Curve** — configurable max level (100 by default) with a per-job base XP requirement that scales with level and prestige
* **Prestige System** — up to 10 prestiges per job; prestiging resets your level to 1 in exchange for permanent XP and money multipliers, plus job points
* **Job Points & Prestige Shop** — earn job points from prestiging and daily login bonuses, spend them in an admin-configurable rewards shop (items or console commands)
* **Streak System** — chaining actions in the same job within a short window builds a combo multiplier, up to 4× money on very long streaks
* **Rank Multipliers** — permission-based rank tiers (Member/Axolotl/Lizard/Flea) grant extra XP and larger smelter caps
* **Boss Bar & Milestone Pings** — a live boss bar tracks level/XP/prestige progress, with action-bar pings at configurable XP percentage thresholds
* **Anti-Exploit Protection** — detects place-and-break farming loops (e.g. repeatedly placing/breaking melons) and can suppress XP and alert staff
* **Smelter Caps** — rank-based limits on how many furnaces/blast furnaces/smokers/brewing stands grant XP per player, preventing mass-automated farms
* **SwagTags Integration** *(optional)* — automatically grants Novice/Expert/Master prestige tags at prestige 1/5/10 when SwagTags is installed
* **SwagFishing Integration** *(optional)* — detects SwagFishing's custom fish rarities for Fisher XP, with a full vanilla-fishing fallback when SwagFishing isn't installed

## Core Philosophy

### Effort-Based Progression
XP and money are earned per action, scaled by rank, prestige, and streak — there's no gambling involved. Grinding a job consistently is always the fastest way to level it.

### Prestige Is a Real Choice
Prestiging resets your level to 1, but any level-up rewards you hadn't claimed yet are automatically paid out first, so you never lose money by prestiging. In exchange you get a permanent XP/money multiplier and 100 job points to spend in the shop.

### Fully Configurable
Every job's per-action XP and money values live in `config.yml`, along with rank multipliers, prestige scaling, milestone thresholds, daily bonus amounts, and anti-exploit tuning — all reloadable in-game without a restart.

## Quick Links

| Feature | Description | Link |
|---------|-------------|------|
| **Installation** | Get started in a few minutes | [Installation Guide](getting-started/installation.md) |
| **Job Types** | See all 10 jobs and their actions | [Job Types](core-features/job-types.md) |
| **Leveling & Prestige** | Understand the XP/money curve and prestige math | [Leveling & Progression](core-features/leveling.md) |
| **Admin Commands** | Manage the plugin and players | [Admin Commands](admin-commands.md) |

## Feature Highlights

### Ten Jobs, One Curve
Every job shares the same underlying leveling math (`base XP × level × prestige scaling`), but each job defines its own per-action XP/money table — mining diamond ore, chopping oak logs, and hunting a warden all reward differently.

### Streak Multiplier
Chaining actions in the same job (within a 5-second window) builds a streak that boosts your money multiplier on a diminishing-returns curve, from 1.0× up to a hard cap of 4.0× at a 2000-action streak.

### Prestige Shop
Server owners define shop items (physical items or console commands) with a cost in job points, an optional purchase limit per player, and slot placement — either by hand-editing `prestige_shop.yml` or through the in-game `/jobs shopedit` GUI.

### Built on SwagAPI
SwagJobs doesn't manage its own database connection or economy hook — it borrows SwagAPI's shared database service (SQLite or MySQL, whichever SwagAPI is configured for), economy service, player-data service, and event bus. **SwagAPI must be installed and enabled before SwagJobs will start.**

## Community

SwagJobs is actively developed and refined based on real server feedback — job balance, prestige pacing, and anti-exploit rules are all tuned from live play data.

**Want to contribute?**
* Report bugs
* Suggest job-balance changes
* Share prestige shop item ideas

## Credits

**Developer:** Swag
**Built With:** Java 17+, Paper API, SwagAPI

## License

SwagJobs is proprietary software developed for Swag.
All rights reserved © 2026

---

> **Need Help?** Check out the [Troubleshooting](troubleshooting.md) page or join the [Discord](https://discord.gg/9rKuThh6yU)!
