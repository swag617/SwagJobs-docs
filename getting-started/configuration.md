# ⚙️ Configuration

All SwagJobs settings live in `plugins/SwagJobs/config.yml`. Run `/jobs reload` after editing to apply changes without a restart.

## Database

```yaml
database:
  type: SQLITE
  file: SwagJobs.db
```

> **Note:** These keys are informational only. SwagJobs no longer opens its own database connection — it borrows SwagAPI's shared connection pool (SQLite or MySQL, whichever SwagAPI itself is configured for) via `IDatabaseService`. The actual storage backend is controlled by SwagAPI's own configuration, not this block.

## XP & Leveling

```yaml
xp:
  max-level: 100
  base-xp-per-level: 250.0
```

* `max-level` — the level cap for every job (before prestiging)
* `base-xp-per-level` — fallback base XP requirement used if a job doesn't define its own `base-xp` (see [Job Types](../core-features/job-types.md))

## Money

```yaml
money:
  base-money-per-level: 6.25
  money-per-xp: 0.02
  enabled: true
```

* `base-money-per-level` — used in the level-up money reward formula
* `money-per-xp` — fallback money-per-action rate when a job/action doesn't define explicit `money` values
* `enabled` — master switch for money payouts (XP still accrues even if this is `false`)

## Rank Multipliers & Caps

```yaml
rank-multipliers:
  member: 1.0
  axolotl: 1.05
  lizard: 1.1
  flea: 1.15

rank-caps:
  member: 10
  axolotl: 15
  lizard: 20
  flea: 25
```

Rank is determined by the highest `SwagJobs.rank.*` permission a player holds (see [Permissions](../permissions.md)).

* `rank-multipliers` — XP multiplier applied per action, by rank
* `rank-caps` — smelter cap (max XP-granting furnaces/blast furnaces/smokers/brewing stands) per rank

## Prestige

```yaml
prestige:
  enabled: true
  max-prestige: 10
  xp-gain-per-prestige: 0.02
  money-per-prestige: 0.08
  xp-requirement-per-prestige: 0.05
  reset-level-on-prestige: true
  keep-unclaimed-rewards: true
```

* `max-prestige` — how many times a job can be prestiged
* `xp-gain-per-prestige` — +2% XP gain multiplier per prestige tier (stacks additively: prestige 5 = +10% XP)
* `money-per-prestige` — +8% money reward multiplier per prestige tier
* `xp-requirement-per-prestige` — +5% XP *required* per level, per prestige tier (levels get harder as you prestige)

See [Leveling & Progression](../core-features/leveling.md) for the exact formulas.

## Prestige Shop

```yaml
prestige-shop:
  enabled: true
  items: ...
```

> **This block is legacy and unused.** The actual Prestige Shop is configured entirely through **`prestige_shop.yml`** (a separate file, generated alongside `config.yml`), either by hand-editing it or via `/jobs shopedit` in-game. See [Rewards & Prestige Shop](../core-features/rewards.md) for the real item schema.

## Milestones (Action Bar Pings)

```yaml
milestones:
  enabled: true
  percentages: [50, 75, 90]
  message: "&a&l{job} &7| &fYou're &a{percent}% &7to level {next_level}!"
```

Fires an action-bar message the moment an XP gain carries a player across one of the configured percentage thresholds toward their next level. Placeholders: `{job}`, `{percent}`, `{next_level}`.

## Daily Bonus

```yaml
daily-bonus:
  enabled: true
  job-points: 25
  message: "&a&lDAILY BONUS &8» &7You received &a{points} job points &7for playing today!"
```

Grants job points once per real-world day, the first time a player joins. Placeholder: `{points}`.

## Milestone Rewards (Console Commands)

```yaml
# milestone-rewards:
#   MINER:
#     25:
#       - "give %player% diamond 5"
#     50:
#       - "eco give %player% 100"
```

Commented out by default. Uncomment and fill in to run console commands automatically the moment a player hits a specific level in a specific job — fires once, alongside the normal money reward. `%player%` is replaced with the player's name. Job names must be uppercase (`MINER`, `LUMBERJACK`, etc.).

## Boss Bar

```yaml
boss-bar:
  enabled: true
  color: GREEN
  style: SOLID
  hide-delay: 2.5
  title: '&a{job} &7| &fLevel {level} &7| &e{xp}/{xp_required} XP &7({percentage}%) &7| &dPrestige {prestige}'
```

Shows a live boss bar while a player is gaining XP, auto-hiding after `hide-delay` seconds of inactivity. `color`/`style` accept any Bukkit `BarColor`/`BarStyle` enum value. Placeholders: `{job}`, `{level}`, `{xp}`, `{xp_required}`, `{percentage}`, `{prestige}`.

## Block Caps

```yaml
block-caps:
  enabled: true
  blocks:
    FURNACE: { member: 10, axolotl: 15, lizard: 20, flea: 25 }
    BLAST_FURNACE: { member: 10, axolotl: 15, lizard: 20, flea: 25 }
    SMOKER: { member: 10, axolotl: 15, lizard: 20, flea: 25 }
    BREWING_STAND: { member: 10, axolotl: 15, lizard: 20, flea: 25 }
```

Per-block-type caps mirroring `rank-caps`, used by the smelter cap system — see [Job Types → Smelter](../core-features/job-types.md).

## Anti-Exploit (Place-Break Detection)

```yaml
anticheat:
  place-break-max-cycles: 3
  place-break-timeout-seconds: 120
  track-exploit-blocks:
    - MELON_BLOCK
    - PUMPKIN
    - MELON
  alert-admins: false
  admin-permission: "SwagJobs.admin.alerts"
  flag-cooldown-ms: 60000
```

Tracks players who place a tracked block and break it themselves repeatedly at the same location (a classic farming exploit). Once a location's cycle count exceeds `place-break-max-cycles`, XP is silently suppressed for that block and a console warning is logged.

* `track-exploit-blocks` — materials tracked for place-break cycling
* `place-break-timeout-seconds` — how long a location's cycle record survives before expiring
* `alert-admins` — if `true`, online staff holding `admin-permission` get a chat alert (throttled by `flag-cooldown-ms` per player)

> This system is separate from the older macro/CPS-based anti-cheat, which has been removed from SwagJobs — that functionality now lives in **SwagAC**.

## Job Configuration

Each job under `jobs:` defines its own `enabled`, `display-name`, `icon`, `base-xp`, `default-money`, `default-xp`, and an `actions:` map of per-block/mob/item XP and money values. See [Job Types](../core-features/job-types.md) for the full breakdown per job.

## Next Steps

[Job Types](../core-features/job-types.md)

[Leveling & Progression](../core-features/leveling.md)
