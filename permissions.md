# 🔑 Permissions

## Registered Permission Nodes

These nodes are formally declared in `plugin.yml`:

| Permission | Default | Description |
|-----------|---------|-------------|
| `SwagJobs.use` | `true` | Use the jobs plugin |
| `SwagJobs.admin.reload` | `op` | Reload `config.yml` and the Prestige Shop (`/jobs reload`) |
| `SwagJobs.admin.reset` | `op` | Reset player job data (`/jobs reset`) |
| `SwagJobs.admin.granttag` | `op` | Grant preset prestige tags to players (`/granttag`) |
| `SwagJobs.admin.shopedit` | `op` | Open the Prestige Shop editor GUI (`/jobs shopedit`) |
| `SwagJobs.rank.member` | `true` | Member rank — base XP multiplier and smelter cap |
| `SwagJobs.rank.axolotl` | `false` | Axolotl rank — higher XP multiplier and smelter cap |
| `SwagJobs.rank.lizard` | `false` | Lizard rank — higher XP multiplier and smelter cap |
| `SwagJobs.rank.flea` | `false` | Flea rank — highest XP multiplier and smelter cap |

## Additional Nodes Checked in Code

These permission checks exist in the command handlers but are **not** declared in `plugin.yml`'s `permissions:` block. Bukkit treats an undeclared node as **op-only by default** (it falls back to `hasPermission()` → `isOp()`), so grant them explicitly through your permissions plugin if you want to hand them to non-op staff:

| Permission | Used By | Description |
|-----------|---------|-------------|
| `SwagJobs.admin` | `/jobs investigate`, `/jobs debug` | General admin actions not covered by a more specific node |
| `SwagJobs.dev` | `/SwagJobsdev` (command-level permission in `plugin.yml`) | Access to all dev/testing subcommands |
| `SwagJobs.admin.alerts` | Anti-exploit admin alerts (config `anticheat.admin-permission`) | Receive chat alerts when a player exceeds place-break cycle limits |

## Rank Priority

Rank multipliers and smelter caps are resolved by checking permissions in this order, taking the **highest** rank found:

```
flea → lizard → axolotl → member (default)
```

A player with both `SwagJobs.rank.lizard` and `SwagJobs.rank.axolotl` is treated as Lizard rank, not Axolotl.

## Notes

* `/jobs top`, `/jobs help`, `/jobs select`, `/jobs progress`, `/jobs prestige`, and `/jobs shop` require no special permission beyond being a player — they're covered by `SwagJobs.use`
* `SwagJobs.rank.member` defaults to `true`, meaning **every** player is at least Member rank out of the box
* Higher rank nodes (`axolotl`, `lizard`, `flea`) default to `false` — assign them manually as a reward/rank-up mechanic

## Configuration via Permission Plugin

```
# Promote a group to Lizard rank
/lp group vip permission set SwagJobs.rank.lizard true

# Let a trusted staff group edit the shop without full op
/lp group moderator permission set SwagJobs.admin.shopedit true

# Allow moderators to receive anti-exploit alerts
/lp group moderator permission set SwagJobs.admin.alerts true
```

## Related Pages

* [Admin Commands](admin-commands.md) — full command reference
* [Configuration](getting-started/configuration.md) — rank multipliers, caps, and anti-exploit settings
