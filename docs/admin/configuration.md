# Configuration

Main file: `plugins/VoidChestPlus/config.yml`. After edits: `/vc reload`.

## Important sections

| Section | Purpose |
| --- | --- |
| `database` | `YAML` (default), `SQLITE`, or `MYSQL` + autosave / sell persist throttle |
| `settings` | Language, sell interval, limits, sounds, particles, worlds, filters, multipliers |
| `shop-provider` | Where prices come from |
| `fuel` | Optional fuel system |
| `purge` | Auto-delete unsellables |
| `boost` | Purchasable sell multiplier |
| `holograms` / `hologram-lines` | Display above chests |
| `chests` | Tier definitions |
| `gui` | Titles, slots, button items |
| `sounds` | GUI interaction sounds |
| `metrics` / `update-checker` | bStats and update notify |

## Common settings

| Key | Default | Meaning |
| --- | --- | --- |
| `settings.sell-interval` | `300` | Task period in ticks (20 = 1s) |
| `settings.max-chests-per-player` | `3` | Cap (0 = unlimited); overridable by permission |
| `settings.collect-unsellable` | `true` | Pull unsellable drops into chest |
| `settings.permission-multipliers` | `true` | Honor `voidchestplus.multiplier.<x>` |
| `settings.disabled-worlds` | `[]` | Block placement (case-insensitive names) |
| `settings.lore-stack-detection` | `false` | Last-resort lore stack parsing — keep off unless needed |

{% hint style="danger" %}
`lore-stack-detection` can be abused via renamed items. Prefer real stacker API hooks.
{% endhint %}

## Storage

- **YAML** — `voidchests.yml`, simple default
- **SQLITE** — `voidchests.db`
- **MYSQL** — pooled remote DB; JDBC drivers download via Paper library loader

Config comments inside `config.yml` are the most detailed admin reference for each key.
