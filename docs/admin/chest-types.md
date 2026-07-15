# Chest types

Define tiers under `chests:` in `config.yml`. Each type has a unique ID used by `/vc give` and `/vc list`.

## Default types

| ID | Sell % | Upgrade path |
| --- | --- | --- |
| `basic` | 50% | → `advanced` |
| `advanced` | 75% | → `ultimate` |
| `ultimate` | 100% | → `vip` |
| `vip` | 150% | max |

## Useful fields

| Field | Meaning |
| --- | --- |
| `display-name` / `lore` | MiniMessage item text (`{percent}`, `{description}`) |
| `sell-percentage` | `0.5` = 50%, `1.5` = 150% |
| `material` | Fallback vanilla material |
| `itemsadder-id` / Oraxen / Nexo | Custom item when those plugins are present |
| `custom-model-data` | Resource-pack CMD (`0` = off) |
| `range` | `1` / `3` / `5` chunk footprint |
| `filter.mode` / `filter.items` | Type default filter |
| `upgrade-to` / `upgrade-cost` / `upgrade-currency` | Next tier; omit `upgrade-to` for max tier |

Add as many custom types as you want — just give each a unique ID.
