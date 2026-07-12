# 📦 Installation

## Requirements

Before installing SwagJobs, make sure your server meets these requirements:

### Minimum Requirements
* **Minecraft:** 1.21+ (Paper or Spigot)
* **Java:** 17+
* **SwagAPI** — **hard dependency.** SwagJobs will not enable without it (see below).

### Optional Dependencies
* **SwagFishing** — enables SwagJobs to detect SwagFishing's custom fish rarities for Fisher XP (vanilla fishing still works without it)
* **SwagTags** — enables automatic prestige-tag rewards at prestige 1, 5, and 10

> **SwagAPI is required.** SwagJobs looks up SwagAPI's `IDatabaseService` on startup. If SwagAPI isn't installed and enabled first, SwagJobs logs a severe error and disables itself immediately.

## Quick Installation

### Step 1: Install SwagAPI First

SwagJobs is built entirely on top of SwagAPI's shared services — database connection pool, economy hook, player-data service, and cross-plugin event bus. Install and enable SwagAPI before installing SwagJobs.

### Step 2: Download & Install SwagJobs

1. Download the latest `SwagJobs.jar`
2. **Stop your server** (required)
3. Place `SwagJobs.jar` in your `plugins/` folder — SwagAPI must already be present
4. **Start your server**

On startup, SwagJobs will:
* Hook SwagAPI's database, economy, player-data, and event-bus services
* Generate `config.yml` and `prestige_shop.yml` with default values
* Create its database tables on SwagAPI's shared database connection

### Step 3: Verify Installation

Check the console for:
```
Hooked SwagAPI IDatabaseService.
Hooked SwagAPI IEconomyService (...).
Hooked SwagAPI IPlayerDataService.
Hooked SwagAPI IEventBusService.
SwagAPI hook complete.
Successfully connected to SwagAPI shared database.
Commands registered successfully.
SwagJobs has been enabled!
```

Then run in-game:
```
/jobs help
```

> **Command Aliases:** `/jobs` is the primary command, with `/job` and `/j` as aliases.

## First-Time Setup

### 1. Pick a Job

```
/jobs
```
Opens the job selection GUI. Selecting a job sets it as your **active job** — only your active job earns XP and money from actions.

### 2. Optional: Install SwagFishing

If SwagFishing is installed, SwagJobs automatically detects its custom fish (by rarity, read from the caught item's lore/name) and awards Fisher XP using the `swagfishing.custom-fish` table in `config.yml` instead of the vanilla fish table. No extra setup required — just install both plugins and restart.

Check console for:
```
SwagFishing detected - using custom fish rarities
```

### 3. Optional: Install SwagTags

If SwagTags is installed and enabled, SwagJobs hooks it via reflection (no compile-time dependency) so it can grant preset prestige tags automatically. Check console for:
```
SwagTags plugin hooked successfully for tag management!
```

If SwagTags isn't found, tag rewards simply don't fire — everything else works normally.

## File Structure

After installation, you'll have:

```
plugins/SwagJobs/
├── config.yml            # Main configuration (jobs, XP, prestige, milestones, anti-exploit)
├── prestige_shop.yml      # Prestige Shop items (editable in-game via /jobs shopedit)
└── logs/
    └── shop_purchases.log # Append-only log of prestige shop purchases
```

Player data and job progress are **not** stored in a standalone SwagJobs database file — they live in SwagAPI's shared database (SQLite or MySQL, depending on how SwagAPI is configured).

> **Migrating from a legacy install?** If a standalone `SwagJobs.db` (or an old `fleajobs.db`) is found in the plugin's data folder on startup, SwagJobs automatically imports its rows into SwagAPI's shared database and renames the old file to `<name>.imported` so it's never re-imported.

## Troubleshooting Installation

### Plugin Disables Itself Immediately

**Issue:** Console shows `SwagAPI IDatabaseService not found! Is SwagAPI loaded? Disabling.`

**Solution:** Install and enable SwagAPI, then restart the server. SwagAPI must load before SwagJobs.

### Commands Not Registering

**Issue:** `/jobs` or `/SwagJobsdev` says "Unknown command."

**Solution:** SwagJobs registers commands on a 1-tick delay after enable (to avoid a Paper async command-builder race). If `plugin.yml` registration fails for any reason, SwagJobs force-registers the command into the server's command map via reflection as a fallback — check console for "Force-registered" log lines, or simply restart.

### No Money Rewards

**Issue:** Players earn XP but no in-game currency.

**Solution:** Confirm SwagAPI's `IEconomyService` is enabled (console should show `Hooked SwagAPI IEconomyService (...)`) and that `money.enabled` is `true` in `config.yml`.

## Next Steps

[Configuration](configuration.md)

[Job Types](../core-features/job-types.md)
