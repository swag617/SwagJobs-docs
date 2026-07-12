# 🩹 Troubleshooting

## Installation Issues

### Plugin Disables Itself on Startup

**Symptom:** Console shows `SwagAPI IDatabaseService not found! Is SwagAPI loaded? Disabling.`

**Cause:** SwagJobs has a hard dependency on SwagAPI's database service. If SwagAPI isn't installed, not enabled, or loaded *after* SwagJobs, the plugin refuses to start.

**Fix:** Install SwagAPI and make sure it loads before SwagJobs (check your `plugins/` folder — SwagJobs declares `depend: [SwagAPI]` in `plugin.yml`, so Bukkit should already order this correctly, but a corrupted or disabled SwagAPI install will still block SwagJobs).

### Commands Report "Unknown Command"

**Symptom:** `/jobs` or `/SwagJobsdev` isn't recognized right after a restart.

**Cause:** SwagJobs registers its commands on a 1-tick delay after `onEnable()` to avoid a Paper async command-builder race condition. This is normally invisible, but if standard registration fails, SwagJobs falls back to force-registering the command into the server's command map via reflection.

**Fix:** Check console for `Commands registered successfully.` If you see `Force-registered '...' into CommandMap via reflection`, that's the fallback path working as intended — no action needed. If commands are still missing, restart the server.

## Economy Issues

### No Money Rewards Despite Earning XP

**Symptom:** XP increases and level-ups happen, but no currency is deposited.

**Fix:**
1. Confirm console shows `Hooked SwagAPI IEconomyService (...)` on startup — if it's missing, SwagAPI doesn't have an economy provider hooked
2. Confirm `money.enabled: true` in `config.yml`
3. Run `/SwagJobsdev checkcurve <player> <job>` to verify the expected money reward for their current level/prestige

## Job Progression Issues

### No XP From Breaking/Placing/Killing

**Symptom:** Actions that should grant XP for the active job silently do nothing.

**Checklist:**
1. **Is a job actually active?** Run `/jobs progress` — if no job is selected, no XP is ever granted
2. **Is the job at max level already?** SwagJobs stops granting XP once `progress.getLevel() >= max-level` for that job — prestige to continue
3. **Was the block player-placed?** Miner, Lumberjack, and Builder all check for `placed` metadata and skip player-placed blocks for Miner/Lumberjack to prevent trivial farming
4. **Place-break exploit suppression?** If the same block was placed and broken at the same location too many times (`anticheat.place-break-max-cycles`, default 3), XP is silently suppressed — check console for `[Anti-Exploit] <player> exceeded place-break cycles ...`
5. **Is the action key configured?** If `getActionXP()` returns `0.0` for that action, no XP is granted at all — check `jobs.<job>.actions` in `config.yml`

### Smelting/Brewing Gives No XP

**Symptom:** A furnace or brewing stand smelts/brews but grants no Smelter/Brewer XP.

**Cause:** Smelter and Brewer XP only apply to **registered** blocks that are within the owning player's smelter cap. An unregistered furnace, or a furnace beyond the player's cap (see [Job Types → Smelter Caps](core-features/job-types.md#smelter-caps)), grants no XP.

**Fix:** Check `/SwagJobsdev smeltercap get <rank>` to confirm the configured cap, and confirm the block was placed/registered by that player while under their cap.

### Enchanting/Brewing XP Doesn't Match config.yml

**Symptom:** Enchanter or Brewer XP values in `config.yml` don't seem to apply.

**Cause:** Enchanter buckets XP-level cost into three keys — `level_1` (<15), `level_15` (15–29), `level_30` (≥30) — and Brewer always uses a single `regular_potion` key per potion produced. Make sure your custom action entries under `jobs.enchanter.actions` and `jobs.brewer.actions` use these exact keys, not arbitrary ones.

## Prestige & Tags

### `/jobs prestige` Says You're Not High Enough Level

**Cause:** A job must be at the configured `xp.max-level` (default 100) before it can be prestiged, and below `prestige.max-prestige` (default 10).

### Prestige Tags Aren't Being Granted

**Symptom:** A player hits prestige 1/5/10 but gets no tag.

**Checklist:**
1. Is SwagTags installed and enabled? Check console for `SwagTags plugin hooked successfully for tag management!` — if you instead see `SwagTags plugin not found!`, tags are disabled entirely
2. Tags are only granted at prestige **1, 5, and 10** — no other tier triggers a grant
3. If the player already owns a tag with that exact suffix, no duplicate is created (check console for "already owns this tag")
4. As a manual workaround, admins can force-grant a tag with `/granttag <player> <job> <tier>`

## Anti-Exploit False Positives

**Symptom:** A legitimate player gets flagged by place-break detection during normal farming.

**Fix:** Increase `anticheat.place-break-max-cycles` and/or `anticheat.place-break-timeout-seconds` in `config.yml`, or remove the material from `anticheat.track-exploit-blocks` if it's causing too many false positives for your server's farm designs. Reload with `/jobs reload`.

## Getting Further Help

* [Admin Commands](admin-commands.md) — full command reference, including `/SwagJobsdev checkcurve` for diagnosing XP/money math
* [Configuration](getting-started/configuration.md) — every config key explained
* Join the [Discord](https://discord.gg/9rKuThh6yU) for direct support
