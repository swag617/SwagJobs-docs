# 📈 Leveling & Progression

## XP Required Per Level

```
requiredXP = (baseXP × level) × (1 + prestige × xp-requirement-per-prestige)
```

* `baseXP` — each job's `base-xp` (falls back to `xp.base-xp-per-level`, default `250.0`)
* `level` — the player's **current** level in that job
* `xp-requirement-per-prestige` — default `0.05` (+5% required XP per prestige tier)

## XP Gained Per Action

```
finalXP = baseActionXP × rankMultiplier × (1 + prestige × xp-gain-per-prestige)
```

* `baseActionXP` — the action's configured `xp` value (see [Job Types](job-types.md))
* `rankMultiplier` — from `rank-multipliers`, based on the player's highest `SwagJobs.rank.*` permission
* `xp-gain-per-prestige` — default `0.02` (+2% XP gain per prestige tier)

Streak does **not** affect XP gain — only money.

## Money Reward Per Action

```
finalMoney = baseActionMoney × (1 + prestige × money-per-prestige) × streakMultiplier
```

Rounded to 2 decimal places. If an action has no explicit `money` value, SwagJobs falls back to `default-money`, then to `baseActionXP × money.money-per-xp`.

## Money Reward Per Level-Up

```
levelUpMoney = base-money-per-level × newLevel × (1 + prestige × money-per-prestige)
```

Level-up rewards are queued as **unclaimed rewards** rather than paid out instantly — collect them from the reward/collection menu.

## Streak Multiplier

Chaining actions in the *same job* within a 5-second window builds a per-player, per-job streak. The streak resets to 1 if more than 5 seconds pass between actions of that job.

```
progress = (min(streak, 2000) / 2000) ^ 0.3667
multiplier = 1.0 + 3.0 × progress   (rounded to 1 decimal place)
```

This produces a diminishing-returns curve:

| Streak | Multiplier |
|--------|------------|
| 0 | 1.0x |
| 10 | 1.4x |
| 50 | 1.8x |
| 100 | 2.0x |
| 250 | 2.4x |
| 500 | 2.8x |
| 1000 | 3.3x |
| 2000+ | 4.0x (hard cap) |

The streak multiplier only affects **money**, not XP.

## Rank Multipliers

Rank is determined by the highest `SwagJobs.rank.*` permission the player holds, checked in this order: `flea` → `lizard` → `axolotl` → `member` (default). Each rank has its own XP multiplier (`rank-multipliers`) and smelter cap (`rank-caps`) — see [Permissions](../permissions.md) and [Configuration](../getting-started/configuration.md).

## Milestone Pings

The moment an XP gain carries a player's progress-toward-next-level across a configured percentage threshold (default `[50, 75, 90]`), an action-bar message fires once for that threshold. Fully configurable — see [Configuration](../getting-started/configuration.md#milestones-action-bar-pings).

## Boss Bar

A live boss bar tracks `{job}`, `{level}`, `{xp}`/`{xp_required}`, `{percentage}`, and `{prestige}` while a player is actively earning XP, auto-hiding after a configurable delay of inactivity.

## Prestige

Once a job reaches the configured max level (default `100`), it becomes eligible to prestige:

```
/jobs prestige
```

Prestiging:
1. **Auto-claims** any unclaimed level-up rewards for the job's current prestige tier that haven't been collected yet — you never lose money by prestiging
2. Resets the job's **level to 1** and **XP to 0**
3. Increments **prestige** by 1 (up to `prestige.max-prestige`, default `10`)
4. Grants **+100 job points**
5. If SwagTags is installed, checks whether the new prestige tier (1, 5, or 10) unlocks a tag — see below

Each prestige tier permanently improves that job's multipliers:

* **+2% XP gain** per prestige (`xp-gain-per-prestige`)
* **+8% money reward** per prestige (`money-per-prestige`)
* **+5% XP required per level** per prestige (`xp-requirement-per-prestige`) — the tradeoff for the permanent bonuses

At prestige 10 (max), for example: +20% XP gain, +80% money, and +50% more XP required per level compared to prestige 0.

### Prestige Tags (SwagTags Integration)

If the optional **SwagTags** plugin is installed, reaching prestige **1**, **5**, or **10** in a job automatically grants a preset cosmetic tag:

| Prestige Reached | Tier | Example (Miner) |
|-------------------|------|------------------|
| 1 | Novice | `⛏ Miner Novice` (blue/aqua gradient) |
| 5 | Expert | `⛏ Miner Expert` (purple/pink gradient) |
| 10 | Master | `⛏ Miner Master` (deep purple/magenta gradient) |

Reaching a new tier automatically removes the previous tier's tag for that job, so a player only ever holds their current tier. Every job has its own emoji-prefixed tag set. This integration uses reflection (no compile-time dependency on SwagTags), so SwagJobs works fine without SwagTags installed — tag rewards simply don't fire.

## Job Points

A separate spendable currency (distinct from your server's economy) earned from:

* **Prestiging** — +100 per prestige
* **Daily bonus** — a configurable amount (default 25) granted once per real-world day on join

Job points are spent in the [Prestige Shop](rewards.md).

## Debug Mode

Admins with `SwagJobs.admin` can toggle a personal debug overlay:

```
/jobs debug
```

While enabled, every XP-earning action prints a full breakdown (base XP, rank multiplier, prestige multiplier, base money, streak multiplier) directly to chat — useful for tuning `config.yml` values.
