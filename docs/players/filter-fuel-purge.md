# Filter, fuel & purge

## Item filter

When `settings.player-filter-enabled` is true, the GUI shows a hopper to manage your personal filter:

| Mode | Effect |
| --- | --- |
| Disabled | No player filter |
| Whitelist | Only listed materials are sold |
| Blacklist | Listed materials are never sold |

You can store up to **8** materials in the filter GUI.

Chest types can also define a default type-level filter in config (`chests.<id>.filter`).

## Fuel (optional)

Disabled by default (`fuel.enabled: false`).

When enabled:

- Chests need fuel to sell
- Click the fuel button while holding the fuel item (default: `COAL`) to refuel
- `voidchestplus.fuel.bypass` (or the configured bypass permission) skips consumption

## Purge (optional)

Disabled by default (`purge.enabled: false`).

When enabled, items with **no sell price** can be deleted instead of cluttering storage. Players can usually toggle purge per chest in the GUI when the feature is on. Optional owner notifications: `purge.notify-owner`.
