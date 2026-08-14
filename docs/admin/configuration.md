# Configuration basics

The main configuration is `plugins/VoidChestPlus/config.yml`.

## A safe editing routine

1. Make a copy of `config.yml`.
2. Change one section at a time.
3. Keep YAML indentation with spaces, not tabs.
4. Run `/vc reload`.
5. Check the console for warnings and test one chest.

{% hint style="warning" %}
Changing `database.type` requires a full server restart. Most other settings, including sell interval, prices, hooks, GUI and hologram provider, are refreshed by `/vc reload`.
{% endhint %}

## Where each setting lives

| You want to change… | Section or file |
| --- | --- |
| Sell source and prices | `shop-provider` and `prices.yml` |
| Sell speed, player limit, worlds | `settings` |
| Chest tiers and ranges | `chests` |
| Boost | `boost` |
| Fuel | `fuel` |
| Purging unsellable items | `purge` |
| Holograms | `holograms` and `hologram-lines` |
| Menu layout | `gui` |
| Messages and language | `settings.language` and `lang/` |
| YAML, SQLite or MySQL | `database` |

## The settings most servers change

```yaml
settings:
  language: en
  sell-interval: 300
  max-chests-per-player: 3
  collect-unsellable: true
  player-filter-enabled: true
  permission-multipliers: true
  disabled-worlds: []
```

| Key | Meaning |
| --- | --- |
| `sell-interval` | Time between sell cycles in ticks. `20` ticks = 1 second. |
| `max-chests-per-player` | Normal placed-chest limit. `0` means unlimited. |
| `collect-unsellable` | Moves unsellable ground drops into the physical chest when space is available. |
| `player-filter-enabled` | Lets owners manage a per-chest filter in the GUI. |
| `permission-multipliers` | Enables `voidchestplus.multiplier.<number>`. |
| `disabled-worlds` | Case-insensitive world names where placement is blocked. |

Example world blocklist:

```yaml
settings:
  disabled-worlds:
    - world_spawn
    - world_nether
```

## Values that use different units

| Setting | Unit |
| --- | --- |
| `settings.sell-interval` | ticks |
| `settings.chunk-visualization.duration` | ticks |
| `database.autosave-interval` | seconds |
| `database.sell-persist-throttle` | seconds |
| `boost.duration` | seconds per purchase |
| `/vc event ... <minutes>` | minutes |
| `database.mysql.max-lifetime` | milliseconds |

## Built-in safeguards

- Invalid GUI sizes fall back to a valid size. Inventory sizes must be 9–54 and divisible by 9.
- Chest range is restricted to `1`, `3` or `5`; invalid even values are rounded down.
- Unknown materials fall back or produce a console warning, depending on the field.
- Updates add missing fixed config keys without overwriting your values.
- The custom `chests:` section is never automatically rebuilt.

## Security-sensitive option

Keep this disabled unless a stacker plugin truly stores its stack size in item lore:

```yaml
settings:
  lore-stack-detection: false
```

Lore is player-influenced. Enabling this can pay players for an amount written in renamed item lore. Prefer RoseStacker, WildStacker or UltimateStacker API support.
