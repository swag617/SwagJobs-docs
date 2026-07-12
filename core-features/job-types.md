# 💼 Job Types

SwagJobs ships with 10 jobs. Selecting a job with `/jobs select <job>` makes it your **active job** — only your active job earns XP and money from matching actions.

| Job | Display Name | Icon | Trigger |
|-----|--------------|------|---------|
| `MINER` | Miner | Diamond Pickaxe | Breaking ore/stone-type blocks |
| `LUMBERJACK` | Lumberjack | Diamond Axe | Breaking log blocks |
| `FARMER` | Farmer | Diamond Hoe | Planting/harvesting crops |
| `FISHER` | Fisher | Fishing Rod | Catching fish (vanilla or SwagFishing) |
| `HUNTER` | Hunter | Diamond Sword | Killing mobs |
| `BUILDER` | Builder | Bricks | Placing blocks |
| `ENCHANTER` | Enchanter | Enchanting Table | Enchanting items |
| `SMELTER` | Smelter | Furnace | Smelting/brewing in registered blocks |
| `BREWER` | Brewer | Brewing Stand | Brewing potions in registered stands |
| `CRAFTER` | Crafter | Crafting Table | Crafting items |

Each job's per-action XP and money values are configured under `jobs.<job>.actions.<key>` in `config.yml` — see [Configuration](../getting-started/configuration.md). If an action has no explicit XP/money entry, SwagJobs falls back to the job's `default-xp`/`default-money`, and ultimately to built-in tier heuristics based on the material/entity name.

## Miner

Triggers on `BlockBreakEvent` for ore, stone, and similar terrain blocks (matched by material name containing `ORE`, `STONE`, `DEEPSLATE`, `OBSIDIAN`, `SAND`, `GRAVEL`, etc). The action key is the block's exact `Material` name (e.g. `DIAMOND_ORE`).

* **Skips player-placed blocks** — a block tagged with `placed` metadata (set whenever any block is placed) does not grant Miner XP, preventing place-and-break farming
* Also protected by [place-break anti-exploit detection](../getting-started/configuration.md) for any block placed and broken repeatedly at the same location

## Lumberjack

Triggers on `BlockBreakEvent` for any block in the vanilla `Tag.LOGS` tag (all log/stem/wood variants). Action key is the lowercase material name (e.g. `oak_log`).

* Skips player-placed logs (`placed` metadata) and is covered by place-break detection

## Farmer

Triggers on both `BlockPlaceEvent` (for replanting) and `BlockBreakEvent` (for harvesting) across wheat, carrots, potatoes, beetroots, nether wart, sugar cane, pumpkin, melon, cocoa, sweet berry bush, and hay block.

* **Crop maturity check** — for age-based crops (`Ageable` block data), XP is only granted when breaking a fully-grown crop
* **Sugar cane** — only awards XP when breaking a non-base segment (i.e. actual harvested growth, not the planted base block)
* Covered by place-break detection on both plant and harvest

## Fisher

Dual-mode listener on the vanilla `PlayerFishEvent` (state `CAUGHT_FISH`):

1. **SwagFishing present** — inspects the caught item's lore/display name for a rarity keyword (`quartz`, `emerald`, `sapphire`, `ruby`, `amethyst`, `prismatic`) and uses that as the action key
2. **No rarity detected / SwagFishing absent** — falls back to the vanilla item type (`cod`, `salmon`, `tropical_fish`, `pufferfish`, or generic `fish` for anything else — treasure catches like `bow` or `enchanted_book` are configured individually under `jobs.fisher.vanilla-fishing.fish`)

> SwagFishing doesn't fire its own catch event — it expects SwagJobs to detect its catches off the same vanilla `PlayerFishEvent`, so both integration modes share one listener.

## Hunter

Triggers on `EntityDeathEvent` when the entity has a killer. Action key is the entity type name, lowercase (e.g. `zombie`, `ender_dragon`).

* **Spawner-sourced mobs** — if the entity spawned from a monster spawner (or carries `spawner` metadata) and a `spawner_<mob>` XP entry exists in config, that reduced-rate key is used instead of the normal one
* **Mob-stacking plugin compatibility** — reads common stack-size metadata keys (`SwagJobs_stack`, `stack`, `stack-size`, etc). If a stacked mob has more than 1 remaining, XP/drops for the current kill are processed, drops and dropped XP are cleared, and a replacement entity is respawned with `stackSize - 1` instead of granting bulk XP for every layer in a single kill

## Builder

Triggers on `BlockPlaceEvent`, excluding the same crop materials Farmer already covers (to avoid double-dipping when planting). Action key is the placed block's material name.

* Covered by place-break detection

## Enchanter

Triggers on `EnchantItemEvent`. The action key is bucketed by the enchant's experience-level cost:

| XP Level Cost | Action Key |
|---------------|------------|
| < 15 | `level_1` |
| 15–29 | `level_15` |
| ≥ 30 | `level_30` |

## Smelter

Triggers on `FurnaceSmeltEvent`, but **only for registered smelter blocks** (see [Smelter Caps](#smelter-caps) below). Action key is the smelted result's material name.

* The block must be registered to the player (ownership tracked in the database) and within that player's smelter cap
* Covered by place-break detection

## Brewer

Triggers on `BrewEvent` for registered brewing stands (same ownership/cap system as Smelter). Counts how many of the 3 potion slots contain a potion-type item and processes the `regular_potion` action once **per potion produced** in that brew cycle (up to 3 XP grants per brew).

## Crafter

Triggers on `CraftItemEvent`. Action key is the crafted result's material name.

* **Shift-click crafting** — calculates the maximum number of completions possible from the smallest ingredient stack and grants XP for every completed craft, not just one

## Smelter Caps

Smelter and Brewer XP is gated by a **rank-based cap** on how many furnace/blast furnace/smoker/brewing stand blocks can grant XP per player — this prevents a single player from wiring up dozens of automated smelters for infinite passive XP. Only the first `cap` blocks registered to a player (in registration order) are authorized; the rest smelt/brew normally but grant no job XP.

| Rank | Default Cap |
|------|--------------|
| Member | 10 |
| Axolotl | 15 |
| Lizard | 20 |
| Flea | 25 |

Caps are configurable per-rank in `config.yml` under `rank-caps`, and per-block-type under `block-caps`. See [Configuration](../getting-started/configuration.md).

## Anti-Exploit Protection

Miner, Lumberjack, Farmer, Builder, Smelter, and Brewer are all guarded by **place-break cycle detection**: repeatedly placing and breaking the same tracked block at the same location (a classic exploit for blocks like melons) is capped at a configurable number of cycles before XP is silently suppressed for that location. See [Configuration](../getting-started/configuration.md#anti-exploit-place-break-detection).
