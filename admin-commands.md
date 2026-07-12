# 🛠️ Admin Commands

SwagJobs has three command roots: `/jobs` (aliases `/job`, `/j`) for both players and admins, `/SwagJobsdev` for OP-only testing/debugging tools, and `/granttag` for manually granting preset prestige tags.

## Player Commands (`/jobs`)

| Command | Description |
|---------|-------------|
| `/jobs` | Opens the job selection GUI |
| `/jobs select <job>` (`choose`) | Select a job as your active job |
| `/jobs progress [job]` (`stats`, `info`) | Open the job progress GUI — also where unclaimed rewards are collected |
| `/jobs prestige` | Prestige your active job (must be at max level) |
| `/jobs shop` (`prestigeshop`, `pshop`) | Open the Prestige Shop |
| `/jobs top [job]` | Show the top 10 players for a job (defaults to your active job) |
| `/jobs help` | Show the in-game help menu |

## Admin Commands (`/jobs`)

| Command | Permission | Description |
|---------|-----------|-------------|
| `/jobs investigate <player>` | `SwagJobs.admin` | Teleport to a player and vanish from non-admins, for silently observing them |
| `/jobs debug` | `SwagJobs.admin` | Toggle a personal debug overlay showing full XP/money breakdowns for your own actions |
| `/jobs shopedit` | `SwagJobs.admin.shopedit` | Open the visual Prestige Shop editor GUI |
| `/jobs reload` | `SwagJobs.admin.reload` | Reload `config.yml` and the Prestige Shop without restarting |
| `/jobs reset <player>` | `SwagJobs.admin.reset` | *(Registered permission node; command handler is not yet implemented — currently replies "Not yet implemented!")* |

## Dev/Testing Commands (`/SwagJobsdev`)

Requires OP or `SwagJobs.dev`. Intended for admins tuning XP curves and testing prestige — not for routine player management.

| Command | Description |
|---------|-------------|
| `/SwagJobsdev addpoints <player> <amount>` | Add job points to a player |
| `/SwagJobsdev setpoints <player> <amount>` | Set a player's job points to an exact value |
| `/SwagJobsdev addxp <player> <job> <amount>` | Add raw XP to a player's job progress |
| `/SwagJobsdev setxp <player> <job> <amount>` | Set a player's XP for a job to an exact value |
| `/SwagJobsdev giveprestige <player> <job>` | Increment a player's prestige by 1 for a job (also grants +100 job points; capped at max prestige) |
| `/SwagJobsdev setprestige <player> <job> <prestige>` | Set a player's prestige tier directly (0 to max) |
| `/SwagJobsdev setlevel <player> <job> <level>` | Set a player's level directly, resetting XP to 0 and backfilling level-up rewards for all levels up to it |
| `/SwagJobsdev addlevel <player> <job> <amount>` | Add levels to a player's job (capped at max level), resetting XP to 0 |
| `/SwagJobsdev clearlevels <player\|all> [--reset-prestige]` | Reset level to 1 and XP to 0 for every job; optionally also reset prestige to 0 |
| `/SwagJobsdev checkcurve <player> <job> [level] [prestige]` | Print a full breakdown of the XP/money curve for a given level/prestige — required XP, money reward, all active multipliers, and estimated actions needed |
| `/SwagJobsdev investigate <player>` | Teleport to a player and enable vanish (requires `VanishManager`) |
| `/SwagJobsdev smeltercap set <rank> <amount>` | Set the smelter cap for a rank and persist it to config |
| `/SwagJobsdev smeltercap get <rank>` | Print the current smelter cap for a rank |
| `/SwagJobsdev smeltercap reset` | Reset all smelter caps to their defaults |

## Tag Commands (`/granttag`)

Requires `SwagJobs.admin.granttag`. Manually grants a preset prestige tag without requiring the player to actually reach that prestige tier — **requires SwagTags to be installed**.

```
/granttag <player> <job> <tier>
```

* `<job>` — any job name (e.g. `miner`, `lumberjack`)
* `<tier>` — `novice` (prestige 1), `expert` (prestige 5), or `master` (prestige 10)

**Example:**
```
/granttag Steve miner expert
```

## Reload Behavior

`/jobs reload` re-reads `config.yml` (job actions, XP curve, prestige scaling, rank multipliers, milestones, anti-exploit settings) and reloads `prestige_shop.yml`. It does **not** require a server restart and does not affect currently-cached player data.

## Next Steps

[Permissions](permissions.md)

[Troubleshooting](troubleshooting.md)
