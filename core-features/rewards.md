# 🎁 Rewards & Prestige Shop

## Level-Up Rewards

Every time a player levels up a job, a money reward is queued as an **unclaimed reward** (not paid out instantly). These accumulate in the player's collection until claimed. Prestiging automatically auto-claims any unclaimed rewards for the job's *current* prestige tier before resetting, so rewards are never lost to a prestige reset.

The reward amount uses the same formula as a normal level-up payout:

```
reward = base-money-per-level × level × (1 + prestige × money-per-prestige)
```

## Job Points

Job points are a separate, spendable currency (not tied to your server's economy plugin) used exclusively for the Prestige Shop. Earned from:

* **Prestiging** any job — always +100 job points
* **Daily bonus** — a configurable amount (default 25) granted once per real-world day, the first time a player joins that day

Check your balance and spend it via:

```
/jobs shop
```

## Prestige Shop

The Prestige Shop is a 54-slot GUI where players spend job points on admin-defined rewards — either physical items or console-command deliveries.

> **Important:** The Prestige Shop is configured through **`prestige_shop.yml`**, a separate file from `config.yml`. The `prestige-shop:` block that appears in `config.yml` is legacy and no longer read by the plugin.

### Item Schema (`prestige_shop.yml`)

```yaml
items:
  infinite_block_key:
    slot: 10
    material: TRIPWIRE_HOOK
    name: 'Infinite Block Key'
    rarity: COMMON
    lore:
      - '&7Unlock an Infinite Block!'
    cost: 20
    type: COMMAND
    commands:
      - 'crate givekey %player% infiniteblock 1'
    max-purchases: -1
    enabled: true

  rank_upgrade:
    slot: 13
    material: NETHER_STAR
    name: 'Rank Upgrade'
    rarity: LEGENDARY
    lore:
      - '&7Instantly promotes your rank!'
    cost: 250
    type: COMMAND
    commands:
      - 'lp user %player% parent promote default'
    max-purchases: 1
    enabled: true

  diamond_block_example:
    slot: 16
    material: DIAMOND_BLOCK
    name: 'Diamond Block'
    rarity: UNCOMMON
    lore:
      - '&7A physical item!'
    cost: 30
    type: ITEM
    max-purchases: -1
    enabled: true
```

| Field | Description |
|-------|-------------|
| `slot` | GUI slot (0–53) the item occupies |
| `material` | Bukkit `Material` used for the display icon (and the delivered item, for `type: ITEM`) |
| `name` | Display name (colour codes supported) |
| `rarity` | Optional: `COMMON`, `UNCOMMON`, `RARE`, `EPIC`, or `LEGENDARY` — adds a coloured rarity prefix/lore line automatically |
| `lore` | List of lore lines (colour codes supported) |
| `cost` | Job points required to purchase |
| `type` | `ITEM` (delivers a physical item to the player's inventory, or drops it if full) or `COMMAND` (runs console commands) |
| `commands` | List of console commands for `type: COMMAND`; `%player%` is replaced with the buyer's name |
| `max-purchases` | Max purchases per player; `-1` for unlimited |
| `enabled` | Set to `false` to hide the item without deleting it |

### Purchase Flow

1. Player clicks an item in `/jobs shop`
2. SwagJobs checks the player has enough job points and hasn't hit their `max-purchases` limit for that item
3. Delivery is attempted **before** points are spent — if delivery throws an exception, the purchase fails and the player keeps their points
4. On success, points are deducted and the purchase is logged to `plugins/SwagJobs/logs/shop_purchases.log`

### Editing the Shop In-Game

Admins with `SwagJobs.admin.shopedit` can open a visual shop editor:

```
/jobs shopedit
```

This writes changes directly back to `prestige_shop.yml`. You can also hand-edit the YAML file and run `/jobs reload` to apply changes.

## Claiming Rewards

Unclaimed level-up rewards are collected from your job progress GUI:

```
/jobs progress [job]
```
